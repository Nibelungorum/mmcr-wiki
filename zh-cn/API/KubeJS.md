---
title: KubeJS API
---

# KubeJS API

本页是 MMCR 的 KubeJS 集成层的集中参考，固定对应 **Minecraft 26.1.2**，源码基线为提交 [`0b50ac552`](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/tree/0b50ac5526bfc310a94d004b728eb1d1191c60ac)。示例使用 KubeJS/Rhino 的 JavaScript 写法。

MMCR 的 KubeJS API 分为三个声明窗口：启动脚本中的机器、等级、修饰符和屏幕文本注册；服务端脚本加载中的结构与编程式配方注册；`ServerEvents.recipes` 中的数据驱动配方注册。启动声明修改后需要重启；服务端结构与配方可随资源重载替换。客户端事件可注册 JEI 配方说明，也可按配方池选择页面布局。

KubeJS 桥接直接使用 `cn.howxu.mmcr.api` 底层类型；面向附属 Mod 的 `cn.howxu.mmcr.publicapi` 是另一层接口，不能把本文签名或 `Java.loadClass` 路径机械替换为 `publicapi`。本页保留有效的注册、结构、等级、行为、网络和文本章节，新增入口也按真实调用实现说明。

本文中的 `String`、`List`、`Map`、`Consumer<T>` 等类型是 Java 签名中的类型名。Rhino 会把 JavaScript 字符串、数组、对象和回调转换为对应参数；如果某个重载标记为 `@HideFromJS`，它只保留给 Java 互操作或内部桥接使用，不是脚本调用入口。

字段表有时用于解释构建器状态，不意味着字段全部公开：事件的 `api`、智能接口子构建器的字段、阶段构建器的状态字段和屏幕事件的 `context` 都是私有字段，应通过文中的方法配置/读取。`MachineBuilderJS`、`MachineStructureBuilderJS`、等级构建器则确实有表中所列的公开 transient 字段，仍优先使用方法以保持关联状态一致。

纯资源 ID 入口同时提供字符串和 `Identifier` 重载时，普通脚本仍可直接传 `"mod:path"`；已有 ID 对象可直接复用 `api.id("mod:path")` 的结果。下文按类列出对应重载，不表示任意 `String` 都能换成 `Identifier`：翻译键、scope、角色名、智能接口类型名仍按各方法签名传入。Java 公共层则统一了部分纯 ID 参数，见 [Java API](JavaAPI)。

:::warning c5a48a93 启动期引用迁移
- `registerModifierItem` 改为接收物品 ID 字符串，不再传 `Item.of(...)`。
- 启动事件的 `addRecipePoolWorkstation` 删除了 `ItemStack` 重载，当前接受字符串 ID 或 `Identifier`；Java 的 JEI 注册事件不受此删除影响。
- 等级构建器改用 `state(String blockStateId)`，不再接收 `BlockState`；支持 `minecraft:oak_log[axis=y]` 形式。
- 启动期声明使用 ID，不要提前调用 `Item.of()` 或 `Block.getBlock()` 取得其他 Mod 的注册对象。等级状态在结构窗口冻结时解析，修饰符物品在默认数据组件绑定完成后解析；不需要脚本手动触发这些步骤。

需要 Mekanism 的完整示例：[启动声明](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/c5a48a934bc9de3f10c794bf582175cba6ffbe61/example/startup_scripts/mekanism/Registry_References.js)、[结构](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/c5a48a934bc9de3f10c794bf582175cba6ffbe61/example/server_scripts/structure/mekanism/Registry_References.js)、[配方](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/c5a48a934bc9de3f10c794bf582175cba6ffbe61/example/server_scripts/recipe/mekanism/Registry_References.js)。可选联动先用 `Platform.isLoaded('mekanism')` 判断；延迟解析不等于忽略缺失 Mod 或错误 ID。修改启动声明后需重启。
:::

## 1. 顶层全局绑定

MMCR 插件在 KubeJS 的 binding 阶段注入名为 `MMCR` 的 `MMCRKubeJS` 实例，并注册 `mmcr` 事件组。插件同时保留 `MMCREvents` 这个事件组别名，因此推荐使用 `MMCREvents.startup(...)` 与 `MMCREvents.server(...)`。

### `MMCR`

> `MMCR` 是 KubeJS 全局绑定名，实际对象类型为 `cn.howxu.mmcr.compat.kubejs.MMCRKubeJS`，提供 API 门面和常量门面。

**字段**

全局对象不直接暴露字段；两个门面通过方法取得。

**方法**

#### `getAPI() → KubeJSApi`

- **参数表**：无。
- **返回**：一个可在启动脚本、服务端脚本和行为回调中复用的 `KubeJSApi` 实例。
- **抛出**：源码中没有额外的参数异常。
- **默认值**：同一个 `MMCRKubeJS` 实例始终返回同一个 API 门面。
- **示例**：

```javascript
const api = MMCR.getAPI()
const stone = api.block("minecraft:stone")
```

#### `getValues() → MMCRValues`

- **参数表**：无。
- **返回**：包含整数边界常量的 `MMCRValues` 实例。
- **抛出**：源码中没有额外的参数异常。
- **默认值**：同一个全局对象始终返回同一个值门面。
- **示例**：

```javascript
const maxInt = MMCR.getValues().INT_MAX
const minInt = MMCR.getValues().INT_MIN
```

:::warning 注意事项

- `MMCR.getAPI()` 与事件对象的 `event.getAPI()` 返回相同类型，但不要求每次脚本都重新创建。
- 启动脚本通常可以直接使用全局 `MMCR.getAPI()`；结构脚本使用 `event.getAPI()` 可让代码明确处于 `mmcr.server` 回调内。
- `MMCR` 不是机器注册器本身，机器仍需通过 `MMCREvents.startup` 创建并 `register()`。
:::
#### `MMCRKubeJS` 实现类

`MMCRKubeJS` 的完整类名为 `cn.howxu.mmcr.compat.kubejs.MMCRKubeJS`。它只有两个公开方法 `getAPI()` 和 `getValues()`；类的两个门面字段为私有字段，不应通过字段名直接依赖。

### `MMCRValues`

> `cn.howxu.mmcr.compat.kubejs.MMCRValues` 提供脚本中常用的 Java `int` / `long` 边界值。

**字段**

| 名称 | 类型 | 值与描述 |
|------|------|------|
| `INT_MAX` | `int` | `2147483647`，`Integer.MAX_VALUE`。 |
| `INT_MIN` | `int` | `-2147483648`，`Integer.MIN_VALUE`。 |
| `LONG_MAX` | `long` | `9223372036854775807`，`Long.MAX_VALUE`。 |
| `LONG_MIN` | `long` | `-9223372036854775808`，`Long.MIN_VALUE`。 |

**方法**

该类没有声明公开方法。

**示例**

```javascript
const upper = MMCR.getValues().INT_MAX
const lower = MMCR.getValues().INT_MIN
const longUpper = MMCR.getValues().LONG_MAX
const longLower = MMCR.getValues().LONG_MIN
```

:::warning 注意事项

- `INT_MAX` / `INT_MIN` 是 Java `int` 边界；`LONG_MAX` / `LONG_MIN` 是 Java `long` 边界。
- 需要任意精度整数运算时使用 Java `BigInteger`；把大数传给 API 前确认参数类型与范围。
:::
### `MMCREvents`

> `cn.howxu.mmcr.compat.kubejs.MMCREvents` 是 MMCR 脚本事件组，包含启动期、服务期和客户端事件。

**字段**

| 名称 | 类型 | 描述 |
|------|------|------|
| `STARTUP_ID` | `String` | `"mmcr.startup"`。 |
| `SERVER_ID` | `String` | `"mmcr.server"`。 |
| `CLIENT_ID` | `String` | `"mmcr.client"`。 |
| `GROUP` | `EventGroup` | 名为 `mmcr` 的 KubeJS 事件组。 |

**监听语法**

```javascript
MMCREvents.startup(event => {
    event.createMachine("example:machine").register()
})

MMCREvents.server(event => {
    event.createStructure("example:machine").pattern("C").set("C", "minecraft:iron_block").controller("C").build()
})

MMCREvents.client(event => {
    event.addRecipePoolInfo("example:press", "jei.example.press.info")
})
```

`mmcr` 事件组通过 `EventGroupWrapper` 暴露在 KubeJS 全局，键 `startup`、`server` 与 `client` 对应三个 `EventHandler`；`KubeEvent` 子类会自动作为参数 `event` 传入。

#### `group() → EventGroup`

- **参数表**：无。
- **返回**：初始化并返回 `mmcr` 事件组。
- **抛出**：源码中没有脚本参数；事件组初始化失败时由 KubeJS 抛出运行时异常。
- **默认值**：返回静态事件组对象。
- **示例**：

```javascript
const group = MMCREvents.group()
```

#### `postStartup() → void`

- **参数表**：无。
- **返回**：无。
- **抛出**：不应由脚本手动调用；在错误生命周期调用可能造成注册窗口状态错误。
- **默认值**：由 `Plugin.afterScriptsLoaded` 在启动脚本结束后调用。
- **示例**：

```javascript
MMCREvents.startup(event => {
    event.createMachine("example:machine").register()
})
```

#### `postServer() → void`

- **参数表**：无。
- **返回**：无。
- **抛出**：不应由脚本手动调用；事务未激活时不能替代正常服务器脚本加载流程。
- **默认值**：由 `Plugin.afterScriptsLoaded` 在服务端脚本结束后调用。
- **示例**：

```javascript
MMCREvents.server(event => {
    event.createStructure("example:machine").pattern("C").set("C", "minecraft:iron_block").controller("C").build()
})
```

#### `postClient(RecipeInformationEventJS event) → void`

- **参数表**：`event`（`RecipeInformationEventJS`）— 客户端配方信息事件对象。
- **返回**：无。
- **默认值**：由插件在客户端脚本加载后调用。
- **示例**：脚本应订阅 `MMCREvents.client(...)`，不要手动调用该生命周期方法。

#### `events() → Map<String, String>`

- **参数表**：无。
- **返回**：包含 `mmcr.startup`、`mmcr.server` 和 `mmcr.client` 三个事件 ID 的有序映射。
- **抛出**：无。
- **默认值**：每次调用创建新的 `LinkedHashMap`。
- **示例**：

```javascript
const ids = MMCREvents.events()
```

:::warning 注意事项

- `MMCREvents.startup` 的回调运行在 `ScriptType.STARTUP`，机器定义、等级类型、等级、修饰符和控制器屏幕文本注册应放在这里。
- `MMCREvents.server` 的回调运行在 `ScriptType.SERVER` 的 KubeJS 内容事务内，结构的 `build()` 必须在这个窗口中执行。
- `MMCREvents.client` 用于注册 JEI 配方说明和配方池页面布局；未加载 JEI 时忽略这些调用，每个事件实例只记录一次警告。
- `postStartup()`、`postServer()`、`postClient()` 和 `group()` 是 Java 侧事件组生命周期方法；普通脚本只应使用事件组的监听入口。
- 事件组同时以插件注册的 `mmcr` 名称存在；为了兼容和可读性，机器定义脚本优先使用 `MMCREvents` 别名。
:::

### `RecipeInformationEventJS`

`addRecipePoolInfo` / `addRecipeInfo` 的首个 ID 参数各有 `String` 与 `Identifier` 两种重载；`translationKey` 和 `arguments` 不变。仍受 `available()` 的可用性检查约束，不可用时不解析 ID、不添加条目。

> `cn.howxu.mmcr.compat.kubejs.RecipeInformationEventJS` 是 `MMCREvents.client` 的客户端事件对象，可以给 JEI 配方池页或单条配方添加本地化说明，也可以指定整池的页面布局。

#### `addRecipePoolInfo(String poolId, String translationKey, Object... arguments) → void`

为指定配方池页添加翻译文本；`poolId` 必须是有效资源 ID，翻译键应在语言文件中提供，参数会传给 `Component.translatable(...)`。

```javascript
MMCREvents.client(event => {
    event.addRecipePoolInfo("example:press", "jei.example.press.info", 10)
})
```

#### `addRecipeInfo(String recipeId, String translationKey, Object... arguments) → void`

为指定配方添加翻译文本。资源 ID 为空白或格式非法时抛 `IllegalArgumentException`。

```javascript
MMCREvents.client(event => {
    event.addRecipeInfo("example:press_recipe", "jei.example.press_recipe.info", "extra")
})
```

#### 配方池页面布局：`setCategoryForRecipePool` {#jei-recipe-layouts}

在 `kubejs/client_scripts/` 里订阅 `MMCREvents.client`。两个[脚本重载](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/35abcd1e403de23405c337444be62bdc275e3886/src/main/java/cn/howxu/mmcr/compat/kubejs/RecipeInformationEventJS.java)分别是 `setCategoryForRecipePool(String poolId, String size)` 和 `setCategoryForRecipePool(Identifier poolId, String size)`，均返回 `void`。第一个参数取配方 JSON 的 `recipe_pool`，不是单条配方 ID。这个设置只改 JEI 显示。

```javascript
MMCREvents.client(event => {
    event.setCategoryForRecipePool("mmcr_kubejs:kubejs_cracker", "small")
    event.setCategoryForRecipePool("mmcr_kubejs:kubejs_purpur_furnace", "medium")
    event.setCategoryForRecipePool("mmcr_kubejs:kubejs_blast_furnace", "big")
})
```

`small`、`medium` 是固定布局，`big` 随 GUI 缩放调整。尺寸字符串不区分大小写，但不能带首尾空格；无效的尺寸或非法的字符串 ID 会抛出 `IllegalArgumentException`。未加载 JEI 时忽略调用，不解析参数。

