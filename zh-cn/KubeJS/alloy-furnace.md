---
title: 合金炉
order: 7
---

# 合金炉 — 修饰器系统

本文演示 MMCR 的 **Modifier 系统**：把一类"对配方的修饰规则"打包成可复用的修饰器，再用结构上的特殊方块位作为修饰器"使用处"。代码对应 [Java 端的 合金炉](../JavaAPI/alloy-furnace)。


## 机器简介

`合金炉` 由三个文件组成：

- `example/startup_scripts/A_Modifier_Machine.js`
- `example/server_scripts/structure/A_Modifier_Machine.js`
- `example/server_scripts/recipe/A_Modifier_Machine.js`

修饰器系统把"配方本身"与"机器里有什么方块"解耦。配方只关心输入输出，结构上的方块决定配方应该受到怎样的修饰。

同一份配方放到不同机器里，因为修饰器方块不同，效果也跟着不同。

## 涉及的文件

| 文件 | 阶段 | 角色 |
| --- | --- | --- |
| `example/startup_scripts/A_Modifier_Machine.js` | `MMCREvents.startup` | 注册机器 + 注册修饰器 + 注册修饰器触发物品 |
| `example/server_scripts/structure/A_Modifier_Machine.js` | `MMCREvents.server` | 把修饰器使用位绑定到结构字符 |
| `example/server_scripts/recipe/A_Modifier_Machine.js` | `ServerEvents.recipes` | 数据驱动配方 |

## API 跳转表

