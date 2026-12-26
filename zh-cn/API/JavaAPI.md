---
title: JavaAPI
---

# Java 公共 API 参考

本页集中列出 Java 公共层的入口、声明、运行时视图和扩展契约，对应 **Minecraft 26.1.2**，源码基线为提交 [`0b50ac552`](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/tree/0b50ac5526bfc310a94d004b728eb1d1191c60ac)。

## 包路径与边界

公共 API 根包为 **`cn.howxu.mmcr.publicapi`**。下文每节注明包名；节内的简单类型名与该包拼接即为完整类名，嵌套类型按 `外层类型.内层类型` 引用。签名块省略 import 和实现体；接口方法隐含 `public`，工厂方法标明 `static`，可空值用 `@Nullable` 标出。

| 包（均以 `cn.howxu.mmcr.publicapi` 为前缀） | 内容 |
| --- | --- |
| root | `Machines`、`Structures`、`Recipes`、`ApiIds`、`ReadableNumber` |
| `registration` `event` | 注册窗口、注册器、定义 Provider、注册异常 |
| `machine` | 机器声明、控制器/外观/工厂选项、智能接口 |
| `structure` `structure.level` | 模式、阶段、端口约束、等级与槽位 |
| `recipe` `recipe.requirement` | 配方、IO 值、需求、输出扩展 |
| `recipe.component` `recipe.modifier` | 数据组件条件、修饰符 |
| `recipe.extension` | 规划、能力读取、预留、事务操作、同步 Codec |
| `behavior` `runtime` | 行为钩子、上下文、IO 快照和事务、运行状态 |
| `data` `network` | 数据值/存储/仓库契约、排队请求 |
| `presentation` | 控制器文本、Jade 文本、IO 展示 |
| `ui` | 控制器 UI 快照、类型化协议、服务端请求与状态提供器 |
| `client.ui` | 完整屏幕工厂、打开上下文、会话、槽位显隐与订阅 |
| `client.render` `client.jei` | 客户端渲染与 JEI 注册 |

[`apiJar` 的包含规则](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/f234477b/gradle/scripts/publishing.gradle)仅为 `cn/howxu/mmcr/publicapi/**/*.class`。Minecraft、NeoForge、Gson、Mojang Codec 等签名依赖仍需由调用方的开发环境提供。

`cn.howxu.mmcr.api` 是底层能力、注册和执行实现，`cn.howxu.mmcr.internal.api.facade` 是适配层，均不属于这个公共 jar。公共层没有暴露底层控制器方块实体、能力注册表、facet 注册、`bridgeValue()` 或内部转换入口。KubeJS 直接使用底层 API。

### 对象所有权与扩展规则

- `Draft`、`Options`、`Spec`、`View`、注册器等标有 `@ApiStatus.NonExtendable` 的接口由 MMCR 创建。通过工厂或回调取得，**不要自行实现、继承或强转到底层类型**。
- `Draft` 是可变配置句柄，链式方法返回当前句柄；`build()` 产生声明视图，并不等于注册。注册回调内部由 MMCR 自动构建，不要求回调返回构建器。
- `Spec` 是声明视图；运行中的配方使用 `RecipeView`，机器使用 `MachineView`。它们不是可用 `new` 构造的公共 record。
- 真正可由附属 Mod 实现的 SPI 包括 `MachineDefinitionProvider`、行为/网络/文本/渲染回调、`Repository`、`Reservation`、`RequirementExtension`、`RequirementExecution`、`OutputExtension`、`RecipeOperation`、`OperationPlanner`、`ReservationPlanner`、`SyncPayloadCodec`、`ControllerUiFactory`、`UiRequestHandler`、`UiStateProvider`。
- 公共 record 用于明确的数据载体，例如 `RepositoryContext`、`RepositoryRequest`、`ResourceAmount`、`HeatState` 和扩展规划结果。

## 1. 注册事件与 Provider

`cn.howxu.mmcr.publicapi.registration` 与 `cn.howxu.mmcr.publicapi.event`

启动按**机器定义 → 结构 → 配方**收集。结构与 Java/KubeJS 共用底层收集器；同一机器结构不能在两端重复提交。注册窗口由 MMCR 关闭，公共注册器和事件不暴露 `freeze()`、`prepare()`、`current()`、`resetCollector()`。

### `MachineDefinitionProvider`

完整类名：`cn.howxu.mmcr.publicapi.registration.MachineDefinitionProvider`。

```java
public interface MachineDefinitionProvider {
    void register(RegisterMachineDefinitionsEvent event);
}
```

定义注册需要实现 Provider。生产启动先调用 `ServiceLoader.load(MachineDefinitionProvider)` 中的 Provider，随后注册动态控制器并冻结窗口。不要在两条路径中重复提交同一 ID。

Provider 示例：

```java
public final class MyMachinesProvider implements MachineDefinitionProvider {
    public static final Identifier MACHINE =
            Identifier.fromNamespaceAndPath("my_mod", "my_machine");

    @Override
    public void register(RegisterMachineDefinitionsEvent event) {
        event.registerMachine(MACHINE, machine -> machine
                .displayNameKey("machine.my_mod.my_machine")
                .recipePool(Identifier.fromNamespaceAndPath("my_mod", "shared_pool")));
    }
}
```

资源文件 `META-INF/services/cn.howxu.mmcr.publicapi.registration.MachineDefinitionProvider` 每行填写实现类全名：

```text
com.example.MyMachinesProvider
```

Provider 只收集定义，结构和配方仍在各自事件中注册。启动声明变更需要重启游戏。

源码：[Provider](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/f234477b/src/main/java/cn/howxu/mmcr/publicapi/registration/MachineDefinitionProvider.java)、[生产启动顺序](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/f234477b/src/main/java/cn/howxu/mmcr/internal/registration/StartupContentRegistration.java)。

### `RegisterMachineDefinitionsEvent` 与 `MachineRegistrar`

```java
// event.RegisterMachineDefinitionsEvent extends net.neoforged.bus.api.Event
public RegisterMachineDefinitionsEvent();
public RegisterMachineDefinitionsEvent(MachineRegistrar registrar);
public MachineRegistrar registrar();
public void registerMachine(Identifier id, Consumer<MachineDraft> configuration);
public void registerMachine(MachineSpec definition);
public Map<Identifier, MachineSpec> definitions();
public void registerModifier(Identifier id, ModifierBundle modifier);
public void registerModifier(Identifier id, ModifierBundle modifier, boolean stackable);
public void registerModifier(Identifier id, ModifierBundle modifier, boolean stackable, BlockStackingMode mode);
public void registerModifierItem(Identifier itemId, Identifier modifierId);
public void limitModifierItems(Identifier modifierId, int maxCount);
public Map<Identifier, ModifierBundle> modifiers();
public Map<Identifier, List<ItemStack>> modifierItems();
public Map<Identifier, Identifier> modifierItemIds();

// registration.MachineRegistrar
void registerMachine(Identifier id, Consumer<MachineDraft> configuration);
void registerMachine(MachineSpec definition);
Map<Identifier, MachineSpec> definitions();
void registerModifier(Identifier id, ModifierBundle modifier);
default void registerModifier(Identifier id, ModifierBundle modifier, boolean stackable);
default void registerModifier(Identifier id, ModifierBundle modifier, boolean stackable, BlockStackingMode blockMode);
void registerModifierItem(Identifier itemId, Identifier modifierId);
default void limitModifierItems(Identifier modifierId, int maxCount);
Map<Identifier, ModifierBundle> modifiers();
Map<Identifier, List<ItemStack>> modifierItems();
Map<Identifier, Identifier> modifierItemIds();
```

回调方式自动执行构建；直接方式接受 `Machines.machine(id)...build()` 产生的 `MachineSpec`。`definitions()` 返回不可变映射快照，可用于检查已有 ID，但不要借此默默覆盖别的 Mod 的声明。事件的公开构造器不表示可以自行创建窗口并让生产注册系统采用它。

:::warning c7153d38 迁移说明
把原来写在 `RegisterMachineStructuresEvent` 中的 `registerModifier`、`registerModifierItem`、`limitModifierItems` 及对应查询移到机器定义回调。原来的 `allowModifiers()` 和布尔重载已删除；在每台要使用这些效果的机器上逐个调用 `MachineDraft.allowModifier(Identifier)`。不调用就不允许任何命名修饰符通过结构替换或升级总线生效。
:::

`MachineSpec.allowedModifierIds()` 返回这台机器允许的 ID 的只读集合。一个 ID 代表整个 `ModifierBundle`。全局注册一次即可，但每台机器要分别允许；允许同一 ID 两次不会增加效果。等级自带的效果和智能接口映射不走这份许可名单。升级总线中绑定了其他 ID 的物品仍在槽内，但不计入本机的有效件数，也不参与叠加。

修饰符物品绑定改为传入物品 ID，而不是 `ItemStack`。MMCR 在物品默认数据组件绑定完成后才解析 ID 并创建数量为 1 的物品栈，普通物品和方块物品均可使用。`modifierItemIds()` 是 **物品 ID → 修饰符 ID** 的只读快照；`modifierItems()` 只返回收集器中已有的物品栈绑定，不会解析或合并这些待处理 ID，因此不能用它判断 ID 绑定是否存在。

Java 与 KubeJS 的启动定义收集完毕后才核对引用：机器许可、物品绑定和数量上限可以先引用稍后注册的 ID，但启动提交时仍未注册就会失败，即使机器没有结构也一样。重复物品绑定会被拒绝；未知或空物品在默认组件绑定后的物品解析阶段报错。启动声明修改后需重启。

源码：[机器定义事件](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/c7153d38e60e64b9a6af2703f06b998755de42b8/src/main/java/cn/howxu/mmcr/publicapi/event/RegisterMachineDefinitionsEvent.java)、[启动引用校验测试](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/c7153d38e60e64b9a6af2703f06b998755de42b8/src/test/java/cn/howxu/mmcr/registration/ContentRegistrationCoordinatorTest.java)、[总线物品与实际生效规则](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/c7153d38e60e64b9a6af2703f06b998755de42b8/src/main/java/cn/howxu/mmcr/internal/runtime/ComponentRuntime.java)。

#### 同一修饰符 ID 的叠加机制 {#modifier-stacking}

`registerModifier` 的后两个参数决定**同一 ID 从结构方块和升级总线生效几次**。

| 注册方式 | 多个匹配方块 | 升级总线物品 | 方块和物品同时提供同一 ID |
| --- | --- | --- | --- |
| `registerModifier(id, bundle)` | 旧行为：同一 ID 的方块效果只算一次 | 按有效物品数量计算 | 两边都生效 |
| `registerModifier(id, bundle, false)` | 一份 | 一份，不随数量增加 | 逐属性择优，不重复计算 |
| `registerModifier(id, bundle, true)` | 按匹配位置数，默认 `BlockStackingMode.ADD` | 按有效物品数量计算 | 两边都生效 |
| `registerModifier(id, bundle, true, mode)` | 按匹配位置数，以指定模式合并 | 与上一行相同，不受 `mode` 影响 | 两边都生效 |

开启叠加时，同一位置即使匹配同一 ID 的多条替换规则也只算一个方块；升级总线则按修饰符 ID 汇总已绑定物品的栈内件数。关闭叠加时，若两个来源给同一属性的效果不同，分别用该属性的实际基础值计算：耗时、能量输入、化学品输入和热量输入取较小结果，输出、并行上限和工厂总线程数取较大结果。数量与概率分别比较；某项只有一边提供就保留那一边；布尔 `parallelized(false)` 优先于 `true`。

以两个方块各减少 10% 耗时为例：

| 单位规则 | 方块模式 `ADD` | 方块模式 `MULTIPLY` | 升级总线计两件时 |
| --- | --- | --- | --- |
| `MULTIPLY 0.9` | 倍率相对 1 的变化相加：×0.8 | 倍率连乘：×0.81 | ×0.81 |
| `ADD_RATIO -0.1` | 相对量 −0.2 | 相对量为 0.9² − 1，即 −0.19 | 相对量 −0.2 |
| `SUBTRACT 10`（固定减 10 tick） | 减 20 tick | 减 20 tick | 减 20 tick |

一般地，`n` 个倍率为 `f` 的方块在加法模式得到 `1 + n × (f − 1)`，在乘法模式得到 `fⁿ`；除法先把非零除数换成倒数。固定加减始终按份数相加，布尔开关不做乘方。三参数重载的 `true` 只省略**方块模式**；省略整个 `stackable` 参数则回到旧行为，不等于传 `false`。

```java
var speed = Modifiers.bundle(Modifiers.numeric("duration", ModifierScope.INPUT,
        -0.1, ModifierOperation.ADD_RATIO, false));
event.registerModifier(Identifier.parse("my_mod:speed"), speed, true, BlockStackingMode.ADD);
```

该示例只注册规则。在机器定义中允许 `my_mod:speed` 并把它绑定到结构替换位后，两个匹配位置会把 100 tick 减到 80 tick（无其他修饰时）。

源码：[公共注册重载](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/c7153d38e60e64b9a6af2703f06b998755de42b8/src/main/java/cn/howxu/mmcr/publicapi/registration/MachineRegistrar.java)、[按方块与物品数量合并规则](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/c7153d38e60e64b9a6af2703f06b998755de42b8/src/main/java/cn/howxu/mmcr/api/machine/modifier/ModifierStacking.java)、[按属性选择来源](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/c7153d38e60e64b9a6af2703f06b998755de42b8/src/main/java/cn/howxu/mmcr/api/machine/modifier/MachineModifier.java)。

#### 升级总线物品的生效上限 {#modifier-item-limit}