在没有任何注册的情况下，将采用客户端配置 `jei.recipe_layout`（默认 `MEDIUM`）。同一池重复赋值时最后一次生效，Java 与脚本之间没有固定的覆盖优先级。见[上游客户端脚本](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/35abcd1e403de23405c337444be62bdc275e3886/example/client_scripts/JEI_Recipe_Layouts.js)与 [Java 布局事件](JavaAPI#jei-recipe-layouts)。

## 2. 启动期回调

### `MMCRStartupEventJS`

下列方法均保留字符串入口，并提供对应的 `Identifier` 重载；涉及两个 ID 时使用两个 `Identifier` 参数，源码没有另写混合类型重载。

| 方法 | `Identifier` 重载的参数 |
| --- | --- |
| `registerControllerScreenText` | `(Identifier machineId, Consumer<ControllerScreenTextEventJS> handler)` |
| `createMachine` / `createLevelType` / `createLevel` | `(Identifier id)` |
| `levelSlot` | `(Identifier typeId)` |
| `registerModifier` | `(Identifier id, ModifierDefinition definition)` |
| `registerModifierItem` | `(Identifier itemId, Identifier modifierId)` |
| `addRecipePoolWorkstation` | `(Identifier recipePoolId, Identifier itemId)` |
| `addMachineWorkstation` / `addMachineWorkStation` | `(Identifier machineId, Identifier recipeTypeId)` |

ID 对象重载不改变启动窗口与延迟解析规则，`registerModifierItem` 仍不接受 `ItemStack`。

> `cn.howxu.mmcr.compat.kubejs.MMCRStartupEventJS` 是 `MMCREvents.startup` 回调收到的事件对象，负责收集只能在启动窗口声明的内容。

**字段**

| 名称 | 类型 | 描述 |
|------|------|------|
| `api` | `KubeJSApi` | 私有 API 门面，通过 `getAPI()` 暴露。 |

**方法**

#### `getAPI() → KubeJSApi`

- **参数表**：无。
- **返回**：当前启动事件使用的 `KubeJSApi`。
- **抛出**：无额外参数异常。
- **默认值**：每个事件对象持有一个 API 实例。
- **示例**：

```javascript
MMCREvents.startup(event => {
    const api = event.getAPI()
    const id = api.id("example:machine")
})
```

#### `registerControllerScreenText(String machineId, Consumer<ControllerScreenTextEventJS> handler) → void`

- **参数表**：`machineId`（`String`）— 机器注册 ID，建议显式命名空间；该入口用 `Identifier.tryParse`，没有强制字符串含冒号；`handler`（`Consumer<ControllerScreenTextEventJS>`）— 控制器屏幕文本回调。
- **返回**：无；处理器被登记到控制器屏幕文本注册表。
- **抛出**：`IllegalArgumentException`：机器 ID 为空、空白、格式非法，或回调为 `null`；注册表的生命周期异常继续向外传播。屏幕文本行 ID 的命名空间约束见第 10 节。
- **默认值**：无默认处理器。
- **示例**：

```javascript
MMCREvents.startup(event => {
    event.registerControllerScreenText("example:machine", text => {
        text.appendTranslatable("controller", "example:status", "gui.example.status")
    })
})
```

#### `createMachine(String id) → MachineBuilderJS`

- **参数表**：`id`（`String`）— 机器注册 ID，格式通常为 `namespace:path`。
- **返回**：绑定该 ID 的 `MachineBuilderJS`。
- **抛出**：`IllegalArgumentException`：ID 不能被 `Identifier.parse` 解析；实际提交时可能因重复 ID 或生命周期关闭抛注册异常。
- **默认值**：构建器使用机器定义默认控制器、外观、配方行为和并行上限。
- **示例**：

```javascript
MMCREvents.startup(event => {
    event.createMachine("example:press").displayNameKey("machine.example.press").register()
})
```

#### `createLevelType(String id) → LevelTypeBuilderJS`

- **参数表**：`id`（`String`）— 等级类型注册 ID。
- **返回**：绑定该 ID 的 `LevelTypeBuilderJS`。
- **抛出**：`IllegalArgumentException`：ID 格式非法；注册窗口关闭或重复时由等级注册器抛异常。
- **默认值**：显示名称键默认为类型 ID 字符串。
- **示例**：

```javascript
MMCREvents.startup(event => {
    event.createLevelType("example:coil").displayNameKey("level.example.coil").register()
})
```

#### `createLevel(String id) → MachineLevelBuilderJS`

- **参数表**：`id`（`String`）— 具体机器等级注册 ID。
- **返回**：绑定该 ID 的 `MachineLevelBuilderJS`。
- **抛出**：`IllegalArgumentException`：ID 格式非法；缺少 `type()` 或 `state()` 会在构建/注册时抛 `IllegalStateException`。
- **默认值**：等级优先级 `priority` 为 `0`，同类型内数值越大等级越高；修饰符定义为 `ModifierDefinition.EMPTY`。
- **示例**：

```javascript
MMCREvents.startup(event => {
    event.createLevel("example:coil_iron")
        .type("example:coil")
        .state("minecraft:iron_block")
        .register()
})
```

#### `levelSlot(String typeId) → LevelSlot`

- **参数表**：`typeId`（`String`）— 已注册的机器等级类型 ID。
- **返回**：引用该等级类型的 `LevelSlot`，可传给结构构建器的 `set(symbol, value)`。
- **抛出**：`IllegalArgumentException`：类型 ID 非法或未在当前结构收集器中声明；结构窗口不可用时由注册器抛异常。这里不查询运行时等级注册表。
- **默认值**：无；类型必须显式提供。
- **示例**：

```javascript
MMCREvents.startup(event => {
    event.createLevelType("example:coil").register()
    const slot = event.levelSlot("example:coil")
})
```

#### `registerModifier(String id, ModifierDefinition definition) → void`

- **参数表**：`id`（`String`）— 修饰器 ID；`definition`（`cn.howxu.mmcr.api.machine.definition.ModifierDefinition`）通常由 `event.getAPI().modifierDefinition(...)` 创建。
- **返回**：无；把命名修饰符加入启动期机器定义，与 Java 定义回调共用注册数据。注册本身不让任何机器自动支持这个 ID。
- **抛出**：`IllegalArgumentException`：ID 无法解析；注册器可能因重复 ID、空定义或生命周期状态抛异常。
- **默认值**：无。
- **示例**：

```javascript
MMCREvents.startup(event => {
    const api = event.getAPI()
    const modifier = api.modifier("duration", "input", 0.5, "multiply", false)
    event.registerModifier("example:speed", api.modifierDefinition([modifier]))
})
```

#### `registerModifier(id, definition, stackable[, blockMode]) → void` {#modifier-stacking}

新增重载的参数类型如下，均返回 `void`：

```java
void registerModifier(String id, ModifierDefinition definition, boolean stackable);
void registerModifier(Identifier id, ModifierDefinition definition, boolean stackable);
void registerModifier(String id, ModifierDefinition definition, boolean stackable, String blockMode);
void registerModifier(Identifier id, ModifierDefinition definition, boolean stackable, String blockMode);
```

两参数、三参数和四参数版本的 `id` 都可以是字符串或 `Identifier`。`stackable` 是布尔值；`blockMode` 是区分大小写的字符串，只接受 `"add"` 或 `"multiply"`。即使 `stackable` 为 `false`，传入未知模式也会抛出 `IllegalArgumentException`。

| 调用 | 同一修饰器 ID 的行为 |
| --- | --- |
| `registerModifier(id, definition)` | 保留旧行为：同一已允许 ID 的结构方块只算一次，升级总线按有效物品数计算，两种来源都可生效。 |
| `registerModifier(id, definition, false)` | 方块和物品各最多计一份；两边都有时，按每个属性的实际基础值择优，不把两份相加。 |
| `registerModifier(id, definition, true)` | 不同匹配位置分别计数，同一位置同一 ID 只算一次。默认方块模式为 `"add"`。 |
| `registerModifier(id, definition, true, blockMode)` | 同上，可指定方块按倍率差相加（`"add"`）或倍率连乘（`"multiply"`）。升级总线的算法不随方块模式改变。 |

```javascript
MMCREvents.startup(event => {
    const api = event.getAPI()
    const speed = api.modifierDefinition([
        api.modifier("duration", "input", -0.1, "add_ratio", false)
    ])
    event.registerModifier("example:speed", speed, true, "multiply")
})
```

这里的 `"add_ratio"` 指定**一个单位对基础耗时的影响**；`"multiply"` 指定**同一 ID 的多个结构方块怎样合并**。用 `machine.allowModifier("example:speed")` 允许该 ID，再将它绑定到结构替换位后，若基础耗时为 100 tick 且没有其他修饰，两个匹配方块得到 81 tick；换成 `"add"` 则为 80 tick。如果改用两件已绑定的升级物品而不放方块，两个 −0.1 相加，同样得到 80 tick。固定加减值在两种方块模式下都按份数相加。等级修饰符与智能接口映射不按注册方块数折算。

逐属性择优规则和方块、物品的运算对照见 [Java API：同一修饰符 ID 怎样叠加](./JavaAPI#modifier-stacking)。源码：[启动事件重载](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/c7153d38e60e64b9a6af2703f06b998755de42b8/src/main/java/cn/howxu/mmcr/compat/kubejs/MMCRStartupEventJS.java)、[Rhino 注册与智能接口用例](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/c7153d38e60e64b9a6af2703f06b998755de42b8/src/test/java/cn/howxu/mmcr/compat/kubejs/StartupRegistryReferenceTest.java)。

#### `registerModifierItem(String itemId, String modifierId) → void`

- **参数表**：`itemId`（`String`）— 触发物品的资源 ID，普通物品和方块物品均可；`modifierId`（`String`）— 修饰器 ID，可先引用，合并启动定义时须已注册。
- **返回**：无；仅记录 ID，物品默认数据组件绑定后才创建数量为 1 的物品栈。
- **抛出**：`IllegalArgumentException`：任一 ID 为空白或格式非法；重复物品 ID、关闭窗口、合并启动定义时引用未知修饰器，以及稍后解析到未知或空物品时会抛注册异常。
- **默认值**：无。
- **示例**：

```javascript
MMCREvents.startup(event => {
    const api = event.getAPI()
    event.registerModifier("example:speed", api.modifierDefinition([
        api.modifier("duration", "input", 0.5, "multiply", false)
    ]))
    event.registerModifierItem("minecraft:diamond", "example:speed")
    event.limitModifierItems("example:speed", 4)
})
```

#### `limitModifierItems(modifierId, maxCount) → void` {#modifier-item-limit}

```java
void limitModifierItems(String modifierId, double maxCount);
void limitModifierItems(Identifier modifierId, double maxCount);
```

上例限制的是修饰符 `example:speed`，不是钻石的存放数量。如果该机器已允许 `example:speed`，即使两条升级总线各放 3 个钻石，6 个都留在原槽内，但只生效 4 个：没有其他修饰时，160 tick 的配方耗时变为 `160 × 0.5⁴ = 10` tick。不同物品只要绑定到同一修饰符 ID，就共享这个上限；结构方块不占名额。

脚本可传字符串或 `api.id(...)`。虽然签名接收 `double`，`maxCount` 必须是 1 到 2147483647 的整数；`1.5` 不会截断为 1，`NaN`、无穷大和越界值也会被拒绝。每个 ID 只能声明一次；允许先声明上限再注册修饰符，但合并启动定义时该 ID 必须已注册。不调用此方法就不限制物品件数。上限先于[叠加策略](#modifier-stacking)生效，不能用它让 `stackable=false` 的物品重复生效。

源码：[启动事件重载](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/c7153d38e60e64b9a6af2703f06b998755de42b8/src/main/java/cn/howxu/mmcr/compat/kubejs/MMCRStartupEventJS.java)、[Rhino 数值校验用例](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/c7153d38e60e64b9a6af2703f06b998755de42b8/src/test/java/cn/howxu/mmcr/compat/kubejs/StartupRegistryReferenceTest.java)。

#### `addRecipePoolWorkstation(String recipePoolId, String itemId) → void`

把指定物品注册为 JEI 中某个 MMCR 配方池页的工作方块。两个 ID 都必须是有效资源 ID；启动期只记录 ID，在 JEI 注册工作台时应用。

```javascript
MMCREvents.startup(event => {
    event.addRecipePoolWorkstation("example:press", "minecraft:blast_furnace")
})
```

#### `addMachineWorkstation(String machineId, String recipeTypeId) → void`

把 MMCR 机器控制器注册为指定 JEI 配方类型的工作台。`recipeTypeId` 需指向已注册的 JEI 配方类型。

```javascript
MMCREvents.startup(event => {
    event.addMachineWorkstation("example:press", "minecraft:smelting")
})
```

`addMachineWorkStation(...)`（`Station` 中的 `S` 大写）是兼容别名，新脚本建议使用 `addMachineWorkstation(...)`。

:::warning 注意事项

- 启动窗口由插件在 `beforeScriptsLoaded` 中打开，在 `afterScriptsLoaded` 中发布事件并完成提交；脚本结束后不能通过 `/reload` 重新打开机器注册窗口。
- 等级类型应先于具体等级注册；结构脚本只能引用已经存在的等级类型。
- `registerControllerScreenText` 只能在启动事件上调用，服务期事件没有该方法。
- 修饰符定义、物品绑定与数量上限由 `MMCREvents.startup` 收集，和 Java 的机器定义一起校验，允许跨语言前向引用。结构脚本只能使用已注册且被该机器允许的 ID。
- JEI 工作台注册在启动期收集，并在 JEI 注册工作台时应用。
:::
## 3. 服务期回调

### `MMCRServerEventJS`

`createStructure` 同时提供 `createStructure(String id)` 与 `createStructure(Identifier id)`，均返回 `MachineStructureBuilderJS`；注册窗口与终结步骤相同。

> `cn.howxu.mmcr.compat.kubejs.MMCRServerEventJS` 是 `MMCREvents.server` 回调收到的事件对象，负责在服务端资源重载事务中收集机器结构。

**字段**

| 名称 | 类型 | 描述 |
|------|------|------|
| `api` | `KubeJSApi` | 私有 API 门面，通过 `getAPI()` 暴露。 |

**方法**

#### `getAPI() → KubeJSApi`

- **参数表**：无。
- **返回**：当前服务期事件使用的 `KubeJSApi`。
- **抛出**：无。
- **默认值**：每个事件对象持有一个 API 实例。
- **示例**：

```javascript
MMCREvents.server(event => {
    const api = event.getAPI()
    const casing = api.block("minecraft:iron_block")
})
```

#### `createStructure(String id) → MachineStructureBuilderJS`

- **参数表**：`id`（`String`）— 已在启动期注册的机器 ID。
- **返回**：绑定该 ID 的 `MachineStructureBuilderJS`。
- **抛出**：`IllegalArgumentException`：ID 格式非法；结构提交时，机器不存在、结构重复或事务未激活会抛运行时异常。
- **默认值**：结构默认状态不敏感，端口和动态模式需求为空。
- **示例**：

```javascript
MMCREvents.server(event => {
    event.createStructure("example:press")
        .pattern("C")
        .set("C", "minecraft:iron_block")
        .controller("C")
        .build()
})
```

:::warning 注意事项

- `build()` 必须在 `MMCREvents.server` 脚本加载期间调用；离开该回调后调用会抛 `IllegalStateException`。
- 服务端重载事务会同时收集结构和编程式配方。`Plugin.completeServerReload` 在错误数未增加，**或事务仍有可发布内容**时尝试提交；因此脚本报错后仍可能发布有效内容，不能把 `/reload` 理解为全轮原子回滚。无效配方会被校验、跳过并记录警告，详见内部事务章节。
- 机器定义、等级类型和修饰器不应在此事件重复注册。
:::
## 4. KubeJSApi 完整方法

### `KubeJSApi`

以下方法在原字符串入口外提供对应的 `Identifier` 重载。表中只列需替换的 ID 参数，其他参数、返回值与下文一致；数量原有 `int` / `long` 重载时，两种 ID 形式均有对应版本。

| 方法 | 可传 `Identifier` 的参数 |
| --- | --- |
| `block` | `blockId` |
| `tag` / `tagInput` | `tagId` |
| `itemInput` / `itemInputRequirement` / `itemOutputRequirement` / `itemOutputRequirementWithComponents` | `itemId` |
| `fluidInput` / `fluidStack` / `fluidInputRequirement` / `fluidOutputRequirement` | `fluidId` |
| `chemicalInput` / `chemicalOutput` | `chemicalId`；两参数与三参数版本均支持。 |
| `chemicalTagInput` | `tagId`；两参数与三参数版本均支持。 |
| `customRecipeIo` | `typeId` |
| `modifierUse` | `modifierId` |
| `levelRequirement` | `typeId`、`levelId`，同时使用 `Identifier`。 |
| `levelSlot` | `typeId` |
| `sendRequest` | `requestId` |

`id(String)` 本身仍是把字符串解析为 `Identifier` 的工厂，不存在 `id(Identifier)`。新增重载不使 `api.block(...)` / `api.state(...)` 延迟解析注册表，也不会把启动期的 `event.levelSlot(...)` 与运行时注册表查询的 `api.levelSlot(...)` 合并成同一入口。

`state` 是例外：从 `80fd9220` 起，`KubeJSApi.state(Identifier)` 标记为 `@HideFromJS`，仅供 Java 调用。脚本应使用 `state(String)`，无论是否包含属性都直接传字符串，不要先用 `api.id(...)` 包装。这避免 Rhino 在字符串状态解析前尝试把含 `[...]` 的表达式转换为 `Identifier`。其他方法的 `Identifier` 重载及 Java 公共层的 `BlockConditions.state(Identifier)` 不受影响。

> `cn.howxu.mmcr.compat.kubejs.KubeJSApi` 是由全局 `MMCR.getAPI()` 或事件 `getAPI()` 返回的脚本安全工厂门面。

`KubeJSApi` 返回的结构谓词类型是 `cn.howxu.mmcr.api.machine.BlockPredicate`。结构构建器接受它；`modifierUse` 把它转换为 `cn.howxu.mmcr.api.machine.definition.BlockPredicate`。这两个底层类也不是 `publicapi` 的谓词视图。

**字段**

类自身只有四个私有缓存字段：`screenScope`、`recipeIO`、`outputPolicy`、`modifierOperation`。脚本通过下列方法取得它们。

**方法**

#### 常量对象

##### `screenScope() → ScreenScopeValues`

- **参数表**：无。
- **返回**：屏幕文本作用域常量对象。
- **抛出**：无。
- **默认值**：缓存的 `ScreenScopeValues`。
- **示例**：

```javascript
const scope = MMCR.getAPI().screenScope()
const operation = scope.OPERATION
```

##### `recipeIO() → RecipeIoValues`

- **参数表**：无。
- **返回**：配方输入/输出方向常量对象。
- **抛出**：无。
- **默认值**：缓存的 `RecipeIoValues`。
- **示例**：

```javascript
const io = MMCR.getAPI().recipeIO()
const input = io.INPUT
```

##### `outputPolicy() → OutputPolicyValues`

- **参数表**：无。
- **返回**：计划输出策略常量对象。
- **抛出**：无。
- **默认值**：缓存的 `OutputPolicyValues`。
- **示例**：

```javascript
const policy = MMCR.getAPI().outputPolicy().ALLOW_PARTIAL
```

##### `modifierOperation() → ModifierOperationValues`

- **参数表**：无。
- **返回**：配方修饰器操作常量对象。
- **抛出**：无。
- **默认值**：缓存的 `ModifierOperationValues`。
- **示例**：

```javascript
const operation = MMCR.getAPI().modifierOperation()
machine.durationByInterface("temperature", value => 2 - value * 0.015, operation.ADD)
```

#### `ScreenScopeValues`

| 名称 | 类型 | 值 |
|------|------|------|
| `CONTROLLER` | `ControllerScreenTextScope` | 控制器静态文本作用域。 |
| `OPERATION` | `ControllerScreenTextScope` | 运行中/操作文本作用域。 |

#### `RecipeIoValues`

| 名称 | 类型 | 值 |
|------|------|------|
| `INPUT` | `RecipeModifier.IOType` | 配方输入方向。 |
| `OUTPUT` | `RecipeModifier.IOType` | 配方输出方向。 |

完整方向类型为 `cn.howxu.mmcr.api.recipe.modifier.RecipeModifier.IOType`；`recipeIO()` 返回的是常量容器 `RecipeIoValues`，其字段才是这个枚举。它不是端口方向 `cn.howxu.mmcr.util.IOType`，也不是 `publicapi` 中的方向类型。

#### `OutputPolicyValues`

| 名称 | 类型 | 值 |
|------|------|------|
| `REQUIRE_FULL` | `OutputPolicy` | 要求输出全部接受。 |
| `ALLOW_PARTIAL` | `OutputPolicy` | 允许输出计划部分接受。 |

#### `ModifierOperationValues`

| 名称 | 类型 | 值 |
|------|------|------|
| `ADD` | `RecipeModifier.Operation` | 加法。 |
| `MULTIPLY` | `RecipeModifier.Operation` | 乘法。 |
| `SUBTRACT` | `RecipeModifier.Operation` | 减法。 |
| `DIVIDE` | `RecipeModifier.Operation` | 除法。 |
| `ADD_RATIO` | `RecipeModifier.Operation` | 按基础值的比例加减；`-0.1` 表示减 10%。 |

#### 字符串与数字

这些方法是 `cn.howxu.mmcr.api.presentation.ReadableNumber` 的 KubeJS 门面。所有方法
都拒绝负数；小数和 SI 数值统一向下截断，
不是四舍五入。

| 方法族 | 起用 SI 前缀的数量级 | 前缀 | 小数位 |
| --- | --- | --- | --- |
| `readableNumber(...)` | `1,000` | `k`、`M`、`G`、`T`、`P`、`E`、`Z`、`Y` | 最多 2 位，去除末尾 `0` |
| `readableNumberFull(...)` | `1,000,000` | `k`、`M`、`G`、`T`、`P`、`E`、`Z`、`Y` | 最多 2 位，保留末尾 `0` |
| `readableNumberExact(long)` | 不使用 | 无 | 千分位整数 |
| `readableNumberForSlot(...)` | 按槽位宽度选择 | `K`、`M`、`G`、`T`、`P`、`E` | 按剩余宽度决定 |

超过 `Y` 前缀可表示的数量级时，前两种方法改用科学计数法，例如
`readableNumberBigInt(new BigInteger("123456789012345678901234567890"))`
返回 `1.23E29`。

##### `readableNumber(long value) → String`

- **参数表**：`value`（`long`）— 要格式化的整数。
- **返回**：紧凑可读格式。从 `1000` 起使用 SI 前缀，并去除末尾零，例如 `1000` → `1k`、`1500` → `1.5k`。
- **抛出**：`IllegalArgumentException`（`value < 0`）。
- **默认值**：无。
- **示例**：

```javascript
const text = MMCR.getAPI().readableNumber(1000000)
```

##### `readableNumberBigInt(BigInteger value) → String`

- **参数表**：`value`（`BigInteger`）— 要格式化的任意精度整数。
- **返回**：紧凑可读格式，例如 `1_000_000` 格式化为 `1M`。
- **抛出**：`IllegalArgumentException`（负数）。
- **示例**：

```javascript
const BigInteger = Java.loadClass("java.math.BigInteger")
const stored = new BigInteger("123456789012345678901234567890")
const text = MMCR.getAPI().readableNumberBigInt(stored) // "1.23E29"
```

##### `readableNumberBigDecimal(BigDecimal value) → String`

- **参数表**：`value`（`BigDecimal`）— 要格式化的任意精度小数。
- **返回**：紧凑可读格式，例如 `12345.678` 格式化为 `12.34k`。
- **抛出**：`IllegalArgumentException`（负数）。
- **示例**：

```javascript
const BigDecimal = Java.loadClass("java.math.BigDecimal")
const text = MMCR.getAPI().readableNumberBigDecimal(new BigDecimal("12345.678"))
```

##### `readableNumberExact(long value) → String`

- **参数表**：`value`（`long`）— 要格式化的整数。
- **返回**：带分组分隔符的精确格式，例如 `1000000` 格式化为 `1,000,000`。
- **抛出**：`IllegalArgumentException`（`value < 0`）。
- **默认值**：无。
- **示例**：

```javascript
const text = MMCR.getAPI().readableNumberExact(1000000)
```

##### `readableNumberFull(long value) → String`

- **参数表**：`value`（`long`）— 要格式化的整数。
- **返回**：完整 SI 前缀可读格式——`999_999` 以下返回带分组的整数，`1_000_000` 起使用 SI 前缀并保留两位小数（`1_000_000` → `"1.00M"`、`1_230_000_000` → `"1.23G"`）。
- **抛出**：`IllegalArgumentException`（负数）。
- **示例**：

```javascript
const text = MMCR.getAPI().readableNumberFull(1234567890) // "1.23G"
```

##### `readableNumberFullBigInt(BigInteger value) → String`

- **参数表**：`value`（`BigInteger`）— 要格式化的任意精度整数。
- **返回**：完整 SI 前缀可读格式，无 long 精度上限。
- **抛出**：`IllegalArgumentException`（负数）。
- **示例**：

```javascript
const BigInteger = Java.loadClass("java.math.BigInteger")
const stored = new BigInteger("999999999999999999999999999999")
const text = MMCR.getAPI().readableNumberFullBigInt(stored) // "9.99E29"
```

##### `readableNumberFullBigDecimal(BigDecimal value) → String`

- **参数表**：`value`（`BigDecimal`）— 要格式化的任意精度小数。
- **返回**：完整 SI 前缀可读格式。
- **抛出**：`IllegalArgumentException`（负数）。
- **示例**：

```javascript
const BigDecimal = Java.loadClass("java.math.BigDecimal")
const text = MMCR.getAPI().readableNumberFullBigDecimal(new BigDecimal("1234567.89")) // "1.23M"
```

##### `readableNumberForSlot(long value, int scale, String unit) → String`

- **参数表**：`value`（`long`）— 原始整数值；`scale`（`int`，`0..18`）— 小数点偏移；`unit`（`String`）— 单位后缀（如 `"B"`、`"FE"`）。
- **返回**：最多 5 个字符的槽位字符串——按 `value / 10^scale` 在所给 `unit` 下渲染，使用**大写** SI 前缀（`""`、`"K"`、`"M"`、`"G"`、`"T"`、`"P"`、`"E"`），多余位数截断而非四舍五入。例如 `readableNumberForSlot(1_001, 3, "B")` 返回 `"1.00B"`，`readableNumberForSlot(15_000_000, 0, "FE")` 返回 `"15MFE"`。
- **抛出**：`IllegalArgumentException`（负数 / `scale` 越界 / `unit` 过长导致槽位放不下）。
- **示例**：

```javascript
const text = MMCR.getAPI().readableNumberForSlot(1_001, 3, "B") // "1.00B"
```

##### `id(String id) → Identifier`

- **参数表**：`id`（`String`）— `namespace:path` 格式的资源 ID。
- **返回**：解析后的 Minecraft `Identifier`。
- **抛出**：`IllegalArgumentException`：字符串不符合资源 ID 语法。
- **默认值**：无。
- **示例**：

```javascript
const recipeId = MMCR.getAPI().id("example:iron_press")
```

#### 方块谓词

##### `air() → BlockPredicate`

- **参数表**：无。
- **返回**：匹配空气的谓词。
- **抛出**：无。
- **默认值**：无。
- **示例**：

```javascript
builder.set("A", api.air())
```

##### `any() → BlockPredicate`

- **参数表**：无。
- **返回**：匹配任意方块的谓词。
- **抛出**：无。
- **默认值**：无。
- **示例**：

```javascript
builder.set("X", api.any())
```

##### `coupler() → BlockPredicate`

- **参数表**：无。
- **返回**：匹配 MMCR 模块桥接器的谓词。
- **抛出**：无。
- **默认值**：无。
- **示例**：

```javascript
builder.set("X", api.coupler())
```

##### `block(String blockId) → BlockPredicate`

- **参数表**：`blockId`（`String`）— 已注册方块的资源 ID。
- **返回**：匹配该方块任意状态的谓词。
- **抛出**：`IllegalArgumentException`：方块 ID 非法或未在方块注册表中存在。
- **默认值**：无。
- **示例**：

```javascript
const casing = api.block("minecraft:iron_block")
```

##### `state(String blockStateId) → BlockPredicate`

- **参数表**：`blockStateId`（`String`）— `namespace:block[property=value,...]`；不含方括号时使用方块默认状态。
- **脚本可见性**：仅字符串重载对脚本开放；`state(Identifier)` 仍存在于 Java 类中，但已通过 `@HideFromJS` 隐藏。
- **返回**：精确匹配方块状态及其属性值的谓词。
- **抛出**：`IllegalArgumentException`：方块不存在、方括号不闭合、属性为空、属性名未知或属性值无效。
- **默认值**：不写属性时为默认方块状态。
- **示例**：

```javascript
const log = api.state("minecraft:oak_log[axis=x]")
const stone = api.state("minecraft:stone")
const bars = api.state("minecraft:iron_bars[east=true,north=false,south=true,waterlogged=false,west=true]")
```

源码：[KubeJSApi](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/80fd9220075a26a4bb77386a31b83fccc9ec7c3f/src/main/java/cn/howxu/mmcr/compat/kubejs/KubeJSApi.java)、[Rhino 属性字符串回归测试](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/80fd9220075a26a4bb77386a31b83fccc9ec7c3f/src/test/java/cn/howxu/mmcr/compat/kubejs/IdentifierOverloadsTest.java)。

##### `tag(String tagId) → BlockPredicate`

- **参数表**：`tagId`（`String`）— 方块标签 ID。
- **返回**：匹配属于该标签的方块的谓词。
- **抛出**：`IllegalArgumentException`：标签 ID 无法解析。
- **默认值**：无；标签是否在资源加载后包含成员由标签系统决定。
- **示例**：

```javascript
builder.set("B", api.tag("c:natural_logs"))
```

##### `anyOf(BlockPredicate... children) → BlockPredicate`

- **参数表**：`children`（`BlockPredicate...`）— 至少一个子谓词；JavaScript 数组和多个参数都可转换为可变参数。
- **返回**：匹配任一子谓词的并集谓词。
- **抛出**：`IllegalArgumentException`：数组为 `null` 或没有子谓词。
- **默认值**：无。
- **示例**：

```javascript
const portOrStone = api.anyOf(api.block("minecraft:stone"), api.anyOfItemInput())
```

##### `anyOfItemInput() → BlockPredicate`

- **参数表**：无。
- **返回**：所有已注册物品输入端口的并集谓词。
- **抛出**：无。
- **默认值**：自动包含当前端口注册表中的匹配端口。
- **示例**：

```javascript
structure.set("I", api.anyOfItemInput())
```

##### `anyOfItemOutput() → BlockPredicate`

- **参数表**：无。
- **返回**：所有已注册物品输出端口的并集谓词。
- **抛出**：无。
- **默认值**：自动包含当前端口注册表中的匹配端口。
- **示例**：

```javascript
structure.set("O", api.anyOfItemOutput())
```

##### `anyOfFluidInput() → BlockPredicate`

- **参数表**：无。
- **返回**：所有已注册流体输入端口的并集谓词。
- **抛出**：无。
- **默认值**：自动包含当前端口注册表中的匹配端口。
- **示例**：

```javascript
structure.set("F", api.anyOfFluidInput())
```

##### `anyOfFluidOutput() → BlockPredicate`

- **参数表**：无。
- **返回**：所有已注册流体输出端口的并集谓词。
- **抛出**：无。
- **默认值**：自动包含当前端口注册表中的匹配端口。
- **示例**：

```javascript
structure.set("F", api.anyOfFluidOutput())
```

##### `anyOfEnergyInput() → BlockPredicate`

- **参数表**：无。
- **返回**：所有已注册能量输入端口的并集谓词。
- **抛出**：无。
- **默认值**：自动包含当前端口注册表中的匹配端口。
- **示例**：

```javascript
structure.set("E", api.anyOfEnergyInput())
```

##### `anyOfEnergyOutput() → BlockPredicate`

- **参数表**：无。
- **返回**：所有已注册能量输出端口的并集谓词。
- **抛出**：无。
- **默认值**：自动包含当前端口注册表中的匹配端口。
- **示例**：

```javascript
structure.set("E", api.anyOfEnergyOutput())
```

##### 按端口 ID、族和方向选择 {#port-selectors}

`event.getAPI()`、机器构建器、结构构建器和阶段构建器都提供同一组[端口谓词](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/8f64dbebc/src/main/java/cn/howxu/mmcr/compat/kubejs/PortSelectorsJS.java)，返回 `BlockPredicate`。按结构槽位要接受的方块选择方法：

| 槽位接受什么 | 写法 |
| --- | --- |
| 一个指定端口 | `api.port("item_input_bus")` |
| 几个指定端口中的任意一个 | `api.anyOfPort("item_input_bus", "mmcr:item_output_bus")` |
| 某个注册族中指定方向的端口 | `api.anyOfPorts("mekanism:heat", api.recipeIO().INPUT)`；输出用 `OUTPUT`。 |
| 工厂控制器、并行控制器、智能接口、数据存储或网络接口 | 分别用 `factoryController()`、`parallelControllers()`、`smartInterface()`、`dataStorage()`、`networkInterface()`。 |

注意单复数：`anyOfPort` 接受一个或多个字符串 ID，无参调用抛 `IllegalArgumentException`。`port(Identifier)`、`anyOfPort(Identifier...)` 和接受底层谓词的 `anyOfPort` 重载不对 Rhino 开放。要合并不同条件，用 `api.anyOf(...)`：

```javascript
structure.set("A", api.anyOf(api.block("minecraft:stone_bricks"), api.anyOfHeatInput()))
```

Mekanism 的三类端口也可以按方向匹配：

| 端口族 | 仅输入 | 仅输出 |
| --- | --- | --- |
| 化学品 | `anyOfChemicalInput()` | `anyOfChemicalOutput()` |
| 放射性化学品 | `anyOfRadioactiveChemicalInput()` | `anyOfRadioactiveChemicalOutput()` |
| 热量 | `anyOfHeatInput()` | `anyOfHeatOutput()` |

物品、流体、能量和上表三类端口的 `Input()`、`Output()`、`Ports()` 方法都可以把前缀 `anyOf` 简写为 `any`。例如 `anyHeatInput()` 等价于 `anyOfHeatInput()`，`anyItemPorts()` 等价于 `anyOfItemPorts()`。升级总线也有别名 `anyUpgradeBus()`。

##### 合并端口谓词

以下方法分别返回同族输入和输出端口的并集。匹配按已注册的族 ID、方向和对应能力绑定收集可用于结构的端口，不按具体实现类或 ID 后缀判断；扩展 / 复合 / 联动端口只要声明匹配的族，也会被收集。Mekanism 自带端口仍需加载 Mekanism。

| 方法 | 匹配范围 |
| --- | --- |
| `anyOfItemPorts()` | 所有物品输入与输出端口。 |
| `anyOfFluidPorts()` | 所有流体输入与输出端口。 |
| `anyOfEnergyPorts()` | 所有能量输入与输出端口。 |
| `anyOfChemicalPorts()` | Mekanism 化学品输入与输出端口。 |
| `anyOfRadioactiveChemicalPorts()` | Mekanism 放射性化学品输入与输出端口。 |
| `anyOfHeatPorts()` | Mekanism 热量输入与输出端口。 |
| `ports()` | 所有具有有效族声明、可用于结构的已注册端口，包括扩展族；不是只收集内置物品、流体、能量等固定族。 |

```javascript
structure.set("P", api.anyOfItemPorts())
structure.set("A", api.ports())
```

源码：[端口族匹配实现（`6f9d7070`）](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/6f9d7070dcbddbd7556da6f0b8c56ff9a1814187/src/main/java/cn/howxu/mmcr/api/machine/definition/InterfacePredicates.java)。

##### `anyOfUpgradeBus() → BlockPredicate`

- **参数表**：无。
- **返回**：所有已注册升级总线的并集谓词。
- **抛出**：无。
- **默认值**：自动包含当前升级总线注册表中的成员。
- **示例**：

```javascript
structure.set("U", api.anyOfUpgradeBus())
```

##### `parallelControllers() → BlockPredicate`

- **参数表**：无。
- **返回**：所有等级的并行控制器并集谓词。
- **抛出**：无。
- **默认值**：包含当前注册的所有并行控制器等级。
- **示例**：

```javascript
structure.set("P", api.parallelControllers())
```

##### `smartInterface() → BlockPredicate`

- **参数表**：无。
- **返回**：匹配内置智能接口方块的谓词。
- **抛出**：无。
- **默认值**：通过延迟方块引用取得实际方块。
- **示例**：

```javascript
structure.set("S", api.smartInterface())
```

##### `dataStorage() → BlockPredicate`

- **参数表**：无。
- **返回**：匹配内置数据存储方块的谓词。
- **抛出**：无。
- **默认值**：通过延迟方块引用取得实际方块。
- **示例**：

```javascript
structure.set("D", api.dataStorage())
```

##### `factoryController() → BlockPredicate`

- **参数表**：无。
- **返回**：匹配内置工厂控制器方块的谓词。
- **抛出**：无。
- **默认值**：通过延迟方块引用取得实际方块。
- **示例**：

```javascript
structure.set("T", api.factoryController())
```

##### `networkInterface() → BlockPredicate`

- **参数表**：无。
- **返回**：匹配内置网络接口方块的谓词。
- **抛出**：无。
- **默认值**：通过延迟方块引用取得实际方块。
- **示例**：

```javascript
structure.set("N", api.networkInterface())
```

#### 端口等级与端口需求 {#port-requirements}

数量需求在结构成型前统计端口；等级需求要求结构中**至少存在一个同族、同方向且达到最低等级的端口**，并不是要求该族的每个端口都达到此等级。两种需求可同时配置，但都不会自动为结构模式添加端口安装位，仍需用 `set(...)` 绑定对应方块谓词。

##### `portRequirements(Map<String, Object> ranges) → PortRequirementSpec`

- **参数表**：`ranges`（`Map<String,Object>`）— 键为下表的端口族统计别名或具体端口种类 ID；值为单个数字表示最低数量，或 `[min, max]` 表示闭区间。
- **返回**：不可变端口数量需求对象。
- **抛出**：`IllegalArgumentException`：键为空白、值不是数字或二元数字数组、数字不是有限整数、超出 `int` 范围、数量为负或最大值小于最小值。
- **默认值**：空映射产生无端口数量要求的 `PortRequirementSpec.none()`。
- **示例**：

```javascript
const ports = api.portRequirements({
    item_input_bus: [1, 2],
    energy_input_hatch: 1,
    chemical_input_hatch: [1, 2],
    chemical_output_hatch_ultimate: 1,
    radioactive_chemical_input_hatch: 1,
    heat_output_hatch: [1, 1]
})
```

**内置端口族统计别名**

别名统计同族、同方向的端口总数，不区分具体型号或等级。

| 端口族 | 输入别名 | 输出别名 |
| --- | --- | --- |
| 物品 | `item_input_bus` | `item_output_bus` |
| 流体 | `fluid_input_hatch` | `fluid_output_hatch` |
| 能量 | `energy_input_hatch` | `energy_output_hatch` |
| Mekanism 普通化学品 | `chemical_input_hatch` | `chemical_output_hatch` |
| Mekanism 放射性化学品 | `radioactive_chemical_input_hatch` | `radioactive_chemical_output_hatch` |
| Mekanism 热量 | `heat_input_hatch` | `heat_output_hatch` |

物品、流体别名也计入具有对应族声明的复合端口、扩展端口和 AE2 接口；能量别名也计入扩展能量仓与 Applied Flux 接口。普通化学品与放射性化学品分开统计，输入与输出分开统计。一个复合端口可分别为物品、流体各贡献 1 个计数。

**具体端口种类 ID（该提交提供的完整列表）**

具体 ID 只统计该型号。下表所有 ID 均不带 `mmcr:` 命名空间；联动端口只有在相应 Mod 加载并注册后才有可统计的方块。

| 型号 | 输入 ID | 输出 ID |
| --- | --- | --- |
| 普通物品 | `item_input_bus_tiny`、`item_input_bus_small`、`item_input_bus`、`item_input_bus_reinforced`、`item_input_bus_big`、`item_input_bus_huge`、`item_input_bus_ludicrous` | `item_output_bus_tiny`、`item_output_bus_small`、`item_output_bus`、`item_output_bus_reinforced`、`item_output_bus_big`、`item_output_bus_huge`、`item_output_bus_ludicrous` |
| 普通流体 | `fluid_input_hatch_tiny`、`fluid_input_hatch_small`、`fluid_input_hatch`、`fluid_input_hatch_reinforced`、`fluid_input_hatch_big`、`fluid_input_hatch_huge`、`fluid_input_hatch_ludicrous`、`fluid_input_hatch_vacuum` | `fluid_output_hatch_tiny`、`fluid_output_hatch_small`、`fluid_output_hatch`、`fluid_output_hatch_reinforced`、`fluid_output_hatch_big`、`fluid_output_hatch_huge`、`fluid_output_hatch_ludicrous`、`fluid_output_hatch_vacuum` |
| 普通能量 | `energy_input_hatch_tiny`、`energy_input_hatch_small`、`energy_input_hatch`、`energy_input_hatch_reinforced`、`energy_input_hatch_big`、`energy_input_hatch_huge`、`energy_input_hatch_ludicrous`、`energy_input_hatch_ultimate` | `energy_output_hatch_tiny`、`energy_output_hatch_small`、`energy_output_hatch`、`energy_output_hatch_reinforced`、`energy_output_hatch_big`、`energy_output_hatch_huge`、`energy_output_hatch_ludicrous`、`energy_output_hatch_ultimate` |
| 扩展物品 | `extended_item_input_bus_basic`、`extended_item_input_bus_advanced`、`extended_item_input_bus_reinforced`、`extended_item_input_bus_ultimate` | `extended_item_output_bus_basic`、`extended_item_output_bus_advanced`、`extended_item_output_bus_reinforced`、`extended_item_output_bus_ultimate` |
| 扩展流体 | `extended_fluid_input_hatch_basic`、`extended_fluid_input_hatch_advanced`、`extended_fluid_input_hatch_reinforced`、`extended_fluid_input_hatch_ultimate` | `extended_fluid_output_hatch_basic`、`extended_fluid_output_hatch_advanced`、`extended_fluid_output_hatch_reinforced`、`extended_fluid_output_hatch_ultimate` |
| 扩展能量 | `extended_energy_input_hatch_reinforced`、`extended_energy_input_hatch_ultimate` | `extended_energy_output_hatch_reinforced`、`extended_energy_output_hatch_ultimate` |
| 普通复合 | `combined_input_basic`、`combined_input_advanced`、`combined_input_reinforced`、`combined_input_ultimate` | `combined_output_basic`、`combined_output_advanced`、`combined_output_reinforced`、`combined_output_ultimate` |
| 扩展复合 | `extended_combined_input_advanced`、`extended_combined_input_reinforced`、`extended_combined_input_ultimate` | `extended_combined_output_advanced`、`extended_combined_output_reinforced`、`extended_combined_output_ultimate` |
| Mekanism 普通化学品 | `chemical_input_hatch_basic`、`chemical_input_hatch_advanced`、`chemical_input_hatch_elite`、`chemical_input_hatch_ultimate` | `chemical_output_hatch_basic`、`chemical_output_hatch_advanced`、`chemical_output_hatch_elite`、`chemical_output_hatch_ultimate` |
| Mekanism 放射性化学品 | `radioactive_chemical_input_hatch` | `radioactive_chemical_output_hatch` |
| Mekanism 热量 | `heat_input_hatch` | `heat_output_hatch` |
| AE2 接口 | `ae2_me_input_interface`、`ae2_me_stocking_input_interface` | `ae2_me_output_interface`、`ae2_me_async_output_interface` |
| Applied Flux 接口（需要 AE2 与 Applied Flux） | `appflux_me_flux_input_interface` | `appflux_me_flux_output_interface` |

AE2 另有 `ae2_me_pattern_interface`，同一个端口提供物品、流体的输入与返回输出族声明，因此可计入这四个方向别名。

注意普通物品、流体、能量的 `normal` 型号使用不带后缀的 ID，如 `item_input_bus`，没有 `item_input_bus_normal`。这些无后缀 ID 同时是族别名，因此在数量需求中会统计整个族，不能用它单独限定 `normal` 型号的数量。

键按字符串**区分大小写、不会去除空格、不会解析命名空间或通配符**。构建时只检查键非空白，不检查是否已注册；拼错或使用 `mmcr:item_input_bus` 等未被统计的键时，实际数量为 0，正数下限会让结构成型失败。附属 Mod 新增的端口种类 ID / 统计别名也可使用，以其实际注册声明为准。`upgrade_bus_*`、`parallel_controller_*`、`factory_controller`、`smart_interface`、`data_storage`、`network_interface` 不是这里统计的 IO 端口。

数值 `0` 表示不设数量下限，也不设上限；要禁止某类端口，使用 `[0, 0]`。`[n, n]` 表示恰好 `n` 个。

##### `portTierRequirements(List<String> minimums) → PortTierRequirementSpec`

- **参数表**：`minimums`（`List<String>`）— 每项为一条最低等级表达式；内置族沿用下表写法，扩展族可用 `注册别名>=N` 或 `namespace:family@input>=N` / `namespace:family@output>=N`。
- **返回**：不可变端口最低等级需求对象，与 Java 公共层的 `PortTierLimits.parse(...)` 共用解析器。
- **抛出**：`IllegalArgumentException`：格式或等级无效、族或方向未注册、别名对应多个不同族或方向。
- **默认值**：空列表返回 `PortTierRequirementSpec.none()`。
- **示例**：

```javascript
const tiers = api.portTierRequirements([
    "item_input_bus>=normal",
    "energy_input_hatch>=small",
    "chemical_input_hatch>=advanced",
    "chemical_output_hatch>=ultimate",
    "radioactive_chemical_input_hatch",
    "heat_output_hatch"
])
```

**内置族的写法与等级**

`<tier>` 是占位符，必须替换为该行列出的一个等级；等级按从低到高排列。

| 端口族与方向 | 字符串写法 | `<tier>` 的全部可选值 |
| --- | --- | --- |
| 物品输入 | `item_input_bus>=<tier>` | `tiny`、`small`、`normal`、`reinforced`、`big`、`huge`、`ludicrous` |
| 物品输出 | `item_output_bus>=<tier>` | `tiny`、`small`、`normal`、`reinforced`、`big`、`huge`、`ludicrous` |
| 流体输入 | `fluid_input_hatch>=<tier>` | `tiny`、`small`、`normal`、`reinforced`、`big`、`huge`、`ludicrous`、`vacuum` |
| 流体输出 | `fluid_output_hatch>=<tier>` | `tiny`、`small`、`normal`、`reinforced`、`big`、`huge`、`ludicrous`、`vacuum` |
| 能量输入 | `energy_input_hatch>=<tier>` | `tiny`、`small`、`normal`、`reinforced`、`big`、`huge`、`ludicrous`、`ultimate` |
| 能量输出 | `energy_output_hatch>=<tier>` | `tiny`、`small`、`normal`、`reinforced`、`big`、`huge`、`ludicrous`、`ultimate` |
| Mekanism 普通化学品输入 | `chemical_input_hatch>=<tier>` | `basic`、`advanced`、`elite`、`ultimate` |
| Mekanism 普通化学品输出 | `chemical_output_hatch>=<tier>` | `basic`、`advanced`、`elite`、`ultimate` |
| Mekanism 放射性化学品输入 | `radioactive_chemical_input_hatch` | 无等级参数，不写 `>=`。 |
| Mekanism 放射性化学品输出 | `radioactive_chemical_output_hatch` | 无等级参数，不写 `>=`。 |
| Mekanism 热量输入 | `heat_input_hatch` | 无等级参数，不写 `>=`。 |
| Mekanism 热量输出 | `heat_output_hatch` | 无等级参数，不写 `>=`。 |

内置别名必须按表中小写字符串精确匹配；命名等级**不区分大小写**，如 `chemical_input_hatch>=ADVANCED` 有效。解析不会去除空格，不支持通配符或其他比较符（如 `>`、`<=`、`=`）。有等级的八种写法必须且只能包含一个 `>=`，不能省略等级；四种无等级写法不能追加 `>=any` 或 `>=ultimate`。

**已注册扩展族**

扩展族不需要加入内置分类枚举，按族声明的 ID 和方向解析。以下假设附属 Mod 已注册输入族 `example:shard`，统计别名为 `shard_in`；这不是 MMCR 内置族，未注册时不能照抄运行：

```javascript
const byAlias = api.portTierRequirements(["shard_in>=3"])
const byId = api.portTierRequirements(["example:shard@input>=3"])
// 两者表达相同需求：至少有一个 shard 输入端口的检测等级达到 3。
structure.portTierRequirements(byId)
```

- 别名按注册声明精确匹配；带命名空间的写法为 `族ID@方向`，不是具体方块或端口种类 ID，方向只接受小写 `input` / `output`。
- 扩展族使用数字最低检测等级 `N`，范围为 `0` 到 `2147483647`，必须写作 `0`、`3` 等规范十进制整数；`03`、`+3`、负数、小数均无效。检测等级数值越大越高，实际等级必须 `>= N`，不能据此推断容量。
- 注册别名和带方向的族 ID 必须已存在于当前端口注册表；不存在的族或方向在创建需求时就会被拒绝。一个别名若指向多个不同族或方向，会因歧义被拒绝；同族同方向的多个型号共用一个别名不算歧义。
- 带命名空间的写法也可定位已注册的内置族，但仍遵守该族的命名等级或无等级规则，不能把内置等级换成数字。上表历史别名不依赖联动端口是否已注册，因此 Mekanism 未加载时仍可构造这些内置需求。

例如 `chemical_input_hatch>=normal`、`chemical_input_hatch_basic>=basic`、`chemical_input_hatch`、`heat_input_hatch>=ultimate`、`radioactive_chemical_input_hatch>=any`、`item_input_bus >= normal` 都会抛出异常。具体型号 ID 不会自动成为等级别名；数量需求允许的键不能直接当作等级表达式左侧使用，除非它本身也是已注册的族别名。

需求条目通过 `requirements()` 读取；`category()` 现在还可能为 `CUSTOM`，应使用 `familyId()` 区分具体扩展族。这里的 `familyId()` 返回底层 `Identifier`，Java 公共层的 `PortTierLimits.RequirementView.familyId()` 则返回 `String`。

等级比较使用族声明的检测等级，扩展 / 复合 / 联动端口也可凭对应族声明满足需求，不按端口 ID 的后缀推断等级。化学品 `basic`、`advanced`、`elite`、`ultimate` 对应检测等级 2、3、4、5；放射性化学品与热量需求仅检查族和方向，不提供等级选择，普通化学品即使达到 `ultimate` 也不能代替放射性化学品端口。

列表中的每项都必须满足，但不会分别占用一个端口：同一个端口可以满足多项兼容的需求。需要至少两个端口时仍应配合 `portRequirements`。Mekanism 未加载时仍能创建这些需求对象，但没有对应端口可满足它们，结构无法通过相应成型校验。

##### 端口等级与存在性快捷工厂 {#mekanism-等级与存在性快捷工厂}

`KubeJSApi` 和三个构建器 `MachineBuilderJS`、`MachineStructureBuilderJS`、`MachineStructureStageBuilderJS` 都提供下表的快捷方法。返回值是 `PortTierRequirementSpec`，传给 `portTierRequirements(...)`，不能传给 `set(...)` 当方块谓词使用。带参数的方法按各自端口族的等级表解析；无参数方法只要求对应族和方向的端口存在。

| 方法 | 等价的 `portTierRequirements` 项 |
| --- | --- |
| `itemInputTier(String id)` / `itemOutputTier(String id)` | `item_input_bus>=<tier>` / `item_output_bus>=<tier>` |
| `fluidInputTier(String id)` / `fluidOutputTier(String id)` | `fluid_input_hatch>=<tier>` / `fluid_output_hatch>=<tier>` |
| `energyInputTier(String id)` / `energyOutputTier(String id)` | `energy_input_hatch>=<tier>` / `energy_output_hatch>=<tier>` |
| `chemicalInputTier(String id)` | `chemical_input_hatch>=<tier>` |
| `chemicalOutputTier(String id)` | `chemical_output_hatch>=<tier>` |
| `radioactiveChemicalInputTier()` | `radioactive_chemical_input_hatch` |
| `radioactiveChemicalOutputTier()` | `radioactive_chemical_output_hatch` |
| `heatInputTier()` | `heat_input_hatch` |
| `heatOutputTier()` | `heat_output_hatch` |

```javascript
structure.portTierRequirements(api.chemicalInputTier("advanced"))
// 同样也可以在阶段回调中：
// stage.portTierRequirements(stage.heatOutputTier())
```

源码：[KubeJS 入口](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/8f64dbebc/src/main/java/cn/howxu/mmcr/compat/kubejs/KubeJSApi.java)、[共用表达式解析器](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/6f9d7070dcbddbd7556da6f0b8c56ff9a1814187/src/main/java/cn/howxu/mmcr/api/machine/definition/PortTiers.java)、[等级匹配规则](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/6f9d7070dcbddbd7556da6f0b8c56ff9a1814187/src/main/java/cn/howxu/mmcr/api/machine/PortTierRequirementSpec.java)、[注册族解析与校验测试](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/6f9d7070dcbddbd7556da6f0b8c56ff9a1814187/src/test/java/cn/howxu/mmcr/api/machine/PortTierRequirementSpecTest.java)。

#### 配方输入输出

以下工厂创建 Java IO 声明，不会单独注册配方。需求与 `CustomRecipeIo` 可加入自定义 tick 的 `MachineIoPlan`，也可交给编程式 `MachineRecipeBuilderJS`；`MachineIngredient` 交给其 `inputs` / `addInput`。数据驱动配方的 `requirements([...])` 可将 `MachineRequirement` 编码成 JSON；`MachineIngredient` 和 `CustomRecipeIo` 不能直接当成需求列表项。

门面的物品/流体数量（包括 `fluidStack` 和相应 Requirement 工厂）经 `MachineOutput.recipeStackAmount(long)`：**小于 1 立即拒绝，大于 `Integer.MAX_VALUE` 饱和到该上限**。`int` 重载委托到 `long` 重载。这不是 FE/t 或化学品 `long` 数量的通用限制，后两者使用各自模型与校验。

以下 [`KubeJSApi` 工厂](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/6958be1c356961684faa22057ce16a40cd6b4245/src/main/java/cn/howxu/mmcr/compat/kubejs/KubeJSApi.java)中，省略 `consumeChance` 或 `chance` 都等价于传 `1`。物品和流体的概率低于 `0` 时按 `0` 处理，高于 `1` 或为 `NaN` 时按 `1` 处理。化学品概率越界则会报错。

##### `itemInput(String itemId, long count) → MachineIngredient`

- **参数表**：`itemId`（`String`）— 物品 ID；`count`（`long`）— 输入数量。另有 `int` 数量重载。
- **返回**：具体物品输入，消耗概率为 `1`，不限制物品组件。
- **抛出**：`IllegalArgumentException`：物品未知、ID 无效或数量小于 1。
- **示例**：

```javascript
const ingredient = api.itemInput("minecraft:iron_ingot", 1)
```

##### `itemInput(String itemId, long count, float consumeChance) → MachineIngredient`

- **参数表**：前两个参数同上；`consumeChance`（`float`）— 消耗概率。传 `0` 时仍须匹配物品，但不消耗。
- **返回**：物品 `MachineIngredient`，按指定概率消耗。
- **抛出**：同上。
- **示例**：

```javascript
const ingredient = api.itemInput("minecraft:iron_ingot", 1, 0.5)
```

##### `tagInput(String tagId, long count) → MachineIngredient`

- **参数表**：`tagId`（`String`）— 物品标签 ID；`count`（`long`）— 数量。另有 `int` 数量重载。
- **返回**：按标签匹配物品，消耗概率为 `1`，不限制物品组件。
- **抛出**：标签 ID 无效、标签不存在或数量小于 1 时查找或构造失败；当前物品注册表不可用时抛 `IllegalStateException`。
- **示例**：

```javascript
const ingredient = api.tagInput("c:ingots/iron", 1)
```

##### `tagInput(String tagId, long count, float consumeChance) → MachineIngredient`

- **参数表**：前两个参数同上；`consumeChance`（`float`）— 消耗概率。
- **返回**：按标签匹配的物品输入，按指定概率消耗。
- **抛出**：同上。
- **示例**：

```javascript
const ingredient = api.tagInput("c:ingots/iron", 1, 0.5)
```

##### `fluidInput(String fluidId, long amount) → MachineIngredient`

- **参数表**：`fluidId`（`String`）— 流体 ID；`amount`（`long`）— 流体数量。另有 `int` 重载。
- **返回**：流体输入 `MachineIngredient`。
- **抛出**：`IllegalArgumentException`：流体 ID 无效或未注册。
- **默认值**：无。
- **示例**：

```javascript
const water = api.fluidInput("minecraft:water", 1000)
```

##### `fluidStack(String fluidId, long amount) → FluidStack`

- **参数表**：`fluidId`（`String`）— 流体 ID；`amount`（`long`）— 栈数量。另有 `int` 重载。
- **返回**：NeoForge `FluidStack`，可传给编程式配方构建器的流体输出列表。
- **抛出**：`IllegalArgumentException`：流体 ID 无效或未注册。
- **默认值**：无。
- **示例**：

```javascript
const output = api.fluidStack("minecraft:lava", 250)
```

##### `chemicalInput(String chemicalId, long amount) → CustomRecipeIo`

- **参数表**：`chemicalId`（`String`）— 化学品 ID；`amount`（`long`）— 输入数量。
- **返回**：`mekanism:chemical` 输入 IO，使用具体化学品 ID，默认完全消耗。
- **抛出**：`IllegalArgumentException`：ID 为空、格式无效，或化学品 payload 不符合 codec。
- **示例**：

```javascript
const oxygen = api.chemicalInput("mekanism:oxygen", 1000)
```

##### `chemicalInput(String chemicalId, long amount, double consumeChance) → CustomRecipeIo`

- **参数表**：前两个参数同上；`consumeChance`（`double`）— 输入消耗概率。
- **返回**：带 `consume_chance` 的 `mekanism:chemical` 输入 IO。
- **抛出**：`IllegalArgumentException`：ID 无效，或 payload 校验失败。
- **示例**：

```javascript
const oxygen = api.chemicalInput("mekanism:oxygen", 1000, 0.5)
```

##### `chemicalTagInput(String tagId, long amount) → CustomRecipeIo`

- **参数表**：`tagId`（`String`）— 化学品标签 ID；`amount`（`long`）— 每种匹配化学品的输入数量。
- **返回**：按标签匹配化学品的 `mekanism:chemical` 输入 IO，默认完全消耗。
- **抛出**：`IllegalArgumentException`：标签 ID 为空或格式无效，或 payload 校验失败。
- **示例**：

```javascript
const fuel = api.chemicalTagInput("mekanism:fuels", 1000)
```

##### `chemicalTagInput(String tagId, long amount, double consumeChance) → CustomRecipeIo`

- **参数表**：前两个参数同上；`consumeChance`（`double`）— 输入消耗概率。
- **返回**：带 `consume_chance` 的标签化学品输入 IO。
- **抛出**：`IllegalArgumentException`：标签 ID 无效，或 payload 校验失败。
- **示例**：

```javascript
const fuel = api.chemicalTagInput("mekanism:fuels", 1000, 0.5)
```

##### `chemicalOutput(String chemicalId, long amount) → CustomRecipeIo`

- **参数表**：`chemicalId`（`String`）— 化学品 ID；`amount`（`long`）— 输出数量。
- **返回**：`mekanism:chemical` 输出 IO，产出概率为 `1`。必须使用具体化学品 ID，不能使用标签。
- **抛出**：`IllegalArgumentException`：ID 无效，或 payload 校验失败。
- **示例**：

```javascript
const hydrogen = api.chemicalOutput("mekanism:hydrogen", 500)
```

##### `chemicalOutput(String chemicalId, long amount, double chance) → CustomRecipeIo`

- **参数表**：前两个参数同上；`chance`（`double`）— 产出概率，必须为 `0` 到 `1` 之间的有限数。
- **返回**：按指定概率产出具体化学品的 `mekanism:chemical` 输出 IO。
- **抛出**：`IllegalArgumentException`：ID 无效、概率越界或 payload 校验失败。
- **示例**：

```javascript
const hydrogen = api.chemicalOutput("mekanism:hydrogen", 500, 0.75)
```

##### `heatTemperatureInput(double temperature) → CustomRecipeIo`

- **参数表**：`temperature`（`double`）— 所需最低温度，单位为 K。
- **返回**：`mekanism:temperature` 输入 IO。
- **抛出**：`IllegalArgumentException`：温度不是非负有限数，或 payload 校验失败。
- **示例**：

```javascript
const temperature = api.heatTemperatureInput(1000)
```

##### `heatOutput(double heat) → CustomRecipeIo`

- **参数表**：`heat`（`double`）— 输出热量值。
- **返回**：`mekanism:heat` 输出 IO。
- **抛出**：`IllegalArgumentException`：热量不是非负有限数，或 payload 校验失败。
- **示例**：

```javascript
const heat = api.heatOutput(250)
```

##### `energyInput(long fePerTick) → MachineIngredient`

- **参数表**：`fePerTick`（`long`）— 每 tick 输入的 FE 数量。
- **返回**：能量输入 `MachineIngredient`。
- **抛出**：负数会在配方构建校验时被拒绝。
- **默认值**：无。
- **示例**：

```javascript
const energy = api.energyInput(32)
```

##### `energyOutput(long fePerTick) → MachineIngredient`

- **参数表**：`fePerTick`（`long`）— 每 tick 输出的 FE 数量。
- **返回**：方向为 `OUTPUT` 的能量 `MachineIngredient`。
- **抛出**：负数会在配方构建校验时被拒绝。
- **默认值**：无。
- **示例**：

```javascript
const energy = api.energyOutput(8)
```

##### `energyRequirement(RecipeModifier.IOType io, long fePerTick) → MachineRequirement`

- **参数表**：`io`（`RecipeModifier.IOType`）— 使用 `api.recipeIO().INPUT` 或 `OUTPUT`；`fePerTick`（`long`）— 每 tick FE 数量。
- **返回**：可加入 `MachineIoPlan` 或编程式配方 `requirements` 的能量需求。
- **校验**：门面直接构造 `EnergyRequirement`，数量校验由后续配方/运行时执行负责。
- **默认值**：`EnergyRequirement` 构造器把 `null` 方向规范化为 `INPUT`。
- **示例**：

```javascript
const requirement = api.energyRequirement(api.recipeIO().INPUT, 32)
```

##### `customRecipeIo(String typeId, RecipeModifier.IOType io, JsonElement payload) → CustomRecipeIo`

- **参数表**：`typeId`（`String`）— 已注册的需求/输出类型 ID；`io`（`RecipeModifier.IOType`）— 输入或输出方向；`payload`（`JsonElement`）— 该类型 codec 接受的 JSON 数据。
- **返回**：经过注册表和 codec 校验的 `CustomRecipeIo`。
- **抛出**：`IllegalArgumentException`：类型未注册、方向或 payload 不符合类型 codec。
- **默认值**：无。
- **示例**：

```javascript
const payload = { type: "neoforge:energy", io: "input", fe_per_tick: 12 }
const custom = api.customRecipeIo("neoforge:energy", api.recipeIO().INPUT, payload)
```

##### `itemOutputRequirement(String itemId, long count) → MachineRequirement`

- **参数表**：`itemId`（`String`）— 物品 ID；`count`（`long`）— 输出数量。另有 `int` 数量重载。
- **返回**：物品输出需求，产出概率为 `1`，不带组件谓词。
- **抛出**：`IllegalArgumentException`：物品未知、ID 无效或数量小于 1。
- **示例**：

```javascript
const output = api.itemOutputRequirement("minecraft:iron_nugget", 10)
```

##### `itemOutputRequirement(String itemId, long count, float chance) → MachineRequirement`

- **参数表**：前两个参数同上；`chance`（`float`）— 产出概率。
- **返回**：按指定概率产出的物品需求，不带组件谓词。
- **抛出**：同上。
- **示例**：

```javascript
const output = api.itemOutputRequirement("minecraft:iron_nugget", 10, 0.5)
```

##### `itemOutputRequirementWithComponents(String itemId, long count, JsonElement components) → MachineRequirement`

- **参数表**：`itemId`（`String`）— 物品 ID；`count`（`long`）— 输出数量；`components`（`JsonElement`）— `DataComponentPredicateSet` codec 的 JSON。另有 `int` 数量重载。
- **返回**：带 `DataComponentPredicateSet` 的物品输出需求，产出概率为 `1`。`ItemRequirement.resolvedStack()` 在栈副本上应用能解码的精确组件值，非精确谓词不自动变成具体组件。
- **抛出**：`IllegalArgumentException` 或 codec 异常：物品未知、组件 JSON 无法解析或数量非法。
- **示例**：

```javascript
const output = api.itemOutputRequirementWithComponents(
    "minecraft:iron_sword", 1, { "minecraft:repair_cost": 2 }
)
```

##### `itemOutputRequirementWithComponents(String itemId, long count, JsonElement components, float chance) → MachineRequirement`

- **参数表**：前三个参数同上；`chance`（`float`）— 产出概率。
- **返回**：按指定概率产出的物品需求，组件解析规则同上。
- **抛出**：同上。
- **示例**：

```javascript
const output = api.itemOutputRequirementWithComponents(
    "minecraft:iron_sword", 1, { "minecraft:repair_cost": 2 }, 0.5
)
```

##### `itemInputRequirement(String itemId, long count) → MachineRequirement`

- **参数表**：`itemId`（`String`）— 物品 ID；`count`（`long`）— 输入数量。另有 `int` 重载。
- **返回**：方向为输入的物品需求，消耗概率为 `1`。
- **抛出**：`IllegalArgumentException`：物品未知、ID 无效或数量小于 1。
- **默认值**：无组件谓词，完全消耗。
- **示例**：

```javascript
const input = api.itemInputRequirement("minecraft:iron_ingot", 1)
```

##### `fluidInputRequirement(String fluidId, long amount) → MachineRequirement`

- **参数表**：`fluidId`（`String`）— 流体 ID；`amount`（`long`）— 输入量。另有 `int` 重载。
- **返回**：方向为输入的流体需求。
- **抛出**：`IllegalArgumentException`：流体未知、ID 无效或数量小于 1。
- **默认值**：无。
- **示例**：

```javascript
const input = api.fluidInputRequirement("minecraft:water", 1000)
```

##### `fluidOutputRequirement(String fluidId, long amount) → MachineRequirement`

- **参数表**：`fluidId`（`String`）— 流体 ID；`amount`（`long`）— 输出量。另有 `int` 数量重载。
- **返回**：流体输出需求，产出概率为 `1`。
- **抛出**：`IllegalArgumentException`：流体未知、ID 无效或数量小于 1。
- **示例**：

```javascript
const output = api.fluidOutputRequirement("minecraft:lava", 250)
```

##### `fluidOutputRequirement(String fluidId, long amount, float chance) → MachineRequirement`

- **参数表**：前两个参数同上；`chance`（`float`）— 产出概率。
- **返回**：按指定概率产出的流体需求。
- **抛出**：同上。
- **示例**：

```javascript
const output = api.fluidOutputRequirement("minecraft:lava", 250, 0.5)
```

#### 修饰符与等级

##### `modifier(String target, String scope, double value, String operation, boolean chance) → MachineModifier.Numeric`

- **参数表**：`target`（`String`）— `duration`、`energy`、`chemical`、`heat`、`output`、`parallelism`、`factory_threads` 或仅为兼容保留的 `recipe_threads`；`scope`（`String`）— 该目标对应的 `input`、`output`、`machine` 或 `recipe` 作用域；`value`（`double`）— 修饰数值；`operation`（`String`）— `add`、`multiply`、`subtract`、`divide` 或 `add_ratio`；`chance`（`boolean`）— 是否作用于输出 / 化学品概率。
- **返回**：数值型机器修饰项。
- **抛出**：`IllegalArgumentException`：目标与作用域不匹配、操作未知、数值非有限，或目标不支持 `chance`。
- **默认值**：无；`target` 和 `scope` 必须提供。
- **示例**：

```javascript
const modifier = api.modifier("duration", "input", 0.5, "multiply", false)
```

`add_ratio` 的操作数是原始基础值的比例。对同一目标、作用域和概率/数量标志，结果为 `(基础值 + 固定加减总量 + 基础值 × 相对量总和) × 乘除因子`，再按目标取整或限制范围。例：基础耗时 100 tick、`add` 20、`add_ratio` −0.1、`multiply` 2，得到 220 tick，不是 216 tick。

多个倍率连乘即使溢出，零倍率仍能把乘积归零，不受它放在最前还是最后影响；加减后的值本身为 0 时也不会因乘上溢出的倍率变成 `NaN`。配方耗时随后仍受最小 1 tick 限制。见[耗时边界测试](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/e79ff5897708b9f7318b386078a1f3b243a3eb6a/src/test/java/cn/howxu/mmcr/api/recipe/EffectiveRecipeResolverTest.java)。

数值目标与作用域对应关系：`duration` / `energy` / `chemical` / `heat` 使用 `input`；`output` 使用 `output`；`parallelism` / `factory_threads` 使用 `machine`；旧目标 `recipe_threads` 仍使用 `recipe`，但合法声明不再改变配方线程配额。例如 `api.modifier("recipe_threads", "recipe", 3, "add", false)` 不会让配额从 1 变成 4。`factory_threads` 仍可调整工厂总线程数，`parallelism` 仍可调整单次执行的并行份数。`chemical` 支持 `chance`，`heat` 不支持。`parallelized` 是布尔目标，使用下方的布尔重载。

##### `modifier(String target, String scope, boolean value) → MachineModifier.Parallelized`

- **参数表**：`target` 必须是 `parallelized`，`scope` 必须是 `recipe`；`value`（`boolean`）— 是否启用配方并行。
- **返回**：布尔型并行设置修饰项。
- **抛出**：`IllegalArgumentException`：目标或作用域不是 `parallelized` / `recipe`。
- **示例**：

```javascript
const parallelized = api.modifier("parallelized", "recipe", true)
```

##### `modifierDefinition(List<MachineModifier> modifiers) → ModifierDefinition`

- **参数表**：`modifiers`（`List<MachineModifier>`）— 数值修饰和 / 或并行设置修饰列表。
- **返回**：可传给 `registerModifier` 的不可变 `ModifierDefinition`。
- **抛出**：列表为 `null` 时按空列表处理；列表中的 `null` 元素会被拒绝。
- **默认值**：`null` 列表在公共记录中按空列表处理；脚本应显式传数组。
- **示例**：

```javascript
const definition = api.modifierDefinition([
    api.modifier("duration", "input", 0.75, "multiply", false)
])
```

##### `modifierUse(String modifierId, BlockPredicate replacement) → ModifierUse`

- **参数表**：`modifierId`（`String`）— 结构提交时须已注册且被机器允许的修饰器 ID；`replacement`（内部 `BlockPredicate`）— 使用修饰器时允许替换的方块谓词。
- **返回**：结构要求中的 `ModifierUse`。
- **抛出**：`IllegalArgumentException`：ID 无效；传入的 `any()` 不能作为修饰器替换谓词；替换对象为空或结构形态无法转换。
- **默认值**：无。
- **示例**：

```javascript
const use = api.modifierUse("example:speed", api.block("minecraft:diamond_block"))
structure.modifier("M", use)
```

##### `levelRequirement(String typeId, String levelId) → LevelRequirement`

- **参数表**：`typeId`（`String`）— 等级类型 ID；`levelId`（`String`）— 具体等级 ID。
- **返回**：绑定类型和等级的配方等级要求。
- **抛出**：`IllegalArgumentException`：类型未注册、等级未注册或等级属于另一个类型。若 `typeId` / `levelId` 解析为非法 `Identifier` 字符串（无法用 `:` 拆出命名空间与路径），`Identifier.parse(...)` 抛 `IllegalArgumentException`。
- **默认值**：无。
- **示例**：

```javascript
const requirement = api.levelRequirement("example:coil", "example:coil_iron")
```

##### `stageRequirement(int minStage) → StageRequirement`

- **参数表**：`minStage`（`int`）— 最低结构阶段，范围为 1 到 64。
- **返回**：输入方向的结构阶段需求，可传给 `MachineRecipeBuilderJS.addRequirement(...)`。
- **抛出**：`IllegalArgumentException`：`minStage` 小于 1 或大于 64。
- **示例**：

```javascript
const requirement = api.stageRequirement(2)
```

##### 环境需求工厂

用 `const api = MMCR.getAPI()` 取得 [`KubeJSApi`](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/5150907b6f716eb236474bb4cb3c226918100822/src/main/java/cn/howxu/mmcr/compat/kubejs/KubeJSApi.java)。这些方法只构造需求，不会把它加进配方。把返回值传给 `.addRequirement(...)`，或直接在配方上调用[同名快捷方法](#environment-requirements)。

| 方法 | 返回类型 |
| --- | --- |
| `dimensionRequirement(Object values)` / `dimensionRequirement(Object values, boolean blacklist)` | `DimensionRequirement` |
| `biomeRequirement(Object values)` / `biomeRequirement(Object values, boolean blacklist)` | `BiomeRequirement` |
| `positionRequirement(Map<String, String> axes)` | `PositionRequirement` |
| `weatherRequirement(Object values)` / `weatherRequirement(Object values, boolean blacklist)` | `WeatherRequirement` |
| `timeRequirement(Object intervals)` | `TimeRequirement` |

`values` 和 `intervals` 接受单个字符串或非空字符串数组；`axes` 只接受 `x`、`y`、`z` 键，例如 `{ y: "[64,)" }`。省略 `blacklist` 时为 `false`。

##### `levelSlot(String typeId) → LevelSlot`

- **参数表**：`typeId`（`String`）— 已注册的等级类型 ID。
- **返回**：可在结构字符上使用的等级槽位。
- **抛出**：`IllegalArgumentException`：等级类型未注册。
- **默认值**：无。
- **示例**：

```javascript
structure.set("L", api.levelSlot("example:coil"))
```

#### 智能接口

##### `smartInterfaceInput(String type, float value) → SmartInterfaceRequirement`

固定值输入。`api.smartInterfaceInput("temperature", 10)` 等价于 `api.smartInterfaceInput("temperature", 10, 10)`；只有接口值等于 10 时才匹配。

##### `smartInterfaceInput(String type, float min, float max) → SmartInterfaceRequirement`

- **参数表**：`type`（`String`）— 机器定义中的智能接口类型；`min`（`float`）— 最低输入值；`max`（`float`）— 最高输入值。
- **返回**：范围输入需求。
- **抛出**：智能接口需求构造器会在范围无效或类型为空时抛异常。
- **默认值**：无。
- **示例**：

```javascript
const requirement = api.smartInterfaceInput("temperature", 10, 50)
```

##### `smartInterfaceOutput(String type, float value) → SmartInterfaceRequirement`

- **参数表**：`type`（`String`）— 智能接口类型；`value`（`float`）— 要求的输出值。
- **返回**：固定值输出需求。
- **抛出**：智能接口需求构造器会在类型或数值无效时抛异常。
- **默认值**：无。
- **示例**：

```javascript
const requirement = api.smartInterfaceOutput("mode", 2)
```

#### 自定义与网络

##### `networkInterfaces(MachineBehaviorContext context) → List<NetworkInterfaceReference>`

- **参数表**：`context`（`MachineBehaviorContext`）— 当前机器行为回调上下文。
- **返回**：当前成型机器可见的网络接口引用列表，按方块位置 `(x, y, z)` 升序排序；未成型、`context` 不在 `ServerLevel` 上或没有网络接口时返回空列表。
- **抛出**：`NullPointerException("context")`：上下文为空；其他错误由 MMCR 主线程同步获取。
- **默认值**：没有接口时返回空列表。
- **示例**：

```javascript
machine.tickBehavior(behavior => behavior.serverTick(ctx => {
    const interfaces = api.networkInterfaces(ctx)
}))
```

##### `sendRequest(NetworkInterfaceReference source, MachineReference target, String requestId, Object body) → void`

- **参数表**：`source`（`NetworkInterfaceReference`）— 发起请求的接口；`target`（`MachineReference`）— 目标机器引用；`requestId`（`String`）— 请求处理器 ID；`body`（`Object`）— 可转换为字符串键映射的脚本对象。
- **返回**：无；请求交给 MMCR 网络系统异步传递，由目标机器在下一个 tick 触发 `requestProcess(requestId, ...)`。
- **抛出**：`NullPointerException("source"/"target"/"body")` 或 `IllegalArgumentException("requestId must not be blank")`：任一入参为空；目标不在 `source` 的连接表中时抛 `IllegalArgumentException("Target is not connected to the source interface")`；`body` 必须能转为字符串键映射，键不可为空或非字符串。
- **默认值**：空映射可以作为请求体；推荐至少提供一个业务字段。
- **示例**：

```javascript
const iface = api.networkInterfaces(ctx).get(0)
const target = iface.connections().get(0)
api.sendRequest(iface, target, "example:report", { power: 20 })
```

实际回调中先检查接口列表和连接列表是否为空再取第一个元素。`sendRequest` 先把请求体转换为底层 `DataValue.MAP`，再解析 `requestId` 和入队；格式错误并不会返回一个异步失败结果。

##### 网络 runtime 类型

这些引用位于 `cn.howxu.mmcr.api.network`，由服务端创建，不用附属 Mod 的 `publicapi.network` 类型替换：

| 类型 | 公开访问器与用途 |
| --- | --- |
| `NetworkInterfaceReference` | `position() → BlockPos`、`connections() → List<MachineReference>`。端点失效、维度缺失或区块未加载时连接列表为空；没有公开 `server()` / `source()` 方法，不能通过它绕过门面发送请求。 |
| `MachineReference` | record：`type() → Identifier`、`hash() → long`；表示机器类型与稳定身份，而不是方块位置。 |
| `RequestBody` | `values() → Map<String, DataValue>`、`get(String key) → Optional<DataValue>`；不可变请求体。`of(Map<String, DataValue>)` 拒绝空白键和空值，脚本通常交给 `sendRequest` 构造。 |
| `RequestInfo` | record：`requestId() → Identifier`、`peer() → MachineReference`；成功回调通过它读取请求 ID 和对端身份。 |

`requestFailed` 使用 `api.network.view` 下的 `RequestBody` / `RequestInfo` / `RequestFailureReason` 与 `api.data.view.DataStorage`；`requestProcess` 则使用上表底层对象与 `api.data.DataStorage`。它们在脚本里有相似访问器，但 Java 签名不同。

##### `dataValue(Object value) → DataValue`

- **参数表**：`value`（`Object`）— `DataValue`、JavaScript 对象/映射、集合、数组、布尔、字符串、整数、浮点数、`BigInteger` 或 `BigDecimal`。
- **返回**：递归转换后的不可变 `DataValue`。
- **抛出**：`IllegalArgumentException`：值为 `null`、映射键不是非空字符串、浮点数非有限或对象类型不支持。
- **默认值**：已是 `DataValue` 时原样返回；集合和数组转换为列表。
- **示例**：

```javascript
const value = api.dataValue({ power: 20, labels: ["active", "safe"] })
ctx.dataStorage().set("state", value)
```

:::warning 注意事项

- 方块谓词工厂会即时检查 `block` 的注册表项，但标签谓词允许标签在之后的资源绑定阶段解析。
- `state` 的属性名和值必须与对应方块的状态定义完全一致。
- `portRequirements` 的端口 ID 是端口注册名，不是方块标签；区间写成 JavaScript 二元数组。
- `customRecipeIo` 只接受已经注册 codec 的类型，任意 JSON 并不会自动成为自定义 IO。
- `dataValue` 的映射值也会递归转换；网络请求根对象必须是映射，不能直接发送单个数字或字符串。
- `DataStorage.set(...)` 现在也接受支持的普通脚本值；只有需要显式构造类型包装或用于网络请求时才需要调用 `api.dataValue(...)`。
- `api.smartInterfaceInput(type, value)` 要求固定值；允许一段范围时用 `api.smartInterfaceInput(type, min, max)`。
:::

#### `DataValue`

完整类名：`cn.howxu.mmcr.api.data.DataValue`

`DataValue` 是数据存储和网络请求使用的不可变、带类型标签的值包装器。KubeJS
端不能直接调用构造器，应通过 [`api.dataValue(...)`](#datavalueobject-value--datavalue)
创建。它不做数值类型之间的隐式转换：`Integer` 不会自动变成 `Long`，读取时应使用
与写入类型对应的 `asXxx()`。

KubeJS 门面声明的实现类是 `cn.howxu.mmcr.api.data.DataValue`；Java 公共 API
中的 `cn.howxu.mmcr.publicapi.data.DataValue` 是另一个用于外部 Mod 的公共视图，
两者不要在 Java 代码中混用。脚本端直接使用 `api.dataValue(...)` 返回的对象即可。

##### 支持的类型

| `DataValueType` | Java 类型 | KubeJS 输入示例 |
| --- | --- | --- |
| `BOOLEAN` | `Boolean` | `true` / `false` |
| `STRING` | `String` | `"running"` |
| `BYTE` | `Byte` | `Byte.valueOf(1)` |
| `SHORT` | `Short` | `Short.valueOf(1)` |
| `INT` | `Integer` | `1` |
| `LONG` | `Long` | `Long.valueOf(1)` |
| `FLOAT` | `Float` | `Float.valueOf(1.5)` |
| `DOUBLE` | `Double` | `1.5` |
| `BIG_INTEGER` | `BigInteger` | `new BigInteger("100000000000000000000")` |
| `BIG_DECIMAL` | `BigDecimal` | `new BigDecimal("1.5")` |
| `LIST` | `List<DataValue>` | JavaScript 数组或 Java `Collection` |
| `MAP` | `Map<String, DataValue>` | JavaScript 对象或 Java `Map` |

`api.dataValue(value)` 会按以下顺序递归转换：

- 已经是 `DataValue` 时原样返回。
- JavaScript 对象/Java `Map` 转换为 `MAP`；键必须是非空字符串，值继续递归转换。
- JavaScript 数组、Java `Collection` 和 Java 数组转换为 `LIST`；每个元素继续递归转换。
- 布尔、字符串、`Byte`、`Short`、`Integer`、`Long`、`Float`、`Double`、`BigInteger` 和 `BigDecimal` 转换为对应的标量类型。
- `null`、空白映射键、`NaN`、正负无穷以及其他 Java 对象都会抛 `IllegalArgumentException`。

##### `type() → DataValueType`

返回当前值的类型标签。标签只描述实际写入的类型，不表示可转换的数值范围。

##### `value() → Object`

返回内部值。标量返回对应 Java 包装类型；复合值返回 `List<DataValue>` 或
`Map<String, DataValue>`。需要稳定判断类型时优先使用 `type()` 和 `asXxx()`。

##### 安全取值 `asXxx() → Optional<...>`

只有类型完全匹配时才返回值，否则返回 `Optional.empty()`，不会执行数值转换。

| 方法 | 返回类型 | 匹配类型 |
| --- | --- | --- |
| `asBoolean()` | `Optional<Boolean>` | `BOOLEAN` |
| `asString()` | `Optional<String>` | `STRING` |
| `asByte()` | `Optional<Byte>` | `BYTE` |
| `asShort()` | `Optional<Short>` | `SHORT` |
| `asInt()` | `Optional<Integer>` | `INT` |
| `asLong()` | `Optional<Long>` | `LONG` |
| `asFloat()` | `Optional<Float>` | `FLOAT` |
| `asDouble()` | `Optional<Double>` | `DOUBLE` |
| `asBigInteger()` | `Optional<BigInteger>` | `BIG_INTEGER` |
| `asBigDecimal()` | `Optional<BigDecimal>` | `BIG_DECIMAL` |
| `asList()` | `Optional<List<DataValue>>` | `LIST` |
| `asMap()` | `Optional<Map<String, DataValue>>` | `MAP` |

##### 强类型取值 `xxxValue() → ...`

`booleanValue()`、`stringValue()`、`byteValue()`、`shortValue()`、`intValue()`、
`longValue()`、`floatValue()`、`doubleValue()`、`bigIntegerValue()` 和
`bigDecimalValue()` 返回不带 `Optional` 的值。类型不匹配时抛
`IllegalStateException`，因此脚本通常应优先使用 `asXxx().orElse(...)`。

##### 示例

```javascript
const BigInteger = Java.loadClass("java.math.BigInteger")
const api = MMCR.getAPI()

const state = api.dataValue({
    enabled: true,
    count: 3,
    energy: new BigInteger("12345678901234567890"),
    labels: ["active", "stored"]
})

const energy = state.asMap()
    .orElseThrow()
    .get("energy")
    .asBigInteger()
    .orElse(BigInteger.ZERO)
```

:::warning 注意事项

- `asInt()`、`asLong()`、`asBigInteger()` 等只读取对应标签；它们不会把其他整数类型转换过去。
- `LIST` 和 `MAP` 是不可变容器；`DataValue` 创建后不能修改其中的元素或键值。
- 需要发送网络请求时，根值必须是 `MAP`；直接把数字、字符串或列表传给 `sendRequest(...)` 会被拒绝。
- `DataValue` 的 Java 公共视图、`DataStorage` 和事务写入见 [Java API 的数据子包](./JavaAPI#17-数据子包)。
:::

## 5. 机器定义构建器

### `MachineBuilderJS`

> `cn.howxu.mmcr.compat.kubejs.MachineBuilderJS` 是启动脚本中的机器注册构建器，由 `MMCRStartupEventJS.createMachine` 创建。

**字段**

| 名称 | 类型 | 默认值 | 描述 |
|------|------|------|------|
| `displayNameKey` | `String` | `null` | 机器显示名称翻译键。 |
| `controllerFrontTexture` | `Identifier` | 自动默认 | 控制器前面纹理。 |
| `controllerSideTexture` | `Identifier` | 自动默认 | 控制器侧面纹理。 |
| `controllerTopTexture` | `Identifier` | 自动默认 | 控制器顶面纹理。 |
| `controllerBottomTexture` | `Identifier` | 自动默认 | 控制器底面纹理。 |
| `controllerIdleOverlayTexture` | `Identifier` | 未设置 | 控制器空闲状态覆盖纹理。 |
| `controllerActiveOverlayTexture` | `Identifier` | 未设置 | 控制器运行状态覆盖纹理。 |
| `allowVerticalFacing` | `boolean` | `false` | 是否允许控制器竖直朝向。 |
| `fullyRotationallySymmetric` | `boolean` | `false` | 是否完全旋转对称。 |
| `requireVerticalFacing` | `boolean` | `false` | 是否强制竖直朝向。 |
| `allowMultithreading` | `boolean` | `false` | 是否允许工厂多线程。 |
| `allowParallelism` | `boolean` | `false` | 是否允许并行控制器。 |
| `maxParallelAmount` | `long` | `1` | 最大并行数量。 |
| `machineBasicBlock` | `Identifier` | 外观默认 | 机器基础外观方块。 |
| `controllerBaseTexture` | `Identifier` | 外观默认 | 控制器底纹理。 |
| `formedPortBaseTexture` | `Identifier` | 外观默认 | 成型端口底纹理。 |
| `runningSoundId` | `Identifier` | `null` | 运行音效。 |
| `finishSoundId` | `Identifier` | `null` | 完成音效。 |

**创建**

公开构造器为 `MachineBuilderJS(Identifier id)` 和 `MachineBuilderJS(String id)`，这两个构造器没有 `@HideFromJS`。脚本通常使用 `event.createMachine(id)`，让声明所处的启动窗口更清楚。

以下纯 ID 配置同时接受 `String` 与 `Identifier`，ID 对象重载现在也对脚本可见：`allowNetworkMachine`、`requestProcess`、`requestFailed`、`runningSound`、`finishSound`、`machineBasicBlock`、`appearance`、`controllerBaseTexture`、`formedPortBaseTexture`，以及全部 `controller*Texture` 方法。`controllerTextures` 的两参数与四参数形式均支持同组字符串或同组 `Identifier`。

可变参数另行处理：`recipePool(Identifier...)`、`host(Identifier...)` 和 `anyOfPort(Identifier...)` 标记了 `@HideFromJS`，脚本使用字符串可变参数。显式无参 `recipePool()` 抛 `IllegalArgumentException`，`host()` 返回当前构建器且不添加模块。

**方法**

#### 基本属性与行为

##### `displayNameKey(String key) → MachineBuilderJS`

- **参数表**：`key`（`String`）— 翻译键；建议使用 `machine.namespace.path`。
- **返回**：当前构建器。
- **抛出**：源码不做非空检查；下游注册记录会处理无效显示名。
- **默认值**：未设置时由机器注册对象采用默认显示名回退。
- **示例**：

```javascript
const machine = event.createMachine("example:press").displayNameKey("machine.example.press")
```

##### `localizedName(String name) → MachineBuilderJS`

- **参数表**：`name`（`String`）— 旧版名称参数。
- **返回**：等价于 `displayNameKey(name)` 的当前构建器。
- **抛出**：同 `displayNameKey`。
- **默认值**：无。
- **示例**：

```javascript
const machine = event.createMachine("example:press").localizedName("machine.example.press")
```
::: warning
该方法标记为 `@Deprecated(forRemoval = true)`，新脚本应使用 `displayNameKey`。
:::

##### `recipePool(String... recipePoolIds) → MachineBuilderJS`

- **参数表**：`recipePoolIds`（`String...`）— 有序配方池 ID 列表，至少一个，不能重复。
- **返回**：当前构建器。
- **抛出**：`IllegalArgumentException`：未提供 ID、ID 无效或列表中有重复 ID。
- **默认值**：机器自身 ID。
- **示例**：

```javascript
machine.recipePool("example:press", "example:secondary_press")
```

列表顺序会保留并决定该机器的配方池选择顺序。机器可属于多个配方池，但每条配方仍只设置一个 `recipe_pool`。

##### `expandableStructure() → MachineBuilderJS`

- **参数表**：无。
- **返回**：当前构建器，并把可扩展结构开关设为 `true`。
- **抛出**：无。
- **默认值**：`false`。
- **示例**：

```javascript
machine.expandableStructure()
```

##### `expandableStructure(boolean expandableStructure) → MachineBuilderJS`

- **参数表**：`expandableStructure`（`boolean`）— 是否允许结构扩展阶段。
- **返回**：当前构建器。
- **抛出**：无；结构阶段是否与该设置一致在运行时校验。
- **默认值**：`false`。
- **示例**：

```javascript
machine.expandableStructure(true)
```

##### `role(String role) → MachineBuilderJS`

- **参数表**：`role`（`String`）— `NORMAL`、`HOST` 或 `MODULE`，解析时不区分大小写。
- **返回**：当前构建器。
- **抛出**：`IllegalArgumentException`：角色不是三个有效值之一；角色和 `host`/`module` 声明冲突时 `createObject()` 也会抛异常。
- **默认值**：`NORMAL`，且未显式设置角色。
- **示例**：

```javascript
machine.role("host").host("example:module")
```

##### `host(String... moduleIds) → MachineBuilderJS`

- **参数表**：`moduleIds`（`String...`），被该宿主接受的模块机器 ID；重复项会去重并保持插入顺序。
- **返回**：当前构建器。
- **抛出**：`IllegalArgumentException`：非空 ID 无法解析；显式 `HOST` 角色没有任何模块时在构建时抛异常。
- **默认值**：空集合；`null` 数组或数组中的 `null` 项被忽略。
- **示例**：

```javascript
machine.role("HOST").host("example:module_a", "example:module_b")
```

##### `module() → MachineBuilderJS`

- **参数表**：无。
- **返回**：当前构建器，并把模块标志设为 `true`。
- **抛出**：与显式 `role` 冲突时在构建阶段抛异常。
- **默认值**：`false`。
- **示例**：

```javascript
machine.module()
```

##### `module(boolean module) → MachineBuilderJS`

- **参数表**：`module`（`boolean`），是否为模块机器。
- **返回**：当前构建器。
- **抛出**：与显式角色冲突时在 `createObject()` 或 `register()` 阶段抛 `IllegalArgumentException`。
- **默认值**：`false`。
- **示例**：

```javascript
machine.module(true)
```

##### `factoryThreads(int factoryThreads) → MachineBuilderJS`

- **参数表**：`factoryThreads`（`int`），工厂线程上限。
- **返回**：当前构建器。
- **抛出**：`IllegalArgumentException`：小于 `1`。
- **默认值**：`1`。
- **示例**：

```javascript
machine.allowMultithreading().factoryThreads(4)
```

##### `allowMultithreading() → MachineBuilderJS`

- **参数表**：无。
- **返回**：当前构建器，并启用多线程。
- **抛出**：无。
- **默认值**：`false`。
- **示例**：

```javascript
machine.allowMultithreading()
```

##### `allowMultithreading(boolean allow) → MachineBuilderJS`

- **参数表**：`allow`（`boolean`），是否允许多线程。
- **返回**：当前构建器。
- **抛出**：无。
- **默认值**：`false`。
- **示例**：

```javascript
machine.allowMultithreading(false)
```

##### `allowParallelism() → MachineBuilderJS`

- **参数表**：无。
- **返回**：当前构建器，并启用并行处理。
- **抛出**：无。
- **默认值**：`false`。
- **示例**：

```javascript
machine.allowParallelism()
```

##### `allowParallelism(boolean allow) → MachineBuilderJS`

- **参数表**：`allow`（`boolean`），是否允许并行控制器。
- **返回**：当前构建器。
- **抛出**：无。
- **默认值**：`false`。
- **示例**：

```javascript
machine.allowParallelism(true)
```

##### `maxParallelAmount(long amount) → MachineBuilderJS`

- **参数表**：`amount`（`long`），最大并行数量，支持超过 `Integer.MAX_VALUE` 的长整数。
- **返回**：当前构建器。
- **抛出**：`IllegalArgumentException`：最终机器注册校验发现数量小于 `1`。
- **默认值**：`1`。
- **示例**：

```javascript
machine.maxParallelAmount(32)
```

##### `maxParallelism(long maxParallelism) → MachineBuilderJS`

- **参数表**：`maxParallelism`（`long`），`maxParallelAmount` 的别名参数。
- **返回**：等价于 `maxParallelAmount(maxParallelism)` 的当前构建器。
- **抛出**：同 `maxParallelAmount`。
- **默认值**：`1`。
- **示例**：

```javascript
machine.maxParallelism(32)
```

##### `allowModifier(String id)` / `allowModifier(Identifier id) → MachineBuilderJS` {#allow-modifier}

在机器构建器上列出这台机器支持的修饰符 ID，返回当前构建器。每次添加一个 ID，重复添加不会重复计数；没有声明时集合为空。旧的 `allowModifiers()`、布尔重载和同名公开字段已移除，没有“允许所有 ID”的替代开关。

```javascript
MMCREvents.startup(event => {
    const api = event.getAPI()
    event.createMachine("example:press")
        .allowModifier("example:speed")
        .allowModifier(api.id("example:yield"))
        .register()
    event.registerModifier("example:speed", api.modifierDefinition([
        api.modifier("duration", "input", 0.5, "multiply", false)
    ]))
    event.registerModifier("example:yield", api.modifierDefinition([
        api.modifier("output", "output", 2, "multiply", false)
    ]))
})
```

上例先声明机器，再注册它引用的两个效果；这两条规则也可以由 Java 或其他启动脚本提供，不要重复注册。合并时仍有未知 ID 就会启动失败，即使这台机器没有结构。许可针对整个效果组，不是组里的某一条数值规则。

- **结构替换**：每个阶段的 `modifier(symbol, use)` 都要引用已注册且被这台机器允许的 ID。结构脚本不能用替换位授予许可；不符合条件时拒绝提交或重载。
- **升级总线**：先按机器允许的 ID 筛选，再汇总件数、应用上限和叠加策略。不支持的升级物品留在槽里，但没有效果。
- **等级和智能接口**：等级直接携带的效果、按接口值计算的修饰符都不需要列在这里。

源码：[脚本构建器](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/c7153d38e60e64b9a6af2703f06b998755de42b8/src/main/java/cn/howxu/mmcr/compat/kubejs/MachineBuilderJS.java)、[跨 Java / KubeJS 的启动引用测试](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/c7153d38e60e64b9a6af2703f06b998755de42b8/src/test/java/cn/howxu/mmcr/registration/ContentRegistrationCoordinatorTest.java)、[服务端结构校验](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/c7153d38e60e64b9a6af2703f06b998755de42b8/src/main/java/cn/howxu/mmcr/internal/registration/RuntimeContentCoordinator.java)。

##### `allowParallelism()` / `allowParallelism(boolean allow) → MachineBuilderJS`

启用或显式设置并行控制器支持，默认 `false`；无参重载等价于传 `true`。返回当前构建器，不立即调整并行数量。与 `maxParallelAmount(long)` 一起设置机器上限；配方是否可并行仍由配方的 `parallelized` 决定。

```javascript
machine.allowParallelism().maxParallelAmount(32)
```

#### 控制器与外观

##### `controllerSpec(MachineControllerSpec controllerSpec) → MachineBuilderJS`

- **参数表**：`controllerSpec`（`MachineControllerSpec`），已构建的完整控制器规格。
- **返回**：当前构建器。
- **抛出**：源码不立即检查 `null`；传入 `null` 会回退到自动派生规格。
- **默认值**：由纹理、朝向和 tooltip 字段派生。
- **示例**：

```javascript
const spec = Java.loadClass("cn.howxu.mmcr.api.machine.MachineControllerSpec").defaultsFor(api.id("example:press"))
machine.controllerSpec(spec)
```

##### `controllerTooltip(String... lines) → MachineBuilderJS`

- **参数表**：`lines`（`String...`），tooltip 翻译键或文本行；空白行和 `null` 项忽略。
- **返回**：当前构建器。
- **抛出**：无额外异常；数组为 `null` 时不添加内容。
- **默认值**：空列表。
- **示例**：

```javascript
machine.controllerTooltip("tooltip.example.press.0", "tooltip.example.press.1")
```

##### `controllerTextures(String front, String otherFive) → MachineBuilderJS`

- **参数表**：`front`（`String`），前面纹理 ID；`otherFive`（`String`），其余方向共用的纹理 ID。
- **返回**：当前构建器。
- **抛出**：`IllegalArgumentException`：任一 ID 无法解析。
- **默认值**：未调用时使用控制器默认纹理。
- **示例**：

```javascript
machine.controllerTextures("example:block/controller_front", "example:block/controller_side")
```

`controllerTextures` 另有四参数重载：`controllerTextures(String front, String side, String top, String bottom)` 与 `controllerTextures(Identifier front, Identifier side, Identifier top, Identifier bottom)`。两者分别设置前、侧、顶、底纹理，均返回当前构建器；两参数形式仍把其余五面设为同一纹理。

##### `controllerFrontTexture(String texture) → MachineBuilderJS`

- **参数表**：`texture`（`String`），前面纹理资源 ID。
- **返回**：当前构建器。
- **抛出**：`IllegalArgumentException`：ID 无法解析。
- **默认值**：控制器规格的默认前面纹理。
- **示例**：

```javascript
machine.controllerFrontTexture("example:block/controller_front")
```

##### `controllerSideTexture(String texture) → MachineBuilderJS`

- **参数表**：`texture`（`String`），侧面纹理资源 ID。
- **返回**：当前构建器。
- **抛出**：`IllegalArgumentException`：ID 无法解析。
- **默认值**：控制器规格的默认侧面纹理。
- **示例**：

```javascript
machine.controllerSideTexture("example:block/controller_side")
```

##### `controllerTopTexture(String texture) → MachineBuilderJS`

- **参数表**：`texture`（`String`），顶面纹理资源 ID。
- **返回**：当前构建器。
- **抛出**：`IllegalArgumentException`：ID 无法解析。
- **默认值**：控制器规格的默认顶面纹理。
- **示例**：

```javascript
machine.controllerTopTexture("example:block/controller_top")
```

##### `controllerBottomTexture(String texture) → MachineBuilderJS`

- **参数表**：`texture`（`String`），底面纹理资源 ID。
- **返回**：当前构建器。
- **抛出**：`IllegalArgumentException`：ID 无法解析。
- **默认值**：控制器规格的默认底面纹理。
- **示例**：

```javascript
machine.controllerBottomTexture("example:block/controller_bottom")
```

##### `controllerTopTexture(String texture)` / `controllerBottomTexture(String texture) → MachineBuilderJS`

分别设置控制器顶面和底面纹理 ID，解析后保存到对应字段并返回当前构建器；ID 语法错误抛异常。未设置时使用 `MachineControllerSpec.defaultsFor(id)` 的对应默认纹理。它们与前面/侧面方法一样各有对脚本可见的 `Identifier` 重载。

##### `controllerIdleOverlayTexture(String texture) → MachineBuilderJS`

- **参数表**：`texture`（`String`），控制器空闲状态的覆盖纹理资源 ID。
- **返回**：当前构建器。
- **抛出**：`IllegalArgumentException`：ID 无法解析。
- **默认值**：不绘制空闲覆盖纹理。
- **示例**：

```javascript
machine.controllerIdleOverlayTexture("example:block/controller_idle_overlay")
```

##### `controllerActiveOverlayTexture(String texture) → MachineBuilderJS`

- **参数表**：`texture`（`String`），控制器运行状态的覆盖纹理资源 ID。
- **返回**：当前构建器。
- **抛出**：`IllegalArgumentException`：ID 无法解析。
- **默认值**：不绘制运行覆盖纹理。
- **示例**：

```javascript
machine.controllerActiveOverlayTexture("example:block/controller_active_overlay")
```

##### `allowVerticalFacing() → MachineBuilderJS`

- **参数表**：无。
- **返回**：启用竖直朝向并返回构建器。
- **抛出**：无。
- **默认值**：`false`。
- **示例**：

```javascript
machine.allowVerticalFacing()
```

##### `allowVerticalFacing(boolean allow) → MachineBuilderJS`

- **参数表**：`allow`（`boolean`），是否允许竖直朝向。
- **返回**：当前构建器。
- **抛出**：无。
- **默认值**：`false`。
- **示例**：

```javascript
machine.allowVerticalFacing(true)
```

##### `fullyRotationallySymmetric() → MachineBuilderJS`

- **参数表**：无。
- **返回**：启用完全旋转对称并返回构建器。
- **抛出**：无。
- **默认值**：`false`。
- **示例**：

```javascript
machine.fullyRotationallySymmetric()
```

##### `fullyRotationallySymmetric(boolean symmetric) → MachineBuilderJS`

- **参数表**：`symmetric`（`boolean`），是否完全旋转对称。
- **返回**：当前构建器。
- **抛出**：无。
- **默认值**：`false`。
- **示例**：

```javascript
machine.fullyRotationallySymmetric(true)
```

##### `requireVerticalFacing() → MachineBuilderJS`

- **参数表**：无。
- **返回**：启用强制竖直朝向并返回构建器，同时自动启用 `allowVerticalFacing`。
- **抛出**：无。
- **默认值**：`false`。
- **示例**：

```javascript
machine.requireVerticalFacing()
```

##### `requireVerticalFacing(boolean required) → MachineBuilderJS`

- **参数表**：`required`（`boolean`），是否强制竖直朝向；为 `true` 时会同步打开允许竖直朝向。
- **返回**：当前构建器。
- **抛出**：无。
- **默认值**：`false`。
- **示例**：

```javascript
machine.requireVerticalFacing(true)
```

##### `machineBasicBlock(String blockId) → MachineBuilderJS`

- **参数表**：`blockId`（`String`），基础外观方块 ID。
- **返回**：当前构建器。
- **抛出**：`IllegalArgumentException`：ID 无法解析；实际资源不存在时由外观系统处理。
- **默认值**：外观默认基础方块。
- **示例**：

```javascript
machine.machineBasicBlock("minecraft:smooth_basalt")
```

##### `controllerBaseTexture(String textureId) → MachineBuilderJS`

- **参数表**：`textureId`（`String`），控制器底纹理 ID。
- **返回**：当前构建器。
- **抛出**：`IllegalArgumentException`：ID 无法解析。
- **默认值**：由基础外观方块派生。
- **示例**：

```javascript
machine.controllerBaseTexture("example:block/controller_base")
```

##### `formedPortBaseTexture(String textureId) → MachineBuilderJS`

- **参数表**：`textureId`（`String`），成型端口底纹理 ID。
- **返回**：当前构建器。
- **抛出**：`IllegalArgumentException`：ID 无法解析。
- **默认值**：由基础外观方块派生。
- **示例**：

```javascript
machine.formedPortBaseTexture("example:block/formed_port_base")
```

##### `appearance(String machineBasicBlock) → MachineBuilderJS`

- **参数表**：`machineBasicBlock`（`String`），基础外观方块 ID。
- **返回**：等价于 `machineBasicBlock(machineBasicBlock)`。
- **抛出**：同 `machineBasicBlock(String)`。
- **默认值**：外观默认值。
- **示例**：

```javascript
machine.appearance("minecraft:green_terracotta")
```

#### 行为回调

##### `recipeBehavior(Consumer<MachineBehaviorBuilderJS> builder) → MachineBuilderJS`

- **参数表**：`builder`（`Consumer<MachineBehaviorBuilderJS>`），配方行为配置回调。
- **返回**：当前构建器。
- **抛出**：`IllegalStateException`：已经选择 tick 行为；回调为空也会被拒绝。
- **默认值**：`RecipeBehavior.defaults()`。
- **示例**：

```javascript
machine.recipeBehavior(behavior => behavior.recipeTick(ctx => {
    ctx.machineContext().screenText().append(api.screenScope().OPERATION, api.id("example:running"), Text.literal("Running"))
}))
```

##### `tickBehavior(Consumer<MachineBehaviorBuilderJS> builder) → MachineBuilderJS`

- **参数表**：`builder`（`Consumer<MachineBehaviorBuilderJS>`），直接服务器 tick 行为配置回调。
- **返回**：当前构建器。
- **抛出**：`IllegalStateException`：已经选择配方行为，或已经配置 `preServerTick`/`postServerTick`；回调为空也会被拒绝。
- **默认值**：不调用时使用默认配方行为。
- **示例**：

```javascript
machine.tickBehavior(behavior => behavior.serverTick(ctx => {
    if (!ctx.isDue(20)) return
    const plan = ctx.ioPlan()
}))
```

##### `preServerTick(Consumer<MachineBehaviorContext> callback) → MachineBuilderJS`

- **参数表**：`callback`（`Consumer<MachineBehaviorContext>`），配方机器每次服务器 tick 前执行的回调。
- **返回**：当前构建器。
- **抛出**：`IllegalStateException`：已选择 tick 行为；`NullPointerException`：回调为空。
- **默认值**：沿用配方行为的默认 pre-tick 回调。
- **示例**：

```javascript
machine.preServerTick(ctx => {
    const storage = ctx.dataStorage()
})
```

##### `postServerTick(Consumer<MachineBehaviorContext> callback) → MachineBuilderJS`

- **参数表**：`callback`（`Consumer<MachineBehaviorContext>`），配方机器每次服务器 tick 后执行的回调。
- **返回**：当前构建器。
- **抛出**：`IllegalStateException`：已选择 tick 行为；`NullPointerException`：回调为空。
- **默认值**：沿用配方行为的默认 post-tick 回调。
- **示例**：

```javascript
machine.postServerTick(ctx => {
    ctx.screenText().append(api.screenScope().OPERATION, api.id("example:tick"), Text.literal("Ticked"))
})
```

#### 网络

##### `networkInterface(int maxCount, int maxConnections) → MachineBuilderJS`

- **参数表**：`maxCount`（`int`），机器允许的网络接口数量；`maxConnections`（`int`），每个网络接口允许的连接数上限。
- **返回**：当前构建器。
- **抛出**：非法负值或超出注册器约束时在创建/注册机器时抛异常。
- **默认值**：两个值均为 `0`，表示未启用网络接口能力。
- **示例**：

```javascript
machine.networkInterface(1, 16)
```

##### `allowNetworkMachine(String machineId) → MachineBuilderJS`

- **参数表**：`machineId`（`String`），允许与本机器通信的目标机器 ID。
- **返回**：当前构建器。
- **抛出**：`IllegalArgumentException`：ID 无法解析；网络注册器可能在最终构建时校验目标。
- **默认值**：白名单为空。
- **示例**：

```javascript
machine.allowNetworkMachine("example:network_center")
```

##### `requestProcess(String requestId, RequestProcess process) → MachineBuilderJS`

- **参数表**：`requestId`（`String`）— 请求 ID；`process`（`cn.howxu.mmcr.api.network.RequestProcess`）— 四参数回调 `(body, request, senderStorage, receiverStorage)`。`body`、`request` 分别是 `api.network.RequestBody`、`api.network.RequestInfo`；`body.get("power").flatMap(v => v.asDouble())` 可取值，`request.peer().hash()` 可读对端标识。两个 storage 是 `api.data.DataStorage` 底层对象，没有数据存储时为 `null`，需判空。这条成功回调走 `requestProcessInternal`，并不是 `publicapi` 回调。
- **返回**：当前构建器。
- **抛出**：`IllegalArgumentException`：ID 无法解析、ID 为空，或同一 ID 重复注册；`NullPointerException`：处理器为空。
- **默认值**：没有处理器。
- **示例**：

```javascript
machine.requestProcess("example:report", (body, request, senderStorage, receiverStorage) => {
    if (receiverStorage == null) return
    const reported = body.get("power").flatMap(v => v.asDouble()).orElse(0)
    receiverStorage.set("power_" + request.peer().hash(), api.dataValue(reported))
})
```

##### `requestFailed(String requestId, RequestFailed failure) → MachineBuilderJS`

- **参数表**：`requestId`（`String`）— 请求 ID；`failure`（`cn.howxu.mmcr.api.network.view.RequestFailed`）— 四参数失败回调 `(body, request, senderStorage, reason)`。这里的 `body` / `request` / `reason` 是 `api.network.view` 下的视图，`senderStorage` 为可空的 `api.data.view.DataStorage`。成功回调与失败回调并不使用同一组 Java 类型。
- **返回**：当前构建器。
- **抛出**：`IllegalArgumentException`：ID 非法或重复；`NullPointerException`：失败处理器为空。
- **默认值**：没有失败处理器。
- **示例**：

```javascript
machine.requestFailed("example:report", (body, request, senderStorage, reason) => {
    console.warn("request failed:", String(reason), "peer", String(request.peer().hash()))
})
```

#### 音效

##### `runningSound(String soundId) → MachineBuilderJS`

- **参数表**：`soundId`（`String`），已注册声音事件 ID。
- **返回**：当前构建器。
- **抛出**：`IllegalArgumentException`：ID 无法解析；`ApiRegistrationException`：声音 ID 未通过 MMCR 声音校验。
- **默认值**：无运行音效。
- **示例**：

```javascript
machine.runningSound("minecraft:block.furnace.fire_crackle")
```

##### `finishSound(String soundId) → MachineBuilderJS`

- **参数表**：`soundId`（`String`），已注册声音事件 ID。
- **返回**：当前构建器。
- **抛出**：`IllegalArgumentException`：ID 无法解析；`ApiRegistrationException`：声音 ID 未注册或不合法。
- **默认值**：无完成音效。
- **示例**：

```javascript
machine.finishSound("minecraft:entity.ender_dragon.growl")
```

#### 智能接口

##### `smartInterface(String type, float defaultValue) → SmartInterfaceTypeBuilderJS`

- **参数表**：`type`（`String`）— 智能接口类型名；`defaultValue`（`float`）— 默认值，同时作为该重载的最低值。
- **返回**：临时的 `SmartInterfaceTypeBuilderJS`，必须调用 `end()` 才会加入机器。
- **抛出**：类型为空或最终范围非法时在 `end()`/机器构建阶段抛 `IllegalArgumentException`。
- **默认值**：最大值为 `Float.MAX_VALUE`，`priority` 为 `0`（当前未参与运行时排序或接口选择），值类型为 `float`。
- **示例**：

```javascript
machine.smartInterface("speed", 1).end()
```

##### `smartInterface(String type, float minValue, float maxValue) → SmartInterfaceTypeBuilderJS`

- **参数表**：`type`（`String`）— 类型名；`minValue`（`float`）— 最小值；`maxValue`（`float`）— 最大值。
- **返回**：配置智能接口类型的临时构建器。
- **抛出**：`IllegalArgumentException`：范围不是有限数、最小值大于最大值或整数类型范围含小数。
- **默认值**：默认值为 `minValue`，`priority` 为 `0`（当前未参与运行时排序或接口选择），值类型 `float`。
- **示例**：

```javascript
machine.smartInterface("temperature", 0, 100).priority(5).end()
```

##### `shareSmartInterface() → MachineBuilderJS`

- **参数表**：无。
- **返回**：允许同一个智能接口方块绑定多个相同机器的控制器，并返回构建器。
- **抛出**：无。
- **默认值**：`false`。
- **示例**：

```javascript
machine.shareSmartInterface()
```

##### `shareSmartInterface(boolean share) → MachineBuilderJS`

- **参数表**：`share`（`boolean`），是否允许同一个智能接口方块绑定多个相同机器的控制器；启用后这些控制器读取同一份接口值。
- **返回**：当前构建器。
- **抛出**：无。
- **默认值**：`false`。
- **示例**：

```javascript
machine.shareSmartInterface(true)
```

##### 智能接口函数修饰符

`XxxByInterface` 的旧 `min/max/atMin/atMax` 端点参数重载已删除。现在传入 `DoubleUnaryOperator mapping`，Rhino 可直接接收 JavaScript 箭头函数；函数接收接口的实际值，返回运算操作数，不是配方最终值。例如默认 `MULTIPLY` 下返回 `0.5` 表示乘以 `0.5`，`ADD` 下返回 `5` 表示加 `5`。

函数必须只依赖输入值、返回有限数值；不要读取世界、随机数、时间或修改外部状态。库不自动插值或夹紧；需要分段或限幅时写在函数里。`smartInterface(type, min, max)` 仍声明接口值范围，但不再给修饰函数提供端点映射。

所有方法均返回当前 `MachineBuilderJS`。不传操作时为 `MULTIPLY`；支持操作重载的方法可显式传 `api.modifierOperation()` 的 `ADD` / `MULTIPLY` / `SUBTRACT` / `DIVIDE` / `ADD_RATIO`，不是任意字符串。例如 `.durationByInterface("signal", v => -v / 10, api.modifierOperation().ADD_RATIO)` 在接口值为 1 时减去基础耗时的 10%。数量型物品、流体、化学品与热量快捷方法没有额外的操作参数重载。资源输出方法会将目标归一为 `output`。

创建声明时校验接口类型名、目标与概率标志，不执行映射函数。`mapping` 为 `null` 时抛 `NullPointerException`；类型名空白或目标组合不受支持时抛 `IllegalArgumentException`。在求值时，非有限输入或 `NaN` / 正负无穷返回值会被拒绝；函数抛出的异常不在注册时提前发现。控制器刷新智能修饰符时求值，不保证每 tick 调用；单条映射求值抛 `RuntimeException` 时记录错误并跳过该条，其他规则继续处理。每个有对应类型值的接口方块都会逐条生成修饰符，多条规则仍会叠加，不会按函数中的区间自动互斥选择。JEI 仅展示函数映射元数据，不采样函数或展示旧端点区间。

源码（`0b4e5f32`）：[构建器签名](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/0b4e5f32265a19314bfca1134b74450f7d2e9018/src/main/java/cn/howxu/mmcr/compat/kubejs/MachineBuilderJS.java)、[函数求值与校验](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/0b4e5f32265a19314bfca1134b74450f7d2e9018/src/main/java/cn/howxu/mmcr/api/machine/SmartInterfaceModifier.java)、[Rhino 函数测试](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/0b4e5f32265a19314bfca1134b74450f7d2e9018/src/test/java/cn/howxu/mmcr/compat/kubejs/KubeJSApiTest.java)。

:::warning 当前实现注意
`itemInputByInterface(...)`、`itemInputChanceByInterface(...)`、`fluidInputByInterface(...)` 和 `fluidInputChanceByInterface(...)` 虽有函数签名，但当前目标校验仍不接受 `item` / `fluid` 的输入作用域，调用即抛 `IllegalArgumentException`，不执行函数。
:::

##### `durationByInterface(String type, DoubleUnaryOperator mapping) → MachineBuilderJS`

- **参数表**：`type`（`String`）— 智能接口类型名；`mapping`（`DoubleUnaryOperator`）— 将实际接口值转换为配方耗时的运算操作数。
- **返回**：当前构建器。
- **抛出**：声明校验与运行时求值规则见本节开头。
- **默认值**：操作为 `MULTIPLY`。

```javascript
machine.durationByInterface("temperature", value => 2 - value * 0.015)
```

##### `durationByInterface(String type, DoubleUnaryOperator mapping, RecipeModifier.Operation operation) → MachineBuilderJS`

- **参数表**：`type`（`String`）— 智能接口类型名；`mapping`（`DoubleUnaryOperator`）— 将实际接口值转换为配方耗时的运算操作数。 `operation`（`RecipeModifier.Operation`）— 运算方式。
- **返回**：当前构建器。
- **抛出**：声明校验与运行时求值规则见本节开头。
- **默认值**：`operation` 为 `null` 时使用 `MULTIPLY`。

```javascript
const operation = MMCR.getAPI().modifierOperation()
machine.durationByInterface("temperature", value => 2 - value * 0.015, operation.ADD)
```

##### `energyByInterface(String type, DoubleUnaryOperator mapping) → MachineBuilderJS`

- **参数表**：`type`（`String`）— 智能接口类型名；`mapping`（`DoubleUnaryOperator`）— 将实际接口值转换为能量输入的运算操作数。
- **返回**：当前构建器。
- **抛出**：声明校验与运行时求值规则见本节开头。
- **默认值**：操作为 `MULTIPLY`。

```javascript
machine.energyByInterface("mode", value => Math.pow(2, value - 1))
```

##### `energyByInterface(String type, DoubleUnaryOperator mapping, RecipeModifier.Operation operation) → MachineBuilderJS`

- **参数表**：`type`（`String`）— 智能接口类型名；`mapping`（`DoubleUnaryOperator`）— 将实际接口值转换为能量输入的运算操作数。 `operation`（`RecipeModifier.Operation`）— 运算方式。
- **返回**：当前构建器。
- **抛出**：声明校验与运行时求值规则见本节开头。
- **默认值**：`operation` 为 `null` 时使用 `MULTIPLY`。

```javascript
const operation = MMCR.getAPI().modifierOperation()
machine.energyByInterface("mode", value => Math.pow(2, value - 1), operation.MULTIPLY)
```

##### `itemInputByInterface(String type, DoubleUnaryOperator mapping) → MachineBuilderJS`

- **参数表**：`type`（`String`）— 智能接口类型名；`mapping`（`DoubleUnaryOperator`）— 将实际接口值转换为物品输入数量的运算操作数。
- **返回**：当前构建器。
- **抛出**：当前目标校验不支持 `item` / `input`，调用时抛 `IllegalArgumentException`。
- **默认值**：操作为 `MULTIPLY`。

##### `itemOutputByInterface(String type, DoubleUnaryOperator mapping) → MachineBuilderJS`

- **参数表**：`type`（`String`）— 智能接口类型名；`mapping`（`DoubleUnaryOperator`）— 将实际接口值转换为输出数量的运算操作数。
- **返回**：当前构建器。
- **抛出**：声明校验与运行时求值规则见本节开头。
- **默认值**：操作为 `MULTIPLY`。

```javascript
machine.itemOutputByInterface("batch", value => value)
```

##### `itemInputChanceByInterface(String type, DoubleUnaryOperator mapping) → MachineBuilderJS`

- **参数表**：`type`（`String`）— 智能接口类型名；`mapping`（`DoubleUnaryOperator`）— 将实际接口值转换为物品输入消耗概率的运算操作数。
- **返回**：当前构建器。
- **抛出**：当前目标校验不支持 `item` / `input`，调用时抛 `IllegalArgumentException`。
- **默认值**：操作为 `MULTIPLY`。

##### `itemInputChanceByInterface(String type, DoubleUnaryOperator mapping, RecipeModifier.Operation operation) → MachineBuilderJS`

- **参数表**：`type`（`String`）— 智能接口类型名；`mapping`（`DoubleUnaryOperator`）— 将实际接口值转换为物品输入消耗概率的运算操作数。 `operation`（`RecipeModifier.Operation`）— 运算方式。
- **返回**：当前构建器。
- **抛出**：当前目标校验不支持 `item` / `input`，调用时抛 `IllegalArgumentException`。
- **默认值**：`operation` 为 `null` 时使用 `MULTIPLY`。

##### `itemOutputChanceByInterface(String type, DoubleUnaryOperator mapping) → MachineBuilderJS`

- **参数表**：`type`（`String`）— 智能接口类型名；`mapping`（`DoubleUnaryOperator`）— 将实际接口值转换为输出概率的运算操作数。
- **返回**：当前构建器。
- **抛出**：声明校验与运行时求值规则见本节开头。
- **默认值**：操作为 `MULTIPLY`。

```javascript
machine.itemOutputChanceByInterface("quality", value => 0.5 + value * 0.5)
```

##### `itemOutputChanceByInterface(String type, DoubleUnaryOperator mapping, RecipeModifier.Operation operation) → MachineBuilderJS`

- **参数表**：`type`（`String`）— 智能接口类型名；`mapping`（`DoubleUnaryOperator`）— 将实际接口值转换为输出概率的运算操作数。 `operation`（`RecipeModifier.Operation`）— 运算方式。
- **返回**：当前构建器。
- **抛出**：声明校验与运行时求值规则见本节开头。
- **默认值**：`operation` 为 `null` 时使用 `MULTIPLY`。

```javascript
const operation = MMCR.getAPI().modifierOperation()
machine.itemOutputChanceByInterface("quality", value => 0.5 + value * 0.5, operation.MULTIPLY)
```

##### `fluidInputByInterface(String type, DoubleUnaryOperator mapping) → MachineBuilderJS`

- **参数表**：`type`（`String`）— 智能接口类型名；`mapping`（`DoubleUnaryOperator`）— 将实际接口值转换为流体输入数量的运算操作数。
- **返回**：当前构建器。
- **抛出**：当前目标校验不支持 `fluid` / `input`，调用时抛 `IllegalArgumentException`。
- **默认值**：操作为 `MULTIPLY`。

##### `fluidOutputByInterface(String type, DoubleUnaryOperator mapping) → MachineBuilderJS`

- **参数表**：`type`（`String`）— 智能接口类型名；`mapping`（`DoubleUnaryOperator`）— 将实际接口值转换为输出数量的运算操作数。
- **返回**：当前构建器。
- **抛出**：声明校验与运行时求值规则见本节开头。
- **默认值**：操作为 `MULTIPLY`。

```javascript
machine.fluidOutputByInterface("pressure", value => 1 + value / 100)
```

##### `fluidInputChanceByInterface(String type, DoubleUnaryOperator mapping) → MachineBuilderJS`

- **参数表**：`type`（`String`）— 智能接口类型名；`mapping`（`DoubleUnaryOperator`）— 将实际接口值转换为流体输入消耗概率的运算操作数。
- **返回**：当前构建器。
- **抛出**：当前目标校验不支持 `fluid` / `input`，调用时抛 `IllegalArgumentException`。
- **默认值**：操作为 `MULTIPLY`。

##### `fluidInputChanceByInterface(String type, DoubleUnaryOperator mapping, RecipeModifier.Operation operation) → MachineBuilderJS`

- **参数表**：`type`（`String`）— 智能接口类型名；`mapping`（`DoubleUnaryOperator`）— 将实际接口值转换为流体输入消耗概率的运算操作数。 `operation`（`RecipeModifier.Operation`）— 运算方式。
- **返回**：当前构建器。
- **抛出**：当前目标校验不支持 `fluid` / `input`，调用时抛 `IllegalArgumentException`。
- **默认值**：`operation` 为 `null` 时使用 `MULTIPLY`。

##### `fluidOutputChanceByInterface(String type, DoubleUnaryOperator mapping) → MachineBuilderJS`

- **参数表**：`type`（`String`）— 智能接口类型名；`mapping`（`DoubleUnaryOperator`）— 将实际接口值转换为输出概率的运算操作数。
- **返回**：当前构建器。
- **抛出**：声明校验与运行时求值规则见本节开头。
- **默认值**：操作为 `MULTIPLY`。

```javascript
machine.fluidOutputChanceByInterface("quality", value => 0.5 + value * 0.5)
```

##### `fluidOutputChanceByInterface(String type, DoubleUnaryOperator mapping, RecipeModifier.Operation operation) → MachineBuilderJS`

- **参数表**：`type`（`String`）— 智能接口类型名；`mapping`（`DoubleUnaryOperator`）— 将实际接口值转换为输出概率的运算操作数。 `operation`（`RecipeModifier.Operation`）— 运算方式。
- **返回**：当前构建器。
- **抛出**：声明校验与运行时求值规则见本节开头。
- **默认值**：`operation` 为 `null` 时使用 `MULTIPLY`。

```javascript
const operation = MMCR.getAPI().modifierOperation()
machine.fluidOutputChanceByInterface("quality", value => 0.5 + value * 0.5, operation.ADD)
```

##### `chemicalInputByInterface(String type, DoubleUnaryOperator mapping) → MachineBuilderJS`

- **参数表**：`type`（`String`）— 智能接口类型名；`mapping`（`DoubleUnaryOperator`）— 将实际接口值转换为化学品输入数量的运算操作数。
- **返回**：当前构建器。
- **抛出**：声明校验与运行时求值规则见本节开头。
- **默认值**：操作为 `MULTIPLY`。

##### `chemicalOutputByInterface(String type, DoubleUnaryOperator mapping) → MachineBuilderJS`

- **参数表**：`type`（`String`）— 智能接口类型名；`mapping`（`DoubleUnaryOperator`）— 将实际接口值转换为输出数量的运算操作数。
- **返回**：当前构建器。
- **抛出**：声明校验与运行时求值规则见本节开头。
- **默认值**：操作为 `MULTIPLY`。

##### `chemicalInputChanceByInterface(String type, DoubleUnaryOperator mapping) → MachineBuilderJS`

- **参数表**：`type`（`String`）— 智能接口类型名；`mapping`（`DoubleUnaryOperator`）— 将实际接口值转换为化学品输入消耗概率的运算操作数。
- **返回**：当前构建器。
- **抛出**：声明校验与运行时求值规则见本节开头。
- **默认值**：操作为 `MULTIPLY`。

##### `chemicalInputChanceByInterface(String type, DoubleUnaryOperator mapping, RecipeModifier.Operation operation) → MachineBuilderJS`

- **参数表**：`type`（`String`）— 智能接口类型名；`mapping`（`DoubleUnaryOperator`）— 将实际接口值转换为化学品输入消耗概率的运算操作数。 `operation`（`RecipeModifier.Operation`）— 运算方式。
- **返回**：当前构建器。
- **抛出**：声明校验与运行时求值规则见本节开头。
- **默认值**：`operation` 为 `null` 时使用 `MULTIPLY`。

##### `chemicalOutputChanceByInterface(String type, DoubleUnaryOperator mapping) → MachineBuilderJS`

- **参数表**：`type`（`String`）— 智能接口类型名；`mapping`（`DoubleUnaryOperator`）— 将实际接口值转换为输出概率的运算操作数。
- **返回**：当前构建器。
- **抛出**：声明校验与运行时求值规则见本节开头。
- **默认值**：操作为 `MULTIPLY`。

##### `chemicalOutputChanceByInterface(String type, DoubleUnaryOperator mapping, RecipeModifier.Operation operation) → MachineBuilderJS`

- **参数表**：`type`（`String`）— 智能接口类型名；`mapping`（`DoubleUnaryOperator`）— 将实际接口值转换为输出概率的运算操作数。 `operation`（`RecipeModifier.Operation`）— 运算方式。
- **返回**：当前构建器。
- **抛出**：声明校验与运行时求值规则见本节开头。
- **默认值**：`operation` 为 `null` 时使用 `MULTIPLY`。

##### `heatInputByInterface(String type, DoubleUnaryOperator mapping) → MachineBuilderJS`

- **参数表**：`type`（`String`）— 智能接口类型名；`mapping`（`DoubleUnaryOperator`）— 将实际接口值转换为热量输入的运算操作数。
- **返回**：当前构建器。
- **抛出**：声明校验与运行时求值规则见本节开头。
- **默认值**：操作为 `MULTIPLY`。

##### `heatOutputByInterface(String type, DoubleUnaryOperator mapping) → MachineBuilderJS`

- **参数表**：`type`（`String`）— 智能接口类型名；`mapping`（`DoubleUnaryOperator`）— 将实际接口值转换为输出数量的运算操作数。
- **返回**：当前构建器。
- **抛出**：声明校验与运行时求值规则见本节开头。
- **默认值**：操作为 `MULTIPLY`。

示例：

```javascript
machine
    .chemicalInputByInterface("chemical_rate", value => 1 + value / 100)
    .chemicalOutputChanceByInterface("quality", value => 0.5 + value / 200, MMCR.getAPI().modifierOperation().MULTIPLY)
    .heatInputByInterface("temperature", value => 1 + value / 200)
```

#### 端口谓词与等级快捷

`MachineBuilderJS` 支持全部[共用端口谓词](#port-selectors)。下表也列出机器构建器上的等级工厂和 `smartInterfaceBlock()` 别名。

| 方法 | 返回 | 描述 |
| --- | --- | --- |
| `anyOfItemInput()` / `anyOfItemOutput()` | `BlockPredicate` | 物品输入 / 输出端口并集。 |
| `anyOfFluidInput()` / `anyOfFluidOutput()` | `BlockPredicate` | 流体输入 / 输出端口并集。 |
| `anyOfEnergyInput()` / `anyOfEnergyOutput()` | `BlockPredicate` | 能量输入 / 输出端口并集。 |
| `anyOfItemPorts()` / `anyOfFluidPorts()` / `anyOfEnergyPorts()` | `BlockPredicate` | 对应端口族的输入与输出并集。 |
| `anyOfChemicalPorts()` / `anyOfRadioactiveChemicalPorts()` / `anyOfHeatPorts()` | `BlockPredicate` | Mekanism 化学品、放射性化学品或热量端口并集。 |
| `anyOfUpgradeBus()` | `BlockPredicate` | 所有升级总线并集。 |
| `anyOfPort(String...)` | `BlockPredicate` | 指定端口的并集。 |
| `parallelControllers()` / `factoryController()` | `BlockPredicate` | 分别匹配并行控制器和工厂控制器。 |
| `smartInterfaceBlock()` / `smartInterface()` | `BlockPredicate` | 内置智能接口谓词。 |
| `dataStorage()` | `BlockPredicate` | 内置数据存储谓词。 |
| `itemInputTier(String)` / `itemOutputTier(String)` | `PortTierRequirementSpec` | 物品端口最低等级，完整可选值见[端口需求](#port-requirements)。 |
| `fluidInputTier(String)` / `fluidOutputTier(String)` | `PortTierRequirementSpec` | 流体端口最低等级。 |
| `energyInputTier(String)` / `energyOutputTier(String)` | `PortTierRequirementSpec` | 能量端口最低等级。 |
| `chemicalInputTier(String)` / `chemicalOutputTier(String)` | `PortTierRequirementSpec` | 化学品端口最低等级：`basic`、`advanced`、`elite`、`ultimate`。 |
| `radioactiveChemicalInputTier()` / `radioactiveChemicalOutputTier()` | `PortTierRequirementSpec` | 放射性化学品端口存在性需求，无等级参数。 |
| `heatInputTier()` / `heatOutputTier()` | `PortTierRequirementSpec` | 热量端口存在性需求，无等级参数。 |

Mekanism 化学品、放射性化学品与热量端口谓词在 Mekanism 未加载时匹配不到方块。

#### 终结

##### `createObject() → MachineRegistration`

- **参数表**：无。
- **返回**：不可变 `MachineRegistration`；`registration.allowedModifierIds()` 返回这台机器支持的修饰符 ID 集合。
- **抛出**：`IllegalArgumentException`/`IllegalStateException`：见上文角色/主机/模块互斥规则；`ApiRegistrationException`：声音 ID 非法或机器注册窗口已关闭。
- **默认值**：无显式默认；未设置字段使用构建器初始化值。
- **示例**：

```javascript
const registration = machine.createObject()
```

##### `registerObject() → void`

- **参数表**：无。
- **返回**：无；调用 `createObject()` 并将结果提交到当前机器注册窗口。
- **抛出**：同 `createObject()`；机器注册窗口已冻结时抛 `ApiRegistrationException`。
- **默认值**：无。
- **示例**：

```javascript
machine.registerObject()
```

##### `register() → MachineBuilderJS`

- **参数表**：无。
- **返回**：当前构建器，便于继续链式调用。
- **抛出**：同 `registerObject()`。
- **默认值**：无。
- **示例**：

```javascript
event.createMachine("example:press").displayNameKey("machine.example.press").register()
```

### `SmartInterfaceTypeBuilderJS`

> 内部类，定义在 `cn.howxu.mmcr.compat.kubejs.MachineBuilderJS.SmartInterfaceTypeBuilderJS`。由 `MachineBuilderJS.smartInterface(...)` 返回，必须调用 `end()` 回到父构建器。

**字段**

| 名称 | 类型 | 描述 |
|------|------|------|
| `type` | `String` | 智能接口类型名。 |
| `minValue` | `float` | 最小值。 |
| `maxValue` | `float` | 最大值。 |
| `priority` | `int` | 声明中的优先级字段，初始 `0`；当前未参与运行时排序或接口选择。 |
| `valueType` | `SmartInterfaceType.ValueType` | 值类型，初始 `FLOAT`。 |

**方法**

#### `priority(int priority) → SmartInterfaceTypeBuilderJS`

- **参数表**：`priority`（`int`）— 保存到智能接口类型声明的字段；当前实现未按它排序或选择接口，因此没有数字大优先或数字小优先的生效规则。
- **返回**：当前内部构建器。
- **抛出**：无。
- **默认值**：`0`。
- **示例**：

```javascript
machine.smartInterface("speed", 0, 100).priority(5).end()
```

这里的 `5` 只会被保存，不能用它让某个接口类型先显示，或让某个接口方块的值覆盖其他方块；它也不控制配方搜索顺序。

源码：[接口类型字段](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/80fd9220075a26a4bb77386a31b83fccc9ec7c3f/src/main/java/cn/howxu/mmcr/api/machine/SmartInterfaceType.java)、[接口类型同步与参数列表](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/80fd9220075a26a4bb77386a31b83fccc9ec7c3f/src/main/java/cn/howxu/mmcr/internal/tile/SmartInterfaceBlockEntity.java)。

#### `valueType(String valueType) → SmartInterfaceTypeBuilderJS`

- **参数表**：`valueType`（`String`）— `float`（默认）、`int` 或 `integer`；不区分大小写。
- **返回**：当前内部构建器。
- **抛出**：`IllegalArgumentException`：字符串不是允许值；`null` 或空白字符串回退到 `FLOAT`。
- **默认值**：`FLOAT`。
- **示例**：

```javascript
machine.smartInterface("mode", 1, 3).valueType("integer").end()
```

#### `end() → MachineBuilderJS`

- **参数表**：无。
- **返回**：父 `MachineBuilderJS`。
- **抛出**：`IllegalArgumentException`：范围或类型非法时由机器定义阶段抛异常。
- **默认值**：无。
- **示例**：

```javascript
machine.smartInterface("mode", 1, 3).priority(1).valueType("integer").end()
```

:::warning 注意事项

- 智能接口的最小值必须小于等于最大值；`INTEGER` 类型还要求最值和默认值是整数。
- `end()` 之前的 `priority`/`valueType` 顺序任意；多次调用同一方法以最后一次为准。
- 同一 `MachineBuilderJS` 上 `smartInterface(type, ...)` 可以调用多次，类型名重复时由机器注册阶段拒绝。
:::
## 6. 结构构建器

### `MachineStructureBuilderJS`

> `cn.howxu.mmcr.compat.kubejs.MachineStructureBuilderJS` 是 `MMCRServerEventJS.createStructure` 返回的服务器端结构注册构建器。

**字段**

| 名称 | 类型 | 默认值 | 描述 |
|------|------|------|------|
| `pattern` | `BlockArray` | 空 | 主结构模式，由 `pattern(...)` 累积。 |
| `portRequirements` | `PortRequirementSpec` | `PortRequirementSpec.none()` | 主结构端口数量需求。 |
| `portTierRequirements` | `PortTierRequirementSpec` | `PortTierRequirementSpec.none()` | 主结构端口最低等级。 |
| `dynamicPatterns` | `List<DynamicPatternSpec>` | 空 | 动态模式列表。 |
| `requirements` | `MachineStructureRequirements` | `EMPTY` | 累积的结构需求（等级槽位、修饰器等）。 |

**创建**

公开构造器为 `MachineStructureBuilderJS(Identifier id)` 和 `MachineStructureBuilderJS(String id)`。脚本通常通过 `event.createStructure(id)` 调用。

**方法**

#### 扁平式声明

##### `stateSensitive() → MachineStructureBuilderJS`

- **参数表**：无。
- **返回**：当前构建器；结构匹配变为状态敏感。
- **抛出**：无。
- **默认值**：`false`（状态不敏感）。
- **示例**：

```javascript
event.createStructure("example:press").stateSensitive()
```

##### `stateInsensitive() → MachineStructureBuilderJS`

- **参数表**：无。
- **返回**：当前构建器；显式关闭状态敏感。
- **抛出**：无。
- **默认值**：`false`。
- **示例**：

```javascript
event.createStructure("example:press").stateInsensitive()
```

##### `pattern(String... rows) → MachineStructureBuilderJS`

- **参数表**：`rows`（`String...`）— 同一 z 层的多个 y 行；同一字符串内每个字符对应一行从左到右的不同 x 位置。空字符串作 0 字符处理。
- **返回**：当前构建器。
- **抛出**：`IllegalArgumentException`：每行宽度不一致或行数与已有层不同。
- **默认值**：无；首次调用前 `pattern` 为空 `BlockArray`。
- **示例**：

```javascript
event.createStructure("example:press")
    .pattern("CCC", "CBC", "CCC")
```

##### `patternAll(List<List<String>> slices) → MachineStructureBuilderJS`

- **参数表**：`slices`（`List<List<String>>`）— 多个 z 层。
- **返回**：当前构建器。
- **抛出**：`IllegalArgumentException`：列表为空或每层之间尺寸不一致。
- **默认值**：无。
- **示例**：

```javascript
structure.patternAll([
    ["CCC"],
    ["CBC"],
    ["CCC"]
])
```

##### `set(String symbol, Object value) → MachineStructureBuilderJS`

- **参数表**：`symbol`（`String`）— 单字符模式符号；`value`（`Object`）— `String`（方块 ID）、`Block`、`BlockState`、内部 `BlockPredicate` 或 `LevelSlot`。
- **返回**：当前构建器。
- **抛出**：`IllegalArgumentException`：符号不是单个非空格字符；`IllegalStateException`：符号在当前模式中不存在。
- **默认值**：未绑定字符保持为 `air()`。
- **示例**：

```javascript
structure.set("C", "minecraft:iron_block")
structure.set("L", api.levelSlot("example:coil"))
```

##### `controller(String symbol) → MachineStructureBuilderJS`

- **参数表**：`symbol`（`String`）— 控制器的字符。
- **返回**：当前构建器。
- **抛出**：`IllegalArgumentException`：符号不是单个非空格字符；`IllegalStateException`：符号未在 `pattern(...)` 中出现。
- **默认值**：脚本构建器初始化时调用 `noController()`，不会自动猜测控制器字符；需要显式 `controller(symbol)`。
- **示例**：

```javascript
structure.controller("C")
```

##### `modifier(String symbol, ModifierUse use) → MachineStructureBuilderJS`

- **参数表**：`symbol`（`String`）— 模式字符；`use`（`ModifierUse`）— 通过 `KubeJSApi.modifierUse(...)` 创建的修饰器使用规则。
- **返回**：当前构建器。
- **抛出**：`IllegalArgumentException`：符号不是单个非空格字符；`NullPointerException`：`use` 为空。 这一步记录替换规则；提交结构时还会检查修饰符是否已注册且被机器[显式允许](#allow-modifier)。
- **默认值**：无。
- **示例**：

```javascript
const api = event.getAPI()
structure.modifier("M", api.modifierUse("example:speed", api.block("minecraft:diamond_block")))
```

##### `portRequirements(PortRequirementSpec requirements) → MachineStructureBuilderJS`

- **参数表**：`requirements`（`PortRequirementSpec`）— 通常由 `api.portRequirements(...)` 创建。
- **返回**：当前构建器。
- **抛出**：`NullPointerException`：`requirements` 为空。
- **默认值**：`PortRequirementSpec.none()`。
- **示例**：

```javascript
structure.portRequirements(api.portRequirements({ item_input_bus: 1 }))
```

##### `portTierRequirements(PortTierRequirementSpec requirements) → MachineStructureBuilderJS`

- **参数表**：`requirements`（`PortTierRequirementSpec`）— 通常由 `api.portTierRequirements(...)` 创建。
- **返回**：当前构建器。
- **抛出**：`NullPointerException`：`requirements` 为空。
- **默认值**：`PortTierRequirementSpec.none()`。
- **示例**：

```javascript
structure.portTierRequirements(api.portTierRequirements(["item_input_bus>=normal"]))
```

##### `dynamicPattern(DynamicPatternSpec pattern) → MachineStructureBuilderJS`

- **参数表**：`pattern`（`DynamicPatternSpec`）— 动态模式定义。
- **返回**：当前构建器。
- **抛出**：`NullPointerException`：`pattern` 为空。
- **默认值**：空列表。
- **示例**：

```javascript
structure.dynamicPattern(myDynamicPattern)
```

##### `build() → void`

- **参数表**：无。
- **返回**：无；把当前结构登记到服务端 KubeJS 内容事务。
- **抛出**：`IllegalStateException`：当前不在 KubeJS 服务器脚本加载事务中；其他结构校验失败由事务处理。
- **默认值**：无。
- **示例**：

```javascript
event.createStructure("example:press")
    .pattern("C")
    .set("C", "minecraft:iron_block")
    .controller("C")
    .build()
```

#### 阶段式声明

`MachineStructureBuilderJS` 有顶层式和回调式两种模式。`pattern` / `set` / `controller` / `modifier` 与 `fullStructure(...)` 属于顶层式；`mainStructure` / `expandStructure` / `extension(Consumer)` 属于回调式，两种模式不能混用。`fullStructure` 可以把顶层已累积的模式封装为完整阶段。

##### `fullStructure(PortRequirementSpec ports, PortTierRequirementSpec tiers, List<DynamicPatternSpec> dynamicPatterns, MachineStructureRequirements requirements) → MachineStructureBuilderJS`

- **参数表**：`ports`/`tiers`/`dynamicPatterns`/`requirements`（对应 `MachineStructureBuilder` 的 `fullStructure(...)` 形参）— 都允许 `null`，表示该项无新增。
- **返回**：当前构建器。
- **抛出**：`IllegalStateException`：已切换为回调式 API；事务或 `MachineStructureRequirements` 校验失败向上传递。
- **默认值**：把当前 `pattern/requirements` 与新增 `requirements` 合并。
- **示例**：

```javascript
structure.fullStructure(api.portRequirements({}), api.portTierRequirements([]), [], MachineStructureRequirements.EMPTY)
```

##### `fullStructure(BlockArray pattern) → MachineStructureBuilderJS`

- **参数表**：`pattern`（`BlockArray`）— 完整结构的方块数组。
- **返回**：当前构建器。
- **抛出**：`IllegalStateException`：已切换为回调式 API；`NullPointerException`：`pattern` 为空。
- **默认值**：端口和动态模式需求为空。
- **示例**：

```javascript
structure.fullStructure(blockArray)
```

##### `fullStructure(BlockArray pattern, PortRequirementSpec ports, PortTierRequirementSpec tiers, List<DynamicPatternSpec> dynamicPatterns, MachineStructureRequirements requirements) → MachineStructureBuilderJS`

- **参数表**：`pattern` 不允许 `null`；其他参数由 `Declaration` 规范化和校验。
- **返回**：当前构建器。
- **抛出**：同前两个重载。
- **默认值**：合并当前需求。
- **示例**：

```javascript
structure.fullStructure(alt, null, null, [], MachineStructureRequirements.EMPTY)
```

##### `mainStructure(Consumer<MachineStructureStageBuilderJS> consumer) → MachineStructureBuilderJS`

- **参数表**：`consumer`（`Consumer<MachineStructureStageBuilderJS>`）— 主结构配置回调。
- **返回**：当前构建器。
- **抛出**：`IllegalStateException`：已经声明过主结构或混用了扁平式 API；`NullPointerException`：消费者为空。
- **默认值**：无。
- **示例**：

```javascript
structure.mainStructure(stage => stage
    .pattern("CCC", "CBC", "CCC")
    .set("C", "minecraft:iron_block")
    .controller("C")
)
```

##### `expandStructure(Consumer<MachineStructureStageBuilderJS> consumer) → MachineStructureBuilderJS`

- **参数表**：`consumer`（`Consumer<MachineStructureStageBuilderJS>`）— 扩展结构配置回调。
- **返回**：当前构建器。
- **抛出**：`IllegalStateException`：未先调用 `mainStructure` 或混用了扁平式 API；`NullPointerException`：消费者为空。
- **默认值**：无。
- **示例**：

```javascript
structure.mainStructure(stage => stage.pattern("CX").controller("C").set("X", "minecraft:iron_block"))
       .expandStructure(stage => stage.pattern("CXX").controller("C").set("X", "minecraft:iron_block"))
```

##### `extension(BlockArray pattern) → MachineStructureBuilderJS`（Java 侧）

- **参数表**：`pattern`（`BlockArray`）— 附属结构方块数组。该重载标记 `@HideFromJS`，脚本使用 `extension(stage => ...)`。
- **返回**：当前构建器。
- **抛出**：`IllegalStateException`：未先声明主结构或混用了回调式 API；`NullPointerException`：`pattern` 为空。
- **默认值**：端口和动态模式需求为空。
- **示例**：

```javascript
structure.extension(extensionBlockArray)
```

##### `extension(BlockArray pattern, PortRequirementSpec ports, PortTierRequirementSpec tiers, List<DynamicPatternSpec> dynamicPatterns, MachineStructureRequirements requirements) → MachineStructureBuilderJS`

- **参数表**：与 `fullStructure` 类似，标记为 `@HideFromJS`。
- **返回**：当前构建器。
- **抛出**：同其他 `extension` 重载。
- **默认值**：无。
- **示例**：

```javascript
structure.extension(ext, null, null, [], MachineStructureRequirements.EMPTY)
```

##### `extension(Consumer<MachineStructureStageBuilderJS> consumer) → MachineStructureBuilderJS`

- **参数表**：`consumer`（`Consumer<MachineStructureStageBuilderJS>`）— 附属结构配置回调。
- **返回**：当前构建器。
- **抛出**：`IllegalStateException`：未先声明主结构或混用了扁平式 API；`NullPointerException`：消费者为空。
- **默认值**：无。
- **示例**：

```javascript
structure.extension(stage => stage.pattern("Y").set("Y", "minecraft:iron_block"))
```

#### 端口谓词与等级快捷

`MachineStructureBuilderJS` 支持全部[共用端口谓词](#port-selectors)。下表列出常用谓词和等级工厂：

| 方法 | 返回 | 描述 |
| --- | --- | --- |
| `anyOfItemInput()` | `BlockPredicate` | 所有物品输入端口并集。 |
| `anyOfItemOutput()` | `BlockPredicate` | 所有物品输出端口并集。 |
| `anyOfFluidInput()` | `BlockPredicate` | 所有流体输入端口并集。 |
| `anyOfFluidOutput()` | `BlockPredicate` | 所有流体输出端口并集。 |
| `anyOfEnergyInput()` | `BlockPredicate` | 所有能量输入端口并集。 |
| `anyOfEnergyOutput()` | `BlockPredicate` | 所有能量输出端口并集。 |
| `anyOfItemPorts()` | `BlockPredicate` | 所有物品输入与输出端口并集。 |
| `anyOfFluidPorts()` | `BlockPredicate` | 所有流体输入与输出端口并集。 |
| `anyOfEnergyPorts()` | `BlockPredicate` | 所有能量输入与输出端口并集。 |
| `anyOfChemicalPorts()` | `BlockPredicate` | Mekanism 化学品输入与输出端口并集。 |
| `anyOfRadioactiveChemicalPorts()` | `BlockPredicate` | Mekanism 放射性化学品输入与输出端口并集。 |
| `anyOfHeatPorts()` | `BlockPredicate` | Mekanism 热量输入与输出端口并集。 |
| `anyOfUpgradeBus()` | `BlockPredicate` | 所有升级总线并集。 |
| `anyOfPort(String...)` | `BlockPredicate` | 指定端口 ID 列表的并集。 |
| `factoryController()` | `BlockPredicate` | 内置工厂控制器。 |
| `parallelControllers()` | `BlockPredicate` | 所有并行控制器。 |
| `smartInterface()` | `BlockPredicate` | 内置智能接口。 |
| `dataStorage()` | `BlockPredicate` | 内置数据存储。 |
| `itemInputTier(String)` | `PortTierRequirementSpec` | 物品输入端口的等级规格。 |
| `itemOutputTier(String)` | `PortTierRequirementSpec` | 物品输出端口的等级规格。 |
| `fluidInputTier(String)` | `PortTierRequirementSpec` | 流体输入端口的等级规格。 |
| `fluidOutputTier(String)` | `PortTierRequirementSpec` | 流体输出端口的等级规格。 |
| `energyInputTier(String)` | `PortTierRequirementSpec` | 能量输入端口的等级规格。 |
| `energyOutputTier(String)` | `PortTierRequirementSpec` | 能量输出端口的等级规格。 |
| `chemicalInputTier(String)` | `PortTierRequirementSpec` | 化学品输入端口的等级规格。 |
| `chemicalOutputTier(String)` | `PortTierRequirementSpec` | 化学品输出端口的等级规格。 |
| `radioactiveChemicalInputTier()` | `PortTierRequirementSpec` | 放射性化学品输入端口存在性需求，无等级参数。 |
| `radioactiveChemicalOutputTier()` | `PortTierRequirementSpec` | 放射性化学品输出端口存在性需求，无等级参数。 |
| `heatInputTier()` | `PortTierRequirementSpec` | 热量输入端口存在性需求，无等级参数。 |
| `heatOutputTier()` | `PortTierRequirementSpec` | 热量输出端口存在性需求，无等级参数。 |

各等级工厂的完整字符串可选值与匹配规则见[端口等级与端口需求](#port-requirements)。

Mekanism 化学品、放射性化学品与热量端口谓词在 Mekanism 未加载时匹配不到方块。

#### 终结

##### `createObject() → MachineStructureDefinition`

- **参数表**：无。
- **返回**：不可变 `MachineStructureDefinition`；可在不调用 `build()` 的情况下使用，例如单元测试。
- **抛出**：`IllegalStateException`：声明顺序与 API 模式冲突；`NullPointerException`：必填字段为空。
- **默认值**：没有声明时退化为一个空模式声明。
- **示例**：

```javascript
const definition = builder.createObject()
```

#### `PatternEntry`

> 内部 record `cn.howxu.mmcr.compat.kubejs.MachineStructureBuilderJS.PatternEntry`，保留在 KubeJS 端供已绑定 `BlockPredicate` 的字符值在 `set(symbol, value)` 中复用。

**字段**

| 名称 | 类型 | 描述 |
|------|------|------|
| `base` | `BlockPredicate` | 字符对应的基础方块谓词。 |

**示例**

```javascript
const entry = new (Java.loadClass("cn.howxu.mmcr.compat.kubejs.MachineStructureBuilderJS$PatternEntry"))(api.block("minecraft:iron_block"))
structure.set("X", entry)
```

:::warning 注意事项

- 模式字符必须是非空格单个字符；空格表示该位置不校验。
- 不同 `pattern(...)` 调用必须保持相同宽度与高度，否则抛 `IllegalArgumentException`。
- 阶段式 API 与扁平式 API 不能混用；一旦调用 `mainStructure` / `expandStructure` / `extension(Consumer)`，再调用 `pattern`/`set`/`controller`/`modifier` 也会抛 `IllegalStateException`。
- `fullStructure(BlockArray)` 系列使用底层 `api.machine` 类型，没有 `@HideFromJS`；`extension(BlockArray)` 的两个重载被隐藏，脚本使用回调重载。`pattern(List<String>)` 在顶层与阶段构建器上也被隐藏，脚本使用可变参数或 `patternAll`。
- `PatternEntry` 不会修改需求（修饰器、等级槽位）；如果需要把同一字符绑定为多种替换，请多次调用 `modifier(symbol, use)`。
:::
### `MachineStructureStageBuilderJS`

> `cn.howxu.mmcr.compat.kubejs.MachineStructureStageBuilderJS` 是 `mainStructure` / `expandStructure` / `extension` 回调收到的临时构建器，只作用于当前阶段。

**字段**

| 名称 | 类型 | 默认值 | 描述 |
|------|------|------|------|
| `portRequirements` | `PortRequirementSpec` | `none` | 当前阶段端口数量需求。 |
| `portTierRequirements` | `PortTierRequirementSpec` | `none` | 当前阶段端口最低等级。 |
| `dynamicPatterns` | `List<DynamicPatternSpec>` | 空 | 当前阶段动态模式列表。 |

**方法**

#### `pattern(String... rows) → MachineStructureStageBuilderJS`

- **参数表**：`rows`（`String...`）— 同一 z 层的多个 y 行。
- **返回**：当前阶段构建器。
- **抛出**：`IllegalArgumentException`：行宽度或高度不一致。
- **默认值**：无。
- **示例**：

```javascript
mainStructure(stage => stage.pattern("CCC", "CBC", "CCC"))
```

#### `patternAll(List<List<String>> slices) → MachineStructureStageBuilderJS`

- **参数表**：`slices`（`List<List<String>>`）— 多个 z 层。
- **返回**：当前阶段构建器。
- **抛出**：`IllegalArgumentException`：列表为空或层之间尺寸不一致。
- **默认值**：无。
- **示例**：

```javascript
mainStructure(stage => stage.patternAll([
    ["CCC"],
    ["CBC"],
    ["CCC"]
]))
```

#### `set(String symbol, Object value) → MachineStructureStageBuilderJS`

- **参数表**：`symbol`（`String`）— 字符；`value`（`Object`）— `String`、`Block`、`BlockState`、内部 `BlockPredicate` 或 `LevelSlot`。
- **返回**：当前阶段构建器。
- **抛出**：`IllegalArgumentException`：字符非法；`IllegalStateException`：字符未在 `pattern(...)` 中出现。
- **默认值**：未绑定字符保持为 `air()`。
- **示例**：

```javascript
mainStructure(stage => stage.set("C", "minecraft:iron_block"))
```

#### `modifier(String symbol, ModifierUse use) → MachineStructureStageBuilderJS`

- **参数表**：`symbol`（`String`）— 字符；`use`（`ModifierUse`）— 通过 `KubeJSApi.modifierUse(...)` 创建。
- **返回**：当前阶段构建器。
- **抛出**：`IllegalArgumentException`：字符非法；`NullPointerException`：`use` 为空。 这一步记录替换规则；提交结构时还会检查修饰符是否已注册且被机器[显式允许](#allow-modifier)。
- **默认值**：无。
- **示例**：

```javascript
mainStructure(stage => stage.modifier("M", api.modifierUse("example:speed", api.block("minecraft:diamond_block"))))
```

#### `controller(String symbol) → MachineStructureStageBuilderJS`

- **参数表**：`symbol`（`String`）— 控制器字符。
- **返回**：当前阶段构建器。
- **抛出**：`IllegalArgumentException`：字符非法；`IllegalStateException`：字符未在 `pattern(...)` 中出现。
- **默认值**：阶段构建器初始化时调用 `noController()`；控制器字符需显式声明，扩展/附属阶段不需要时可不声明。
- **示例**：

```javascript
mainStructure(stage => stage.controller("C"))
```

#### `portRequirements(PortRequirementSpec requirements) → MachineStructureStageBuilderJS`

- **参数表**：`requirements`（`PortRequirementSpec`）— 当前阶段端口需求。
- **返回**：当前阶段构建器。
- **抛出**：`NullPointerException`：`requirements` 为空。
- **默认值**：`PortRequirementSpec.none()`。
- **示例**：

```javascript
mainStructure(stage => stage.portRequirements(api.portRequirements({ item_input_bus: 1 })))
```

#### `portTierRequirements(PortTierRequirementSpec requirements) → MachineStructureStageBuilderJS`

- **参数表**：`requirements`（`PortTierRequirementSpec`）— 当前阶段端口最低等级。
- **返回**：当前阶段构建器。
- **抛出**：`NullPointerException`：`requirements` 为空。
- **默认值**：`PortTierRequirementSpec.none()`。
- **示例**：

```javascript
mainStructure(stage => stage.portTierRequirements(api.portTierRequirements(["item_input_bus>=normal"])))
```

#### `dynamicPattern(DynamicPatternSpec pattern) → MachineStructureStageBuilderJS`

- **参数表**：`pattern`（`DynamicPatternSpec`）— 动态模式。
- **返回**：当前阶段构建器。
- **抛出**：`NullPointerException`：`pattern` 为空。
- **默认值**：空列表。
- **示例**：

```javascript
mainStructure(stage => stage.dynamicPattern(myDynamicPattern))
```

#### 端口谓词与等级快捷

阶段构建器也支持全部[共用端口谓词](#port-selectors)。下表列出常用谓词和等级工厂：

| 方法 | 返回 | 描述 |
| --- | --- | --- |
| `anyOfItemInput()` / `anyOfItemOutput()` | `BlockPredicate` | 物品输入 / 输出端口并集。 |
| `anyOfFluidInput()` / `anyOfFluidOutput()` | `BlockPredicate` | 流体输入 / 输出端口并集。 |
| `anyOfEnergyInput()` / `anyOfEnergyOutput()` | `BlockPredicate` | 能量输入 / 输出端口并集。 |
| `anyOfItemPorts()` / `anyOfFluidPorts()` / `anyOfEnergyPorts()` | `BlockPredicate` | 对应端口族的输入与输出并集。 |
| `anyOfChemicalPorts()` / `anyOfRadioactiveChemicalPorts()` / `anyOfHeatPorts()` | `BlockPredicate` | Mekanism 化学品、放射性化学品或热量端口并集。 |
| `anyOfUpgradeBus()` | `BlockPredicate` | 所有升级总线并集。 |
| `anyOfPort(String...)` | `BlockPredicate` | 指定端口的并集。 |
| `factoryController()` / `parallelControllers()` / `smartInterface()` | `BlockPredicate` | 内置控制器或智能接口谓词。 |
| `itemInputTier(String)` / `itemOutputTier(String)` | `PortTierRequirementSpec` | 物品端口最低等级，完整可选值见[端口需求](#port-requirements)。 |
| `fluidInputTier(String)` / `fluidOutputTier(String)` | `PortTierRequirementSpec` | 流体端口最低等级。 |
| `energyInputTier(String)` / `energyOutputTier(String)` | `PortTierRequirementSpec` | 能量端口最低等级。 |
| `chemicalInputTier(String)` / `chemicalOutputTier(String)` | `PortTierRequirementSpec` | 化学品端口最低等级：`basic`、`advanced`、`elite`、`ultimate`。 |
| `radioactiveChemicalInputTier()` / `radioactiveChemicalOutputTier()` | `PortTierRequirementSpec` | 放射性化学品端口存在性需求，无等级参数。 |
| `heatInputTier()` / `heatOutputTier()` | `PortTierRequirementSpec` | 热量端口存在性需求，无等级参数。 |

Mekanism 化学品、放射性化学品与热量端口谓词在 Mekanism 未加载时匹配不到方块。

#### `build() → MachineStructureDefinition.Declaration`

- **参数表**：无。
- **返回**：一个 `Declaration` 对象；父 `MachineStructureBuilderJS` 会把它封装为 `fullStructure` 或 `extension` 阶段。
- **抛出**：`IllegalStateException`：缺少数组尺寸校验或 `set` 不一致；`NullPointerException`：必要数据缺失。
- **默认值**：未绑定字符保持为 `air()`。
- **示例**：

```javascript
// 在 MachineStructureBuilderJS.mainStructure(...) 回调内
stage.pattern("X").set("X", "minecraft:iron_block").controller("X")
```

:::warning 注意事项

- 父构建器在 `mainStructure` / `expandStructure` / `extension` 回调结束时立即取出阶段声明；之后再修改保存的阶段构建器不会改变已取出的声明。
- 同一个阶段内的字符必须通过 `pattern(...)` 声明，缺失字符不能 `set`。
- 等级槽位通过 `set(symbol, levelSlot)` 自动登记在当前阶段的 `requirements` 中。
:::
## 7. 配方

### 两类配方构建器

| 路径 | 对象与入口 | IO 参数 | 终结与发布 |
| --- | --- | --- | --- |
| 数据驱动 schema | `ServerEvents.recipes` 中 `event.custom({type: "mmcr:machine_recipe", ...})` 返回 KubeJS `KubeRecipe` | JSON；schema 的 `custom` 接受字符串方向 `"input"` / `"output"` | KubeJS 收集配方，再由数据包同步桥接进入 MMCR。 |
| 编程式 JavaScript 桥接 | `new MachineRecipeBuilderJS(String/Identifier id)`，用 `Java.loadClass` 取得类 | `MachineIngredient`、`MachineRequirement`、`RecipeIoDeclaration`；`custom` 接受 `RecipeModifier.IOType` | `createObject()` 只构造，`build()` 在活动服务端事务内登记，否则走静态注册。 |

两者的方法名并不完全相同。schema 有 `chemicalInputChance` 与 `smartInterfaceInputRange`；编程式构建器使用 `chemicalInput(..., consumeChance)` 与三参数 `smartInterfaceInput`。不要把 `MachineRecipeBuilderJS` 与 Java 底层 `api.recipe.MachineRecipeBuilder` 或附属 Mod 的 `publicapi.recipe.RecipeDraft` 混用。

### 环境需求 {#environment-requirements}

维度、群系、坐标、天气和时间决定配方能否启动。多条需求必须同时满足；它们不消耗资源，不占用输入端口，也不计入配方排序的输入条目数。已扣料的批次不会因为天气或时间变化而中断，下一批重新检查。

编程式 `MachineRecipeBuilderJS` 和 `event.custom(...)` 返回的 MMCR 配方对象都实现了 [`EnvironmentRecipeJS`](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/5150907b6f716eb236474bb4cb3c226918100822/src/main/java/cn/howxu/mmcr/compat/kubejs/EnvironmentRecipeJS.java)。在配方上调用以下方法会**追加**一条需求并返回当前对象。也可以先用 `MMCR.getAPI()` 创建需求，再用 `.addRequirement(requirement)` 追加；`.requirements([...])` 则会**替换**原有需求列表，小心覆盖已有的物品输入和输出。

```javascript
ServerEvents.recipes(event => {
    const api = MMCR.getAPI()
    event.custom({
        type: 'mmcr:machine_recipe',
        recipe_pool: 'mmcr_kubejs:kubejs_blast_furnace',
        tick_time: 100,
        requirements: [
            { type: 'minecraft:item', io: 'input', item: 'minecraft:dirt', count: 1 },
            { type: 'minecraft:item', io: 'output', stack: { id: 'minecraft:coarse_dirt', count: 1 } }
        ]
    })
    .dimensionRequirement('minecraft:overworld')
    .biomeRequirement(['minecraft:desert', '#minecraft:is_ocean'], true)
    .positionRequirement({ y: '[64,)' })
    .addRequirement(api.weatherRequirement('clear'))
    .timeRequirement(['[18000,24000]', '[0,6000]'])
    .id('example:dry_dirt')
})
```

上例的天气条件也可以直接写成 `.weatherRequirement('clear')`。若直接写数据包 JSON 或 `event.custom` 的 `requirements` 数组，把下面五项追加到原有物品条目后即可，**不用再调用快捷方法**。类型命名空间是 `minecraft`；`io` 默认且只能是 `input`。JSON 中的列表字段即使只有一个值也要写成数组。

```json
[
  { "type": "minecraft:dimension", "dimensions": ["minecraft:overworld"] },
  { "type": "minecraft:biome", "biomes": ["minecraft:desert", "#minecraft:is_ocean"], "blacklist": true },
  { "type": "minecraft:position", "y": "[64,)" },
  { "type": "minecraft:weather", "weather": ["clear"] },
  { "type": "minecraft:time", "time": ["[18000,24000]", "[0,6000]"] }
]
```

- **维度与群系**：检查控制器所在维度和控制器方块处的群系，不看输入仓或玩家的位置。群系 ID 和 `#` 标签可混用。维度、群系、天气在同一条需求内任选其一，`blacklist: true` 则排除整组。上例既排除沙漠，也排除海洋标签下的群系。
- **坐标**：各轴同时生效，至少限制一轴。方括号包含端点，圆括号不包含，留空的一端不限。`[64,)` 表示 ≥ 64，`[-64,0)` 表示 −64 至 −1。`(0,1)` 不含整数，单独写 `(,)` 也没有实际限制，均无效。
- **天气**：`clear`、`rain`、`thunder` 互斥。接受雨天和雷暴要写 `.weatherRequirement(['rain', 'thunder'])`。不支持天气的维度直接通过天气检查，即使启用了黑名单；若只允许主世界，另加维度需求。
- **时间**：所有维度都按主世界时钟判断，一天 24000 tick。每段必须是闭区间 `[开始,结束]`，开始为 0–23999，结束为 1–24000，开始不能晚于结束。多段取并集。tick 0 是 06:00，18000 是午夜，结束值 24000 包含下一轮的 tick 0。要表示 00:00–12:00，按上例拆成两段，不能写 `[18000,6000]`。

坐标和时间均不接受 `blacklist` 字段，即使写 `false` 也会被拒绝。JEI 将环境条件显示为[说明行](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/5150907b6f716eb236474bb4cb3c226918100822/src/main/java/cn/howxu/mmcr/compat/jei/recipe/EnvironmentRecipeLine.java)，不占原料槽。把鼠标移到维度、群系或天气行上，按住 Shift 可查看允许的值。

参考：[数据包解码测试](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/5150907b6f716eb236474bb4cb3c226918100822/src/test/java/cn/howxu/mmcr/api/recipe/MachineRecipeJsonTest.java)、[脚本追加与替换示例](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/5150907b6f716eb236474bb4cb3c226918100822/src/gametest/kubejs/server_scripts/environment_requirements.js)、[坐标区间](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/5150907b6f716eb236474bb4cb3c226918100822/src/main/java/cn/howxu/mmcr/api/recipe/requirement/CoordinateRange.java)、[时间区间](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/5150907b6f716eb236474bb4cb3c226918100822/src/main/java/cn/howxu/mmcr/api/recipe/requirement/TimeRequirement.java)、[Java 公共 API](JavaAPI#environment-requirements)。

### `MachineRecipeBuilderJS`

源码：[MachineRecipeBuilderJS.java](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/6958be1c356961684faa22057ce16a40cd6b4245/src/main/java/cn/howxu/mmcr/compat/kubejs/MachineRecipeBuilderJS.java)。该类不继承 `BuilderBase`，没有机器注册构建器的 `register()`；`MMCRServerEventJS` 也没有 `createRecipe` 方法。

#### 创建、字段与默认值

公开构造器为 `MachineRecipeBuilderJS(String id)` 和 `MachineRecipeBuilderJS(Identifier id)`。ID 必须可解析；配方池必须随后调用 `recipePool`。公开字段为 `recipePoolId`、`tickTime=40`、`inputs`、`outputs`、`energyPerTick=0`、`cancelIfPerTickFails=false`、`requiredHostIds`。内部初值：`priority=0`、`parallelized=false`、`deriveRequirements=true`、`allowPartialOutputs=false`，流体输出、显式需求、自定义输出、条件列表为空。

下面配置方法均返回当前构建器；只有 `createObject` 与 `build` 是终结方法。不要直接向 `outputs` 字段添加栈：输出概率是另一条内部列表，应使用方法保持数量对应。

下文 `id`、`recipePool`、`custom`、物品/标签输入、物品输出、流体输入、化学品 IO 和闪电 IO 的单个资源 ID 参数均有对应的 `Identifier` 重载；数量、组件与概率重载保持对应。`requiresLevel` 另有 `(Identifier typeId, Identifier levelId)`，`requiredHost` 另有 `(Identifier hostId)`。智能接口的 `String type` 仍是类型名，不属于这批 ID 重载。

`requiredHosts(Identifier...)` 标记 `@HideFromJS`，脚本使用 `requiredHosts(String...)`；显式无参 `requiredHosts()` 不修改集合，直接返回当前构建器。上述 `Identifier` 重载不改变数据驱动 schema 的参数类型。

#### 基础设置与列表重载

| 方法 | 行为与校验 |
| --- | --- |
| `id(String id)` | 替换配方 ID；解析失败抛异常。 |
| `recipePool(String id)` | 设置单一配方池；当 `MachineRegistry.containsRecipePool` 为假时立即抛 `IllegalArgumentException`。 |
| `tickTime(int ticks)` | 设置耗时；`createObject()` 要求至少 1 tick。 |
| `priority(int priority)` | 设置配方搜索优先级，默认 `0`；**数值越小越先尝试**，例如 `0` 先于 `1`。 |
| `maxThreads(int threads)` | 兼容旧脚本：忽略参数并返回当前构建器。`createObject()` 生成的配方基础线程配额固定为 1，即使传 0、负数或 4 也一样。 |
| `parallelized()` / `parallelized(boolean enabled)` | 无参设置 `true`，默认 `false`。 |
| `cancelIfPerTickFails(boolean cancel)` | 设置每 tick 需求失败时的取消标志，默认 `false`。 |
| `allowPartialOutputs()` / `allowPartialOutputs(boolean allow)` | 无参设置 `true`，默认 `false`。启用后，配方完成时可跳过没有匹配接收端的产物；已有接收端装不下时，整批等待。 |
| `deriveRequirements(boolean derive)` | 是否把传统输入、物品输出、流体输出派生为需求，默认 `true`。 |
| `inputs(List<MachineIngredient>)` / `addInput(MachineIngredient)` | 前者清空并替换传统输入，后者追加。 |
| `outputs(List<ItemStack>)` | 清空并替换物品输出，重置概率和暂存的组件输出，每项概率设为 1。 |
| `addOutput(ItemStack output)` | 追加一栈物品，产出概率为 1。 |
| `addOutput(ItemStack output, float chance)` | 追加一栈物品，显式指定产出概率。 |
| `fluidOutputs(List<FluidStack>)` | 替换流体输出列表，每项最终输出概率为 1；没有 `fluidOutput(...)` 快捷方法，使用 `api.fluidStack`。 |
| `requirements(List<MachineRequirement>)` | 替换显式需求列表，不清空自定义输出列表。 |
| `addRequirement(MachineRequirement)` | 直接追加一条需求，包括[环境需求](#environment-requirements)，返回当前构建器。 |
| `addRequirement(RecipeIoDeclaration)` | 传入 `MachineRequirement` 时转给上面的重载；`CustomRecipeIo` 经底层 builder 解码到需求或自定义输出，其他实现被拒绝。 |
| `custom(String typeId, RecipeModifier.IOType io, JsonElement payload)` | 构造 `CustomRecipeIo` 并交给 `addRequirement`；类型与 codec 必须匹配。 |
| `conditions(List<MachineModifier>)` | 替换条件，通过 `MachineModifier.recipeModifiers` 转为配方修饰符；只保留 duration、energy、chemical、heat、output 数值目标，机器调度目标和布尔并行项会被忽略。 |

配方 `priority` 与等级 `priority` 的方向相反。同配方优先级时，先尝试输入需求条目数较多的配方，再按配方 ID 升序排列；这里比较的是输入需求条目数，不计等级、阶段和环境需求，也不是物品数量。优先级只决定候选顺序，配方仍须满足等级、输入、输出空间等执行条件。

源码：[配方候选排序与最低等级检查](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/80fd9220075a26a4bb77386a31b83fccc9ec7c3f/src/main/java/cn/howxu/mmcr/api/recipe/RecipeSearchTask.java)。

`deriveRequirements(false)` 不会自动把传统 `inputs` 转为需求。只有显式添加的需求会进入这一部分；传统物品/流体输出仍被建立为 canonical outputs。该开关适合已经完整提供显式需求的脚本，不能用它表示“不消耗输入”。

#### 物品与标签输入

下表数量写作 `long` 的每个方法都还有同参数位置的 `int` 重载。输入组件使用 `DataComponentPredicateSet.CODEC`，是匹配条件；省略消耗概率时为 1，0 表示仍要求存在但不消耗。构建器的 `tagInput` 用内置注册表的标签集合，找不到时建立空 named set，不等于 API 门面的即时 `getOrThrow` 标签查找。

| 方法 | 含义 |
| --- | --- |
| `itemInput(String itemId, long count)` | 具体物品输入，无组件匹配，完全消耗。 |
| `tagInput(String tagId, long count)` | 标签输入，无组件匹配，完全消耗。 |
| `itemInputWithComponents(String itemId, long count, JsonElement components)` | 组件匹配输入，概率 1。 |
| `itemInputWithComponents(String itemId, long count, JsonElement components, float consumeChance)` | 组件匹配输入，显式消耗概率。 |
| `tagInputWithComponents(String tagId, long count, JsonElement components)` | 同时匹配标签和组件，消耗概率为 1。 |
| `tagInputWithComponents(String tagId, long count, JsonElement components, float consumeChance)` | 同时匹配标签和组件，显式指定消耗概率。 |
| `notConsumableItemInput(String itemId, long count)` | 消耗概率固定 0，输入仍参与存在性检查。 |
| `chancedItemInput(String itemId, long count, float consumeChance)` | 无组件条件的概率消耗。 |

#### 物品组件输出与普通输出

| 方法 | 含义 |
| --- | --- |
| `itemOutput(String itemId, long count)` / 对应 `int` 重载 | 追加物品输出，概率 1。 |
| `chancedItemOutput(String itemId, long count, float chance)` / 对应 `int` 重载 | 追加概率物品输出。 |
| `itemOutputWithComponents(String itemId, long count, JsonElement components)` / 对应 `int` 重载 | 暂存带真实栈组件的 JSON 输出，数量必须为正，概率固定 1；没有四参数概率重载。 |

`api.itemOutputRequirementWithComponents` 创建物品需求，支持显式指定产出概率，组件按谓词解析。`builder.itemOutputWithComponents` 追加物品栈，产出概率固定为 1。后者在 `createObject()` 中通过当前 `RecipesKubeEvent` 的 registry-aware ops 解码 `MachineOutput.RECIPE_ITEM_STACK_CODEC`。

因此，只要使用构建器的 `itemOutputWithComponents`，就必须在 **`ServerEvents.recipes` 回调内完成 `createObject()` / `build()`**，否则抛 `IllegalStateException("Component item outputs must be built during the KubeJS recipe event")`。它保持与普通物品输出的相对顺序。可在配方事件中用 `createObject()` 检查构造，但这不会登记配方。

#### 流体、能量、Mekanism

| 方法 | 行为与重载 |
| --- | --- |
| `fluidInput(String fluidId, long amount)` | 流体输入，概率 1；另有 `int` 重载。 |
| `fluidInput(String fluidId, long amount, double consumeChance)` | 流体概率消耗；另有 `int` 数量重载。 |
| `energyPerTick(long fe)` | 设置额外能量输入；大于 0 时在构建时追加，不替换已有 `iFEt`。 |
| `iFEt(long fePerTick)` | 追加能量输入到传统输入列表。 |
| `oFEt(long fePerTick)` | 追加 OUTPUT 方向的能量声明，仍存于传统输入列表，再派生为方向正确的需求。 |
| `chemicalInput(String chemicalId, long amount)` | 化学品输入，概率 1。 |
| `chemicalInput(String chemicalId, long amount, double consumeChance)` | 化学品概率消耗。 |
| `chemicalTagInput(String tagId, long amount)` | 标签化学品输入，概率 1。 |
| `chemicalTagInput(String tagId, long amount, double consumeChance)` | 标签化学品概率消耗。 |
| `chemicalOutput(String chemicalId, long amount)` | 具体化学品输出，产出概率为 1，不能用标签代替具体 ID。 |
| `chemicalOutput(String chemicalId, long amount, double chance)` | 具体化学品概率输出，不能用标签代替具体 ID。 |
| `heatTemperatureInput(double temperature)` | 最低温度输入（K）。 |
| `heatOutput(double heat)` | 输出热量声明。 |

化学品/热量调用通过注册 codec 的 `custom` 路径，不是往物品栈列表放 Mekanism 对象。消费概率转为 `float`；类型 ID、数量、概率、温度和热量还需通过相应 payload 校验。数量传 `long` 不代表物品与流体底层栈无限大：这些栈调用 `MachineOutput.recipeStackAmount`，要求数量为正，并把超过 `Integer.MAX_VALUE` 的数量饱和到该上限。

#### 闪电科技配方 IO {#lightning-builder}

以下方法均返回当前 `MachineRecipeBuilderJS`，通过显式需求追加闪电 IO，不依赖传统输入的 `deriveRequirements` 开关。

| 方法 | 行为 |
| --- | --- |
| `lightningInput(String tierId, long amount)` | 追加一次性、完全消耗的闪电输入。 |
| `lightningOutput(String tierId, long amount)` | 追加闪电输出，概率为 1。 |
| `lightningOutput(String tierId, long amount, double chance)` | 追加概率闪电输出。 |
| `lightningOutputChance(String tierId, long amount, double chance)` | 三参数 `lightningOutput` 的别名。 |

`tierId` 仅接受 `ae2lt:high_voltage` 或 `ae2lt:extreme_high_voltage`；未知 ID 抛 `IllegalArgumentException`。`amount` 必须为正，超过 `2147483647` 时饱和到该上限；同资源、同方向的多条需求合计也受上限约束。`chance` 转为 `float` 后夹到 `[0,1]`，`NaN` 归为 1。没有输入概率重载。数量按每份并行配方计算，不是每 tick 消耗；执行条件与容量策略见下文[闪电科技 schema 与 JSON](#lightning-schema)。

这些入口属于配方构建器，不是 `MMCR.getAPI()` / `KubeJSApi` 上的同名工厂。数据驱动 schema 没有上表的三参数 `lightningOutput`，对应方法名为 `lightningOutputChance`。配方示例统一使用下节的纯 `requirements` 写法，不混用构建器入口。

#### 智能接口、等级、阶段与宿主

| 方法 | 行为 |
| --- | --- |
| `smartInterfaceInput(String type, float value)` | 固定值输入需求。 |
| `smartInterfaceInput(String type, float min, float max)` | 范围输入需求；不是 schema 的 `smartInterfaceInputRange`。 |
| `smartInterfaceOutput(String type, float value)` | 固定值输出需求。 |
| `requiresLevel(String typeId, String levelId)` | 检查等级存在且属于类型，追加最低等级输入需求；运行时要求同类型的 `实际 priority >= 所需 priority`，不是等级 ID 相等匹配；注册参数校验失败抛 `IllegalArgumentException`。 |
| `requiresStage(int minStage)` | 最低结构阶段需求，范围 1..64。 |
| `requiredHost(String hostId)` | 向宿主 ID 集合追加一项。 |
| `requiredHosts(String... hostIds)` | 追加多项，忽略 `null` 数组/元素；ID 集合去重。 |

#### 终结与使用示例

- `createObject() → cn.howxu.mmcr.api.recipe.MachineRecipe`：不注册。缺少 `recipePool` 抛 `IllegalStateException`；耗时小于 1、额外能量为负等抛 `IllegalArgumentException`。从传统 IO 派生需求后追加显式需求，建立 canonical outputs、条件和宿主集合，最后加入自定义输出。
- `build() → void`：调用 `createObject()`；有 `KubeJSContentReloadTransaction.active()` 时登记到本轮事务，否则调用 `RecipeRegistry.registerStatic`。静态路径不是“下一轮自动热更新”，还受静态注册生命周期约束。

```javascript
// server_scripts：普通编程式配方随结构一起进入服务端内容事务
const MachineRecipeBuilderJS = Java.loadClass("cn.howxu.mmcr.compat.kubejs.MachineRecipeBuilderJS")
MMCREvents.server(event => {
    new MachineRecipeBuilderJS("example:press_programmatic")
        .recipePool("example:press")
        .tickTime(200)
        .itemInput("minecraft:iron_ingot", 1)
        .notConsumableItemInput("minecraft:diamond", 1)
        .fluidInput("minecraft:water", 1000, 0.5)
        .iFEt(32)
        .itemOutput("minecraft:iron_nugget", 10)
        .build()
})
```

对带栈组件的数据驱动输出，通常直接在 `ServerEvents.recipes` 的 JSON `outputs` 中提供栈组件更清楚。不要将 KubeJS 的 `.id(...)`、schema 函数和这条编程式链交叉使用。

### `MachineRecipeSchema`

> `cn.howxu.mmcr.compat.kubejs.MachineRecipeSchema` 是 KubeJS 数据驱动配方的 schema 定义。通过 `event.custom({ type: 'mmcr:machine_recipe', ... })` 使用。类初始化时建立 RecipeKey 与附加函数，KubeJS 插件注册阶段通过 `MachineRecipeSchema.register(registry)` 加入注册表，并非脚本编译时向 Java 注册表注入。

**字段**

| 名称 | 类型 | 描述 |
|------|------|------|
| `JSON_ELEMENT` | `RecipeComponent<JsonElement>` | 通用 JSON 元素组件，作为 `requirements`/`outputs`/`modifiers` 的列表项类型。 |
| `RECIPE_POOL` | `RecipeKey<String>` | `recipe_pool` 字段，指定配方所属的配方池。 |
| `TICK_TIME` | `RecipeKey<Integer>` | `tick_time` 字段，非负整数。 |
| `OUTPUTS` | `RecipeKey<List<JsonElement>>` | `outputs` 字段，列表项是 JSON 元素；与 `requirements` 共享同类型。 |
| `MODIFIERS` | `RecipeKey<List<JsonElement>>` | `modifiers` 字段，默认空列表，与 `OUTPUTS` 一样调用 `exclude()`，只从自动生成的构造器参数中排除，不删除 JSON 字段。 |
| `REQUIREMENTS` | `RecipeKey<List<JsonElement>>` | `requirements` 字段，包含在结果中。 |
| `MAX_THREADS` | `RecipeKey<Integer>` | 兼容字段。脚本新建配方的配额固定为 `1`；MMCR 加载数据包配方时也忽略 `max_threads`。 |
| `PARALLELIZED` | `RecipeKey<Boolean>` | `parallelized` 字段，默认 `false`。 |
| `CANCEL_IF_PER_TICK_FAILS` | `RecipeKey<Boolean>` | `cancelIfPerTickFails` 字段，默认 `false`。 |
| `ALLOW_PARTIAL_OUTPUTS` | `RecipeKey<Boolean>` | `allow_partial_outputs` 字段，默认 `false`。设为 `true` 可跳过没有匹配接收端的产物，不能跳过已满的匹配端口。 |
| `SCHEMA` | `RecipeSchema` | KubeJS 端 `mmcr:machine_recipe` 配方类型的 `RecipeSchema` 实例。 |

**方法**

#### `register(RecipeSchemaRegistry registry) → void`

- **参数表**：`registry`（`RecipeSchemaRegistry`）— KubeJS 在 `registerRecipeSchemas` 阶段传入。
- **返回**：无；把 `SCHEMA` 注册到 `registry` 中。
- **抛出**：注册器内部异常。
- **默认值**：无。
- **示例**：仅在插件初始化阶段使用，脚本不需要直接调用。

#### `SCHEMA` 上注册的可调用函数

数据驱动配方的 `RecipeSchema` 上额外注册了以下函数，方法签名见下表：

| 名称 | 参数 | 行为 |
| --- | --- | --- |
| `allowPartialOutputs()` | 无 | 写入 JSON 字段 `allow_partial_outputs=true`。 |
| `smartInterfaceInput(type, value)` | `(String, float)` | 追加一条输入型智能接口需求到 `requirements`。 |
| `smartInterfaceInputRange(type, min, max)` | `(String, float, float)` | 追加一条范围型输入智能接口需求。 |
| `smartInterfaceOutput(type, value)` | `(String, float)` | 追加一条输出型智能接口需求。 |
| `custom(typeId, io, payload)` | `(String, String, JsonElement)` | 通过底层 `RecipeIoValidation.custom(...)` 校验并把 codec 编码后的需求或输出追加到对应数组。`io` 仅取小写 `input` 或 `output`。 |
| `requiredHost(hostId)` | `(String)` | 把宿主机器 ID 追加到 `required_host_ids`。 |
| `requiresLevel(typeId, levelId)` | `(String, String)` | 校验等级与类型匹配，追加最低等级需求；运行时要求同类型的 `实际 priority >= 所需 priority`，不是等级 ID 相等匹配。 |
| `chemicalInput(chemicalId, amount)` | `(String, long)` | 追加具体化学品输入，完全消耗。 |
| `chemicalTagInput(tagId, amount)` | `(String, long)` | 追加标签化学品输入，完全消耗。 |
| `chemicalInputChance(chemicalId, amount, consumeChance)` | `(String, long, double)` | 追加具体化学品概率输入；概率 0..1。 |
| `chemicalTagInputChance(tagId, amount, consumeChance)` | `(String, long, double)` | 追加标签化学品概率输入；概率 0..1。 |
| `chemicalOutput(chemicalId, amount)` | `(String, long)` | 追加具体化学品输出到 `outputs`，产出概率为 1。 |
| `chemicalOutput(chemicalId, amount, chance)` | `(String, long, double)` | 追加具体化学品输出到 `outputs`，显式概率范围为 0..1。 |
| `heatTemperatureInput(temperature)` | `(double)` | 追加最低温度输入，非负温度。 |
| `heatOutput(heat)` | `(double)` | 注册输出 codec 时追加到 `outputs`，否则走需求解码；热量非负。 |
| `lightningInput(tierId, amount)` | `(String, long)` | 追加一次性闪电输入到 `requirements`。 |
| `lightningOutput(tierId, amount)` | `(String, long)` | 追加必定产出的闪电输出到 `outputs`。 |
| `lightningOutputChance(tierId, amount, chance)` | `(String, long, float)` | 追加概率闪电输出到 `outputs`，概率按闪电规则归一化。 |

源码：[MachineRecipeSchema.java](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/6958be1c356961684faa22057ce16a40cd6b4245/src/main/java/cn/howxu/mmcr/compat/kubejs/MachineRecipeSchema.java)。以上共 17 个显式注册的 schema 函数，`chemicalOutput` 的两种调用共用一个函数。[环境需求快捷方法](#environment-requirements)由配方对象实现，不在这张函数表中。化学品与闪电数量的组件约束为正 `long`；温度和热量使用非负 `double` 组件，payload 继续校验有限值。不要据编程式构建器推导 schema 存在 `itemOutputWithComponents`、`requiresStage`、`requiredHosts`、三参数 `chemicalInput` 或三参数 `lightningOutput`，源码未注册这些函数。

例如，schema 链上的 `.chemicalOutput("mekanism:hydrogen", 200)` 等价于显式传入第三个参数 `1`；传 `0.25` 表示有 25% 概率产出 200 单位氢气，不是每次产出 50 单位。见 [Rhino 化学品输出示例](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/6958be1c356961684faa22057ce16a40cd6b4245/src/test/java/cn/howxu/mmcr/compat/kubejs/MachineRecipeSchemaTest.java)和[物品、流体重载对照](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/6958be1c356961684faa22057ce16a40cd6b4245/src/test/java/cn/howxu/mmcr/compat/kubejs/ModuleRecipeBuilderJSTest.java)。

数据驱动配方 JSON 的顶层字段 `priority` 默认 `0`，同样是**数值越小越先尝试**，不是数字大优先。该字段没有对应的 schema 键或额外注册的 `priority(...)` 函数；需要设置时可在 `event.custom({...})` 的配方 JSON 中写入 `priority`。不要把编程式构建器的 `.priority(int)` 当成 schema 方法。

schema 的必需键是 `recipe_pool`、`tick_time`、`requirements`；`outputs` 和 `modifiers` 默认空列表。`tick_time` 的 schema 组件允许非负整数，但合法机器配方仍受 MMCR 的执行/解码校验约束，示例使用正耗时。附加函数操作的是 `KubeRecipe`，不是编程式 builder。追加需求时优先更新 `requirements` 组件，避免序列化时覆盖刚追加的条目。

此外 KubeJS 为未调用 `noFunctions()` 的键自动生成设置函数，可用的包括：`tickTime(int)`、`requirements(List<JsonElement>)`、`outputs(List<JsonElement>)`、`modifiers(List<JsonElement>)`、`maxThreads(int)`、`parallelized(boolean)`、`cancelIfPerTickFails(boolean)`。`recipe_pool` 调用了 `noFunctions()`，所以没有由此键生成的 `recipePool` 设置函数。`requirements([...])` 除了 JSON 条目，也接受 `api` 工厂返回的 `MachineRequirement`，由组件编码成 JSON。

从 `84c9a16f6` 起，脚本新建的配方不用再写 `maxThreads`：schema 链上的 `.maxThreads(4)` 会把值限制为 1，`event.custom({ ..., max_threads: 4 })` 也只会声明 1 条工厂线程。

从 `cff82b0d5` 起，直接放在数据包中的 `mmcr:machine_recipe` 仍会加载，但不再读取 `max_threads`。省略此字段，或在旧 JSON 中写 `4`、`0`、`-1`，得到的配额都是 1；`0` 不再表示不限。无需为了这个旧字段删除整条配方。

源码：[脚本配方的读写](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/cff82b0d548a2622346e810af17554f78c8bf922/src/main/java/cn/howxu/mmcr/compat/kubejs/MachineRecipeFactory.java)、[数据包读取测试](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/cff82b0d548a2622346e810af17554f78c8bf922/src/test/java/cn/howxu/mmcr/api/recipe/MachineRecipeJsonTest.java)。

`allowPartialOutputs` 是同名覆盖的特例：KubeJS 26.1.2-8.0.6 的函数 map 先加入自动键 setter，再加入 MMCR 显式注册的无参 `allowPartialOutputs()`，后者覆盖前者。因此 schema 上**没有可用的布尔重载**；`.allowPartialOutputs(false)` 会忽略传入参数，仍写入 `allow_partial_outputs=true`。需要禁用时，在配方 JSON 中设置 `allow_partial_outputs: false`（默认也是 false），并且不再调用此函数。只有编程式 `MachineRecipeBuilderJS` 支持 `allowPartialOutputs(boolean)`，不能将其签名套用到 schema。

例如配方同时产出物品和水：开启部分输出后，没有接收水的端口时可以只交付物品；有匹配的水罐但空间不足时，物品和水都要等，不会先交付其中一部分。见[完成批次交付测试](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/3eb7ead4870c5583e988003b4297fce8684427e4/src/test/java/cn/howxu/mmcr/internal/runtime/FinishBatchDeliveryTest.java)。

#### 闪电科技配方 IO 类型 {#lightning-schema}

运行时必须同时加载 AE2（`ae2`）和闪电科技（`ae2lt`）；当前元数据声明的最低版本分别为 `26.1.10-beta` 和 `1.0.1alpha`。闪电通过 MMCR 的 ME 输入、备货、输出、异步输出和样板接口参与 IO，不走普通能量仓或相邻方块自动传输。缺少任一依赖时闪电需求会阻塞，能构造声明不代表机器可以执行。

`ae2lt:high_voltage` 表示高压闪电，`ae2lt:extreme_high_voltage` 表示极高压闪电，两者分别匹配，不会自动转换。不要传枚举名、无命名空间的 `high_voltage`，或内部能力 ID `ae2lt:lightning`。数量是每份并行配方的一次性 IO，不是 FE/t 或召唤闪电实体：启动扣输入、完成产输出，实际数量随并行份数缩放。有匹配的闪电输出端口时，即使开启 `allowPartialOutputs`，容量不足也会让整批等待；后续输出阻塞不会重新扣除已支付的一次性输入。

schema 的 `tierId` 同样只接受 `ae2lt:high_voltage` 和 `ae2lt:extreme_high_voltage`。`amount` 使用正 `long` 组件，进入声明时饱和到 `2147483647`；未知 ID 或非正数量被拒绝。输出概率由 `float` 组件读取后归一化到 `[0,1]`。schema **只有两参数 `lightningOutput`**，概率输出必须调用 `lightningOutputChance`，不能照抄编程式构建器的三参数重载。

配方示例统一把输入、输出都声明在 `requirements` 中，通过 `io` 区分方向：

```javascript
// server_scripts；example:lightning_pool 必须已由机器定义声明
ServerEvents.recipes(event => {
    event.custom({
        type: "mmcr:machine_recipe",
        recipe_pool: "example:lightning_pool",
        tick_time: 100,
        requirements: [
            { type: "ae2lt:high_voltage", io: "input", amount: 100 },
            { type: "ae2lt:extreme_high_voltage", io: "output", amount: 10, chance: 0.25 }
        ]
    }).id("example:lightning_json")
})
```

两种闪电 `type` 都支持 `io`、正数 `amount`、`chance`（默认 1）和可选的字符串列表 `tags`。`io: "input"` 表示输入，`io: "output"` 表示输出；虽然省略 `io` 时默认为输入，示例仍显式填写方向。输入的 `chance` 只能为 1，不存在 `consume_chance` 闪电输入语义。上述配方已完整声明产出，不要再通过便捷方法或 `outputs` 重复追加。

便捷函数不替代上述依赖、接口和容量条件。

加载 JEI 时，联动使用闪电科技的原生闪电配料显示，并支持将闪电数量传入样板编码；相同资源、同方向的数量在转移时合并，仍受编码槽位和 ME 网络条件限制。

源码：[依赖声明](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/fbb3198c/src/main/resources/META-INF/neoforge.mods.toml)、[ME 接口接入](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/fbb3198c/src/main/java/cn/howxu/mmcr/compat/ae2lt/loaded/LoadedLightningBridge.java)、[需求与输出 codec](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/fbb3198c/src/main/java/cn/howxu/mmcr/compat/ae2lt/LightningRecipeTypes.java)、[JEI 样板转移](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/fbb3198c/src/main/java/cn/howxu/mmcr/compat/ae2lt/client/LightningPatternTransfer.java)。

#### Mekanism 配方 IO 类型

启用 Mekanism 后，`requirements` 中可使用以下自定义类型。`io` 仍只表示输入 / 输出方向，化学品和热量由 `type` 区分：

| `type` | 方向 | 主要字段 | 编程式对应 |
| --- | --- | --- | --- |
| `mekanism:chemical` | 输入 / 输出 | `kind`、`id`、`amount`、`consume_chance`、`chance` | `chemicalInput(...)`、`chemicalTagInput(...)`、`chemicalOutput(...)` |
| `mekanism:temperature` | 输入 | `value` | `heatTemperatureInput(...)` |
| `mekanism:heat` | 输出 | `value` | `heatOutput(...)` |

```javascript
requirements: [
    { type: "mekanism:chemical", io: "input", kind: "chemical", id: "mekanism:oxygen", amount: 1000 },
    { type: "mekanism:temperature", io: "input", value: 1000 },
    { type: "mekanism:heat", io: "output", value: 250 }
]
```

`mekanism:chemical` 的 `kind` 可为 `chemical` 或 `tag`；输出必须指定具体化学品 ID。输入的 `consume_chance` 和输出的 `chance` 均默认为 `1`，取值范围为 `0` 到 `1`。未加载 Mekanism 时，这些类型不可执行。

`requirements` 也可直接写入阶段需求：

```javascript
{ type: "mmcr:stage", io: "input", min_stage: 2 }
```

`min_stage` 的有效范围为 1 到 64；`io` 省略时默认为 `input`。

:::warning 注意事项

- `allowPartialOutputs` 函数无参，作用与设置字段 `allow_partial_outputs: true` 等价；字段默认 `false`。
- `custom` 函数对 `input` 方向或没有输出 codec 的类型使用 `RecipeIoValidation.decodeRequirement`，对已注册的输出类型使用 `MachineRecipeConverter.toOutput`。没有输出 codec 不代表允许未注册类型：声明仍必须通过需求 codec 校验。
- `requiresLevel` 在等级类型不匹配时抛 `IllegalArgumentException`，由 KubeJS 捕获并写入配方控制台。
:::
#### 数据驱动配方最小示例

```javascript
ServerEvents.recipes(event => {
    event.custom({
        type: "mmcr:machine_recipe",
        recipe_pool: "example:press",
        tick_time: 200,
        requirements: [
            { type: "minecraft:item", io: "input", item: "minecraft:iron_ingot", count: 1 },
            { type: "minecraft:item", io: "output", stack: { id: "minecraft:iron_nugget", count: 10 } },
            { type: "neoforge:energy", io: "input", fe_per_tick: 32 }
        ]
    }).id("example:press_recipe_1")
})
```

#### 数据驱动配方 + schema 函数

```javascript
ServerEvents.recipes(event => {
    event.custom({
        type: "mmcr:machine_recipe",
        recipe_pool: "example:press",
        tick_time: 200,
        requirements: [
            { type: "minecraft:item", io: "input", item: "minecraft:iron_ingot", count: 1 },
            { type: "minecraft:item", io: "output", stack: { id: "minecraft:iron_nugget", count: 10 } }
        ]
    })
    .allowPartialOutputs()
    .smartInterfaceInput("mode", 1)
    .requiredHost("example:host_machine")
    .id("example:press_recipe_with_smart_interface")
})
```

## 8. 行为构建器

### `MachineBehaviorBuilderJS`

> `cn.howxu.mmcr.compat.kubejs.MachineBehaviorBuilderJS` 是 `MachineBuilderJS.recipeBehavior(...)` 与 `tickBehavior(...)` 回调收到的行为收集器。

**字段**

| 名称 | 类型 | 描述 |
|------|------|------|
| `kind` | `MachineBehavior.Kind` | 决定可用的回调集合；构造时由 `MachineBuilderJS` 设置。 |

**方法**

#### `idleStart(Consumer<MachineBehaviorContext> callback) → MachineBehaviorBuilderJS`

- **参数表**：`callback`（`Consumer<MachineBehaviorContext>`），配方机器空闲期开始的回调。
- **返回**：当前构建器。
- **抛出**：`IllegalStateException`：当前不是配方行为；`NullPointerException`：回调为空。
- **默认值**：配方行为默认为空。
- **示例**：

```javascript
machine.recipeBehavior(behavior => behavior.idleStart(ctx => {
    ctx.screenText().append(api.screenScope().OPERATION, api.id("example:idle"), Text.literal("Idle"))
}))
```

#### `idleEnd(Consumer<MachineBehaviorContext> callback) → MachineBehaviorBuilderJS`

- **参数表**：`callback`（`Consumer<MachineBehaviorContext>`），配方机器空闲期结束的回调。
- **返回**：当前构建器。
- **抛出**：`IllegalStateException`：当前不是配方行为；`NullPointerException`：回调为空。
- **默认值**：配方行为默认为空。
- **示例**：

```javascript
behavior.idleEnd(ctx => {
    ctx.screenText().remove(api.screenScope().OPERATION, api.id("example:idle"))
})
```

#### `beforeStart(Consumer<RecipeStartContext> callback) → MachineBehaviorBuilderJS`

- **参数表**：`callback`（`Consumer<RecipeStartContext>`），配方启动前的回调，可读取或替换需求。
- **返回**：当前构建器。
- **抛出**：`IllegalStateException`：当前不是配方行为；`NullPointerException`：回调为空。
- **默认值**：配方行为默认为空。
- **示例**：

```javascript
behavior.beforeStart(ctx => {
    if (ctx.requirements().isEmpty()) ctx.cancel()
})
```

#### `recipeTick(Consumer<RecipeTickContext> callback) → MachineBehaviorBuilderJS`

- **参数表**：`callback`（`Consumer<RecipeTickContext>`），配方执行中的每个 tick 回调。
- **返回**：当前构建器。
- **抛出**：`IllegalStateException`：当前不是配方行为；`NullPointerException`：回调为空。
- **默认值**：配方行为默认为空。
- **示例**：

```javascript
behavior.recipeTick(ctx => {
    ctx.machineContext().screenText().append(api.screenScope().OPERATION, api.id("example:tick"), Text.literal("Working"))
})
```

#### `beforeFinish(Consumer<RecipeFinishContext> callback) → MachineBehaviorBuilderJS`

- **参数表**：`callback`（`Consumer<RecipeFinishContext>`），配方完成输出前的回调。
- **返回**：当前构建器。
- **抛出**：`IllegalStateException`：当前不是配方行为；`NullPointerException`：回调为空。
- **默认值**：配方行为默认为空。
- **示例**：

```javascript
behavior.beforeFinish(ctx => {
    if (ctx.requestedParallelism() < 1) ctx.cancel()
})
```

#### `serverTick(Consumer<TickBehaviorContext> callback) → MachineBehaviorBuilderJS`

- **参数表**：`callback`（`Consumer<TickBehaviorContext>`），直接服务器 tick 回调。
- **返回**：当前构建器。
- **抛出**：`IllegalStateException`：当前不是 tick 行为；`NullPointerException`：回调为空。
- **默认值**：tick 行为默认为空。
- **示例**：

```javascript
machine.tickBehavior(behavior => behavior.serverTick(ctx => {
    if (ctx.isDue(40)) {
        const plan = ctx.ioPlan()
    }
}))
```

#### `build() → MachineBehavior`

- **参数表**：无。
- **返回**：配方或 tick 行为的不可变实例，供 `MachineBuilderJS.createObject()` 嵌入机器。
- **抛出**：`IllegalStateException`：调用方式不符合 `kind` 要求。
- **默认值**：无。
- **示例**：

```javascript
const behavior = behaviorBuilder.build()
```

:::warning 注意事项

- `RecipeStartContext`、`RecipeTickContext`、`RecipeFinishContext`、`TickBehaviorContext` 均由运行时传给回调；脚本不需要先 `Java.loadClass` 或自行构造它们。
- `RecipeTickContext` 不提供 `ioPlan`；只有 `TickBehaviorContext` 暴露 IO 计划。
- 配方回调中的 `ctx.machineContext()` 返回 `MachineBehaviorContext`，可访问 `dataStorage`、`screenText`、`jadeText`、`level`、`controllerPos()` 等运行时状态。
:::
### 行为 runtime 类型

本节的类型均位于 `cn.howxu.mmcr.api.machine.definition`，不是 `publicapi.machine`。源码：[MachineBehaviorContext](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/5912f92f611da4a94d85f26644a3f9b99e534d27/src/main/java/cn/howxu/mmcr/api/machine/definition/MachineBehaviorContext.java)、[TickBehaviorContext](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/f234477b/src/main/java/cn/howxu/mmcr/api/machine/definition/TickBehaviorContext.java)、[RecipeStartContext](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/f234477b/src/main/java/cn/howxu/mmcr/api/machine/definition/RecipeStartContext.java)、[RecipeTickContext](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/f234477b/src/main/java/cn/howxu/mmcr/api/machine/definition/RecipeTickContext.java)、[RecipeFinishContext](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/f234477b/src/main/java/cn/howxu/mmcr/api/machine/definition/RecipeFinishContext.java)。

#### `MachineBehaviorContext`

| 方法 | 返回与语义 |
| --- | --- |
| `controller()` | 底层控制器方块实体；优先使用上下文的明确访问器。 |
| `level()` / `controllerPos()` / `machineId()` | `ServerLevel`、不可变 `BlockPos`、可空 `Identifier`。 |
| `gameTime()` / `isDue(long period)` | 世界 tick 与 `floorMod(gameTime, period)==0`；周期必须为正，不是按每台机器启动时刻单独计时。 |
| `screenText()` / `jadeText()` | `api.controller.ControllerScreenText` 与 `api.controller.JadeText` 句柄。运行时 `screenText` 不等于屏幕事件包装器，scope 使用枚举，行 ID 可传 `String` 或 `Identifier`。 |
| `dataStorage()` | 可空 `api.data.view.DataStorage`，没有存储时返回 `null`。 |
| `ioView()` | `MachineIoView` 只读聚合视图。 |
| `upgradeItems()` | 返回总线内物品栈的防御性副本；不因机器未允许某个修饰符就隐藏其物品。 |
| `countStructureBlocks(Block block)` / `countStructureBlocks(String blockId)` / `countStructureBlocks(Identifier blockId)` | `long`；统计当前成型结构，未成型返回 0；ID 版本校验方块存在。 |

`dataStorageForRuntime()` 是内部桥接，普通脚本使用 `dataStorage()`。其视图的 `get` 返回 `Optional<api.data.view.DataValue>`；`set(key, Object)` 支持普通脚本值，三参数事务版本接受 `api.data.view.DataStorage.Transaction`。不要把门面返回的 `api.data.DataValue` 与视图类型当成同一个 Java 类。

运行时文本句柄的 `append`、`appendAfter`、`replace`、`remove` 均增加了字符串行 ID 重载；两个行 ID 的 `appendAfter` 要同时传字符串或同时传 `Identifier`。`ControllerScreenText` 的 scope 仍使用 `api.screenScope().CONTROLLER` / `OPERATION`，不接受屏幕事件包装器的字符串 scope。`clear` 不变，`JadeText.clear()` 没有 scope 参数。这些底层字符串入口调用 `Identifier.parse`；启动屏幕事件则额外要求字符串行 ID 显式带命名空间。

源码：[ControllerScreenText](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/5912f92f611da4a94d85f26644a3f9b99e534d27/src/main/java/cn/howxu/mmcr/api/controller/ControllerScreenText.java)、[JadeText](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/5912f92f611da4a94d85f26644a3f9b99e534d27/src/main/java/cn/howxu/mmcr/api/controller/JadeText.java)。

```javascript
ctx.screenText().append(api.screenScope().OPERATION, "example:status", Text.translate("gui.example.status"))
ctx.jadeText().replace("example:status", Text.translate("jade.example.status"))
```

```javascript
machine.preServerTick(ctx => {
    if (!ctx.isDue(20)) return
    const storage = ctx.dataStorage()
    if (storage != null) storage.set("formed_iron", ctx.countStructureBlocks("minecraft:iron_block"))
})
```

#### `TickBehaviorContext`

继承上述全部访问器，另有 `factoryThreadCount() → int`、`parallelism() → long`、`smartInterfaceValue(String) → Optional<Float>`、`smartInterfaceValues() → Map<String, Float>`、`ioPlan() → MachineIoPlan`、`capabilityTickContext(CapabilityTickPhase) → CapabilityTickContext`。`ioPlan()` **每次调用**都创建新 plan，哪怕在同一个回调内调用两次也不共享需求或模拟结果；请保存局部变量。

#### `RecipeStartContext`

`machineContext()`、`recipe()`、`recipeId()`、`requestedParallelism()`、`effectiveParallelism()`、`duration()` 提供本次启动信息。`setDuration(int)` 要求正数；`requirements()` 返回需求副本列表，`outputs()` 返回输出列表。

`setRequirements(List<MachineRequirement>)` 通过输出注册表重新派生输出，不再只支持物品/流体。修改前会检查当前每项输出能否经“输出 → 需求 → 输出”无损往返，输出类型、资源数量和概率等必须保留；任一项不能重建时抛 `IllegalStateException`。不能把“已注册输出类型”当成“支持重建”的保证。`setOutputs(List<MachineOutput>)` 则通过输出注册表同时更新对应输出需求。两个 setter 都先校验新需求列表，成功后才替换上下文中的需求和输出。

`replaceExactItemInputCount(Item, int expectedCount, int replacementCount) → boolean` 只替换首个单一物品且数量匹配的输入，两个数量均需为正，不匹配返回 `false`。它最终调用 `setRequirements`，也受同一无损重建限制。`snapshot()` 返回 `ExecutionSnapshot(duration, requirements, outputs)`；`cancel()` / `cancelled()` 控制本次启动取消标志。

源码（`6f9d7070`）：[启动上下文](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/6f9d7070dcbddbd7556da6f0b8c56ff9a1814187/src/main/java/cn/howxu/mmcr/api/machine/definition/RecipeStartContext.java)、[输出往返检查](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/6f9d7070dcbddbd7556da6f0b8c56ff9a1814187/src/main/java/cn/howxu/mmcr/api/recipe/OutputRegistry.java)。

#### `RecipeTickContext`

不可变 record 访问器为 `machineContext()`、`recipe()`、`currentTick()`、`totalTick()`、`parallelism()`、`requirements()`、`outputs()`、`capabilitySnapshot()`。构造时复制需求/输出；没有 `cancel`、`setDuration`、`setRequirements` 或 `ioPlan` 方法，不应把启动上下文的写接口套用到这里。

#### `RecipeFinishContext`

访问器为 `machineContext()`、`recipe()`、`recipeId()`、`requestedParallelism()`、`effectiveParallelism()`、`outputs()`。`setOutputs(List<MachineOutput>)` 复制列表并拒绝空物品/流体输出栈；`discardOutputs()` 清空列表并设置 `outputsDiscarded()` 标志；`cancel()` / `cancelled()` 是独立的取消标志。丢弃输出与取消不是同一操作；修改通过方法表达，避免直接修改返回列表绕过校验。

#### 配方、化学品能力与失败追踪中的 ID

脚本回调还可能取得以下底层对象；新增的字符串重载与原 `Identifier` 入口同名，不属于 Java 公共层接口。

| 类型 | 字符串入口 | 行为 |
| --- | --- | --- |
| `api.recipe.MachineRecipe` | `withId(String id)` | 返回改用该 ID 的新配方，不修改原对象，也不自动注册。 |
| `api.recipe.MachineRecipe` | `canRunOnConnectedHost(String hostId)` | `null` 返回 `false`；非空 ID 按宿主限制判断，不负责建立实际连接。 |
| `api.compat.mekanism.ChemicalViewFacet` | `matchesTag(String tagId)` / `outputCapacity(String chemicalId)` | 解析 ID 后委托能力查询；`null` 原样传给对应的 `Identifier` 方法。 |
| `api.capability.status.FailureOccurrence` | `append(String source, FailurePhase phase, String recipeId, Integer requirementIndex)` | 返回追加追踪帧的新对象，保留原 reason/details；`recipeId` 与 `requirementIndex` 可为 `null`。 |

上述 `api` 均指 `cn.howxu.mmcr.api`。`FailureOccurrence.append` 的两个 ID 同时使用字符串或同时使用 `Identifier`；静态工厂 `at(...)` 没有新增字符串重载。

源码：[MachineRecipe](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/5912f92f611da4a94d85f26644a3f9b99e534d27/src/main/java/cn/howxu/mmcr/api/recipe/MachineRecipe.java)、[ChemicalViewFacet](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/5912f92f611da4a94d85f26644a3f9b99e534d27/src/main/java/cn/howxu/mmcr/api/compat/mekanism/ChemicalViewFacet.java)、[FailureOccurrence](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/5912f92f611da4a94d85f26644a3f9b99e534d27/src/main/java/cn/howxu/mmcr/api/capability/status/FailureOccurrence.java)。

### `MachineIoView`

> `cn.howxu.mmcr.api.machine.definition.MachineIoView` 是 `ctx.machineContext().ioView()`（配方回调）或 `ctx.ioView()`（机器/tick 回调）返回的只读能力视图。源码：[MachineIoView.java](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/5912f92f611da4a94d85f26644a3f9b99e534d27/src/main/java/cn/howxu/mmcr/api/machine/definition/MachineIoView.java)。

#### 基础与筛选访问器

| 方法 | 返回与语义 |
| --- | --- |
| `forTags(Set<String> requiredTags)` | 新视图，只包含满足全部标签的能力；空集合保留全部能力，不修改原视图。 |
| `displays()` | `List<CapabilityDisplay>`，当前能力的展示条目。 |
| `itemInputs()` / `fluidInputs()` | `List<ResourceAmount<ItemResource>>` / `List<ResourceAmount<FluidResource>>`，按资源身份（含组件）聚合正输入量。 |
| `itemAmount(Ingredient)` / `fluidAmount(FluidIngredient)` | `long`，按输入谓词汇总数量，参数为 `null` 抛异常。 |
| `energyInput()` | `long`，输入方向的长整数存储量聚合。 |
| `itemOutputCapacity(ItemStack)` / `fluidOutputCapacity(FluidStack)` | `long`，匹配资源的输出剩余容量，空栈或 `null` 返回 0。 |
| `energyOutputCapacity()` | `long`，输出长整数存储剩余容量。 |
| `smartInterfaceValue(String name)` | `Optional<Float>`；缺失或名字为 `null` 时为空，优先取快照中首个匹配值。 |
| `smartInterfaceValues()` | 不可变 `Map<String, Float>`，共享存储去重，同名值取首个。 |

`ResourceAmount<R>` 提供 `resource()` 与 `amount()`；汇总溢出时饱和到 `Long.MAX_VALUE`。容量查询是只读估计，不能代替 plan 的联合模拟；多个输出会竞争同一容量。

#### 新增化学品与热量访问器

| 方法 | 返回 | 含义 |
| --- | --- | --- |
| `chemicalInputs()` | `List<ResourceAmount<Identifier>>` | 按化学品 ID 聚合所有输入能力。 |
| `chemicalAmount(String chemicalId)` / `chemicalAmount(Identifier chemicalId)` | `long` | 查询指定化学品的输入总量。ID 为 `null` 时抛异常。 |
| `chemicalTagAmount(String tagId)` / `chemicalTagAmount(Identifier tagId)` | `long` | 查询匹配指定标签的化学品输入总量。ID 为 `null` 时抛异常。 |
| `chemicalOutputCapacity(String chemicalId)` / `chemicalOutputCapacity(Identifier chemicalId)` | `long` | 查询指定化学品的输出剩余容量。ID 为 `null` 时抛异常。 |
| `heatInputs()` | `List<HeatState>` | 返回热量输入状态列表。 |
| `heatOutputs()` | `List<HeatState>` | 返回热量输出状态列表。 |

`HeatState` 提供 `heat()`、`temperature()` 和 `heatCapacity()` 三个访问器，单位分别为热量、K 和热量容量。没有对应能力时，列表为空，数量与容量查询返回 `0`。

```javascript
const view = ctx.machineContext().ioView()
const oxygen = view.chemicalAmount("mekanism:oxygen")
const heatStates = view.heatInputs()
```

### `MachineIoPlan`

> `cn.howxu.mmcr.api.machine.definition.MachineIoPlan` 是 `TickBehaviorContext.ioPlan()` 返回的 IO 计划入口。在直接 tick 回调中声明要消费/产出的 `cn.howxu.mmcr.api.recipe.RecipeIoDeclaration`（`MachineRequirement` 或 `CustomRecipeIo`），先 `simulate()` 再 `commit()`。每次调用 `ctx.ioPlan()` 都创建新对象。源码：[MachineIoPlan.java](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/f234477b/src/main/java/cn/howxu/mmcr/api/machine/definition/MachineIoPlan.java)。

**字段**

无公共字段；所有数据通过方法访问。

**方法**

#### `view() → MachineIoView`

返回使用同一个能力快照的新只读视图，不添加需求，也不执行模拟或 IO。可用于决定计划数量；最终可执行性仍须通过 `simulate()` 检查。

#### `addInput(RecipeIoDeclaration requirement) → MachineIoPlan`

- **参数表**：`requirement`（`RecipeIoDeclaration`）— 方向为输入的声明（`requirement.io() == INPUT`），通常来自 `api.itemInputRequirement(...)` / `api.fluidInputRequirement(...)` / `api.energyRequirement(...)` / `api.chemicalInput(...)` / `api.chemicalTagInput(...)` / `api.heatTemperatureInput(...)`。经 `RecipeIoValidation.decodeIoRequirement` 解码后复制保存。
- **返回**：当前 plan，支持链式调用。
- **抛出**：`IllegalArgumentException`：`requirement.io()` 不为 `INPUT`。
- **默认值**：无。
- **示例**：

```javascript
const plan = ctx.ioPlan()
    .addInput(api.itemInputRequirement("minecraft:iron_ingot", 1))
```

#### `addOutput(RecipeIoDeclaration requirement, OutputPolicy policy) → MachineIoPlan`

- **参数表**：`requirement`（`RecipeIoDeclaration`）— 输出声明，通常来自 `api.itemOutputRequirement(...)` / `api.fluidOutputRequirement(...)` / `api.chemicalOutput(...)` / `api.heatOutput(...)`；`policy`（`api.capability.plan.OutputPolicy`）通过 `api.outputPolicy()` 取值。
- **返回**：当前 plan，支持链式调用。
- **抛出**：`IllegalArgumentException`：方向不是 `OUTPUT` 或声明解码失败；添加到已消耗 plan 时抛 `IllegalStateException`。
- **默认值**：`policy == null` 时使用 `REQUIRE_FULL`。另有 `addOutput(RecipeIoDeclaration requirement)` 重载，也使用 `REQUIRE_FULL`。
- **示例**：

```javascript
const plan = ctx.ioPlan()
    .addOutput(api.itemOutputRequirement("minecraft:iron_nugget", 10, 1.0),
               api.outputPolicy().ALLOW_PARTIAL)
```

#### `add(RecipeIoDeclaration requirement) → MachineIoPlan`

- **参数表**：`requirement`（`RecipeIoDeclaration`）— 按方向自动路由到 `addInput(...)` 或 `addOutput(requirement, REQUIRE_FULL)`。
- **返回**：当前 plan。
- **抛出**：与对应路径一致（输入错配抛 `IllegalArgumentException`，输出策略为隐式 `REQUIRE_FULL`）。
- **默认值**：无。
- **示例**：

```javascript
const plan = ctx.ioPlan().add(api.energyRequirement(api.recipeIO().INPUT, 32))
```

#### `requirements() → List<MachineRequirement>`

- **参数表**：无。
- **返回**：解码后的需求副本列表，**全部输入排在输出前**，输入组与输出组各自保留添加顺序。即使先加输出再加输入，也会把新输入插入首个输出之前并调整输出策略索引。模拟前先完成需求声明。
- **抛出**：无。
- **默认值**：空列表。
- **示例**：

```javascript
const all = plan.requirements()
```

#### `simulate() → Simulation`

- **参数表**：无。
- **返回**：`Simulation` 记录；包含 `inputsSatisfied`、`energySatisfied`、`outputs`（`List<OutputSimulation>`）、`failure`（失败原因；`null` 表示模拟通过）。`commit(...)` 前可重复调用以预览效果，每次都会重算。
- **抛出**：`IllegalStateException`：plan 已被 `commit(...)` 消耗。
- **默认值**：未调用时结果为空。
- **示例**：

```javascript
const sim = plan.simulate()
if (sim.failure() == null) {
    plan.commit()
}
```

#### `commit() → CommitResult`

- **参数表**：无。
- **返回**：`CommitResult`；`successful` 为 `true` 表示成功，`failure` 描述失败原因。
- **失败返回**：重复提交返回 `CommitResult(false, null)`，不会因重复提交抛异常。没有缓存的成功模拟、模拟失败或没有实际 `CraftingPlan` 时也返回失败；**`commit()` 不会自动模拟**，即使失败也消耗 plan。
- **默认值**：等价于 `commit(ignored => {})`；实际 IO 提交仍可能失败，应检查 `successful()`，不能只依据之前的输入检查。
- **示例**：

```javascript
const result = plan.commit()
if (!result.successful()) {
    console.log("commit failed:", result.failure())
}
```

#### `commit(Consumer<TransactionContext> transactionWrites) → CommitResult`

- **参数表**：`transactionWrites`（`Consumer<TransactionContext>`），事务回调；运行在 NeoForge transfer 事务上下文中。回调收到的是 NeoForge 的 `TransactionContext`；需要写入数据存储时，优先使用下方的 `commitData(...)`。
- **返回**：`CommitResult`。
- **抛出**：`NullPointerException`：回调为 `null`；回调及底层事务异常可向外传播。重复提交和缺少成功模拟返回失败，语义同无参提交。
- **默认值**：无。
- **示例**：

```javascript
plan.commit(transaction => {
    // 低层 NeoForge transfer 事务操作
    // 必须此前成功 simulate；脚本额外写入需使用此 transaction
})
```

#### `commitData(Consumer<DataStorage.Transaction> transactionWrites) → CommitResult`

- **参数表**：`transactionWrites`（`Consumer<api.data.view.DataStorage.Transaction>`），数据存储视图事务回调，可传给 `ctx.dataStorage().set(...)` 的三参数重载；不等于 `publicapi` 的事务类型。
- **返回**：`CommitResult`。
- **抛出**：`NullPointerException`：`transactionWrites` 为 `null`；其余提交语义与 `commit(...)` 相同。
- **示例**：

```javascript
const storage = ctx.dataStorage()
if (storage == null) return
plan.commitData(transaction => {
    // 直接传入脚本值；写入会随 plan 一起回滚
    storage.set("energy", 20.0, transaction)
})
```

#### `outputSimulations() → List<OutputSimulation>` / `inputsSatisfied() → boolean` / `energySatisfied() → boolean`

- **参数表**：无。
- **返回**：便捷访问器；若尚未 `simulate()` 则自动调用一次，再返回对应字段。
- **缓存语义**：没有缓存时调用 `simulate()`，已消耗 plan 因而会抛异常；有缓存时直接读取原模拟结果，即使 plan 已提交也不会重新模拟。这是旧结果，不表示当前资源仍满足。
- **默认值**：无。
- **示例**：

```javascript
if (plan.simulate().failure() == null) {
    plan.commit()
}
```

**嵌套记录**

- `Simulation` — `simulate()` 的返回值。字段：`inputsSatisfied`（`boolean`）、`energySatisfied`（`boolean`）、`outputs`（`List<OutputSimulation>`）、`failure`（`@Nullable ExecutionStatus`）。
- `CommitResult` — `commit(...)` 的返回值。字段：`successful`（`boolean`）、`failure`（`@Nullable ExecutionStatus`）。

记录字段通过同名方法读取。`OutputSimulation` 位于 `api.capability.plan`，访问器为 `requested() → long`、`accepted() → long`、`fit() → OutputFit`；只表示模拟数量和容纳分类，不执行产出。

:::warning 注意事项

- `MachineIoPlan` 是一次性的，第一次提交尝试即消耗 plan，包括尚未模拟或模拟失败的尝试。重复提交返回 `successful=false`；之后不能添加需求或再次 `simulate()`。便捷访问器可能仍读到缓存，不能据此重复提交。
- `addInput(...)` / `addOutput(...)` 会重置已缓存的 `Simulation`，不需要手动调用 `simulate()` 来清空。
- `OutputPolicy.ALLOW_PARTIAL` 允许输出在容量受限时部分完成；`REQUIRE_FULL` 要求全部容纳。`inputsSatisfied` 与 `energySatisfied` 只分类输入失败，不能证明输出通过；检查 `Simulation.failure()` 和最终 `CommitResult.successful()`。
- `TransactionContext` 仅在 `commit(callback)` 的回调中可用——回调返回后事务上下文随之关闭，回调外访问会抛异常。
- 非事务 `DataStorage.set(...)`（不带 `transaction`）与普通 `remove` 立即生效，不主动登记事务快照，也没有事务一致性保证。底层 `DataStorage` 的事务快照保存整张 Map；同一存储已有事务写入登记快照后，再进行普通写入或删除，失败回滚时也可能被整表恢复覆盖。不要据混用操作推断逐键回滚界限；需要与 IO 一致提交的写入必须使用事务版本。
:::
## 9. 等级与等级类型

### `LevelTypeBuilderJS`

> `cn.howxu.mmcr.compat.kubejs.LevelTypeBuilderJS` 是 `MMCRStartupEventJS.createLevelType` 返回的等级类型构建器。

**字段**

| 名称 | 类型 | 默认值 | 描述 |
|------|------|------|------|
| `displayNameKey` | `String` | `null` | 等级类型显示名翻译键。 |

**方法**

#### `displayName(String displayName) → LevelTypeBuilderJS`

- **参数表**：`displayName`（`String`），翻译键或文本。
- **返回**：当前构建器；写入 `displayNameKey`。
- **抛出**：无。
- **默认值**：未设置时使用类型 ID 字符串作为翻译键。
- **示例**：

```javascript
event.createLevelType("example:coil").displayName("level.example.coil")
```

#### `displayNameKey(String key) → LevelTypeBuilderJS`

- **参数表**：`key`（`String`），翻译键。
- **返回**：当前构建器；`displayName` 的别名。
- **抛出**：无。
- **默认值**：无。
- **示例**：

```javascript
event.createLevelType("example:coil").displayNameKey("level.example.coil")
```

#### `createObject() → LevelType`

- **参数表**：无。
- **返回**：不可变 `LevelType`。
- **抛出**：无额外异常。
- **默认值**：未设置显示名时回退到类型 ID 字符串。
- **示例**：

```javascript
const type = levelTypeBuilder.createObject()
```

#### `registerObject() → void`

- **参数表**：无。
- **返回**：无；把 `LevelType` 注册到当前结构注册窗口。
- **抛出**：重复或窗口已冻结时抛 `ApiRegistrationException`。
- **默认值**：无。
- **示例**：

```javascript
levelTypeBuilder.registerObject()
```

#### `register() → LevelTypeBuilderJS`

- **参数表**：无。
- **返回**：当前构建器。
- **抛出**：同 `registerObject()`。
- **默认值**：无。
- **示例**：

```javascript
event.createLevelType("example:coil").displayNameKey("level.example.coil").register()
```

### `MachineLevelBuilderJS`

`type` 提供 `type(String typeId)` 与 `type(Identifier typeId)`，均设置父等级类型并返回当前构建器；`Identifier` 为 `null` 时抛 `NullPointerException`。`state` 仍只有字符串入口，不能因 `type` 支持 ID 对象就改传 `BlockState` 或 `Identifier`。

> `cn.howxu.mmcr.compat.kubejs.MachineLevelBuilderJS` 是 `MMCRStartupEventJS.createLevel` 返回的具体等级构建器。

**字段**

| 名称 | 类型 | 默认值 | 描述 |
|------|------|------|------|
| `typeId` | `Identifier` | `null` | 父等级类型 ID。 |
| `priority` | `int` | `0` | 同类型内数值越大，等级越高；同类型不能重复。 |
| `state` | `String` | `null` | 待解析的方块状态 ID，可含属性。 |
| `modifier` | `ModifierDefinition` | `ModifierDefinition.EMPTY` | 等级生效时应用的修饰符集合。 |

**方法**

#### `type(String typeId) → MachineLevelBuilderJS`

- **参数表**：`typeId`（`String`），已注册等级类型 ID。
- **返回**：当前构建器。
- **抛出**：`IllegalArgumentException`：ID 非法。
- **默认值**：未设置时 `createObject()` 抛 `IllegalStateException`。
- **示例**：

```javascript
event.createLevel("example:coil_iron").type("example:coil")
```

#### `priority(int priority) → MachineLevelBuilderJS`

- **参数表**：`priority`（`int`），同类型内数值越大等级越高，例如 `2` 高于 `1`，`1` 高于 `0`；与配方搜索“数值越小越先尝试”的方向相反。
- **返回**：当前构建器。
- **抛出**：无。
- **默认值**：`0`。
- **示例**：

```javascript
event.createLevel("example:coil_iron").type("example:coil").priority(0)
```

#### `state(String blockStateId) → MachineLevelBuilderJS`

- **参数表**：`blockStateId`（`String`），方块 ID 或含属性的状态字符串，例如 `minecraft:oak_log[axis=y]`；省略的属性保留默认值。不再接受 `BlockState`。
- **返回**：当前构建器，仅保存字符串，不立即查询方块注册表。
- **抛出**：传 `null` 时抛 `NullPointerException`。`createObject()` 校验资源 ID 与括号形式；未知方块、未知属性或非法属性值在结构窗口冻结、转换等级声明时以注册异常报告，并带等级 ID。
- **默认值**：未设置时 `createObject()` 抛 `IllegalStateException`。
- **示例**：

```javascript
event.createLevel("example:coil_iron").state("minecraft:iron_block")
```

#### `modifier(ModifierDefinition modifier) → MachineLevelBuilderJS`

- **参数表**：`modifier`（`ModifierDefinition`），通过 `KubeJSApi.modifierDefinition(...)` 创建的机器修饰符集合。
- **返回**：当前构建器。
- **抛出**：`NullPointerException`：`modifier` 为 `null`。
- **默认值**：`ModifierDefinition.EMPTY`。
- **示例**：

```javascript
const api = event.getAPI()
event.createLevel("example:coil_iron")
    .modifier(api.modifierDefinition([
        api.modifier("duration", "input", 0.95, "multiply", false),
        api.modifier("parallelism", "machine", 4, "add", false)
    ]))
```

#### `createObject() → MachineLevel`

- **参数表**：无。
- **返回**：不可变的 `cn.howxu.mmcr.api.machine.definition.MachineLevel` 声明，方块状态尚未解析，展示栈为空；不再返回运行时 `api.machine.level.MachineLevel`。
- **抛出**：`IllegalStateException`：`type` 或 `state` 未设置；资源 ID 或括号形式非法时抛 `IllegalArgumentException`。
- **默认值**：`modifier` 为 `ModifierDefinition.EMPTY`。
- **示例**：

```javascript
const level = levelBuilder.createObject()
```

#### `registerObject() → void`

- **参数表**：无。
- **返回**：无；把 `MachineLevel` 注册到当前结构注册窗口。
- **抛出**：重复或窗口已冻结时抛 `ApiRegistrationException`；类型未注册时由注册表拒绝。
- **默认值**：无。
- **示例**：

```javascript
levelBuilder.registerObject()
```

#### `register() → MachineLevelBuilderJS`

- **参数表**：无。
- **返回**：当前构建器。
- **抛出**：同 `registerObject()`。
- **默认值**：无。
- **示例**：

```javascript
event.createLevel("example:coil_iron")
    .type("example:coil")
    .state("minecraft:iron_block")
    .register()
```

:::warning 注意事项

- 等级类型应先于具体等级注册；先注册具体等级会因为找不到类型而被拒绝。
- 等级的 `priority` 表示同类型内的高低顺序；配方等级需求要求 `实际 priority >= 所需 priority`，高等级可以满足低等级需求，不要求等级 ID 相同。它不能替代结构等级槽位或配方的 `requiresLevel(...)` 声明。
- 同类型的 `priority` 和代表方块状态都必须唯一，注册校验会拒绝重复声明；注册多个等级时不能全部保留默认 `0`。
- `modifier` 采用统一的 `ModifierDefinition(List<MachineModifier>)`；这里没有 `parallelismBonus` / `factoryThreadBonus` / `IDENTITY` 旧字段。数值项需为有限数，目标、作用域与概率开关受 `MachineModifier` 校验；不能把所有操作的值都解释为正乘数。
:::
## 10. 控制器屏幕文本

### `ControllerScreenTextEventJS`

`append`、`appendAfter`、`replace`、`appendTranslatable`、`appendAfterTranslatable`、`replaceTranslatable`、`remove` 均保留下面的字符串行 ID 入口，并提供对应的 `Identifier` 重载。`appendAfter` 系列的两个行 ID 同时改为 `Identifier`；`scope`、翻译键和翻译参数不变。字符串行 ID 仍要求显式命名空间，ID 对象重载直接使用已解析的 ID。

> `cn.howxu.mmcr.compat.kubejs.ControllerScreenTextEventJS` 是 `MMCRStartupEventJS.registerControllerScreenText` 回调收到的事件对象，提供在控制器屏幕上添加、修改或删除文本行的能力。

**字段**

| 名称 | 类型 | 描述 |
|------|------|------|
| `context` | `ControllerRuntimeContext` | 控制器运行时上下文，`MachineBehaviorBuilderJS` 不可见，仅内部桥接。 |

**方法**

#### `machineId() → Identifier`

- **参数表**：无。
- **返回**：当前屏幕所属机器的注册 ID。
- **抛出**：无。
- **默认值**：无。
- **示例**：

```javascript
event.registerControllerScreenText("example:press", text => {
    const id = text.machineId()
})
```

#### `controllerPos() → BlockPos`

- **参数表**：无。
- **返回**：当前控制器方块位置。
- **抛出**：无。
- **默认值**：无。
- **示例**：

```javascript
const pos = text.controllerPos()
```

#### `append(String scope, String lineId, Component text) → void`

- **参数表**：`scope`（`String`），`controller` 或 `operation`；`lineId`（`String`）必须带命名空间，例如 `example:status`；`text`（`Component`），屏幕文本。
- **返回**：无。
- **抛出**：`IllegalArgumentException`：`scope` 为空或不在允许列表；`lineId` 为空、缺命名空间或缺路径；`text` 为 `null`。
- **默认值**：无。
- **示例**：

```javascript
text.append("controller", "example:status", Text.literal("Idle"))
```

#### `appendAfter(String scope, String lineId, String afterLineId, Component text) → void`

- **参数表**：`scope`（`String`），`controller` 或 `operation`；`lineId`（`String`），新行 ID；`afterLineId`（`String`），已存在行的 ID；`text`（`Component`）— 文本。
- **返回**：无。
- **抛出**：`IllegalArgumentException`：任一 ID 不合法或 `text` 为 `null`。
- **默认值**：无。
- **示例**：

```javascript
text.appendAfter("operation", "example:new", "example:in", Text.literal("after"))
```

#### `replace(String lineId, Component text) → void`

- **参数表**：`lineId`（`String`），已存在行 ID；`text`（`Component`），新文本。
- **返回**：无。
- **抛出**：`IllegalArgumentException`：`lineId` 不合法或 `text` 为 `null`。
- **默认值**：无。
- **示例**：

```javascript
text.replace("example:status", Text.literal("Updated"))
```

#### `appendTranslatable(String scope, String lineId, String key, Object... args) → void`

- **参数表**：`scope`、`lineId` 同上；`key`（`String`），翻译键；`args`（`Object...`），翻译占位参数。
- **返回**：无。
- **抛出**：`IllegalArgumentException`：`scope`/`lineId`/`key` 非法或 `args` 为 `null`。
- **默认值**：无。
- **示例**：

```javascript
text.appendTranslatable("controller", "example:status", "gui.example.status", Text.literal("75%"), 4)
```

#### `appendAfterTranslatable(String scope, String lineId, String afterLineId, String key, Object... args) → void`

- **参数表**：参数与 `appendTranslatable` 类似，但额外指定 `afterLineId`。
- **返回**：无。
- **抛出**：`IllegalArgumentException`：任一 ID 非法、`key` 非法或 `args` 为 `null`。
- **默认值**：无。
- **示例**：

```javascript
text.appendAfterTranslatable("controller", "example:after", "example:in", "gui.example.after", Text.literal("arg"))
```

#### `replaceTranslatable(String lineId, String key, Object... args) → void`

- **参数表**：`lineId`（`String`），已存在行 ID；`key`（`String`），翻译键；`args`（`Object...`），翻译占位参数。
- **返回**：无。
- **抛出**：`IllegalArgumentException`：`lineId`/`key` 非法或 `args` 为 `null`。
- **默认值**：无。
- **示例**：

```javascript
text.replaceTranslatable("example:status", "gui.example.status")
```

#### `remove(String scope, String lineId) → void`

- **参数表**：`scope`（`String`），`controller` 或 `operation`；`lineId`（`String`），已存在行 ID。
- **返回**：无。
- **抛出**：`IllegalArgumentException`：`scope` 不合法或 `lineId` 不合法。
- **默认值**：无。
- **示例**：

```javascript
text.remove("operation", "example:status")
```

#### Java 侧静态辅助

- `parseIdentifier(String value, String name)`：解析命名空间 ID，异常时抛出包含字段名的 `IllegalArgumentException`。
- `handler(Consumer<ControllerScreenTextEventJS> handler)`：把脚本回调包装为 `ControllerScreenTextHandler`。
- `parseScope(String value)`：把字符串映射到 `ControllerScreenTextScope`，非 `controller`/`operation` 抛 `IllegalArgumentException`。
- `parseNamespacedIdentifier(String value, String name)`：校验 `value` 含命名空间和路径后调用 `parseIdentifier`。

以上不是公开脚本入口：`parseIdentifier` / `handler` 为包级方法，`parseScope` / `parseNamespacedIdentifier` 为私有方法。屏幕事件的 `context` 字段也为私有，不可直接访问。

**注册入口**

控制器屏幕文本只能在启动期通过 `MMCRStartupEventJS.registerControllerScreenText(String machineId, Consumer<ControllerScreenTextEventJS> handler)` 注册；`MMCRServerEventJS` 没有该方法。

**示例**

```javascript
MMCREvents.startup(event => {
    event.registerControllerScreenText("example:press", text => {
        text.append("controller", "example:status", Text.literal("Idle"))
        text.appendTranslatable("operation", "example:progress", "gui.example.progress", 50)
    })
})
```

:::warning 注意事项

- `lineId` 必须是带命名空间的合法 ID；推荐使用 `your_mod:line_name`。
- 静态文本行（`controller` 作用域）每次客户端 tick 都会重新执行；`replace` 是最后一次写入生效的语义。
- 翻译键占位参数支持 `Component` 与基础数值；不要传入无法序列化为 JSON 的对象。
:::
## 11. 内部辅助

> 本节列出的是 KubeJS 集成层内部使用的辅助类，**不暴露给脚本**。它们的作用是支撑上面的 API，不要在用户脚本里直接引用。

### `KubeJSInterfaceHelpers`

`cn.howxu.mmcr.compat.kubejs.KubeJSInterfaceHelpers` 是内部工厂，没有全局绑定。脚本从 `event.getAPI()` 或三个构建器调用[端口选择器](#port-selectors)和[等级工厂](#port-requirements)即可，不需要加载这个类。

### `MachineRecipeFactory`

> `cn.howxu.mmcr.compat.kubejs.MachineRecipeFactory` 是 KubeJS 端配方类型 `mmcr:machine_recipe` 的 `KubeRecipeFactory`。它只暴露两个静态常量：

- `TYPE`（`Identifier`）— 配方类型 ID `mmcr:machine_recipe`。
- `INSTANCE`（`KubeRecipeFactory`）— KubeJS 端 `RecipeFactoryRegistry` 使用的工厂实例。

另有四个供集成层使用的静态辅助方法 `allowPartialOutputs(KubeRecipe) → boolean`、`smartInterfaceInput(String, float) → MachineRequirement`、`smartInterfaceInput(String, float, float) → MachineRequirement`、`smartInterfaceOutput(String, float) → MachineRequirement`。第一个读取 JSON 标志，并不是设置器；脚本通过 schema 的同名无参函数设置标志。

### `MachineRecipeSchema`

> `cn.howxu.mmcr.compat.kubejs.MachineRecipeSchema` 是 `mmcr:machine_recipe` 配方的 `RecipeSchema` 定义（详见第 7 节）。类内部维护 `RECIPE_POOL`（`recipe_pool`）/`TICK_TIME`/`OUTPUTS`/`MODIFIERS`/`REQUIREMENTS`/`MAX_THREADS`/`PARALLELIZED`/`CANCEL_IF_PER_TICK_FAILS`/`ALLOW_PARTIAL_OUTPUTS` 九个 `RecipeKey`、`JSON_ELEMENT` 通用 JSON 组件，以及静态 `SCHEMA` 实例。

`register(RecipeSchemaRegistry)` 在插件 `registerRecipeSchemas` 阶段被调用，类内部的 `JsonElementComponent` 提供了 JSON 元素与 KubeJS 类型系统之间的桥接。脚本不应直接构造 `MachineRecipeSchema`，只需通过 `event.custom({ type: "mmcr:machine_recipe", ... })` 使用其注册的字段与函数。

组件内部的 `type()` 返回 `mmcr:json` 组件类型键，`codec()` 用 `Codec.PASSTHROUGH` 转换 JSON，`typeInfo()` 声明 `JsonElement`，`wrap(RecipeScriptContext, Object)` 通过 KubeJS `JsonUtils.of` 转换脚本值，`allowEmpty()` 返回 `true`。每个附加函数内部的 `arguments()` 声明参数组件，`execute(...)` 修改配方 JSON 并保存；这些是 KubeJS 执行接口，不是用户脚本的新方法。

### `Plugin`

> `cn.howxu.mmcr.compat.kubejs.Plugin` 是 MMCR 的 `KubeJSPlugin` 实现。它在 `registerBindings` 中注入 `MMCR` 与 `MMCREvents`，在 `registerEvents` 中只注册 `mmcr` 事件组；后三个注册方法分别提供 `MachineRecipeFactory.INSTANCE`、`JSON_ELEMENT` 与 `MachineRecipeSchema.SCHEMA`。

具体方法为 `registerRecipeFactories(RecipeFactoryRegistry)`、`registerRecipeComponents(RecipeComponentTypeRegistry)`、`registerRecipeSchemas(RecipeSchemaRegistry)`，都由 KubeJS 调用，不是业务脚本注册入口。

`beforeScriptsLoaded` 与 `afterScriptsLoaded` 还负责：

- 在 `ScriptType.SERVER` 脚本加载前打开 `KubeJSContentReloadTransaction`；
- 在 `ScriptType.STARTUP` 脚本加载前调用 `PublicApiBootstrap.begin()` 并注册开发等级（当前为空实现）；
- 在 `ScriptType.SERVER` 脚本加载后调用 `MMCREvents.postServer()` 并通过 `Plugin.completeServerReload(...)` 提交事务；
- 在 `ScriptType.STARTUP` 脚本加载后调用 `MMCREvents.postStartup()` 并调用 `StartupContentRegistration.completeKubeJSStartupIfReady()`。

客户端加载前记录错误数，加载后发布配方信息事件；仅在 JEI 可用且错误数未增加时才用本轮声明替换旧的脚本配方说明和布局，失败时保留上次的声明。

脚本不需要直接引用 `Plugin`。

### `KubeJSContentReloadTransaction`

> `cn.howxu.mmcr.compat.kubejs.KubeJSContentReloadTransaction` 是 `MMCREvents.server` 事务期间累计结构与配方的容器。`MachineStructureBuilderJS.build()` 与 `MachineRecipeBuilderJS.build()` 都通过 `KubeJSContentReloadTransaction.active()` 取得当前事务对象并调用 `registerStructure(...)` 或 `registerRecipe(...)`。

同类内容的每个 ID 在事务中只能登记一次。准备候选内容时读取动态快照，移除上轮由本事务发布且仍与当前快照相等的条目，再加入本轮声明；同 ID 已属于其他配方池的配方会被跳过并记录错误。`RuntimeContentCoordinator.commitDynamicAndSnapshot` 统一校验、发布结构/配方快照，返回错误与实际快照；事务保存本轮有效配方，用于后续替换。

源码：[KubeJSContentReloadTransaction](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/f234477b/src/main/java/cn/howxu/mmcr/compat/kubejs/KubeJSContentReloadTransaction.java)、[Plugin.completeServerReload](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/f234477b/src/main/java/cn/howxu/mmcr/compat/kubejs/Plugin.java#L127)。完成重载的条件是 `errorCount == initialErrorCount || transaction.hasPublishableContent()`。有可发布候选时，即使脚本控制台增加错误仍会尝试提交有效内容并同步实际快照；不能承诺“任何脚本错误都撤销整轮”。完成路径在 `finally` 清除活动事务，abort 路径则移除本轮事务并清除活动状态。该类包私有，脚本不可见。

### `KubeJSRecipeSync`

> `cn.howxu.mmcr.compat.kubejs.KubeJSRecipeSync` 是 KubeJS 数据包配方重载 mixin（`RecipeManagerMixin`）调用的同步入口。`replaceDataPackRecipes(Iterable<RecipeHolder<?>>)` 会在每次 KubeJS 数据包配方完成加载后被调用：

1. 遍历传入的 `RecipeHolder`，筛选出 `MachineRecipe` 类型的条目；
2. 按 holder 的 ID 或配方内容，跳过当前活动事务拥有的配方，并校验其配方池已注册；并不是跳过所有历史上发布过的配方；
3. 调用 `RuntimeContentCoordinator.replaceKubeJSRecipesAndSnapshot` 替换 KubeJS 数据包配方层，并在 JEI 可用时重新加载展示。

该类是脚本不可见的内部桥接。

### `KubeJSReloadHooks`

> `cn.howxu.mmcr.compat.kubejs.KubeJSReloadHooks` 是 KubeJS 重载 mixin 在错误路径上调用 `Plugin.abortServerReload(manager)` 的桥接，避免把 mixin 放在 `compat.kubejs` 公共包外。该类只暴露 `abortServerReload(Object manager)` 静态方法，脚本不可见。

---

## 附：固定源码索引

以下索引覆盖 `compat/kubejs` 下全部 22 个源文件，方便核对公开入口、隐藏重载和内部调用。链接固定到对应的源码提交。

- **全局与事件**：[MMCRKubeJS](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/5912f92f611da4a94d85f26644a3f9b99e534d27/src/main/java/cn/howxu/mmcr/compat/kubejs/MMCRKubeJS.java)、[MMCRValues](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/5912f92f611da4a94d85f26644a3f9b99e534d27/src/main/java/cn/howxu/mmcr/compat/kubejs/MMCRValues.java)、[MMCREvents](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/5912f92f611da4a94d85f26644a3f9b99e534d27/src/main/java/cn/howxu/mmcr/compat/kubejs/MMCREvents.java)、[MMCRStartupEventJS](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/5912f92f611da4a94d85f26644a3f9b99e534d27/src/main/java/cn/howxu/mmcr/compat/kubejs/MMCRStartupEventJS.java)、[MMCRServerEventJS](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/5912f92f611da4a94d85f26644a3f9b99e534d27/src/main/java/cn/howxu/mmcr/compat/kubejs/MMCRServerEventJS.java)、[RecipeInformationEventJS](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/5912f92f611da4a94d85f26644a3f9b99e534d27/src/main/java/cn/howxu/mmcr/compat/kubejs/RecipeInformationEventJS.java)。
- **机器与结构**：[MachineBuilderJS](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/0b4e5f32265a19314bfca1134b74450f7d2e9018/src/main/java/cn/howxu/mmcr/compat/kubejs/MachineBuilderJS.java)、[MachineStructureBuilderJS](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/5912f92f611da4a94d85f26644a3f9b99e534d27/src/main/java/cn/howxu/mmcr/compat/kubejs/MachineStructureBuilderJS.java)、[MachineStructureStageBuilderJS](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/5912f92f611da4a94d85f26644a3f9b99e534d27/src/main/java/cn/howxu/mmcr/compat/kubejs/MachineStructureStageBuilderJS.java)、[MachineBehaviorBuilderJS](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/5912f92f611da4a94d85f26644a3f9b99e534d27/src/main/java/cn/howxu/mmcr/compat/kubejs/MachineBehaviorBuilderJS.java)、[MachineLevelBuilderJS](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/5912f92f611da4a94d85f26644a3f9b99e534d27/src/main/java/cn/howxu/mmcr/compat/kubejs/MachineLevelBuilderJS.java)、[LevelTypeBuilderJS](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/5912f92f611da4a94d85f26644a3f9b99e534d27/src/main/java/cn/howxu/mmcr/compat/kubejs/LevelTypeBuilderJS.java)。
- **工厂与配方**：[KubeJSApi](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/5912f92f611da4a94d85f26644a3f9b99e534d27/src/main/java/cn/howxu/mmcr/compat/kubejs/KubeJSApi.java)、[KubeJSInterfaceHelpers](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/5912f92f611da4a94d85f26644a3f9b99e534d27/src/main/java/cn/howxu/mmcr/compat/kubejs/KubeJSInterfaceHelpers.java)、[MachineRecipeBuilderJS](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/5912f92f611da4a94d85f26644a3f9b99e534d27/src/main/java/cn/howxu/mmcr/compat/kubejs/MachineRecipeBuilderJS.java)、[MachineRecipeSchema](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/5912f92f611da4a94d85f26644a3f9b99e534d27/src/main/java/cn/howxu/mmcr/compat/kubejs/MachineRecipeSchema.java)、[MachineRecipeFactory](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/5912f92f611da4a94d85f26644a3f9b99e534d27/src/main/java/cn/howxu/mmcr/compat/kubejs/MachineRecipeFactory.java)。
- **文本**：[ControllerScreenTextEventJS](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/5912f92f611da4a94d85f26644a3f9b99e534d27/src/main/java/cn/howxu/mmcr/compat/kubejs/ControllerScreenTextEventJS.java)。
- **加载与同步**：[Plugin](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/59943952980c1ae5048537a00b5978ef483e3818/src/main/java/cn/howxu/mmcr/compat/kubejs/Plugin.java)、[KubeJSContentReloadTransaction](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/5912f92f611da4a94d85f26644a3f9b99e534d27/src/main/java/cn/howxu/mmcr/compat/kubejs/KubeJSContentReloadTransaction.java)、[KubeJSRecipeSync](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/5912f92f611da4a94d85f26644a3f9b99e534d27/src/main/java/cn/howxu/mmcr/compat/kubejs/KubeJSRecipeSync.java)、[KubeJSReloadHooks](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/5912f92f611da4a94d85f26644a3f9b99e534d27/src/main/java/cn/howxu/mmcr/compat/kubejs/KubeJSReloadHooks.java)。

## 附：跨节注意事项

- **生命周期**：MMCR 启动窗口由 `Plugin.beforeScriptsLoaded` 打开、`afterScriptsLoaded` 关闭；机器定义、等级、修饰符与控制器屏幕文本必须在 `MMCREvents.startup` 回调中完成注册。`MMCREvents.server` 回调在服务端 KubeJS 内容事务内运行，调用 `build()` 时若事务已结束会抛 `IllegalStateException`。
- **块谓词类型**：门面返回 `cn.howxu.mmcr.api.machine.BlockPredicate`，`modifierUse` 转换为 `cn.howxu.mmcr.api.machine.definition.BlockPredicate`。两者都在底层 `api`；不能用 `publicapi` 视图替换脚本桥接参数。
- **配方多通道**：数据驱动配方与编程式事务配方是不同收集路径；无活动事务时编程式 `build()` 走静态注册。`MachineRecipeConverter` 是 IO 转换桥接，不是独立配方注册渠道。避免跨层重复 ID；同一事务重复登记会被拒绝，跨层冲突由内容协调器校验，不能承诺所有路径一律立即抛相同异常。
- **网络请求**：`sendRequest` 找不到目标接口或目标不在 `source` 的连接表时会抛 `IllegalArgumentException`；请求入队后由服务端网络处理触发同 ID 的 `requestProcess`。处理中检查失败会传入失败原因；失败回调必须已在源机器注册。请求体根对象必须是字符串键映射，键不可为空或非字符串，值最终会被 [`api.dataValue(...)`](#datavalueobject-value--datavalue) 包装成 `DataValue`。
- **智能接口**：智能接口类型在 `MachineBuilderJS.smartInterface(type, ...)` 注册时是机器级声明，结构可以同时通过 `set(symbol, smartInterfaceBlock())` 决定哪些位置允许放置接口；接口值由智能接口方块保存并供绑定的控制器读取。
- **可热加载范围**：机器定义、等级类型、等级、修饰符和控制器屏幕文本注册在启动脚本中，修改后必须重启游戏；结构、配方内容可随 `/reload` 重载。
- **语言约定**：KubeJS 转换对应参数，不意味着不同 Java 包的同名类互换。`@HideFromJS` 的重载只供 Java 侧使用；`extension(BlockArray...)`、`pattern(List<String>)`，以及 `recipePool`、`host`、`requiredHosts`、`anyOfPort` 的 `Identifier...` 重载被隐藏。机器纹理/声音的单值或定长 `Identifier` 重载现在对脚本可见；`fullStructure(...)`、`controllerSpec(...)` 与机器构造器也没有该注解。