| KubeJS API（实际调用） | 文档位置 |
| --- | --- |
| `MachineBuilderJS.allowModifier(id)` | [机器允许哪些修饰符](../API/KubeJS#allow-modifier) |
| `modifier(String, String, double, String, boolean)` / `modifierDefinition(List<MachineModifier>)` / `modifierUse(String, BlockPredicate)` / `anyOfUpgradeBus()` | [API/KubeJS#kubejsapi](../API/KubeJS#kubejsapi) |
| `registerModifier(String, ModifierDefinition)` / `registerModifierItem(String, String)` | [API/KubeJS#mmcrstartupeventjs](../API/KubeJS#mmcrstartupeventjs) |
| `MachineStructureBuilderJS.modifier(String, ModifierUse)` | [API/KubeJS#machinestructurebuilderjs](../API/KubeJS#machinestructurebuilderjs) |
| `MachineRecipeSchema` 数据驱动配方字段 | [API/KubeJS#machinerecipeschema](../API/KubeJS#machinerecipeschema) |
| `MachineRecipeBuilderJS` | [API/KubeJS#machinerecipebuilderjs](../API/KubeJS#machinerecipebuilderjs) |

## 机器定义

`startup_scripts/` 目录下的 [A_Modifier_Machine.js](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/c7153d38e60e64b9a6af2703f06b998755de42b8/example/startup_scripts/A_Modifier_Machine.js)：

```js
// Use MMCR's machine modifier system.

MMCREvents.startup(event => {

    const api = event.getAPI()

    const builder = event
        .createMachine("mmcr_kubejs:kubejs_alloy_furnace")
        .displayNameKey("machine.mmcr_kubejs.kubejs_alloy_furnace")
        .recipePool("mmcr_kubejs:kubejs_alloy_furnace")
        .appearance('minecraft:bricks')
        .allowModifier("mmcr_kubejs:alloy_furnace_emerald_speedup")
        .allowModifier("mmcr_kubejs:alloy_furnace_lapis_doubling")

    builder.register()

    // 注册第一个修饰器：绿宝石块加速
    event.registerModifier(
        "mmcr_kubejs:alloy_furnace_emerald_speedup",
        api.modifierDefinition([
            api.modifier("duration", "input", 0.5, "multiply", false)
        ])
    )

    event.registerModifierItem(
        "minecraft:emerald_block",
        "mmcr_kubejs:alloy_furnace_emerald_speedup"
    )

    // 注册第二个修饰器：青金石块加倍
    event.registerModifier(
        "mmcr_kubejs:alloy_furnace_lapis_doubling",
        api.modifierDefinition([
            api.modifier("output", "output", 2, "multiply", false)
        ])
    )

    event.registerModifierItem(
        "minecraft:lapis_block",
        "mmcr_kubejs:alloy_furnace_lapis_doubling"
    )
})
```

### 为什么要写两次 `allowModifier`

机器默认不接受任何来自结构替换或升级总线的修饰器。本例先在机器上允许加速、增产这两个 ID，再分别注册规则。只写 `registerModifier` 不等于机器允许它；若漏掉增产 ID，后面的结构脚本仍把它用于 `M` 位，结构重载会失败。

### 修饰器注册

```js
event.registerModifier(
    "mmcr_kubejs:alloy_furnace_emerald_speedup",
    api.modifierDefinition([
        api.modifier("duration", "input", 0.5, "multiply", false)
    ])
)
```

`registerModifier(id, definition)` 把一个 `ModifierDefinition`（不可变的修饰器规则集）注册到启动期机器定义中，参数：

- `id`：修饰器 ID，配方和结构都会引用它。
- `definition`：通过 `KubeJSApi.modifierDefinition([...])` 创建，内部是 `MachineModifier` 列表。

### 单条修饰规则 `api.modifier(...)`

```js
api.modifier("duration", "input", 0.5, "multiply", false)
```

五个参数：`target`（目标）、`scope`（作用域）、有限数 `value`、`operation`（`add` / `multiply` / `subtract` / `divide` / `add_ratio`）、`chance`（是否修饰概率）。有效数值目标 / 作用域组合为 `duration/input`、`energy/input`、`chemical/input`、`heat/input`、`output/output`、`parallelism/machine`、`factory_threads/machine`。旧的 `recipe_threads/recipe` 仍可声明，但不再改变配方线程数。概率修饰仅适用于支持概率的目标（`chemical` 与 `output`）。另有布尔重载 `api.modifier('parallelized', 'recipe', true)`，不带 operation / chance 参数。

绿宝石加速 = 配方耗时 × 0.5。青金石规则针对 `output`，不只是某个物品 ID：本例的铁锭数量 × 2。固定加减和相对于基础值的增减先汇总，最后才应用乘除。

### 修饰器触发物品 `registerModifierItem(...)`

```js
event.registerModifierItem(
    "minecraft:emerald_block",
    "mmcr_kubejs:alloy_furnace_emerald_speedup"
)
```

`registerModifierItem(itemId, modifierId)` 把物品 ID 字符串绑定到修饰器 ID 上；修饰器须在合并启动定义时已注册。

启动期只保存 ID，物品默认数据组件绑定完成后才解析为数量为 1 的物品栈。不再接受 `ItemStack`，不要在这里调用 `Item.of(...)`。普通物品和方块物品都支持；未知物品或重复绑定会报错。

这个绑定供升级总线识别内部物品；结构替换方块由 `.modifier(...)` 独立声明。只有升级总线物品绑定，不会自动让结构 `M` 接受绿宝石块；只有结构替换声明，也不需要依赖物品绑定才能识别世界中的绿宝石块。

默认示例没有设置数量上限。多出的物品不会被移除，结构 `M` 位的绿宝石块仍按原规则计算。见[升级物品的生效上限](../API/KubeJS#modifier-item-limit)。

### 启动期不可热加载

机器、修饰器、修饰器触发物品全部由启动期窗口统一管理。

详见 [API/KubeJS#mmcrstartupeventjs](../API/KubeJS#mmcrstartupeventjs) 的注意事项。这些注册和 Java 的机器定义在启动时合并，结构脚本只能引用已注册且被本机允许的 ID。

## 结构

`server_scripts/structure/` 目录下的 [A_Modifier_Machine.js](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/f234477b/example/server_scripts/structure/A_Modifier_Machine.js)：

```js
MMCREvents.server(event => {
    const api = event.getAPI()

    const structure = event.createStructure("mmcr_kubejs:kubejs_alloy_furnace")

    structure
        .pattern(['DXD', 'XIX', 'XXX'])
        .pattern(['XMX', 'I I', 'XMX'])
        .pattern(['DXD', 'XCX', 'XXX'])
        .set('X', api.block('minecraft:bricks'))
        .set('D', api.anyOf(
            api.block('minecraft:bricks'),
            api.anyOfUpgradeBus()// ← 允许在角落放升级总线
        ))
        .set('M', api.block('minecraft:blast_furnace'))
        // 把 'M' 字符提升为修饰器使用位：
        .modifier('M', api.modifierUse(
            'mmcr_kubejs:alloy_furnace_emerald_speedup',
            api.block('minecraft:emerald_block')    // 替换方块必须是绿宝石块
        ))
        .modifier('M', api.modifierUse(
            'mmcr_kubejs:alloy_furnace_lapis_doubling',
            api.block('minecraft:lapis_block')      // 替换方块必须是青金石块
        ))
        .set('I', api.anyOf(api.block('mmcr:item_input_bus'), api.block('mmcr:item_output_bus'), api.block('mmcr:energy_input_hatch')))
        .controller('C')
        .build()
})
```

### `.modifier(symbol, use)` 升级字符为修饰器使用位

```js
.modifier('M', api.modifierUse(
    'mmcr_kubejs:alloy_furnace_emerald_speedup',
    api.block('minecraft:emerald_block')
))
```

这是修饰器系统的"使用处"声明。

`api.modifierUse(modifierId, replacement)` 返回 [`ModifierUse`](../API/KubeJS#kubejsapi)，参数：

- `modifierId`：必须先用 `event.registerModifier(...)` 注册过。
- `replacement`：当玩家在结构上这个位置放了对应方块（即绿宝石块），MMCR 就把对应修饰器"激活"。

`.modifier('M', ...)` 把字符 `M` 升级为修饰器使用位。

同一个字符 `M` 可以链式调用多次 `.modifier(...)`，所有这些 `ModifierUse` 共享 `M` 的位置。

### 默认方块 + 修饰器替换方块

```js
.set('M', api.block('minecraft:blast_furnace'))
.modifier('M', api.modifierUse('...', api.block('minecraft:emerald_block')))
```

`M` 的默认方块是 `minecraft:blast_furnace`（高炉）。

当玩家把这个位置替换为绿宝石块时，修饰器被激活。

**注意：替换方块必须是绿宝石块或青金石块之一**。其他方块，例如钻石块，放在这里既不会触发修饰器，也不会让结构成型。

:::warning 注意
修饰器 `modifierUse` 的"替换方块"在 [API/KubeJS](../API/KubeJS#kubejsapi) 中明确禁止传入 `any()`，必须是一个具体的方块谓词。
:::

### 角落升级舱

```js
.set('D', api.anyOf(
    api.block('minecraft:bricks'),
    api.anyOfUpgradeBus()
))
```

`api.anyOfUpgradeBus()` 是 [KubeJSApi](../API/KubeJS#kubejsapi) 提供的升级总线并集谓词，方便玩家在结构角落摆升级舱而不破坏结构。

### 端口与控制器

`I` 是物品输入 / 输出 / 能量输入的并集，`C` 是控制器。和 高炉 的处理方式一致。

## 配方

`server_scripts/recipe/` 目录下的 [A_Modifier_Machine.js](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/f234477b/example/server_scripts/recipe/A_Modifier_Machine.js)：

```js
ServerEvents.recipes( event => {

    event.custom({
        type: 'mmcr:machine_recipe',
        recipe_pool: 'mmcr_kubejs:kubejs_alloy_furnace',
        tick_time: 300,
        parallelized: true,
        requirements: [
            {
                type: 'minecraft:item',
                io: 'input',
                item: '#minecraft:swords',
                components: {
                    'minecraft:enchantments': {
                        'minecraft:sharpness': 2
                    }
                },
                count: 1,
                // consume_chance: 0.5  ← 输入物品消耗概率，默认 1
            },
            {
                type: 'minecraft:item',
                io: 'output',
                stack: {
                    id: 'minecraft:iron_ingot',
                    count: 2,
                    components: {
                        'minecraft:custom_name': {
                            text: 'What an amazing design!'
                        },
                        'minecraft:enchantments': {
                            'minecraft:sharpness': 3
                        }
                    }
                },
                // chance: 0.5  ← 输出概率，默认 1
            },
            {
                type: 'neoforge:energy',
                io: 'input',
                fe_per_tick: 10
            }
        ]
    })
})
```

### 配方本身不带修饰器效果

这个配方的输入是"一把锋利 II 的剑"，输出是"两颗带自定义名 + 锋利 III 的铁锭"，300 tick，10 FE/tick。**和修饰器无关**。

修饰器效果在配方运行时由结构里实际摆的绿宝石块 / 青金石块动态叠加。

如果两个 `M` 都放绿宝石块，本例用两参数重载注册的同一修饰器 ID 只计一次，耗时仍为 × 0.5。

不同 ID 的修饰器可以叠加，例如一个绿宝石块加一个青金石块可同时加速与增产。要让两个 `M` 上的同一加速修饰器重复乘算，见[叠加策略](../API/KubeJS#modifier-stacking)。

### 数据驱动配方字段

本配方的字段含义已在 [高炉](blast-furnace) 中详述。

本教程新增的是输入 / 输出都用 `components` 做数据组件匹配，`#minecraft:swords` 任意剑 + `sharpness: 2`，输出带 `custom_name` + `sharpness: 3`，以及 `consume_chance` / `chance` 这两个可选概率字段。

完整字段表见 [API/KubeJS#machinerecipeschema](../API/KubeJS#machinerecipeschema)。

配方支持热重载。

## 特殊机制：Modifier 系统

### `allowModifier` / `ModifierDefinition` / `ModifierUse` / `OutputPolicy` 四者的角色

修饰器系统里有四种对象，各司其职：

| 对象 | 角色 | 出现阶段 |
| --- | --- | --- |
| `MachineBuilderJS.allowModifier(id)` | **机器许可**：允许这个 ID 的整组规则作用于结构方块和升级总线物品 | 启动期 |
| `ModifierDefinition` | **定义**：一组不可变的修饰规则集合（`duration` × 0.5 等） | 启动期 |
| `ModifierUse` | **使用位**：在结构某个字符上声明"这里放哪个方块触发哪个修饰器" | 服务期（结构） |
| `OutputPolicy` | **输出策略**：决定输出全部接受（`REQUIRE_FULL`）还是允许部分接受（`ALLOW_PARTIAL`） | 配方运行时 |

关系：

1. 启动期：`.allowModifier(id)` 声明本机支持的 ID → `registerModifier(id, def)` 注册定义 → `registerModifierItem(itemId, id)` 注册触发物品 ID。
2. 服务期：`.modifier(symbol, modifierUse(id, replacement))` 把定义"挂"到结构字符 `M` 上。
3. 运行时：玩家把对应方块放到 `M` 位置，MMCR 识别为"使用了某个修饰器"，把定义里的规则叠加到正在跑的配方上。
4. 输出：配方结束输出时按 `OutputPolicy` 决定"全部接受"还是"部分接受"。本教程配方没显式设置，沿用默认值 `REQUIRE_FULL`。

### 同一字符共享多个修饰器

```js
.set('M', api.block('minecraft:blast_furnace'))
.modifier('M', api.modifierUse('...emerald_speedup', api.block('minecraft:emerald_block')))
.modifier('M', api.modifierUse('...lapis_doubling', api.block('minecraft:lapis_block')))
```

字符 `M` 同时支持两种修饰器使用位。

玩家在 `M` 位置放绿宝石块就加速、放青金石块就加倍。

如果需要同时加速与加倍，使用两个 `M`，一个放绿宝石、一个放青金石。结构中间层只有两个 `M`，不是四个。

### 修饰器与配方的关系

修饰器效果在配方**运行时**叠加，不写入配方数据本身。这意味着：

- 同一个修饰器定义可以被多个机器结构复用：`alloy_furnace_emerald_speedup` 可以挂到各自已允许该 ID 的机器的 `M` 位。
- 同一台机器的不同配方共享修饰器效果：加速修饰器对所有配方生效，不是逐配方配置的。
- 玩家摆什么方块决定效果：`M` 放默认高炉时无修饰器，也可放绿宝石块或青金石块；留空会使结构失配。

本例机器声明了 `mmcr_kubejs:kubejs_alloy_furnace` 配方池，配方的 `recipe_pool` 从该池检索。虽然 JSON 写了 `parallelized: true`，机器未开启 `allowParallelism()`，本例不能仅凭该字段使用并行控制器。输入 `components` 用于组件值匹配，输出的 `stack.components` 则实际写入产物；输入消耗概率与输出概率分别是 `consume_chance`、`chance`，默认均为 1，输入概率 0 表示仍要求物品在场但不消耗。

## 实现依据

- [KubeJSApi：修饰器数值、定义与替换谓词转换](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/f234477b/src/main/java/cn/howxu/mmcr/compat/kubejs/KubeJSApi.java)
- [MMCRStartupEventJS：启动期注册入口](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/c7153d38e60e64b9a6af2703f06b998755de42b8/src/main/java/cn/howxu/mmcr/compat/kubejs/MMCRStartupEventJS.java)
- [MachineModifier：目标、概率与组合运算](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/f234477b/src/main/java/cn/howxu/mmcr/api/machine/modifier/MachineModifier.java)
- [MachineControllerBlockEntity：按注册策略收集匹配方块](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/c7153d38e60e64b9a6af2703f06b998755de42b8/src/main/java/cn/howxu/mmcr/internal/tile/MachineControllerBlockEntity.java)
- [JSON 解析器](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/f234477b/src/main/java/cn/howxu/mmcr/api/recipe/MachineRecipeJson.java) / [物品需求 codec](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/f234477b/src/main/java/cn/howxu/mmcr/api/recipe/requirement/ItemRequirement.java)

## 延伸阅读

- [机器允许哪些修饰符](../API/KubeJS#allow-modifier) — 机器许可的 ID、升级总线过滤和结构校验。
- [KubeJS API 修饰符与等级](../API/KubeJS#kubejsapi) — `MachineModifier` 参数与 `ModifierDefinition` 构造方法。
- [Java `ModifierDefinition`](../API/JavaAPI#modifierdefinition) — 修饰符集合与目标定义。
- [API/KubeJS#modifierusestring-modifierid-blockpredicate-replacement--modifieruse](../API/KubeJS#kubejsapi) — 结构上"使用位"的声明。
- [API/KubeJS#registermodifierstring-id-modifierdefinition-definition--void](../API/KubeJS#mmcrstartupeventjs) — 启动期注册修饰器。
- [`registerModifierItem(itemId, modifierId)`](../API/KubeJS#mmcrstartupeventjs) — 启动期绑定触发物品。
- [API/KubeJS#machinestructurebuilderjs](../API/KubeJS#machinestructurebuilderjs) — 结构层 `.modifier(symbol, use)`。
- [API/KubeJS#machinerecipeschema](../API/KubeJS#machinerecipeschema) — 数据驱动配方字段全集。