在 `RegisterMachineDefinitionsEvent` 上调用 `event.limitModifierItems(modifierId, maxCount)`，限制**每台机器有多少件物品能触发这个修饰符**。同一台机器先把所有升级总线中绑定到该 ID 的物品件数相加，再取总数和上限中的较小值，最后按[叠加策略](#modifier-stacking)计算效果。未声明上限时直接使用总数。

```java
var speed = Identifier.parse("my_mod:speed");
event.registerModifier(speed, Modifiers.bundle(Modifiers.numeric(
        "duration", ModifierScope.INPUT, 0.5F, ModifierOperation.MULTIPLY, false)));
event.registerModifierItem(Identifier.parse("minecraft:diamond"), speed);
event.registerModifierItem(Identifier.parse("minecraft:emerald"), speed);
event.limitModifierItems(speed, 4);
```

假设机器定义调用了 `allowModifier(speed)`，它的两条总线分别放了3个钻石和3个绿宝石，且没有其他修饰，160 tick 的配方耗时变为 `160 × 0.5⁴ = 10` tick。移走其中一条总线后，剩下 3 件生效，耗时变为 20 tick。结构方块不占这 4 件名额，若注册时传了 `stackable=false`，上限为4不会让物品效果叠4次。

`maxCount` 必须是正整数。同一修饰符 ID 只能声明一次上限；可以先声明上限再注册修饰符，但合并启动定义时必须能找到该 ID。非正值、重复声明、合并时仍未知的 ID 或冻结后再声明都会导致注册失败。

源码：[机器定义注册器](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/c7153d38e60e64b9a6af2703f06b998755de42b8/src/main/java/cn/howxu/mmcr/publicapi/registration/MachineRegistrar.java)、[注册校验测试](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/c7153d38e60e64b9a6af2703f06b998755de42b8/src/test/java/cn/howxu/mmcr/publicapi/event/StructureRegistrationCollectorTest.java)、[两条总线共享上限的用例](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/c7153d38e60e64b9a6af2703f06b998755de42b8/src/gametest/java/cn/howxu/mmcr/StartupRegistryReferenceGameTest.java)。

### `RegisterMachineStructuresEvent` 与 `StructureRegistrar`

```java
// event.RegisterMachineStructuresEvent extends Event
public RegisterMachineStructuresEvent(Collection<Identifier> machineIds);
public RegisterMachineStructuresEvent(StructureRegistrar registrar);
public StructureRegistrar registrar();
public void registerStructure(Identifier id, Consumer<StructureDraft> configuration);
public void registerStructure(StructureSpec structure);
public void registerLevelType(LevelTypeSpec type);
public void registerLevel(MachineLevelSpec level);
public Map<Identifier, StructureSpec> structures();
public Map<Identifier, LevelTypeSpec> levelTypes();
public Map<Identifier, MachineLevelSpec> levels();

// registration.StructureRegistrar：与事件的注册/查询方法同名同签名
void registerStructure(Identifier machineId, Consumer<StructureDraft> configuration);
void registerStructure(StructureSpec structure);
void registerLevelType(LevelTypeSpec type);
void registerLevel(MachineLevelSpec level);
Map<Identifier, StructureSpec> structures();
Map<Identifier, LevelTypeSpec> levelTypes();
Map<Identifier, MachineLevelSpec> levels();
```

机器 ID 必须在定义阶段声明，一台机器只能提交一个结构。注册等级前先注册等级类型。等级声明保留到结构窗口冻结时才解析方块状态；`levels()` 在此之前也能查询尚未解析的声明，不要在启动早期主动读取其 `statePredicate().blockState()`。

结构窗口冻结时检查等级槽位引用。结构各阶段的修饰符替换只引用 ID，不能替机器授予许可。启动提交和服务端结构重载都会检查：ID 必须已注册，且必须在该机器的许可集合中；任一条件不满足就拒绝这份结构，而不是静默跳过方块。

### `RegisterMachineRecipesEvent` 与 `RecipeRegistrar`

```java
// event.RegisterMachineRecipesEvent extends Event
public RegisterMachineRecipesEvent();
public RegisterMachineRecipesEvent(RecipeRegistrar registrar);
public RecipeRegistrar registrar();
public void registerRecipe(RecipeSpec recipe);
public void registerRecipe(Identifier id, Consumer<RecipeDraft> configuration);
public Map<Identifier, RecipeSpec> recipes();

// registration.RecipeRegistrar
void registerRecipe(RecipeSpec recipe);
void registerRecipe(Identifier id, Consumer<RecipeDraft> configuration);
Map<Identifier, RecipeSpec> recipes();
```

配方 ID 全局唯一；配方必须声明一个配方池。`recipes()` 是不可变声明快照，不是运行中的合成列表。客户端渲染、JEI 和完整控制器 UI 的注册事件见后文。

### `RegistrationException`

```java
public final class RegistrationException extends IllegalStateException {
    public RegistrationException(String message);
    public RegistrationException(String message, Throwable cause);
}
```

公共适配层将注册窗口拒绝、重复声明等底层 `IllegalStateException` 转换为该异常；已是 `RegistrationException` 的错误保留。空参数仍可能抛 `NullPointerException`，非法声明参数仍可能抛 `IllegalArgumentException`；不要将所有错误一概描述成同一种异常。构建失败或校验失败应修正声明，而不是在关闭窗口后重试。

## 2. 顶层入口

`cn.howxu.mmcr.publicapi`

### `Machines`

```java
public static boolean isRegistrationOpen();
public static MachineDraft machine(Identifier id);
```

创建机器声明草稿；`id` 不能为 `null`。`isRegistrationOpen()` 查询定义注册状态，不负责开启窗口。

### `Structures`

```java
public static StructureDraft structure();
public static PatternDraft pattern();
public static StructureStageDraft stage();
```

结构、模式和单个阶段的工厂入口。**模式入口是 `Structures.pattern()`**；该提交没有独立的 `Patterns` 类型。

### `Recipes`

```java
public static boolean isRegistrationOpen();
public static RecipeDraft recipe(Identifier id);
```

查询配方声明窗口，或创建草稿。`recipe(null)` 抛 `IllegalArgumentException`。创建草稿与提交到注册器是两件事。

### `ApiIds`

```java
public static Identifier id(String path);
```

产生 **`mmcr` 命名空间**的 ID。附属 Mod 自己的 ID 应使用 `Identifier.fromNamespaceAndPath("my_mod", "...")`，不要误用该工厂。

### `ReadableNumber`

```java
public static String format(int value);
public static String format(long value);
public static String format(BigInteger value);
public static String format(BigDecimal value);
public static String formatExact(long value);
public static String formatCompact(int value);
public static String formatCompact(long value);
public static String formatCompact(BigInteger value);
public static String formatCompact(BigDecimal value);
public static String formatForSlot(long value, int scale, String unit);
```

用于可读数字和槽位显示。`formatForSlot` 接受缩放精度及单位；返回的是展示字符串，不能作为存储数值或反向解析协议。大整数/小数应直接传 `BigInteger`/`BigDecimal`，避免先转换成 `double` 丢精度。

## 3. 机器声明

`cn.howxu.mmcr.publicapi.machine`

### `MachineDraft`

由 `Machines.machine(id)` 或定义事件回调提供。

```java
MachineDraft displayNameKey(String key);
MachineDraft recipePool(Identifier... ids);
MachineDraft expandableStructure();
MachineDraft expandableStructure(boolean enabled);
MachineDraft controller(Consumer<ControllerOptions> configure);
MachineDraft appearance(Consumer<AppearanceOptions> configure);
MachineDraft factory(Consumer<FactoryOptions> configure);
MachineDraft recipeBehavior(Consumer<RecipeHooks> configure);
<T> MachineDraft recipeBehavior(Supplier<T> factory, Consumer<RecipeHooks.ForInstance<T>> configure);
MachineDraft tickBehavior(Consumer<TickHooks> configure);
MachineDraft preServerTick(Consumer<MachineContext> callback);
MachineDraft preServerTick(Supplier<? extends Consumer<MachineContext>> factory);
MachineDraft postServerTick(Consumer<MachineContext> callback);
MachineDraft postServerTick(Supplier<? extends Consumer<MachineContext>> factory);
MachineDraft role(MachineKind kind);
MachineDraft acceptedModule(Identifier id);
MachineDraft networkInterface(int maxCount, int maxConnections);
MachineDraft allowNetworkMachine(Identifier id);
MachineDraft maxParallelism(long amount);
MachineDraft parallelizable(boolean enabled);
MachineDraft allowModifier(Identifier id);
MachineDraft allowMultithreading();
MachineDraft allowMultithreading(boolean enabled);
MachineDraft maxParallelAmount(int amount);
MachineDraft smartInterface(SmartInterfaceSpec type);
MachineDraft shareSmartInterfaces();
MachineDraft shareSmartInterfaces(boolean enabled);
MachineDraft smartInterfaceModifier(SmartModifierSpec modifier);
MachineDraft runningSound(Identifier id);
MachineDraft finishSound(Identifier id);
MachineDraft failureAction(RecipeFailureMode mode);
MachineDraft requestProcess(Identifier id, RequestHandler handler);
MachineDraft requestFailed(Identifier id, FailureHandler handler);
MachineSpec build();
```

| 配置 | 语义与约束 |
| --- | --- |
| `displayNameKey` | 本地化键；不设置时使用 `machine.<namespace>.<path>`。 |
| `recipePool` | 有序、非空、无重复的配方池列表；不设置时仅使用机器 ID。每条配方仍只属于一个池。 |
| `expandableStructure` | 允许稍后注册多阶段结构，例如 Java 注册机器、KubeJS 注册结构。无参等价于传 `true`，默认 `false`。启动时已提供多阶段结构的机器会自动启用扩展，显式传 `false` 不会关闭自动识别。 |
| `controller` / `appearance` / `factory` | 每次传入新选项构建器并自动构建，重复调用会替换相应规格。 |
| `recipeBehavior` / `tickBehavior` | 选择当前行为模式；后一次模式配置可替换前一次。顶层 `preServerTick` / `postServerTick` 只适用于配方模式；若同时配置了 `RecipeHooks` 内的同名钩子，以顶层配置为准。|
| `maxParallelism` / `maxParallelAmount` | 均须正数；前者在最终声明构建时校验，后者在设置时校验。 |
| `parallelizable` | 配方并行能力，与工厂的多个工作线程不是同一概念。 |
| `allowMultithreading` / `factory` | 声明多线程调度能力与工厂线程规格；不是要求附属 Mod 自己开启 Java 线程。 |
| `allowModifier` | 允许结构替换和升级总线使用指定修饰符 ID；默认集合为空。 |
| `smartInterface` | 类型名重复抛 `IllegalArgumentException`。 |
| `shareSmartInterfaces` | 允许多个相同机器控制器绑定并共享同一智能接口方块的值，不是工厂线程共享开关。 |
| `requestProcess` / `requestFailed` | 相应映射中的请求 ID 重复会抛 `IllegalArgumentException`，不会“最后一次覆盖”。 |
| `runningSound` / `finishSound` | 可选声音资源 ID。 |

默认：普通机器 `NORMAL`；并行上限 `1L`、并行数量 `1`；并行、修饰符、多线程、接口共享均关闭；网络关闭；默认配方行为；失败模式 `STILL`；声音未设置。`HOST` 必须声明至少一个接受模块，其他角色不能声明接受模块，否则构建抛 `IllegalStateException`。不要在线程间共享草稿。

例如，附属只注册机器，把多阶段结构留给 `MMCREvents.server` 脚本：

```java
// RegisterMachineDefinitionsEvent event
var id = Identifier.parse("example:distillation_tower");
event.registerMachine(id, machine -> machine.expandableStructure());
```

脚本用 `event.createStructure("example:distillation_tower")` 创建同名结构，再调用 `mainStructure(...)` 和 `expandStructure(...)`，不需要 Java 提供占位结构。若启动时既没有声明扩展能力，也没有可供自动识别的多阶段结构，运行时加载多个阶段会抛出 `IllegalArgumentException`。对照[完全由 Java 注册的蒸馏塔](../JavaAPI/distillation-tower)。

顶层 pre/post 钩子已存在时配置 tick 模式会失败；当前为 tick 模式时添加顶层 pre/post 钩子也会失败。不能把这一限制扩写为“两个模式的配置方法在任何调用顺序下都互相抛错”。

源码：[公共签名](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/8f64dbebc/src/main/java/cn/howxu/mmcr/publicapi/machine/MachineDraft.java)、[底层构建和默认值](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/8f64dbebc/src/main/java/cn/howxu/mmcr/api/machine/definition/MachineBuilder.java)。

### `MachineSpec`

由 `build()` 返回，或从 `definitions()` 读取。声明集合只读；行为字段以钩子存在性视图表示。

```java
Identifier id();
List<Identifier> recipePoolIds();
Identifier recipePoolId();
String displayNameKey();
boolean expandableStructure();
ControllerOptions.View controller();
AppearanceOptions.View appearance();
FactoryOptions.View factory();
MachineKind role();
Set<Identifier> acceptedModuleIds();
NetworkSettings networkInterface();
long maxParallelism();
int maxParallelAmount();
boolean parallelizable();
Set<Identifier> allowedModifierIds();
boolean allowMultithreading();
boolean shareSmartInterfaces();
RecipeFailureMode failureAction();
Map<String, SmartInterfaceSpec> smartInterfaceTypes();
List<SmartModifierSpec> smartInterfaceModifiers();
@Nullable Identifier runningSoundId();
@Nullable Identifier finishSoundId();
Optional<RecipeHooksView> recipeHooks();
Optional<TickHooksView> tickHooks();
Set<Identifier> requestProcessorIds();
Set<Identifier> requestFailureIds();
Map<Identifier, RequestHandler> requestProcessors();
Map<Identifier, FailureHandler> requestFailures();

// MachineSpec.RecipeHooksView
boolean hasIdleStart();
boolean hasIdleEnd();
boolean hasBeforeStart();
boolean hasRecipeTick();
boolean hasBeforeFinish();
boolean hasPreServerTick();
boolean hasPostServerTick();

// MachineSpec.TickHooksView
boolean hasServerTick();
```

`recipePoolId()` 返回有序池列表的第一个 ID。`recipeHooks()` 与 `tickHooks()` 区分实际行为模式；存在性标志反映是否真正配置了回调，显式空回调也算已配置。结构通过 `StructureSpec` 单独声明。`expandableStructure()` 只返回草稿上显式设置的标志，不能用它判断最终结构是否有多个阶段。

### `MachineKind`

```java
public enum MachineKind { NORMAL, HOST, MODULE }
```

`NORMAL` 为普通机器，`HOST` 为模块宿主，`MODULE` 为模块机器。模块配方可通过 `requiredHost(...)` 限定宿主。

### `ControllerOptions`

```java
ControllerOptions id(Identifier id);
ControllerOptions textures(Identifier front, Identifier otherFaces);
ControllerOptions textures(Identifier front, Identifier side, Identifier top, Identifier bottom);
ControllerOptions frontTexture(Identifier id);
ControllerOptions sideTexture(Identifier id);
ControllerOptions topTexture(Identifier id);
ControllerOptions bottomTexture(Identifier id);
ControllerOptions allowVerticalFacing();
ControllerOptions allowVerticalFacing(boolean enabled);
ControllerOptions fullyRotationallySymmetric();
ControllerOptions fullyRotationallySymmetric(boolean enabled);
ControllerOptions requireVerticalFacing();
ControllerOptions requireVerticalFacing(boolean enabled);
ControllerOptions tooltip(String... translationKeys);
ControllerOptions.View build();

// ControllerOptions.View
@Nullable Identifier id();
@Nullable Identifier frontTexture();
@Nullable Identifier sideTexture();
@Nullable Identifier topTexture();
@Nullable Identifier bottomTexture();
boolean allowVerticalFacing();
boolean fullyRotationallySymmetric();
boolean requireVerticalFacing();
List<String> tooltip();
```

双参数 `textures` 将其余面设置为同一纹理；四参数分别设置前、侧、顶、底。方向开关默认关闭，无参版本等于传 `true`；`requireVerticalFacing(true)` 同时启用 allowVerticalFacing。tooltip 参数是翻译键，重复调用追加有效的非空白键。未设置 ID/纹理时视图可返回 `null`；显式设置时参数不得 null。最终控制器资源由机器注册实现解析。

### `AppearanceOptions`

```java
AppearanceOptions appearance(Identifier id);
AppearanceOptions machineBasicBlock(Identifier id);
AppearanceOptions controllerBaseTexture(Identifier id);
AppearanceOptions formedPortBaseTexture(Identifier id);
AppearanceOptions controllerIdleOverlayTexture(Identifier id);
AppearanceOptions controllerActiveOverlayTexture(Identifier id);
AppearanceOptions.View build();

// AppearanceOptions.View：以下五项都可为 null
@Nullable Identifier machineBasicBlock();
@Nullable Identifier controllerBaseTexture();
@Nullable Identifier formedPortBaseTexture();
@Nullable Identifier controllerIdleOverlayTexture();
@Nullable Identifier controllerActiveOverlayTexture();
```

`appearance` 是 `machineBasicBlock` 的别名。基础方块、控制器底纹、成型端口底纹、空闲/运行覆盖纹理均可选，ID 参数统一使用 `Identifier`，不再保留 `appearance(String)` / `machineBasicBlock(String)`；例如 `a.machineBasicBlock(Identifier.parse("minecraft:iron_block"))`。资源 ID 合法不等于对应资源存在。

源码：[AppearanceOptions](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/5912f92f611da4a94d85f26644a3f9b99e534d27/src/main/java/cn/howxu/mmcr/publicapi/machine/AppearanceOptions.java)。

### `FactoryOptions`

```java
FactoryOptions hasFactory(boolean enabled);
FactoryOptions threadLimit(int limit);
FactoryOptions thread(String name, Identifier... recipeIds);
FactoryOptions.View build();

// FactoryOptions.View
boolean hasFactory();
int threadLimit();
List<FactoryOptions.ThreadView> threads();

// FactoryOptions.ThreadView
String name();
List<Identifier> recipeIds();
```

线程上限默认 1、须为正数；线程名不能为空白。非空线程声明会启用工厂。`recipeIds` 声明线程的配方集合，不应当描述为只影响显示的标签。工厂多个工作线程处理独立配方，配方并行则是同一执行的多份处理。

## 4. 结构与 Patterns

`cn.howxu.mmcr.publicapi.structure`。

### `StructureDraft` 与 `StructureSpec`

```java
// StructureDraft
StructureDraft stateSensitive();
StructureDraft stateInsensitive();
StructureDraft fullStructure(Consumer<StructureStageDraft> configure);
StructureDraft expandStructure(Consumer<StructureStageDraft> configure);
StructureDraft extension(Consumer<StructureStageDraft> configure);
StructureDraft singlePattern(Consumer<PatternDraft> configure);
StructureSpec build(Identifier machineId);

// StructureSpec
Identifier machineId();
List<StructureStageSpec> stages();
boolean stateSensitive();
```

默认状态不敏感。必须且只能有一个 `FULL` 阶段；`expandStructure` 要求先配置完整结构，且当前首阶段为 `FULL`。`singlePattern` 是 `fullStructure(stage -> stage.pattern(...))` 的便捷入口；不会向既有完整阶段合并第二个模式。`build(machineId)` 将自动控制器条件绑定到目标机器。

### `StructureStageDraft` 与 `StructureStageSpec`

```java
// StructureStageDraft
StructureStageDraft full();
StructureStageDraft expansion();
StructureStageDraft extension();
StructureStageDraft pattern(Consumer<PatternDraft> configure);
StructureStageDraft ports(Consumer<PortLimits.Builder> configure);
StructureStageDraft portTiers(Consumer<PortTierLimits.Builder> configure);
StructureStageDraft requirements(Consumer<StructureConstraints.Builder> configure);
StructureStageDraft modifier(char symbol, Identifier modifierId, BlockCondition replacement);
StructureStageSpec build();

// StructureStageSpec
enum Kind { FULL, EXPANSION, EXTENSION }
Kind kind();
PatternSpec pattern();
PortLimits portRequirements();
PortTierLimits portTiers();
StructureConstraints requirements();
```

独立的 `Structures.stage()` 默认完整阶段；结构草稿的三个阶段入口预设对应 kind。每阶段必须设置模式。端口数量、最低等级和字符替换是不同约束，不能相互替代。

### `PatternDraft` 与 `PatternSpec`

```java
// PatternDraft
PatternDraft layer(String... rows);
PatternDraft pattern(String... rows);
PatternDraft where(char symbol, BlockCondition condition);
PatternDraft controller(char symbol);
PatternSpec build();

// PatternSpec
List<List<String>> layers();
Map<Character, BlockCondition> predicates();
char controllerSymbol();
int width();
int height();
int depth();
```

`pattern(rows)` 与 `layer(rows)` 相同：每次调用增加一个 z 层，参数顺序对应该层从下到上的 y 行，字符串字符位置对应 x 列。所有层必须同宽、同高，行不能空。空格表示**不校验该单元格**，不是“必须为空气”；不可对空格调用 `where` 或 `controller`。

`controller(symbol)` 只能设置一次，该字符在全模式中必须恰好出现一次；没有显式绑定时自动使用目标机器控制器条件。其他非空格字符必须绑定。`where` 对同一字符再次调用会**替换**之前绑定，并非抛出重复错误。

示例：

```java
static void structures(RegisterMachineStructuresEvent event) {
    event.registerStructure(MACHINE, structure -> structure
            .fullStructure(stage -> stage
                    .pattern(pattern -> pattern
                            .layer("XXX", "XCX", "XIX")
                            .where('X', BlockConditions.block(Blocks.IRON_BLOCK))
                            .where('I', BlockConditions.itemInput())
                            .controller('C'))
                    .ports(ports -> ports.min("item_input_bus", 1))
                    .portTiers(tiers -> tiers.minItemInput(PortTierLimits.ItemTier.NORMAL))));
}
```

以上三行分别位于 y=0、1、2，仅声明一个 z 层。事件会自动 `build(MACHINE)`，回调里不需要自行调用 `build()`。裸 `Structures.pattern().build()` 尚未由结构绑定机器时，不应将自动控制器条件当成一个已注册的控制器方块 ID。

源码：[PatternDraft](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/f234477b/src/main/java/cn/howxu/mmcr/publicapi/structure/PatternDraft.java)、[模式校验](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/f234477b/src/main/java/cn/howxu/mmcr/api/machine/definition/PatternBuilder.java)。

### `BlockConditions` 与 `BlockCondition`

`BlockConditions` 工厂全部为静态方法：

```java
public static BlockCondition block(Block block);
public static BlockCondition block(Identifier id);
public static BlockCondition state(String state);
public static BlockCondition state(Identifier id);
public static BlockCondition blockState(BlockState state);
public static BlockCondition deferredBlock(Supplier<? extends Block> supplier);
public static BlockCondition tag(TagKey<Block> tag);
public static BlockCondition coupler();
public static BlockCondition any(BlockCondition... conditions);
public static BlockCondition anyOf(Collection<BlockCondition> conditions);
public static BlockCondition itemInput();
public static BlockCondition itemOutput();
public static BlockCondition fluidInput();
public static BlockCondition fluidOutput();
public static BlockCondition energyInput();
public static BlockCondition energyOutput();
public static BlockCondition chemicalInput();
public static BlockCondition chemicalOutput();
public static BlockCondition radioactiveChemicalInput();
public static BlockCondition radioactiveChemicalOutput();
public static BlockCondition heatInput();
public static BlockCondition heatOutput();
public static BlockCondition itemPorts();
public static BlockCondition fluidPorts();
public static BlockCondition energyPorts();
public static BlockCondition chemicalPorts();
public static BlockCondition radioactiveChemicalPorts();
public static BlockCondition heatPorts();
public static BlockCondition upgradeBus();
public static BlockCondition ports();
public static BlockCondition ports(Identifier... ids);
public static BlockCondition port(Identifier id);
public static BlockCondition parallelControllers();
public static BlockCondition factoryController();
public static BlockCondition smartInterface();
public static BlockCondition dataStorage();
public static BlockCondition networkInterface();
```

```java
// BlockCondition（只读描述，不是用户自定义 Predicate SPI）
boolean isMachineCoupler();
boolean isAny();
boolean isAir();
boolean isNetworkInterface();
Optional<Block> block();
Optional<BlockState> blockState();
Optional<Supplier<? extends Block>> blockSupplier();
Optional<TagKey<Block>> tag();
List<BlockCondition> alternatives();
```

`block` 匹配方块，`blockState` 精确描述状态；`state(String)` 可写 `minecraft:oak_log[axis=y]`。未知属性或非法属性值会被校验。`deferredBlock` 延迟取得方块；`tag` 匹配标签；`any`/`anyOf` 是条件并集，**不是无参通配符**。视图上的 `isAny`/`isAir` 是描述方法，并不意味着公共工厂存在 `air()`。

启动期引用其他 Mod 的方块时，优先使用 `block(Identifier)` 或 `state(String/Identifier)`，不要提前取得方块对象。`block`、`port`、带参数的 `ports` 不再接受字符串 ID；`state(String)` 仍保留，用于 `minecraft:oak_log[axis=y]` 这类状态表达式。`state(...)` 创建声明时只校验资源 ID 和括号形式；方块是否存在、属性名和属性值是否有效，延迟到读取 `blockState()` 或转换为运行时谓词时校验。未知方块会报错，不会静默退回空气。此行为属于 Java 公共声明层，不代表 KubeJS 的 `api.state(...)` 也延迟查询注册表。

端口族工厂按已注册的族 ID、方向和匹配的能力绑定收集可用于结构的方块。`ports()` 无参收集所有具有有效族声明、可用于结构的已注册端口，也包含扩展族；带参数版本只匹配指定端口。`parallelControllers`、`factoryController`、`smartInterface`、`dataStorage`、`networkInterface` 对应各自内置方块。Mekanism 族快捷条件是否有可用方块取决于联动加载，公共签名不依赖 Mekanism 类。

源码：[BlockConditions](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/6f9d7070dcbddbd7556da6f0b8c56ff9a1814187/src/main/java/cn/howxu/mmcr/publicapi/structure/BlockConditions.java)、[端口族匹配实现](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/6f9d7070dcbddbd7556da6f0b8c56ff9a1814187/src/main/java/cn/howxu/mmcr/api/machine/definition/InterfacePredicates.java)。

### `PortLimits`

```java
static PortLimits none();
static PortLimits.Builder builder();
Map<String, PortLimits.CountRangeView> requirements();

// PortLimits.CountRangeView
int min();
OptionalInt max();

// PortLimits.Builder
Builder min(String portId, int min);
Builder range(String portId, int min, int max);
PortLimits build();
```

按端口 ID 限定数量。`min` 只设下限，`range` 同时设上下限；数量不得负、上限不得低于下限。无要求时用 `none()`。这不限制每个端口的容量，容量最低要求见 `PortTierLimits`。

`portId` 使用端口族统计别名或具体端口种类 ID，按字符串精确匹配，区分大小写、不去除空格、不添加 `mmcr:` 命名空间。完整的内置族别名为：

| 端口族 | 输入别名 | 输出别名 |
| --- | --- | --- |
| 物品 | `item_input_bus` | `item_output_bus` |
| 流体 | `fluid_input_hatch` | `fluid_output_hatch` |
| 能量 | `energy_input_hatch` | `energy_output_hatch` |
| Mekanism 普通化学品 | `chemical_input_hatch` | `chemical_output_hatch` |
| Mekanism 放射性化学品 | `radioactive_chemical_input_hatch` | `radioactive_chemical_output_hatch` |
| Mekanism 热量 | `heat_input_hatch` | `heat_output_hatch` |

别名统计同族、同方向的全部等级及具有相应族声明的扩展 / 复合 / 联动端口，具体 ID 只统计该型号。完整型号列表与规则见 [KubeJS API：端口等级与端口需求](./KubeJS#port-requirements)，Java 与 KubeJS 使用同一套统计键。普通物品、流体、能量的 `normal` 型号 ID 没有 `_normal` 后缀，且与族别名重名，因此不能用这些键单独计数 `normal` 型号。

构建器拒绝空白键，但不会验证其他键是否已注册；未知键的实际计数为 0。`min(id, 0)` 不限制数量，要禁止该类端口应使用 `range(id, 0, 0)`；`range(id, n, n)` 要求恰好 `n` 个。同一个键重复声明时后一次覆盖前一次。

### `PortTierLimits`

```java
enum PortCategory { ITEM, FLUID, ENERGY, CHEMICAL, RADIOACTIVE_CHEMICAL, HEAT, CUSTOM }
enum ItemTier {
    TINY, SMALL, NORMAL, REINFORCED, BIG, HUGE, LUDICROUS;
    public String id();
}
enum FluidTier {
    TINY, SMALL, NORMAL, REINFORCED, BIG, HUGE, LUDICROUS, VACUUM;
    public String id();
}
enum EnergyTier {
    TINY, SMALL, NORMAL, REINFORCED, BIG, HUGE, LUDICROUS, ULTIMATE;
    public String id();
}
enum ChemicalTier {
    BASIC, ADVANCED, ELITE, ULTIMATE;
    public String id();
}

static PortTierLimits parse(String expression);
static PortTierLimits none();
static Builder builder();
static PortTierLimits combine(PortTierLimits... declarations);
static PortTierLimits item(String id);
static PortTierLimits item(ItemTier tier);
static PortTierLimits item(ItemTier tier, IoDirection io);
static PortTierLimits fluid(String id);
static PortTierLimits fluid(FluidTier tier);
static PortTierLimits fluid(FluidTier tier, IoDirection io);
static PortTierLimits energy(String id);
static PortTierLimits energy(EnergyTier tier);
static PortTierLimits energy(EnergyTier tier, IoDirection io);
static PortTierLimits itemInput(String id);
static PortTierLimits itemInput(ItemTier tier);
static PortTierLimits itemOutput(String id);
static PortTierLimits itemOutput(ItemTier tier);
static PortTierLimits fluidInput(String id);
static PortTierLimits fluidInput(FluidTier tier);
static PortTierLimits fluidOutput(String id);
static PortTierLimits fluidOutput(FluidTier tier);
static PortTierLimits energyInput(String id);
static PortTierLimits energyInput(EnergyTier tier);
static PortTierLimits energyOutput(String id);
static PortTierLimits energyOutput(EnergyTier tier);
static PortTierLimits chemical(String id);
static PortTierLimits chemical(ChemicalTier tier);
static PortTierLimits chemical(ChemicalTier tier, IoDirection io);
static PortTierLimits chemicalInput(String id);
static PortTierLimits chemicalInput(ChemicalTier tier);
static PortTierLimits chemicalOutput(String id);
static PortTierLimits chemicalOutput(ChemicalTier tier);
static PortTierLimits radioactiveChemical();
static PortTierLimits radioactiveChemical(IoDirection io);
static PortTierLimits radioactiveChemicalInput();
static PortTierLimits radioactiveChemicalOutput();
static PortTierLimits heat();
static PortTierLimits heat(IoDirection io);
static PortTierLimits heatInput();
static PortTierLimits heatOutput();
List<RequirementView> requirements();

// PortTierLimits.RequirementView
PortCategory category();
String familyId();
IoDirection ioType();
int minTier();
String minTierId();

// PortTierLimits.Builder
Builder anyItemInput();
Builder anyItemOutput();
Builder anyFluidInput();
Builder anyFluidOutput();
Builder anyEnergyInput();
Builder anyEnergyOutput();
Builder anyChemicalInput();
Builder anyChemicalOutput();
Builder anyRadioactiveChemicalInput();
Builder anyRadioactiveChemicalOutput();
Builder anyHeatInput();
Builder anyHeatOutput();
Builder minItemInput(ItemTier tier);
Builder minItemOutput(ItemTier tier);
Builder minFluidInput(FluidTier tier);
Builder minFluidOutput(FluidTier tier);
Builder minEnergyInput(EnergyTier tier);
Builder minEnergyOutput(EnergyTier tier);
Builder minChemicalInput(ChemicalTier tier);
Builder minChemicalOutput(ChemicalTier tier);
PortTierLimits build();
```

**字符串等级的全部可选值**（各行从低到高排列；`...Input(String)` 与 `...Output(String)` 使用同族的列表）：

| 端口族 / 工厂 | `String id` 可选值 | 对应枚举 |
| --- | --- | --- |
| `item` / `itemInput` / `itemOutput` | `tiny`、`small`、`normal`、`reinforced`、`big`、`huge`、`ludicrous` | `ItemTier` |
| `fluid` / `fluidInput` / `fluidOutput` | `tiny`、`small`、`normal`、`reinforced`、`big`、`huge`、`ludicrous`、`vacuum` | `FluidTier` |
| `energy` / `energyInput` / `energyOutput` | `tiny`、`small`、`normal`、`reinforced`、`big`、`huge`、`ludicrous`、`ultimate` | `EnergyTier` |
| `chemical` / `chemicalInput` / `chemicalOutput` | `basic`、`advanced`、`elite`、`ultimate` | `ChemicalTier` |
| `radioactiveChemical` / `radioactiveChemicalInput` / `radioactiveChemicalOutput` | 无字符串等级重载，使用无参工厂或方向重载。 | 无等级枚举。 |
| `heat` / `heatInput` / `heatOutput` | 无字符串等级重载，使用无参工厂或方向重载。 | 无等级枚举。 |

`item(String)`、`chemicalInput(String)` 等工厂的等级名不区分大小写；`null`、空白或不属于该族的名称抛出 `IllegalArgumentException`。例如 `chemicalInput("ADVANCED")` 有效，`chemicalInput("normal")` 和 `chemicalInput(" advanced ")` 无效。`id()` 返回小写名称。这些工厂只接受等级名，不接受完整表达式；`chemical_input_hatch>=advanced` 应交给新增的 `parse(String expression)`。

#### `parse` 与扩展端口族

`parse` 和 KubeJS 的 `api.portTierRequirements(...)` 共用解析器，但每次只解析一项，返回 `PortTierLimits` 声明。原有工厂与 Builder 方法保留不变。

| 写法 | 含义 |
| --- | --- |
| `item_input_bus>=normal`、`chemical_input_hatch>=advanced` 等内置族别名 | 沿用上表的命名等级；放射性化学品与热量只写别名，不带 `>=`。 |
| `注册别名>=N` | 对不属于上述六类的扩展族，使用其已注册的统计别名和数字最低检测等级。 |
| `namespace:family@input>=N` / `namespace:family@output>=N` | 通过已注册的族 ID 与方向定位扩展族，不依赖别名；方向必须写小写 `input` 或 `output`。 |

带命名空间的写法也可定位已注册的内置族，但仍遵守该族原有规则：物品、流体、能量与普通化学品使用命名等级，放射性化学品与热量不带 `>=`。内置历史别名可在联动未加载时解析；注册别名和带命名空间的写法则必须能在当前端口注册表中找到对应族、方向。

扩展族的 `N` 是 `0` 到 `2147483647` 的十进制整数，必须采用规范写法，如 `0`、`3`，不接受 `03`、`+3`、负数或小数。检测等级数值越大越高，实际等级必须 `>= N`。解析按字符串精确匹配，不去除空格；未知族、未注册方向、歧义别名、无效等级或格式抛出 `IllegalArgumentException`。具体型号 ID 不会自动成为等级别名，只有注册声明中的族别名或带方向的族 ID 才能用于解析。

以下假设附属 Mod 已注册输入族 `example:shard`，统计别名为 `shard_in`：

```java
PortTierLimits limits = PortTierLimits.parse("example:shard@input>=3");
// 同一注册声明下，PortTierLimits.parse("shard_in>=3") 得到相同需求。
PortTierLimits.RequirementView requirement = limits.requirements().getFirst();
// category() == PortCategory.CUSTOM，familyId() 为 "example:shard"
// ioType() == IoDirection.INPUT，minTier() 为 3，minTierId() 为 "3"
```

`RequirementView.familyId()` 返回带命名空间的族 ID 字符串；`CUSTOM` 只是分类，读取或区分扩展族时应使用 `familyId()`。遍历 `PortCategory` 或对其做穷尽分支的代码需处理新增的 `CUSTOM`。

`parse` 不注册族或端口，也不会自动把需求写入某个阶段。当前 `StructureStageDraft.portTiers(...)` 仍只接受 `Consumer<PortTierLimits.Builder>`，没有直接接收 `PortTierLimits` 的重载。

#### 等级检测与阶段配置

等级只在同族内比较，不能跨族比较 ordinal。物品、流体、能量的检测等级从 0 开始；化学品 `basic`、`advanced`、`elite`、`ultimate` 的检测等级分别为 2、3、4、5，不能用 `ChemicalTier.ordinal()` 代替。`anyItem...` / `anyFluid...` / `anyEnergy...` 等价于该方向的最低 `TINY`，`anyChemical...` 等价于最低 `BASIC`。放射性化学品与热量仅检查对应族、方向的端口存在，`RequirementView` 的 `minTier()` / `minTierId()` 为 `0` / `"any"`，这不是可传入字符串工厂的等级名。

每项声明要求结构中至少有一个同族、同方向、达到最低等级的端口，不要求所有端口都达到此等级；数量约束仍由 `PortLimits` 配置。普通化学品与放射性化学品是两个独立族。`combine` 合并声明，同一个端口可满足多项兼容需求，不设置时用 `none()`。不指定方向的 `item` / `fluid` / `energy` / `chemical` / `radioactiveChemical` / `heat` 同时约束输入和输出；指定方向或使用 Input/Output 工厂只约束一侧。Mekanism 未加载时仍可构造声明，但没有对应端口可满足成型校验。

```java
stage.ports(ports -> ports.range("chemical_input_hatch", 1, 2)
                .min("heat_output_hatch", 1))
        .portTiers(tiers -> tiers.minChemicalInput(PortTierLimits.ChemicalTier.ADVANCED)
                .anyHeatOutput());
```

该片段配置阶段约束，模式中还需通过 `BlockConditions` 允许放置这些端口。源码（`6f9d7070`）：[公共等级工厂与枚举](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/6f9d7070dcbddbd7556da6f0b8c56ff9a1814187/src/main/java/cn/howxu/mmcr/publicapi/structure/PortTierLimits.java)、[共用表达式解析器](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/6f9d7070dcbddbd7556da6f0b8c56ff9a1814187/src/main/java/cn/howxu/mmcr/api/machine/definition/PortTiers.java)、[注册族解析与校验测试](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/6f9d7070dcbddbd7556da6f0b8c56ff9a1814187/src/test/java/cn/howxu/mmcr/api/machine/PortTierRequirementSpecTest.java)。

### `StructureConstraints`

```java
static StructureConstraints empty();
static Builder builder();
Map<Character, List<ModifierPlacementView>> modifierReplacements();
Map<Character, Identifier> levelSlots();

// StructureConstraints.ModifierPlacementView
Identifier modifierId();
BlockCondition replacement();

// StructureConstraints.Builder
Builder modifier(char symbol, Identifier modifierId);
Builder modifier(char symbol, Identifier modifierId, BlockCondition replacement);
Builder levelSlot(char symbol, Identifier typeId);
StructureConstraints build();
```

等级槽位把模式字符关联到等级类型。修饰符替换把字符关联到修饰符及替换方块条件；无显式条件的 `modifier(symbol, id)` 重载使用**空气方块**作为替换条件。每字符可有多个修饰符候选；同一等级槽位绑定另一个类型会抛 `IllegalArgumentException`。等级类型在结构窗口注册；修饰符 ID 则在机器定义阶段注册，并须由该机器显式允许。

## 5. 等级系统

`cn.howxu.mmcr.publicapi.structure.level`

### `Levels`、`LevelTypeSpec`、`MachineLevelSpec`

```java
// Levels
public static LevelTypeSpec type(Identifier id, Component displayName);
public static MachineLevelSpec level(Identifier id, Identifier typeId, int priority,
        BlockCondition condition, ModifierBundle modifier);

// LevelTypeSpec
Identifier id();
Component displayName();

// MachineLevelSpec
Identifier id();
Identifier typeId();
int priority();
BlockCondition statePredicate();
ItemStack representative();
ModifierBundle modifier();
```

类型是等级组，具体等级描述匹配条件、优先级和修饰符。`Levels.level(...)` 现在只有五个参数，不再接受代表物品栈；工厂创建的声明使用空展示栈，`representative()` 访问器仍保留并返回副本。等级槽位使用类型 ID，配方需求使用类型 ID 加等级 ID。

`priority` 在同一等级类型内**数值越大，等级越高**；例如 `2` 高于 `1`，`1` 高于 `0`。它与配方搜索的优先级方向相反。同类型的等级不能使用重复的 `priority` 或代表方块状态，注册校验会拒绝重复声明。配方的等级需求是最低门槛：实际等级必须属于所需类型，且 `实际 priority >= 所需 priority`，不是要求等级 ID 完全相等；也不能靠提高 `priority` 省略结构等级槽位或配方等级需求。

```java
Identifier typeId = Identifier.fromNamespaceAndPath("my_mod", "casing");
Identifier levelId = Identifier.fromNamespaceAndPath("my_mod", "steel");
event.registerLevelType(Levels.type(typeId, Component.translatable("level.my_mod.casing")));
event.registerLevel(Levels.level(levelId, typeId, 1,
        BlockConditions.state("minecraft:iron_block"),
        Modifiers.bundle()));
```

上述 `event` 为结构事件；随后在阶段配置中使用 `requirements(r -> r.levelSlot('X', typeId))`。等级不是仅仅“端口尺寸”的另一名称。

## 6. 配方声明

`cn.howxu.mmcr.publicapi.recipe`

### `RecipeDraft`

```java
RecipeDraft recipePool(Identifier id);
RecipeDraft duration(int ticks);
RecipeDraft priority(int priority);
RecipeDraft maxThreads(int threads);
RecipeDraft cancelIfPerTickFails(boolean value);
RecipeDraft parallelized(boolean value);
RecipeDraft allowPartialOutputs(boolean value);
RecipeDraft inputItem(Item item, int count);
RecipeDraft inputItem(Ingredient item, int count);
RecipeDraft inputItem(TagKey<Item> tag, int count);
RecipeDraft inputItemTag(TagKey<Item> tag, int count);
RecipeDraft inputItem(Ingredient item, int count, ComponentConstraints components);
RecipeDraft inputItem(Ingredient item, int count, ComponentConstraints components, float consumeChance);
RecipeDraft inputFluid(Fluid fluid, int amount);
RecipeDraft inputFluid(Fluid fluid, int amount, float consumeChance);
RecipeDraft outputFluid(Fluid fluid, int amount);
RecipeDraft inputEnergy(long fePerTick);
RecipeDraft outputEnergy(long fePerTick);
RecipeDraft iFEt(long fePerTick);
RecipeDraft oFEt(long fePerTick);
RecipeDraft lightningInput(LightningTier tier, long amount);
RecipeDraft lightningOutput(LightningTier tier, long amount);
RecipeDraft lightningOutput(LightningTier tier, long amount, float chance);
RecipeDraft outputItem(Item item, int count);
RecipeDraft outputItem(ItemStack stack);
RecipeDraft outputItem(ItemStack stack, ComponentConstraints components);
RecipeDraft outputChance(ItemStack stack, float chance);
RecipeDraft outputChance(ItemStack stack, float chance, ComponentConstraints components);
RecipeDraft levelRequirement(Identifier typeId, Identifier levelId);
RecipeDraft stageRequirement(int minStage);
default RecipeDraft dimensionRequirement(Identifier id);
default RecipeDraft dimensionRequirement(ResourceKey<Level> key);
default RecipeDraft dimensionRequirement(Consumer<DimensionRequirementSpec.Builder> configure);
default RecipeDraft biomeRequirement(Identifier id);
default RecipeDraft biomeRequirement(ResourceKey<Biome> key);
default RecipeDraft biomeRequirement(TagKey<Biome> tag);
default RecipeDraft biomeRequirement(Consumer<BiomeRequirementSpec.Builder> configure);
default RecipeDraft positionRequirement(String x, String y, String z);
default RecipeDraft positionRequirement(Consumer<PositionRequirementSpec.Builder> configure);
default RecipeDraft weatherRequirement(WeatherType... values);
default RecipeDraft weatherRequirement(Consumer<WeatherRequirementSpec.Builder> configure);
default RecipeDraft timeRequirement(String... intervals);
RecipeDraft requiredHost(Identifier id);
RecipeDraft modifier(Identifier id);
RecipeDraft requirement(RequirementSpec value);
RecipeDraft smartInterface(SmartInterfaceRequirementSpec value);
RecipeDraft custom(CustomIoSpec value);
RecipeDraft inputChemical(Identifier id, long amount);
RecipeDraft inputChemical(Identifier id, long amount, float consumeChance);
RecipeDraft inputChemicalTag(Identifier id, long amount);
RecipeDraft inputChemicalTag(Identifier id, long amount, float consumeChance);
RecipeDraft outputChemical(Identifier id, long amount);
RecipeDraft outputChemical(Identifier id, long amount, float chance);
RecipeDraft inputHeatTemperature(double temperature);
RecipeDraft outputHeat(double heat);
RecipeSpec build();
```

默认时长 1 tick、优先级 0，三个布尔开关默认 `false`。时长必须为正数，优先级不得为负。**配方池无默认值**，未设池时 `build()` 抛 `IllegalStateException`。输入输出与 requirement 为追加声明，不会因再次调用覆盖整个列表。

从 `84c9a16f6` 起，[`RecipeDraft.maxThreads(int)`](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/84c9a16f6f928a9e3617d90a1a868e0740a6d5e4/src/main/java/cn/howxu/mmcr/publicapi/recipe/RecipeDraft.java) 只为兼容旧代码保留：[构建器](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/84c9a16f6f928a9e3617d90a1a868e0740a6d5e4/src/main/java/cn/howxu/mmcr/api/recipe/MachineRecipeBuilder.java)忽略参数并返回自身。省略调用、传 `4` 或传 `0`，构建后的 `RecipeSpec.maxThreads()` 都是 `1`。

从 `cff82b0d5` 起，数据包配方也忽略 `max_threads`，同一配方 ID 的工厂线程配额为 1。底层集成直接构造的 `MachineRecipe` 仍可有自己的配额，存储和网络同步会保留它。见[数据包与存储使用的两种 codec](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/cff82b0d548a2622346e810af17554f78c8bf922/src/main/java/cn/howxu/mmcr/api/recipe/MachineRecipe.java)。

`priority(int)` 控制配方搜索顺序，**数值越小，越先尝试**：`0` 先于 `1`，`1` 先于 `2`。同优先级时先尝试输入需求条目数较多的配方，再按配方 ID 升序排列。优先级只决定候选顺序，配方仍须满足等级、输入、输出空间等执行条件，不保证优先级最高的候选一定能运行。

源码：[候选排序与最低等级检查](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/80fd9220075a26a4bb77386a31b83fccc9ec7c3f/src/main/java/cn/howxu/mmcr/api/recipe/RecipeSearchTask.java)。

物品数量/流体数量使用 `int`，能量是 `long` **FE/t**；化学品是 `long`。`iFEt`/`oFEt` 是能量输入/输出别名。`consumeChance` 是输入消耗概率，0 表示仍须匹配但不消耗；输出 `chance` 是产出概率，二者不能混淆。普通概率参数需有限且位于 `[0,1]`；闪电输出使用下节说明的概率归一化规则。

从 `6958be1c3` 起，`RecipeDraft.inputItem(ingredient, count, components)` 和 `IoValues.itemInput(ingredient, count, components)` 省略的是消耗概率，组件条件仍须匹配。匹配后按指定数量消耗，等价于末尾传 `1F`。若只要求物品存在而不消耗，仍要显式传 `0F`。见[公共 API 示例与断言](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/6958be1c356961684faa22057ce16a40cd6b4245/src/test/java/cn/howxu/mmcr/publicapi/PublicRecipeBuilderTest.java)。

`requiredHost` 约束模块配方可接受的宿主，`modifier` 引用已注册修饰符 ID，将其配方修正加入该配方，不要求机器通过 `allowModifier` 允许它，`stageRequirement` 约束最低结构阶段。完成时默认整批交付。开启 `allowPartialOutputs(true)` 后，只能跳过没有匹配接收端的产物。例如配方产出物品和水：没有接收水的端口时可以只交付物品；有匹配的水罐但剩余空间不足时，整批等待，不会先发物品或只灌入一部分水。见[完成批次交付测试](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/3eb7ead4870c5583e988003b4297fce8684427e4/src/test/java/cn/howxu/mmcr/internal/runtime/FinishBatchDeliveryTest.java)。

```java
static void recipes(RegisterMachineRecipesEvent event) {
    event.registerRecipe(Identifier.fromNamespaceAndPath("my_mod", "iron_block"), recipe -> recipe
            .recipePool(Identifier.fromNamespaceAndPath("my_mod", "shared_pool"))
            .duration(100)
            .inputItem(Items.IRON_INGOT, 9)
            .inputEnergy(40L)
            .outputItem(Items.IRON_BLOCK, 1));
}
```

源码：[RecipeDraft](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/fbb3198c/src/main/java/cn/howxu/mmcr/publicapi/recipe/RecipeDraft.java)、[校验及默认值](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/fbb3198c/src/main/java/cn/howxu/mmcr/api/recipe/MachineRecipeBuilder.java)。

### `LightningTier` 与闪电配方 IO {#lightning-tier}

完整类名：`cn.howxu.mmcr.publicapi.recipe.LightningTier`。

```java
public enum LightningTier {
    HIGH_VOLTAGE,
    EXTREME_HIGH_VOLTAGE
}
```

`RecipeDraft.lightningInput(tier, amount)` 追加一次性输入；`lightningOutput(tier, amount)` 追加必定产出的输出，三参数版本显式设置产出概率。这三个方法均返回当前草稿；没有输入概率重载，也没有公共 `lightningOutputChance` 别名。

`tier` 为 `null` 时抛 `NullPointerException`；`amount <= 0` 时抛 `IllegalArgumentException`，正数超过 `2147483647` 时饱和到该上限。输出概率夹到 `[0,1]`，`NaN` 归为 `1`。数量是每份并行配方的一次性总量；输入在启动时扣除，输出在完成时产生，实际数量随并行份数缩放。高压与超高压分别匹配，不会自动互相转换；同资源、同方向的多条需求合计也受上述数量上限限制。

运行时需要同时加载 AE2（`ae2`）和闪电科技（`ae2lt`）；当前元数据声明的最低版本分别为 `26.1.10-beta` 和 `1.0.1alpha`。闪电通过 MMCR 的 ME 输入、备货、输出、异步输出及样板接口接入，不通过普通能量仓或相邻方块自动传输。缺少任一依赖时闪电需求会阻塞；只依赖公共 API jar 不会提供执行能力。

`allowPartialOutputs` 不能让容量不足的闪电输出端口只接收一部分；有匹配端口时须能接收本批的全部闪电。一次性输入扣除成功后，后续输出阻塞不会重新扣除已支付的输入。对应资源 ID、JSON 与 schema 写法见 [KubeJS 闪电配方 IO](KubeJS#lightning-schema)。

以下导入放在文件顶部，方法放在已有注册类的类体中；从已订阅 `NeoForge.EVENT_BUS` 的 `RegisterMachineRecipesEvent` 监听器调用 `lightningRecipes(event)`，仅添加方法不会自动注册配方。`my_mod:lightning_pool` 必须已由机器定义声明。每份配方消耗 100 单位高压闪电，完成时有 25% 概率产出 10 单位超高压闪电；它并不定义两种资源之间的通用换算率。

```java
import cn.howxu.mmcr.publicapi.event.RegisterMachineRecipesEvent;
import cn.howxu.mmcr.publicapi.recipe.LightningTier;
import net.minecraft.resources.Identifier;

static void lightningRecipes(RegisterMachineRecipesEvent event) {
    event.registerRecipe(Identifier.fromNamespaceAndPath("my_mod", "lightning_recipe"), recipe -> recipe
            .recipePool(Identifier.fromNamespaceAndPath("my_mod", "lightning_pool"))
            .duration(100)
            .lightningInput(LightningTier.HIGH_VOLTAGE, 100L)
            .lightningOutput(LightningTier.EXTREME_HIGH_VOLTAGE, 10L, 0.25F));
}
```

附属 Mod 使用上述公共枚举；不要导入 KubeJS 底层使用的 `cn.howxu.mmcr.api.compat.ae2lt.LightningTier`，也不要依赖原生 `LightningKey`。公共枚举不提供底层枚举的 `fromId` / `requirementId` 方法。

源码：[公共枚举](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/fbb3198c/src/main/java/cn/howxu/mmcr/publicapi/recipe/LightningTier.java)、[公共门面](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/fbb3198c/src/main/java/cn/howxu/mmcr/internal/api/facade/recipe/RecipeDraftFacade.java)。

### `RecipeSpec`

```java
Identifier id();
Identifier recipePoolId();
int tickTime();
int priority();
int maxThreads();
boolean cancelRecipeOnPerTickFailure();
boolean parallelized();
boolean allowPartialOutputs();
List<ItemInputSpec> itemInputs();
List<FluidInputSpec> fluidInputs();
List<EnergyRateSpec> energyInputs();
List<ItemOutputSpec> itemOutputs();
List<FluidOutputSpec> fluidOutputs();
List<EnergyRateSpec> energyOutputs();
List<RequirementSpec> requirements();
List<CustomIoSpec> customOutputs();
List<Identifier> modifierIds();
Set<HostConstraint> requiredHosts();
Set<Identifier> requiredHostIds();
```

这是构建后的声明，`priority()` 返回配方搜索优先级，数值越小越先尝试，与 `RecipeDraft.priority(int)` 的规则相同。IO 列表是相应种类的投影视图；`requirements()` 保留需求声明，`customOutputs()` 保留注册输出类型的自定义产出。运行修饰后的需求/输出应查询运行时 `RecipeView`，不能直接把 `RecipeSpec` 当执行配方使用。

### `IoDirection`、IO 值类型与 `IoValues`

```java
public enum IoDirection { INPUT, OUTPUT }

// ItemInputSpec
Ingredient ingredient();
int count();
ComponentConstraints components();
float consumeChance();
// ItemOutputSpec
ItemStack stack();
float chance();
ComponentConstraints components();
// FluidInputSpec
FluidIngredient ingredient();
int amount();
float consumeChance();
// FluidOutputSpec
FluidStack stack();
float chance();
// EnergyRateSpec
long fePerTick();
// HostConstraint
Identifier id();
// CustomIoSpec
Identifier typeId();
IoDirection io();
default IoDirection ioType(); // 返回 io()
JsonElement payload();
```

这些均是工厂生成的声明视图。物品/流体堆栈及 JSON 载荷 getter 返回副本。`FluidIngredient`、`FluidStack` 来自 NeoForge。

`IoValues` 静态工厂：

```java
public static ItemInputSpec itemInput(Item item, int count);
public static ItemInputSpec itemInput(Ingredient item, int count);
public static ItemInputSpec itemInput(Ingredient item, int count, ComponentConstraints components);
public static ItemInputSpec itemInput(Ingredient item, int count, ComponentConstraints components, float consumeChance);
public static ItemOutputSpec itemOutput(Item item, int count);
public static ItemOutputSpec itemOutput(ItemStack stack);
public static ItemOutputSpec itemOutput(ItemStack stack, float chance);
public static ItemOutputSpec itemOutput(ItemStack stack, ComponentConstraints components);
public static ItemOutputSpec itemOutput(ItemStack stack, float chance, ComponentConstraints components);
public static FluidInputSpec fluidInput(Fluid fluid, int amount);
public static FluidInputSpec fluidInput(FluidIngredient fluid, int amount);
public static FluidInputSpec fluidInput(FluidIngredient fluid, int amount, float consumeChance);
public static FluidOutputSpec fluidOutput(Fluid fluid, int amount);
public static FluidOutputSpec fluidOutput(FluidStack stack);
public static FluidOutputSpec fluidOutput(FluidStack stack, float chance);
public static EnergyRateSpec energyRate(long fePerTick);
public static HostConstraint requiredHost(Identifier id);
public static CustomIoSpec customIo(Identifier typeId, IoDirection io, JsonElement payload);
```

无概率重载默认 1；无组件重载使用空条件集。`customIo` 要求已注册类型及该类型 Codec 可解析的对象载荷；只是拼一个任意 JSON 并不会创造可执行能力。建议在构建、解码或同步配方前完成扩展类型注册，并保证客户端与服务端注册一致；需求/输出扩展注册本身没有注册窗口关闭检查。

### `MekanismIo`

```java
public static JsonObject chemicalInputPayload(Identifier id, long amount);
public static JsonObject chemicalInputPayload(Identifier id, long amount, float consumeChance);
public static JsonObject chemicalTagInputPayload(Identifier id, long amount);
public static JsonObject chemicalTagInputPayload(Identifier id, long amount, float consumeChance);
public static JsonObject chemicalOutputPayload(Identifier id, long amount);
public static JsonObject chemicalOutputPayload(Identifier id, long amount, float chance);
public static JsonObject heatInputPayload(double value);
public static JsonObject heatOutputPayload(double value);
```

`MekanismIo.chemicalOutputPayload(id, amount)` 只构造 JSON 载荷，`RecipeDraft.outputChemical(id, amount)` 直接向配方追加化学品输出。两者省略 `chance` 都等价于传 `1F`；要让 200 单位氢气有 25% 概率产出，写 `draft.outputChemical(Identifier.parse("mekanism:hydrogen"), 200L, 0.25F)`。

化学品输入可精确指定 ID 或标签，热量输入表示最低温度，热量输出表示产生的热量。实际执行仍由 MMCR 的 Mekanism 联动能力提供；仅拥有公共 API jar 不会安装或注册化学品/热量端口。通常直接使用 `RecipeDraft.inputChemical` 等便捷方法即可。

## 7. 配方需求 requirements

`cn.howxu.mmcr.publicapi.recipe.requirement`

### `RequirementSpec` 与内置需求视图

```java
// RequirementSpec
Identifier kindId();
IoDirection io();
List<String> tags();
RequirementSpec copy();

// ItemRequirementSpec extends RequirementSpec
@Nullable Ingredient item();
@Nullable Ingredient ingredient();
int count();
ItemStack stack();
float chance();
ComponentConstraints components();
float consumeChance();
ItemStack resolvedStack();
ItemStack stack(DynamicOps<?> ops);

// FluidRequirementSpec extends RequirementSpec
@Nullable FluidIngredient fluid();
@Nullable FluidIngredient ingredient();
int amount();
FluidStack stack();
float chance();
float consumeChance();

// EnergyRequirementSpec extends RequirementSpec
long fePerTick();
// LevelRequirementSpec extends RequirementSpec
Identifier typeId();
Identifier levelId();
// StageRequirementSpec extends RequirementSpec
int minStage();
// SmartInterfaceRequirementSpec extends RequirementSpec
String interfaceType();
float minValue();
float maxValue();
```

`kindId()` 是需求类型 ID，`io()` 为流向，`tags()` 过滤可参与执行的能力标签。输入需求通常用 ingredient；输出用实际堆栈，因此 ingredient getter 可能为 `null`。不要假设任意需求都能强转成物品/流体需求。`resolvedStack`/带 ops 的 `stack` 用于取得组件解析后的物品堆栈。

需求接口不是外部直接实现的扩展点；自定义需求使用下文 `RequirementExtension` 注册，取得库生成的 `RequirementKind`，再调用 `Requirements.extension`。

### Mekanism 化学品与热量需求 {#mekanism-requirements}

Mekanism 联动加载后，附属可用 `instanceof` 从 `RequirementSpec` 读取这两种公共视图，无须导入 Mekanism 的实现类。

```java
// ChemicalRequirementSpec extends RequirementSpec
Optional<Identifier> chemicalId();
Optional<Identifier> chemicalTagId();
long amount();
float chance();
float consumeChance();

// HeatRequirementSpec extends RequirementSpec
double value();
boolean minimumTemperature();
```

- 化学品：两个 ID 恰有一个有值。精确输入和所有输出读 `chemicalId()`；标签输入读 `chemicalTagId()`。后者是材料标签，不是 `tags()` 返回的端口路由标签。`amount()` 是并行缩放和概率抽样前的数量；输入消耗概率读 `consumeChance()`，输出产生概率读 `chance()`。
- 热量：`minimumTemperature()` 为 `true` 时，`value()` 是最低温度，只检查、不消耗热量；为 `false` 时，`value()` 是并行缩放前每 tick 的热量输出。

在 `beforeStart` 回调中，`ctx.recipe().requirements()` 读配方声明，`ctx.requirements()` 读应用修饰符后的本次需求。两种视图在 `copy()` 后仍保留各自的类型。例如配方声明输入 500 单位化学品，输入量乘以 0.5 后，后者的 `amount()` 返回 250。见[配方启动视图测试](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/8f64dbebc/src/test/java/cn/howxu/mmcr/compat/mekanism/MekanismRecipeHandlerTest.java)。

### 环境需求 {#environment-requirements}

维度、群系、坐标、天气和时间决定配方**能否启动**。不同需求必须同时满足。它们的方向是 `INPUT`，但不消耗资源、不需要端口，也不增加同优先级配方的输入条目计数。已扣料的批次不会因天气或时间变化而中断；下一批重新判断。`beforeStart` 新增的环境需求也必须在扣料前通过检查。

[`RecipeDraft`](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/5150907b6f716eb236474bb4cb3c226918100822/src/main/java/cn/howxu/mmcr/publicapi/recipe/RecipeDraft.java) 的 `xxxRequirement(...)` 直接追加条件；[`Requirements`](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/5150907b6f716eb236474bb4cb3c226918100822/src/main/java/cn/howxu/mmcr/publicapi/recipe/requirement/Requirements.java) 的静态工厂返回可复用的只读 `RequirementSpec`，用 `.requirement(spec)` 追加。下列类型都在 `cn.howxu.mmcr.publicapi.recipe.requirement` 包中。

| 工厂与返回类型 | 如何设置 | 读取条件 |
| --- | --- | --- |
| `dimension` → `DimensionRequirementSpec` | `dimension(Identifier)` 或 `dimension(ResourceKey<Level>)` 可重复调用 | `dimensions()` 返回 `List<Identifier>` |
| `biome` → `BiomeRequirementSpec` | `biome(Identifier)` / `biome(ResourceKey<Biome>)` 与 `tag(Identifier)` / `tag(TagKey<Biome>)` 可混用 | `biomes()`、`biomeTags()` 各返回 `List<Identifier>`；后者不是端口的 `tags()` |
| `position` → `PositionRequirementSpec` | Builder 的 `x(String)`、`y(String)`、`z(String)` 分别限制控制器方块坐标；三参数重载可用 `null` 跳过某轴 | `x()`、`y()`、`z()` 各返回 `Optional<String>` |
| `weather` → `WeatherRequirementSpec` | `WeatherType` 取 `CLEAR`、`RAIN`、`THUNDER`；Builder 可重复调用 `weather(WeatherType)` | `weather()` 返回 `List<WeatherType>` |
| `time` → `TimeRequirementSpec` | 传入一个或多个主世界时钟区间 | `time()` 返回原始区间 `List<String>` |

维度、群系、天气各自的 Builder 至少要选一项。同一条需求内任选其一，调用 Builder 的 `blacklist()` 则排除整个集合，返回的 Spec 用 `boolean blacklist()` 读取。比如下例一次传入两种天气表示雨天**或**雷暴；分两次追加则要求两种天气同时成立。在不支持天气的维度中，天气检查直接通过，包括黑名单。要限定主世界，需另加维度条件。

```java
WeatherRequirementSpec wet = Requirements.weather(WeatherType.RAIN, WeatherType.THUNDER);
RecipeSpec recipe = Recipes.recipe(Identifier.parse("example:wet_dirt"))
        .recipePool(Identifier.parse("mmcr:blast_furnace"))
        .duration(100)
        .inputItem(Items.DIRT, 1)
        .outputItem(Items.MUD, 1)
        .dimensionRequirement(Level.OVERWORLD)
        .biomeRequirement(b -> b.biome(Biomes.DESERT).tag(BiomeTags.IS_OCEAN).blacklist())
        .positionRequirement(p -> p.y("[64,)"))
        .requirement(wet)
        .timeRequirement("[18000,24000]", "[0,6000]")
        .build();
```

上例要求控制器位于主世界，避开沙漠和海洋标签中的群系，Y ≥ 64，天气为雨或雷暴，时间为 00:00–12:00。坐标区间可开可闭，至少限制一轴；时间只接受闭区间。主世界时钟在 06:00 归零，所以这里要拆成两段。完整区间规则与 JSON 字段见 [KubeJS 环境需求](KubeJS#environment-requirements)。

源码：[控制器环境取值](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/5150907b6f716eb236474bb4cb3c226918100822/src/main/java/cn/howxu/mmcr/api/recipe/requirement/EnvironmentSnapshot.java)、[启动与重启测试](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/5150907b6f716eb236474bb4cb3c226918100822/src/test/java/cn/howxu/mmcr/internal/async/AsyncFactoryExecutionTest.java)、[公共 API 编译示例](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/5150907b6f716eb236474bb4cb3c226918100822/src/apiUsage/java/example/addon/TypedFixture.java)。

### `Requirements`

完整静态工厂签名如下：

```java
public static <R> RequirementSpec extension(RequirementKind<R> kind, R payload);
public static ItemRequirementSpec item(IoDirection io, Ingredient item, int count, ItemStack stack);
public static ItemRequirementSpec item(IoDirection io, Ingredient item, int count, ItemStack stack, List<String> tags);
public static ItemRequirementSpec item(IoDirection io, Ingredient item, int count, ItemStack stack, float chance, List<String> tags);
public static ItemRequirementSpec item(IoDirection io, Ingredient item, int count, ItemStack stack,
        float chance, List<String> tags, ComponentConstraints components, float consumeChance);
public static ItemRequirementSpec item(IoDirection io, Ingredient item, int count, ItemStack stack,
        float chance, ComponentConstraints components, float consumeChance);
public static ItemRequirementSpec itemInput(ItemInputSpec input);
public static ItemRequirementSpec itemOutput(ItemOutputSpec output);
public static ItemRequirementSpec itemInput(Item item, int count);
public static ItemRequirementSpec itemInput(Ingredient item, int count);
public static ItemRequirementSpec itemOutput(ItemStack stack);
public static ItemRequirementSpec itemOutput(ItemStack stack, float chance);
public static FluidRequirementSpec fluid(IoDirection io, FluidIngredient fluid, int amount, FluidStack stack);
public static FluidRequirementSpec fluid(IoDirection io, FluidIngredient fluid, int amount, FluidStack stack, List<String> tags);
public static FluidRequirementSpec fluid(IoDirection io, FluidIngredient fluid, int amount, FluidStack stack, float chance, List<String> tags);
public static FluidRequirementSpec fluid(IoDirection io, FluidIngredient fluid, int amount, FluidStack stack,
        float chance, List<String> tags, float consumeChance);
public static FluidRequirementSpec fluid(IoDirection io, FluidIngredient fluid, int amount, FluidStack stack,
        float chance, float consumeChance);
public static FluidRequirementSpec fluidInput(FluidInputSpec input);
public static FluidRequirementSpec fluidOutput(FluidOutputSpec output);
public static FluidRequirementSpec fluidInput(Fluid fluid, int amount);
public static FluidRequirementSpec fluidOutput(FluidStack stack);
public static FluidRequirementSpec fluidOutput(FluidStack stack, float chance);
public static EnergyRequirementSpec energy(long rate);
public static EnergyRequirementSpec energy(long rate, List<String> tags);
public static EnergyRequirementSpec energy(IoDirection io, long rate);
public static EnergyRequirementSpec energy(IoDirection io, long rate, List<String> tags);
public static LevelRequirementSpec level(Identifier typeId, Identifier levelId);
public static LevelRequirementSpec level(IoDirection io, Identifier typeId, Identifier levelId);
public static StageRequirementSpec stage(int minStage);
public static StageRequirementSpec stage(IoDirection io, int minStage);
public static DimensionRequirementSpec dimension(Identifier id);
public static DimensionRequirementSpec dimension(ResourceKey<Level> key);
public static DimensionRequirementSpec dimension(Consumer<DimensionRequirementSpec.Builder> configure);
public static BiomeRequirementSpec biome(Identifier id);
public static BiomeRequirementSpec biome(ResourceKey<Biome> key);
public static BiomeRequirementSpec biome(TagKey<Biome> tag);
public static BiomeRequirementSpec biome(Consumer<BiomeRequirementSpec.Builder> configure);
public static PositionRequirementSpec position(String x, String y, String z);
public static PositionRequirementSpec position(Consumer<PositionRequirementSpec.Builder> configure);
public static WeatherRequirementSpec weather(WeatherType... values);
public static WeatherRequirementSpec weather(Consumer<WeatherRequirementSpec.Builder> configure);
public static TimeRequirementSpec time(String... intervals);
public static SmartInterfaceRequirementSpec smartInterface(IoDirection io, String type, float min, float max);
public static SmartInterfaceRequirementSpec smartInput(String type, float value);
public static SmartInterfaceRequirementSpec smartInput(String type, float min, float max);
public static SmartInterfaceRequirementSpec smartOutput(String type, float value);
```

优先用 `itemInput`/`itemOutput`、`fluidInput`/`fluidOutput` 避免混用流向和堆栈字段。省略方向的 `energy`、`level`、`stage` 是输入方向；等级/阶段是逻辑校验，不消耗一个物理资源槽。`Requirements.level(typeId, levelId)` 指定同类型的最低等级，运行时要求 `实际 priority >= 所需 priority`，数值越大表示等级越高，不是等级 ID 相等匹配。JEI 的 `BIG` 布局用只读槽展示[符合最低等级的候选物品](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/5150907b6f716eb236474bb4cb3c226918100822/src/main/java/cn/howxu/mmcr/compat/jei/recipe/LevelRecipeLine.java)，`SMALL`、`MEDIUM` 布局则把鼠标移到等级文字上查看；这些物品不是配方消耗品。阶段范围为 1–64。`smartInput(type, value)` 表示精确值，范围重载表示区间；`smartOutput` 声明输出值。

示例：

```java
RecipeSpec spec = Recipes.recipe(Identifier.fromNamespaceAndPath("my_mod", "catalyst"))
        .recipePool(MACHINE)
        .duration(20)
        .requirement(Requirements.itemInput(IoValues.itemInput(
                Ingredient.of(Items.DIAMOND), 1, ComponentConstraints.EMPTY, 0F)))
        .requirement(Requirements.itemOutput(new ItemStack(Items.COAL), 0.5F))
        .build();
```

钻石仍是匹配条件，但消耗概率为 0；煤的产出概率为 0.5。`build()` 后仍须 `event.registerRecipe(spec)`。

## 8. 数据组件条件

`cn.howxu.mmcr.publicapi.recipe.component`

### `ComponentConditions` 与条件视图

```java
// ComponentConditions
public static ExactCondition exact(JsonElement value);
public static ExactCondition exact(Dynamic<?> value);
public static MapCondition map(Map<String, ComponentCondition> values);
public static ListCondition list(List<ComponentCondition> values);
public static RangeCondition range(double min, double max);
public static TextCondition text(String value, TextMatchMode mode);
public static TextCondition text(Component value, TextMatchMode mode);

// ComponentCondition
boolean isExact();
boolean matches(Dynamic<?> candidate);
// ExactCondition extends ComponentCondition
Dynamic<?> value();
// MapCondition extends ComponentCondition
Map<String, ComponentCondition> values();
// ListCondition extends ComponentCondition
List<ComponentCondition> values();
// RangeCondition extends ComponentCondition
double min();
double max();
// TextCondition extends ComponentCondition
Component value();
TextMatchMode mode();
public enum TextMatchMode { PLAIN, FULL }
```

精确条件比较编码后的值；map 要求所列键匹配，允许候选存在其他键；list 按无序包含语义匹配，各要求必须分配到不同候选元素，允许候选有额外元素，并非逐索引的完全相等。range 匹配闭区间数值；文本 `PLAIN` 比较纯文本，`FULL` 比较完整文本组件。不要把组件谓词当旧 NBT 字符串匹配。

### `ComponentConstraints`

```java
ComponentConstraints EMPTY;
static ComponentConstraints ofTypes(Map<DataComponentType<?>, ComponentCondition> values);
static ComponentConstraints ofIds(Map<Identifier, ComponentCondition> values);
Map<DataComponentType<?>, ComponentCondition> values();
boolean isEmpty();
boolean hasNonExactValues();
boolean matches(ItemStack stack);
boolean matches(ItemStack stack, DynamicOps<?> ops);
ItemStack displayStack(Item item, int count);
ItemStack displayStack(Item item, int count, DynamicOps<?> ops);
void applyTo(ItemStack stack);
void applyTo(ItemStack stack, DynamicOps<?> ops);
Optional<DataComponentPatch> exactPatch();
```

`ofIds` 会查数据组件注册表，未知 ID 抛 `IllegalArgumentException`。`matches` 要求声明的各组件满足条件；`displayStack` 创建展示堆栈，`applyTo` 修改传入堆栈。范围/map/list 等非精确条件不能直接变成一个确定产物；`exactPatch` 在包含非精确值或无法解码时返回空。需要注册表上下文的组件可传合适的 `DynamicOps`。默认展示写入会跳过无法解码的值；自定义名称文本有专门写入处理，因此不要概括成“任何文本条件都无法展示”。

```java
ComponentConstraints named = ComponentConstraints.ofTypes(Map.of(
        DataComponents.CUSTOM_NAME,
        ComponentConditions.text(Component.literal("Catalyst"), TextMatchMode.PLAIN)));
// inputItem(ingredient, count, named) 只匹配指定名称的输入，消耗概率为 1
```

源码：[公共条件集](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/f234477b/src/main/java/cn/howxu/mmcr/publicapi/recipe/component/ComponentConstraints.java)、[匹配与展示实现](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/f234477b/src/main/java/cn/howxu/mmcr/api/recipe/component/DataComponentPredicateSet.java)。

## 9. 修饰符与智能接口

`cn.howxu.mmcr.publicapi.recipe.modifier`, 智能接口声明在 `.machine`

### `Modifiers`

```java
public static NumericModifierSpec numeric(String target, ModifierScope scope, double value,
        ModifierOperation operation, boolean affectsChance);
public static ParallelizationModifierSpec parallelized(boolean value);
public static ModifierBundle bundle(List<ModifierSpec> values);
public static ModifierBundle bundle(ModifierSpec... values);
public static ModifierBundle combine(ModifierBundle... values);
public static RecipeAdjustmentSpec recipe(String target, IoDirection io, float value,
        ModifierOperation operation, boolean affectsChance);
public static float apply(Collection<RecipeAdjustmentSpec> modifiers, String target,
        IoDirection io, float value, boolean chance);
public static double apply(Collection<RecipeAdjustmentSpec> modifiers, String target,
        IoDirection io, double value, boolean chance);
public static List<RecipeAdjustmentSpec> recipeModifiers(Collection<ModifierSpec> modifiers);
public static SmartModifierSpec smart(String type, String target, ModifierScope scope, boolean chance,
        DoubleUnaryOperator mapping, ModifierOperation operation);
public static SmartModifierSpec smart(String type, String target, IoDirection io, boolean chance,
        DoubleUnaryOperator mapping, ModifierOperation operation);
public static SmartModifierSpec smartDuration(String type, DoubleUnaryOperator mapping, ModifierOperation op);
public static SmartModifierSpec smartEnergy(String type, DoubleUnaryOperator mapping, ModifierOperation op);
public static SmartModifierSpec smartItem(String type, IoDirection io, boolean chance,
        DoubleUnaryOperator mapping, ModifierOperation op);
public static SmartModifierSpec smartFluid(String type, IoDirection io, boolean chance,
        DoubleUnaryOperator mapping, ModifierOperation op);
public static SmartModifierSpec smartChemical(String type, IoDirection io, boolean chance,
        DoubleUnaryOperator mapping, ModifierOperation op);
public static SmartModifierSpec smartHeat(String type, IoDirection io,
        DoubleUnaryOperator mapping, ModifierOperation op);
```

### 修饰符视图与枚举

```java
public enum ModifierOperation { ADD, MULTIPLY, SUBTRACT, DIVIDE, ADD_RATIO }
public enum BlockStackingMode { ADD, MULTIPLY }
public enum ModifierScope { INPUT, OUTPUT, MACHINE, RECIPE }
// ModifierSpec：库生成的标记接口，无方法
// NumericModifierSpec extends ModifierSpec
String target();
ModifierScope scope();
double value();
ModifierOperation operation();
boolean affectsChance();
// ParallelizationModifierSpec extends ModifierSpec
boolean value();
// ModifierBundle
List<ModifierSpec> modifiers();
// RecipeAdjustmentSpec（运行时配方修饰值，不继承 ModifierSpec）
String target();
IoDirection io();
float value();
ModifierOperation operation();
boolean affectsChance();
RecipeAdjustmentSpec multiply(float value);
RecipeAdjustmentSpec add(float value);
// SmartModifierSpec
String interfaceType();
String target();
ModifierScope scope();
boolean affectsChance();
ModifierOperation operation();
IoDirection io();
double mappedValue(float value);
NumericModifierSpec toModifier(float value);
```

数值声明用 `NumericModifierSpec`，多个声明打包为 `ModifierBundle` 并在机器定义事件中用 `registerModifier` 注册；结构替换与升级物品按机器允许的 ID 应用整组规则，等级也可直接携带 `ModifierBundle`，无需注册为命名修饰符。`RecipeAdjustmentSpec` 用于运行修饰计算。`multiply`/`add` 改的是修饰值，返回新视图，不是立刻操作机器资源。

`numeric` 的 target/scope 组合由底层校验，value 须有限；不是任意字符串都可用：

| target | scope | 支持 affectsChance |
| --- | --- | --- |
| `duration`、`energy`、`heat` | INPUT | 否 |
| `chemical` | INPUT | 是 |
| `output` | OUTPUT | 是 |
| `parallelism`、`factory_threads` | MACHINE | 否 |
| `recipe_threads`（仅兼容旧声明，不生效） | RECIPE | 否 |

旧的 `recipe_threads` 数值规则和智能接口映射仍接受合法声明，但无论选哪种运算，计算结果都等于原值，不能增加或减少同一配方可占用的线程数。例如，配额为 1 时加 3，结果仍是 1。`factory_threads` 调整的是整台工厂的线程数，不受此改动影响。见[修饰计算](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/cff82b0d548a2622346e810af17554f78c8bf922/src/main/java/cn/howxu/mmcr/api/machine/modifier/MachineModifier.java)与[配方线程配额解析](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/cff82b0d548a2622346e810af17554f78c8bf922/src/main/java/cn/howxu/mmcr/api/recipe/EffectiveRecipeResolver.java)。

`parallelized` 是布尔修饰，使用专门工厂。智能修饰符在创建时就校验 target/scope 与概率标志，不执行映射函数；`toModifier` 仍受同一套数值目标约束。

`smartItem` / `smartFluid` 的输入侧不受支持，创建时抛 `IllegalArgumentException`；资源输出侧快捷工厂会将目标归一为 `output`，不是仅按方法名限定一种输出资源。

`apply` 按 target、方向和概率/数量标志筛选。设本次计算的基础值为 `B`，结果为 `(B + 固定加减总量 + B × ADD_RATIO 总和) × 乘除因子`，再按目标取整或限制范围；除数 0 忽略。底层序列化保留原有操作编号（`ADD=0`、`MULTIPLY=1`、`SUBTRACT=2`、`DIVIDE=3`），新操作 `ADD_RATIO=4`。`ADD_RATIO` 的操作数是比例，`-0.1` 表示减去基础值的 10%，不是减 0.1 tick，也不是乘以 −0.1。比如耗时 100 tick，固定加 20、相对减 10%、再乘 2，得到 `(100 + 20 − 10) × 2 = 220` tick。多条相对量先相加。智能接口显式指定 `ModifierOperation.ADD_RATIO` 时，映射函数也返回这个比例。`smartDuration` 默认目标 `duration`、输入 scope；`smartEnergy` 为 `energy`、输入 scope。

多个倍率连乘溢出后，乘以 0 仍得到 0，而不是 `NaN`；加减后的值为 0 时再乘溢出的倍率也是如此。目标自己的下限仍然生效：例如给耗时同时施加两个极大倍率和一个零倍率，零倍率放在最前或最后，最终都是 1 tick，不是 0 tick。见[耗时边界测试](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/e79ff5897708b9f7318b386078a1f3b243a3eb6a/src/test/java/cn/howxu/mmcr/api/recipe/EffectiveRecipeResolverTest.java)。

:::warning 0b4e5f32 智能修饰符迁移
旧的 `min/max/atMin/atMax` 端点参数重载已删除，改用 `java.util.function.DoubleUnaryOperator`：`mapping` 接收接口当前实际值，返回运算操作数。例如 `MULTIPLY` 下返回 `0.5` 表示乘以 `0.5`，`ADD` 下返回 `5` 表示加 `5`。需要线性、分段曲线或限幅时，在函数内明确计算。

`SmartModifierSpec` 不再有 `minValue()` / `maxValue()` / `atMin()` / `atMax()`；`mappedValue(float)` 改为返回 `double`。
:::

映射必须是只依赖输入值的纯函数，返回有限 `double`，不要读取世界、随机数、时间或修改外部状态。创建声明时不采样函数；控制器在刷新智能修饰符时求值，不保证每 tick 调用。每个有对应类型值的接口方块都会按声明生成修饰符，多条规则仍按上面的聚合公式叠加。

`mapping` 为 `null` 时创建声明抛 `NullPointerException`；接口类型为空白或数值目标组合非法时抛 `IllegalArgumentException`。直接调用 `mappedValue` / `toModifier`，输入非有限或函数返回 `NaN` / 正负无穷时抛 `IllegalArgumentException`，函数自身异常向调用方传播。控制器刷新时会捕获单条映射的 `RuntimeException`，记录机器、接口、位置、目标和输入值，跳过本次该条修饰符，继续处理其他规则。JEI 仅展示函数映射的类型、目标、作用域、概率/数量与操作元数据，不采样函数或显示旧端点区间。

源码`0b4e5f32`：[公共工厂](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/0b4e5f32265a19314bfca1134b74450f7d2e9018/src/main/java/cn/howxu/mmcr/publicapi/recipe/modifier/Modifiers.java)、[SmartModifierSpec](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/0b4e5f32265a19314bfca1134b74450f7d2e9018/src/main/java/cn/howxu/mmcr/publicapi/recipe/modifier/SmartModifierSpec.java)、[函数求值与校验](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/0b4e5f32265a19314bfca1134b74450f7d2e9018/src/main/java/cn/howxu/mmcr/api/machine/SmartInterfaceModifier.java)、[控制器刷新](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/0b4e5f32265a19314bfca1134b74450f7d2e9018/src/main/java/cn/howxu/mmcr/internal/tile/MachineControllerBlockEntity.java#L3401-L3431)。

```java
event.registerModifier(Identifier.fromNamespaceAndPath("my_mod", "fast"),
        Modifiers.bundle(Modifiers.numeric("duration", ModifierScope.INPUT,
                0.5D, ModifierOperation.MULTIPLY, false)));
```

### `SmartInterfaces` 与 `SmartInterfaceSpec`

```java
// machine.SmartInterfaces
public enum ValueType {
    FLOAT, INTEGER;
    public static ValueType byName(String name);
}
public static SmartInterfaceSpec type(String type, float defaultValue, int priority);
public static SmartInterfaceSpec type(String type, float defaultValue, int priority, ValueType valueType);
public static SmartInterfaceSpec type(String type, float min, float max, int priority);
public static SmartInterfaceSpec type(String type, float min, float max, int priority, ValueType valueType);
public static SmartInterfaceSpec type(String type, float defaultValue, float min, float max,
        int priority, ValueType valueType);

// machine.SmartInterfaceSpec
String type();
float defaultValue();
float minValue();
float maxValue();
int priority();
SmartInterfaces.ValueType valueType();
String translationKey();
String descriptionKey();
boolean accepts(float value);
float validatedValue(float value);
```

type 名不可空白；数值须有限，`min ≤ default ≤ max`。只传 default 的重载将其同时用作最小值，上限为 `Float.MAX_VALUE`；只传 min/max 时默认值为 min。INTEGER 要求默认值和边界为整数，但公共数值类型仍是 `float`。`validatedValue` 对非法值返回 **minValue**，不是抛异常，也不是返回 defaultValue。

`priority` 当前只作为智能接口类型的声明字段保存，运行时没有按它排序或选择接口，因此这里没有“数字大优先”或“数字小优先”的生效规则。它也不表示多个同类型接口方块中只取一份优先值，不能用它控制配方搜索顺序。

源码：[接口类型字段](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/80fd9220075a26a4bb77386a31b83fccc9ec7c3f/src/main/java/cn/howxu/mmcr/api/machine/SmartInterfaceType.java)、[接口类型同步与参数列表](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/80fd9220075a26a4bb77386a31b83fccc9ec7c3f/src/main/java/cn/howxu/mmcr/internal/tile/SmartInterfaceBlockEntity.java)。

`ValueType.byName` 接受 `float`、`int`、`integer`，忽略大小写；空白/null 返回 FLOAT，未知名称抛 `IllegalArgumentException`。翻译键为 `mmcr.smart_interface.type.<type>`，说明键再加 `.description`。

```java
machine.smartInterface(SmartInterfaces.type("speed", 1F, 1F, 4F, 0,
                SmartInterfaces.ValueType.INTEGER))
        .smartInterfaceModifier(Modifiers.smartDuration("speed",
                value -> 1D / value, ModifierOperation.MULTIPLY));
```

## 10. 行为 hooks 与上下文

`cn.howxu.mmcr.publicapi.behavior`

### `RecipeHooks` 与 `TickHooks`

```java
// RecipeHooks
RecipeHooks idleStart(Consumer<MachineContext> callback);
RecipeHooks idleStart(Supplier<? extends Consumer<MachineContext>> factory);
RecipeHooks idleEnd(Consumer<MachineContext> callback);
RecipeHooks idleEnd(Supplier<? extends Consumer<MachineContext>> factory);
RecipeHooks beforeStart(Consumer<RecipeStartContext> callback);
RecipeHooks beforeStart(Supplier<? extends Consumer<RecipeStartContext>> factory);
RecipeHooks recipeTick(Consumer<RecipeTickContext> callback);
RecipeHooks recipeTick(Supplier<? extends Consumer<RecipeTickContext>> factory);
RecipeHooks beforeFinish(Consumer<RecipeFinishContext> callback);
RecipeHooks beforeFinish(Supplier<? extends Consumer<RecipeFinishContext>> factory);
RecipeHooks preServerTick(Consumer<MachineContext> callback);
RecipeHooks preServerTick(Supplier<? extends Consumer<MachineContext>> factory);
RecipeHooks postServerTick(Consumer<MachineContext> callback);
RecipeHooks postServerTick(Supplier<? extends Consumer<MachineContext>> factory);

// RecipeHooks.ForInstance<T>
ForInstance<T> idleStart(BiConsumer<T, MachineContext> callback);
ForInstance<T> idleEnd(BiConsumer<T, MachineContext> callback);
ForInstance<T> beforeStart(BiConsumer<T, RecipeStartContext> callback);
ForInstance<T> recipeTick(BiConsumer<T, RecipeTickContext> callback);
ForInstance<T> beforeFinish(BiConsumer<T, RecipeFinishContext> callback);
ForInstance<T> preServerTick(BiConsumer<T, MachineContext> callback);
ForInstance<T> postServerTick(BiConsumer<T, MachineContext> callback);

// TickHooks
TickHooks serverTick(Consumer<TickContext> callback);
TickHooks serverTick(Supplier<? extends Consumer<TickContext>> factory);
```

配置句柄由 `MachineDraft.recipeBehavior`/`tickBehavior` 的 `Consumer` 提供，不自行实现。配方钩子围绕空闲搜索、启动消耗、配方 tick、完成输出执行；直接 tick 模式由 `serverTick` 驱动。回调应短小，不在其中阻塞等待外部任务。

```java
machine.recipeBehavior(hooks -> hooks
        .beforeStart(start -> {
            if (start.duration() > 20) start.setDuration(20);
        })
        .recipeTick(tick -> {
            MachineContext context = tick.machineContext();
            if (context.isDue(20)) {
                context.jadeText().append(Identifier.fromNamespaceAndPath("my_mod", "progress"),
                        Component.translatable("jade.my_mod.progress", tick.currentTick(), tick.totalTick()));
            }
        }));
```

#### 自定义类作为回调参数传入对象

直接传入 `Consumer`（如上例的 `start -> ...`）仍然有效。同一机器定义的多个控制器使用注册时传入的回调，不会各自得到它的副本。需要保存计数器等可变字段时，按状态的使用范围选择入口：

| 状态给谁用 | 注册方式 |
| --- | --- |
| 单个钩子 | 给该钩子传无参工厂，由它返回新的 `Consumer`。同一控制器首次执行这个钩子时创建回调，以后复用。即使给两个钩子传同一个工厂，它们也是两次独立注册。 |
| 多个配方钩子 | 用 `machine.recipeBehavior(factory, hooks -> ...)`。首次执行其中任一钩子时创建一个 `T`，同一次配置里的所有钩子共享它。`RecipeHooks.ForInstance<T>` 由 MMCR 提供；每个 `BiConsumer` 的第一个参数是该实例，第二个是本次调用的上下文。 |

单个钩子的完整例子见[纯 Tick 教程的 `CountingTick`](../JavaAPI/pure-tick-test-machine#stateful-tick)：它实现 `Consumer<TickContext>` 的 `accept` 方法，由控制器调用。下面则用两个钩子共享一个对象，记录本控制器尝试启动配方的次数，后置钩子每 20 tick 用它更新 Jade 文本。两个控制器各有一份计数；同一工厂控制器的所有工作线程（lane）共享这一份，不是每条配方各有一份。

```java
class StartCounter {
    private int attempts;

    void onStart(RecipeStartContext ctx) { attempts++; }

    void report(MachineContext ctx) {
        if (ctx.isDue(20)) {
            ctx.jadeText().append(Identifier.parse("my_mod:start_attempts"),
                    Component.literal(Integer.toString(attempts)));
        }
    }
}

machine.recipeBehavior(StartCounter::new, hooks -> hooks
        .beforeStart(StartCounter::onStart)
        .postServerTick(StartCounter::report));
```

工厂不在注册时执行；如果钩子被跳过，也不会为它创建实例。工厂必须返回非空对象，不能用共享单例实现控制器隔离。若构造失败（包括返回 `null`），不会缓存失败结果，下次执行该钩子时会重试。工厂和回调都在实际执行钩子的控制器 tick 线程上运行，回调每次接收当前上下文。

暂停、同一机器结构失效后重新成型都保留实例。区块卸载、控制器移除或销毁、切换世界或绑定到不同机器时，实例被丢弃。实例字段不会自动存档；需要跨卸载保留的值应显式写入已绑定的 `MachineContext.dataStorage()`，在新实例中读回。没有绑定数据存储时该方法返回 `null`，不影响使用临时实例字段。

源码（`b2c87dcd`）：[MachineDraft](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/b2c87dcd78966d175f6f8266d02d16150e80430e/src/main/java/cn/howxu/mmcr/publicapi/machine/MachineDraft.java)、[RecipeHooks](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/b2c87dcd78966d175f6f8266d02d16150e80430e/src/main/java/cn/howxu/mmcr/publicapi/behavior/RecipeHooks.java)、[TickHooks](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/b2c87dcd78966d175f6f8266d02d16150e80430e/src/main/java/cn/howxu/mmcr/publicapi/behavior/TickHooks.java)、[实例缓存](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/b2c87dcd78966d175f6f8266d02d16150e80430e/src/main/java/cn/howxu/mmcr/internal/tile/MachineControllerRuntime.java)、[控制器生命周期](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/b2c87dcd78966d175f6f8266d02d16150e80430e/src/main/java/cn/howxu/mmcr/internal/tile/MachineControllerBlockEntity.java)。

### `MachineContext`

```java
@Nullable MachineView controller();
ServerLevel level();
BlockPos controllerPos();
@Nullable Identifier machineId();
long gameTime();
boolean isDue(long period);
ControllerText screenText();
@Nullable DataStore dataStorage();
IoSnapshot ioView();
List<ItemStack> upgradeItems();
JadeText jadeText();
long countStructureBlocks(Block block);
long countStructureBlocks(Identifier blockId);
```

服务器权威上下文。控制器 getter 返回只读 `MachineView`，不是方块实体。数据存储可缺失，使用前判空；升级物品返回复制堆栈。`isDue(period)` 按 gameTime 对正周期取模门控，非正周期抛 `IllegalArgumentException`。结构计数按当前成型结构统计，未成型返回 0；ID 版本改为 `Identifier`，传 `null` 时抛 `NullPointerException`，未知方块抛 `IllegalArgumentException`，不等于扫描任意世界范围。不要把运行上下文当长期缓存或客户端数据源。

`MachineContext` 与 `MachineView` 都不再提供 `countStructureBlocks(String)`，应写 `context.countStructureBlocks(Identifier.parse("minecraft:iron_block"))`。KubeJS 使用的底层 `MachineBehaviorContext` 仍保留字符串入口，不能把脚本签名套用到公共接口。

源码：[MachineContext](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/5912f92f611da4a94d85f26644a3f9b99e534d27/src/main/java/cn/howxu/mmcr/publicapi/behavior/MachineContext.java)、[MachineView](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/5912f92f611da4a94d85f26644a3f9b99e534d27/src/main/java/cn/howxu/mmcr/publicapi/runtime/MachineView.java)。

### `RecipeStartContext`

```java
RecipeView recipe();
MachineContext machineContext();
Identifier recipeId();
long requestedParallelism();
long effectiveParallelism();
int duration();
void setDuration(int ticks);
boolean replaceExactItemInputCount(Item item, int expectedCount, int replacementCount);
List<RequirementSpec> requirements();
void setRequirements(List<RequirementSpec> requirements);
List<OutputView> outputs();
void setOutputs(List<OutputView> outputs);
RecipeExecutionView snapshot();
void cancel();
boolean cancelled();
```

启动输入消耗前可调整本次执行；不会改写已注册配方。读取化学品数量、温度或热量时，见 [Mekanism 需求视图](#mekanism-requirements)。时长必须正数。精确输入替换只改第一个数量等于 expected 且 ingredient 仅解析为指定物品的输入。

`setRequirements` 通过输出注册表重新推导输出，不再只支持内置物品/流体。修改前会检查当前每项输出能否经“输出 → 需求 → 输出”无损往返，输出类型、资源数量和概率等必须保留；任一项不能重建时抛 `IllegalStateException`。注册了扩展输出类型不代表一定支持往返转换，不能假定它会自动重建所有扩展输出。`replaceExactItemInputCount` 最终也调用该方法，受同一限制。

`setOutputs` 通过输出注册类型转换对应 OUTPUT 需求并保留相应模板标签，输出扩展必须能正确执行该转换。两个 setter 都先校验新需求列表，成功后才替换当前需求和输出；校验失败不应留下半更新的上下文。读取列表后修改副本不会自动回写，应使用 setter。`snapshot()` 返回时长、需求和输出的本次执行快照。

源码（`6f9d7070`）：[启动上下文](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/6f9d7070dcbddbd7556da6f0b8c56ff9a1814187/src/main/java/cn/howxu/mmcr/api/machine/definition/RecipeStartContext.java)、[输出往返检查](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/6f9d7070dcbddbd7556da6f0b8c56ff9a1814187/src/main/java/cn/howxu/mmcr/api/recipe/OutputRegistry.java)。

### `RecipeTickContext`

```java
MachineContext machineContext();
RecipeView recipe();
int currentTick();
int totalTick();
long parallelism();
List<RequirementSpec> requirements();
List<OutputView> outputs();
IoSnapshot ioSnapshot();
```

读取当前执行进度和能力快照；该接口没有 setter 或取消方法，不应在参考中添加。

### `RecipeFinishContext`

```java
RecipeView recipe();
MachineContext machineContext();
Identifier recipeId();
long requestedParallelism();
long effectiveParallelism();
List<OutputView> outputs();
void setOutputs(List<OutputView> outputs);
void discardOutputs();
boolean outputsDiscarded();
void cancel();
boolean cancelled();
```

输出提交前调整本次产物。`setOutputs` 复制列表及输出，拒绝内置空物品/流体产物。`discardOutputs` 明确标记丢弃并清空产物；`cancel` 标记取消本次完成，二者不是同一个动作。

### `TickContext`

```java
public interface TickContext extends MachineContext {
    int factoryThreadCount();
    long parallelism();
    Optional<Float> smartInterfaceValue(String name);
    Map<String, Float> smartInterfaceValues();
    IoTransaction ioPlan();
}
```

直接 tick 模式可通过 `ioPlan()` 新建本次 IO 事务；先添加需求并模拟，再提交。`parallelism()` 是上下文元数据；直接 IO 计划本身按一次执行规划，若业务需要更大数量应显式构造对应需求，不要假设自动乘上该值。

源码：[行为适配](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/f234477b/src/main/java/cn/howxu/mmcr/internal/api/facade/behavior/BehaviorAdapters.java)、[启动上下文语义](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/f234477b/src/main/java/cn/howxu/mmcr/api/machine/definition/RecipeStartContext.java)。

## 11. runtime 视图、IO 快照与事务

`cn.howxu.mmcr.publicapi.runtime`

### `MachineView`、`RecipeView`、`RecipeExecutionView`

```java
// MachineView
@Nullable Identifier machineId();
BlockPos controllerPos();
boolean formed();
long countStructureBlocks(Block block);
long countStructureBlocks(Identifier blockId);

// RecipeView
Identifier id();
Identifier recipePoolId();
int tickTime();
int priority();
int maxThreads();
boolean cancelRecipeOnPerTickFailure();
boolean parallelized();
boolean allowPartialOutputs();
List<RequirementSpec> requirements();
List<OutputView> outputs();
List<RecipeAdjustmentSpec> modifiers();
Set<Identifier> requiredHostIds();
List<RequirementSpec> runtimeRequirements();
List<RequirementSpec> runtimeRequirements(List<RecipeAdjustmentSpec> extraModifiers);
List<RequirementSpec> runtimeRequirements(List<RecipeAdjustmentSpec> extraModifiers,
        double energyMultiplier, double outputMultiplier);
List<OutputView> runtimeMachineOutputs();
List<OutputView> runtimeMachineOutputs(List<RecipeAdjustmentSpec> extraModifiers);

// RecipeExecutionView
int duration();
List<RequirementSpec> requirements();
List<OutputView> outputs();
```

`RecipeView.priority()` 返回配方搜索优先级，数值越小越先尝试；同优先级时先比较输入需求条目数（不计等级、阶段和环境需求，多者优先），再按配方 ID 升序排列。

`runtimeRequirements` 和 `runtimeMachineOutputs` 生成应用修饰后的执行值；不要将其与原始声明列表混淆。`RecipeExecutionView` 来自启动上下文快照，包含本次回调调整结果。

### `MachineRuntime`：按控制器位置查询 {#machine-runtime}

附属在服务端知道控制器坐标时，可以直接查询机器，不需要进入行为回调，也不需要玩家打开控制器界面。

```java
public static Optional<MachineRuntimeSnapshot> query(ServerLevel level, BlockPos pos);
public static Optional<List<MachinePortSnapshot>> queryPorts(ServerLevel level, BlockPos pos);
public static Optional<MachineIoSnapshot> queryIo(ServerLevel level, BlockPos pos);
```

三个方法都必须在服务端主线程调用，否则抛 `IllegalStateException`。`pos` 是控制器坐标，不是端口坐标。区块未加载、该位置没有控制器或控制器已移除时，返回 `Optional.empty()`，不会主动加载区块。

返回值是查询当时的只读快照，列表不可修改。即使在同一 tick 内，端口存量发生变化后也要重新查询才能读到新值。只看配方进度时用 `query()`，它不读取端口存量。

#### 机器状态与执行通道

```java
public record MachineRuntimeSnapshot(@Nullable Identifier machineId, boolean formed, boolean active,
        boolean redstonePaused, int matchedStage, @Nullable RuntimeFailure failure,
        List<MachineLaneSnapshot> lanes) {}

public record MachineLaneSnapshot(String laneId, @Nullable Identifier recipeId, int tick, int totalTick,
        long parallelism, @Nullable RuntimeFailure failure) {}
```

`formed()` 表示结构是否成型，`active()` 表示机器是否在运行。要判断是否因红石暂停，读 `redstonePaused()`。`matchedStage()` 是匹配到的结构阶段。控制器和各通道分别记录 `failure()`，排查某条配方为何卡住时应查看对应通道。

结构已成型且所在区域已加载时，普通配方机器有一条 `base` 通道，工厂按实际通道返回各自的配方、进度和并行数。空闲通道的 `recipeId()` 为 `null`，进度为零。纯 Tick 机器、未成型机器或结构区域未完整加载的机器返回空通道列表。

```java
// level 为 ServerLevel，controllerPos 为控制器的 BlockPos
MachineRuntime.query(level, controllerPos).ifPresent(machine -> {
    for (var lane : machine.lanes()) {
        if (lane.recipeId() == null) continue;
        System.out.printf("%s: %s %d/%d ticks, x%d%n",
                lane.laneId(), lane.recipeId(), lane.tick(), lane.totalTick(), lane.parallelism());
    }
});
```

#### `queryPorts`：端口与槽位明细

```java
public record MachinePortSnapshot(BlockPos position, IoDirection direction, Identifier type,
        List<String> tags, String unit, boolean readable, List<MachineStorageSnapshot> storages,
        @Nullable HeatState heat) {}

public record MachineStorageSnapshot(int index, @Nullable Identifier resourceId,
        long amount, @Nullable Long capacity) {}
```

端口按绑定顺序返回。每条记录对应一个位置上的一种能力和一个方向，复合端口在同一坐标可能有多条记录。同一次查询中，同方向的共享存储槽位只计一次。

| 查询结果 | 含义 |
| --- | --- |
| `Optional.empty()` | 没有找到已加载的控制器。 |
| `Optional` 中是空列表 | 找到了控制器，但结构未成型、结构区域未完整加载，或没有绑定端口。 |
| `readable() == false` | 该端口无法读取。仍保留位置、方向、能力类型和标签，不能把它当成空仓。 |
| `resourceId() == null` | 空槽或能量存储。`capacity() == null` 则表示容量未知，不是零。 |

物品、流体、化学品和能量从 `storages()` 读取，单位分别为 `item`、`mB`、`mB` 和 `FE`。热量端口的 `storages()` 为空，改从 `heat()` 读取热量（J）、温度和热容。

#### `queryIo`：按资源汇总存量

```java
public record MachineIoSnapshot(List<Total> totals, List<MachinePortSnapshot> heatPorts, boolean complete) {
    public record Total(IoDirection direction, Identifier type, @Nullable Identifier resourceId,
            String unit, long amount, @Nullable Long capacity) {}
}
```

`totals()` 按方向、能力类型和资源 ID 分组，统计实际存量与容量，不模拟还能插入多少资源。空槽按 `null` ID 单独汇总，不把容量加到每种兼容资源上。组内任一槽位容量未知，该组的 `capacity()` 就为 `null`。热量端口单独列在 `heatPorts()` 中。

例如，两个输出罐分别装有 100 mB 和 250 mB 水，另有一个 500 mB 的空罐。水的输出总量是 350 mB，空罐容量单列；输入罐里的水不计入输出。只要有端口不可读，`complete()` 就为 `false`，此时仍可读取其余端口的汇总。空列表也可能得到 `complete() == true`，判断结构是否成型应读 `query()` 的 `formed()`。

源码：[查询入口](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/0b50ac552/src/main/java/cn/howxu/mmcr/publicapi/runtime/MachineRuntime.java)、[通道采集](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/0b50ac552/src/main/java/cn/howxu/mmcr/internal/tile/MachineInspection.java)、[端口去重与汇总](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/0b50ac552/src/main/java/cn/howxu/mmcr/internal/tile/PortInspection.java)、[汇总示例测试](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/0b50ac552/src/test/java/cn/howxu/mmcr/internal/tile/PortInspectionTest.java)。

### `IoSnapshot`

```java
IoSnapshot forTags(Set<String> requiredTags);
List<IoDisplay> displays();
List<ResourceAmount<ItemResource>> itemInputs();
List<ResourceAmount<FluidResource>> fluidInputs();
List<ResourceAmount<Identifier>> chemicalInputs();
long chemicalAmount(Identifier chemicalId);
long chemicalTagAmount(Identifier tagId);
long chemicalOutputCapacity(Identifier chemicalId);
List<HeatState> heatInputs();
List<HeatState> heatOutputs();
long energyInput();
long itemAmount(Ingredient ingredient);
long fluidAmount(FluidIngredient ingredient);
long itemOutputCapacity(ItemStack stack);
long fluidOutputCapacity(FluidStack stack);
long energyOutputCapacity();
Optional<Float> smartInterfaceValue(String name);
Map<String, Float> smartInterfaceValues();

public record ResourceAmount<R>(R resource, long amount) {}
public record HeatState(double heat, double temperature, double heatCapacity) {}
```

IO 快照是能力集合上的只读聚合视图，**不是承诺所有储量永远冻结的深拷贝**。查询仍读取能力存储，不能代替事务预留。`forTags` 只保留包含全部指定标签的能力；空集合不过滤。

`ItemResource`/`FluidResource` 来自 NeoForge transfer 包，数量为 `long`；输出容量查询按给定资源计算可接受量，不等于所有输出槽总空位。化学品视图用 `Identifier`，无需在公共调用代码里依赖 Mekanism 类型。温度以 Kelvin 读取，`heatCapacity` 是热容，不是最大可储热量。

### `IoTransaction`

```java
IoSnapshot view();
IoTransaction addInput(RequirementSpec requirement);
IoTransaction addOutput(RequirementSpec requirement, OutputMode mode);
IoTransaction add(RequirementSpec requirement);
List<RequirementSpec> requirements();
IoSimulation simulate();
IoCommitResult commit();
IoCommitResult commit(Consumer<DataStore.Transaction> writes);
IoCommitResult commitData(Consumer<DataStore.Transaction> writes);
List<OutputAcceptance> outputSimulations();
boolean inputsSatisfied();
boolean energySatisfied();
```

`addInput` 要求 INPUT；`addOutput` 要求 OUTPUT，模式为 null 时按 REQUIRE_FULL；`add` 按流向分派，输出默认要求完整容纳。新输入放在输出之前，新增需求使旧模拟失效。

**提交不会自动模拟。** 必须先 `simulate()`，或者调用会在尚无模拟时触发模拟的 `outputSimulations`/`inputsSatisfied`/`energySatisfied`。输入满足与能量满足两个标志不足以证明全部输出可提交，应同时检查 `failure()` 与输出接受情况。

计划只能提交一次：第一次尝试即消费计划，即使未模拟或失败；再次 commit 返回 unsuccessful，消费后 add/simulate 抛 `IllegalStateException`。成功模拟并不保证提交成功，提交时仍重新验证并由底层事务处理回滚。

`commit(writes)` 与 `commitData(writes)` 都将公共 `DataStore.Transaction` 借给回调，可把存储写入纳入同一次 IO 提交。回调只在提交路径执行；不要留存事务句柄。普通 `DataStore.set` 不会自动加入这个事务，须使用带 transaction 的重载。

```java
machine.tickBehavior(hooks -> hooks.serverTick(context -> {
    DataStore storage = context.dataStorage();
    if (storage == null || !context.isDue(20)) return;

    IoTransaction plan = context.ioPlan()
            .addInput(Requirements.itemInput(Items.IRON_INGOT, 1))
            .addOutput(Requirements.itemOutput(new ItemStack(Items.IRON_NUGGET, 9)),
                    OutputMode.REQUIRE_FULL);
    IoSimulation simulation = plan.simulate();
    if (simulation.failure() != null || !simulation.inputsSatisfied()
            || !simulation.energySatisfied()) return;

    long completed = storage.get("completed").flatMap(DataKey::asLong).orElse(0L);
    IoCommitResult result = plan.commit(transaction ->
            storage.set("completed", DataKey.of(completed + 1L), transaction));
    if (!result.successful()) {
        // 本次 IO 与事务存储写入没有成功提交；下次 tick 创建新计划
    }
}));
```

源码：[公共事务](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/f234477b/src/main/java/cn/howxu/mmcr/publicapi/runtime/IoTransaction.java)、[模拟与一次性提交实现](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/f234477b/src/main/java/cn/howxu/mmcr/api/machine/definition/MachineIoPlan.java)。

### IO 结果与失败诊断

```java
// IoSimulation
boolean inputsSatisfied();
boolean energySatisfied();
List<OutputAcceptance> outputs();
@Nullable RuntimeFailure failure();
// IoCommitResult
boolean successful();
@Nullable RuntimeFailure failure();
// OutputAcceptance
long requested();
long accepted();
OutputFit fit();
public enum OutputFit { FULL, PARTIAL, NONE }
public enum OutputMode { REQUIRE_FULL, ALLOW_PARTIAL }
public enum RecipeFailureMode { RESET, STILL, DECREASE }
public enum FailureSeverity { INFO, BLOCKED, FAILURE }
public enum FailurePhase {
    CAPABILITY_PREPARE, CAPABILITY_COMMIT, REQUIREMENT_PLAN, LEVEL_CHECK, RECIPE_SEARCH,
    RECIPE_LOAD, RECIPE_START, PER_TICK, FINISH, RUNTIME, UNKNOWN
}

// RuntimeFailure
Identifier id();
FailureSeverity severity();
Identifier source();
Map<String, String> details();
@Nullable Identifier reasonId();
@Nullable String reasonTranslationKey();
@Nullable Integer reasonPriority();
List<FailureFrame> trace();
// FailureFrame
Identifier source();
FailurePhase phase();
@Nullable Identifier recipeId();
@Nullable Integer requirementIndex();
```

失败结果可能没有诊断对象（例如未模拟即提交或重复提交），因此 `failure()==null` 不等于 successful。`reasonTranslationKey` 是本地化键。`reasonPriority()` 返回失败原因优先级，没有原因时为 `null`；比较失败原因时**数值越大越优先**，与配方搜索的优先级方向相反。通常先比较原因优先级，再比较候选有效度；配方搜索中两个候选都属于需求规划失败时，先比较需求匹配进度（高者优先），再比较原因优先级，不能认为最大的 `reasonPriority` 总会成为主诊断。

源码：[主诊断选择规则](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/80fd9220075a26a4bb77386a31b83fccc9ec7c3f/src/main/java/cn/howxu/mmcr/api/capability/status/FailureReport.java)。

失败模式 RESET/STILL/DECREASE 分别声明进度重置、保持或回退策略；默认 STILL。

### `OutputView`、`ItemOutputView`、`FluidOutputView`

```java
// OutputView
Identifier kindId();
String serializedId();
float chance();
long amount();
OutputView copy();
OutputView withChance(float chance);
OutputView applyModifiers(List<RecipeAdjustmentSpec> modifiers);
// ItemOutputView extends OutputView
ItemStack stack();
// FluidOutputView extends OutputView
FluidStack stack();
```

堆栈 getter 返回副本。`withChance`/`applyModifiers` 返回新的输出值；扩展输出可只表现为通用 `OutputView`，通过其 `OutputKind.payload` 读类型化载荷。

## 12. 输出工厂与输出转换

`cn.howxu.mmcr.publicapi.recipe`

### `Outputs`

```java
public static <O> OutputView extension(OutputKind<O> kind, O payload);
public static ItemOutputView item(ItemStack stack, float chance);
public static ItemOutputView item(ItemStack stack);
public static FluidOutputView fluid(FluidStack stack, float chance);
public static FluidOutputView fluid(FluidStack stack);
public static RequirementSpec toRequirement(OutputView output, List<String> tags);
public static Optional<RequirementSpec> tryToRequirement(OutputView output, List<String> tags);
public static Optional<OutputView> fromRequirement(RequirementSpec requirement);
public static boolean matchesOutputRequirement(RequirementSpec requirement);
public static boolean matchesOutputRequirement(OutputView output, RequirementSpec requirement);
```

省略概率时为 1。输出转换用于实际执行，不只是 JEI 显示。`toRequirement` 要求注册类型能给出输出需求；不确定转换是否可用时使用 Optional 版本。不是所有 OUTPUT 需求都能还原成展示输出，尤其是逻辑值类需求。

## 13. 需求与输出扩展契约

包：`cn.howxu.mmcr.publicapi.recipe.requirement`、`.recipe`、`.recipe.extension`。

### `RequirementKinds`、`RequirementKind` 与 `RequirementExtension`

```java
// RequirementKinds
public static <R> RequirementKind<R> register(RequirementExtension<R> extension);
// RequirementKind<R>：库生成的类型句柄
Identifier id();
TypePresentation presentation();
Optional<R> payload(RequirementSpec requirement);

// RequirementExtension<R>：用户 SPI
Identifier id();
MapCodec<R> codec();
IoDirection io(R value);
List<String> tags(R value);
R copy(R value);
RequirementExecution<R> execution();
default Set<Identifier> capabilityIds(); // Set.of(id())
default SyncPayloadCodec<R> syncCodec(); // null
default TypePresentation presentation();
```

使用需求类型前注册扩展并保存返回的 kind；随后 `Requirements.extension(kind, payload)` 生成需求。建议在启动初始化时完成注册，并保证两端类型与 Codec 一致。需求和输出扩展适配器直接调用各自 Registry，没有生命周期窗口检查。`payload` 只对相同类型所有权的需求返回值，并调用 `copy` 复制。句柄必须仍是注册表中的规范实例，重复 ID、保留内置 ID 或已失效句柄不能作为替代注册路径。

`codec()` 描述载荷字段，**不要包含保留的 `type` 判别字段**。`copy` 必须为可变载荷制作快照。`capabilityIds` 声明要参与规划的**已有能力族 ID**，注册时快照；默认仅该需求自身 ID。底层还会过滤方向和 tags。这一声明不是能力注册器：若没有实际端口能力，仅注册一个需求 ID 不会凭空产生存储。

### `RequirementExecution`

```java
RequirementPlanSpec plan(R value, PlanningView context);
default R applyModifiers(R value, List<RecipeAdjustmentSpec> modifiers); // 返回 value
default R applyLevelModifiers(R value, double energyMultiplier, double outputMultiplier); // 返回 value
default boolean overlaps(R value, RequirementSpec other); // false
default List<ResourceWakeupSpec<?>> resourceWakeups(R value); // List.of()
default boolean hasFinishReceiver(R value, PlanningView context); // !context.capabilities().isEmpty()
```

[`hasFinishReceiver`](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/3eb7ead4870c5583e988003b4297fce8684427e4/src/main/java/cn/howxu/mmcr/publicapi/recipe/requirement/RequirementExecution.java) 判断这项完成时输出有没有匹配的接收端，不检查剩余空间。旧扩展无需新增实现：默认只看匹配的能力列表是否非空。如果自定义输出按载荷选择接收端，可以覆写此方法；如果 `plan` 委托给另一项需求，也可以用 `context.hasFinishReceiver(那项需求)` 委托给同一处理器。

`plan` 只规划，不直接修改真实资源。若扩展数量受修饰符或等级倍率影响，必须覆写相应方法；默认方法不会自动解释载荷。`overlaps` 声明重叠关系，`resourceWakeups` 声明资源变化后需要重新尝试的条件。

### `OutputKinds`、`OutputKind` 与 `OutputExtension`

```java
// OutputKinds
public static <O> OutputKind<O> register(OutputExtension<O> extension);
// OutputKind<O>：库生成的类型句柄
Identifier id();
String serializedId();
TypePresentation presentation();
Optional<O> payload(OutputView output);

// OutputExtension<O>：用户 SPI
Identifier id();
default String serializedId(); // id().toString()
MapCodec<O> codec();
O copy(O value);
float chance(O value);
default long amount(O value); // 0
O withChance(O value, float chance);
O applyModifiers(O value, List<RecipeAdjustmentSpec> modifiers);
RequirementSpec toRequirement(O value, List<String> tags);
boolean matchesRequirement(RequirementSpec requirement);
default Optional<O> fromRequirement(RequirementSpec requirement); // Optional.empty()
default SyncPayloadCodec<O> syncCodec(); // null
default TypePresentation presentation();
```

`Outputs.extension(kind, payload)` 构造运行输出；配方声明可经 `Outputs.toRequirement` 和 `RecipeDraft.requirement` 提交对应需求，或使用已注册类型的 `CustomIoSpec` 路径。扩展必须把输出转换为真正可执行的 OUTPUT 需求，`matchesRequirement` 必须只匹配其支持的需求；需要反向重建时实现 `fromRequirement`。只提供 Codec 或 JEI 描述不足以让产物提交。

### `SyncPayloadCodec` 与 `TypePresentation`

```java
// SyncPayloadCodec<T>（用户 SPI）
void encode(RegistryFriendlyByteBuf buffer, T value);
T decode(RegistryFriendlyByteBuf buffer);
int maxPayloadSize();
void validate(T value);

public record TypePresentation(String translationKey, String descriptionKey) {}
```

`syncCodec()==null` 时使用底层有界 JSON 同步 Codec；自定义二进制同步必须给出有效大小上限并进行载荷验证，不能使用无限载荷声明。默认需求展示键为 `requirement.<id>` / `requirement.<id>.description`，输出为 `output.<id>` / `output.<id>.description`。两端必须注册一致的类型与同步格式。

源码：[需求扩展](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/f234477b/src/main/java/cn/howxu/mmcr/publicapi/recipe/requirement/RequirementExtension.java)、[输出扩展](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/f234477b/src/main/java/cn/howxu/mmcr/publicapi/recipe/OutputExtension.java)。

### `PlanningView` 与 `RequirementPlanSpec`

```java
// PlanningView：库生成的规划上下文
long requestedParallelism();
int requirementIndex();
boolean allowPartialOutputs();
OutputMode outputMode();
List<CapabilityAccess> capabilities();
ReservationsView reservations();
RequirementPlanSpec plan(RequirementSpec requirement);
default boolean hasFinishReceiver(RequirementSpec requirement);
RequirementPlanSpec prepared(long maxParallelism, List<RecipeOperation> operations);
RequirementPlanSpec deferred(long maxParallelism, OperationPlanner operations, ReservationPlanner reservations);
RequirementPlanSpec blocked(PlanStatus failure);
PlanStatus failure(Identifier id, Identifier source, Map<String, String> details);
OutputSimulationView outputSimulation(long requested, long accepted);

// RequirementPlanSpec
int requirementIndex();
long maxParallelism();
boolean successful();
Optional<PlanStatus> failure();
// PlanStatus
Identifier id();
Identifier source();
Map<String, String> details();
// OutputSimulationView
long requested();
long accepted();
Fit fit();
enum Fit { NONE, PARTIAL, FULL }
```

库提供的 [`PlanningView.hasFinishReceiver(requirement)`](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/3eb7ead4870c5583e988003b4297fce8684427e4/src/main/java/cn/howxu/mmcr/publicapi/recipe/extension/PlanningView.java) 与 `plan(requirement)` 使用同一组端口和预留状态，按需求的方向和标签筛选后，交给该需求的处理器判断。返回 `true` 只表示有接收端，不保证此刻能提交输出。接口本身的默认实现是 `!capabilities().isEmpty()`。

`plan(requirement)` 可委托已有注册需求处理器。`prepared` 给出已备好的事务操作，`deferred` 在最终并行度确定后创建操作和预留，`blocked` 返回失败。规划结果包含原始 requirement 索引，便于追踪失败。

### `CapabilityAccess`、`ResourceStore` 与 `LongStore`

```java
// CapabilityAccess：已有能力的只读元数据/操作准备句柄
Identifier kindId();
Set<IoDirection> directions();
int outputPriority();
<R> Optional<ResourceStore<R>> resources(Class<R> type);
Optional<LongStore> longValues();
boolean supportsLargeStacks();
<R> RecipeOperation prepareResources(IoDirection io, long parallelism, List<ResourceAction<R>> actions);
RecipeOperation prepareValue(IoDirection io, long parallelism, long amount, boolean insert);
RecipeOperation prepareSmartValue(IoDirection io, long parallelism, String interfaceType, float value);

// ResourceStore<R>：只读存储视图
Class<R> resourceType();
int size();
@Nullable R resource(int slot);
long amount(int slot);
long capacity(int slot, @Nullable R resource);
boolean isValid(int slot, R resource);
// LongStore
long amount();
long capacity();
long transferLimit();

public record ResourceAction<R>(int slot, R resource, long amount, boolean insert) {}
```

`outputPriority()` 是能力的输出分配优先级，**数值越大，越先尝试向该能力输出**；例如 `10` 先于 `0`。优先级相同则保持传入能力列表的原有顺序。它不影响输入提取顺序，也不是配方选择优先级。

源码：[输出能力排序](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/80fd9220075a26a4bb77386a31b83fccc9ec7c3f/src/main/java/cn/howxu/mmcr/api/recipe/requirement/RequirementHandlerSupport.java)。

`ResourceStore`/`LongStore` 不是可自行实现后注册端口的公共 SPI。`prepareValue` 的 amount 是**已按并行度缩放的总量**，不要再乘一次 parallelism；资源 action 描述指定槽位的插入/提取。资源类型来自能力声明，先用 Optional 检查匹配。

### `ReservationsView`

```java
<R> @Nullable R resource(ResourceStore<R> storage, int slot);
long amount(ResourceStore<?> storage, int slot);
<R> boolean reserveExtract(ResourceStore<R> storage, int slot, R resource, long amount);
<R> boolean reserveInsert(ResourceStore<R> storage, int slot, R resource, long amount);
<R> long outputAvailable(ResourceStore<R> storage, R key, long capacity);
<R> boolean reserveOutput(ResourceStore<R> storage, R key, long amount);
long valueAvailable(LongStore storage, boolean insert);
boolean reserveValue(LongStore storage, long amount, boolean insert);
boolean reserveValueTotal(LongStore storage, long amount, boolean insert);
```

读取和预留同一规划过程中的逻辑库存，防止多个需求重复使用同一资源或输出空间。成功预留不等于已经修改真实存储；实际变化必须由事务操作提交。

- `reserveOutput` **不检查输出容量**，只累计正数预留量并防止 `long` 加法溢出。调用方必须先用 `outputAvailable(storage, key, capacity)` 检查足够空间，再登记预留；`capacity` 是调用方计算的非负可用容量基线，不是由该方法读取的槽位容量。同一存储预留身份与 key 共用账目。
- `insert=true` 表示向存储插入（输出），`false` 表示从存储提取（输入）。`valueAvailable` 返回扣除已有预留后的容量空间或库存，不包含 `transferLimit` 限制。
- `reserveValue` 检查可用量及本次 `amount <= transferLimit()`；`reserveValueTotal` 仍检查可用量和记账溢出，但**跳过单次传输上限检查**。用于并行总量时，调用方必须自行约束 `amount <= transferLimit() × parallelism`，并安全计算已缩放总量，不能借此绕过实际操作的传输限制。

最小预留示例（可放入扩展类；参数中的存储与预留视图由 MMCR 提供）：

```java
import cn.howxu.mmcr.publicapi.recipe.extension.LongStore;
import cn.howxu.mmcr.publicapi.recipe.extension.ReservationsView;
import cn.howxu.mmcr.publicapi.recipe.extension.ResourceStore;

static <R> boolean reserveOutputSpace(ReservationsView reservations,
        ResourceStore<R> storage, R key, long capacity, long amount) {
    return amount > 0L
            && reservations.outputAvailable(storage, key, capacity) >= amount
            && reservations.reserveOutput(storage, key, amount);
}

static boolean reserveParallelValue(ReservationsView reservations,
        LongStore storage, long perBatch, long parallelism, boolean insert) {
    if (perBatch <= 0L || parallelism <= 0L) return false;
    long total = Math.multiplyExact(perBatch, parallelism);
    long scaledLimit = Math.multiplyExact(storage.transferLimit(), parallelism);
    return total <= scaledLimit
            && reservations.reserveValueTotal(storage, total, insert);
}
```

例中 `Math.multiplyExact` 在乘法溢出时抛 `ArithmeticException`，不会登记溢出的数量。输出 key 必须非 null，并与其他输出预留使用一致的资源键；`capacity` 必须非负。这些方法只完成规划记账；后续仍需准备并提交对应事务操作，向 `prepareValue` 传入 `total` 时不要再乘并行度。

### 事务操作与延迟规划 SPI

```java
// RecipeOperation
OperationResult commit(TransactionContext transaction);
default RecipeOperation forParallelism(long parallelism); // null
// OperationPlanner
OperationBatch create(long parallelism, ReservationsView reservations);
// ReservationPlanner
ReservationCheck reserve(long parallelism, ReservationsView reservations);

public record OperationResult(boolean success, PlanStatus failure) {
    public static OperationResult successful();
    public static OperationResult failure(PlanStatus failure);
}
public record OperationBatch(List<RecipeOperation> operations,
        @Nullable PlanStatus failure, @Nullable OutputSimulationView outputSimulation) {
    public OperationBatch(List<RecipeOperation> operations, @Nullable PlanStatus failure);
}
public record ReservationCheck(@Nullable PlanStatus failure,
        @Nullable OutputSimulationView outputSimulation) {}
```

`TransactionContext` 是 `net.neoforged.neoforge.transfer.transaction.TransactionContext`。外部资源操作须参加 MMCR 提供的事务，确保失败时可回滚。默认 `forParallelism` 返回 null，表示预备 lambda **不支持重缩放**；要么明确实现重缩放，要么用 `deferred` 在最终并行度生成操作，不能重用固定数量操作冒充任意并行度。

### 资源唤醒契约

```java
public record ResourceWakeupSpec<T>(Set<Identifier> failureReasonIds, Reason reason,
        Class<T> resourceType, Predicate<ResourceChangeView<T>> matcher) {
    public enum Reason { INPUT_AVAILABLE, ENERGY_AVAILABLE, OUTPUT_CAPACITY }
}
// ResourceChangeView<T>
T resource();
ResourceWakeupSpec.Reason reason();
```

按失败原因、变化种类和资源类型匹配唤醒；不同资源类不会交给 matcher。能量等标量信号的资源类型是能力族 `Identifier`，物品/流体保留平台资源类型。没有声明时默认不提供扩展资源唤醒规则。这仍是已有资源变化的观察契约，不是能力底层实现的替代品。

## 14. data 数据与仓库

`cn.howxu.mmcr.publicapi.data`

### `DataKind` 与 `DataKey`

```java
public enum DataKind {
    BOOLEAN, STRING, BYTE, SHORT, INT, LONG, FLOAT, DOUBLE, BIG_INTEGER, BIG_DECIMAL, LIST, MAP
}

// DataKey 静态工厂
static DataKey of(boolean value);
static DataKey of(String value);
static DataKey of(byte value);
static DataKey of(short value);
static DataKey of(int value);
static DataKey of(long value);
static DataKey of(float value);
static DataKey of(double value);
static DataKey of(BigInteger value);
static DataKey of(BigDecimal value);
static DataKey list(List<DataKey> values);
static DataKey map(Map<String, DataKey> values);
// DataKey 访问器
DataKind type();
Optional<Boolean> asBoolean();
Optional<String> asString();
Optional<Byte> asByte();
Optional<Short> asShort();
Optional<Integer> asInt();
Optional<Long> asLong();
Optional<Float> asFloat();
Optional<Double> asDouble();
Optional<BigInteger> asBigInteger();
Optional<BigDecimal> asBigDecimal();
Optional<List<DataKey>> asList();
Optional<Map<String, DataKey>> asMap();
boolean booleanValue();
String stringValue();
byte byteValue();
short shortValue();
int intValue();
long longValue();
float floatValue();
double doubleValue();
BigInteger bigIntegerValue();
BigDecimal bigDecimalValue();
```

虽然名为 `DataKey`，它包装的是**值**，存储键仍为 `String`。数字类型区分精确种类，`of(1)` 是 INT、`of(1L)` 是 LONG；Optional getter 类型不符返回空，不进行随意数字强转。确定类型后才使用直接 getter，类型不符抛 `IllegalStateException`。浮点值须有限，字符串/大数/集合元素不得 null，map 键不得空白。集合工厂生成只读值，不能通过修改原始 map/list 改写已存储值。

### `DataStore` 与 `DataStore.Transaction`

```java
Optional<DataKey> get(String key);
boolean contains(String key);
Map<String, DataKey> values();
void set(String key, DataKey value);
boolean set(String key, DataKey value, DataStore.Transaction transaction);
Optional<DataKey> remove(String key);

// DataStore.Transaction
TransactionContext context();
```

活跃运行存储由 MMCR 提供。`values()` 返回映射快照，普通 set/remove **立即执行**，不主动登记事务快照，也没有事务一致性保证；带事务 set 参加提供的 IO 事务并可回滚。底层快照保存整张 Map，登记快照后混入的普通写入/删除也可能被整表恢复覆盖，不能据此推断逐键回滚界限。其返回 `false` 表示值未变化，不是事务失败。公共接口没有带事务的 remove 重载。

`Transaction` 只在提交回调内有效。`context()` 暴露共用 NeoForge 事务给外部预留操作；不要保存、关闭它，也不要另开一个根事务代替它。

```java
DataStore store = context.dataStorage();
if (store != null) {
    long count = store.get("completed").flatMap(DataKey::asLong).orElse(0L);
    store.set("completed", DataKey.of(count + 1L)); // 即时写入，非 IO 事务
}
```

### `Repository`、`Reservation`、`RepositoryContext`、`RepositoryRequest`

```java
// Repository（用户 SPI）
Identifier id();
RepositoryRequest request(RepositoryContext context);
// Reservation（用户 SPI）
boolean commit(DataStore.Transaction transaction);
void cancel();

public record RepositoryContext(Identifier machineId, BlockPos controllerPos,
        String key, DataKind requestedType) {}
public record RepositoryRequest(Identifier repositoryId, BlockPos controllerPos, String key,
        DataKind requestedType, DataKey requestedValue, Optional<Reservation> reservation) {
    public RepositoryRequest(Identifier id, BlockPos pos, String key, DataKind kind, DataKey value);
    public static RepositoryRequest available(Identifier id, BlockPos pos, String key,
            DataKind kind, DataKey value, Reservation reservation);
    public static RepositoryRequest unavailable(Identifier id, BlockPos pos, String key,
            DataKind kind, DataKey value);
}
```

record 自带同名字段访问器。上下文/结果要求非空 ID、位置和类型，键不得空白；位置归一化为 immutable。结果 `requestedValue.type()` 必须等于 requestedType。`available` 带预留，`unavailable` 仍保留请求值但没有预留；五参数构造器同样无预留。

仓库契约支持外部实现读取和预留，但当前公共包没有独立的全局仓库注册入口。不能据此编造 `Repositories.register`。外部预留提交须使用共享事务，失败/放弃时释放预留。

源码：[数据存储契约](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/f234477b/src/main/java/cn/howxu/mmcr/publicapi/data/DataStore.java)、[仓库结果校验](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/f234477b/src/main/java/cn/howxu/mmcr/publicapi/data/RepositoryRequest.java)。

## 15. network 排队请求

`cn.howxu.mmcr.publicapi.network`

### `NetworkSettings`

```java
static NetworkSettings of(int maxCount, int maxConnections, Set<Identifier> allowedMachineIds);
static NetworkSettings disabled();
int maxCount();
int maxConnections();
Set<Identifier> allowedMachineIds();
NetworkSettings withAllowedMachine(Identifier machineId);
```

`disabled()` 为 0 个接口、0 个连接、空白名单；数量上限不能负。机器配置通过 `networkInterface` 加 `allowNetworkMachine` 设置，并在 `MachineSpec.networkInterface()` 中读取。

### `NodeView`、`NetworkPortView`、`RequestPayload`、`RequestDetails`

```java
// NodeView
static NodeView of(Identifier type, long hash);
Identifier type();
long hash();
// NetworkPortView
BlockPos position();
List<NodeView> connections();
// RequestPayload
static RequestPayload of(Map<String, DataKey> values);
Map<String, DataKey> values();
Optional<DataKey> get(String key);
// RequestDetails
Identifier requestId();
NodeView peer();
```

节点用机器类型 ID 与实例身份 hash 定位。不要把 hash 当坐标或可自行推断的拓扑地址。端口只能从运行上下文枚举取得；`NodeView.of` 可以构造已知身份，但不能绕过连接校验。

请求体为不可变的字符串键→DataKey 值映射，键不得空白，值不得 null。`RequestDetails.peer()` 在接收处理时标识发送方，失败处理中表示请求的对端目标。

### `Networks`

```java
public static List<NetworkPortView> interfaces(MachineContext context);
public static void sendRequest(NetworkPortView source, NodeView target,
        Identifier requestId, RequestPayload body);
```

枚举当前已成型机器的可用网络接口；缺失控制器/结构或未加载接口不会产生可用句柄。发送将请求放入服务端队列，不同步返回处理结果；目标必须在 source 的连接表中，不相连时直接抛 `IllegalArgumentException`，不走派发失败回调。入队后的结构、hash、白名单、区块和处理器检查可能使请求失败。

```java
if (context.isDue(20)) {
    for (NetworkPortView port : Networks.interfaces(context)) {
        for (NodeView target : port.connections()) {
            Networks.sendRequest(port, target,
                    Identifier.fromNamespaceAndPath("my_mod", "report_power"),
                    RequestPayload.of(Map.of("power", DataKey.of(20.0D))));
        }
    }
}
```

### `RequestHandler`、`FailureHandler`、`RequestFailure`

```java
// RequestHandler（用户函数式接口）
void process(RequestPayload body, RequestDetails request,
        @Nullable DataStore senderStorage, @Nullable DataStore receiverStorage);
// FailureHandler（用户函数式接口）
void fail(RequestPayload body, RequestDetails request,
        @Nullable DataStore senderStorage, RequestFailure reason);

public enum RequestFailure {
    SOURCE_INTERFACE_MISSING, TARGET_INTERFACE_MISSING, TARGET_CHUNK_UNLOADED, CONNECTION_MISSING,
    SOURCE_STRUCTURE_INVALID, TARGET_STRUCTURE_INVALID, HASH_MISMATCH, ALLOWLIST_REJECTED,
    TARGET_HANDLER_MISSING, UNREACHABLE
}
```

两个存储参数都可为 null，先判空。处理器由 `MachineDraft.requestProcess`/`requestFailed` 注册，重复 ID 被拒绝。回调写入**不隐式具有事务性**；若处理异常，不应假设之前的普通存储写入自动回滚。

```java
Identifier report = Identifier.fromNamespaceAndPath("my_mod", "report_power");
machine.networkInterface(1, 4)
        .allowNetworkMachine(Identifier.fromNamespaceAndPath("my_mod", "producer"))
        .requestProcess(report, (body, request, sender, receiver) -> {
            if (receiver == null) return;
            double power = body.get("power").flatMap(DataKey::asDouble).orElse(0D);
            receiver.set("power_" + request.peer().hash(), DataKey.of(power));
        })
        .requestFailed(report, (body, request, sender, reason) -> {
            if (sender != null) sender.set("last_failure", DataKey.of(reason.name()));
        });
```

源/目标接口缺失、区块未加载、连接缺失、结构失效、身份不匹配、白名单拒绝、目标处理器缺失和不可达分别对应枚举值。白名单与网络接口能力是不同配置，应配置实际通信双方允许的机器类型。

源码：[公共网络入口](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/f234477b/src/main/java/cn/howxu/mmcr/publicapi/network/Networks.java)、[网络适配](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/f234477b/src/main/java/cn/howxu/mmcr/internal/api/facade/network/NetworkAdapters.java)。

## 16. presentation 控制器文本与 Jade

`cn.howxu.mmcr.publicapi.presentation`

### `ControllerText` 与 `TextScope`

```java
public enum TextScope { CONTROLLER, OPERATION }
void append(TextScope scope, Identifier lineId, Component text);
void appendAfter(TextScope scope, Identifier lineId, Identifier afterLineId, Component text);
void replace(Identifier lineId, Component text);
void remove(TextScope scope, Identifier lineId);
void clear(TextScope scope);
```

文本使用稳定、带命名空间的 lineId 管理；CONTROLLER 为控制器级文本，OPERATION 为操作文本。`appendAfter` 仅相对同 scope 的已存在行插入，缺失或跨 scope 的引用是 no-op。`replace` 无 scope 参数，排队等待控制器处理器结束后的 flush，**不是立刻更改当前快照**；不要写成不存在的 `replace(scope, ...)`。通过 `Component.translatable` 保留本地化。

### `ControllerTexts`、`ControllerTextHandler`、`ControllerTextContext`

```java
// ControllerTexts
public static ControllerTexts.Registration register(Identifier machineId, ControllerTextHandler handler);
// ControllerTexts.Registration
void unregister();
// ControllerTextHandler（用户 SPI）
void apply(ControllerTextContext context);
// ControllerTextContext
Identifier machineId();
BlockPos controllerPos();
ControllerText screenText();
```

注册特定机器的文本处理器，返回可注销句柄。此上下文只提供机器 ID、位置和文本出口，没有服务器世界、数据存储或可变控制器实体；需要运行数据时应在行为上下文中更新文本。

```java
ControllerTexts.Registration registration = ControllerTexts.register(MACHINE, context ->
        context.screenText().append(TextScope.CONTROLLER,
                Identifier.fromNamespaceAndPath("my_mod", "hint"),
                Component.translatable("screen.my_mod.hint")));
// 需要撤销时 registration.unregister()
```

### `JadeText`

```java
void append(Identifier lineId, Component text);
void appendAfter(Identifier lineId, Identifier afterLineId, Component text);
void replace(Identifier lineId, Component text);
void remove(Identifier lineId);
void clear();
```

由 `MachineContext.jadeText()` 取得，行 ID 用于更新/移除，而不是在每个 tick 无标识地重复添加字符串。Jade 文本无 scope 参数。

### `IoDisplay` 与 `DisplayStackView`

```java
// IoDisplay
String label();
String value();
String unit();
Optional<DisplayStackView> icon();
// DisplayStackView
ItemStack stack();
```

从 `IoSnapshot.displays()` 读取能力展示条目。icon 可缺失；展示堆栈是副本。label/value/unit 是展示数据，不是执行需求或资源句柄。

## 17. 客户端 rendering

`cn.howxu.mmcr.publicapi.client.render`, 事件在 `.event`

### `RegisterControllerRenderersEvent` 与 `RendererRegistrar`

```java
// RegisterControllerRenderersEvent extends Event
public RegisterControllerRenderersEvent(Collection<Identifier> machineIds);
public RendererRegistrar registrar();
public void register(Identifier machineId, ControllerRenderer renderer);
public Map<Identifier, ControllerRenderer> renderers();
// RendererRegistrar
void register(Identifier machineId, ControllerRenderer renderer);
Map<Identifier, ControllerRenderer> renderers();
```

客户端窗口注册每机器渲染器；机器 ID 必须存在，重复/窗口关闭会被拒绝。仅在客户端初始化订阅此事件，避免专用服务器加载渲染类。渲染器注册不是替换机器基础控制器定义。

### `ControllerRenderer`

```java
void render(ControllerRenderContext context, PoseStack poses,
        SubmitNodeCollector nodes, CameraRenderState camera);
default boolean shouldRenderOffScreen(); // false
default int getViewDistance(); // 64
```

Minecraft 26.1.2 使用提交节点渲染路径。`PoseStack` 来自 `com.mojang.blaze3d.vertex`，`SubmitNodeCollector` 来自 `net.minecraft.client.renderer`，`CameraRenderState` 来自 `net.minecraft.client.renderer.state.level`。不要套用旧的 MultiBufferSource 参数示例。默认只在视野内渲染、视距 64。

### `ControllerRenderContext`

```java
BlockPos controllerPos();
Identifier machineId();
@Nullable Direction facing();
ControllerRenderContext.StructureView structure();
ControllerRenderContext.CraftingView crafting();
Map<String, DataKey> dataStorageValues();
int lightCoords();
float partialTick();

// ControllerRenderContext.StructureView
boolean formed();
boolean structureAreaLoaded();
int matchedStage();
// ControllerRenderContext.CraftingView
@Nullable Identifier recipeId();
ControllerRenderContext.Status status();
String statusMessage();
@Nullable RuntimeFailure failure();
int tick();
int totalTick();
long parallelism();
long maxParallelism();
enum Status { IDLE, CRAFTING, MISSING_STRUCTURE, CHUNK_UNLOADED, NO_RECIPE, PAUSED }
```

渲染回调只收到 MMCR 发布的渲染安全只读状态，没有服务器世界或可变存储。`statusMessage` 是翻译键；`recipeId`/`failure`/`facing` 可缺失。渲染时只能读取 `dataStorageValues()`，不能通过它修改服务端数据。

```java
event.register(MACHINE, new ControllerRenderer() {
    @Override
    public void render(ControllerRenderContext context, PoseStack poses,
            SubmitNodeCollector nodes, CameraRenderState camera) {
        if (!context.structure().formed()) return;
        poses.pushPose();
        try {
            // 根据 crafting() / dataStorageValues() 计算动画并提交渲染节点
        } finally {
            poses.popPose();
        }
    }
});
```

源码：[渲染签名](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/f234477b/src/main/java/cn/howxu/mmcr/publicapi/client/render/ControllerRenderer.java)、[已发布状态视图](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/f234477b/src/main/java/cn/howxu/mmcr/publicapi/client/render/ControllerRenderContext.java)。

18. JEI 工作台、配方说明与页面布局

工作台与配方说明事件位于 `cn.howxu.mmcr.publicapi.event`；布局事件与尺寸枚举位于 `cn.howxu.mmcr.publicapi.client.jei`。

### `RegisterJeiWorkstationsEvent` 与 `WorkstationRegistrar`

```java
// RegisterJeiWorkstationsEvent extends Event
public RegisterJeiWorkstationsEvent();
public WorkstationRegistrar registrar();
public void addRecipePoolWorkstation(Identifier poolId, Identifier itemId);
public void addRecipePoolWorkstation(Identifier poolId, ItemLike workstation);
public void addRecipePoolWorkstation(Identifier poolId, ItemStack workstation);
public void addMachineWorkstation(Identifier machineId, Identifier recipeTypeId);
public List<Workstation> entries();
// WorkstationRegistrar
void addRecipePoolWorkstation(Identifier poolId, Identifier itemId);
void addRecipePoolWorkstation(Identifier poolId, ItemLike workstation);
void addRecipePoolWorkstation(Identifier poolId, ItemStack workstation);
void addMachineWorkstation(Identifier machineId, Identifier recipeTypeId);
List<Workstation> entries();
```

配方池工作台绑定物品 ID 或带组件堆栈；机器工作台将机器控制器关联到指定 JEI recipe type ID。第二个 ID 不是机器 ID，也不能未经核对就认为与任意配方池 ID 相同。`ItemLike` 来自 Minecraft。

### `Workstation`

```java
// Workstation：库生成的基础接口，无方法
// Workstation.RecipePoolItem extends Workstation
Identifier recipePoolId();
Identifier itemId();
// Workstation.RecipePoolStack extends Workstation
Identifier recipePoolId();
ItemStack workstation();
// Workstation.Machine extends Workstation
Identifier machineId();
Identifier recipeTypeId();
```

根据具体子接口读取关联；堆栈 getter 返回副本，不能通过更改它调整已注册工作台。

### JEI 配方池布局 {#jei-recipe-layouts}

客户端在 JEI 注册机器配方分类时，通过 `NeoForge.EVENT_BUS` 发布 [`RegisterJeiRecipeLayoutsEvent`](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/35abcd1e403de23405c337444be62bdc275e3886/src/main/java/cn/howxu/mmcr/publicapi/client/jei/RegisterJeiRecipeLayoutsEvent.java)。传入服务端配方的 **配方池 ID**（`recipe_pool`），整池配方共用所选布局。
```java
// RegisterJeiRecipeLayoutsEvent
public void setCategoryForRecipePool(Identifier poolId, RecipeLayoutSize size);
public void setCategoryForRecipePool(Identifier poolId, String size);
public void setCategoryForRecipePool(String poolId, RecipeLayoutSize size);
public void setCategoryForRecipePool(String poolId, String size);

// RecipeLayoutSize：SMALL、MEDIUM、BIG
public static RecipeLayoutSize parse(String value);
```

[`SMALL` 和 `MEDIUM`](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/35abcd1e403de23405c337444be62bdc275e3886/src/main/java/cn/howxu/mmcr/compat/jei/recipe/layout/FixedRecipeLayout.java) 分别采用固定的 168 × 71 和 168 × 110 布局；`BIG` 随 GUI 缩放调整布局。[尺寸字符串](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/35abcd1e403de23405c337444be62bdc275e3886/src/main/java/cn/howxu/mmcr/publicapi/client/jei/RecipeLayoutSize.java)不区分大小写；未知值抛出 `IllegalArgumentException`。未指定的池使用玩家的客户端配置 `jei.recipe_layout`，默认 `MEDIUM`。同一池在一次注册中以最后一次赋值为准；Java 与 KubeJS 按监听器实际执行顺序生效，脚本不一定覆盖 Java。

例如，在仅客户端加载的订阅类中把内置高炉配方池设为大布局：

```java
@EventBusSubscriber(value = Dist.CLIENT)
public final class JeiRecipeLayoutsExample {
    @SubscribeEvent
    public static void registerLayouts(RegisterJeiRecipeLayoutsEvent event) {
        event.setCategoryForRecipePool("mmcr:blast_furnace", RecipeLayoutSize.BIG);
    }
}
```

完整导入见[上游 Java 示例](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/35abcd1e403de23405c337444be62bdc275e3886/src/main/java/org/nibelungorum/client/JeiRecipeLayoutExamples.java)；覆盖顺序与配置回退见[布局收集实现](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/35abcd1e403de23405c337444be62bdc275e3886/src/main/java/cn/howxu/mmcr/internal/client/JeiRecipeLayouts.java)。

### `RegisterJeiRecipeInformationEvent` 与 `RecipeInformationRegistrar`

```java
// RegisterJeiRecipeInformationEvent extends Event
public RegisterJeiRecipeInformationEvent();
public RecipeInformationRegistrar registrar();
public void registerRecipePool(Identifier id, String translationKey, Object... arguments);
public void registerRecipe(Identifier id, String translationKey, Object... arguments);
public List<RecipeInformation> entries();
// RecipeInformationRegistrar
void registerRecipePool(Identifier id, String translationKey, Object... arguments);
void registerRecipe(Identifier id, String translationKey, Object... arguments);
List<RecipeInformation> entries();
```

注册整池说明或单配方说明，参数作为本地化参数而非 Java 格式化字符串拼接。客户端 JEI 注册窗口结束后不能追加。

### `RecipeInformation`

```java
enum Target { RECIPE_POOL, RECIPE }
Target target();
Identifier targetId();
String translationKey();
List<Object> arguments();
Component component();
```

返回说明目标与本地化数据；组件与可变参数在公共边界按实现复制处理。

```java
static void workstations(RegisterJeiWorkstationsEvent event) {
    event.addRecipePoolWorkstation(Identifier.fromNamespaceAndPath("my_mod", "shared_pool"),
            Items.IRON_BLOCK);
}
static void information(RegisterJeiRecipeInformationEvent event) {
    event.registerRecipePool(Identifier.fromNamespaceAndPath("my_mod", "shared_pool"),
            "jei.my_mod.shared_pool.info", 40);
}
```

这些事件在 JEI 集成收集阶段发布，不是通用机器定义 Provider 的附加方法。注册返回列表只用于查看条目，不表示 JEI 已经完成解析和渲染。

## 19. 完整控制器 UI {#controller-ui}

协议与快照位于 `cn.howxu.mmcr.publicapi.ui`，客户端接入位于 `cn.howxu.mmcr.publicapi.client.ui`，注册事件位于 `.event`。

此扩展允许为一台机器注册完整的控制器屏幕。MMCR 管理原菜单、会话身份、状态同步与请求传输；附属 Mod 提供屏幕、纯数据 Codec 和服务端业务回调。可以使用原生 Minecraft UI 或 Modern UI 等框架，公共接口不依赖 Modern UI 的控件类型。接入示例见 [UI 测试机器](../JavaAPI/ui-test-machine)。

### 注册事件与窗口

```java
// event.RegisterControllerUiProtocolsEvent extends Event implements IModBusEvent
public RegisterControllerUiProtocolsEvent(Collection<Identifier> machineIds);
public UiProtocolRegistrar registrar();

// ui.UiProtocolRegistrar
<Q, R> void request(Identifier machineId, UiRequestType<Q, R> type,
        UiRequestHandler<Q, R> handler);
<T> void state(Identifier machineId, UiStateType<T> type, UiStateProvider<T> provider);

// event.RegisterControllerUisEvent extends Event implements IModBusEvent
public RegisterControllerUisEvent(Collection<Identifier> machineIds);
public RegisterControllerUisEvent.Registrar registrar();
public void register(Identifier machineId, ControllerUiFactory factory);

// event.RegisterControllerUisEvent.Registrar
void register(Identifier machineId, ControllerUiFactory factory);
```

两个事件均通过 **Mod 事件总线**发布：

| 事件 | 发布阶段与侧别 | 注册内容 |
| --- | --- | --- |
| `RegisterControllerUiProtocolsEvent` | 网络 payload 注册阶段，客户端与服务端均收集。 | 机器 ID 对应的请求处理器与状态提供器。 |
| `RegisterControllerUisEvent` | 客户端菜单屏幕注册阶段，仅客户端。 | 每个已知物理机器 ID 的完整屏幕工厂。 |

机器必须先完成定义注册。事件分发结束后注册器冻结，即使监听器抛异常也会关闭窗口；保留事件或注册器不能延迟追加。未知机器、重复注册、窗口关闭后写入等拒绝通过公共层抛出 `RegistrationException`。公开构造器不表示附属 Mod 可以自行发布一个事件来替换生产注册结果。

请求与状态共享同一台机器的协议 ID 空间，每台机器最多注册 64 项。相同协议 ID 可供多台机器使用，但必须复用相同版本及 Codec 实例；不能把同一个 ID 同时作为请求和状态，也不能用不同 Codec 静默覆盖已有声明。建议将类型描述符与 Codec 定义为共享静态常量，并在两端注册一致的定义。

客户端屏幕工厂按物理机器 ID 路由，不按配方池或运行通道注册。未注册工厂时使用默认屏幕；工厂抛出 `RuntimeException`、返回的屏幕没有实现 `MenuAccess` 或绑定了错误菜单时，运行时记录错误、恢复玩家背包可见性并回退到默认屏幕。

### `UiRequestType<Q, R>` 与 `UiStateType<T>`

```java
// UiRequestType<Q, R>：Q 为请求体，R 为成功响应体
static <Q, R> UiRequestType<Q, R> of(Identifier id, int version,
        StreamCodec<RegistryFriendlyByteBuf, Q> requestCodec,
        StreamCodec<RegistryFriendlyByteBuf, R> responseCodec);
Identifier id();
int version();

// UiStateType<T>：T 为自定义状态快照
static <T> UiStateType<T> of(Identifier id, int version,
        StreamCodec<RegistryFriendlyByteBuf, T> codec);
Identifier id();
int version();
```

这些描述符由 MMCR 工厂创建，不能自行实现。`version` 必须为正数；ID 与 Codec 不得为 null。`StreamCodec` 和 `RegistryFriendlyByteBuf` 分别来自 Minecraft 的 `net.minecraft.network.codec` 与 `net.minecraft.network`。

Codec 只处理协议数据，不读取 Minecraft 实例、玩家、世界或可变菜单。客户端 `request` 会在返回前编码并冻结请求体，因此 Codec 可能在调用者所在的 UI 线程执行；不要把服务端上下文或客户端控件放进载荷。协议版本应随不兼容的载荷变化更新。

### `UiRequestHandler<Q, R>`、`UiServerContext` 与 `UiStateProvider<T>`

```java
// UiRequestHandler<Q, R>
UiResult<R> handle(UiServerContext context, Q request);

// UiServerContext
ServerPlayer player();
MachineContext machine();
Optional<String> laneId();

// UiStateProvider<T>
long revision(UiServerContext context);
T snapshot(UiServerContext context);
```

请求处理器同步运行于服务端线程。`machine()` 是公共 `MachineContext`，`machine().dataStorage()` 仍可能为 null；`laneId()` 表示请求可选的执行通道。不要保存上下文供异步世界访问。普通存储写入立即生效，回调异常不会自动回滚已执行的写入或任意世界副作用。

状态提供器用于发布**最新值**，不是每次请求都必须收到的响应。`revision` 必须非负，在同一个会话内随状态变化单调递增；首次采集及修订号变化时调用 `snapshot`。状态变了却不更新修订号，不会触发新快照；客户端会忽略旧修订号。两次回调应读取同一份权威状态，自定义状态与基础 UI 快照使用各自的修订号。

服务端在当前有效的菜单会话中采集状态；提供器 / 编码失败会记录诊断，不会把错误值推送为新状态。一次失败的修订号不会持续重试，修复状态后应推进修订号。

### `UiResult<R>`

```java
enum Status {
    SUCCESS, REJECTED, UNSUPPORTED, VERSION_MISMATCH, INVALID_REQUEST,
    CLOSED, TIMEOUT, BUSY, HANDLER_FAILED
}
static <R> UiResult<R> success(R value);
static <R> UiResult<R> reject(Component reason);
Status status();
Optional<R> value();
Optional<Component> message();
```

处理器使用 `success` 返回非 null 的成功响应，或用 `reject` 返回非 null 的拒绝原因；其他状态由运行时产生。只有 `SUCCESS` 包含 `value()`，其他状态为空。拒绝消息按公共边界复制，建议使用 `Component.translatable`。

| 状态 | 含义 |
| --- | --- |
| `SUCCESS` | 服务端处理成功，带有响应体。 |
| `REJECTED` | 业务处理器主动拒绝，通常带原因。 |
| `UNSUPPORTED` | 当前机器 / 会话不支持该协议。 |
| `VERSION_MISMATCH` | 请求版本与服务端协议版本不一致。 |
| `INVALID_REQUEST` | 请求数据无效、编码 / 解码失败、快照尚未就绪或通道无效。 |
| `CLOSED` | 请求所属菜单会话已关闭或失效。 |
| `TIMEOUT` | 等待响应超时。 |
| `BUSY` | 待处理请求已达到运行时限额。 |
| `HANDLER_FAILED` | 处理、响应编码或传输路径失败。 |

成功响应是请求反馈，不会代替基础快照或自定义状态流。需要显示机器当前数值时，以服务端同步的状态为准，不要只把提交的输入当作已同步状态。

### `ControllerUiFactory` 与 `ControllerUiOpenContext`

```java
// client.ui.ControllerUiFactory（用户函数式接口）
Screen create(ControllerUiOpenContext context);

// client.ui.ControllerUiOpenContext
AbstractContainerMenu menu();
Inventory inventory();
Component title();
ControllerUiSession session();
```

工厂在客户端主线程执行。返回的 `Screen` 必须实现 Minecraft 的 `MenuAccess`，且 `getMenu()` 必须返回**同一个 `context.menu()` 实例**；可以继承满足该契约的容器屏幕。不能另建菜单、仅返回没有菜单绑定的普通屏幕，或把 `menu()` 强转为 MMCR 内部菜单类型。

`menu` / `inventory` 是打开屏幕时的原生对象，只在客户端主线程使用；`title` 为复制的组件。不同 UI 框架通过 `session` 读取发布后的数据并发送请求，不应跨线程直接读取原生菜单、背包或世界。

### `ControllerUiSession`

```java
UUID id();
boolean isOpen();
ControllerUiSnapshot snapshot();
ControllerUiSlots slots();
boolean supports(UiRequestType<?, ?> type);
boolean supports(UiStateType<?> type);
<Q, R> CompletionStage<UiResult<R>> request(UiRequestType<Q, R> type, Q body);
<Q, R> CompletionStage<UiResult<R>> request(UiRequestType<Q, R> type, String laneId, Q body);
UiSubscription subscribe(Executor executor, Consumer<ControllerUiSnapshot> listener);
<T> UiSubscription subscribe(UiStateType<T> type, Executor executor, Consumer<T> listener);
<T> Optional<T> state(UiStateType<T> type);
UiSubscription onClosed(Executor executor, Runnable listener);
void close();
```

一次菜单打开对应一个会话 UUID。`snapshot`、`state`、`supports`、请求和订阅入口可在 UI 线程使用；底层将传输与菜单生命周期操作调度回客户端主线程。槽位操作另有主线程要求，见下节。

- `snapshot()` 初始返回打开信息，`ready()` 为 false；收到首份服务端完整快照后才为 true。显示时可先用打开标题，请求应等待就绪。
- `supports(...)` 检查服务端打开信息中的协议能力与本地注册的类型、版本及 Codec 是否匹配；同 ID 不代表自动兼容。
- 无 `laneId` 的请求针对控制器；带通道的重载必须使用当前快照中的有效执行通道 ID，不接受空白值。普通配方通道为 `base`，纯 Tick 机器没有配方通道；工厂空闲展示占位通道不能作为实际请求目标。
- `request(...)` 返回 `CompletionStage`，不阻塞等待。请求结果在客户端主线程完成；若要更新 Modern UI 等框架的控件，使用 `thenAcceptAsync` / `whenCompleteAsync` 并明确传入该框架的 UI executor。
- 基础快照订阅会交付当前值；自定义状态订阅在已有状态时交付当前值，否则等待首份状态。`state(type)` 在不支持、未收到值或会话关闭时返回空。
- 回调运行于传入的 executor，同一个订阅内串行交付；积压的最新值可以合并，不能把订阅当作逐条事件日志。自定义状态值在读取 / 交付时独立解码，不共享可变载荷。
- `onClosed` 监听会话结束；为已关闭会话注册时，也会通过 executor 安排结束通知。界面销毁时释放订阅，避免待执行回调访问旧控件。
- `close()` 调度关闭当前会话及仍与它匹配的菜单。更换菜单、登出或绑定失效也会结束旧会话；旧会话不能关闭后来打开的菜单，未完成请求以 `CLOSED` 结束。

### `ControllerUiSlots` 与 `UiSubscription`

```java
// client.ui.ControllerUiSlots
boolean isPlayerInventoryVisible();
void setPlayerInventoryVisible(boolean visible);

// client.ui.UiSubscription extends AutoCloseable
void close();
```

槽位句柄控制原菜单中玩家背包槽位的显隐，不创建、删除或重新编号槽位。读写都要求客户端主线程，写入还要求有效且匹配的菜单会话；可在屏幕工厂或原生屏幕初始化时设置，不能在 Modern UI 的 UI 线程直接切换。

`UiSubscription.close()` 取消后续交付，包括已经排队但尚未开始的回调；已经执行中的回调不能被中断。关闭某个订阅不等于关闭整个菜单会话。

### `ControllerUiSnapshot`

```java
enum Kind { NORMAL, TICK, FACTORY }
enum Role { NORMAL, HOST, MODULE }
UUID sessionId();
long revision();
boolean ready();
ResourceKey<Level> dimension();
BlockPos controllerPos();
Identifier machineId();
Kind kind();
Role role();
Component machineName();
boolean formed();
boolean active();
boolean redstonePaused();
int installedModuleCount();
Optional<Identifier> connectedHostId();
int matchedStage();
int stageCount();
List<Identifier> foundLevelIds();
int parallelSlots();
long maxParallelism();
int threadLimit();
int activeThreadCount();
List<Identifier> recipePoolIds();
Optional<Identifier> currentRecipePoolId();
Optional<RuntimeFailure> failure();
boolean hasDataStorage();
Map<String, DataKey> dataStorageValues();
List<TextLine> lines();
List<Lane> lanes();
```

这是由运行时发布的只读展示视图，没有服务器世界、可变控制器实体或实时 `DataStore`。`dimension()` 是维度键，不是 `Level` 对象。`dataStorageValues()` 是已同步的数据值，修改本地值不会回写服务端；要修改存储需声明请求并在服务端处理。

`Kind` 区分普通配方、纯 Tick 与工厂执行形态，`Role` 区分普通、宿主与模块角色，两者不能混用。`ready()` 只表示首份权威快照已经到达，不等于结构已成型或配方正在执行；分别检查 `formed()`、`active()` 等字段。基础快照修订号在当前会话内用于区分新旧版本，不能与自定义状态的修订号比较。

### `ControllerUiSnapshot.Lane` 与配方展示

```java
// ControllerUiSnapshot.Lane
String id();
int index();
boolean base();
boolean core();
boolean active();
Optional<Identifier> recipeId();
int tick();
int totalTick();
long parallelism();
Optional<RuntimeFailure> failure();
List<TextLine> lines();
RecipePresentation recipe();

// ControllerUiSnapshot.RecipePresentation
List<Output> outputs();
long energyInputPerTick();
long energyOutputPerTick();
double heatOutputPerTick();
int durationTicks();
long parallelism();

// ControllerUiSnapshot.Output
OutputView resource();
long amount();

// ControllerUiSnapshot.TextLine
enum Scope { CONTROLLER, OPERATION }
Identifier id();
Scope scope();
Component text();
```

`Lane.id()` 是请求用的稳定通道标识，`index()` 是展示索引；不要自行用索引拼通道 ID。普通配方使用基础通道，工厂可包含多条执行通道及空闲展示占位，纯 Tick 不提供配方执行通道。配方与失败都可缺失，绘制进度前应检查 `totalTick()`，不要除以零。

`RecipePresentation` 提供已按并行数缩放的预期输出与每 tick 能量 / 热量展示，不要再次乘 `parallelism()`。`Output.resource()` 是公共 `runtime.OutputView`，`amount()` 单独给出预期总量，不应从图标堆栈数量推算产量；这些都是展示数据，不证明输出已经提交。

内置控制器界面在结构未成型时也使用注册的机器显示名键；找不到注册声明时回退到控制器方块的翻译键。纯 Tick 机器即使声明了配方池，内置控制器也不显示配方池文本行，这不改变 `recipePoolIds()` 等快照访问器的签名。

全局 `lines()` 与通道 `lines()` 保留来自控制器 / 操作逻辑的外部文本；`TextLine.text()`、`machineName()` 等组件读取返回副本。`TextLine.Scope` 是 UI 快照中的枚举，与文本写入入口使用的 `presentation.TextScope` 分属不同类型。

## 20. 使用与迁移自检

- import 从 `cn.howxu.mmcr.publicapi` 及本页列出的子包选择；Java 公共示例不引入 MMCR 底层 `api`/内部适配类型。
- 机器、结构、配方分别通过 `Machines`、`Structures`、`Recipes` 工厂声明，并在相应事件窗口提交。`Consumer<Draft>` 配置完成后由 MMCR 构建。
- 声明视图、运行视图和自定义载荷 SPI 有不同所有权：只实现明确开放的 SPI，复制堆栈/载荷后修改不会自动回写。
- 直接 tick IO 先模拟再一次性提交；同步数据变更用带事务的 `DataStore.set`，网络回调普通写入不隐式回滚。
- 客户端渲染读取已发布状态，26.1.2 渲染签名使用提交节点；JEI 注册工作台与说明各有窗口。
- 完整 UI 的协议在两端注册，屏幕工厂仅在客户端注册；保留原菜单，通过会话读取快照与发送请求，并在界面销毁时释放订阅。
- 扩展需求/输出同时提供序列化、复制、规划及输出需求转换契约；底层端口能力实现不包含在公共 API jar 中。
