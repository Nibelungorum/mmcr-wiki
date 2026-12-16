---
title: KubeJS API
---

# KubeJS API

This page is a consolidated reference for MMCR's KubeJS integration, targeting **Minecraft 26.1.2**, with commit [`6958be1c3`](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/6958be1c356961684faa22057ce16a40cd6b4245/gradle.properties) as the source baseline. Examples use KubeJS/Rhino JavaScript syntax.

MMCR's KubeJS API has three declaration windows: machine, tier, modifier, and screen text registration in startup scripts; structure and programmatic recipe registration during server script loading; and data-driven recipe registration in `ServerEvents.recipes`. Changes to startup declarations require a restart; server-side structures and recipes can be replaced during a resource reload. The client event lets you add JEI recipe descriptions and choose a page layout for each recipe pool.

The KubeJS bridge uses the underlying `cn.howxu.mmcr.api` types directly. The addon-facing `cn.howxu.mmcr.publicapi` is a separate interface layer; you cannot simply replace the signatures or `Java.loadClass` paths on this page with `publicapi`. This page retains the applicable registration, structure, tier, behavior, network, and text sections, and documents new entry points according to their actual implementations.

Types such as `String`, `List`, `Map`, and `Consumer<T>` on this page are Java signature type names. Rhino converts JavaScript strings, arrays, objects, and callbacks to the corresponding parameters. An overload marked `@HideFromJS` is reserved for Java interoperability or internal bridging and is not a script entry point.

Field tables sometimes describe builder state rather than public fields: event `api` fields, smart interface sub-builder fields, stage builder state fields, and the screen event's `context` are private and should be configured or read through the documented methods. `MachineBuilderJS`, `MachineStructureBuilderJS`, and tier builders do have the public transient fields listed in their tables, but methods are still preferred to keep related state consistent.

When a resource ID entry point provides both string and `Identifier` overloads, regular scripts can still pass `"mod:path"` directly; existing ID objects, such as the result of `api.id("mod:path")`, can be reused directly. The corresponding overloads are listed by class below. This does not mean that every `String` can be replaced with `Identifier`: translation keys, scopes, role names, and smart interface type names still follow each method's signature. Some pure ID parameters in the Java public layer have also been standardized; see [Java API](JavaAPI).

:::warning Startup reference migration in c5a48a93
- `registerModifierItem` now takes an item ID string, not `Item.of(...)`.
- The startup event's `addRecipePoolWorkstation` no longer has an `ItemStack` overload; it now accepts string IDs or `Identifier` objects. Java JEI registration events are unaffected by this removal.
- The level builder now uses `state(String blockStateId)`, not `BlockState`, and supports strings such as `minecraft:oak_log[axis=y]`.
- Use IDs in startup declarations instead of calling `Item.of()` or `Block.getBlock()` early to obtain another mod's registry objects. Level states resolve when the structure window freezes; modifier items resolve after default data components are bound. Scripts must not trigger these steps manually.

Complete example requiring Mekanism: [startup declarations](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/c5a48a934bc9de3f10c794bf582175cba6ffbe61/example/startup_scripts/mekanism/Registry_References.js), [structure](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/c5a48a934bc9de3f10c794bf582175cba6ffbe61/example/server_scripts/structure/mekanism/Registry_References.js), [recipe](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/c5a48a934bc9de3f10c794bf582175cba6ffbe61/example/server_scripts/recipe/mekanism/Registry_References.js). Guard optional integrations with `Platform.isLoaded('mekanism')`; deferred resolution does not ignore missing mods or invalid IDs. Restart after changing startup declarations.
:::

## 1. Top-Level Global Bindings

During KubeJS's binding phase, the MMCR plugin injects an `MMCRKubeJS` instance named `MMCR` and registers the `mmcr` event group. The plugin also retains the `MMCREvents` alias for this event group, so `MMCREvents.startup(...)` and `MMCREvents.server(...)` are recommended.

### `MMCR`

> `MMCR` is the KubeJS global binding name. Its actual type is `cn.howxu.mmcr.compat.kubejs.MMCRKubeJS`, which provides an API facade and a constants facade.

**Fields**

The global object does not expose fields directly; both facades are accessed through methods.

**Methods**

#### `getAPI() → KubeJSApi`

- **Parameters**: None.
- **Returns**: A `KubeJSApi` instance that can be reused in startup scripts, server scripts, and behavior callbacks.
- **Throws**: No additional argument exceptions are defined in the source.
- **Default**: The same `MMCRKubeJS` instance always returns the same API facade.
- **Example**:

```javascript
const api = MMCR.getAPI()
const stone = api.block("minecraft:stone")
```

#### `getValues() → MMCRValues`

- **Parameters**: None.
- **Returns**: An `MMCRValues` instance containing integer boundary constants.
- **Throws**: No additional argument exceptions are defined in the source.
- **Default**: The same global object always returns the same values facade.
- **Example**:

```javascript
const maxInt = MMCR.getValues().INT_MAX
const minInt = MMCR.getValues().INT_MIN
```

:::warning Notes

- `MMCR.getAPI()` and the event object's `event.getAPI()` return the same type; there is no need to recreate it for each script.
- Startup scripts can generally use the global `MMCR.getAPI()` directly. In structure scripts, using `event.getAPI()` makes it clear that the code is inside an `mmcr.server` callback.
- `MMCR` is not itself a machine registrar. Machines must still be created through `MMCREvents.startup` and registered with `register()`.
:::
#### `MMCRKubeJS` Implementation Class

The fully qualified name of `MMCRKubeJS` is `cn.howxu.mmcr.compat.kubejs.MMCRKubeJS`. It has only two public methods, `getAPI()` and `getValues()`. Its two facade fields are private and should not be accessed directly by name.

### `MMCRValues`

> `cn.howxu.mmcr.compat.kubejs.MMCRValues` provides Java `int` / `long` boundary values commonly used in scripts.

**Fields**

| Name | Type | Value and Description |
|------|------|------|
| `INT_MAX` | `int` | `2147483647`, `Integer.MAX_VALUE`. |
| `INT_MIN` | `int` | `-2147483648`, `Integer.MIN_VALUE`. |
| `LONG_MAX` | `long` | `9223372036854775807`, `Long.MAX_VALUE`. |
| `LONG_MIN` | `long` | `-9223372036854775808`, `Long.MIN_VALUE`. |

**Methods**

This class declares no public methods.

**Example**

```javascript
const upper = MMCR.getValues().INT_MAX
const lower = MMCR.getValues().INT_MIN
const longUpper = MMCR.getValues().LONG_MAX
const longLower = MMCR.getValues().LONG_MIN
```

:::warning Notes

- `INT_MAX` / `INT_MIN` are Java `int` boundaries; `LONG_MAX` / `LONG_MIN` are Java `long` boundaries.
- Use Java `BigInteger` for arbitrary-precision integer arithmetic. Check parameter types and ranges before passing large numbers to the API.
:::
### `MMCREvents`

> `cn.howxu.mmcr.compat.kubejs.MMCREvents` is MMCR's script event group, containing startup, server, and client events.

**Fields**

| Name | Type | Description |
|------|------|------|
| `STARTUP_ID` | `String` | `"mmcr.startup"`. |
| `SERVER_ID` | `String` | `"mmcr.server"`. |
| `CLIENT_ID` | `String` | `"mmcr.client"`. |
| `GROUP` | `EventGroup` | The KubeJS event group named `mmcr`. |

**Listener Syntax**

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

The `mmcr` event group is exposed globally in KubeJS through `EventGroupWrapper`. The keys `startup`, `server`, and `client` correspond to three `EventHandler` instances; a `KubeEvent` subclass is automatically passed as the `event` argument.

#### `group() → EventGroup`

- **Parameters**: None.
- **Returns**: Initializes and returns the `mmcr` event group.
- **Throws**: There are no script parameters in the source; KubeJS throws a runtime exception if event group initialization fails.
- **Default**: Returns the static event group object.
- **Example**:

```javascript
const group = MMCREvents.group()
```

#### `postStartup() → void`

- **Parameters**: None.
- **Returns**: Nothing.
- **Throws**: Scripts should not call this manually; calling it at the wrong lifecycle stage may leave the registration window in an invalid state.
- **Default**: Called by `Plugin.afterScriptsLoaded` after startup scripts finish.
- **Example**:

```javascript
MMCREvents.startup(event => {
    event.createMachine("example:machine").register()
})
```

#### `postServer() → void`

- **Parameters**: None.
- **Returns**: Nothing.
- **Throws**: Scripts should not call this manually; when no transaction is active, it cannot replace the normal server script loading process.
- **Default**: Called by `Plugin.afterScriptsLoaded` after server scripts finish.
- **Example**:

```javascript
MMCREvents.server(event => {
    event.createStructure("example:machine").pattern("C").set("C", "minecraft:iron_block").controller("C").build()
})
```

#### `postClient(RecipeInformationEventJS event) → void`

- **Parameters**: `event` (`RecipeInformationEventJS`) — The client-side recipe information event object.
- **Returns**: Nothing.
- **Default**: Called by the plugin after client scripts load.
- **Example**: Scripts should subscribe to `MMCREvents.client(...)` rather than call this lifecycle method manually.

#### `events() → Map<String, String>`

- **Parameters**: None.
- **Returns**: An ordered map containing the three event IDs `mmcr.startup`, `mmcr.server`, and `mmcr.client`.
- **Throws**: None.
- **Default**: Creates a new `LinkedHashMap` on each call.
- **Example**:

```javascript
const ids = MMCREvents.events()
```

:::warning Notes

- `MMCREvents.startup` callbacks run under `ScriptType.STARTUP`. Register machine definitions, tier types, tiers, modifiers, and controller screen text here.
- `MMCREvents.server` callbacks run within a KubeJS content transaction under `ScriptType.SERVER`. Structure `build()` calls must run in this window.
- Use `MMCREvents.client` to register JEI recipe descriptions and recipe pool layouts. If JEI is not loaded, the event ignores these calls and logs at most one warning per event instance.
- `postStartup()`, `postServer()`, `postClient()`, and `group()` are Java-side event group lifecycle methods; ordinary scripts should use only the event group's listener entry points.
- The event group is also available under the plugin-registered name `mmcr`. For compatibility and readability, prefer the `MMCREvents` alias in machine definition scripts.
:::

### `RecipeInformationEventJS`

The first ID parameter of `addRecipePoolInfo` / `addRecipeInfo` has both `String` and `Identifier` overloads; `translationKey` and `arguments` are unchanged. Both remain subject to `available()`: when unavailable, they neither parse IDs nor add entries.

> `cn.howxu.mmcr.compat.kubejs.RecipeInformationEventJS` is the client event object for `MMCREvents.client`, used to add localized descriptions to a JEI recipe pool or an individual recipe, or to set the page layout for an entire pool.

#### `addRecipePoolInfo(String poolId, String translationKey, Object... arguments) → void`

Adds translated text to the specified recipe pool page. `poolId` must be a valid resource ID, the translation key should be defined in a language file, and arguments are passed to `Component.translatable(...)`.

```javascript
MMCREvents.client(event => {
    event.addRecipePoolInfo("example:press", "jei.example.press.info", 10)
})
```

#### `addRecipeInfo(String recipeId, String translationKey, Object... arguments) → void`

Adds translated text to the specified recipe. Throws `IllegalArgumentException` if the resource ID is blank or malformed.

```javascript
MMCREvents.client(event => {
    event.addRecipeInfo("example:press_recipe", "jei.example.press_recipe.info", "extra")
})
```

#### Recipe pool layouts: `setCategoryForRecipePool` {#jei-recipe-layouts}

Subscribe to `MMCREvents.client` in `kubejs/client_scripts/`. Both [script overloads](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/35abcd1e403de23405c337444be62bdc275e3886/src/main/java/cn/howxu/mmcr/compat/kubejs/RecipeInformationEventJS.java) return `void`: `setCategoryForRecipePool(String poolId, String size)` and `setCategoryForRecipePool(Identifier poolId, String size)`. Use the `recipe_pool` value from the recipe JSON as the first argument, not an individual recipe ID. This setting only affects the JEI display.

```javascript
MMCREvents.client(event => {
    event.setCategoryForRecipePool("mmcr_kubejs:kubejs_cracker", "small")
    event.setCategoryForRecipePool("mmcr_kubejs:kubejs_purpur_furnace", "medium")
    event.setCategoryForRecipePool("mmcr_kubejs:kubejs_blast_furnace", "big")
})
```

`small` and `medium` use fixed layouts; `big` follows the GUI scale. Size strings are case-insensitive but cannot have leading or trailing spaces. An invalid size or malformed ID string throws `IllegalArgumentException`. If JEI is not loaded, the call is ignored without parsing its arguments.

If no listener sets a size for a pool, JEI uses the player's `jei.recipe_layout` setting (default: `MEDIUM`). If the same pool is set more than once, the last assignment wins; neither Java nor scripts have automatic precedence. See the [upstream client script](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/35abcd1e403de23405c337444be62bdc275e3886/example/client_scripts/JEI_Recipe_Layouts.js) and the [Java layout event](JavaAPI#jei-recipe-layouts).

## 2. Startup Callbacks

### `MMCRStartupEventJS`

The following methods retain their string entry points and provide corresponding `Identifier` overloads. Methods with two IDs take two `Identifier` arguments; no mixed-type overloads are explicitly declared in the source.

| Method | Parameters of the `Identifier` Overload |
| --- | --- |
| `registerControllerScreenText` | `(Identifier machineId, Consumer<ControllerScreenTextEventJS> handler)` |
| `createMachine` / `createLevelType` / `createLevel` | `(Identifier id)` |
| `levelSlot` | `(Identifier typeId)` |
| `registerModifier` | `(Identifier id, ModifierDefinition definition)` |
| `registerModifierItem` | `(Identifier itemId, Identifier modifierId)` |
| `addRecipePoolWorkstation` | `(Identifier recipePoolId, Identifier itemId)` |
| `addMachineWorkstation` / `addMachineWorkStation` | `(Identifier machineId, Identifier recipeTypeId)` |

ID-object overloads do not change the startup window or deferred resolution rules; `registerModifierItem` still does not accept `ItemStack`.

> `cn.howxu.mmcr.compat.kubejs.MMCRStartupEventJS` is the event object received by `MMCREvents.startup` callbacks. It collects content that can only be declared during the startup window.

**Fields**

| Name | Type | Description |
|------|------|------|
| `api` | `KubeJSApi` | Private API facade exposed through `getAPI()`. |

**Methods**

#### `getAPI() → KubeJSApi`

- **Parameters**: None.
- **Returns**: The `KubeJSApi` used by the current startup event.
- **Throws**: No additional argument exceptions.
- **Default**: Each event object holds one API instance.
- **Example**:

```javascript
MMCREvents.startup(event => {
    const api = event.getAPI()
    const id = api.id("example:machine")
})
```

#### `registerControllerScreenText(String machineId, Consumer<ControllerScreenTextEventJS> handler) → void`

- **Parameters**: `machineId` (`String`) — Machine registration ID; an explicit namespace is recommended. This entry point uses `Identifier.tryParse` and does not require a colon in the string. `handler` (`Consumer<ControllerScreenTextEventJS>`) — Controller screen text callback.
- **Returns**: Nothing; the handler is added to the controller screen text registry.
- **Throws**: `IllegalArgumentException` if the machine ID is null, blank, or malformed, or the callback is `null`; registry lifecycle exceptions propagate to the caller. See Section 10 for namespace requirements on screen text line IDs.
- **Default**: No default handler.
- **Example**:

```javascript
MMCREvents.startup(event => {
    event.registerControllerScreenText("example:machine", text => {
        text.appendTranslatable("controller", "example:status", "gui.example.status")
    })
})
```

#### `createMachine(String id) → MachineBuilderJS`

- **Parameters**: `id` (`String`) — Machine registration ID, typically in `namespace:path` format.
- **Returns**: A `MachineBuilderJS` bound to that ID.
- **Throws**: `IllegalArgumentException` if `Identifier.parse` cannot parse the ID; submission may throw a registration exception for a duplicate ID or a closed lifecycle window.
- **Default**: The builder uses the machine definition's default controller, appearance, recipe behavior, and parallel limit.
- **Example**:

```javascript
MMCREvents.startup(event => {
    event.createMachine("example:press").displayNameKey("machine.example.press").register()
})
```

#### `createLevelType(String id) → LevelTypeBuilderJS`

- **Parameters**: `id` (`String`) — Tier type registration ID.
- **Returns**: A `LevelTypeBuilderJS` bound to that ID.
- **Throws**: `IllegalArgumentException` if the ID is malformed; the tier registrar throws an exception if the registration window is closed or the ID is duplicated.
- **Default**: The display name key defaults to the tier type ID string.
- **Example**:

```javascript
MMCREvents.startup(event => {
    event.createLevelType("example:coil").displayNameKey("level.example.coil").register()
})
```

#### `createLevel(String id) → MachineLevelBuilderJS`

- **Parameters**: `id` (`String`) — Registration ID for a specific machine tier.
- **Returns**: A `MachineLevelBuilderJS` bound to that ID.
- **Throws**: `IllegalArgumentException` if the ID is malformed; missing `type()` or `state()` causes `IllegalStateException` during building or registration.
- **Default**: Level `priority` is `0`; larger values mean higher levels within the same type. The modifier definition is `ModifierDefinition.EMPTY`.
- **Example**:

```javascript
MMCREvents.startup(event => {
    event.createLevel("example:coil_iron")
        .type("example:coil")
        .state("minecraft:iron_block")
        .register()
})
```

#### `levelSlot(String typeId) → LevelSlot`

- **Parameters**: `typeId` (`String`) — A registered machine tier type ID.
- **Returns**: A `LevelSlot` referencing that tier type, which can be passed to the structure builder's `set(symbol, value)`.
- **Throws**: `IllegalArgumentException` if the type ID is invalid or undeclared in the current structure collector; the registrar throws if the window is unavailable. This does not query the runtime tier registry.
- **Default**: None; the type must be provided explicitly.
- **Example**:

```javascript
MMCREvents.startup(event => {
    event.createLevelType("example:coil").register()
    const slot = event.levelSlot("example:coil")
})
```

#### `registerModifier(String id, ModifierDefinition definition) → void`

- **Parameters**: `id` (`String`) — Modifier ID; `definition` (`cn.howxu.mmcr.api.machine.definition.ModifierDefinition`) is usually created with `event.getAPI().modifierDefinition(...)`.
- **Returns**: Nothing; adds the named modifier to the startup definitions shared with the Java definition callback. Registering an ID does not automatically allow any machine to use it.
- **Throws**: `IllegalArgumentException` if the ID cannot be parsed; the registrar may throw exceptions for a duplicate ID, a null definition, or an invalid lifecycle state.
- **Default**: None.
- **Example**:

```javascript
MMCREvents.startup(event => {
    const api = event.getAPI()
    const modifier = api.modifier("duration", "input", 0.5, "multiply", false)
    event.registerModifier("example:speed", api.modifierDefinition([modifier]))
})
```

#### `registerModifier(id, definition, stackable[, blockMode]) → void` {#modifier-stacking}

The new overloads all return `void`:

```java
void registerModifier(String id, ModifierDefinition definition, boolean stackable);
void registerModifier(Identifier id, ModifierDefinition definition, boolean stackable);
void registerModifier(String id, ModifierDefinition definition, boolean stackable, String blockMode);
void registerModifier(Identifier id, ModifierDefinition definition, boolean stackable, String blockMode);
```

The two-, three-, and four-argument versions all accept either a string or an `Identifier` for `id`. `stackable` is a boolean. `blockMode` is a case-sensitive string: only `"add"` and `"multiply"` are accepted. An unknown mode throws `IllegalArgumentException` even if `stackable` is `false`.

| Call | How the same modifier ID applies |
| --- | --- |
| `registerModifier(id, definition)` | Legacy behavior: structure blocks with the same allowed modifier ID count once, the Upgrade Bus counts eligible items, and both sources can apply. |
| `registerModifier(id, definition, false)` | Count at most one unit from blocks and one from items. If both are present, keep the better result for each property at its actual base value rather than adding the two. |
| `registerModifier(id, definition, true)` | Count distinct matching positions. The same ID counts once per position. The default block mode is `"add"`. |
| `registerModifier(id, definition, true, blockMode)` | Count positions as above, but choose whether blocks add their changes from a neutral factor of 1 (`"add"`) or compound their factors (`"multiply"`). The Upgrade Bus calculation is independent of the block mode. |

```javascript
MMCREvents.startup(event => {
    const api = event.getAPI()
    const speed = api.modifierDefinition([
        api.modifier("duration", "input", -0.1, "add_ratio", false)
    ])
    event.registerModifier("example:speed", speed, true, "multiply")
})
```

Here, `"add_ratio"` specifies **how one unit affects the base duration**; `"multiply"` specifies **how multiple structure blocks with the same ID combine**. Allow the ID with `machine.allowModifier("example:speed")`, then bind it to a structure replacement position. Two matching blocks reduce a base duration of 100 ticks to 81 ticks if no other modifiers apply. Switching the block mode to `"add"` gives 80 ticks. With two bound upgrade items instead of blocks, the two −0.1 operands add up, also giving 80 ticks. Fixed additions and subtractions add up per unit in either block mode. The number of registered blocks does not scale level modifiers or smart interface mappings.

