---
title: 合金炉
order: 2
---

# 合金炉

合金炉演示**结构修饰符**：把结构里的原版高炉替换为钻石块可缩短配方时间，替换为金块可增加输出。

## 入口与类型签名

| 类型 / 方法 | 签名与职责 | API 参考 |
| --- | --- | --- |
| `Machines` / `MachineDraft` | `machine(Identifier)` → 草稿；`build()` → `MachineSpec` | [参考](../API/JavaAPI#machinedraft) |
| `Structures` / `StructureDraft` | `structure()` → 草稿；`build(Identifier)` → `StructureSpec` | [参考](../API/JavaAPI#structuredraft) |
| `Recipes` / `RecipeDraft` | `recipe(Identifier)` → 草稿；`build()` → `RecipeSpec` | [参考](../API/JavaAPI#recipedraft) |
| `AppearanceOptions` | `appearance(Consumer<AppearanceOptions>)` | [参考](../API/JavaAPI#appearanceoptions) |
| `Modifiers` | `numeric(String, ModifierScope, double, ModifierOperation, boolean)` → `NumericModifierSpec` | [参考](../API/JavaAPI#modifiers) |
| `ModifierBundle` | `Modifiers.bundle(ModifierSpec...)` 返回可注册的规则集合 | [参考](../API/JavaAPI#modifierbundle) |
| `StructureConstraints.Builder` | `modifier(char, Identifier, BlockCondition)` 声明替换位 | [参考](../API/JavaAPI#structureconstraints) |
| `BlockConditions` / `PatternDraft` | `where(char, BlockCondition)` 绑定字符 | [条件](../API/JavaAPI#blockconditions)、[模式](../API/JavaAPI#patterndraft) |
| 注册事件 | `RegisterMachineDefinitionsEvent`、`RegisterMachineStructuresEvent`、`RegisterMachineRecipesEvent` | [定义](../API/JavaAPI#registermachinedefinitionsevent-与-machineregistrar)、[结构](../API/JavaAPI#registermachinestructuresevent-与-structureregistrar)、[配方](../API/JavaAPI#registermachinerecipesevent-与-reciperegistrar) |

## 在机器定义阶段注册修饰符

以下两条规则、升级物品绑定和机器定义都在 [`ALLOY_FURNACE.registerDefinitions`](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/c7153d38e60e64b9a6af2703f06b998755de42b8/src/main/java/org/nibelungorum/builtin/ALLOY_FURNACE.java) 中声明。

```java
private static final Identifier ALLOY_FURNACE = id("alloy_furnace");
private static final Identifier DIAMOND_SPEEDUP = id("alloy_furnace_diamond_speedup");
private static final Identifier GOLD_DOUBLING = id("alloy_furnace_gold_doubling");

public static void registerDefinitions(RegisterMachineDefinitionsEvent event) {
    if (!event.definitions().containsKey(ALLOY_FURNACE)) {
        event.registerModifier(
                DIAMOND_SPEEDUP,
                Modifiers.bundle(Modifiers.numeric(
                        "duration", ModifierScope.INPUT, 0.5F,
                        ModifierOperation.MULTIPLY, false
                )));
        event.registerModifierItem(
                Identifier.parse("minecraft:diamond_block"), DIAMOND_SPEEDUP);

        event.registerModifier(
                GOLD_DOUBLING,
                Modifiers.bundle(Modifiers.numeric(
                        "output", ModifierScope.OUTPUT, 2.0F,
                        ModifierOperation.MULTIPLY, false
                )));
        event.registerModifierItem(
                Identifier.parse("minecraft:gold_block"), GOLD_DOUBLING);

        MachineSpec machine = Machines
                .machine(ALLOY_FURNACE)
                .recipePool(ALLOY_FURNACE)
                .allowModifier(DIAMOND_SPEEDUP)
                .allowModifier(GOLD_DOUBLING)
                .displayNameKey("machine.mmcr.alloy_furnace")
                .appearance(a -> a.machineBasicBlock(Identifier.parse("minecraft:bricks")))
                .build();
        event.registerMachine(machine);
    }
}
```

两次 `allowModifier` 分别允许加速和增产。只注册规则并绑定物品，其他机器并不会自动获得这两种效果。`recipePool(ALLOY_FURNACE)` 指定合金炉配方池。`appearance(...)` 接受 `Consumer<AppearanceOptions>`，配置未成型主题方块为砖块。`build()` 返回 `MachineSpec`。

## 在结构事件中引用修饰符

```java
@SubscribeEvent
public static void registerStructures(RegisterMachineStructuresEvent event) {
    if (!event.structures().containsKey(ALLOY_FURNACE)) {
        StructureSpec structure = Structures
                .structure()
                .fullStructure(s -> s
                        .pattern(p -> p
                                .layer("XXX", "XIX", "XXX")
                                .layer("XMX", "I I", "XMX")
                                .layer("XXX", "XCX", "XXX")
                                .where('X', block(Blocks.BRICKS))
                                .where('I', any(
                                        BlockConditions.itemInput(),
                                        BlockConditions.itemOutput(),
                                        BlockConditions.energyInput()
                                ))
                                .where('M', block(Blocks.BLAST_FURNACE))
                                .controller('C'))
                        .requirements(r -> r
                                .modifier('M', DIAMOND_SPEEDUP, block(Blocks.DIAMOND_BLOCK))
                                .modifier('M', GOLD_DOUBLING, block(Blocks.GOLD_BLOCK))
                        ))
                .build(ALLOY_FURNACE);
        event.registerStructure(structure);
    }
}
```

### 三层声明分别负责什么

1. `event.registerModifier(id, bundle)` 注册规则本身。`Modifiers.numeric(...)` 返回数值规则，`Modifiers.bundle(...)` 将规则包装成 `ModifierBundle`。
2. `event.registerModifierItem(itemId, id)` 以 `Identifier` 绑定升级总线触发物品；可前向引用，合并启动定义时必须能找到规则。启动期只记录 ID，默认数据组件绑定完成后才创建物品栈。不要在这里 `new ItemStack(...)`！！
3. `requirements(r -> r.modifier('M', id, replacement))` 决定结构中哪些字符允许被对应方块替换。此处直接传 ID 与 `BlockCondition`，不需要另建包装记录。

| 修饰符 ID（省略命名空间） | 代表物品 | target | scope | value | operation | 效果 |
| --- | --- | --- | --- | --- | --- | --- |
| `alloy_furnace_diamond_speedup` | 钻石块 | `duration` | `INPUT` | 0.5 | `MULTIPLY` | 持续时间乘 0.5 |
| `alloy_furnace_gold_doubling` | 金块 | `output` | `OUTPUT` | 2.0 | `MULTIPLY` | 输出数量乘 2 |

`Modifiers.numeric(...)` 最后一个 `false` 是 `affectsChance`，本例修改数量或耗时，不修改概率。两参数 `registerModifier(id, bundle)` 保留旧行为：两个 `M` 都放钻石块时仍只算一次，耗时乘 0.5。若将原注册改为 `registerModifier(id, bundle, true, BlockStackingMode.MULTIPLY)`，两块才会连续乘算，耗时乘 0.25。见[同一修饰符 ID 怎样叠加](../API/JavaAPI#modifier-stacking)。

若只想让升级总线里的前 4 个钻石块生效，可在机器定义回调中加上 `event.limitModifierItems(DIAMOND_SPEEDUP, 4);`。同一台炉子的所有升级总线共用这 4 件名额；放在结构 `M` 位的钻石块另算，金块的增产效果也不受影响。见[升级总线物品的生效上限](../API/JavaAPI#modifier-item-limit)。

### 替换位不是强制升级

模式为 3×3×3：`X` 是砖块，`I` 是物品输入 / 输出或能量输入，`C` 是控制器；中间切片有**两个 `M` 位置**，默认放原版高炉。每个 `M` 可以选择高炉、钻石块或金块，一个位置不能同时放两种升级方块，但两个位置可以分别放钻石块和金块，从而同时获得两种修饰。

空格没有绑定条件，表示忽略，不要求空气。模式坐标会随控制器朝向转换；两个 `M` 都不是空心内部的中心格。

同一字符可声明多条替换规则，结构匹配检查相应位置实际放置的方块。所有回调（`fullStructure`、`pattern`、`requirements`）都是立即配置的 `Consumer`，最终 `build(ALLOY_FURNACE)` 返回 `StructureSpec`。

结构提交时会逐个检查 `M` 位的修饰符。即使金块增产规则已经注册，若从机器定义中删去 `.allowModifier(GOLD_DOUBLING)` 却保留对应的 `M` 位声明，结构也会被拒绝。

## 配方

```java
@SubscribeEvent
public static void register(RegisterMachineRecipesEvent event) {
    RecipeSpec recipe = Recipes
            .recipe(ALLOY_FURNACE.withSuffix("_recipe_1"))
            .recipePool(ALLOY_FURNACE)
            .inputItem(Ingredient.of(Items.GOLD_INGOT), 1)
            .outputItem(Items.GOLD_NUGGET, 10)
            .inputEnergy(20)
            .duration(200)
            .build();
    event.registerRecipe(recipe);
}
```

基础配方是 1 金锭 → 10 金粒，20 FE/t、200 tick（10 秒）。放置钻石升级时耗时被修正，放置金块升级时输出数量被修正；实际执行还需要输入、输出空间和能量供应。

这条配方没有 `.modifier(...)`，结构找到的修饰符仍可以生效。配方侧 `RecipeDraft.modifier(Identifier)` 则引用已注册规则，把其中的配方修正转换为这条配方自带的修饰符；它不是“必须在结构中摆出该修饰符方块”的匹配要求。引用未知修饰符 ID 会在注册转换时失败。

## 小结

保留三个独立的概念：**每台机器按 ID 允许修饰符**、**注册修饰符规则与代表物品**、**结构声明替换位置**。配方端再按需增加要求。对外实现只需 [Modifiers](../API/JavaAPI#modifiers)、[StructureConstraints](../API/JavaAPI#structureconstraints) 和 [RecipeDraft](../API/JavaAPI#recipedraft)，无需导入底层实现类型。