For the selection rules and a comparison of block and item arithmetic, see [Java API: Stacking modifiers with the same ID](./JavaAPI#modifier-stacking). Source: [Startup event overloads](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/c7153d38e60e64b9a6af2703f06b998755de42b8/src/main/java/cn/howxu/mmcr/compat/kubejs/MMCRStartupEventJS.java), [Rhino registration and smart interface examples](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/c7153d38e60e64b9a6af2703f06b998755de42b8/src/test/java/cn/howxu/mmcr/compat/kubejs/StartupRegistryReferenceTest.java).

#### `registerModifierItem(String itemId, String modifierId) → void`

- **Parameters**: `itemId` (`String`) — Resource ID of an ordinary item or block item; `modifierId` (`String`) — Modifier ID. A forward reference is valid if the ID is registered by the time the startup definitions are merged.
- **Returns**: Nothing; records IDs only. A count-1 stack is created after item default data components are bound.
- **Throws**: `IllegalArgumentException` for blank or malformed IDs. Registration exceptions report duplicate item IDs, a closed window, unknown modifiers when startup definitions are merged, or unknown or empty items during later resolution.
- **Default**: None.
- **Example**:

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

The example above caps the effect of `example:speed`, not the number of diamonds the buses can hold. If the machine allows `example:speed` and two of its Upgrade Buses each hold 3 diamonds, all 6 stay in their slots, but only 4 count. With no other modifiers, a 160-tick recipe takes `160 × 0.5⁴ = 10` ticks. Different items bound to the same modifier ID share the cap. Structure blocks do not count toward it.

Pass the modifier ID as a string or use `api.id(...)`. Although the overloads take a `double`, `maxCount` must be an integer from 1 to 2147483647. A value of `1.5` is rejected rather than truncated to 1; `NaN`, infinity, and out-of-range values are also rejected. Declare at most one cap per ID. You can declare it before registering the modifier, but the ID must be registered by the time the startup definitions are merged. Omit the call to leave the item count uncapped. The cap applies before the [stacking policy](#modifier-stacking), so it cannot make items stack when `stackable=false`.

Source: [Startup event overloads](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/c7153d38e60e64b9a6af2703f06b998755de42b8/src/main/java/cn/howxu/mmcr/compat/kubejs/MMCRStartupEventJS.java), [Rhino numeric validation tests](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/c7153d38e60e64b9a6af2703f06b998755de42b8/src/test/java/cn/howxu/mmcr/compat/kubejs/StartupRegistryReferenceTest.java).

#### `addRecipePoolWorkstation(String recipePoolId, String itemId) → void`

Registers the specified item as a workstation for an MMCR recipe pool page in JEI. Both IDs must be valid resource IDs. Startup only records IDs; they are applied during JEI workstation registration.

```javascript
MMCREvents.startup(event => {
    event.addRecipePoolWorkstation("example:press", "minecraft:blast_furnace")
})
```

#### `addMachineWorkstation(String machineId, String recipeTypeId) → void`

Registers an MMCR machine controller as a workstation for the specified JEI recipe type. `recipeTypeId` must refer to a registered JEI recipe type.

```javascript
MMCREvents.startup(event => {
    event.addMachineWorkstation("example:press", "minecraft:smelting")
})
```

`addMachineWorkStation(...)` (with an uppercase `S` in `Station`) is a compatibility alias. New scripts should use `addMachineWorkstation(...)`.

:::warning Notes

- The plugin opens the startup window in `beforeScriptsLoaded`, then posts the event and completes submission in `afterScriptsLoaded`. Once scripts finish, `/reload` cannot reopen the machine registration window.
- Register tier types before specific tiers; structure scripts can only reference existing tier types.
- `registerControllerScreenText` can only be called on the startup event; the server event has no such method.
- `MMCREvents.startup` collects modifier definitions, item bindings, and item caps. MMCR validates them together with Java machine definitions, so either language can reference IDs registered later by the other. Structure scripts can only use IDs that are both registered and allowed by the machine.
- JEI workstation registrations are collected during startup and applied when JEI registers workstations.
:::
## 3. Server Callbacks

### `MMCRServerEventJS`

`createStructure` provides both `createStructure(String id)` and `createStructure(Identifier id)`, returning `MachineStructureBuilderJS` with the same registration window and terminal steps.

> `cn.howxu.mmcr.compat.kubejs.MMCRServerEventJS` is the event object received by `MMCREvents.server` callbacks. It collects machine structures within the server resource reload transaction.

**Fields**

| Name | Type | Description |
|------|------|------|
| `api` | `KubeJSApi` | Private API facade exposed through `getAPI()`. |

**Methods**

#### `getAPI() → KubeJSApi`

- **Parameters**: None.
- **Returns**: The `KubeJSApi` used by the current server event.
- **Throws**: None.
- **Default**: Each event object holds one API instance.
- **Example**:

```javascript
MMCREvents.server(event => {
    const api = event.getAPI()
    const casing = api.block("minecraft:iron_block")
})
```

#### `createStructure(String id) → MachineStructureBuilderJS`

- **Parameters**: `id` (`String`) — A machine ID registered during startup.
- **Returns**: A `MachineStructureBuilderJS` bound to that ID.
- **Throws**: `IllegalArgumentException` if the ID is malformed; structure submission throws a runtime exception if the machine does not exist, the structure is duplicated, or no transaction is active.
- **Default**: Structures are state-insensitive by default, with no port or dynamic pattern requirements.
- **Example**:

```javascript
MMCREvents.server(event => {
    event.createStructure("example:press")
        .pattern("C")
        .set("C", "minecraft:iron_block")
        .controller("C")
        .build()
})
```

:::warning Notes

- `build()` must be called during `MMCREvents.server` script loading; calling it outside that callback throws `IllegalStateException`.
- The server reload transaction collects both structures and programmatic recipes. `Plugin.completeServerReload` attempts to commit when the error count has not increased, **or when the transaction still contains publishable content**. Valid content may therefore still be published after a script error; `/reload` does not provide an atomic rollback of the entire reload cycle. Invalid recipes are validated, skipped, and logged as warnings; see the internal transaction section for details.
- Machine definitions, tier types, and modifiers should not be registered again in this event.
:::
## 4. Complete KubeJSApi Methods

### `KubeJSApi`

The following methods provide `Identifier` overloads alongside their original string entry points. The table lists only the ID parameters to replace; other parameters and return values are unchanged from the descriptions below. Where quantity parameters already have `int` / `long` overloads, corresponding versions exist for both ID forms.

| Method | Parameters Accepting `Identifier` |
| --- | --- |
| `block` | `blockId` |
| `tag` / `tagInput` | `tagId` |
| `itemInput` / `itemInputRequirement` / `itemOutputRequirement` / `itemOutputRequirementWithComponents` | `itemId` |
| `fluidInput` / `fluidStack` / `fluidInputRequirement` / `fluidOutputRequirement` | `fluidId` |
| `chemicalInput` / `chemicalOutput` | `chemicalId`; both the two- and three-argument forms are supported. |
| `chemicalTagInput` | `tagId`; both two- and three-argument versions. |
| `customRecipeIo` | `typeId` |
| `modifierUse` | `modifierId` |
| `levelRequirement` | Both `typeId` and `levelId` as `Identifier`. |
| `levelSlot` | `typeId` |
| `sendRequest` | `requestId` |

`id(String)` itself remains a factory that parses a string into `Identifier`; there is no `id(Identifier)`. These overloads do not defer registry resolution for `api.block(...)` / `api.state(...)`, nor do they merge startup `event.levelSlot(...)` with the runtime registry query `api.levelSlot(...)`.

`state` is an exception: since `80fd9220`, `KubeJSApi.state(Identifier)` is marked `@HideFromJS`. It remains callable from Java but is **not a script entry point**. Scripts should use `state(String)` with or without properties, passing the string directly instead of wrapping it with `api.id(...)`. This prevents Rhino from attempting to convert expressions containing `[...]` to `Identifier` before the string state parser runs. Other methods' `Identifier` overloads and the Java public layer's `BlockConditions.state(Identifier)` are unaffected.

> `cn.howxu.mmcr.compat.kubejs.KubeJSApi` is the script-safe factory facade returned by the global `MMCR.getAPI()` or an event's `getAPI()`.

The structure predicate type returned by `KubeJSApi` is `cn.howxu.mmcr.api.machine.BlockPredicate`. The structure builder accepts it; `modifierUse` converts it to `cn.howxu.mmcr.api.machine.definition.BlockPredicate`. Neither underlying class is a `publicapi` predicate view.

**Fields**

The class itself has only four private cached fields: `screenScope`, `recipeIO`, `outputPolicy`, and `modifierOperation`. Scripts access them through the methods below.

**Methods**

#### Constant Objects

##### `screenScope() → ScreenScopeValues`

- **Parameters**: None.
- **Returns**: The screen text scope constants object.
- **Throws**: None.
- **Default**: The cached `ScreenScopeValues`.
- **Example**:

```javascript
const scope = MMCR.getAPI().screenScope()
const operation = scope.OPERATION
```

##### `recipeIO() → RecipeIoValues`

- **Parameters**: None.
- **Returns**: The recipe input/output direction constants object.
- **Throws**: None.
- **Default**: The cached `RecipeIoValues`.
- **Example**:

```javascript
const io = MMCR.getAPI().recipeIO()
const input = io.INPUT
```

##### `outputPolicy() → OutputPolicyValues`

- **Parameters**: None.
- **Returns**: The planned output policy constants object.
- **Throws**: None.
- **Default**: The cached `OutputPolicyValues`.
- **Example**:

```javascript
const policy = MMCR.getAPI().outputPolicy().ALLOW_PARTIAL
```

##### `modifierOperation() → ModifierOperationValues`

- **Parameters**: None.
- **Returns**: The recipe modifier operation constants object.
- **Throws**: None.
- **Default**: The cached `ModifierOperationValues`.
- **Example**:

```javascript
const operation = MMCR.getAPI().modifierOperation()
machine.durationByInterface("temperature", value => 2 - value * 0.015, operation.ADD)
```

#### `ScreenScopeValues`

| Name | Type | Value |
|------|------|------|
| `CONTROLLER` | `ControllerScreenTextScope` | Controller static text scope. |
| `OPERATION` | `ControllerScreenTextScope` | Running/operation text scope. |

#### `RecipeIoValues`

| Name | Type | Value |
|------|------|------|
| `INPUT` | `RecipeModifier.IOType` | Recipe input direction. |
| `OUTPUT` | `RecipeModifier.IOType` | Recipe output direction. |

The fully qualified direction type is `cn.howxu.mmcr.api.recipe.modifier.RecipeModifier.IOType`. `recipeIO()` returns the constants container `RecipeIoValues`, whose fields hold this enum. It is neither the port direction type `cn.howxu.mmcr.util.IOType` nor a direction type from `publicapi`.

#### `OutputPolicyValues`

| Name | Type | Value |
|------|------|------|
| `REQUIRE_FULL` | `OutputPolicy` | Requires all output to be accepted. |
| `ALLOW_PARTIAL` | `OutputPolicy` | Allows the output plan to be partially accepted. |

#### `ModifierOperationValues`

| Name | Type | Value |
|------|------|------|
| `ADD` | `RecipeModifier.Operation` | Addition. |
| `MULTIPLY` | `RecipeModifier.Operation` | Multiplication. |
| `SUBTRACT` | `RecipeModifier.Operation` | Subtraction. |
| `DIVIDE` | `RecipeModifier.Operation` | Division. |
| `ADD_RATIO` | `RecipeModifier.Operation` | Add a fraction of the base value; `-0.1` subtracts 10%. |

#### Strings and Numbers

These methods are the KubeJS facade for `cn.howxu.mmcr.api.presentation.ReadableNumber`. All methods
reject negative numbers; decimal and SI-formatted values are truncated downward,
not rounded to the nearest value.

| Method Family | SI Prefix Threshold | Prefixes | Decimal Places |
| --- | --- | --- | --- |
| `readableNumber(...)` | `1,000` | `k`, `M`, `G`, `T`, `P`, `E`, `Z`, `Y` | Up to 2; trailing `0`s removed |
| `readableNumberFull(...)` | `1,000,000` | `k`, `M`, `G`, `T`, `P`, `E`, `Z`, `Y` | Up to 2; trailing `0`s retained |
| `readableNumberExact(long)` | Not used | None | Integer with thousands separators |
| `readableNumberForSlot(...)` | Chosen to fit the slot width | `K`, `M`, `G`, `T`, `P`, `E` | Determined by the remaining width |

When the value exceeds the range representable with the `Y` prefix, the first two method families switch to scientific notation. For example,
`readableNumberBigInt(new BigInteger("123456789012345678901234567890"))`
returns `1.23E29`.

##### `readableNumber(long value) → String`

- **Parameters**: `value` (`long`) — The integer to format.
- **Returns**: A compact, readable format. Uses SI prefixes starting at `1000` and removes trailing zeros, e.g., `1000` → `1k`, `1500` → `1.5k`.
- **Throws**: `IllegalArgumentException` (`value < 0`).
- **Default**: None.
- **Example**:

```javascript
const text = MMCR.getAPI().readableNumber(1000000)
```

##### `readableNumberBigInt(BigInteger value) → String`

- **Parameters**: `value` (`BigInteger`) — The arbitrary-precision integer to format.
- **Returns**: A compact, readable format, e.g., `1_000_000` is formatted as `1M`.
- **Throws**: `IllegalArgumentException` (negative numbers).
- **Example**:

```javascript
const BigInteger = Java.loadClass("java.math.BigInteger")
const stored = new BigInteger("123456789012345678901234567890")
const text = MMCR.getAPI().readableNumberBigInt(stored) // "1.23E29"
```

##### `readableNumberBigDecimal(BigDecimal value) → String`

- **Parameters**: `value` (`BigDecimal`) — The arbitrary-precision decimal to format.
- **Returns**: A compact, readable format, e.g., `12345.678` is formatted as `12.34k`.
- **Throws**: `IllegalArgumentException` (negative numbers).
- **Example**:

```javascript
const BigDecimal = Java.loadClass("java.math.BigDecimal")
const text = MMCR.getAPI().readableNumberBigDecimal(new BigDecimal("12345.678"))
```

##### `readableNumberExact(long value) → String`

- **Parameters**: `value` (`long`) — The integer to format.
- **Returns**: An exact format with grouping separators, e.g., `1000000` is formatted as `1,000,000`.
- **Throws**: `IllegalArgumentException` (`value < 0`).
- **Default**: None.
- **Example**:

```javascript
const text = MMCR.getAPI().readableNumberExact(1000000)
```

##### `readableNumberFull(long value) → String`

- **Parameters**: `value` (`long`) — The integer to format.
- **Returns**: A full, readable SI-prefixed format: values up to `999_999` return a grouped integer; values starting at `1_000_000` use an SI prefix with two decimal places (`1_000_000` → `"1.00M"`, `1_230_000_000` → `"1.23G"`).
- **Throws**: `IllegalArgumentException` (negative numbers).
- **Example**:

```javascript
const text = MMCR.getAPI().readableNumberFull(1234567890) // "1.23G"
```

##### `readableNumberFullBigInt(BigInteger value) → String`

- **Parameters**: `value` (`BigInteger`) — The arbitrary-precision integer to format.
- **Returns**: A full, readable SI-prefixed format without the precision limit of long.
- **Throws**: `IllegalArgumentException` (negative numbers).
- **Example**:

```javascript
const BigInteger = Java.loadClass("java.math.BigInteger")
const stored = new BigInteger("999999999999999999999999999999")
const text = MMCR.getAPI().readableNumberFullBigInt(stored) // "9.99E29"
```

##### `readableNumberFullBigDecimal(BigDecimal value) → String`

- **Parameters**: `value` (`BigDecimal`) — The arbitrary-precision decimal to format.
- **Returns**: A full, readable SI-prefixed format.
- **Throws**: `IllegalArgumentException` (negative numbers).
- **Example**:

```javascript
const BigDecimal = Java.loadClass("java.math.BigDecimal")
const text = MMCR.getAPI().readableNumberFullBigDecimal(new BigDecimal("1234567.89")) // "1.23M"
```

##### `readableNumberForSlot(long value, int scale, String unit) → String`

- **Parameters**: `value` (`long`) — Raw integer value; `scale` (`int`, `0..18`) — Decimal point offset; `unit` (`String`) — Unit suffix (such as `"B"` or `"FE"`).
- **Returns**: A slot string of at most 5 characters, rendering `value / 10^scale` with the given `unit` and **uppercase** SI prefixes (`""`, `"K"`, `"M"`, `"G"`, `"T"`, `"P"`, `"E"`). Excess digits are truncated rather than rounded. For example, `readableNumberForSlot(1_001, 3, "B")` returns `"1.00B"`, and `readableNumberForSlot(15_000_000, 0, "FE")` returns `"15MFE"`.
- **Throws**: `IllegalArgumentException` (negative numbers / `scale` out of range / `unit` too long to fit in the slot).
- **Example**:

```javascript
const text = MMCR.getAPI().readableNumberForSlot(1_001, 3, "B") // "1.00B"
```

##### `id(String id) → Identifier`

- **Parameters**: `id` (`String`) — Resource ID in `namespace:path` format.
- **Returns**: The parsed Minecraft `Identifier`.
- **Throws**: `IllegalArgumentException` if the string does not follow resource ID syntax.
- **Default**: None.
- **Example**:

```javascript
const recipeId = MMCR.getAPI().id("example:iron_press")
```

#### Block Predicates

##### `air() → BlockPredicate`

- **Parameters**: None.
- **Returns**: A predicate that matches air.
- **Throws**: None.
- **Default**: None.
- **Example**:

```javascript
builder.set("A", api.air())
```

##### `any() → BlockPredicate`

- **Parameters**: None.
- **Returns**: A predicate that matches any block.
- **Throws**: None.
- **Default**: None.
- **Example**:

```javascript
builder.set("X", api.any())
```

##### `coupler() → BlockPredicate`

- **Parameters**: None.
- **Returns**: A predicate that matches an MMCR module coupler.
- **Throws**: None.
- **Default**: None.
- **Example**:

```javascript
builder.set("X", api.coupler())
```

##### `block(String blockId) → BlockPredicate`

- **Parameters**: `blockId` (`String`) — Resource ID of a registered block.
- **Returns**: A predicate that matches any state of that block.
- **Throws**: `IllegalArgumentException` if the block ID is invalid or absent from the block registry.
- **Default**: None.
- **Example**:

```javascript
const casing = api.block("minecraft:iron_block")
```

##### `state(String blockStateId) → BlockPredicate`

- **Parameters**: `blockStateId` (`String`) — `namespace:block[property=value,...]`; uses the block's default state if no brackets are present.
- **Script visibility**: Only the string overload is exposed to scripts. `state(Identifier)` remains in the Java class but is hidden with `@HideFromJS`.
- **Returns**: A predicate that exactly matches the block state and its property values.
- **Throws**: `IllegalArgumentException` if the block does not exist, brackets are unclosed, properties are empty, a property name is unknown, or a property value is invalid.
- **Default**: The default block state when no properties are specified.
- **Example**:

```javascript
const log = api.state("minecraft:oak_log[axis=x]")
const stone = api.state("minecraft:stone")
const bars = api.state("minecraft:iron_bars[east=true,north=false,south=true,waterlogged=false,west=true]")
```

Sources: [KubeJSApi](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/80fd9220075a26a4bb77386a31b83fccc9ec7c3f/src/main/java/cn/howxu/mmcr/compat/kubejs/KubeJSApi.java), [Rhino property-string regression test](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/80fd9220075a26a4bb77386a31b83fccc9ec7c3f/src/test/java/cn/howxu/mmcr/compat/kubejs/IdentifierOverloadsTest.java).

##### `tag(String tagId) → BlockPredicate`

- **Parameters**: `tagId` (`String`) — Block tag ID.
- **Returns**: A predicate that matches blocks belonging to that tag.
- **Throws**: `IllegalArgumentException` if the tag ID cannot be parsed.
- **Default**: None; the tag system determines whether the tag contains any members after resources load.
- **Example**:

```javascript
builder.set("B", api.tag("c:natural_logs"))
```

##### `anyOf(BlockPredicate... children) → BlockPredicate`

- **Parameters**: `children` (`BlockPredicate...`) — At least one child predicate; both JavaScript arrays and multiple arguments can be converted to varargs.
- **Returns**: A union predicate that matches any child predicate.
- **Throws**: `IllegalArgumentException` if the array is `null` or contains no child predicates.
- **Default**: None.
- **Example**:

```javascript
const portOrStone = api.anyOf(api.block("minecraft:stone"), api.anyOfItemInput())
```

##### `anyOfItemInput() → BlockPredicate`

- **Parameters**: None.
- **Returns**: A union predicate for all registered item input ports.
- **Throws**: None.
- **Default**: Automatically includes matching ports from the current port registry.
- **Example**:

```javascript
structure.set("I", api.anyOfItemInput())
```

##### `anyOfItemOutput() → BlockPredicate`

- **Parameters**: None.
- **Returns**: A union predicate for all registered item output ports.
- **Throws**: None.
- **Default**: Automatically includes matching ports from the current port registry.
- **Example**:

```javascript
structure.set("O", api.anyOfItemOutput())
```

##### `anyOfFluidInput() → BlockPredicate`

- **Parameters**: None.
- **Returns**: A union predicate for all registered fluid input ports.
- **Throws**: None.
- **Default**: Automatically includes matching ports from the current port registry.
- **Example**:

```javascript
structure.set("F", api.anyOfFluidInput())
```

##### `anyOfFluidOutput() → BlockPredicate`

- **Parameters**: None.
- **Returns**: A union predicate for all registered fluid output ports.
- **Throws**: None.
- **Default**: Automatically includes matching ports from the current port registry.
- **Example**:

```javascript
structure.set("F", api.anyOfFluidOutput())
```

##### `anyOfEnergyInput() → BlockPredicate`

- **Parameters**: None.
- **Returns**: A union predicate for all registered energy input ports.
- **Throws**: None.
- **Default**: Automatically includes matching ports from the current port registry.
- **Example**:

```javascript
structure.set("E", api.anyOfEnergyInput())
```

##### `anyOfEnergyOutput() → BlockPredicate`

- **Parameters**: None.
- **Returns**: A union predicate for all registered energy output ports.
- **Throws**: None.
- **Default**: Automatically includes matching ports from the current port registry.
- **Example**:

```javascript
structure.set("E", api.anyOfEnergyOutput())
```

##### Combined Port Predicates

Each method below returns the union of input and output ports in the same family. Matching collects ports available for structure use by registered family ID, direction, and corresponding capability binding, not by implementation class or ID suffix. Extension, composite, and integration ports with matching family declarations are included as well. Mekanism's own ports still require Mekanism to be loaded.

| Method | Matches |
| --- | --- |
| `anyOfItemPorts()` | All item input and output ports. |
| `anyOfFluidPorts()` | All fluid input and output ports. |
| `anyOfEnergyPorts()` | All energy input and output ports. |
| `anyOfChemicalPorts()` | Mekanism chemical input and output ports. |
| `anyOfRadioactiveChemicalPorts()` | Mekanism radioactive chemical input and output ports. |
| `anyOfHeatPorts()` | Mekanism heat input and output ports. |
| `ports()` | All registered ports with valid family declarations that are available for structure use, including extension families; not just fixed built-in families such as items, fluids, and energy. |

```javascript
structure.set("P", api.anyOfItemPorts())
structure.set("A", api.ports())
```

Source: [Port family matching implementation (`6f9d7070`)](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/6f9d7070dcbddbd7556da6f0b8c56ff9a1814187/src/main/java/cn/howxu/mmcr/api/machine/definition/InterfacePredicates.java).

##### `anyOfUpgradeBus() → BlockPredicate`

- **Parameters**: None.
- **Returns**: A union predicate for all registered upgrade buses.
- **Throws**: None.
- **Default**: Automatically includes members of the current upgrade bus registry.
- **Example**:

```javascript
structure.set("U", api.anyOfUpgradeBus())
```

##### `parallelControllers() → BlockPredicate`

- **Parameters**: None.
- **Returns**: A union predicate for parallel controllers of all tiers.
- **Throws**: None.
- **Default**: Includes all currently registered parallel controller tiers.
- **Example**:

```javascript
structure.set("P", api.parallelControllers())
```

##### `smartInterface() → BlockPredicate`

- **Parameters**: None.
- **Returns**: A predicate that matches the built-in smart interface block.
- **Throws**: None.
- **Default**: Resolves the actual block through a deferred block reference.
- **Example**:

```javascript
structure.set("S", api.smartInterface())
```

##### `dataStorage() → BlockPredicate`

- **Parameters**: None.
- **Returns**: A predicate that matches the built-in data storage block.
- **Throws**: None.
- **Default**: Resolves the actual block through a deferred block reference.
- **Example**:

```javascript
structure.set("D", api.dataStorage())
```

##### `factoryController() → BlockPredicate`

- **Parameters**: None.
- **Returns**: A predicate that matches the built-in factory controller block.
- **Throws**: None.
- **Default**: Resolves the actual block through a deferred block reference.
- **Example**:

```javascript
structure.set("T", api.factoryController())
```

##### `networkInterface() → BlockPredicate`

- **Parameters**: None.
- **Returns**: A predicate that matches the built-in network interface block.
- **Throws**: None.
- **Default**: Resolves the actual block through a deferred block reference.
- **Example**:

```javascript
structure.set("N", api.networkInterface())
```

#### Port Tiers and Port Requirements {#port-requirements}

Count requirements count ports before the structure forms. Tier requirements demand **at least one port in the structure from the same family and direction that meets the minimum tier**, rather than requiring every port in that family to meet it. Both requirements can be configured together, but neither automatically adds port positions to the structure pattern; you must still bind the corresponding block predicates with `set(...)`.

##### `portRequirements(Map<String, Object> ranges) → PortRequirementSpec`

- **Parameters**: `ranges` (`Map<String,Object>`) — Keys are port family counting aliases or specific port kind IDs from the tables below. A single number specifies the minimum count; `[min, max]` specifies an inclusive range.
- **Returns**: An immutable port count requirement object.
- **Throws**: `IllegalArgumentException` if a key is blank, a value is neither a number nor a two-number array, a number is not a finite integer or is outside the `int` range, a count is negative, or the maximum is less than the minimum.
- **Default**: An empty map produces `PortRequirementSpec.none()`, with no port count requirements.
- **Example**:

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

**Built-in Port Family Counting Aliases**

Aliases count all ports in the same family and direction, regardless of specific model or tier.

| Port Family | Input Alias | Output Alias |
| --- | --- | --- |
| Items | `item_input_bus` | `item_output_bus` |
| Fluids | `fluid_input_hatch` | `fluid_output_hatch` |
| Energy | `energy_input_hatch` | `energy_output_hatch` |
| Mekanism regular chemicals | `chemical_input_hatch` | `chemical_output_hatch` |
| Mekanism radioactive chemicals | `radioactive_chemical_input_hatch` | `radioactive_chemical_output_hatch` |
| Mekanism heat | `heat_input_hatch` | `heat_output_hatch` |

Item and fluid aliases also include combined ports, extended ports, and AE2 interfaces that declare the corresponding family. Energy aliases also include extended energy hatches and Applied Flux interfaces. Regular and radioactive chemicals are counted separately, as are inputs and outputs. One combined port can contribute a count of 1 to both items and fluids.

**Specific Port Kind IDs (Complete List for This Commit)**

Specific IDs count only that model. All IDs in the table below omit the `mmcr:` namespace; integration ports have countable blocks only after the corresponding mod is loaded and the ports are registered.

| Model | Input ID | Output ID |
| --- | --- | --- |
| Standard items | `item_input_bus_tiny`, `item_input_bus_small`, `item_input_bus`, `item_input_bus_reinforced`, `item_input_bus_big`, `item_input_bus_huge`, `item_input_bus_ludicrous` | `item_output_bus_tiny`, `item_output_bus_small`, `item_output_bus`, `item_output_bus_reinforced`, `item_output_bus_big`, `item_output_bus_huge`, `item_output_bus_ludicrous` |
| Standard fluids | `fluid_input_hatch_tiny`, `fluid_input_hatch_small`, `fluid_input_hatch`, `fluid_input_hatch_reinforced`, `fluid_input_hatch_big`, `fluid_input_hatch_huge`, `fluid_input_hatch_ludicrous`, `fluid_input_hatch_vacuum` | `fluid_output_hatch_tiny`, `fluid_output_hatch_small`, `fluid_output_hatch`, `fluid_output_hatch_reinforced`, `fluid_output_hatch_big`, `fluid_output_hatch_huge`, `fluid_output_hatch_ludicrous`, `fluid_output_hatch_vacuum` |
| Standard energy | `energy_input_hatch_tiny`, `energy_input_hatch_small`, `energy_input_hatch`, `energy_input_hatch_reinforced`, `energy_input_hatch_big`, `energy_input_hatch_huge`, `energy_input_hatch_ludicrous`, `energy_input_hatch_ultimate` | `energy_output_hatch_tiny`, `energy_output_hatch_small`, `energy_output_hatch`, `energy_output_hatch_reinforced`, `energy_output_hatch_big`, `energy_output_hatch_huge`, `energy_output_hatch_ludicrous`, `energy_output_hatch_ultimate` |
| Extended items | `extended_item_input_bus_basic`, `extended_item_input_bus_advanced`, `extended_item_input_bus_reinforced`, `extended_item_input_bus_ultimate` | `extended_item_output_bus_basic`, `extended_item_output_bus_advanced`, `extended_item_output_bus_reinforced`, `extended_item_output_bus_ultimate` |
| Extended fluids | `extended_fluid_input_hatch_basic`, `extended_fluid_input_hatch_advanced`, `extended_fluid_input_hatch_reinforced`, `extended_fluid_input_hatch_ultimate` | `extended_fluid_output_hatch_basic`, `extended_fluid_output_hatch_advanced`, `extended_fluid_output_hatch_reinforced`, `extended_fluid_output_hatch_ultimate` |
| Extended energy | `extended_energy_input_hatch_reinforced`, `extended_energy_input_hatch_ultimate` | `extended_energy_output_hatch_reinforced`, `extended_energy_output_hatch_ultimate` |
| Standard combined | `combined_input_basic`, `combined_input_advanced`, `combined_input_reinforced`, `combined_input_ultimate` | `combined_output_basic`, `combined_output_advanced`, `combined_output_reinforced`, `combined_output_ultimate` |
| Extended combined | `extended_combined_input_advanced`, `extended_combined_input_reinforced`, `extended_combined_input_ultimate` | `extended_combined_output_advanced`, `extended_combined_output_reinforced`, `extended_combined_output_ultimate` |
| Mekanism regular chemicals | `chemical_input_hatch_basic`, `chemical_input_hatch_advanced`, `chemical_input_hatch_elite`, `chemical_input_hatch_ultimate` | `chemical_output_hatch_basic`, `chemical_output_hatch_advanced`, `chemical_output_hatch_elite`, `chemical_output_hatch_ultimate` |
| Mekanism radioactive chemicals | `radioactive_chemical_input_hatch` | `radioactive_chemical_output_hatch` |
| Mekanism heat | `heat_input_hatch` | `heat_output_hatch` |
| AE2 interfaces | `ae2_me_input_interface`, `ae2_me_stocking_input_interface` | `ae2_me_output_interface`, `ae2_me_async_output_interface` |
| Applied Flux interfaces (require AE2 and Applied Flux) | `appflux_me_flux_input_interface` | `appflux_me_flux_output_interface` |

AE2 also provides `ae2_me_pattern_interface`. This single port declares both item and fluid input and return-output families, so it can count toward all four directional aliases.

Note that the `normal` models for standard item, fluid, and energy ports use IDs without a suffix, such as `item_input_bus`; there is no `item_input_bus_normal`. These unsuffixed IDs are also family aliases, so count requirements count the entire family and cannot use them to restrict the count of the `normal` model alone.

Keys are strings that are **case-sensitive, are not trimmed, and do not support namespace or wildcard parsing**. Building only checks that keys are not blank, not whether they are registered. A misspelled or uncounted key such as `mmcr:item_input_bus` has an actual count of 0, so a positive minimum prevents the structure from forming. Port kind IDs and counting aliases added by addons can also be used, according to their actual registration declarations. `upgrade_bus_*`, `parallel_controller_*`, `factory_controller`, `smart_interface`, `data_storage`, and `network_interface` are not IO ports counted here.

The value `0` sets neither a minimum nor a maximum count. To prohibit a port category, use `[0, 0]`. `[n, n]` means exactly `n` ports.

##### `portTierRequirements(List<String> minimums) → PortTierRequirementSpec`

- **Parameters**: `minimums` (`List<String>`) — Each entry is a minimum-tier expression. Built-in families retain the syntax below; extension families can use `registered_alias>=N` or `namespace:family@input>=N` / `namespace:family@output>=N`.
- **Returns**: An immutable minimum port tier requirement object, using the same parser as the Java public layer's `PortTierLimits.parse(...)`.
- **Throws**: `IllegalArgumentException` if the format or tier is invalid, the family or direction is unregistered, or an alias refers to multiple different families or directions.
- **Default**: An empty list returns `PortTierRequirementSpec.none()`.
- **Example**:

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

**Built-in Family Syntax and Tiers**

`<tier>` is a placeholder that must be replaced with one of the tiers listed in that row. Tiers are ordered from lowest to highest.

| Port Family and Direction | String Syntax | All Allowed `<tier>` Values |
| --- | --- | --- |
| Item input | `item_input_bus>=<tier>` | `tiny`, `small`, `normal`, `reinforced`, `big`, `huge`, `ludicrous` |
| Item output | `item_output_bus>=<tier>` | `tiny`, `small`, `normal`, `reinforced`, `big`, `huge`, `ludicrous` |
| Fluid input | `fluid_input_hatch>=<tier>` | `tiny`, `small`, `normal`, `reinforced`, `big`, `huge`, `ludicrous`, `vacuum` |
| Fluid output | `fluid_output_hatch>=<tier>` | `tiny`, `small`, `normal`, `reinforced`, `big`, `huge`, `ludicrous`, `vacuum` |
| Energy input | `energy_input_hatch>=<tier>` | `tiny`, `small`, `normal`, `reinforced`, `big`, `huge`, `ludicrous`, `ultimate` |
| Energy output | `energy_output_hatch>=<tier>` | `tiny`, `small`, `normal`, `reinforced`, `big`, `huge`, `ludicrous`, `ultimate` |
| Mekanism regular chemical input | `chemical_input_hatch>=<tier>` | `basic`, `advanced`, `elite`, `ultimate` |
| Mekanism regular chemical output | `chemical_output_hatch>=<tier>` | `basic`, `advanced`, `elite`, `ultimate` |
| Mekanism radioactive chemical input | `radioactive_chemical_input_hatch` | No tier parameter; omit `>=`. |
| Mekanism radioactive chemical output | `radioactive_chemical_output_hatch` | No tier parameter; omit `>=`. |
| Mekanism heat input | `heat_input_hatch` | No tier parameter; omit `>=`. |
| Mekanism heat output | `heat_output_hatch` | No tier parameter; omit `>=`. |

Built-in aliases must exactly match the lowercase strings in the table. Named tiers are **case-insensitive**, so `chemical_input_hatch>=ADVANCED` is valid. The parser does not trim spaces or support wildcards or other comparison operators (such as `>`, `<=`, or `=`). The eight tiered forms must contain exactly one `>=` and must specify a tier; the four untiered forms must not have `>=any` or `>=ultimate` appended.

**Registered Extension Families**

Extension families do not need to be added to the built-in category enum; they are resolved by their declared family ID and direction. The following assumes an addon has registered the input family `example:shard` with the counting alias `shard_in`. This is not a built-in MMCR family, so the example cannot run unchanged without that registration:

```javascript
const byAlias = api.portTierRequirements(["shard_in>=3"])
const byId = api.portTierRequirements(["example:shard@input>=3"])
// Both express the same requirement: at least one shard input port must have a detection tier of 3 or higher.
structure.portTierRequirements(byId)
```

- Aliases must exactly match their registration declarations. Namespaced syntax uses `family_id@direction`, not a specific block or port kind ID; the direction must be lowercase `input` / `output`.
- Extension families use a numeric minimum detection tier `N`, from `0` to `2147483647`, in canonical decimal form such as `0` or `3`. `03`, `+3`, negative numbers, and fractions are invalid. Higher detection-tier numbers mean higher tiers, and the actual tier must be `>= N`; this does not indicate capacity.
- Registered aliases and family IDs with a direction must already exist in the current port registry. Unknown families or directions are rejected when creating the requirement. An alias that refers to multiple different families or directions is rejected as ambiguous; multiple models in the same family and direction sharing an alias are not ambiguous.
- Namespaced syntax can also identify registered built-in families, but their named-tier or untiered rules still apply; numeric tiers cannot replace built-in tier names. The legacy aliases above do not depend on whether integration ports have been registered, so these built-in requirements can still be constructed without Mekanism loaded.

For example, `chemical_input_hatch>=normal`, `chemical_input_hatch_basic>=basic`, `chemical_input_hatch`, `heat_input_hatch>=ultimate`, `radioactive_chemical_input_hatch>=any`, and `item_input_bus >= normal` all throw exceptions. Specific model IDs do not automatically become tier aliases; a key accepted by count requirements cannot be used directly on the left of a tier expression unless it is also a registered family alias.

Read requirement entries through `requirements()`. `category()` can now also be `CUSTOM`; use `familyId()` to distinguish specific extension families. Here, `familyId()` returns the underlying `Identifier`, whereas the Java public layer's `PortTierLimits.RequirementView.familyId()` returns `String`.

Tier comparisons use the detection tier declared by the family. Extension, composite, and integration ports can also satisfy requirements through their corresponding family declarations; tiers are not inferred from port ID suffixes. Chemical tiers `basic`, `advanced`, `elite`, and `ultimate` correspond to detection tiers 2, 3, 4, and 5. Radioactive chemical and heat requirements check only the family and direction and offer no tier selection. Even an `ultimate` regular chemical port cannot replace a radioactive chemical port.

Every entry in the list must be satisfied, but entries do not each reserve a separate port: one port can satisfy multiple compatible requirements. Use `portRequirements` as well when at least two ports are needed. These requirement objects can still be created when Mekanism is not loaded, but no matching ports will be available to satisfy them, so the structure cannot pass the corresponding formation checks.

##### Mekanism Tier and Presence Factory Shortcuts

The following six methods are available on `KubeJSApi` and all three builders: `MachineBuilderJS`, `MachineStructureBuilderJS`, and `MachineStructureStageBuilderJS`. They return `PortTierRequirementSpec`, not block predicates. Methods with string parameters accept all chemical tiers in the table above; tier names are case-insensitive, and spaces are not trimmed. Methods without parameters require only that a port of the corresponding family and direction exists.

| Method | Equivalent `portTierRequirements` entry |
| --- | --- |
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

Source (`6f9d7070`): [KubeJS entry point](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/6f9d7070dcbddbd7556da6f0b8c56ff9a1814187/src/main/java/cn/howxu/mmcr/compat/kubejs/KubeJSApi.java), [Shared expression parser](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/6f9d7070dcbddbd7556da6f0b8c56ff9a1814187/src/main/java/cn/howxu/mmcr/api/machine/definition/PortTiers.java), [Tier matching rules](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/6f9d7070dcbddbd7556da6f0b8c56ff9a1814187/src/main/java/cn/howxu/mmcr/api/machine/PortTierRequirementSpec.java), [Registered family parsing and validation tests](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/6f9d7070dcbddbd7556da6f0b8c56ff9a1814187/src/test/java/cn/howxu/mmcr/api/machine/PortTierRequirementSpecTest.java).

#### Recipe Inputs and Outputs

The following factories create Java IO declarations; they do not register recipes on their own. Requirements and `CustomRecipeIo` can be added to a custom tick's `MachineIoPlan` or passed to a programmatic `MachineRecipeBuilderJS`; pass `MachineIngredient` to its `inputs` / `addInput` methods. In data-driven recipes, `requirements([...])` can encode a `MachineRequirement` as JSON. You cannot pass `MachineIngredient` or `CustomRecipeIo` directly as entries in that list.

Item and fluid amounts in the facade (including `fluidStack` and the corresponding Requirement factories) go through `MachineOutput.recipeStackAmount(long)`: **values below 1 are rejected immediately, and values above `Integer.MAX_VALUE` are capped at that limit**. The `int` overloads delegate to the `long` overloads. This is not a general limit on FE/t or chemical `long` amounts, which use their own models and validation.

For the [`KubeJSApi` factories](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/6958be1c356961684faa22057ce16a40cd6b4245/src/main/java/cn/howxu/mmcr/compat/kubejs/KubeJSApi.java) below, omitting `consumeChance` or `chance` is equivalent to passing `1`. For items and fluids, values below `0` become `0`, and values above `1` or `NaN` become `1`. An out-of-range chance for a chemical raises an error.

##### `itemInput(String itemId, long count) → MachineIngredient`

- **Parameters**: `itemId` (`String`) — item ID; `count` (`long`) — input count. An `int` overload is also available.
- **Returns**: An input that matches a specific item regardless of its components, with a consumption chance of `1`.
- **Throws**: `IllegalArgumentException` if the item is unknown, the ID is invalid, or the count is below 1.
- **Example**:

```javascript
const ingredient = api.itemInput("minecraft:iron_ingot", 1)
```

##### `itemInput(String itemId, long count, float consumeChance) → MachineIngredient`

- **Parameters**: The first two parameters are the same as above; `consumeChance` (`float`) — consumption probability. Pass `0` to require a matching item without consuming it.
- **Returns**: An item `MachineIngredient` with the specified consumption chance.
- **Throws**: Same as above.
- **Example**:

```javascript
const ingredient = api.itemInput("minecraft:iron_ingot", 1, 0.5)
```

##### `tagInput(String tagId, long count) → MachineIngredient`

- **Parameters**: `tagId` (`String`) — item tag ID; `count` (`long`) — count. An `int` overload is also available.
- **Returns**: An input that matches items by tag regardless of their components, with a consumption chance of `1`.
- **Throws**: Lookup or construction fails if the tag ID is invalid, the tag does not exist, or the count is below 1. An unavailable item registry causes an `IllegalStateException`.
- **Example**:

```javascript
const ingredient = api.tagInput("c:ingots/iron", 1)
```

##### `tagInput(String tagId, long count, float consumeChance) → MachineIngredient`

- **Parameters**: The first two parameters are the same as above; `consumeChance` (`float`) — consumption probability.
- **Returns**: A tag-based item input with the specified consumption chance.
- **Throws**: Same as above.
- **Example**:

```javascript
const ingredient = api.tagInput("c:ingots/iron", 1, 0.5)
```

##### `fluidInput(String fluidId, long amount) → MachineIngredient`

- **Parameters**: `fluidId` (`String`) — fluid ID; `amount` (`long`) — fluid amount. An `int` overload is also available.
- **Returns**: A fluid input `MachineIngredient`.
- **Throws**: `IllegalArgumentException` if the fluid ID is invalid or unregistered.
- **Defaults**: None.
- **Example**:

```javascript
const water = api.fluidInput("minecraft:water", 1000)
```

##### `fluidStack(String fluidId, long amount) → FluidStack`

- **Parameters**: `fluidId` (`String`) — fluid ID; `amount` (`long`) — stack amount. An `int` overload is also available.
- **Returns**: A NeoForge `FluidStack`, which can be passed to the programmatic recipe builder's fluid output list.
- **Throws**: `IllegalArgumentException` if the fluid ID is invalid or unregistered.
- **Defaults**: None.
- **Example**:

```javascript
const output = api.fluidStack("minecraft:lava", 250)
```

##### `chemicalInput(String chemicalId, long amount) → CustomRecipeIo`

- **Parameters**: `chemicalId` (`String`) — chemical ID; `amount` (`long`) — input amount.
- **Returns**: A `mekanism:chemical` input IO using a specific chemical ID, with full consumption by default.
- **Throws**: `IllegalArgumentException` if the ID is empty or malformed, or the chemical payload does not conform to the codec.
- **Example**:

```javascript
const oxygen = api.chemicalInput("mekanism:oxygen", 1000)
```

##### `chemicalInput(String chemicalId, long amount, double consumeChance) → CustomRecipeIo`

- **Parameters**: The first two parameters are as above; `consumeChance` (`double`) — input consumption probability.
- **Returns**: A `mekanism:chemical` input IO with `consume_chance`.
- **Throws**: `IllegalArgumentException` if the ID is invalid or payload validation fails.
- **Example**:

```javascript
const oxygen = api.chemicalInput("mekanism:oxygen", 1000, 0.5)
```

##### `chemicalTagInput(String tagId, long amount) → CustomRecipeIo`

- **Parameters**: `tagId` (`String`) — chemical tag ID; `amount` (`long`) — input amount for each matching chemical.
- **Returns**: A `mekanism:chemical` input IO that matches chemicals by tag, with full consumption by default.
- **Throws**: `IllegalArgumentException` if the tag ID is empty or malformed, or payload validation fails.
- **Example**:

```javascript
const fuel = api.chemicalTagInput("mekanism:fuels", 1000)
```

##### `chemicalTagInput(String tagId, long amount, double consumeChance) → CustomRecipeIo`

- **Parameters**: The first two parameters are as above; `consumeChance` (`double`) — input consumption probability.
- **Returns**: A tag-based chemical input IO with `consume_chance`.
- **Throws**: `IllegalArgumentException` if the tag ID is invalid or payload validation fails.
- **Example**:

```javascript
const fuel = api.chemicalTagInput("mekanism:fuels", 1000, 0.5)
```

##### `chemicalOutput(String chemicalId, long amount) → CustomRecipeIo`

- **Parameters**: `chemicalId` (`String`) — chemical ID; `amount` (`long`) — output amount.
- **Returns**: A `mekanism:chemical` output with a production chance of `1`. Specify a concrete chemical ID, not a tag.
- **Throws**: `IllegalArgumentException` if the ID is invalid or payload validation fails.
- **Example**:

```javascript
const hydrogen = api.chemicalOutput("mekanism:hydrogen", 500)
```

##### `chemicalOutput(String chemicalId, long amount, double chance) → CustomRecipeIo`

- **Parameters**: The first two parameters are the same as above; `chance` (`double`) — production probability. Must be finite and between `0` and `1`, inclusive.
- **Returns**: A `mekanism:chemical` output for a specific chemical with the specified production chance.
- **Throws**: `IllegalArgumentException` if the ID is invalid, the chance is out of range, or payload validation fails.
- **Example**:

```javascript
const hydrogen = api.chemicalOutput("mekanism:hydrogen", 500, 0.75)
```

##### `heatTemperatureInput(double temperature) → CustomRecipeIo`

- **Parameters**: `temperature` (`double`) — minimum required temperature, in K.
- **Returns**: A `mekanism:temperature` input IO.
- **Throws**: `IllegalArgumentException` if the temperature is not a nonnegative finite number or payload validation fails.
- **Example**:

```javascript
const temperature = api.heatTemperatureInput(1000)
```

##### `heatOutput(double heat) → CustomRecipeIo`

- **Parameters**: `heat` (`double`) — heat output value.
- **Returns**: A `mekanism:heat` output IO.
- **Throws**: `IllegalArgumentException` if the heat is not a nonnegative finite number or payload validation fails.
- **Example**:

```javascript
const heat = api.heatOutput(250)
```

##### `energyInput(long fePerTick) → MachineIngredient`

- **Parameters**: `fePerTick` (`long`) — FE input per tick.
- **Returns**: An energy input `MachineIngredient`.
- **Throws**: Negative values are rejected during recipe build validation.
- **Defaults**: None.
- **Example**:

```javascript
const energy = api.energyInput(32)
```

##### `energyOutput(long fePerTick) → MachineIngredient`

- **Parameters**: `fePerTick` (`long`) — FE output per tick.
- **Returns**: An energy `MachineIngredient` with direction `OUTPUT`.
- **Throws**: Negative values are rejected during recipe build validation.
- **Defaults**: None.
- **Example**:

```javascript
const energy = api.energyOutput(8)
```

##### `energyRequirement(RecipeModifier.IOType io, long fePerTick) → MachineRequirement`

- **Parameters**: `io` (`RecipeModifier.IOType`) — use `api.recipeIO().INPUT` or `OUTPUT`; `fePerTick` (`long`) — FE per tick.
- **Returns**: An energy requirement that can be added to `MachineIoPlan` or a programmatic recipe's `requirements`.
- **Validation**: The facade constructs `EnergyRequirement` directly; amount validation is handled later by recipe validation or runtime execution.
- **Defaults**: The `EnergyRequirement` constructor normalizes a `null` direction to `INPUT`.
- **Example**:

```javascript
const requirement = api.energyRequirement(api.recipeIO().INPUT, 32)
```

##### `customRecipeIo(String typeId, RecipeModifier.IOType io, JsonElement payload) → CustomRecipeIo`

- **Parameters**: `typeId` (`String`) — registered requirement/output type ID; `io` (`RecipeModifier.IOType`) — input or output direction; `payload` (`JsonElement`) — JSON data accepted by the type's codec.
- **Returns**: A `CustomRecipeIo` validated against the registry and codec.
- **Throws**: `IllegalArgumentException` if the type is unregistered or the direction or payload does not conform to the type's codec.
- **Defaults**: None.
- **Example**:

```javascript
const payload = { type: "neoforge:energy", io: "input", fe_per_tick: 12 }
const custom = api.customRecipeIo("neoforge:energy", api.recipeIO().INPUT, payload)
```

##### `itemOutputRequirement(String itemId, long count) → MachineRequirement`

- **Parameters**: `itemId` (`String`) — item ID; `count` (`long`) — output count. An `int` overload is also available.
- **Returns**: An item output requirement with a production chance of `1` and no component predicates.
- **Throws**: `IllegalArgumentException` if the item is unknown, the ID is invalid, or the count is below 1.
- **Example**:

```javascript
const output = api.itemOutputRequirement("minecraft:iron_nugget", 10)
```

##### `itemOutputRequirement(String itemId, long count, float chance) → MachineRequirement`

- **Parameters**: The first two parameters are the same as above; `chance` (`float`) — production probability.
- **Returns**: An item output requirement with the specified production chance and no component predicates.
- **Throws**: Same as above.
- **Example**:

```javascript
const output = api.itemOutputRequirement("minecraft:iron_nugget", 10, 0.5)
```

##### `itemOutputRequirementWithComponents(String itemId, long count, JsonElement components) → MachineRequirement`

- **Parameters**: `itemId` (`String`) — item ID; `count` (`long`) — output count; `components` (`JsonElement`) — JSON for the `DataComponentPredicateSet` codec. An `int` overload is also available.
- **Returns**: An item output requirement with a `DataComponentPredicateSet` and a production chance of `1`. `ItemRequirement.resolvedStack()` applies decodable exact component values to a copy of the stack. Non-exact predicates do not automatically become concrete component values.
- **Throws**: `IllegalArgumentException` or a codec exception if the item is unknown, the component JSON cannot be parsed, or the count is invalid.
- **Example**:

```javascript
const output = api.itemOutputRequirementWithComponents(
    "minecraft:iron_sword", 1, { "minecraft:repair_cost": 2 }
)
```

##### `itemOutputRequirementWithComponents(String itemId, long count, JsonElement components, float chance) → MachineRequirement`

- **Parameters**: The first three parameters are the same as above; `chance` (`float`) — production probability.
- **Returns**: An item output requirement with the specified production chance. Components are resolved as above.
- **Throws**: Same as above.
- **Example**:

```javascript
const output = api.itemOutputRequirementWithComponents(
    "minecraft:iron_sword", 1, { "minecraft:repair_cost": 2 }, 0.5
)
```

##### `itemInputRequirement(String itemId, long count) → MachineRequirement`

- **Parameters**: `itemId` (`String`) — item ID; `count` (`long`) — input count. An `int` overload is also available.
- **Returns**: An item requirement with input direction and consumption probability `1`.
- **Throws**: `IllegalArgumentException` if the item is unknown, the ID is invalid, or the count is below 1.
- **Defaults**: No component predicate; full consumption.
- **Example**:

```javascript
const input = api.itemInputRequirement("minecraft:iron_ingot", 1)
```

##### `fluidInputRequirement(String fluidId, long amount) → MachineRequirement`

- **Parameters**: `fluidId` (`String`) — fluid ID; `amount` (`long`) — input amount. An `int` overload is also available.
- **Returns**: A fluid requirement with input direction.
- **Throws**: `IllegalArgumentException` if the fluid is unknown, the ID is invalid, or the amount is below 1.
- **Defaults**: None.
- **Example**:

```javascript
const input = api.fluidInputRequirement("minecraft:water", 1000)
```

##### `fluidOutputRequirement(String fluidId, long amount) → MachineRequirement`

- **Parameters**: `fluidId` (`String`) — fluid ID; `amount` (`long`) — output amount. An `int` overload is also available.
- **Returns**: A fluid output requirement with a production chance of `1`.
- **Throws**: `IllegalArgumentException` if the fluid is unknown, the ID is invalid, or the amount is below 1.
- **Example**:

```javascript
const output = api.fluidOutputRequirement("minecraft:lava", 250)
```

##### `fluidOutputRequirement(String fluidId, long amount, float chance) → MachineRequirement`

- **Parameters**: The first two parameters are the same as above; `chance` (`float`) — production probability.
- **Returns**: A fluid output requirement with the specified production chance.
- **Throws**: Same as above.
- **Example**:

```javascript
const output = api.fluidOutputRequirement("minecraft:lava", 250, 0.5)
```

#### Modifiers and Levels

##### `modifier(String target, String scope, double value, String operation, boolean chance) → MachineModifier.Numeric`

- **Parameters**: `target` (`String`) — `duration`, `energy`, `chemical`, `heat`, `output`, `parallelism`, `factory_threads`, or the compatibility-only target `recipe_threads`; `scope` (`String`) — the target's corresponding `input`, `output`, `machine`, or `recipe` scope; `value` (`double`) — modifier value; `operation` (`String`) — `add`, `multiply`, `subtract`, `divide`, or `add_ratio`; `chance` (`boolean`) — whether to affect output/chemical probabilities.
- **Returns**: A numeric machine modifier.
- **Throws**: `IllegalArgumentException` if the target and scope do not match, the operation is unknown, the value is not finite, or the target does not support `chance`.
- **Defaults**: None; `target` and `scope` are required.
- **Example**:

```javascript
const modifier = api.modifier("duration", "input", 0.5, "multiply", false)
```

The operand of `add_ratio` is a fraction of the original base value. For the same target, scope, and probability/quantity flag, the result is `(base + net fixed change + base × sum of relative changes) × combined factor`, before target-specific rounding or bounds. For a base duration of 100 ticks, `add` 20, `add_ratio` −0.1, and `multiply` 2 give 220 ticks, not 216.

Even if a product of multipliers overflows, a zero multiplier makes the result zero whether it comes first or last. If the value after additions and subtractions is already zero, multiplying it by an overflowed factor also gives zero rather than `NaN`. Recipe duration is still subject to its 1-tick minimum. See the [duration bounds test](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/e79ff5897708b9f7318b386078a1f3b243a3eb6a/src/test/java/cn/howxu/mmcr/api/recipe/EffectiveRecipeResolverTest.java).

Numeric targets map to scopes as follows: `duration` / `energy` / `chemical` / `heat` use `input`; `output` uses `output`; `parallelism` / `factory_threads` use `machine`; the legacy `recipe_threads` target still uses `recipe`, but a valid declaration no longer changes the recipe's lane quota. For example, `api.modifier("recipe_threads", "recipe", 3, "add", false)` leaves a quota of 1 at 1, not 4. `factory_threads` still adjusts the total number of factory lanes, and `parallelism` still adjusts how many batches a single execution can process. `chemical` supports `chance`, but `heat` does not. `parallelized` is a boolean target; use the boolean overload below.

##### `modifier(String target, String scope, boolean value) → MachineModifier.Parallelized`

- **Parameters**: `target` must be `parallelized`, and `scope` must be `recipe`; `value` (`boolean`) — whether to enable recipe parallelization.
- **Returns**: A boolean parallelization modifier.
- **Throws**: `IllegalArgumentException` if the target or scope is not `parallelized` / `recipe`.
- **Example**:

```javascript
const parallelized = api.modifier("parallelized", "recipe", true)
```

##### `modifierDefinition(List<MachineModifier> modifiers) → ModifierDefinition`

- **Parameters**: `modifiers` (`List<MachineModifier>`) — a list of numeric modifiers and/or parallelization modifiers.
- **Returns**: An immutable `ModifierDefinition` that can be passed to `registerModifier`.
- **Throws**: A `null` list is treated as an empty list; `null` elements in the list are rejected.
- **Defaults**: The public record treats a `null` list as empty; scripts should explicitly pass an array.
- **Example**:

```javascript
const definition = api.modifierDefinition([
    api.modifier("duration", "input", 0.75, "multiply", false)
])
```

##### `modifierUse(String modifierId, BlockPredicate replacement) → ModifierUse`

- **Parameters**: `modifierId` (`String`) — modifier ID that must be registered and allowed by the machine when the structure is submitted; `replacement` (internal `BlockPredicate`) — predicate for blocks that may be replaced when using the modifier.
- **Returns**: A `ModifierUse` for structure requirements.
- **Throws**: `IllegalArgumentException` if the ID is invalid, `any()` is supplied as a modifier replacement predicate, or the replacement is null or its structural form cannot be converted.
- **Defaults**: None.
- **Example**:

```javascript
const use = api.modifierUse("example:speed", api.block("minecraft:diamond_block"))
structure.modifier("M", use)
```

##### `levelRequirement(String typeId, String levelId) → LevelRequirement`

- **Parameters**: `typeId` (`String`) — level type ID; `levelId` (`String`) — specific level ID.
- **Returns**: A recipe level requirement bound to a type and level.
- **Throws**: `IllegalArgumentException` if the type or level is unregistered or the level belongs to another type. If `typeId` / `levelId` is an invalid `Identifier` string (it cannot be split into a namespace and path using `:`), `Identifier.parse(...)` throws `IllegalArgumentException`.
- **Defaults**: None.
- **Example**:

```javascript
const requirement = api.levelRequirement("example:coil", "example:coil_iron")
```

##### `stageRequirement(int minStage) → StageRequirement`

- **Parameters**: `minStage` (`int`) — minimum structure stage, from 1 to 64.
- **Returns**: An input-direction structure stage requirement that can be passed to `MachineRecipeBuilderJS.addRequirement(...)`.
- **Throws**: `IllegalArgumentException` if `minStage` is below 1 or above 64.
- **Example**:

```javascript
const requirement = api.stageRequirement(2)
```

##### Environment requirement factories

Use `const api = MMCR.getAPI()` to access [`KubeJSApi`](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/5150907b6f716eb236474bb4cb3c226918100822/src/main/java/cn/howxu/mmcr/compat/kubejs/KubeJSApi.java). These methods create requirements without adding them to a recipe. Pass the result to `.addRequirement(...)`, or call the [shortcut of the same name](#environment-requirements) directly on the recipe.

| Method | Return type |
| --- | --- |
| `dimensionRequirement(Object values)` / `dimensionRequirement(Object values, boolean blacklist)` | `DimensionRequirement` |
| `biomeRequirement(Object values)` / `biomeRequirement(Object values, boolean blacklist)` | `BiomeRequirement` |
| `positionRequirement(Map<String, String> axes)` | `PositionRequirement` |
| `weatherRequirement(Object values)` / `weatherRequirement(Object values, boolean blacklist)` | `WeatherRequirement` |
| `timeRequirement(Object intervals)` | `TimeRequirement` |

`values` and `intervals` accept a single string or a nonempty array of strings. The only valid keys in `axes` are `x`, `y`, and `z`, as in `{ y: "[64,)" }`. The `blacklist` argument defaults to `false`.

##### `levelSlot(String typeId) → LevelSlot`

- **Parameters**: `typeId` (`String`) — registered level type ID.
- **Returns**: A level slot that can be assigned to a structure character.
- **Throws**: `IllegalArgumentException` if the level type is unregistered.
- **Defaults**: None.
- **Example**:

```javascript
structure.set("L", api.levelSlot("example:coil"))
```

#### Smart Interfaces

##### `smartInterfaceInput(String type, float min, float max) → SmartInterfaceRequirement`

- **Parameters**: `type` (`String`) — smart interface type in the machine definition; `min` (`float`) — minimum input value; `max` (`float`) — maximum input value.
- **Returns**: A ranged input requirement.
- **Throws**: The smart interface requirement constructor throws an exception if the range is invalid or the type is empty.
- **Defaults**: None.
- **Example**:

```javascript
const requirement = api.smartInterfaceInput("temperature", 10, 50)
```

##### `smartInterfaceOutput(String type, float value) → SmartInterfaceRequirement`

- **Parameters**: `type` (`String`) — smart interface type; `value` (`float`) — required output value.
- **Returns**: A fixed-value output requirement.
- **Throws**: The smart interface requirement constructor throws an exception if the type or value is invalid.
- **Defaults**: None.
- **Example**:

```javascript
const requirement = api.smartInterfaceOutput("mode", 2)
```

#### Custom Data and Networking

##### `networkInterfaces(MachineBehaviorContext context) → List<NetworkInterfaceReference>`

- **Parameters**: `context` (`MachineBehaviorContext`) — current machine behavior callback context.
- **Returns**: A list of network interface references visible to the currently formed machine, sorted in ascending order by block position `(x, y, z)`. Returns an empty list if the machine is not formed, `context` is not on a `ServerLevel`, or no network interfaces exist.
- **Throws**: `NullPointerException("context")` if the context is null; other errors are obtained synchronously on the MMCR main thread.
- **Defaults**: Returns an empty list when no interfaces exist.
- **Example**:

```javascript
machine.tickBehavior(behavior => behavior.serverTick(ctx => {
    const interfaces = api.networkInterfaces(ctx)
}))
```

##### `sendRequest(NetworkInterfaceReference source, MachineReference target, String requestId, Object body) → void`

- **Parameters**: `source` (`NetworkInterfaceReference`) — interface sending the request; `target` (`MachineReference`) — target machine reference; `requestId` (`String`) — request handler ID; `body` (`Object`) — script object convertible to a map with string keys.
- **Returns**: Nothing; the MMCR network system delivers the request asynchronously, and the target machine invokes `requestProcess(requestId, ...)` on the next tick.
- **Throws**: `NullPointerException("source"/"target"/"body")` or `IllegalArgumentException("requestId must not be blank")` if an argument is null or empty; `IllegalArgumentException("Target is not connected to the source interface")` if the target is not in `source`'s connection list. `body` must be convertible to a map with string keys; keys cannot be empty or non-string values.
- **Defaults**: An empty map is accepted as a request body; providing at least one application-specific field is recommended.
- **Example**:

```javascript
const iface = api.networkInterfaces(ctx).get(0)
const target = iface.connections().get(0)
api.sendRequest(iface, target, "example:report", { power: 20 })
```

In actual callbacks, check whether the interface and connection lists are empty before accessing their first elements. `sendRequest` first converts the request body to the underlying `DataValue.MAP`, then parses `requestId` and enqueues the request; format errors do not return an asynchronous failure result.

##### Network Runtime Types

These references reside in `cn.howxu.mmcr.api.network` and are created by the server. Do not replace them with the `publicapi.network` types used by addon mods:

| Type | Public accessors and purpose |
| --- | --- |
| `NetworkInterfaceReference` | `position() → BlockPos`, `connections() → List<MachineReference>`. The connection list is empty if the endpoint is invalid, the dimension is missing, or the chunk is not loaded. There are no public `server()` / `source()` methods, so it cannot be used to bypass the facade when sending requests. |
| `MachineReference` | Record: `type() → Identifier`, `hash() → long`; represents the machine type and stable identity, rather than a block position. |
| `RequestBody` | `values() → Map<String, DataValue>`, `get(String key) → Optional<DataValue>`; an immutable request body. `of(Map<String, DataValue>)` rejects blank keys and null values; scripts typically let `sendRequest` construct it. |
| `RequestInfo` | Record: `requestId() → Identifier`, `peer() → MachineReference`; success callbacks use it to read the request ID and peer identity. |

`requestFailed` uses `RequestBody` / `RequestInfo` / `RequestFailureReason` from `api.network.view`, along with `api.data.view.DataStorage`; `requestProcess` uses the underlying objects in the table above and `api.data.DataStorage`. They have similar accessors in scripts, but their Java signatures differ.

##### `dataValue(Object value) → DataValue`

- **Parameters**: `value` (`Object`) — a `DataValue`, JavaScript object/map, collection, array, boolean, string, integer, floating-point number, `BigInteger`, or `BigDecimal`.
- **Returns**: An immutable `DataValue` produced by recursive conversion.
- **Throws**: `IllegalArgumentException` if the value is `null`, a map key is not a nonempty string, a floating-point number is not finite, or the object type is unsupported.
- **Defaults**: An existing `DataValue` is returned unchanged; collections and arrays are converted to lists.
- **Example**:

```javascript
const value = api.dataValue({ power: 20, labels: ["active", "safe"] })
ctx.dataStorage().set("state", value)
```

:::warning Notes

- Block predicate factories check the registry entry for `block` immediately, while tag predicates allow tags to be resolved later during resource binding.
- Property names and values in `state` must exactly match the corresponding block's state definition.
- Port IDs in `portRequirements` are registered port names, not block tags; write ranges as two-element JavaScript arrays.
- `customRecipeIo` accepts only types with registered codecs; arbitrary JSON does not automatically become custom IO.
- Map values in `dataValue` are also converted recursively; the root object of a network request must be a map, so a single number or string cannot be sent directly.
- `DataStorage.set(...)` now also accepts supported plain script values; call `api.dataValue(...)` only when you need an explicit typed wrapper or a value for a network request.
- The API facade's `smartInterfaceInput` has only a range signature; for a fixed-value requirement, use equal `min` and `max` values or the programmatic recipe builder's fixed-value overload.
:::

#### `DataValue`

Fully qualified class name: `cn.howxu.mmcr.api.data.DataValue`

`DataValue` is an immutable, type-tagged value wrapper used for data storage and network requests. In KubeJS,
you cannot call its constructor directly; create it through [`api.dataValue(...)`](#datavalue-object-value-→-datavalue)
instead. It does not implicitly convert between numeric types: an `Integer` does not automatically become a `Long`. When reading,
use the `asXxx()` accessor that matches the type written.

The implementation class declared by the KubeJS facade is `cn.howxu.mmcr.api.data.DataValue`; the Java public API's
`cn.howxu.mmcr.publicapi.data.DataValue` is a separate public view for external mods.
Do not mix the two in Java code. Scripts can use the object returned by `api.dataValue(...)` directly.

##### Supported Types

| `DataValueType` | Java type | KubeJS input example |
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
| `LIST` | `List<DataValue>` | JavaScript array or Java `Collection` |
| `MAP` | `Map<String, DataValue>` | JavaScript object or Java `Map` |

`api.dataValue(value)` performs recursive conversion in the following order:

- An existing `DataValue` is returned unchanged.
- JavaScript objects/Java `Map` instances are converted to `MAP`; keys must be nonempty strings, and values are converted recursively.
- JavaScript arrays, Java `Collection` instances, and Java arrays are converted to `LIST`; each element is converted recursively.
- Booleans, strings, `Byte`, `Short`, `Integer`, `Long`, `Float`, `Double`, `BigInteger`, and `BigDecimal` are converted to their corresponding scalar types.
- `null`, blank map keys, `NaN`, positive or negative infinity, and other Java objects all cause `IllegalArgumentException`.

##### `type() → DataValueType`

Returns the current value's type tag. The tag describes only the type actually written, not a numeric range to which the value can be converted.

##### `value() → Object`

Returns the internal value. Scalars return the corresponding Java wrapper type; composite values return `List<DataValue>` or
`Map<String, DataValue>`. Prefer `type()` and `asXxx()` for reliable type checks.

##### Safe Accessors `asXxx() → Optional<...>`

Returns a value only when the type matches exactly; otherwise, returns `Optional.empty()`. No numeric conversion is performed.

| Method | Return type | Matching type |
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

##### Typed Accessors `xxxValue() → ...`

`booleanValue()`, `stringValue()`, `byteValue()`, `shortValue()`, `intValue()`,
`longValue()`, `floatValue()`, `doubleValue()`, `bigIntegerValue()`, and
`bigDecimalValue()` return values without an `Optional` wrapper. A type mismatch throws
`IllegalStateException`, so scripts should generally prefer `asXxx().orElse(...)`.

##### Example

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

:::warning Notes

- `asInt()`, `asLong()`, `asBigInteger()`, and similar accessors read only their corresponding tags; they do not convert other integer types.
- `LIST` and `MAP` are immutable containers; their elements or key-value entries cannot be modified after the `DataValue` is created.
- For network requests, the root value must be `MAP`; passing a number, string, or list directly to `sendRequest(...)` is rejected.
- For the Java public view of `DataValue`, `DataStorage`, and transactional writes, see [Java API: Data and repositories](./JavaAPI#_14-data-and-repositories).
:::

## 5. Machine Definition Builders

### `MachineBuilderJS`

> `cn.howxu.mmcr.compat.kubejs.MachineBuilderJS` is the machine registration builder used in startup scripts, created by `MMCRStartupEventJS.createMachine`.

**Fields**

| Name | Type | Default | Description |
|------|------|------|------|
| `displayNameKey` | `String` | `null` | Translation key for the machine's display name. |
| `controllerFrontTexture` | `Identifier` | Automatic default | Controller front texture. |
| `controllerSideTexture` | `Identifier` | Automatic default | Controller side texture. |
| `controllerTopTexture` | `Identifier` | Automatic default | Controller top texture. |
| `controllerBottomTexture` | `Identifier` | Automatic default | Controller bottom texture. |
| `controllerIdleOverlayTexture` | `Identifier` | Unset | Controller idle-state overlay texture. |
| `controllerActiveOverlayTexture` | `Identifier` | Unset | Controller active-state overlay texture. |
| `allowVerticalFacing` | `boolean` | `false` | Whether the controller may face vertically. |
| `fullyRotationallySymmetric` | `boolean` | `false` | Whether the machine is fully rotationally symmetric. |
| `requireVerticalFacing` | `boolean` | `false` | Whether vertical facing is required. |
| `allowMultithreading` | `boolean` | `false` | Whether factory multithreading is allowed. |
| `allowParallelism` | `boolean` | `false` | Whether parallel controllers are allowed. |
| `maxParallelAmount` | `long` | `1` | Maximum parallel count. |
| `machineBasicBlock` | `Identifier` | Appearance default | Base block for the machine's appearance. |
| `controllerBaseTexture` | `Identifier` | Appearance default | Controller base texture. |
| `formedPortBaseTexture` | `Identifier` | Appearance default | Base texture for formed ports. |
| `runningSoundId` | `Identifier` | `null` | Running sound. |
| `finishSoundId` | `Identifier` | `null` | Completion sound. |

**Creation**

The public constructors are `MachineBuilderJS(Identifier id)` and `MachineBuilderJS(String id)`; neither has `@HideFromJS`. Scripts typically use `event.createMachine(id)` to make the startup window in which the declaration occurs clearer.

The following pure ID configuration methods accept both `String` and `Identifier`, and their ID-object overloads are now script-visible: `allowNetworkMachine`, `requestProcess`, `requestFailed`, `runningSound`, `finishSound`, `machineBasicBlock`, `appearance`, `controllerBaseTexture`, `formedPortBaseTexture`, and all `controller*Texture` methods. Both the two- and four-argument forms of `controllerTextures` accept all-string or all-`Identifier` arguments.

Varargs are handled separately: `recipePool(Identifier...)`, `host(Identifier...)`, and `anyOfPort(Identifier...)` are marked `@HideFromJS`; scripts use string varargs. The explicit no-argument `recipePool()` throws `IllegalArgumentException`, while `host()` returns the current builder without adding modules.

**Methods**

#### Basic Properties and Behavior

##### `displayNameKey(String key) → MachineBuilderJS`

- **Parameters**: `key` (`String`) — translation key; `machine.namespace.path` is recommended.
- **Returns**: The current builder.
- **Throws**: The source performs no null check; downstream registration records handle invalid display names.
- **Defaults**: When unset, the machine registration object uses the default display name fallback.
- **Example**:

```javascript
const machine = event.createMachine("example:press").displayNameKey("machine.example.press")
```

##### `localizedName(String name) → MachineBuilderJS`

- **Parameters**: `name` (`String`) — legacy name parameter.
- **Returns**: The current builder, equivalent to `displayNameKey(name)`.
- **Throws**: Same as `displayNameKey`.
- **Defaults**: None.
- **Example**:

```javascript
const machine = event.createMachine("example:press").localizedName("machine.example.press")
```
::: warning
This method is marked `@Deprecated(forRemoval = true)`; new scripts should use `displayNameKey`.
:::

##### `recipePool(String... recipePoolIds) → MachineBuilderJS`

- **Parameters**: `recipePoolIds` (`String...`) — ordered list of recipe pool IDs, with at least one entry and no duplicates.
- **Returns**: The current builder.
- **Throws**: `IllegalArgumentException` if no IDs are provided, an ID is invalid, or the list contains duplicate IDs.
- **Defaults**: The machine's own ID.
- **Example**:

```javascript
machine.recipePool("example:press", "example:secondary_press")
```

The list order is preserved and determines the machine's recipe pool selection order. A machine can belong to multiple recipe pools, but each recipe still specifies only one `recipe_pool`.

##### `expandableStructure() → MachineBuilderJS`

- **Parameters**: None.
- **Returns**: The current builder, with expandable structures set to `true`.
- **Throws**: None.
- **Defaults**: `false`.
- **Example**:

```javascript
machine.expandableStructure()
```

##### `expandableStructure(boolean expandableStructure) → MachineBuilderJS`

- **Parameters**: `expandableStructure` (`boolean`) — whether structure expansion stages are allowed.
- **Returns**: The current builder.
- **Throws**: None; consistency between structure stages and this setting is validated at runtime.
- **Defaults**: `false`.
- **Example**:

```javascript
machine.expandableStructure(true)
```

##### `role(String role) → MachineBuilderJS`

- **Parameters**: `role` (`String`) — `NORMAL`, `HOST`, or `MODULE`, parsed case-insensitively.
- **Returns**: The current builder.
- **Throws**: `IllegalArgumentException` if the role is not one of the three valid values; `createObject()` also throws if the role conflicts with the `host`/`module` declarations.
- **Defaults**: `NORMAL`, with no explicitly assigned role.
- **Example**:

```javascript
machine.role("host").host("example:module")
```

##### `host(String... moduleIds) → MachineBuilderJS`

- **Parameters**: `moduleIds` (`String...`) — module machine IDs accepted by this host; duplicates are removed while preserving insertion order.
- **Returns**: The current builder.
- **Throws**: `IllegalArgumentException` if a non-null ID cannot be parsed; an explicit `HOST` role with no modules throws at build time.
- **Defaults**: An empty set; a `null` array or `null` entries in the array are ignored.
- **Example**:

```javascript
machine.role("HOST").host("example:module_a", "example:module_b")
```

##### `module() → MachineBuilderJS`

- **Parameters**: None.
- **Returns**: The current builder, with the module flag set to `true`.
- **Throws**: An exception at build time if it conflicts with an explicit `role`.
- **Defaults**: `false`.
- **Example**:

```javascript
machine.module()
```

##### `module(boolean module) → MachineBuilderJS`

- **Parameters**: `module` (`boolean`) — whether this is a module machine.
- **Returns**: The current builder.
- **Throws**: `IllegalArgumentException` during `createObject()` or `register()` if it conflicts with an explicit role.
- **Defaults**: `false`.
- **Example**:

```javascript
machine.module(true)
```

##### `factoryThreads(int factoryThreads) → MachineBuilderJS`

- **Parameters**: `factoryThreads` (`int`) — factory thread limit.
- **Returns**: The current builder.
- **Throws**: `IllegalArgumentException` if the value is below `1`.
- **Defaults**: `1`.
- **Example**:

```javascript
machine.allowMultithreading().factoryThreads(4)
```

##### `allowMultithreading() → MachineBuilderJS`

- **Parameters**: None.
- **Returns**: The current builder, with multithreading enabled.
- **Throws**: None.
- **Defaults**: `false`.
- **Example**:

```javascript
machine.allowMultithreading()
```

##### `allowMultithreading(boolean allow) → MachineBuilderJS`

- **Parameters**: `allow` (`boolean`) — whether multithreading is allowed.
- **Returns**: The current builder.
- **Throws**: None.
- **Defaults**: `false`.
- **Example**:

```javascript
machine.allowMultithreading(false)
```

##### `allowParallelism() → MachineBuilderJS`

- **Parameters**: None.
- **Returns**: The current builder, with parallel processing enabled.
- **Throws**: None.
- **Defaults**: `false`.
- **Example**:

```javascript
machine.allowParallelism()
```

##### `allowParallelism(boolean allow) → MachineBuilderJS`

- **Parameters**: `allow` (`boolean`) — whether parallel controllers are allowed.
- **Returns**: The current builder.
- **Throws**: None.
- **Defaults**: `false`.
- **Example**:

```javascript
machine.allowParallelism(true)
```

##### `maxParallelAmount(long amount) → MachineBuilderJS`

- **Parameters**: `amount` (`long`) — maximum parallel count; supports long integers above `Integer.MAX_VALUE`.
- **Returns**: The current builder.
- **Throws**: `IllegalArgumentException` if final machine registration validation finds that the count is below `1`.
- **Defaults**: `1`.
- **Example**:

```javascript
machine.maxParallelAmount(32)
```

##### `maxParallelism(long maxParallelism) → MachineBuilderJS`

- **Parameters**: `maxParallelism` (`long`) — alias parameter for `maxParallelAmount`.
- **Returns**: The current builder, equivalent to `maxParallelAmount(maxParallelism)`.
- **Throws**: Same as `maxParallelAmount`.
- **Defaults**: `1`.
- **Example**:

```javascript
machine.maxParallelism(32)
```

##### `allowModifier(String id)` / `allowModifier(Identifier id) → MachineBuilderJS` {#allow-modifier}

Adds one modifier ID to the set this machine supports and returns the builder. The set is empty by default; adding the same ID twice does not make it count twice. The old `allowModifiers()` method, its boolean overload, and the public field of the same name have been removed. There is no switch to allow all IDs.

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

This example declares the machine before registering the two effects it references. Java or another startup script can supply those definitions instead; do not register them twice. If an ID is still unknown when startup definitions are merged, startup fails even if the machine has no structure. Allowing an ID enables the whole bundle, not an individual numeric rule within it.

- **Structure replacements:** In every stage, `modifier(symbol, use)` must reference a registered ID that the machine allows. A replacement cannot grant permission. An invalid reference prevents the structure from being committed or reloaded.
- **Upgrade Buses:** MMCR filters items by allowed modifier ID before totaling their counts and applying item caps and stacking policies. Unsupported items stay in their slots but have no effect.
- **Levels and smart interfaces:** Do not list effects carried directly by levels or modifiers computed from smart interface values here.

Source: [Script builder](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/c7153d38e60e64b9a6af2703f06b998755de42b8/src/main/java/cn/howxu/mmcr/compat/kubejs/MachineBuilderJS.java), [Cross-language startup reference tests](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/c7153d38e60e64b9a6af2703f06b998755de42b8/src/test/java/cn/howxu/mmcr/registration/ContentRegistrationCoordinatorTest.java), [Server-side structure validation](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/c7153d38e60e64b9a6af2703f06b998755de42b8/src/main/java/cn/howxu/mmcr/internal/registration/RuntimeContentCoordinator.java).

##### `allowParallelism()` / `allowParallelism(boolean allow) → MachineBuilderJS`

Enables or explicitly sets parallel controller support, which defaults to `false`; the no-argument overload is equivalent to passing `true`. Returns the current builder without immediately changing the parallel count. Use it with `maxParallelAmount(long)` to set the machine limit; whether a recipe can run in parallel is still determined by the recipe's `parallelized` setting.

```javascript
machine.allowParallelism().maxParallelAmount(32)
```

#### Controller and Appearance

##### `controllerSpec(MachineControllerSpec controllerSpec) → MachineBuilderJS`

- **Parameters**: `controllerSpec` (`MachineControllerSpec`) — a fully constructed controller specification.
- **Returns**: The current builder.
- **Throws**: The source does not immediately check for `null`; passing `null` falls back to an automatically derived specification.
- **Defaults**: Derived from the texture, facing, and tooltip fields.
- **Example**:

```javascript
const spec = Java.loadClass("cn.howxu.mmcr.api.machine.MachineControllerSpec").defaultsFor(api.id("example:press"))
machine.controllerSpec(spec)
```

##### `controllerTooltip(String... lines) → MachineBuilderJS`

- **Parameters**: `lines` (`String...`) — tooltip translation keys or text lines; blank lines and `null` entries are ignored.
- **Returns**: The current builder.
- **Throws**: No additional exceptions; a `null` array adds no content.
- **Defaults**: An empty list.
- **Example**:

```javascript
machine.controllerTooltip("tooltip.example.press.0", "tooltip.example.press.1")
```

##### `controllerTextures(String front, String otherFive) → MachineBuilderJS`

- **Parameters**: `front` (`String`) — front texture ID; `otherFive` (`String`) — texture ID shared by the remaining directions.
- **Returns**: The current builder.
- **Throws**: `IllegalArgumentException` if either ID cannot be parsed.
- **Defaults**: Uses the default controller textures when not called.
- **Example**:

```javascript
machine.controllerTextures("example:block/controller_front", "example:block/controller_side")
```

`controllerTextures` also has four-argument overloads: `controllerTextures(String front, String side, String top, String bottom)` and `controllerTextures(Identifier front, Identifier side, Identifier top, Identifier bottom)`. Both set the front, side, top, and bottom textures respectively and return the current builder. The two-argument form still sets all remaining five faces to the same texture.

##### `controllerFrontTexture(String texture) → MachineBuilderJS`

- **Parameters**: `texture` (`String`) — front texture resource ID.
- **Returns**: The current builder.
- **Throws**: `IllegalArgumentException` if the ID cannot be parsed.
- **Defaults**: The controller specification's default front texture.
- **Example**:

```javascript
machine.controllerFrontTexture("example:block/controller_front")
```

##### `controllerSideTexture(String texture) → MachineBuilderJS`

- **Parameters**: `texture` (`String`) — side texture resource ID.
- **Returns**: The current builder.
- **Throws**: `IllegalArgumentException` if the ID cannot be parsed.
- **Defaults**: The controller specification's default side texture.
- **Example**:

```javascript
machine.controllerSideTexture("example:block/controller_side")
```

##### `controllerTopTexture(String texture) → MachineBuilderJS`

- **Parameters**: `texture` (`String`) — top texture resource ID.
- **Returns**: The current builder.
- **Throws**: `IllegalArgumentException` if the ID cannot be parsed.
- **Defaults**: The controller specification's default top texture.
- **Example**:

```javascript
machine.controllerTopTexture("example:block/controller_top")
```

##### `controllerBottomTexture(String texture) → MachineBuilderJS`

- **Parameters**: `texture` (`String`) — bottom texture resource ID.
- **Returns**: The current builder.
- **Throws**: `IllegalArgumentException` if the ID cannot be parsed.
- **Defaults**: The controller specification's default bottom texture.
- **Example**:

```javascript
machine.controllerBottomTexture("example:block/controller_bottom")
```

##### `controllerTopTexture(String texture)` / `controllerBottomTexture(String texture) → MachineBuilderJS`

Sets the controller's top and bottom texture IDs, respectively, stores the parsed IDs in the corresponding fields, and returns the current builder; invalid ID syntax throws an exception. When unset, the corresponding default textures from `MachineControllerSpec.defaultsFor(id)` are used. Like the front/side methods, each has a script-visible `Identifier` overload.

##### `controllerIdleOverlayTexture(String texture) → MachineBuilderJS`

- **Parameters**: `texture` (`String`) — resource ID for the controller's idle-state overlay texture.
- **Returns**: The current builder.
- **Throws**: `IllegalArgumentException` if the ID cannot be parsed.
- **Defaults**: No idle overlay texture is rendered.
- **Example**:

```javascript
machine.controllerIdleOverlayTexture("example:block/controller_idle_overlay")
```

##### `controllerActiveOverlayTexture(String texture) → MachineBuilderJS`

- **Parameters**: `texture` (`String`) — resource ID for the controller's active-state overlay texture.
- **Returns**: The current builder.
- **Throws**: `IllegalArgumentException` if the ID cannot be parsed.
- **Defaults**: No active overlay texture is rendered.
- **Example**:

```javascript
machine.controllerActiveOverlayTexture("example:block/controller_active_overlay")
```

##### `allowVerticalFacing() → MachineBuilderJS`

- **Parameters**: None.
- **Returns**: The builder, with vertical facing enabled.
- **Throws**: None.
- **Defaults**: `false`.
- **Example**:

```javascript
machine.allowVerticalFacing()
```

##### `allowVerticalFacing(boolean allow) → MachineBuilderJS`

- **Parameters**: `allow` (`boolean`) — whether vertical facing is allowed.
- **Returns**: The current builder.
- **Throws**: None.
- **Defaults**: `false`.
- **Example**:

```javascript
machine.allowVerticalFacing(true)
```

##### `fullyRotationallySymmetric() → MachineBuilderJS`

- **Parameters**: None.
- **Returns**: The builder, with full rotational symmetry enabled.
- **Throws**: None.
- **Defaults**: `false`.
- **Example**:

```javascript
machine.fullyRotationallySymmetric()
```

##### `fullyRotationallySymmetric(boolean symmetric) → MachineBuilderJS`

- **Parameters**: `symmetric` (`boolean`) — whether the machine is fully rotationally symmetric.
- **Returns**: The current builder.
- **Throws**: None.
- **Defaults**: `false`.
- **Example**:

```javascript
machine.fullyRotationallySymmetric(true)
```

##### `requireVerticalFacing() → MachineBuilderJS`

- **Parameters**: None.
- **Returns**: The builder, with vertical facing required; also automatically enables `allowVerticalFacing`.
- **Throws**: None.
- **Defaults**: `false`.
- **Example**:

```javascript
machine.requireVerticalFacing()
```

##### `requireVerticalFacing(boolean required) → MachineBuilderJS`

- **Parameters**: `required` (`boolean`) — whether vertical facing is required; setting it to `true` also allows vertical facing.
- **Returns**: The current builder.
- **Throws**: None.
- **Defaults**: `false`.
- **Example**:

```javascript
machine.requireVerticalFacing(true)
```

##### `machineBasicBlock(String blockId) → MachineBuilderJS`

- **Parameters**: `blockId` (`String`) — base appearance block ID.
- **Returns**: The current builder.
- **Throws**: `IllegalArgumentException` if the ID cannot be parsed; missing resources are handled by the appearance system.
- **Defaults**: The appearance's default base block.
- **Example**:

```javascript
machine.machineBasicBlock("minecraft:smooth_basalt")
```

##### `controllerBaseTexture(String textureId) → MachineBuilderJS`

- **Parameters**: `textureId` (`String`) — controller base texture ID.
- **Returns**: The current builder.
- **Throws**: `IllegalArgumentException` if the ID cannot be parsed.
- **Defaults**: Derived from the base appearance block.
- **Example**:

```javascript
machine.controllerBaseTexture("example:block/controller_base")
```

##### `formedPortBaseTexture(String textureId) → MachineBuilderJS`

- **Parameters**: `textureId` (`String`) — base texture ID for formed ports.
- **Returns**: The current builder.
- **Throws**: `IllegalArgumentException` if the ID cannot be parsed.
- **Defaults**: Derived from the base appearance block.
- **Example**:

```javascript
machine.formedPortBaseTexture("example:block/formed_port_base")
```

##### `appearance(String machineBasicBlock) → MachineBuilderJS`

- **Parameters**: `machineBasicBlock` (`String`), the base appearance block ID.
- **Returns**: Equivalent to `machineBasicBlock(machineBasicBlock)`.
- **Throws**: Same as `machineBasicBlock(String)`.
- **Default**: The default appearance.
- **Example**:

```javascript
machine.appearance("minecraft:green_terracotta")
```

#### Behavior Callbacks

##### `recipeBehavior(Consumer<MachineBehaviorBuilderJS> builder) → MachineBuilderJS`

- **Parameters**: `builder` (`Consumer<MachineBehaviorBuilderJS>`), a callback for configuring recipe behavior.
- **Returns**: The current builder.
- **Throws**: `IllegalStateException` if tick behavior has already been selected; a null callback is also rejected.
- **Default**: `RecipeBehavior.defaults()`.
- **Example**:

```javascript
machine.recipeBehavior(behavior => behavior.recipeTick(ctx => {
    ctx.machineContext().screenText().append(api.screenScope().OPERATION, api.id("example:running"), Text.literal("Running"))
}))
```

##### `tickBehavior(Consumer<MachineBehaviorBuilderJS> builder) → MachineBuilderJS`

- **Parameters**: `builder` (`Consumer<MachineBehaviorBuilderJS>`), a callback for configuring direct server tick behavior.
- **Returns**: The current builder.
- **Throws**: `IllegalStateException` if recipe behavior has already been selected or `preServerTick`/`postServerTick` has already been configured; a null callback is also rejected.
- **Default**: Uses the default recipe behavior if this method is not called.
- **Example**:

```javascript
machine.tickBehavior(behavior => behavior.serverTick(ctx => {
    if (!ctx.isDue(20)) return
    const plan = ctx.ioPlan()
}))
```

##### `preServerTick(Consumer<MachineBehaviorContext> callback) → MachineBuilderJS`

- **Parameters**: `callback` (`Consumer<MachineBehaviorContext>`), a callback executed before each server tick of a recipe machine.
- **Returns**: The current builder.
- **Throws**: `IllegalStateException` if tick behavior has been selected; `NullPointerException` if the callback is null.
- **Default**: Uses the recipe behavior's default pre-tick callback.
- **Example**:

```javascript
machine.preServerTick(ctx => {
    const storage = ctx.dataStorage()
})
```

##### `postServerTick(Consumer<MachineBehaviorContext> callback) → MachineBuilderJS`

- **Parameters**: `callback` (`Consumer<MachineBehaviorContext>`), a callback executed after each server tick of a recipe machine.
- **Returns**: The current builder.
- **Throws**: `IllegalStateException` if tick behavior has been selected; `NullPointerException` if the callback is null.
- **Default**: Uses the recipe behavior's default post-tick callback.
- **Example**:

```javascript
machine.postServerTick(ctx => {
    ctx.screenText().append(api.screenScope().OPERATION, api.id("example:tick"), Text.literal("Ticked"))
})
```

#### Networking

##### `networkInterface(int maxCount, int maxConnections) → MachineBuilderJS`

- **Parameters**: `maxCount` (`int`), the number of network interfaces allowed on the machine; `maxConnections` (`int`), the maximum number of connections allowed per network interface.
- **Returns**: The current builder.
- **Throws**: An exception during machine creation/registration if a value is negative or exceeds the registrar's constraints.
- **Default**: Both values are `0`, meaning network interface support is disabled.
- **Example**:

```javascript
machine.networkInterface(1, 16)
```

##### `allowNetworkMachine(String machineId) → MachineBuilderJS`

- **Parameters**: `machineId` (`String`), the ID of a target machine allowed to communicate with this machine.
- **Returns**: The current builder.
- **Throws**: `IllegalArgumentException` if the ID cannot be parsed; the network registrar may validate the target during the final build.
- **Default**: The allowlist is empty.
- **Example**:

```javascript
machine.allowNetworkMachine("example:network_center")
```

##### `requestProcess(String requestId, RequestProcess process) → MachineBuilderJS`

- **Parameters**: `requestId` (`String`) — the request ID; `process` (`cn.howxu.mmcr.api.network.RequestProcess`) — a four-argument callback `(body, request, senderStorage, receiverStorage)`. `body` and `request` are `api.network.RequestBody` and `api.network.RequestInfo`, respectively; use `body.get("power").flatMap(v => v.asDouble())` to retrieve a value and `request.peer().hash()` to read the peer identifier. Both storage arguments are underlying `api.data.DataStorage` objects and are `null` when no data storage is present, so check for null. This success callback uses `requestProcessInternal`, rather than a `publicapi` callback.
- **Returns**: The current builder.
- **Throws**: `IllegalArgumentException` if the ID cannot be parsed, is empty, or is registered more than once; `NullPointerException` if the handler is null.
- **Default**: No handler.
- **Example**:

```javascript
machine.requestProcess("example:report", (body, request, senderStorage, receiverStorage) => {
    if (receiverStorage == null) return
    const reported = body.get("power").flatMap(v => v.asDouble()).orElse(0)
    receiverStorage.set("power_" + request.peer().hash(), api.dataValue(reported))
})
```

##### `requestFailed(String requestId, RequestFailed failure) → MachineBuilderJS`

- **Parameters**: `requestId` (`String`) — the request ID; `failure` (`cn.howxu.mmcr.api.network.view.RequestFailed`) — a four-argument failure callback `(body, request, senderStorage, reason)`. Here, `body` / `request` / `reason` are views under `api.network.view`, and `senderStorage` is a nullable `api.data.view.DataStorage`. The success and failure callbacks use different sets of Java types.
- **Returns**: The current builder.
- **Throws**: `IllegalArgumentException` if the ID is invalid or duplicated; `NullPointerException` if the failure handler is null.
- **Default**: No failure handler.
- **Example**:

```javascript
machine.requestFailed("example:report", (body, request, senderStorage, reason) => {
    console.warn("request failed:", String(reason), "peer", String(request.peer().hash()))
})
```

#### Sounds

##### `runningSound(String soundId) → MachineBuilderJS`

- **Parameters**: `soundId` (`String`), a registered sound event ID.
- **Returns**: The current builder.
- **Throws**: `IllegalArgumentException` if the ID cannot be parsed; `ApiRegistrationException` if the sound ID fails MMCR sound validation.
- **Default**: No running sound.
- **Example**:

```javascript
machine.runningSound("minecraft:block.furnace.fire_crackle")
```

##### `finishSound(String soundId) → MachineBuilderJS`

- **Parameters**: `soundId` (`String`), a registered sound event ID.
- **Returns**: The current builder.
- **Throws**: `IllegalArgumentException` if the ID cannot be parsed; `ApiRegistrationException` if the sound ID is unregistered or invalid.
- **Default**: No completion sound.
- **Example**:

```javascript
machine.finishSound("minecraft:entity.ender_dragon.growl")
```

#### Smart Interfaces

##### `smartInterface(String type, float defaultValue) → SmartInterfaceTypeBuilderJS`

- **Parameters**: `type` (`String`) — the smart interface type name; `defaultValue` (`float`) — the default value, also used as the minimum for this overload.
- **Returns**: A temporary `SmartInterfaceTypeBuilderJS`; you must call `end()` to add it to the machine.
- **Throws**: `IllegalArgumentException` during `end()`/machine construction if the type is empty or the final range is invalid.
- **Default**: The maximum is `Float.MAX_VALUE`, `priority` is `0` (currently unused for runtime ordering or interface selection), and the value type is `float`.
- **Example**:

```javascript
machine.smartInterface("speed", 1).end()
```

##### `smartInterface(String type, float minValue, float maxValue) → SmartInterfaceTypeBuilderJS`

- **Parameters**: `type` (`String`) — the type name; `minValue` (`float`) — the minimum; `maxValue` (`float`) — the maximum.
- **Returns**: A temporary builder for configuring the smart interface type.
- **Throws**: `IllegalArgumentException` if the range contains nonfinite values, the minimum exceeds the maximum, or an integer type's range contains fractional values.
- **Default**: The default value is `minValue`, `priority` is `0` (currently unused for runtime ordering or interface selection), and the value type is `float`.
- **Example**:

```javascript
machine.smartInterface("temperature", 0, 100).priority(5).end()
```

##### `shareSmartInterface() → MachineBuilderJS`

- **Parameters**: None.
- **Returns**: Enables a single smart interface block to bind to multiple controllers of the same machine type, and returns the builder.
- **Throws**: None.
- **Default**: `false`.
- **Example**:

```javascript
machine.shareSmartInterface()
```

##### `shareSmartInterface(boolean share) → MachineBuilderJS`

- **Parameters**: `share` (`boolean`), whether a single smart interface block can bind to multiple controllers of the same machine type; when enabled, these controllers read the same interface values.
- **Returns**: The current builder.
- **Throws**: None.
- **Default**: `false`.
- **Example**:

```javascript
machine.shareSmartInterface(true)
```

##### Smart Interface Function Modifiers

The old `min/max/atMin/atMax` endpoint overloads of `XxxByInterface` have been removed. Pass a `DoubleUnaryOperator mapping` instead; Rhino accepts JavaScript arrow functions directly. The function receives the actual interface value and returns an operation operand, not the final recipe value. For example, returning `0.5` with the default `MULTIPLY` means multiplying by `0.5`; returning `5` with `ADD` means adding `5`.

Functions must depend only on the input value and return a finite number. Do not read the world, random numbers, or time, or modify external state. The library does not interpolate or clamp automatically; implement any piecewise logic or clamping inside the function. `smartInterface(type, min, max)` still declares the interface value range, but no longer provides endpoint mappings for modifier functions.

All methods return the current `MachineBuilderJS`. Omitting the operation uses `MULTIPLY`. Methods with an operation overload accept `ADD` / `MULTIPLY` / `SUBTRACT` / `DIVIDE` / `ADD_RATIO` from `api.modifierOperation()`, not arbitrary strings. For example, `.durationByInterface("signal", v => -v / 10, api.modifierOperation().ADD_RATIO)` subtracts 10% of the base duration when the interface value is 1. Item, fluid, chemical, and heat quantity helpers have no additional operation-parameter overload. Resource output methods normalize the target to `output`.

Creating a declaration validates the interface type name, target, and chance flag without executing the mapping function. A `null` `mapping` throws `NullPointerException`; a blank type name or unsupported target combination throws `IllegalArgumentException`. Nonfinite inputs or results of `NaN` / positive or negative infinity are rejected during evaluation; exceptions from the function are not detected in advance during registration. The controller evaluates functions when refreshing smart modifiers, not necessarily every tick. If an individual mapping throws `RuntimeException`, it logs the error, skips that modifier, and continues with other rules. Each interface block with a value of the corresponding type generates modifiers for each rule. Multiple rules still stack; they are not automatically selected mutually exclusively by ranges inside the functions. JEI displays only function mapping metadata, without sampling functions or displaying the old endpoint ranges.

Source (`0b4e5f32`): [Builder signatures](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/0b4e5f32265a19314bfca1134b74450f7d2e9018/src/main/java/cn/howxu/mmcr/compat/kubejs/MachineBuilderJS.java), [Function evaluation and validation](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/0b4e5f32265a19314bfca1134b74450f7d2e9018/src/main/java/cn/howxu/mmcr/api/machine/SmartInterfaceModifier.java), [Rhino function tests](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/0b4e5f32265a19314bfca1134b74450f7d2e9018/src/test/java/cn/howxu/mmcr/compat/kubejs/KubeJSApiTest.java).

:::warning Current Implementation Note
`itemInputByInterface(...)`, `itemInputChanceByInterface(...)`, `fluidInputByInterface(...)`, and `fluidInputChanceByInterface(...)` have function signatures, but current target validation still rejects the `item` / `fluid` input scope. Calling them immediately throws `IllegalArgumentException` without executing the function.
:::

##### `durationByInterface(String type, DoubleUnaryOperator mapping) → MachineBuilderJS`

- **Parameters**: `type` (`String`) — the smart interface type name; `mapping` (`DoubleUnaryOperator`) — converts the actual interface value to an operation operand for recipe duration.
- **Returns**: The current builder.
- **Throws**: See the declaration validation and runtime evaluation rules at the start of this section.
- **Default**: The operation is `MULTIPLY`.

```javascript
machine.durationByInterface("temperature", value => 2 - value * 0.015)
```

##### `durationByInterface(String type, DoubleUnaryOperator mapping, RecipeModifier.Operation operation) → MachineBuilderJS`

- **Parameters**: `type` (`String`) — the smart interface type name; `mapping` (`DoubleUnaryOperator`) — converts the actual interface value to an operation operand for recipe duration. `operation` (`RecipeModifier.Operation`) — the operation.
- **Returns**: The current builder.
- **Throws**: See the declaration validation and runtime evaluation rules at the start of this section.
- **Default**: A `null` `operation` uses `MULTIPLY`.

```javascript
const operation = MMCR.getAPI().modifierOperation()
machine.durationByInterface("temperature", value => 2 - value * 0.015, operation.ADD)
```

##### `energyByInterface(String type, DoubleUnaryOperator mapping) → MachineBuilderJS`

- **Parameters**: `type` (`String`) — the smart interface type name; `mapping` (`DoubleUnaryOperator`) — converts the actual interface value to an operation operand for energy input.
- **Returns**: The current builder.
- **Throws**: See the declaration validation and runtime evaluation rules at the start of this section.
- **Default**: The operation is `MULTIPLY`.

```javascript
machine.energyByInterface("mode", value => Math.pow(2, value - 1))
```

##### `energyByInterface(String type, DoubleUnaryOperator mapping, RecipeModifier.Operation operation) → MachineBuilderJS`

- **Parameters**: `type` (`String`) — the smart interface type name; `mapping` (`DoubleUnaryOperator`) — converts the actual interface value to an operation operand for energy input. `operation` (`RecipeModifier.Operation`) — the operation.
- **Returns**: The current builder.
- **Throws**: See the declaration validation and runtime evaluation rules at the start of this section.
- **Default**: A `null` `operation` uses `MULTIPLY`.

```javascript
const operation = MMCR.getAPI().modifierOperation()
machine.energyByInterface("mode", value => Math.pow(2, value - 1), operation.MULTIPLY)
```

##### `itemInputByInterface(String type, DoubleUnaryOperator mapping) → MachineBuilderJS`

- **Parameters**: `type` (`String`) — the smart interface type name; `mapping` (`DoubleUnaryOperator`) — converts the actual interface value to an operation operand for item input amount.
- **Returns**: The current builder.
- **Throws**: Current target validation does not support `item` / `input`; calling this method throws `IllegalArgumentException`.
- **Default**: The operation is `MULTIPLY`.

##### `itemOutputByInterface(String type, DoubleUnaryOperator mapping) → MachineBuilderJS`

- **Parameters**: `type` (`String`) — the smart interface type name; `mapping` (`DoubleUnaryOperator`) — converts the actual interface value to an operation operand for output amount.
- **Returns**: The current builder.
- **Throws**: See the declaration validation and runtime evaluation rules at the start of this section.
- **Default**: The operation is `MULTIPLY`.

```javascript
machine.itemOutputByInterface("batch", value => value)
```

##### `itemInputChanceByInterface(String type, DoubleUnaryOperator mapping) → MachineBuilderJS`

- **Parameters**: `type` (`String`) — the smart interface type name; `mapping` (`DoubleUnaryOperator`) — converts the actual interface value to an operation operand for item input consumption chance.
- **Returns**: The current builder.
- **Throws**: Current target validation does not support `item` / `input`; calling this method throws `IllegalArgumentException`.
- **Default**: The operation is `MULTIPLY`.

##### `itemInputChanceByInterface(String type, DoubleUnaryOperator mapping, RecipeModifier.Operation operation) → MachineBuilderJS`

- **Parameters**: `type` (`String`) — the smart interface type name; `mapping` (`DoubleUnaryOperator`) — converts the actual interface value to an operation operand for item input consumption chance. `operation` (`RecipeModifier.Operation`) — the operation.
- **Returns**: The current builder.
- **Throws**: Current target validation does not support `item` / `input`; calling this method throws `IllegalArgumentException`.
- **Default**: A `null` `operation` uses `MULTIPLY`.

##### `itemOutputChanceByInterface(String type, DoubleUnaryOperator mapping) → MachineBuilderJS`

- **Parameters**: `type` (`String`) — the smart interface type name; `mapping` (`DoubleUnaryOperator`) — converts the actual interface value to an operation operand for output chance.
- **Returns**: The current builder.
- **Throws**: See the declaration validation and runtime evaluation rules at the start of this section.
- **Default**: The operation is `MULTIPLY`.

```javascript
machine.itemOutputChanceByInterface("quality", value => 0.5 + value * 0.5)
```

##### `itemOutputChanceByInterface(String type, DoubleUnaryOperator mapping, RecipeModifier.Operation operation) → MachineBuilderJS`

- **Parameters**: `type` (`String`) — the smart interface type name; `mapping` (`DoubleUnaryOperator`) — converts the actual interface value to an operation operand for output chance. `operation` (`RecipeModifier.Operation`) — the operation.
- **Returns**: The current builder.
- **Throws**: See the declaration validation and runtime evaluation rules at the start of this section.
- **Default**: A `null` `operation` uses `MULTIPLY`.

```javascript
const operation = MMCR.getAPI().modifierOperation()
machine.itemOutputChanceByInterface("quality", value => 0.5 + value * 0.5, operation.MULTIPLY)
```

##### `fluidInputByInterface(String type, DoubleUnaryOperator mapping) → MachineBuilderJS`

- **Parameters**: `type` (`String`) — the smart interface type name; `mapping` (`DoubleUnaryOperator`) — converts the actual interface value to an operation operand for fluid input amount.
- **Returns**: The current builder.
- **Throws**: Current target validation does not support `fluid` / `input`; calling this method throws `IllegalArgumentException`.
- **Default**: The operation is `MULTIPLY`.

##### `fluidOutputByInterface(String type, DoubleUnaryOperator mapping) → MachineBuilderJS`

- **Parameters**: `type` (`String`) — the smart interface type name; `mapping` (`DoubleUnaryOperator`) — converts the actual interface value to an operation operand for output amount.
- **Returns**: The current builder.
- **Throws**: See the declaration validation and runtime evaluation rules at the start of this section.
- **Default**: The operation is `MULTIPLY`.

```javascript
machine.fluidOutputByInterface("pressure", value => 1 + value / 100)
```

##### `fluidInputChanceByInterface(String type, DoubleUnaryOperator mapping) → MachineBuilderJS`

- **Parameters**: `type` (`String`) — the smart interface type name; `mapping` (`DoubleUnaryOperator`) — converts the actual interface value to an operation operand for fluid input consumption chance.
- **Returns**: The current builder.
- **Throws**: Current target validation does not support `fluid` / `input`; calling this method throws `IllegalArgumentException`.
- **Default**: The operation is `MULTIPLY`.

##### `fluidInputChanceByInterface(String type, DoubleUnaryOperator mapping, RecipeModifier.Operation operation) → MachineBuilderJS`

- **Parameters**: `type` (`String`) — the smart interface type name; `mapping` (`DoubleUnaryOperator`) — converts the actual interface value to an operation operand for fluid input consumption chance. `operation` (`RecipeModifier.Operation`) — the operation.
- **Returns**: The current builder.
- **Throws**: Current target validation does not support `fluid` / `input`; calling this method throws `IllegalArgumentException`.
- **Default**: A `null` `operation` uses `MULTIPLY`.

##### `fluidOutputChanceByInterface(String type, DoubleUnaryOperator mapping) → MachineBuilderJS`

- **Parameters**: `type` (`String`) — the smart interface type name; `mapping` (`DoubleUnaryOperator`) — converts the actual interface value to an operation operand for output chance.
- **Returns**: The current builder.
- **Throws**: See the declaration validation and runtime evaluation rules at the start of this section.
- **Default**: The operation is `MULTIPLY`.

```javascript
machine.fluidOutputChanceByInterface("quality", value => 0.5 + value * 0.5)
```

##### `fluidOutputChanceByInterface(String type, DoubleUnaryOperator mapping, RecipeModifier.Operation operation) → MachineBuilderJS`

- **Parameters**: `type` (`String`) — the smart interface type name; `mapping` (`DoubleUnaryOperator`) — converts the actual interface value to an operation operand for output chance. `operation` (`RecipeModifier.Operation`) — the operation.
- **Returns**: The current builder.
- **Throws**: See the declaration validation and runtime evaluation rules at the start of this section.
- **Default**: A `null` `operation` uses `MULTIPLY`.

```javascript
const operation = MMCR.getAPI().modifierOperation()
machine.fluidOutputChanceByInterface("quality", value => 0.5 + value * 0.5, operation.ADD)
```

##### `chemicalInputByInterface(String type, DoubleUnaryOperator mapping) → MachineBuilderJS`

- **Parameters**: `type` (`String`) — the smart interface type name; `mapping` (`DoubleUnaryOperator`) — converts the actual interface value to an operation operand for chemical input amount.
- **Returns**: The current builder.
- **Throws**: See the declaration validation and runtime evaluation rules at the start of this section.
- **Default**: The operation is `MULTIPLY`.

##### `chemicalOutputByInterface(String type, DoubleUnaryOperator mapping) → MachineBuilderJS`

- **Parameters**: `type` (`String`) — the smart interface type name; `mapping` (`DoubleUnaryOperator`) — converts the actual interface value to an operation operand for output amount.
- **Returns**: The current builder.
- **Throws**: See the declaration validation and runtime evaluation rules at the start of this section.
- **Default**: The operation is `MULTIPLY`.

##### `chemicalInputChanceByInterface(String type, DoubleUnaryOperator mapping) → MachineBuilderJS`

- **Parameters**: `type` (`String`) — the smart interface type name; `mapping` (`DoubleUnaryOperator`) — converts the actual interface value to an operation operand for chemical input consumption chance.
- **Returns**: The current builder.
- **Throws**: See the declaration validation and runtime evaluation rules at the start of this section.
- **Default**: The operation is `MULTIPLY`.

##### `chemicalInputChanceByInterface(String type, DoubleUnaryOperator mapping, RecipeModifier.Operation operation) → MachineBuilderJS`

- **Parameters**: `type` (`String`) — the smart interface type name; `mapping` (`DoubleUnaryOperator`) — converts the actual interface value to an operation operand for chemical input consumption chance. `operation` (`RecipeModifier.Operation`) — the operation.
- **Returns**: The current builder.
- **Throws**: See the declaration validation and runtime evaluation rules at the start of this section.
- **Default**: A `null` `operation` uses `MULTIPLY`.

##### `chemicalOutputChanceByInterface(String type, DoubleUnaryOperator mapping) → MachineBuilderJS`

- **Parameters**: `type` (`String`) — the smart interface type name; `mapping` (`DoubleUnaryOperator`) — converts the actual interface value to an operation operand for output chance.
- **Returns**: The current builder.
- **Throws**: See the declaration validation and runtime evaluation rules at the start of this section.
- **Default**: The operation is `MULTIPLY`.

##### `chemicalOutputChanceByInterface(String type, DoubleUnaryOperator mapping, RecipeModifier.Operation operation) → MachineBuilderJS`

- **Parameters**: `type` (`String`) — the smart interface type name; `mapping` (`DoubleUnaryOperator`) — converts the actual interface value to an operation operand for output chance. `operation` (`RecipeModifier.Operation`) — the operation.
- **Returns**: The current builder.
- **Throws**: See the declaration validation and runtime evaluation rules at the start of this section.
- **Default**: A `null` `operation` uses `MULTIPLY`.

##### `heatInputByInterface(String type, DoubleUnaryOperator mapping) → MachineBuilderJS`

- **Parameters**: `type` (`String`) — the smart interface type name; `mapping` (`DoubleUnaryOperator`) — converts the actual interface value to an operation operand for heat input.
- **Returns**: The current builder.
- **Throws**: See the declaration validation and runtime evaluation rules at the start of this section.
- **Default**: The operation is `MULTIPLY`.

##### `heatOutputByInterface(String type, DoubleUnaryOperator mapping) → MachineBuilderJS`

- **Parameters**: `type` (`String`) — the smart interface type name; `mapping` (`DoubleUnaryOperator`) — converts the actual interface value to an operation operand for output amount.
- **Returns**: The current builder.
- **Throws**: See the declaration validation and runtime evaluation rules at the start of this section.
- **Default**: The operation is `MULTIPLY`.

Example:

```javascript
machine
    .chemicalInputByInterface("chemical_rate", value => 1 + value / 100)
    .chemicalOutputChanceByInterface("quality", value => 0.5 + value / 200, MMCR.getAPI().modifierOperation().MULTIPLY)
    .heatInputByInterface("temperature", value => 1 + value / 200)
```

#### Port Predicate and Tier Shortcuts

`MachineBuilderJS` exposes the following factory methods, which return a `BlockPredicate` or `PortTierRequirementSpec` for use in structure configuration calls that accept these types.

| Method | Returns | Description |
| --- | --- | --- |
| `anyOfItemInput()` / `anyOfItemOutput()` | `BlockPredicate` | Union of item input/output ports. |
| `anyOfFluidInput()` / `anyOfFluidOutput()` | `BlockPredicate` | Union of fluid input/output ports. |
| `anyOfEnergyInput()` / `anyOfEnergyOutput()` | `BlockPredicate` | Union of energy input/output ports. |
| `anyOfItemPorts()` / `anyOfFluidPorts()` / `anyOfEnergyPorts()` | `BlockPredicate` | Union of inputs and outputs in the corresponding port family. |
| `anyOfChemicalPorts()` / `anyOfRadioactiveChemicalPorts()` / `anyOfHeatPorts()` | `BlockPredicate` | Union of Mekanism chemical, radioactive chemical, or heat ports. |
| `anyOfUpgradeBus()` | `BlockPredicate` | Union of all upgrade buses. |
| `anyOfPort(String...)` / `anyOfPort(api.machine.definition.BlockPredicate...)` | `BlockPredicate` | Union of the specified ports; the latter accepts another underlying predicate type. The `Identifier...` overload is Java-only. |
| `parallelControllers()` | `BlockPredicate` | Built-in parallel controllers. For the factory controller predicate, use `api.factoryController()`; the machine builder does not have that method. |
| `smartInterfaceBlock()` / `smartInterface()` | `BlockPredicate` | Built-in smart interface predicate. |
| `dataStorage()` | `BlockPredicate` | Built-in data storage predicate. |
| `itemInputTier(String)` / `itemOutputTier(String)` | `PortTierRequirementSpec` | Minimum item port tier; see [Port Requirements](#port-requirements) for all available values. |
| `fluidInputTier(String)` / `fluidOutputTier(String)` | `PortTierRequirementSpec` | Minimum fluid port tier. |
| `energyInputTier(String)` / `energyOutputTier(String)` | `PortTierRequirementSpec` | Minimum energy port tier. |
| `chemicalInputTier(String)` / `chemicalOutputTier(String)` | `PortTierRequirementSpec` | Minimum chemical port tier: `basic`, `advanced`, `elite`, `ultimate`. |
| `radioactiveChemicalInputTier()` / `radioactiveChemicalOutputTier()` | `PortTierRequirementSpec` | Requires a radioactive chemical port to be present; no tier parameter. |
| `heatInputTier()` / `heatOutputTier()` | `PortTierRequirementSpec` | Requires a heat port to be present; no tier parameter. |

Mekanism chemical, radioactive chemical, and heat port predicates match no blocks when Mekanism is not loaded.

#### Finalization

##### `createObject() → MachineRegistration`

- **Parameters**: None.
- **Returns**: An immutable `MachineRegistration`. `registration.allowedModifierIds()` returns the set of modifier IDs this machine supports.
- **Throws**: `IllegalArgumentException`/`IllegalStateException`: see the role/host/module mutual exclusion rules above; `ApiRegistrationException` if a sound ID is invalid or the machine registration window has closed.
- **Default**: No explicit defaults; unset fields use the builder's initial values.
- **Example**:

```javascript
const registration = machine.createObject()
```

##### `registerObject() → void`

- **Parameters**: None.
- **Returns**: Nothing; calls `createObject()` and submits the result to the current machine registration window.
- **Throws**: Same as `createObject()`; `ApiRegistrationException` if the machine registration window has been frozen.
- **Default**: None.
- **Example**:

```javascript
machine.registerObject()
```

##### `register() → MachineBuilderJS`

- **Parameters**: None.
- **Returns**: The current builder for continued method chaining.
- **Throws**: Same as `registerObject()`.
- **Default**: None.
- **Example**:

```javascript
event.createMachine("example:press").displayNameKey("machine.example.press").register()
```

### `SmartInterfaceTypeBuilderJS`

> An inner class defined at `cn.howxu.mmcr.compat.kubejs.MachineBuilderJS.SmartInterfaceTypeBuilderJS`. Returned by `MachineBuilderJS.smartInterface(...)`; you must call `end()` to return to the parent builder.

**Fields**

| Name | Type | Description |
|------|------|------|
| `type` | `String` | Smart interface type name. |
| `minValue` | `float` | Minimum value. |
| `maxValue` | `float` | Maximum value. |
| `priority` | `int` | Priority field in the declaration, initially `0`; currently unused for runtime ordering or interface selection. |
| `valueType` | `SmartInterfaceType.ValueType` | Value type, initially `FLOAT`. |

**Methods**

#### `priority(int priority) → SmartInterfaceTypeBuilderJS`

- **Parameters**: `priority` (`int`) — a field stored in the smart interface type declaration. The current implementation does not use it to sort or select interfaces, so neither larger nor smaller values take precedence.
- **Returns**: The current inner builder.
- **Throws**: None.
- **Default**: `0`.
- **Example**:

```javascript
machine.smartInterface("speed", 0, 100).priority(5).end()
```

The `5` is only stored. It cannot make an interface type appear first or make one interface block's value override another's, and it does not control recipe search order.

Source: [Interface type fields](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/80fd9220075a26a4bb77386a31b83fccc9ec7c3f/src/main/java/cn/howxu/mmcr/api/machine/SmartInterfaceType.java), [Interface type synchronization and parameter lists](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/80fd9220075a26a4bb77386a31b83fccc9ec7c3f/src/main/java/cn/howxu/mmcr/internal/tile/SmartInterfaceBlockEntity.java).

#### `valueType(String valueType) → SmartInterfaceTypeBuilderJS`

- **Parameters**: `valueType` (`String`) — `float` (default), `int`, or `integer`; case-insensitive.
- **Returns**: The current inner builder.
- **Throws**: `IllegalArgumentException` if the string is not an allowed value; `null` or a blank string falls back to `FLOAT`.
- **Default**: `FLOAT`.
- **Example**:

```javascript
machine.smartInterface("mode", 1, 3).valueType("integer").end()
```

#### `end() → MachineBuilderJS`

- **Parameters**: None.
- **Returns**: The parent `MachineBuilderJS`.
- **Throws**: `IllegalArgumentException` during machine definition if the range or type is invalid.
- **Default**: None.
- **Example**:

```javascript
machine.smartInterface("mode", 1, 3).priority(1).valueType("integer").end()
```

:::warning Notes

- A smart interface's minimum must be less than or equal to its maximum; the `INTEGER` type also requires both bounds and the default value to be integers.
- You can call `priority`/`valueType` in either order before `end()`; if you call a method multiple times, the last call takes effect.
- You can call `smartInterface(type, ...)` multiple times on the same `MachineBuilderJS`; duplicate type names are rejected during machine registration.
:::
## 6. Structure Builders

### `MachineStructureBuilderJS`

> `cn.howxu.mmcr.compat.kubejs.MachineStructureBuilderJS` is the server-side structure registration builder returned by `MMCRServerEventJS.createStructure`.

**Fields**

| Name | Type | Default | Description |
|------|------|------|------|
| `pattern` | `BlockArray` | Empty | Main structure pattern, accumulated through `pattern(...)`. |
| `portRequirements` | `PortRequirementSpec` | `PortRequirementSpec.none()` | Main structure port count requirements. |
| `portTierRequirements` | `PortTierRequirementSpec` | `PortTierRequirementSpec.none()` | Minimum port tiers for the main structure. |
| `dynamicPatterns` | `List<DynamicPatternSpec>` | Empty | List of dynamic patterns. |
| `requirements` | `MachineStructureRequirements` | `EMPTY` | Accumulated structure requirements (level slots, modifiers, etc.). |

**Creation**

The public constructors are `MachineStructureBuilderJS(Identifier id)` and `MachineStructureBuilderJS(String id)`. Scripts typically use `event.createStructure(id)`.

**Methods**

#### Flat Declarations

##### `stateSensitive() → MachineStructureBuilderJS`

- **Parameters**: None.
- **Returns**: The current builder; makes structure matching state-sensitive.
- **Throws**: None.
- **Default**: `false` (state-insensitive).
- **Example**:

```javascript
event.createStructure("example:press").stateSensitive()
```

##### `stateInsensitive() → MachineStructureBuilderJS`

- **Parameters**: None.
- **Returns**: The current builder; explicitly disables state sensitivity.
- **Throws**: None.
- **Default**: `false`.
- **Example**:

```javascript
event.createStructure("example:press").stateInsensitive()
```

##### `pattern(String... rows) → MachineStructureBuilderJS`

- **Parameters**: `rows` (`String...`) — multiple y rows in the same z slice; each character in a string corresponds to a different x position from left to right in that row. An empty string is treated as having zero characters.
- **Returns**: The current builder.
- **Throws**: `IllegalArgumentException` if row widths differ or the row count differs from existing slices.
- **Default**: None; before the first call, `pattern` is an empty `BlockArray`.
- **Example**:

```javascript
event.createStructure("example:press")
    .pattern("CCC", "CBC", "CCC")
```

##### `patternAll(List<List<String>> slices) → MachineStructureBuilderJS`

- **Parameters**: `slices` (`List<List<String>>`) — multiple z slices.
- **Returns**: The current builder.
- **Throws**: `IllegalArgumentException` if the list is empty or slice dimensions differ.
- **Default**: None.
- **Example**:

```javascript
structure.patternAll([
    ["CCC"],
    ["CBC"],
    ["CCC"]
])
```

##### `set(String symbol, Object value) → MachineStructureBuilderJS`

- **Parameters**: `symbol` (`String`) — a single-character pattern symbol; `value` (`Object`) — a `String` (block ID), `Block`, `BlockState`, internal `BlockPredicate`, or `LevelSlot`.
- **Returns**: The current builder.
- **Throws**: `IllegalArgumentException` if the symbol is not a single non-space character; `IllegalStateException` if the symbol does not exist in the current pattern.
- **Default**: Unbound characters remain `air()`.
- **Example**:

```javascript
structure.set("C", "minecraft:iron_block")
structure.set("L", api.levelSlot("example:coil"))
```

##### `controller(String symbol) → MachineStructureBuilderJS`

- **Parameters**: `symbol` (`String`) — the controller character.
- **Returns**: The current builder.
- **Throws**: `IllegalArgumentException` if the symbol is not a single non-space character; `IllegalStateException` if the symbol does not appear in `pattern(...)`.
- **Default**: The script builder calls `noController()` during initialization and does not infer the controller character; you must explicitly call `controller(symbol)`.
- **Example**:

```javascript
structure.controller("C")
```

##### `modifier(String symbol, ModifierUse use) → MachineStructureBuilderJS`

- **Parameters**: `symbol` (`String`) — the pattern character; `use` (`ModifierUse`) — modifier usage rules created with `KubeJSApi.modifierUse(...)`.
- **Returns**: The current builder.
- **Throws**: `IllegalArgumentException` if the symbol is not a single non-space character; `NullPointerException` if `use` is null. This call records the replacement. When the structure is submitted, MMCR also checks that the modifier is registered and [allowed by the machine](#allow-modifier).
- **Default**: None.
- **Example**:

```javascript
const api = event.getAPI()
structure.modifier("M", api.modifierUse("example:speed", api.block("minecraft:diamond_block")))
```

##### `portRequirements(PortRequirementSpec requirements) → MachineStructureBuilderJS`

- **Parameters**: `requirements` (`PortRequirementSpec`) — typically created with `api.portRequirements(...)`.
- **Returns**: The current builder.
- **Throws**: `NullPointerException` if `requirements` is null.
- **Default**: `PortRequirementSpec.none()`.
- **Example**:

```javascript
structure.portRequirements(api.portRequirements({ item_input_bus: 1 }))
```

##### `portTierRequirements(PortTierRequirementSpec requirements) → MachineStructureBuilderJS`

- **Parameters**: `requirements` (`PortTierRequirementSpec`) — typically created with `api.portTierRequirements(...)`.
- **Returns**: The current builder.
- **Throws**: `NullPointerException` if `requirements` is null.
- **Default**: `PortTierRequirementSpec.none()`.
- **Example**:

```javascript
structure.portTierRequirements(api.portTierRequirements(["item_input_bus>=normal"]))
```

##### `dynamicPattern(DynamicPatternSpec pattern) → MachineStructureBuilderJS`

- **Parameters**: `pattern` (`DynamicPatternSpec`) — a dynamic pattern definition.
- **Returns**: The current builder.
- **Throws**: `NullPointerException` if `pattern` is null.
- **Default**: An empty list.
- **Example**:

```javascript
structure.dynamicPattern(myDynamicPattern)
```

##### `build() → void`

- **Parameters**: None.
- **Returns**: Nothing; registers the current structure in the server-side KubeJS content transaction.
- **Throws**: `IllegalStateException` if no KubeJS server script loading transaction is active; other structure validation failures are handled by the transaction.
- **Default**: None.
- **Example**:

```javascript
event.createStructure("example:press")
    .pattern("C")
    .set("C", "minecraft:iron_block")
    .controller("C")
    .build()
```

#### Staged Declarations

`MachineStructureBuilderJS` supports two modes: top-level and callback-based. `pattern` / `set` / `controller` / `modifier` and `fullStructure(...)` use the top-level mode; `mainStructure` / `expandStructure` / `extension(Consumer)` use the callback-based mode. You cannot mix the two modes. `fullStructure` can wrap the pattern accumulated at the top level into a complete stage.

##### `fullStructure(PortRequirementSpec ports, PortTierRequirementSpec tiers, List<DynamicPatternSpec> dynamicPatterns, MachineStructureRequirements requirements) → MachineStructureBuilderJS`

- **Parameters**: `ports`/`tiers`/`dynamicPatterns`/`requirements` (corresponding to the parameters of `MachineStructureBuilder`'s `fullStructure(...)`) — all accept `null`, meaning no additions for that component.
- **Returns**: The current builder.
- **Throws**: `IllegalStateException` if the builder has switched to the callback-based API; transaction or `MachineStructureRequirements` validation failures propagate to the caller.
- **Default**: Merges the current `pattern/requirements` with the additional `requirements`.
- **Example**:

```javascript
structure.fullStructure(api.portRequirements({}), api.portTierRequirements([]), [], MachineStructureRequirements.EMPTY)
```

##### `fullStructure(BlockArray pattern) → MachineStructureBuilderJS`

- **Parameters**: `pattern` (`BlockArray`) — the block array for the complete structure.
- **Returns**: The current builder.
- **Throws**: `IllegalStateException` if the builder has switched to the callback-based API; `NullPointerException` if `pattern` is null.
- **Default**: Port and dynamic pattern requirements are empty.
- **Example**:

```javascript
structure.fullStructure(blockArray)
```

##### `fullStructure(BlockArray pattern, PortRequirementSpec ports, PortTierRequirementSpec tiers, List<DynamicPatternSpec> dynamicPatterns, MachineStructureRequirements requirements) → MachineStructureBuilderJS`

- **Parameters**: `pattern` cannot be `null`; the other parameters are normalized and validated by `Declaration`.
- **Returns**: The current builder.
- **Throws**: Same as the previous two overloads.
- **Default**: Merges the current requirements.
- **Example**:

```javascript
structure.fullStructure(alt, null, null, [], MachineStructureRequirements.EMPTY)
```

##### `mainStructure(Consumer<MachineStructureStageBuilderJS> consumer) → MachineStructureBuilderJS`

- **Parameters**: `consumer` (`Consumer<MachineStructureStageBuilderJS>`) — a callback for configuring the main structure.
- **Returns**: The current builder.
- **Throws**: `IllegalStateException` if the main structure has already been declared or the flat API has been mixed in; `NullPointerException` if the consumer is null.
- **Default**: None.
- **Example**:

```javascript
structure.mainStructure(stage => stage
    .pattern("CCC", "CBC", "CCC")
    .set("C", "minecraft:iron_block")
    .controller("C")
)
```

##### `expandStructure(Consumer<MachineStructureStageBuilderJS> consumer) → MachineStructureBuilderJS`

- **Parameters**: `consumer` (`Consumer<MachineStructureStageBuilderJS>`) — a callback for configuring the expanded structure.
- **Returns**: The current builder.
- **Throws**: `IllegalStateException` if `mainStructure` has not been called first or the flat API has been mixed in; `NullPointerException` if the consumer is null.
- **Default**: None.
- **Example**:

```javascript
structure.mainStructure(stage => stage.pattern("X").set("X", "minecraft:iron_block").controller("X"))
       .expandStructure(stage => stage.pattern("XX").set("X", "minecraft:iron_block"))
```

##### `extension(BlockArray pattern) → MachineStructureBuilderJS` (Java Side)

- **Parameters**: `pattern` (`BlockArray`) — the block array for an auxiliary structure. This overload is marked `@HideFromJS`; scripts use `extension(stage => ...)`.
- **Returns**: The current builder.
- **Throws**: `IllegalStateException` if the main structure has not been declared first or the callback-based API has been mixed in; `NullPointerException` if `pattern` is null.
- **Default**: Port and dynamic pattern requirements are empty.
- **Example**:

```javascript
structure.extension(extensionBlockArray)
```

##### `extension(BlockArray pattern, PortRequirementSpec ports, PortTierRequirementSpec tiers, List<DynamicPatternSpec> dynamicPatterns, MachineStructureRequirements requirements) → MachineStructureBuilderJS`

- **Parameters**: Similar to `fullStructure`; marked `@HideFromJS`.
- **Returns**: The current builder.
- **Throws**: Same as the other `extension` overloads.
- **Default**: None.
- **Example**:

```javascript
structure.extension(ext, null, null, [], MachineStructureRequirements.EMPTY)
```

##### `extension(Consumer<MachineStructureStageBuilderJS> consumer) → MachineStructureBuilderJS`

- **Parameters**: `consumer` (`Consumer<MachineStructureStageBuilderJS>`) — a callback for configuring an auxiliary structure.
- **Returns**: The current builder.
- **Throws**: `IllegalStateException` if the main structure has not been declared first or the flat API has been mixed in; `NullPointerException` if the consumer is null.
- **Default**: None.
- **Example**:

```javascript
structure.extension(stage => stage.pattern("Y").set("Y", "minecraft:iron_block"))
```

#### Port Predicate and Tier Shortcuts

`MachineStructureBuilderJS` also exposes port predicate and tier factory methods with the same names as those in `KubeJSInterfaceHelpers`:

| Method | Returns | Description |
| --- | --- | --- |
| `anyOfItemInput()` | `BlockPredicate` | Union of all item input ports. |
| `anyOfItemOutput()` | `BlockPredicate` | Union of all item output ports. |
| `anyOfFluidInput()` | `BlockPredicate` | Union of all fluid input ports. |
| `anyOfFluidOutput()` | `BlockPredicate` | Union of all fluid output ports. |
| `anyOfEnergyInput()` | `BlockPredicate` | Union of all energy input ports. |
| `anyOfEnergyOutput()` | `BlockPredicate` | Union of all energy output ports. |
| `anyOfItemPorts()` | `BlockPredicate` | Union of all item input and output ports. |
| `anyOfFluidPorts()` | `BlockPredicate` | Union of all fluid input and output ports. |
| `anyOfEnergyPorts()` | `BlockPredicate` | Union of all energy input and output ports. |
| `anyOfChemicalPorts()` | `BlockPredicate` | Union of Mekanism chemical input and output ports. |
| `anyOfRadioactiveChemicalPorts()` | `BlockPredicate` | Union of Mekanism radioactive chemical input and output ports. |
| `anyOfHeatPorts()` | `BlockPredicate` | Union of Mekanism heat input and output ports. |
| `anyOfUpgradeBus()` | `BlockPredicate` | Union of all upgrade buses. |
| `anyOfPort(String...)` | `BlockPredicate` | Union of the specified list of port IDs. |
| `anyOfPort(Identifier...)` | `BlockPredicate` | Same as above, using an `Identifier` array; marked `@HideFromJS`, so it is not a script entry point. |
| `anyOfPort(api.machine.definition.BlockPredicate...)` | `BlockPredicate` | Union of a list of underlying definition predicates; returns `api.machine.BlockPredicate`. |
| `factoryController()` | `BlockPredicate` | Built-in factory controller. |
| `parallelControllers()` | `BlockPredicate` | All parallel controllers. |
| `smartInterface()` | `BlockPredicate` | Built-in smart interface. |
| `dataStorage()` | `BlockPredicate` | Built-in data storage. |
| `itemInputTier(String)` | `PortTierRequirementSpec` | Tier specification for item input ports. |
| `itemOutputTier(String)` | `PortTierRequirementSpec` | Tier specification for item output ports. |
| `fluidInputTier(String)` | `PortTierRequirementSpec` | Tier specification for fluid input ports. |
| `fluidOutputTier(String)` | `PortTierRequirementSpec` | Tier specification for fluid output ports. |
| `energyInputTier(String)` | `PortTierRequirementSpec` | Tier specification for energy input ports. |
| `energyOutputTier(String)` | `PortTierRequirementSpec` | Tier specification for energy output ports. |
| `chemicalInputTier(String)` | `PortTierRequirementSpec` | Tier specification for chemical input ports. |
| `chemicalOutputTier(String)` | `PortTierRequirementSpec` | Tier specification for chemical output ports. |
| `radioactiveChemicalInputTier()` | `PortTierRequirementSpec` | Requires a radioactive chemical input port to be present; no tier parameter. |
| `radioactiveChemicalOutputTier()` | `PortTierRequirementSpec` | Requires a radioactive chemical output port to be present; no tier parameter. |
| `heatInputTier()` | `PortTierRequirementSpec` | Requires a heat input port to be present; no tier parameter. |
| `heatOutputTier()` | `PortTierRequirementSpec` | Requires a heat output port to be present; no tier parameter. |

See [Port Tiers and Port Requirements](#port-requirements) for all accepted string values and matching rules for each tier factory.

Mekanism chemical, radioactive chemical, and heat port predicates match no blocks when Mekanism is not loaded.

#### Finalization

##### `createObject() → MachineStructureDefinition`

- **Parameters**: None.
- **Returns**: An immutable `MachineStructureDefinition`; usable without calling `build()`, for example in unit tests.
- **Throws**: `IllegalStateException` if declaration order conflicts with the API mode; `NullPointerException` if a required field is null.
- **Default**: Falls back to an empty pattern declaration if nothing has been declared.
- **Example**:

```javascript
const definition = builder.createObject()
```

#### `PatternEntry`

> The internal record `cn.howxu.mmcr.compat.kubejs.MachineStructureBuilderJS.PatternEntry` is retained on the KubeJS side so character values already bound to a `BlockPredicate` can be reused in `set(symbol, value)`.

**Fields**

| Name | Type | Description |
|------|------|------|
| `base` | `BlockPredicate` | The base block predicate associated with the character. |

**Example**

```javascript
const entry = new (Java.loadClass("cn.howxu.mmcr.compat.kubejs.MachineStructureBuilderJS$PatternEntry"))(api.block("minecraft:iron_block"))
structure.set("X", entry)
```

:::warning Notes

- Pattern symbols must be single non-space characters; a space means the position is not checked.
- Calls to `pattern(...)` must use the same width and height; otherwise, `IllegalArgumentException` is thrown.
- The staged and flat APIs cannot be mixed; after calling `mainStructure` / `expandStructure` / `extension(Consumer)`, calling `pattern`/`set`/`controller`/`modifier` also throws `IllegalStateException`.
- The `fullStructure(BlockArray)` overloads use underlying `api.machine` types and are not marked `@HideFromJS`; both `extension(BlockArray)` overloads are hidden, so scripts use the callback overload. `pattern(List<String>)` is also hidden on both the top-level and stage builders; scripts use varargs or `patternAll`.
- `PatternEntry` does not modify requirements (modifiers or level slots); to bind multiple alternatives to the same character, call `modifier(symbol, use)` multiple times.
:::
### `MachineStructureStageBuilderJS`

> `cn.howxu.mmcr.compat.kubejs.MachineStructureStageBuilderJS` is the temporary builder passed to `mainStructure` / `expandStructure` / `extension` callbacks; it applies only to the current stage.

**Fields**

| Name | Type | Default | Description |
|------|------|------|------|
| `portRequirements` | `PortRequirementSpec` | `none` | Port count requirements for the current stage. |
| `portTierRequirements` | `PortTierRequirementSpec` | `none` | Minimum port tiers for the current stage. |
| `dynamicPatterns` | `List<DynamicPatternSpec>` | Empty | List of dynamic patterns for the current stage. |

**Methods**

#### `pattern(String... rows) → MachineStructureStageBuilderJS`

- **Parameters**: `rows` (`String...`) — multiple y rows in the same z slice.
- **Returns**: The current stage builder.
- **Throws**: `IllegalArgumentException` if row widths or heights differ.
- **Default**: None.
- **Example**:

```javascript
mainStructure(stage => stage.pattern("CCC", "CBC", "CCC"))
```

#### `patternAll(List<List<String>> slices) → MachineStructureStageBuilderJS`

- **Parameters**: `slices` (`List<List<String>>`) — multiple z slices.
- **Returns**: The current stage builder.
- **Throws**: `IllegalArgumentException` if the list is empty or slice dimensions differ.
- **Default**: None.
- **Example**:

```javascript
mainStructure(stage => stage.patternAll([
    ["CCC"],
    ["CBC"],
    ["CCC"]
]))
```

#### `set(String symbol, Object value) → MachineStructureStageBuilderJS`

- **Parameters**: `symbol` (`String`) — the character; `value` (`Object`) — a `String`, `Block`, `BlockState`, internal `BlockPredicate`, or `LevelSlot`.
- **Returns**: The current stage builder.
- **Throws**: `IllegalArgumentException` if the character is invalid; `IllegalStateException` if the character does not appear in `pattern(...)`.
- **Default**: Unbound characters remain `air()`.
- **Example**:

```javascript
mainStructure(stage => stage.set("C", "minecraft:iron_block"))
```

#### `modifier(String symbol, ModifierUse use) → MachineStructureStageBuilderJS`

- **Parameters**: `symbol` (`String`) — the character; `use` (`ModifierUse`) — created with `KubeJSApi.modifierUse(...)`.
- **Returns**: The current stage builder.
- **Throws**: `IllegalArgumentException` if the character is invalid; `NullPointerException` if `use` is null. This call records the replacement. When the structure is submitted, MMCR also checks that the modifier is registered and [allowed by the machine](#allow-modifier).
- **Default**: None.
- **Example**:

```javascript
mainStructure(stage => stage.modifier("M", api.modifierUse("example:speed", api.block("minecraft:diamond_block"))))
```

#### `controller(String symbol) → MachineStructureStageBuilderJS`

- **Parameters**: `symbol` (`String`) — the controller character.
- **Returns**: The current stage builder.
- **Throws**: `IllegalArgumentException` if the character is invalid; `IllegalStateException` if the character does not appear in `pattern(...)`.
- **Default**: The stage builder calls `noController()` during initialization; the controller character must be explicitly declared, but can be omitted for expanded/auxiliary stages that do not need one.
- **Example**:

```javascript
mainStructure(stage => stage.controller("C"))
```

#### `portRequirements(PortRequirementSpec requirements) → MachineStructureStageBuilderJS`

- **Parameters**: `requirements` (`PortRequirementSpec`) — port requirements for the current stage.
- **Returns**: The current stage builder.
- **Throws**: `NullPointerException` if `requirements` is null.
- **Default**: `PortRequirementSpec.none()`.
- **Example**:

```javascript
mainStructure(stage => stage.portRequirements(api.portRequirements({ item_input_bus: 1 })))
```

#### `portTierRequirements(PortTierRequirementSpec requirements) → MachineStructureStageBuilderJS`

- **Parameters**: `requirements` (`PortTierRequirementSpec`) — minimum port tiers for the current stage.
- **Returns**: The current stage builder.
- **Throws**: `NullPointerException` if `requirements` is null.
- **Default**: `PortTierRequirementSpec.none()`.
- **Example**:

```javascript
mainStructure(stage => stage.portTierRequirements(api.portTierRequirements(["item_input_bus>=normal"])))
```

#### `dynamicPattern(DynamicPatternSpec pattern) → MachineStructureStageBuilderJS`

- **Parameters**: `pattern` (`DynamicPatternSpec`) — a dynamic pattern.
- **Returns**: The current stage builder.
- **Throws**: `NullPointerException` if `pattern` is null.
- **Default**: An empty list.
- **Example**:

```javascript
mainStructure(stage => stage.dynamicPattern(myDynamicPattern))
```

#### Port Predicate and Tier Shortcuts

The stage builder provides port unions, built-in controller predicates, and port tier factories:

| Method | Returns | Description |
| --- | --- | --- |
| `anyOfItemInput()` / `anyOfItemOutput()` | `BlockPredicate` | Union of item input/output ports. |
| `anyOfFluidInput()` / `anyOfFluidOutput()` | `BlockPredicate` | Union of fluid input/output ports. |
| `anyOfEnergyInput()` / `anyOfEnergyOutput()` | `BlockPredicate` | Union of energy input/output ports. |
| `anyOfItemPorts()` / `anyOfFluidPorts()` / `anyOfEnergyPorts()` | `BlockPredicate` | Union of inputs and outputs in the corresponding port family. |
| `anyOfChemicalPorts()` / `anyOfRadioactiveChemicalPorts()` / `anyOfHeatPorts()` | `BlockPredicate` | Union of Mekanism chemical, radioactive chemical, or heat ports. |
| `anyOfUpgradeBus()` | `BlockPredicate` | Union of all upgrade buses. |
| `anyOfPort(String...)` / `anyOfPort(api.machine.definition.BlockPredicate...)` | `BlockPredicate` | Union of the specified ports. |
| `factoryController()` / `parallelControllers()` / `smartInterface()` | `BlockPredicate` | Built-in controller or smart interface predicates. |
| `itemInputTier(String)` / `itemOutputTier(String)` | `PortTierRequirementSpec` | Minimum item port tier; see [Port Requirements](#port-requirements) for all available values. |
| `fluidInputTier(String)` / `fluidOutputTier(String)` | `PortTierRequirementSpec` | Minimum fluid port tier. |
| `energyInputTier(String)` / `energyOutputTier(String)` | `PortTierRequirementSpec` | Minimum energy port tier. |
| `chemicalInputTier(String)` / `chemicalOutputTier(String)` | `PortTierRequirementSpec` | Minimum chemical port tier: `basic`, `advanced`, `elite`, `ultimate`. |
| `radioactiveChemicalInputTier()` / `radioactiveChemicalOutputTier()` | `PortTierRequirementSpec` | Requires a radioactive chemical port to be present; no tier parameter. |
| `heatInputTier()` / `heatOutputTier()` | `PortTierRequirementSpec` | Requires a heat port to be present; no tier parameter. |

Mekanism chemical, radioactive chemical, and heat port predicates match no blocks when Mekanism is not loaded.

#### `build() → MachineStructureDefinition.Declaration`

- **Parameters**: None.
- **Returns**: A `Declaration` object; the parent `MachineStructureBuilderJS` wraps it as a `fullStructure` or `extension` stage.
- **Throws**: `IllegalStateException` if array dimension validation is missing or `set` is inconsistent; `NullPointerException` if required data is missing.
- **Default**: Unbound characters remain `air()`.
- **Example**:

```javascript
// 在 MachineStructureBuilderJS.mainStructure(...) 回调内
stage.pattern("X").set("X", "minecraft:iron_block").controller("X")
```

:::warning Notes

- The parent builder extracts the stage declaration as soon as the `mainStructure` / `expandStructure` / `extension` callback ends; modifying a saved stage builder afterward does not change the extracted declaration.
- Characters in a stage must be declared through `pattern(...)`; you cannot use `set` for a character that is absent.
- Level slots are automatically registered in the current stage's `requirements` through `set(symbol, levelSlot)`.
:::
## 7. Recipes

### Two Types of Recipe Builders

| Approach | Object and entry point | IO parameters | Finalization and publication |
| --- | --- | --- | --- |
| Data-driven schema | `event.custom({type: "mmcr:machine_recipe", ...})` in `ServerEvents.recipes` returns a KubeJS `KubeRecipe` | JSON; the schema's `custom` accepts the direction strings `"input"` / `"output"` | KubeJS collects recipes, which are then bridged into MMCR through datapack synchronization. |
| Programmatic JavaScript bridge | `new MachineRecipeBuilderJS(String/Identifier id)`; obtain the class with `Java.loadClass` | `MachineIngredient`, `MachineRequirement`, `RecipeIoDeclaration`; `custom` accepts `RecipeModifier.IOType` | `createObject()` only constructs the recipe; `build()` registers it in the active server transaction, or uses static registration otherwise. |

Their method names are not identical. The schema provides `chemicalInputChance` and `smartInterfaceInputRange`; the programmatic builder uses `chemicalInput(..., consumeChance)` and the three-argument `smartInterfaceInput`. Do not mix up `MachineRecipeBuilderJS` with the underlying Java `api.recipe.MachineRecipeBuilder` or the add-on API's `publicapi.recipe.RecipeDraft`.

### Environment requirements {#environment-requirements}

Dimension, biome, position, weather, and time determine whether a recipe can start. All requirements must pass. They consume no resources, occupy no input ports, and do not count toward the number of input entries used to sort recipes. Once the machine has consumed the inputs, changes in weather or time do not interrupt the batch. The next batch checks the conditions again.

Both the programmatic `MachineRecipeBuilderJS` and the MMCR recipe object returned by `event.custom(...)` implement [`EnvironmentRecipeJS`](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/5150907b6f716eb236474bb4cb3c226918100822/src/main/java/cn/howxu/mmcr/compat/kubejs/EnvironmentRecipeJS.java). Each shortcut **appends** one requirement and returns the same object. You can also create a requirement with `MMCR.getAPI()` and append it with `.addRequirement(requirement)`. By contrast, `.requirements([...])` **replaces** the entire requirements list, so it can overwrite existing item inputs and outputs.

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

You can also write the weather check as `.weatherRequirement('clear')`. If you prefer datapack JSON or the `requirements` array in `event.custom`, append the following five entries after the item entries **instead of calling the shortcuts**. Use the `minecraft` namespace. The only valid `io` value is `input`, which is also the default. List fields in JSON must be arrays even when they contain just one value.

```json
[
  { "type": "minecraft:dimension", "dimensions": ["minecraft:overworld"] },
  { "type": "minecraft:biome", "biomes": ["minecraft:desert", "#minecraft:is_ocean"], "blacklist": true },
  { "type": "minecraft:position", "y": "[64,)" },
  { "type": "minecraft:weather", "weather": ["clear"] },
  { "type": "minecraft:time", "time": ["[18000,24000]", "[0,6000]"] }
]
```

- **Dimension and biome:** MMCR checks the dimension and biome at the controller block, not at the input bus or the player's position. You can mix biome IDs and `#` tags. A single dimension, biome, or weather requirement matches any listed value. Set `blacklist: true` to exclude the whole set. The example excludes both deserts and all biomes tagged as oceans.
- **Position:** Constrain at least one axis. Every specified axis must match. Square brackets include an endpoint, parentheses exclude it, and a blank endpoint leaves that side unbounded. For example, `[64,)` means 64 or higher, and `[-64,0)` covers −64 through −1. The range `(0,1)` contains no integers, and `(,)` alone imposes no limit. Neither is valid on its own.
- **Weather:** `clear`, `rain`, and `thunder` are mutually exclusive. Use `.weatherRequirement(['rain', 'thunder'])` to allow both rain and thunderstorms. Dimensions without weather always pass this check, even with a blacklist. Add a dimension requirement to restrict the recipe to the Overworld.
- **Time:** All dimensions use the Overworld clock, with 24,000 ticks per day. Each interval must be closed: `[start,end]`. The start must be 0–23999, the end 1–24000, and the start cannot exceed the end. Any matching interval counts. Tick 0 is 06:00, tick 18000 is midnight, and an end of 24000 includes tick 0 of the next cycle. For 00:00–12:00, use the two intervals above, not `[18000,6000]`.

Position and time reject the `blacklist` field even when it is `false`. JEI displays environment conditions as [information lines](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/5150907b6f716eb236474bb4cb3c226918100822/src/main/java/cn/howxu/mmcr/compat/jei/recipe/EnvironmentRecipeLine.java) rather than ingredient slots. Hold Shift while hovering over a dimension, biome, or weather line to see the allowed values.

See the [datapack decoding tests](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/5150907b6f716eb236474bb4cb3c226918100822/src/test/java/cn/howxu/mmcr/api/recipe/MachineRecipeJsonTest.java), [script examples for appending and replacing requirements](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/5150907b6f716eb236474bb4cb3c226918100822/src/gametest/kubejs/server_scripts/environment_requirements.js), [coordinate ranges](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/5150907b6f716eb236474bb4cb3c226918100822/src/main/java/cn/howxu/mmcr/api/recipe/requirement/CoordinateRange.java), [time intervals](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/5150907b6f716eb236474bb4cb3c226918100822/src/main/java/cn/howxu/mmcr/api/recipe/requirement/TimeRequirement.java), and [Java public API](JavaAPI#environment-requirements).

### `MachineRecipeBuilderJS`

Source: [MachineRecipeBuilderJS.java](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/6958be1c356961684faa22057ce16a40cd6b4245/src/main/java/cn/howxu/mmcr/compat/kubejs/MachineRecipeBuilderJS.java). This class does not extend `BuilderBase` and has no `register()` method like the machine registration builder; `MMCRServerEventJS` also has no `createRecipe` method.

#### Construction, Fields, and Defaults

The public constructors are `MachineRecipeBuilderJS(String id)` and `MachineRecipeBuilderJS(Identifier id)`. The ID must be parseable; you must then call `recipePool` to set the recipe pool. Public fields are `recipePoolId`, `tickTime=40`, `inputs`, `outputs`, `energyPerTick=0`, `cancelIfPerTickFails=false`, and `requiredHostIds`. Internal defaults are `priority=0`, `parallelized=false`, `deriveRequirements=true`, and `allowPartialOutputs=false`; the fluid output, explicit requirement, custom output, and condition lists start empty.

All configuration methods below return the current builder; only `createObject` and `build` are terminal methods. Do not add stacks directly to the `outputs` field: output chances are stored in a separate internal list, so use the methods to keep the lists aligned.

The single resource ID parameters of `id`, `recipePool`, `custom`, item/tag inputs, item outputs, fluid inputs, chemical IO, and lightning IO below all have corresponding `Identifier` overloads, preserving the quantity, component, and chance overloads. `requiresLevel` also has `(Identifier typeId, Identifier levelId)`, and `requiredHost` has `(Identifier hostId)`. Smart interface `String type` parameters remain type names and are not part of these ID overloads.

`requiredHosts(Identifier...)` is marked `@HideFromJS`; scripts use `requiredHosts(String...)`. The explicit no-argument `requiredHosts()` returns the current builder without modifying the set. These `Identifier` overloads do not change the parameter types in the data-driven schema.

#### Basic Settings and List Overloads

| Method | Behavior and validation |
| --- | --- |
| `id(String id)` | Replaces the recipe ID; throws if parsing fails. |
| `recipePool(String id)` | Sets a single recipe pool; immediately throws `IllegalArgumentException` if `MachineRegistry.containsRecipePool` is false. |
| `tickTime(int ticks)` | Sets the duration; `createObject()` requires at least 1 tick. |
| `priority(int priority)` | Sets recipe search priority, default `0`; **smaller values are tried first**, so `0` precedes `1`. |
| `maxThreads(int threads)` | Retained for compatibility: ignores the argument and returns the builder. The recipe produced by `createObject()` has a base quota of one factory lane, even if you pass 0, a negative value, or 4. |
| `parallelized()` / `parallelized(boolean enabled)` | The no-argument form sets `true`; defaults to `false`. |
| `cancelIfPerTickFails(boolean cancel)` | Sets whether to cancel when a per-tick requirement fails; defaults to `false`. |
| `allowPartialOutputs()` / `allowPartialOutputs(boolean allow)` | Defaults to `false`; the no-argument form sets it to `true`. At completion, the machine can then skip an output with no matching receiver. If a receiver exists but lacks space, the whole batch waits. |
| `deriveRequirements(boolean derive)` | Controls whether requirements are derived from legacy inputs, item outputs, and fluid outputs; defaults to `true`. |
| `inputs(List<MachineIngredient>)` / `addInput(MachineIngredient)` | The former clears and replaces legacy inputs; the latter appends an input. |
| `outputs(List<ItemStack>)` | Replaces the item outputs, clears pending component outputs, and resets the chance for each new stack to 1. |
| `addOutput(ItemStack output)` | Appends an item stack with a production chance of 1. |
| `addOutput(ItemStack output, float chance)` | Appends an item stack with the specified production chance. |
| `fluidOutputs(List<FluidStack>)` | Replaces the fluid output list, with a final output chance of 1 for each entry; there is no `fluidOutput(...)` shortcut, so use `api.fluidStack`. |
| `requirements(List<MachineRequirement>)` | Replaces the explicit requirement list without clearing custom outputs. |
| `addRequirement(MachineRequirement)` | Appends a requirement, including an [environment requirement](#environment-requirements), and returns the current builder. |
| `addRequirement(RecipeIoDeclaration)` | For a `MachineRequirement`, delegates to the overload above. The underlying builder decodes `CustomRecipeIo` into a requirement or custom output, and rejects other implementations. |
| `custom(String typeId, RecipeModifier.IOType io, JsonElement payload)` | Constructs a `CustomRecipeIo` and passes it to `addRequirement`; the type and codec must match. |
| `conditions(List<MachineModifier>)` | Replaces conditions, converting them to recipe modifiers through `MachineModifier.recipeModifiers`; only numeric duration, energy, chemical, heat, and output targets are retained. Machine scheduling targets and boolean parallelization entries are ignored. |

Recipe `priority` uses the opposite direction to level `priority`. At equal recipe priority, recipes with more input requirement entries are tried first, followed by recipe ID in ascending order. This counts input requirement entries, excluding level, stage, and environment requirements, not item quantities. Priority only determines candidate order; recipes must still satisfy level, input, output-space, and other execution conditions.

Source: [Recipe candidate ordering and minimum-level checks](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/80fd9220075a26a4bb77386a31b83fccc9ec7c3f/src/main/java/cn/howxu/mmcr/api/recipe/RecipeSearchTask.java).

`deriveRequirements(false)` does not automatically convert legacy `inputs` into requirements. Only explicitly added requirements are included in this part; legacy item/fluid outputs are still converted into canonical outputs. This option is intended for scripts that already provide a complete set of explicit requirements; it does not mean "do not consume inputs."

#### Item and Tag Inputs

Every method in the table below with a `long` quantity also has an overload with `int` in the same parameter position. Input components use `DataComponentPredicateSet.CODEC` and act as matching predicates; the consumption chance defaults to 1 when omitted, while 0 means the input must still be present but is not consumed. The builder's `tagInput` uses tag sets from the built-in registry and creates an empty named set if the tag is missing; this differs from the API facade's immediate `getOrThrow` tag lookup.

| Method | Meaning |
| --- | --- |
| `itemInput(String itemId, long count)` | Specific item input, with no component matching and full consumption. |
| `tagInput(String tagId, long count)` | Tag input, with no component matching and full consumption. |
| `itemInputWithComponents(String itemId, long count, JsonElement components)` | Component-matched input with a chance of 1. |
| `itemInputWithComponents(String itemId, long count, JsonElement components, float consumeChance)` | Component-matched input with an explicit consumption chance. |
| `tagInputWithComponents(String tagId, long count, JsonElement components)` | Matches both the tag and components, with a consumption chance of 1. |
| `tagInputWithComponents(String tagId, long count, JsonElement components, float consumeChance)` | Matches both the tag and components, with the specified consumption chance. |
| `notConsumableItemInput(String itemId, long count)` | Fixes the consumption chance at 0; the input is still checked for presence. |
| `chancedItemInput(String itemId, long count, float consumeChance)` | Chance-based consumption with no component predicates. |

#### Component Item Outputs and Plain Outputs

| Method | Meaning |
| --- | --- |
| `itemOutput(String itemId, long count)` / corresponding `int` overload | Appends an item output with a chance of 1. |
| `chancedItemOutput(String itemId, long count, float chance)` / corresponding `int` overload | Appends a chance-based item output. |
| `itemOutputWithComponents(String itemId, long count, JsonElement components)` / corresponding `int` overload | Stores a pending JSON output with actual stack components; the count must be positive and the chance is fixed at 1. There is no four-argument chance overload. |

`api.itemOutputRequirementWithComponents` creates an item requirement, accepts an explicit production chance, and parses components as predicates. `builder.itemOutputWithComponents` appends an item stack with a fixed production chance of 1. The latter decodes `MachineOutput.RECIPE_ITEM_STACK_CODEC` in `createObject()` using the current `RecipesKubeEvent`'s registry-aware ops.

Therefore, whenever you use the builder's `itemOutputWithComponents`, you must **call `createObject()` / `build()` inside a `ServerEvents.recipes` callback**; otherwise, it throws `IllegalStateException("Component item outputs must be built during the KubeJS recipe event")`. Its order relative to plain item outputs is preserved. You can use `createObject()` in the recipe event to check construction, but this does not register the recipe.

#### Fluids, Energy, and Mekanism

| Method | Behavior and overloads |
| --- | --- |
| `fluidInput(String fluidId, long amount)` | Fluid input with a chance of 1; also has an `int` overload. |
| `fluidInput(String fluidId, long amount, double consumeChance)` | Chance-based fluid consumption; also has an overload with an `int` amount. |
| `energyPerTick(long fe)` | Sets an additional energy input; if greater than 0, it is appended during construction without replacing existing `iFEt` entries. |
| `iFEt(long fePerTick)` | Appends an energy input to the legacy input list. |
| `oFEt(long fePerTick)` | Appends an energy declaration with the OUTPUT direction, still stored in the legacy input list, then derived into a requirement with the correct direction. |
| `chemicalInput(String chemicalId, long amount)` | Chemical input with a chance of 1. |
| `chemicalInput(String chemicalId, long amount, double consumeChance)` | Chance-based chemical consumption. |
| `chemicalTagInput(String tagId, long amount)` | Tag-based chemical input with a chance of 1. |
| `chemicalTagInput(String tagId, long amount, double consumeChance)` | Chance-based consumption of tagged chemicals. |
| `chemicalOutput(String chemicalId, long amount)` | Outputs a specific chemical with a production chance of 1. A tag cannot replace the specific ID. |
| `chemicalOutput(String chemicalId, long amount, double chance)` | Chance-based output of a specific chemical; a tag cannot replace the specific ID. |
| `heatTemperatureInput(double temperature)` | Minimum temperature input (K). |
| `heatOutput(double heat)` | Heat output declaration. |

Chemical/heat calls use the `custom` path with registered codecs, rather than placing Mekanism objects in an item stack list. Consumption chances are converted to `float`; type IDs, amounts, chances, temperatures, and heat values must also pass the relevant payload validation. Passing a `long` amount does not make underlying item and fluid stacks unlimited: these stacks call `MachineOutput.recipeStackAmount`, which requires a positive amount and clamps values above `Integer.MAX_VALUE` to that limit.

#### Lightning Recipe IO {#lightning-builder}

All methods below return the current `MachineRecipeBuilderJS`. They append lightning IO as explicit requirements, independently of the traditional input `deriveRequirements` switch.

| Method | Behavior |
| --- | --- |
| `lightningInput(String tierId, long amount)` | Appends a one-shot, fully consumed lightning input. |
| `lightningOutput(String tierId, long amount)` | Appends a lightning output with chance 1. |
| `lightningOutput(String tierId, long amount, double chance)` | Appends a chance-based lightning output. |
| `lightningOutputChance(String tierId, long amount, double chance)` | Alias for three-argument `lightningOutput`. |

`tierId` accepts only `ae2lt:high_voltage` or `ae2lt:extreme_high_voltage`; unknown IDs throw `IllegalArgumentException`. `amount` must be positive and is capped at `2147483647`; multiple requirements for the same resource and direction also share this limit. `chance` is converted to `float` and clamped to `[0,1]`, with `NaN` becoming 1. There is no input chance overload. Amounts are per parallel recipe, not per-tick consumption; see [Lightning Schema and JSON](#lightning-schema) below for execution requirements and capacity policies.

These entry points belong to the recipe builder, not to same-named factories on `MMCR.getAPI()` / `KubeJSApi`. The data-driven schema does not have the three-argument `lightningOutput` shown above; its corresponding method is named `lightningOutputChance`. Recipe examples consistently use the plain `requirements` format below rather than mixing builder entry points.

#### Smart Interfaces, Levels, Stages, and Hosts

| Method | Behavior |
| --- | --- |
| `smartInterfaceInput(String type, float value)` | Fixed-value input requirement. |
| `smartInterfaceInput(String type, float min, float max)` | Range input requirement; distinct from the schema's `smartInterfaceInputRange`. |
| `smartInterfaceOutput(String type, float value)` | Fixed-value output requirement. |
| `requiresLevel(String typeId, String levelId)` | Checks that the level exists and belongs to the type, then appends a minimum-level input requirement. At runtime, the same type must satisfy `actual priority >= required priority`; exact level ID equality is not required. Throws `IllegalArgumentException` if registration argument validation fails. |
| `requiresStage(int minStage)` | Minimum structure stage requirement, in the range 1..64. |
| `requiredHost(String hostId)` | Adds one entry to the host ID set. |
| `requiredHosts(String... hostIds)` | Adds multiple entries, ignoring `null` arrays/elements; the ID set removes duplicates. |

#### Finalization and Usage Example

- `createObject() → cn.howxu.mmcr.api.recipe.MachineRecipe`: Does not register the recipe. Throws `IllegalStateException` if `recipePool` is missing; throws `IllegalArgumentException` for a duration below 1, negative additional energy, and similar invalid values. It derives requirements from legacy IO, appends explicit requirements, builds canonical outputs, conditions, and the host set, and finally adds custom outputs.
- `build() → void`: Calls `createObject()`; registers the recipe in the current transaction when `KubeJSContentReloadTransaction.active()` is available, or calls `RecipeRegistry.registerStatic` otherwise. The static path does not mean "automatically hot-reload next time" and is also subject to the static registration lifecycle.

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

For data-driven outputs with stack components, it is usually clearer to provide the stack components directly in the JSON `outputs` within `ServerEvents.recipes`. Do not mix KubeJS's `.id(...)` or schema functions into this programmatic chain.

### `MachineRecipeSchema`

> `cn.howxu.mmcr.compat.kubejs.MachineRecipeSchema` defines the schema for KubeJS data-driven recipes. Use it through `event.custom({ type: 'mmcr:machine_recipe', ... })`. RecipeKeys and additional functions are created during class initialization, then added to the registry through `MachineRecipeSchema.register(registry)` during KubeJS plugin registration, rather than injected into Java registries during script compilation.

**Fields**

| Name | Type | Description |
|------|------|------|
| `JSON_ELEMENT` | `RecipeComponent<JsonElement>` | Generic JSON element component used as the list entry type for `requirements`/`outputs`/`modifiers`. |
| `RECIPE_POOL` | `RecipeKey<String>` | The `recipe_pool` field, specifying the recipe's pool. |
| `TICK_TIME` | `RecipeKey<Integer>` | The `tick_time` field, a nonnegative integer. |
| `OUTPUTS` | `RecipeKey<List<JsonElement>>` | The `outputs` field, whose entries are JSON elements; shares its type with `requirements`. |
| `MODIFIERS` | `RecipeKey<List<JsonElement>>` | The `modifiers` field, defaulting to an empty list. Like `OUTPUTS`, it calls `exclude()`, which only excludes it from automatically generated constructor parameters and does not remove the JSON field. |
| `REQUIREMENTS` | `RecipeKey<List<JsonElement>>` | The `requirements` field, included in the result. |
| `MAX_THREADS` | `RecipeKey<Integer>` | Legacy field. New script-authored recipes have a fixed quota of `1`; MMCR also ignores `max_threads` when loading datapack recipes. |
| `PARALLELIZED` | `RecipeKey<Boolean>` | The `parallelized` field, defaulting to `false`. |
| `CANCEL_IF_PER_TICK_FAILS` | `RecipeKey<Boolean>` | The `cancelIfPerTickFails` field, defaulting to `false`. |
| `ALLOW_PARTIAL_OUTPUTS` | `RecipeKey<Boolean>` | `allow_partial_outputs` defaults to `false`. Setting it to `true` lets the machine skip an output with no matching receiver, but not one whose receiver is full. |
| `SCHEMA` | `RecipeSchema` | The KubeJS-side `RecipeSchema` instance for the `mmcr:machine_recipe` recipe type. |

**Methods**

#### `register(RecipeSchemaRegistry registry) → void`

- **Parameters**: `registry` (`RecipeSchemaRegistry`) — passed by KubeJS during `registerRecipeSchemas`.
- **Returns**: Nothing; registers `SCHEMA` in `registry`.
- **Throws**: Internal registry exceptions.
- **Defaults**: None.
- **Example**: Used only during plugin initialization; scripts do not need to call it directly.

#### Callable Functions Registered on `SCHEMA`

The following additional functions are registered on the data-driven recipe `RecipeSchema`; their signatures are listed below:

| Name | Parameters | Behavior |
| --- | --- | --- |
| `allowPartialOutputs()` | None | Writes the JSON field `allow_partial_outputs=true`. |
| `smartInterfaceInput(type, value)` | `(String, float)` | Appends a smart interface input requirement to `requirements`. |
| `smartInterfaceInputRange(type, min, max)` | `(String, float, float)` | Appends a range-based smart interface input requirement. |
| `smartInterfaceOutput(type, value)` | `(String, float)` | Appends a smart interface output requirement. |
| `custom(typeId, io, payload)` | `(String, String, JsonElement)` | Validates through the underlying `RecipeIoValidation.custom(...)` and appends the codec-encoded requirement or output to the corresponding array. `io` must be lowercase `input` or `output`. |
| `requiredHost(hostId)` | `(String)` | Appends a host machine ID to `required_host_ids`. |
| `requiresLevel(typeId, levelId)` | `(String, String)` | Validates that the level matches the type and appends a minimum-level requirement. At runtime, the same type must satisfy `actual priority >= required priority`; exact level ID equality is not required. |
| `chemicalInput(chemicalId, amount)` | `(String, long)` | Appends a specific chemical input with full consumption. |
| `chemicalTagInput(tagId, amount)` | `(String, long)` | Appends a tag-based chemical input with full consumption. |
| `chemicalInputChance(chemicalId, amount, consumeChance)` | `(String, long, double)` | Appends a chance-based specific chemical input; chance is 0..1. |
| `chemicalTagInputChance(tagId, amount, consumeChance)` | `(String, long, double)` | Appends a chance-based tag chemical input; chance is 0..1. |
| `chemicalOutput(chemicalId, amount)` | `(String, long)` | Appends a specific chemical output to `outputs` with a production chance of 1. |
| `chemicalOutput(chemicalId, amount, chance)` | `(String, long, double)` | Appends a specific chemical output to `outputs` with a chance between 0 and 1. |
| `heatTemperatureInput(temperature)` | `(double)` | Appends a minimum temperature input with a nonnegative temperature. |
| `heatOutput(heat)` | `(double)` | Appends to `outputs` if an output codec is registered; otherwise uses requirement decoding. Heat must be nonnegative. |
| `lightningInput(tierId, amount)` | `(String, long)` | Appends a one-shot lightning input to `requirements`. |
| `lightningOutput(tierId, amount)` | `(String, long)` | Appends a guaranteed lightning output to `outputs`. |
| `lightningOutputChance(tierId, amount, chance)` | `(String, long, float)` | Appends a chance-based lightning output to `outputs`, normalizing its chance using lightning rules. |

Source: [MachineRecipeSchema.java](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/6958be1c356961684faa22057ce16a40cd6b4245/src/main/java/cn/howxu/mmcr/compat/kubejs/MachineRecipeSchema.java). The table lists all 17 explicitly registered schema functions. Both forms of `chemicalOutput` use the same function. The recipe object implements the [environment shortcuts](#environment-requirements) directly, so they are not in this table. Chemical and lightning amounts are constrained to positive `long` values by their component; temperature and heat use nonnegative `double` components, with payload validation also checking that values are finite. Do not infer from the programmatic builder that the schema has `itemOutputWithComponents`, `requiresStage`, `requiredHosts`, three-argument `chemicalInput`, or three-argument `lightningOutput`; the source does not register these functions.

For example, calling `.chemicalOutput("mekanism:hydrogen", 200)` in a schema chain is equivalent to passing `1` as the third argument. Passing `0.25` gives a 25% chance of producing 200 units of hydrogen, not 50 units every time. See the [Rhino chemical output example](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/6958be1c356961684faa22057ce16a40cd6b4245/src/test/java/cn/howxu/mmcr/compat/kubejs/MachineRecipeSchemaTest.java) and the [item and fluid overload comparisons](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/6958be1c356961684faa22057ce16a40cd6b4245/src/test/java/cn/howxu/mmcr/compat/kubejs/ModuleRecipeBuilderJSTest.java).

The top-level `priority` field in data-driven recipe JSON defaults to `0` and likewise uses **smaller values first**, not larger values first. There is no corresponding schema key or additionally registered `priority(...)` function. To set it, include `priority` in the recipe JSON passed to `event.custom({...})`. Do not treat the programmatic builder's `.priority(int)` as a schema method.

The schema's required keys are `recipe_pool`, `tick_time`, and `requirements`; `outputs` and `modifiers` default to empty lists. The schema component for `tick_time` permits nonnegative integers, but valid machine recipes are still subject to MMCR's execution/decoding validation, so the examples use positive durations. Additional functions operate on a `KubeRecipe`, not the programmatic builder. When appending a requirement, MMCR updates the `requirements` component if present so serialization does not overwrite the new entry.

KubeJS also automatically generates setters for keys that do not call `noFunctions()`. Available setters include `tickTime(int)`, `requirements(List<JsonElement>)`, `outputs(List<JsonElement>)`, `modifiers(List<JsonElement>)`, `maxThreads(int)`, `parallelized(boolean)`, and `cancelIfPerTickFails(boolean)`. Since `recipe_pool` calls `noFunctions()`, that key does not generate a `recipePool` setter. In addition to JSON entries, `requirements([...])` accepts `MachineRequirement` objects from the `api` factories. The component encodes them as JSON.

Since `84c9a16f6`, you can omit `maxThreads` when creating a recipe in a script. The schema setter `.maxThreads(4)` clamps the value to 1, and `event.custom({ ..., max_threads: 4 })` likewise declares only one factory lane for the recipe.

Since `cff82b0d5`, MMCR still loads `mmcr:machine_recipe` recipes from datapacks but ignores `max_threads`. Omitting the field or setting it to `4`, `0`, or `-1` in an existing JSON file gives the same quota: one factory lane. Zero no longer means unlimited. You do not need to remove a recipe because it contains this field.

Source: [Reading and writing script recipes](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/cff82b0d548a2622346e810af17554f78c8bf922/src/main/java/cn/howxu/mmcr/compat/kubejs/MachineRecipeFactory.java), [Datapack loading tests](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/cff82b0d548a2622346e810af17554f78c8bf922/src/test/java/cn/howxu/mmcr/api/recipe/MachineRecipeJsonTest.java).

`allowPartialOutputs` is a special case of a same-name override: in KubeJS 26.1.2-8.0.6, the function map first adds the automatic key setter, then MMCR's explicitly registered no-argument `allowPartialOutputs()`, which overwrites the former. As a result, the schema has **no usable boolean overload**; `.allowPartialOutputs(false)` ignores the argument and still writes `allow_partial_outputs=true`. To disable it, set `allow_partial_outputs: false` in the recipe JSON (also the default) and do not call this function. Only the programmatic `MachineRecipeBuilderJS` supports `allowPartialOutputs(boolean)`; that signature does not apply to the schema.

For example, suppose a recipe produces items and water. With partial outputs enabled, the machine can deliver just the items if there is no water outlet. If a matching tank exists but lacks space, both outputs wait; neither is delivered early or in part. See the [batch delivery tests](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/3eb7ead4870c5583e988003b4297fce8684427e4/src/test/java/cn/howxu/mmcr/internal/runtime/FinishBatchDeliveryTest.java).

#### Lightning Recipe IO Types {#lightning-schema}

Both AE2 (`ae2`) and AE2LT (`ae2lt`) must be loaded at runtime; the current metadata declares minimum versions of `26.1.10-beta` and `1.0.1alpha`, respectively. Lightning participates in IO through MMCR's ME Input, Stocking, Output, Async Output, and Pattern Interfaces, not ordinary energy hatches or automatic adjacent-block transfer. If either dependency is absent, lightning requirements block; being able to construct a declaration does not make the machine executable.

`ae2lt:high_voltage` identifies high-voltage lightning and `ae2lt:extreme_high_voltage` identifies extreme-high-voltage lightning. They match separately without automatic conversion. Do not pass enum names, the unnamespaced `high_voltage`, or the internal capability ID `ae2lt:lightning`. Amounts are one-shot IO per parallel recipe, not FE/t or lightning entity spawning: inputs are consumed at start, outputs are produced at completion, and actual amounts scale with parallelism. If a matching lightning output port lacks space, the whole batch waits even with `allowPartialOutputs` enabled. Later blocked outputs do not charge already-paid one-shot inputs again.

The schema's `tierId` likewise accepts only `ae2lt:high_voltage` and `ae2lt:extreme_high_voltage`. `amount` uses a positive `long` component and is capped at `2147483647` when converted to a declaration. Unknown IDs and nonpositive amounts are rejected. Output chance is read using a `float` component and normalized to `[0,1]`. The schema has **only two-argument `lightningOutput`**; chance-based output must use `lightningOutputChance`, not the programmatic builder's three-argument overload.

Recipe examples declare both inputs and outputs in `requirements`, using `io` to distinguish direction, without mixing chained IO methods or a top-level `outputs` array:

```javascript
// server_scripts; the machine definition must already declare example:lightning_pool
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

Both lightning types support `io`, positive `amount`, `chance` (default 1), and an optional string list `tags`. `io: "input"` declares an input and `io: "output"` declares an output. Although omitting `io` defaults to input, the example explicitly specifies both directions. Input `chance` must be 1; lightning inputs have no `consume_chance` semantics. The recipe above already declares its complete output; do not append it again through shortcuts or `outputs`.

Shortcuts do not replace the dependency, interface, or capacity requirements above. Java addons use the [public `LightningTier` enum](JavaAPI#lightning-tier), not the string parameters used by scripts.

With JEI loaded, the integration uses AE2LT's native lightning ingredient display and supports transferring lightning amounts into pattern encoding. Amounts for the same resource and direction are merged during transfer; encoding slot limits and ME network requirements still apply.

Source: [dependency declarations](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/fbb3198c/src/main/resources/META-INF/neoforge.mods.toml), [ME interface integration](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/fbb3198c/src/main/java/cn/howxu/mmcr/compat/ae2lt/loaded/LoadedLightningBridge.java), [requirement and output codecs](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/fbb3198c/src/main/java/cn/howxu/mmcr/compat/ae2lt/LightningRecipeTypes.java), [JEI pattern transfer](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/fbb3198c/src/main/java/cn/howxu/mmcr/compat/ae2lt/client/LightningPatternTransfer.java).

#### Mekanism Recipe IO Types

When Mekanism is enabled, the following custom types can be used in `requirements`. `io` still only specifies the input / output direction; `type` distinguishes chemicals from heat:

| `type` | Direction | Main fields | Programmatic equivalent |
| --- | --- | --- | --- |
| `mekanism:chemical` | Input / output | `kind`, `id`, `amount`, `consume_chance`, `chance` | `chemicalInput(...)`, `chemicalTagInput(...)`, `chemicalOutput(...)` |
| `mekanism:temperature` | Input | `value` | `heatTemperatureInput(...)` |
| `mekanism:heat` | Output | `value` | `heatOutput(...)` |

```javascript
requirements: [
    { type: "mekanism:chemical", io: "input", kind: "chemical", id: "mekanism:oxygen", amount: 1000 },
    { type: "mekanism:temperature", io: "input", value: 1000 },
    { type: "mekanism:heat", io: "output", value: 250 }
]
```

The `kind` of `mekanism:chemical` can be `chemical` or `tag`; outputs must specify a concrete chemical ID. Both `consume_chance` for inputs and `chance` for outputs default to `1` and range from `0` to `1`. These types cannot execute when Mekanism is not loaded.

You can also write a stage requirement directly in `requirements`:

```javascript
{ type: "mmcr:stage", io: "input", min_stage: 2 }
```

The valid range for `min_stage` is 1 to 64; `io` defaults to `input` when omitted.

:::warning Notes

- The `allowPartialOutputs` function takes no arguments and is equivalent to setting `allow_partial_outputs: true`; the field defaults to `false`.
- The `custom` function uses `RecipeIoValidation.decodeRequirement` for the `input` direction or types without an output codec, and `MachineRecipeConverter.toOutput` for registered output types. Having no output codec does not permit unregistered types: declarations must still pass requirement codec validation.
- `requiresLevel` throws `IllegalArgumentException` if the level type does not match; KubeJS catches it and writes it to the recipe console.
:::
#### Minimal Data-Driven Recipe Example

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

#### Data-Driven Recipe + Schema Functions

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

## 8. Behavior Builders

### `MachineBehaviorBuilderJS`

> `cn.howxu.mmcr.compat.kubejs.MachineBehaviorBuilderJS` is the behavior collector passed to `MachineBuilderJS.recipeBehavior(...)` and `tickBehavior(...)` callbacks.

**Fields**

| Name | Type | Description |
|------|------|------|
| `kind` | `MachineBehavior.Kind` | Determines the available callbacks; set by `MachineBuilderJS` during construction. |

**Methods**

#### `idleStart(Consumer<MachineBehaviorContext> callback) → MachineBehaviorBuilderJS`

- **Parameters**: `callback` (`Consumer<MachineBehaviorContext>`), called when a recipe machine's idle period begins.
- **Returns**: The current builder.
- **Throws**: `IllegalStateException` if this is not a recipe behavior; `NullPointerException` if the callback is null.
- **Defaults**: Recipe behavior callbacks are unset by default.
- **Example**:

```javascript
machine.recipeBehavior(behavior => behavior.idleStart(ctx => {
    ctx.screenText().append(api.screenScope().OPERATION, api.id("example:idle"), Text.literal("Idle"))
}))
```

#### `idleEnd(Consumer<MachineBehaviorContext> callback) → MachineBehaviorBuilderJS`

- **Parameters**: `callback` (`Consumer<MachineBehaviorContext>`), called when a recipe machine's idle period ends.
- **Returns**: The current builder.
- **Throws**: `IllegalStateException` if this is not a recipe behavior; `NullPointerException` if the callback is null.
- **Defaults**: Recipe behavior callbacks are unset by default.
- **Example**:

```javascript
behavior.idleEnd(ctx => {
    ctx.screenText().remove(api.screenScope().OPERATION, api.id("example:idle"))
})
```

#### `beforeStart(Consumer<RecipeStartContext> callback) → MachineBehaviorBuilderJS`

- **Parameters**: `callback` (`Consumer<RecipeStartContext>`), called before a recipe starts; can read or replace requirements.
- **Returns**: The current builder.
- **Throws**: `IllegalStateException` if this is not a recipe behavior; `NullPointerException` if the callback is null.
- **Defaults**: Recipe behavior callbacks are unset by default.
- **Example**:

```javascript
behavior.beforeStart(ctx => {
    if (ctx.requirements().isEmpty()) ctx.cancel()
})
```

#### `recipeTick(Consumer<RecipeTickContext> callback) → MachineBehaviorBuilderJS`

- **Parameters**: `callback` (`Consumer<RecipeTickContext>`), called on every tick while a recipe is running.
- **Returns**: The current builder.
- **Throws**: `IllegalStateException` if this is not a recipe behavior; `NullPointerException` if the callback is null.
- **Defaults**: Recipe behavior callbacks are unset by default.
- **Example**:

```javascript
behavior.recipeTick(ctx => {
    ctx.machineContext().screenText().append(api.screenScope().OPERATION, api.id("example:tick"), Text.literal("Working"))
})
```

#### `beforeFinish(Consumer<RecipeFinishContext> callback) → MachineBehaviorBuilderJS`

- **Parameters**: `callback` (`Consumer<RecipeFinishContext>`), called before a completed recipe produces its outputs.
- **Returns**: The current builder.
- **Throws**: `IllegalStateException` if this is not a recipe behavior; `NullPointerException` if the callback is null.
- **Defaults**: Recipe behavior callbacks are unset by default.
- **Example**:

```javascript
behavior.beforeFinish(ctx => {
    if (ctx.requestedParallelism() < 1) ctx.cancel()
})
```

#### `serverTick(Consumer<TickBehaviorContext> callback) → MachineBehaviorBuilderJS`

- **Parameters**: `callback` (`Consumer<TickBehaviorContext>`), a direct server tick callback.
- **Returns**: The current builder.
- **Throws**: `IllegalStateException` if this is not a tick behavior; `NullPointerException` if the callback is null.
- **Defaults**: Tick behavior callbacks are unset by default.
- **Example**:

```javascript
machine.tickBehavior(behavior => behavior.serverTick(ctx => {
    if (ctx.isDue(40)) {
        const plan = ctx.ioPlan()
    }
}))
```

#### `build() → MachineBehavior`

- **Parameters**: None.
- **Returns**: An immutable recipe or tick behavior instance for `MachineBuilderJS.createObject()` to embed in the machine.
- **Throws**: `IllegalStateException` if the calls do not meet the requirements of `kind`.
- **Defaults**: None.
- **Example**:

```javascript
const behavior = behaviorBuilder.build()
```

:::warning Notes

- `RecipeStartContext`, `RecipeTickContext`, `RecipeFinishContext`, and `TickBehaviorContext` are passed to callbacks by the runtime; scripts do not need to load them with `Java.loadClass` or construct them manually.
- `RecipeTickContext` does not provide `ioPlan`; only `TickBehaviorContext` exposes IO plans.
- In recipe callbacks, `ctx.machineContext()` returns a `MachineBehaviorContext`, providing access to runtime state such as `dataStorage`, `screenText`, `jadeText`, `level`, and `controllerPos()`.
:::
### Behavior Runtime Types

All types in this section are in `cn.howxu.mmcr.api.machine.definition`, not `publicapi.machine`. Source: [MachineBehaviorContext](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/5912f92f611da4a94d85f26644a3f9b99e534d27/src/main/java/cn/howxu/mmcr/api/machine/definition/MachineBehaviorContext.java), [TickBehaviorContext](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/f234477b/src/main/java/cn/howxu/mmcr/api/machine/definition/TickBehaviorContext.java), [RecipeStartContext](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/f234477b/src/main/java/cn/howxu/mmcr/api/machine/definition/RecipeStartContext.java), [RecipeTickContext](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/f234477b/src/main/java/cn/howxu/mmcr/api/machine/definition/RecipeTickContext.java), [RecipeFinishContext](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/f234477b/src/main/java/cn/howxu/mmcr/api/machine/definition/RecipeFinishContext.java).

#### `MachineBehaviorContext`

| Method | Return value and semantics |
| --- | --- |
| `controller()` | The underlying controller block entity; prefer the context's dedicated accessors. |
| `level()` / `controllerPos()` / `machineId()` | `ServerLevel`, immutable `BlockPos`, and nullable `Identifier`. |
| `gameTime()` / `isDue(long period)` | World tick count and `floorMod(gameTime, period)==0`; the period must be positive. Timing is not tracked separately from each machine's start time. |
| `screenText()` / `jadeText()` | Handles for `api.controller.ControllerScreenText` and `api.controller.JadeText`. Runtime `screenText` is not the screen event wrapper; it uses enum scopes and accepts `String` or `Identifier` line IDs. |
| `dataStorage()` | Nullable `api.data.view.DataStorage`; returns `null` when no storage is available. |
| `ioView()` | A read-only aggregate `MachineIoView`. |
| `upgradeItems()` | Returns defensive copies of the stacks in the buses, including items whose modifier the machine does not allow. |
| `countStructureBlocks(Block block)` / `countStructureBlocks(String blockId)` / `countStructureBlocks(Identifier blockId)` | `long`; counts blocks in the currently formed structure, or returns 0 if unformed. ID overloads validate that the block exists. |

`dataStorageForRuntime()` is an internal bridge; regular scripts should use `dataStorage()`. The view's `get` returns `Optional<api.data.view.DataValue>`; `set(key, Object)` supports ordinary script values, and the three-argument transaction version accepts `api.data.view.DataStorage.Transaction`. Do not treat the facade's `api.data.DataValue` and the view type as the same Java class.

Runtime text handles now provide string line ID overloads for `append`, `appendAfter`, `replace`, and `remove`; both line IDs in `appendAfter` must be strings together or `Identifier` objects together. `ControllerScreenText` scopes still use `api.screenScope().CONTROLLER` / `OPERATION`, not the screen event wrapper's string scopes. `clear` is unchanged, and `JadeText.clear()` has no scope parameter. These underlying string entry points call `Identifier.parse`; startup screen events additionally require string line IDs to include an explicit namespace.

Source: [ControllerScreenText](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/5912f92f611da4a94d85f26644a3f9b99e534d27/src/main/java/cn/howxu/mmcr/api/controller/ControllerScreenText.java), [JadeText](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/5912f92f611da4a94d85f26644a3f9b99e534d27/src/main/java/cn/howxu/mmcr/api/controller/JadeText.java).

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

Inherits all accessors above and adds `factoryThreadCount() → int`, `parallelism() → long`, `smartInterfaceValue(String) → Optional<Float>`, `smartInterfaceValues() → Map<String, Float>`, `ioPlan() → MachineIoPlan`, and `capabilityTickContext(CapabilityTickPhase) → CapabilityTickContext`. `ioPlan()` creates a new plan **on every call**; even two calls within the same callback do not share requirements or simulation results. Store the plan in a local variable.

#### `RecipeStartContext`

`machineContext()`, `recipe()`, `recipeId()`, `requestedParallelism()`, `effectiveParallelism()`, and `duration()` provide information about this start attempt. `setDuration(int)` requires a positive value; `requirements()` returns a list of requirement copies, and `outputs()` returns the output list.

`setRequirements(List<MachineRequirement>)` re-derives outputs through the output registry and is no longer limited to items/fluids. Before applying changes, it checks whether every current output can make a lossless round trip through "output → requirement → output", preserving its output type, resource quantity, chance, and other information. If any output cannot be rebuilt, it throws `IllegalStateException`. A registered output type does not guarantee reconstruction support. `setOutputs(List<MachineOutput>)` also updates the corresponding output requirements through the output registry. Both setters validate the new requirement list before replacing the context's requirements and outputs.

`replaceExactItemInputCount(Item, int expectedCount, int replacementCount) → boolean` replaces only the first single-item input with a matching count. Both counts must be positive; it returns `false` if no match is found. It ultimately calls `setRequirements` and is subject to the same lossless reconstruction restriction. `snapshot()` returns `ExecutionSnapshot(duration, requirements, outputs)`; `cancel()` / `cancelled()` control the cancellation flag for this start attempt.

Source (`6f9d7070`): [Start context](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/6f9d7070dcbddbd7556da6f0b8c56ff9a1814187/src/main/java/cn/howxu/mmcr/api/machine/definition/RecipeStartContext.java), [Output round-trip checks](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/6f9d7070dcbddbd7556da6f0b8c56ff9a1814187/src/main/java/cn/howxu/mmcr/api/recipe/OutputRegistry.java).

#### `RecipeTickContext`

The immutable record's accessors are `machineContext()`, `recipe()`, `currentTick()`, `totalTick()`, `parallelism()`, `requirements()`, `outputs()`, and `capabilitySnapshot()`. Requirements/outputs are copied during construction. There are no `cancel`, `setDuration`, `setRequirements`, or `ioPlan` methods; the start context's mutation API does not apply here.

#### `RecipeFinishContext`

Accessors are `machineContext()`, `recipe()`, `recipeId()`, `requestedParallelism()`, `effectiveParallelism()`, and `outputs()`. `setOutputs(List<MachineOutput>)` copies the list and rejects empty item/fluid output stacks; `discardOutputs()` clears the list and sets the `outputsDiscarded()` flag; `cancel()` / `cancelled()` use a separate cancellation flag. Discarding outputs and canceling are distinct operations. Make changes through the methods rather than modifying the returned list directly and bypassing validation.

#### IDs in Recipes, Chemical Capabilities, and Failure Traces

Script callbacks may also receive the underlying objects below. Their new string overloads have the same names as the original `Identifier` entry points and are not Java public-layer interfaces.

| Type | String Entry Point | Behavior |
| --- | --- | --- |
| `api.recipe.MachineRecipe` | `withId(String id)` | Returns a new recipe with the given ID; does not modify the original or register it automatically. |
| `api.recipe.MachineRecipe` | `canRunOnConnectedHost(String hostId)` | Returns `false` for `null`; otherwise checks host restrictions without establishing an actual connection. |
| `api.compat.mekanism.ChemicalViewFacet` | `matchesTag(String tagId)` / `outputCapacity(String chemicalId)` | Parses the ID and delegates to the capability query; passes `null` through to the corresponding `Identifier` method. |
| `api.capability.status.FailureOccurrence` | `append(String source, FailurePhase phase, String recipeId, Integer requirementIndex)` | Returns a new object with an appended trace frame, preserving the original reason/details; `recipeId` and `requirementIndex` may be `null`. |

Here, `api` means `cn.howxu.mmcr.api`. Both IDs in `FailureOccurrence.append` must be strings together or `Identifier` objects together; the static factory `at(...)` has no new string overload.

Source: [MachineRecipe](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/5912f92f611da4a94d85f26644a3f9b99e534d27/src/main/java/cn/howxu/mmcr/api/recipe/MachineRecipe.java), [ChemicalViewFacet](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/5912f92f611da4a94d85f26644a3f9b99e534d27/src/main/java/cn/howxu/mmcr/api/compat/mekanism/ChemicalViewFacet.java), [FailureOccurrence](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/5912f92f611da4a94d85f26644a3f9b99e534d27/src/main/java/cn/howxu/mmcr/api/capability/status/FailureOccurrence.java).

### `MachineIoView`

> `cn.howxu.mmcr.api.machine.definition.MachineIoView` is the read-only capability view returned by `ctx.machineContext().ioView()` (recipe callbacks) or `ctx.ioView()` (machine/tick callbacks). Source: [MachineIoView.java](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/5912f92f611da4a94d85f26644a3f9b99e534d27/src/main/java/cn/howxu/mmcr/api/machine/definition/MachineIoView.java).

#### Basic and Filtering Accessors

| Method | Return value and semantics |
| --- | --- |
| `forTags(Set<String> requiredTags)` | A new view containing only capabilities that match all tags; an empty set retains all capabilities. Does not modify the original view. |
| `displays()` | `List<CapabilityDisplay>`, display entries for the current capabilities. |
| `itemInputs()` / `fluidInputs()` | `List<ResourceAmount<ItemResource>>` / `List<ResourceAmount<FluidResource>>`, aggregating positive input amounts by resource identity (including components). |
| `itemAmount(Ingredient)` / `fluidAmount(FluidIngredient)` | `long`, totals amounts matching the input predicate; throws if the argument is `null`. |
| `energyInput()` | `long`, aggregates amounts in long-integer storage on the input side. |
| `itemOutputCapacity(ItemStack)` / `fluidOutputCapacity(FluidStack)` | `long`, remaining output capacity for the matching resource; returns 0 for an empty stack or `null`. |
| `energyOutputCapacity()` | `long`, remaining capacity in output-side long-integer storage. |
| `smartInterfaceValue(String name)` | `Optional<Float>`; empty if missing or if the name is `null`. Uses the first matching value in the snapshot. |
| `smartInterfaceValues()` | Immutable `Map<String, Float>`; deduplicates shared storage and uses the first value for each name. |

`ResourceAmount<R>` provides `resource()` and `amount()`; totals saturate at `Long.MAX_VALUE` on overflow. Capacity queries are read-only estimates and cannot replace a plan's combined simulation; multiple outputs can compete for the same capacity.

#### Additional Chemical and Heat Accessors

| Method | Returns | Meaning |
| --- | --- | --- |
| `chemicalInputs()` | `List<ResourceAmount<Identifier>>` | Aggregates all input capabilities by chemical ID. |
| `chemicalAmount(String chemicalId)` / `chemicalAmount(Identifier chemicalId)` | `long` | Queries the total input amount of the specified chemical. Throws if the ID is `null`. |
| `chemicalTagAmount(String tagId)` / `chemicalTagAmount(Identifier tagId)` | `long` | Queries the total chemical input amount matching the specified tag. Throws if the ID is `null`. |
| `chemicalOutputCapacity(String chemicalId)` / `chemicalOutputCapacity(Identifier chemicalId)` | `long` | Queries the remaining output capacity for the specified chemical. Throws if the ID is `null`. |
| `heatInputs()` | `List<HeatState>` | Returns the list of heat input states. |
| `heatOutputs()` | `List<HeatState>` | Returns the list of heat output states. |

`HeatState` provides three accessors: `heat()`, `temperature()`, and `heatCapacity()`, representing heat, temperature in K, and heat capacity, respectively. When no matching capability exists, lists are empty and amount/capacity queries return `0`.

```javascript
const view = ctx.machineContext().ioView()
const oxygen = view.chemicalAmount("mekanism:oxygen")
const heatStates = view.heatInputs()
```

### `MachineIoPlan`

> `cn.howxu.mmcr.api.machine.definition.MachineIoPlan` is the IO plan entry point returned by `TickBehaviorContext.ioPlan()`. In direct tick callbacks, declare the inputs/outputs using `cn.howxu.mmcr.api.recipe.RecipeIoDeclaration` (`MachineRequirement` or `CustomRecipeIo`), then call `simulate()` followed by `commit()`. Each call to `ctx.ioPlan()` creates a new object. Source: [MachineIoPlan.java](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/f234477b/src/main/java/cn/howxu/mmcr/api/machine/definition/MachineIoPlan.java).

**Fields**

No public fields; all data is accessed through methods.

**Methods**

#### `view() → MachineIoView`

Returns a new read-only view using the same capability snapshot, without adding requirements or performing simulation or IO. Use it to decide the planned amounts; feasibility must still be checked with `simulate()`.

#### `addInput(RecipeIoDeclaration requirement) → MachineIoPlan`

- **Parameters**: `requirement` (`RecipeIoDeclaration`) — an input declaration (`requirement.io() == INPUT`), typically from `api.itemInputRequirement(...)` / `api.fluidInputRequirement(...)` / `api.energyRequirement(...)` / `api.chemicalInput(...)` / `api.chemicalTagInput(...)` / `api.heatTemperatureInput(...)`. Decoded through `RecipeIoValidation.decodeIoRequirement`, then copied and stored.
- **Returns**: The current plan for chaining.
- **Throws**: `IllegalArgumentException` if `requirement.io()` is not `INPUT`.
- **Defaults**: None.
- **Example**:

```javascript
const plan = ctx.ioPlan()
    .addInput(api.itemInputRequirement("minecraft:iron_ingot", 1))
```

#### `addOutput(RecipeIoDeclaration requirement, OutputPolicy policy) → MachineIoPlan`

- **Parameters**: `requirement` (`RecipeIoDeclaration`) — an output declaration, typically from `api.itemOutputRequirement(...)` / `api.fluidOutputRequirement(...)` / `api.chemicalOutput(...)` / `api.heatOutput(...)`; obtain `policy` (`api.capability.plan.OutputPolicy`) through `api.outputPolicy()`.
- **Returns**: The current plan for chaining.
- **Throws**: `IllegalArgumentException` if the direction is not `OUTPUT` or declaration decoding fails; `IllegalStateException` when adding to a consumed plan.
- **Defaults**: Uses `REQUIRE_FULL` when `policy == null`. The `addOutput(RecipeIoDeclaration requirement)` overload also uses `REQUIRE_FULL`.
- **Example**:

```javascript
const plan = ctx.ioPlan()
    .addOutput(api.itemOutputRequirement("minecraft:iron_nugget", 10, 1.0),
               api.outputPolicy().ALLOW_PARTIAL)
```

#### `add(RecipeIoDeclaration requirement) → MachineIoPlan`

- **Parameters**: `requirement` (`RecipeIoDeclaration`) — automatically routed by direction to `addInput(...)` or `addOutput(requirement, REQUIRE_FULL)`.
- **Returns**: The current plan.
- **Throws**: As in the corresponding path (input mismatches throw `IllegalArgumentException`; the output policy is implicitly `REQUIRE_FULL`).
- **Defaults**: None.
- **Example**:

```javascript
const plan = ctx.ioPlan().add(api.energyRequirement(api.recipeIO().INPUT, 32))
```

#### `requirements() → List<MachineRequirement>`

- **Parameters**: None.
- **Returns**: A list of copies of decoded requirements, with **all inputs before outputs** and insertion order preserved within each group. Even if outputs are added first, new inputs are inserted before the first output and output policy indices are adjusted. Finish declaring requirements before simulating.
- **Throws**: Nothing.
- **Defaults**: Empty list.
- **Example**:

```javascript
const all = plan.requirements()
```

#### `simulate() → Simulation`

- **Parameters**: None.
- **Returns**: A `Simulation` record containing `inputsSatisfied`, `energySatisfied`, `outputs` (`List<OutputSimulation>`), and `failure` (the failure reason; `null` means simulation passed). You can call it repeatedly before `commit(...)` to preview results; it recalculates each time.
- **Throws**: `IllegalStateException` if the plan has been consumed by `commit(...)`.
- **Defaults**: No result until called.
- **Example**:

```javascript
const sim = plan.simulate()
if (sim.failure() == null) {
    plan.commit()
}
```

#### `commit() → CommitResult`

- **Parameters**: None.
- **Returns**: `CommitResult`; `successful` is `true` on success, and `failure` describes the failure reason.
- **Failure results**: Repeated commits return `CommitResult(false, null)` rather than throwing. Also returns failure when there is no cached successful simulation, simulation failed, or no actual `CraftingPlan` exists; **`commit()` does not simulate automatically** and consumes the plan even on failure.
- **Defaults**: Equivalent to `commit(ignored => {})`; the actual IO commit can still fail. Check `successful()` rather than relying only on earlier input checks.
- **Example**:

```javascript
const result = plan.commit()
if (!result.successful()) {
    console.log("commit failed:", result.failure())
}
```

#### `commit(Consumer<TransactionContext> transactionWrites) → CommitResult`

- **Parameters**: `transactionWrites` (`Consumer<TransactionContext>`), a transaction callback running in a NeoForge transfer transaction context. The callback receives NeoForge's `TransactionContext`; for data storage writes, prefer `commitData(...)` below.
- **Returns**: `CommitResult`.
- **Throws**: `NullPointerException` if the callback is `null`; callback and underlying transaction exceptions may propagate. Repeated commits and missing successful simulations return failure, with the same semantics as the no-argument commit.
- **Defaults**: None.
- **Example**:

```javascript
plan.commit(transaction => {
    // 低层 NeoForge transfer 事务操作
    // 必须此前成功 simulate；脚本额外写入需使用此 transaction
})
```

#### `commitData(Consumer<DataStorage.Transaction> transactionWrites) → CommitResult`

- **Parameters**: `transactionWrites` (`Consumer<api.data.view.DataStorage.Transaction>`), a data storage view transaction callback whose transaction can be passed to the three-argument overload of `ctx.dataStorage().set(...)`; this is not the `publicapi` transaction type.
- **Returns**: `CommitResult`.
- **Throws**: `NullPointerException` if `transactionWrites` is `null`; other commit semantics match `commit(...)`.
- **Example**:

```javascript
const storage = ctx.dataStorage()
if (storage == null) return
plan.commitData(transaction => {
    // 直接传入脚本值；写入会随 plan 一起回滚
    storage.set("energy", 20.0, transaction)
})
```

#### `outputSimulations() → List<OutputSimulation>` / `inputsSatisfied() → boolean` / `energySatisfied() → boolean`

- **Parameters**: None.
- **Returns**: Convenience accessors; if `simulate()` has not been called, they call it once automatically, then return the corresponding field.
- **Cache semantics**: With no cache, calls `simulate()`, which throws if the plan is consumed. With a cache, reads the original simulation result without simulating again, even if the plan has been committed. This is an old result and does not mean current resources still satisfy the requirements.
- **Defaults**: None.
- **Example**:

```javascript
if (plan.simulate().failure() == null) {
    plan.commit()
}
```

**Nested Records**

- `Simulation` — returned by `simulate()`. Fields: `inputsSatisfied` (`boolean`), `energySatisfied` (`boolean`), `outputs` (`List<OutputSimulation>`), and `failure` (`@Nullable ExecutionStatus`).
- `CommitResult` — returned by `commit(...)`. Fields: `successful` (`boolean`) and `failure` (`@Nullable ExecutionStatus`).

Read record fields through methods with the same names. `OutputSimulation` is in `api.capability.plan`, with accessors `requested() → long`, `accepted() → long`, and `fit() → OutputFit`; it only represents simulated amounts and fit classification, without producing outputs.

:::warning Notes

- `MachineIoPlan` is single-use: the first commit attempt consumes it, including attempts made before simulation or after a failed simulation. Repeated commits return `successful=false`; afterward, you cannot add requirements or call `simulate()` again. Convenience accessors may still read cached results, which do not permit another commit.
- `addInput(...)` / `addOutput(...)` reset the cached `Simulation`; you do not need to call `simulate()` manually to clear it.
- `OutputPolicy.ALLOW_PARTIAL` permits partial outputs when capacity is limited; `REQUIRE_FULL` requires room for all outputs. `inputsSatisfied` and `energySatisfied` only classify input failures and do not establish that outputs passed; check `Simulation.failure()` and the final `CommitResult.successful()`.
- `TransactionContext` is only usable inside the `commit(callback)` callback. The context closes when the callback returns, and accessing it outside the callback throws.
- Nontransactional `DataStorage.set(...)` (without `transaction`) and ordinary `remove` take effect immediately, do not register transaction snapshots themselves, and have no transactional consistency guarantee. The underlying `DataStorage` transaction snapshot saves the entire Map; once a transactional write has registered a snapshot for that storage, later ordinary writes or removals may also be overwritten by whole-map restoration on rollback. Do not infer per-key rollback boundaries from mixed operations; writes that must commit consistently with IO must use the transactional version.
:::
## 9. Levels and Level Types

### `LevelTypeBuilderJS`

> `cn.howxu.mmcr.compat.kubejs.LevelTypeBuilderJS` is the level type builder returned by `MMCRStartupEventJS.createLevelType`.

**Fields**

| Name | Type | Default | Description |
|------|------|------|------|
| `displayNameKey` | `String` | `null` | Translation key for the level type's display name. |

**Methods**

#### `displayName(String displayName) → LevelTypeBuilderJS`

- **Parameters**: `displayName` (`String`), a translation key or text.
- **Returns**: The current builder; writes to `displayNameKey`.
- **Throws**: Nothing.
- **Defaults**: Uses the type ID string as the translation key when unset.
- **Example**:

```javascript
event.createLevelType("example:coil").displayName("level.example.coil")
```

#### `displayNameKey(String key) → LevelTypeBuilderJS`

- **Parameters**: `key` (`String`), a translation key.
- **Returns**: The current builder; an alias for `displayName`.
- **Throws**: Nothing.
- **Defaults**: None.
- **Example**:

```javascript
event.createLevelType("example:coil").displayNameKey("level.example.coil")
```

#### `createObject() → LevelType`

- **Parameters**: None.
- **Returns**: An immutable `LevelType`.
- **Throws**: No additional exceptions.
- **Defaults**: Falls back to the type ID string when the display name is unset.
- **Example**:

```javascript
const type = levelTypeBuilder.createObject()
```

#### `registerObject() → void`

- **Parameters**: None.
- **Returns**: Nothing; registers the `LevelType` in the current structure registration window.
- **Throws**: `ApiRegistrationException` on duplicates or if the window is frozen.
- **Defaults**: None.
- **Example**:

```javascript
levelTypeBuilder.registerObject()
```

#### `register() → LevelTypeBuilderJS`

- **Parameters**: None.
- **Returns**: The current builder.
- **Throws**: As in `registerObject()`.
- **Defaults**: None.
- **Example**:

```javascript
event.createLevelType("example:coil").displayNameKey("level.example.coil").register()
```

### `MachineLevelBuilderJS`

`type` provides `type(String typeId)` and `type(Identifier typeId)`, both setting the parent level type and returning the current builder; a `null` `Identifier` throws `NullPointerException`. `state` still has only a string entry point. Support for ID objects in `type` does not allow passing `BlockState` or `Identifier` to `state`.

> `cn.howxu.mmcr.compat.kubejs.MachineLevelBuilderJS` is the builder for individual levels returned by `MMCRStartupEventJS.createLevel`.

**Fields**

| Name | Type | Default | Description |
|------|------|------|------|
| `typeId` | `Identifier` | `null` | Parent level type ID. |
| `priority` | `int` | `0` | Larger values mean higher levels within the same type; must be unique within that type. |
| `state` | `String` | `null` | Deferred block-state ID, optionally including properties. |
| `modifier` | `ModifierDefinition` | `ModifierDefinition.EMPTY` | Set of modifiers applied when the level is active. |

**Methods**

#### `type(String typeId) → MachineLevelBuilderJS`

- **Parameters**: `typeId` (`String`), a registered level type ID.
- **Returns**: The current builder.
- **Throws**: `IllegalArgumentException` if the ID is invalid.
- **Defaults**: `createObject()` throws `IllegalStateException` if unset.
- **Example**:

```javascript
event.createLevel("example:coil_iron").type("example:coil")
```

#### `priority(int priority) → MachineLevelBuilderJS`

- **Parameters**: `priority` (`int`), where larger values mean higher levels within the same type: `2` is higher than `1`, and `1` is higher than `0`. This is the opposite of recipe search, where smaller values are tried first.
- **Returns**: The current builder.
- **Throws**: Nothing.
- **Defaults**: `0`.
- **Example**:

```javascript
event.createLevel("example:coil_iron").type("example:coil").priority(0)
```

#### `state(String blockStateId) → MachineLevelBuilderJS`

- **Parameters**: `blockStateId` (`String`), a block ID or state string such as `minecraft:oak_log[axis=y]`. Omitted properties retain defaults. `BlockState` is no longer accepted.
- **Returns**: The current builder; stores the string without querying the block registry.
- **Throws**: `NullPointerException` for `null`. `createObject()` validates the resource ID and bracket form. Unknown blocks, unknown properties, and invalid property values are reported with the level ID as registration exceptions when the structure window freezes and converts level declarations.
- **Defaults**: `createObject()` throws `IllegalStateException` if unset.
- **Example**:

```javascript
event.createLevel("example:coil_iron").state("minecraft:iron_block")
```

#### `modifier(ModifierDefinition modifier) → MachineLevelBuilderJS`

- **Parameters**: `modifier` (`ModifierDefinition`), a set of machine modifiers created through `KubeJSApi.modifierDefinition(...)`.
- **Returns**: The current builder.
- **Throws**: `NullPointerException` if `modifier` is `null`.
- **Defaults**: `ModifierDefinition.EMPTY`.
- **Example**:

```javascript
const api = event.getAPI()
event.createLevel("example:coil_iron")
    .modifier(api.modifierDefinition([
        api.modifier("duration", "input", 0.95, "multiply", false),
        api.modifier("parallelism", "machine", 4, "add", false)
    ]))
```

#### `createObject() → MachineLevel`

- **Parameters**: None.
- **Returns**: An immutable `cn.howxu.mmcr.api.machine.definition.MachineLevel` declaration with an unresolved block state and empty display stack, no longer a runtime `api.machine.level.MachineLevel`.
- **Throws**: `IllegalStateException` if `type` or `state` is unset; `IllegalArgumentException` for an invalid resource ID or bracket form.
- **Defaults**: `modifier` is `ModifierDefinition.EMPTY`.
- **Example**:

```javascript
const level = levelBuilder.createObject()
```

#### `registerObject() → void`

- **Parameters**: None.
- **Returns**: Nothing; registers the `MachineLevel` in the current structure registration window.
- **Throws**: `ApiRegistrationException` on duplicates or if the window is frozen; the registry rejects unregistered types.
- **Defaults**: None.
- **Example**:

```javascript
levelBuilder.registerObject()
```

#### `register() → MachineLevelBuilderJS`

- **Parameters**: None.
- **Returns**: The current builder.
- **Throws**: As in `registerObject()`.
- **Defaults**: None.
- **Example**:

```javascript
event.createLevel("example:coil_iron")
    .type("example:coil")
    .state("minecraft:iron_block")
    .register()
```

:::warning Notes

- Register level types before individual levels; registering a level first is rejected because its type cannot be found.
- A level's `priority` represents its rank within the same type. Recipe level requirements check `actual priority >= required priority`, so higher levels can satisfy lower-level requirements without matching the level ID exactly. It does not replace structure level slots or recipe `requiresLevel(...)` declarations.
- Both `priority` and representative block state must be unique within a type; registration validation rejects duplicates. Do not leave every level at the default `0` when registering multiple levels.
- `modifier` uses the unified `ModifierDefinition(List<MachineModifier>)`; the old `parallelismBonus` / `factoryThreadBonus` / `IDENTITY` fields are not present here. Numeric entries must be finite, and targets, scopes, and chance flags are validated by `MachineModifier`; values for all operations should not be interpreted as positive multipliers.
:::
## 10. Controller Screen Text

### `ControllerScreenTextEventJS`

`append`, `appendAfter`, `replace`, `appendTranslatable`, `appendAfterTranslatable`, `replaceTranslatable`, and `remove` retain the string line ID entry points below and provide corresponding `Identifier` overloads. Both line IDs in the `appendAfter` family change to `Identifier` together; scopes, translation keys, and translation arguments are unchanged. String line IDs still require an explicit namespace, while ID-object overloads use the already parsed IDs directly.

> `cn.howxu.mmcr.compat.kubejs.ControllerScreenTextEventJS` is the event object passed to `MMCRStartupEventJS.registerControllerScreenText` callbacks, allowing you to add, modify, or remove text rows on the controller screen.

**Fields**

| Name | Type | Description |
|------|------|------|
| `context` | `ControllerRuntimeContext` | Controller runtime context; not visible to `MachineBehaviorBuilderJS`, used only for internal bridging. |

**Methods**

#### `machineId() → Identifier`

- **Parameters**: None.
- **Returns**: The registered ID of the machine associated with the current screen.
- **Throws**: Nothing.
- **Defaults**: None.
- **Example**:

```javascript
event.registerControllerScreenText("example:press", text => {
    const id = text.machineId()
})
```

#### `controllerPos() → BlockPos`

- **Parameters**: None.
- **Returns**: The current controller block position.
- **Throws**: Nothing.
- **Defaults**: None.
- **Example**:

```javascript
const pos = text.controllerPos()
```

#### `append(String scope, String lineId, Component text) → void`

- **Parameters**: `scope` (`String`), either `controller` or `operation`; `lineId` (`String`), which must be namespaced, such as `example:status`; `text` (`Component`), the screen text.
- **Returns**: Nothing.
- **Throws**: `IllegalArgumentException` if `scope` is empty or not allowed; `lineId` is empty or missing a namespace or path; or `text` is `null`.
- **Defaults**: None.
- **Example**:

```javascript
text.append("controller", "example:status", Text.literal("Idle"))
```

#### `appendAfter(String scope, String lineId, String afterLineId, Component text) → void`

- **Parameters**: `scope` (`String`), either `controller` or `operation`; `lineId` (`String`), the new row ID; `afterLineId` (`String`), an existing row ID; `text` (`Component`) — the text.
- **Returns**: Nothing.
- **Throws**: `IllegalArgumentException` if either ID is invalid or `text` is `null`.
- **Defaults**: None.
- **Example**:

```javascript
text.appendAfter("operation", "example:new", "example:in", Text.literal("after"))
```

#### `replace(String lineId, Component text) → void`

- **Parameters**: `lineId` (`String`), an existing row ID; `text` (`Component`), the new text.
- **Returns**: Nothing.
- **Throws**: `IllegalArgumentException` if `lineId` is invalid or `text` is `null`.
- **Defaults**: None.
- **Example**:

```javascript
text.replace("example:status", Text.literal("Updated"))
```

#### `appendTranslatable(String scope, String lineId, String key, Object... args) → void`

- **Parameters**: `scope` and `lineId` as above; `key` (`String`), a translation key; `args` (`Object...`), translation placeholder arguments.
- **Returns**: Nothing.
- **Throws**: `IllegalArgumentException` if `scope`/`lineId`/`key` is invalid or `args` is `null`.
- **Defaults**: None.
- **Example**:

```javascript
text.appendTranslatable("controller", "example:status", "gui.example.status", Text.literal("75%"), 4)
```

#### `appendAfterTranslatable(String scope, String lineId, String afterLineId, String key, Object... args) → void`

- **Parameters**: Similar to `appendTranslatable`, with an additional `afterLineId`.
- **Returns**: Nothing.
- **Throws**: `IllegalArgumentException` if either ID or `key` is invalid, or `args` is `null`.
- **Defaults**: None.
- **Example**:

```javascript
text.appendAfterTranslatable("controller", "example:after", "example:in", "gui.example.after", Text.literal("arg"))
```

#### `replaceTranslatable(String lineId, String key, Object... args) → void`

- **Parameters**: `lineId` (`String`), an existing row ID; `key` (`String`), a translation key; `args` (`Object...`), translation placeholder arguments.
- **Returns**: Nothing.
- **Throws**: `IllegalArgumentException` if `lineId`/`key` is invalid or `args` is `null`.
- **Defaults**: None.
- **Example**:

```javascript
text.replaceTranslatable("example:status", "gui.example.status")
```

#### `remove(String scope, String lineId) → void`

- **Parameters**: `scope` (`String`), either `controller` or `operation`; `lineId` (`String`), an existing row ID.
- **Returns**: Nothing.
- **Throws**: `IllegalArgumentException` if `scope` or `lineId` is invalid.
- **Defaults**: None.
- **Example**:

```javascript
text.remove("operation", "example:status")
```

#### Java-Side Static Helpers

- `parseIdentifier(String value, String name)`: Parses a namespaced ID; throws `IllegalArgumentException` containing the field name on failure.
- `handler(Consumer<ControllerScreenTextEventJS> handler)`: Wraps a script callback as a `ControllerScreenTextHandler`.
- `parseScope(String value)`: Maps a string to `ControllerScreenTextScope`; throws `IllegalArgumentException` for values other than `controller`/`operation`.
- `parseNamespacedIdentifier(String value, String name)`: Validates that `value` contains a namespace and path, then calls `parseIdentifier`.

These are not public script entry points: `parseIdentifier` / `handler` are package-private, and `parseScope` / `parseNamespacedIdentifier` are private. The screen event's `context` field is also private and cannot be accessed directly.

**Registration Entry Point**

Controller screen text can only be registered during startup through `MMCRStartupEventJS.registerControllerScreenText(String machineId, Consumer<ControllerScreenTextEventJS> handler)`; `MMCRServerEventJS` has no such method.

**Example**

```javascript
MMCREvents.startup(event => {
    event.registerControllerScreenText("example:press", text => {
        text.append("controller", "example:status", Text.literal("Idle"))
        text.appendTranslatable("operation", "example:progress", "gui.example.progress", 50)
    })
})
```

:::warning Notes

- `lineId` must be a valid namespaced ID; `your_mod:line_name` is recommended.
- Static text rows (`controller` scope) are re-evaluated every client tick; `replace` uses last-write-wins semantics.
- Translation placeholder arguments support `Component` and primitive numeric values; do not pass objects that cannot be serialized to JSON.
:::
## 11. Internal Helpers

> This section lists helper classes used internally by the KubeJS integration layer, **not exposed to scripts**. They support the APIs above; do not reference them directly in user scripts.

### `KubeJSInterfaceHelpers`

> `cn.howxu.mmcr.compat.kubejs.KubeJSInterfaceHelpers` is the internal KubeJS-side factory for block predicates, port tiers, and smart interface requirements. All same-name methods in `KubeJSApi`, along with the port predicate and tier factories in `MachineBuilderJS`/`MachineStructureBuilderJS`/`MachineStructureStageBuilderJS`, delegate here; regular scripts do not need to call it directly.

Although this class is a public factory, it has no global binding; regular scripts should prefer the facade/builders. It provides input/output/combined predicates for items, fluids, energy, chemicals, radioactive chemicals, and heat; upgrade bus predicates; `ports()`; `anyOfPort(String...)` / `anyOfPort(api.machine.definition.BlockPredicate...)`; and a zero-argument `anyOfPort()` that explicitly throws. `anyOfPort(Identifier...)` is marked `@HideFromJS` and is Java-only. It also provides `factoryController`, `parallelControllers`, `smartInterface`, `dataStorage`, `networkInterface`, `port(String)` / `port(Identifier)`, twelve port tier / presence factories, two `smartInterfaceInput` overloads (fixed value and range), and one `smartInterfaceOutput`. The private `convert(...)` method converts underlying definition predicates to `api.machine.BlockPredicate`.

The facade and builders do not automatically expose every helper method: for example, the facade only exposes combined Mekanism port predicates, not `anyOfChemicalInput`; the machine builder has no `factoryController`, and the stage builder has no `dataStorage`.

The helper's direction-specific Mekanism factories are named `anyOfChemicalInput()` / `anyOfChemicalOutput()`, `anyOfRadioactiveChemicalInput()` / `anyOfRadioactiveChemicalOutput()`, and `anyOfHeatInput()` / `anyOfHeatOutput()`; all return the underlying `BlockPredicate`. `port(String)` / `port(Identifier)` construct a single port predicate; `anyOfPort` does not accept an empty list. The eight builder factories with tier parameters are `itemInputTier`, `itemOutputTier`, `fluidInputTier`, `fluidOutputTier`, `energyInputTier`, `energyOutputTier`, `chemicalInputTier`, and `chemicalOutputTier`; the four no-argument factories are `radioactiveChemicalInputTier()`, `radioactiveChemicalOutputTier()`, `heatInputTier()`, and `heatOutputTier()`. All return `PortTierRequirementSpec`. See [Port Tiers and Port Requirements](#port-requirements) for full tier names and presence semantics.

### `MachineRecipeFactory`

> `cn.howxu.mmcr.compat.kubejs.MachineRecipeFactory` is the KubeJS-side `KubeRecipeFactory` for the `mmcr:machine_recipe` recipe type. It exposes only two static constants:

- `TYPE` (`Identifier`) — the recipe type ID `mmcr:machine_recipe`.
- `INSTANCE` (`KubeRecipeFactory`) — the factory instance used by KubeJS's `RecipeFactoryRegistry`.

There are also four static helper methods for the integration layer: `allowPartialOutputs(KubeRecipe) → boolean`, `smartInterfaceInput(String, float) → MachineRequirement`, `smartInterfaceInput(String, float, float) → MachineRequirement`, and `smartInterfaceOutput(String, float) → MachineRequirement`. The first reads a JSON flag and is not a setter; scripts set the flag through the schema's same-name no-argument function.

### `MachineRecipeSchema`

> `cn.howxu.mmcr.compat.kubejs.MachineRecipeSchema` defines the `RecipeSchema` for `mmcr:machine_recipe` recipes (see Section 7). Internally, it maintains nine `RecipeKey` entries — `RECIPE_POOL` (`recipe_pool`)/`TICK_TIME`/`OUTPUTS`/`MODIFIERS`/`REQUIREMENTS`/`MAX_THREADS`/`PARALLELIZED`/`CANCEL_IF_PER_TICK_FAILS`/`ALLOW_PARTIAL_OUTPUTS` — along with the generic `JSON_ELEMENT` JSON component and a static `SCHEMA` instance.

`register(RecipeSchemaRegistry)` is called during the plugin's `registerRecipeSchemas` phase, and the internal `JsonElementComponent` bridges JSON elements and the KubeJS type system. Scripts should not construct `MachineRecipeSchema` directly; use its registered fields and functions through `event.custom({ type: "mmcr:machine_recipe", ... })`.

Within the component, `type()` returns the `mmcr:json` component type key, `codec()` converts JSON using `Codec.PASSTHROUGH`, `typeInfo()` declares `JsonElement`, `wrap(RecipeScriptContext, Object)` converts script values through KubeJS's `JsonUtils.of`, and `allowEmpty()` returns `true`. Each additional function's internal `arguments()` declares parameter components, and `execute(...)` modifies and saves the recipe JSON; these are KubeJS execution interfaces, not new methods for user scripts.

### `Plugin`

> `cn.howxu.mmcr.compat.kubejs.Plugin` is MMCR's `KubeJSPlugin` implementation. It injects `MMCR` and `MMCREvents` in `registerBindings` and registers only the `mmcr` event group in `registerEvents`; the three registration methods below provide `MachineRecipeFactory.INSTANCE`, `JSON_ELEMENT`, and `MachineRecipeSchema.SCHEMA`, respectively.

These methods are `registerRecipeFactories(RecipeFactoryRegistry)`, `registerRecipeComponents(RecipeComponentTypeRegistry)`, and `registerRecipeSchemas(RecipeSchemaRegistry)`. All are called by KubeJS and are not registration entry points for user scripts.

`beforeScriptsLoaded` and `afterScriptsLoaded` also handle the following:

- Open a `KubeJSContentReloadTransaction` before loading `ScriptType.SERVER` scripts.
- Call `PublicApiBootstrap.begin()` and register development levels (currently a no-op) before loading `ScriptType.STARTUP` scripts.
- Call `MMCREvents.postServer()` and commit the transaction through `Plugin.completeServerReload(...)` after loading `ScriptType.SERVER` scripts.
- Call `MMCREvents.postStartup()` and `StartupContentRegistration.completeKubeJSStartupIfReady()` after loading `ScriptType.STARTUP` scripts.

Before client script loading, the error count is recorded; afterward, the recipe information event is posted. The new script declarations replace the previous recipe descriptions and layouts only if JEI is available and the error count has not increased. Otherwise, the previous declarations stay in effect.

Scripts do not need to reference `Plugin` directly.

### `KubeJSContentReloadTransaction`

> `cn.howxu.mmcr.compat.kubejs.KubeJSContentReloadTransaction` accumulates structures and recipes during the `MMCREvents.server` transaction. Both `MachineStructureBuilderJS.build()` and `MachineRecipeBuilderJS.build()` obtain the current transaction through `KubeJSContentReloadTransaction.active()` and call `registerStructure(...)` or `registerRecipe(...)`.

Each ID can be registered only once per content type in a transaction. When preparing candidate content, it reads the dynamic snapshot, removes entries published by this transaction in the previous cycle that still match the current snapshot, then adds the current declarations. Recipes whose IDs already belong to another recipe pool are skipped and logged as errors. `RuntimeContentCoordinator.commitDynamicAndSnapshot` validates and publishes structure/recipe snapshots together, returning errors and the actual snapshot; the transaction retains this cycle's valid recipes for later replacement.

Source: [KubeJSContentReloadTransaction](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/f234477b/src/main/java/cn/howxu/mmcr/compat/kubejs/KubeJSContentReloadTransaction.java), [Plugin.completeServerReload](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/f234477b/src/main/java/cn/howxu/mmcr/compat/kubejs/Plugin.java#L127). The condition for completing a reload is `errorCount == initialErrorCount || transaction.hasPublishableContent()`. If publishable candidates exist, it still attempts to commit valid content and synchronize the actual snapshot even when new errors appear in the script console; there is no guarantee that "any script error rolls back the entire cycle." The completion path clears the active transaction in `finally`; the abort path removes the current transaction and clears active state. This class is package-private and not visible to scripts.

### `KubeJSRecipeSync`

> `cn.howxu.mmcr.compat.kubejs.KubeJSRecipeSync` is the synchronization entry point called by the KubeJS datapack recipe reload mixin (`RecipeManagerMixin`). `replaceDataPackRecipes(Iterable<RecipeHolder<?>>)` is called each time KubeJS datapack recipes finish loading:

1. Iterates through the supplied `RecipeHolder` entries and selects those of type `MachineRecipe`.
2. Skips recipes owned by the currently active transaction based on the holder ID or recipe content, and validates that their recipe pools are registered; it does not skip every recipe ever published.
3. Calls `RuntimeContentCoordinator.replaceKubeJSRecipesAndSnapshot` to replace the KubeJS datapack recipe layer and reloads the display if JEI is available.

This class is an internal bridge that is not visible to scripts.

### `KubeJSReloadHooks`

> `cn.howxu.mmcr.compat.kubejs.KubeJSReloadHooks` bridges calls to `Plugin.abortServerReload(manager)` from KubeJS reload mixins on error paths, avoiding the need to place mixins outside the public `compat.kubejs` package. It exposes only the static `abortServerReload(Object manager)` method and is not visible to scripts.

---

## Appendix: Pinned Source Index

The index below covers all 22 source files under `compat/kubejs`, making it easier to check public entry points, hidden overloads, and internal calls. Links are pinned to their corresponding source commits.

- **Globals and events**: [MMCRKubeJS](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/5912f92f611da4a94d85f26644a3f9b99e534d27/src/main/java/cn/howxu/mmcr/compat/kubejs/MMCRKubeJS.java), [MMCRValues](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/5912f92f611da4a94d85f26644a3f9b99e534d27/src/main/java/cn/howxu/mmcr/compat/kubejs/MMCRValues.java), [MMCREvents](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/5912f92f611da4a94d85f26644a3f9b99e534d27/src/main/java/cn/howxu/mmcr/compat/kubejs/MMCREvents.java), [MMCRStartupEventJS](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/5912f92f611da4a94d85f26644a3f9b99e534d27/src/main/java/cn/howxu/mmcr/compat/kubejs/MMCRStartupEventJS.java), [MMCRServerEventJS](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/5912f92f611da4a94d85f26644a3f9b99e534d27/src/main/java/cn/howxu/mmcr/compat/kubejs/MMCRServerEventJS.java), [RecipeInformationEventJS](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/5912f92f611da4a94d85f26644a3f9b99e534d27/src/main/java/cn/howxu/mmcr/compat/kubejs/RecipeInformationEventJS.java).
- **Machines and structures**: [MachineBuilderJS](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/0b4e5f32265a19314bfca1134b74450f7d2e9018/src/main/java/cn/howxu/mmcr/compat/kubejs/MachineBuilderJS.java), [MachineStructureBuilderJS](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/5912f92f611da4a94d85f26644a3f9b99e534d27/src/main/java/cn/howxu/mmcr/compat/kubejs/MachineStructureBuilderJS.java), [MachineStructureStageBuilderJS](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/5912f92f611da4a94d85f26644a3f9b99e534d27/src/main/java/cn/howxu/mmcr/compat/kubejs/MachineStructureStageBuilderJS.java), [MachineBehaviorBuilderJS](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/5912f92f611da4a94d85f26644a3f9b99e534d27/src/main/java/cn/howxu/mmcr/compat/kubejs/MachineBehaviorBuilderJS.java), [MachineLevelBuilderJS](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/5912f92f611da4a94d85f26644a3f9b99e534d27/src/main/java/cn/howxu/mmcr/compat/kubejs/MachineLevelBuilderJS.java), [LevelTypeBuilderJS](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/5912f92f611da4a94d85f26644a3f9b99e534d27/src/main/java/cn/howxu/mmcr/compat/kubejs/LevelTypeBuilderJS.java).
- **Factories and recipes**: [KubeJSApi](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/5912f92f611da4a94d85f26644a3f9b99e534d27/src/main/java/cn/howxu/mmcr/compat/kubejs/KubeJSApi.java), [KubeJSInterfaceHelpers](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/5912f92f611da4a94d85f26644a3f9b99e534d27/src/main/java/cn/howxu/mmcr/compat/kubejs/KubeJSInterfaceHelpers.java), [MachineRecipeBuilderJS](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/5912f92f611da4a94d85f26644a3f9b99e534d27/src/main/java/cn/howxu/mmcr/compat/kubejs/MachineRecipeBuilderJS.java), [MachineRecipeSchema](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/5912f92f611da4a94d85f26644a3f9b99e534d27/src/main/java/cn/howxu/mmcr/compat/kubejs/MachineRecipeSchema.java), [MachineRecipeFactory](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/5912f92f611da4a94d85f26644a3f9b99e534d27/src/main/java/cn/howxu/mmcr/compat/kubejs/MachineRecipeFactory.java).
- **Text**: [ControllerScreenTextEventJS](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/5912f92f611da4a94d85f26644a3f9b99e534d27/src/main/java/cn/howxu/mmcr/compat/kubejs/ControllerScreenTextEventJS.java).
- **Loading and synchronization**: [Plugin](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/59943952980c1ae5048537a00b5978ef483e3818/src/main/java/cn/howxu/mmcr/compat/kubejs/Plugin.java), [KubeJSContentReloadTransaction](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/5912f92f611da4a94d85f26644a3f9b99e534d27/src/main/java/cn/howxu/mmcr/compat/kubejs/KubeJSContentReloadTransaction.java), [KubeJSRecipeSync](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/5912f92f611da4a94d85f26644a3f9b99e534d27/src/main/java/cn/howxu/mmcr/compat/kubejs/KubeJSRecipeSync.java), [KubeJSReloadHooks](https://github.com/Nibelungorum/ModularMachinery-Community-Refoxed/blob/5912f92f611da4a94d85f26644a3f9b99e534d27/src/main/java/cn/howxu/mmcr/compat/kubejs/KubeJSReloadHooks.java).

## Appendix: Cross-Section Notes

- **Lifecycle**: MMCR's startup window is opened by `Plugin.beforeScriptsLoaded` and closed by `afterScriptsLoaded`; machine definitions, levels, modifiers, and controller screen text must be registered within `MMCREvents.startup` callbacks. `MMCREvents.server` callbacks run inside the server-side KubeJS content transaction; calling `build()` after that transaction has ended throws `IllegalStateException`.
- **Block predicate types**: The facade returns `cn.howxu.mmcr.api.machine.BlockPredicate`, and `modifierUse` converts it to `cn.howxu.mmcr.api.machine.definition.BlockPredicate`. Both are in the underlying `api`; `publicapi` views cannot replace script bridge parameters.
- **Multiple recipe paths**: Data-driven recipes and programmatic transactional recipes use separate collection paths; without an active transaction, programmatic `build()` uses static registration. `MachineRecipeConverter` is an IO conversion bridge, not a separate recipe registration channel. Avoid duplicate IDs across layers; duplicate registration within a transaction is rejected, while cross-layer conflicts are validated by the content coordinator. There is no guarantee that every path immediately throws the same exception.
- **Network requests**: `sendRequest` throws `IllegalArgumentException` if the target interface cannot be found or is absent from `source`'s connection table; once queued, server-side network processing triggers `requestProcess` with the same ID. Failed checks during processing pass along the failure reason; the failure callback must already be registered on the source machine. The request body's root object must be a string-keyed map, with no empty or non-string keys; values are ultimately wrapped into `DataValue` by [`api.dataValue(...)`](#datavalue-object-value-→-datavalue).
- **Smart interfaces**: A smart interface type registered through `MachineBuilderJS.smartInterface(type, ...)` is a machine-level declaration. Structures can also use `set(symbol, smartInterfaceBlock())` to determine which positions allow interfaces; interface values are stored by the smart interface block and read by its bound controller.
- **Hot-reload scope**: Machine definitions, level types, levels, modifiers, and controller screen text are registered in startup scripts and require a game restart after changes; structures and recipe content can be reloaded with `/reload`.
- **Language conventions**: KubeJS converts the relevant arguments, but this does not make same-name classes in different Java packages interchangeable. Overloads marked `@HideFromJS` are for Java-side use only: `extension(BlockArray...)`, `pattern(List<String>)`, and the `Identifier...` overloads of `recipePool`, `host`, `requiredHosts`, and `anyOfPort` are hidden. Single-value or fixed-arity `Identifier` overloads for machine textures/sounds are now script-visible; `fullStructure(...)`, `controllerSpec(...)`, and the machine constructors also lack this annotation.
