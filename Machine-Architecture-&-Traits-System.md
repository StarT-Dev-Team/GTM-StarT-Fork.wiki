# 03. Machine Architecture & Traits System

GregTech machines are built using a **Type-Instance (Definition-Behavior)** architecture combined with a **Trait Composition System**. This decouples machine configuration and rendering from runtime execution and block entity state.

---

## 1. Core Architecture & Mental Model

```mermaid
classDiagram
    class MachineDefinition {
        +ResourceLocation id
        +int tier
        +GTRecipeType[] recipeTypes
        +BiFunction metaMachineFactory
        +ResourceLocation modelRenderer
    }
    
    class MetaMachineBlockEntity {
        +MetaMachine metaMachine
    }

    class MetaMachine {
        +MachineDefinition definition
        +attachTraits()
        +serverTick()
        +clientTick()
        +createUI()
    }

    class MachineTrait {
        +MetaMachine machine
        +onMachineLoad()
        +serverTick()
    }

    class RecipeLogic {
        +GTRecipe currentRecipe
        +int progress
        +int maxProgress
    }

    class NotifiableItemStackHandler {
        +ItemStack[] storage
    }

    class NotifiableEnergyContainer {
        +long energyStored
        +long energyCapacity
    }

    MachineDefinition --> MetaMachine : creates
    MetaMachineBlockEntity *-- MetaMachine : hosts
    MetaMachine *-- MachineTrait : composes
    MachineTrait <|-- RecipeLogic
    MachineTrait <|-- NotifiableItemStackHandler
    MachineTrait <|-- NotifiableEnergyContainer
```

1. [`MachineDefinition`](https://github.com/StarT-Dev-Team/GTM-StarT-Fork/blob/develop/src/main/java/com/gregtechceu/gtceu/api/machine/MachineDefinition.java): The flyweight registry object holding static metadata (tier, recipe type, overlays, textures, tooltips). Registered in [`GTRegistries.MACHINES`](https://github.com/StarT-Dev-Team/GTM-StarT-Fork/blob/develop/src/main/java/com/gregtechceu/gtceu/api/registry/GTRegistries.java).
2. [`MetaMachineBlockEntity`](https://github.com/StarT-Dev-Team/GTM-StarT-Fork/blob/develop/src/main/java/com/gregtechceu/gtceu/api/blockentity/MetaMachineBlockEntity.java): The Minecraft `BlockEntity` that delegates ticking, capability queries, and NBT serialization directly to the `MetaMachine`.
3. [`MetaMachine`](https://github.com/StarT-Dev-Team/GTM-StarT-Fork/blob/develop/src/main/java/com/gregtechceu/gtceu/api/machine/MetaMachine.java): The logical brain of the machine where state and behavior reside.
4. [`MachineTrait`](https://github.com/StarT-Dev-Team/GTM-StarT-Fork/blob/develop/src/main/java/com/gregtechceu/gtceu/api/machine/trait/MachineTrait.java): Modular capability handlers (inventories, tanks, recipe solvers, energy containers) plugged into a `MetaMachine`.

---

## 2. Machine Lifecycle (`MetaMachine`)

[`MetaMachine`](https://github.com/StarT-Dev-Team/GTM-StarT-Fork/blob/develop/src/main/java/com/gregtechceu/gtceu/api/machine/MetaMachine.java) provides lifecycle callbacks that override standard Minecraft block events:

- `onLoad()`: Called when the machine is loaded into the world or placed. Ideal for attaching listeners and scheduling updates.
- `onUnload()`: Called when chunk unloads or block is destroyed. Cleanup event subscriptions here.
- `serverTick()`: Executed once per game tick on the logical server. Ticks attached traits.
- `clientTick()`: Executed once per client tick for rendering animations or particles.
- `onNeighborChanged(Block block, BlockPos fromPos, boolean isMoving)`: Triggers redstone updates and pipe re-checks.
- `onRotated(Direction oldFacing, Direction newFacing)`: Called when turned with a wrench. Updates I/O sides.
- `saveManagedPersistentData(CompoundTag tag, boolean forDrop)`: Serializes custom machine data (managed automatically for fields annotated with `@Persisted`).

---

## 3. Comprehensive `MachineBuilder` API Reference

Machines are configured and registered using [`MachineBuilder<DEFINITION>`](https://github.com/StarT-Dev-Team/GTM-StarT-Fork/blob/develop/src/main/java/com/gregtechceu/gtceu/api/registry/registrate/MachineBuilder.java) created through `GTRegistrate.create(modid).machine(...)`.

### 3.1 Tier, Recipes & Voltage
| Method Signature | Description |
|---|---|
| `tier(int tier)` | Sets the machine's voltage tier (e.g. `GTValues.LV`, `GTValues.HV`). Controls hull textures, default energy capacities, and tooltips. |
| `recipeType(GTRecipeType type)` | Binds a single [`GTRecipeType`](https://github.com/StarT-Dev-Team/GTM-StarT-Fork/blob/develop/src/main/java/com/gregtechceu/gtceu/api/recipe/GTRecipeType.java) to this machine. |
| `recipeTypes(GTRecipeType... types)` | Binds multiple recipe types (e.g. Chemical Reactor supporting both standard and atmospheric reactions). |
| `recipeOutputLimits(Reference2IntMap limits)` | Sets per-capability maximum output slot restrictions. |

### 3.2 Block, Item & Model Properties
| Method Signature | Description |
|---|---|
| `rotationState(RotationState state)` | Controls allowable rotations: `RotationState.NONE`, `RotationState.Y_AXIS` (cardinal directions only), `RotationState.NON_Y_AXIS` (standard 6-facing), `RotationState.ALL`. |
| `shape(VoxelShape shape)` | Configures custom collision and bounding boxes (defaults to full cube `Shapes.block()`). |
| `allowExtendedFacing(boolean allow)` | When true, allows the machine front face to point up or down (`Direction.UP`, `Direction.DOWN`). |
| `hasBER(boolean hasBER)` | Declares whether the machine requires a dynamic Block Entity Renderer (BER) for animated moving parts. |
| `renderMultiblockWorldPreview(boolean render)`| Toggles the in-world holographic structure preview when holding a terminal or projector. |
| `renderMultiblockXEIPreview(boolean render)`  | Toggles the 3D structure preview page inside JEI/EMI/REI. |
| `blockProp(NonNullUnaryOperator<Properties> p)`| Customizes vanilla `BlockBehaviour.Properties` (hardness, blast resistance, light emission, slipperiness). |
| `itemProp(NonNullUnaryOperator<Properties> p)` | Customizes vanilla item properties (rarity, fire resistance, stack size). |
| `blockBuilder(Consumer<BlockBuilder> consumer)`| Direct escape hatch to Registrate's underlying block builder. |
| `itemBuilder(Consumer<ItemBuilder> consumer)`  | Direct escape hatch to Registrate's underlying item builder. |
| `paintingColor(int color)` | Sets the base color applied to this machine when painted with a spray can. |
| `itemColor(BiFunction<ItemStack, Integer, Integer>)` | Custom item tint handler for layers (layer 0=base, layer 1=paint, layer 2=tier color). |

### 3.3 Abilities & Part Integration
| Method Signature | Description |
|---|---|
| `abilities(PartAbility... abilities)` | Declares multiblock part abilities provided by this block (e.g. `PartAbility.IMPORT_ITEMS`, `PartAbility.MAINTENANCE`). Required for multiblock hatches. |

### 3.4 Tooltips & Display
| Method Signature | Description |
|---|---|
| `tooltips(Component... tooltips)` | Adds static hover tooltip lines displayed on the item in inventories. |
| `tooltip(Component tooltip)` | Convenience method for adding a single tooltip line. |
| `paginatedTooltips(List<Component>... pages)` | Adds multi-page shift-scrollable tooltips for complex multiblock documentation. |
| `bottomTooltips(Component... tooltips)` | Adds static tooltips anchored to the bottom of the tooltip box. |
| `tooltipBuilder(BiConsumer<ItemStack, List<Component>>)` | Dynamic programmatic tooltip builder called at runtime. |

### 3.5 Recipe Modifiers & Execution Hooks
| Method Signature | Description |
|---|---|
| `recipeModifier(RecipeModifier... modifiers)` | Attaches recipe modifiers to the machine (overclocking, heat discounts, efficiency). See [Recipe Modifiers Guide](https://github.com/StarT-Dev-Team/GTM-StarT-Fork/blob/develop/wiki/05_recipes_and_overclocking.md#4-recipe-modifiers--composition-architecture). |
| `recipeModifiers(RecipeModifierList list)` | Attaches a pre-composed [`RecipeModifierList`](https://github.com/StarT-Dev-Team/GTM-StarT-Fork/blob/develop/src/main/java/com/gregtechceu/gtceu/api/recipe/modifier/RecipeModifierList.java). |
| `alwaysTryModifyRecipe(boolean always)` | If true, forces the recipe modifier to run even if the base recipe is already valid without modification. |
| `beforeWorking(BiPredicate<IRecipeLogicMachine, GTRecipe>)` | Callback before a recipe starts. Returning false aborts execution. |
| `onWorking(Predicate<IRecipeLogicMachine>)` | Callback executed each tick during recipe execution. Returning false halts progress. |
| `onWaiting(Consumer<IRecipeLogicMachine>)` | Callback executed when machine is idle or starved of inputs/energy. |
| `afterWorking(Consumer<IRecipeLogicMachine>)` | Callback executed immediately when a recipe completes. |

### 3.6 GUI & Appearance
| Method Signature | Description |
|---|---|
| `editableUI(EditableMachineUI ui)` | Binds an in-game customizable UI layout schema. |
| `renderer(Supplier<? extends IRenderer> renderer)` | Assigns custom block and item model renderers (e.g. `WorkableTieredHullMachineRenderer`). |
| `register()` | Finalizes configuration, registers the block, item, block entity, and `MachineDefinition`. |

---

## 4. The Trait Composition System (`MachineTrait`)

Instead of writing monolithic machine classes, functionality is composed using [`MachineTrait`](https://github.com/StarT-Dev-Team/GTM-StarT-Fork/blob/develop/src/main/java/com/gregtechceu/gtceu/api/machine/trait/MachineTrait.java). Traits automatically manage capability provision, persistent storage, and network synchronization.

```mermaid
graph TD
    MetaMachine --> RL[RecipeLogic: Manages Overclocking & Progress]
    MetaMachine --> ItemsIn[NotifiableItemStackHandler: Input Slots]
    MetaMachine --> ItemsOut[NotifiableItemStackHandler: Output Slots]
    MetaMachine --> FluidIn[NotifiableFluidTank: Input Tanks]
    MetaMachine --> Energy[NotifiableEnergyContainer: EU Buffer & Tiers]
    MetaMachine --> Dist[RecipeHandlerGroupDistinctness: Distinct Bus Mode]
```

### 4.1 Core Built-In Traits Reference

| Trait Class | Managed Capabilities | Key Responsibilities |
|---|---|---|
| [`RecipeLogic`](https://github.com/StarT-Dev-Team/GTM-StarT-Fork/blob/develop/src/main/java/com/gregtechceu/gtceu/api/machine/trait/RecipeLogic.java) | — | Searches recipe types, calls recipe modifiers, deducts inputs, handles overclocking speed/duration, outputs products. |
| [`NotifiableItemStackHandler`](https://github.com/StarT-Dev-Team/GTM-StarT-Fork/blob/develop/src/main/java/com/gregtechceu/gtceu/api/machine/trait/NotifiableItemStackHandler.java) | `ForgeCapabilities.ITEM_HANDLER` | Item inventory storage with `IO.IN` / `IO.OUT` filtering. Notifies machines and redstone comparators when contents change. |
| [`NotifiableFluidTank`](https://github.com/StarT-Dev-Team/GTM-StarT-Fork/blob/develop/src/main/java/com/gregtechceu/gtceu/api/machine/trait/NotifiableFluidTank.java) | `ForgeCapabilities.FLUID_HANDLER` | Fluid storage tank with capacity scaling by tier. Supports temperature thresholds and pressure valves. |
| [`NotifiableEnergyContainer`](https://github.com/StarT-Dev-Team/GTM-StarT-Fork/blob/develop/src/main/java/com/gregtechceu/gtceu/api/machine/trait/NotifiableEnergyContainer.java) | [`GTCapability.CAPABILITY_ENERGY_CONTAINER`](https://github.com/StarT-Dev-Team/GTM-StarT-Fork/blob/develop/src/main/java/com/gregtechceu/gtceu/api/capability/forge/GTCapability.java) | EU storage buffer. Enforces voltage tiers ($V$), amperage limits ($A$), and overload checks. |
| [`RecipeHandlerGroupDistinctness`](https://github.com/StarT-Dev-Team/GTM-StarT-Fork/blob/develop/src/main/java/com/gregtechceu/gtceu/api/machine/trait/RecipeHandlerGroupDistinctness.java) | — | Allows multiblock controllers to isolate physical input buses into distinct processing channels. |
| [`FluidTankProxyTrait`](https://github.com/StarT-Dev-Team/GTM-StarT-Fork/blob/develop/src/main/java/com/gregtechceu/gtceu/api/machine/trait/FluidTankProxyTrait.java) | `FLUID_HANDLER` | Proxies fluid access to attached hatches or internal buffers without copying fluid stacks. |
| [`ItemHandlerProxyTrait`](https://github.com/StarT-Dev-Team/GTM-StarT-Fork/blob/develop/src/main/java/com/gregtechceu/gtceu/api/machine/trait/ItemHandlerProxyTrait.java) | `ITEM_HANDLER` | Proxies item access to attached buses. |

---

## 5. Machine Registration Examples (Java & KubeJS)

### 💡 Example 1: Minimal Singleblock Machine Registration (Java)
Registering a single standalone LV processing machine without multi-tier arrays:

```java
public class MyMachines {

    public static final MachineDefinition LV_CRUSHER = GTRegistries.REGISTRATE
        .machine("lv_crusher", holder -> new WorkableTieredMachine(holder, GTValues.LV, MyRecipeTypes.CRUSHER_RECIPES))
        .tier(GTValues.LV)
        .recipeType(MyRecipeTypes.CRUSHER_RECIPES)
        .recipeModifier(GTRecipeModifiers.ELECTRIC_OVERCLOCK.apply(OverclockingLogic.NON_PERFECT_OVERCLOCK))
        .rotationState(RotationState.NON_Y_AXIS)
        .renderer(() -> new WorkableTieredHullMachineRenderer(GTValues.LV, new ResourceLocation("myaddon", "block/machines/crusher")))
        .tooltips(Component.literal("Basic LV Crusher"))
        .register();
}
```

---

### 💡 Example 2: Multi-Tiered Machine Line Registration (Java)
Defining a machine line scaled across voltage tiers (LV through IV) using helper arrays:

```java
public class MyMachines {

    public static final MachineDefinition[] PULVERIZER = registerTieredMachines(
        "pulverizer",
        (holder, tier) -> new WorkableTieredMachine(holder, tier, MyRecipeTypes.PULVERIZER),
        (tier, builder) -> builder
            .recipeType(MyRecipeTypes.PULVERIZER)
            .recipeModifier(GTRecipeModifiers.ELECTRIC_OVERCLOCK.apply(OverclockingLogic.NON_PERFECT_OVERCLOCK))
            .rotationState(RotationState.NON_Y_AXIS)
            .renderer(() -> new WorkableTieredHullMachineRenderer(tier, GTCEu.id("block/machines/pulverizer")))
            .tooltips(Component.translatable("myaddon.machine.pulverizer.tooltip")),
        GTValues.LV, GTValues.MV, GTValues.HV, GTValues.EV, GTValues.IV
    );
}
```

---

### 💡 Example 3: Minimal Custom `MetaMachine` (Traits & Ticking Logic)
A custom machine subclass managing an item input slot, item output slot, and EU energy buffer:

```java
public class SimpleItemChargerMachine extends MetaMachine {

    // Traits automatically handle capability exposure, drops, and NBT serialization
    private final NotifiableItemStackHandler inventory;
    private final NotifiableEnergyContainer energyContainer;

    public SimpleItemChargerMachine(IMachineBlockEntity holder) {
        super(holder);
        // 2 slots: slot 0 = INPUT, slot 1 = OUTPUT
        this.inventory = new NotifiableItemStackHandler(this, 2, IO.BOTH);
        // Energy container: 32,000 EU max buffer, 32V (LV), 1A in, 0A out (consumer)
        this.energyContainer = new NotifiableEnergyContainer(
            this,
            32_000L,
            GTValues.V[GTValues.LV],
            1L,
            0L,
            0L
        );
    }

    @Override
    public void serverTick() {
        super.serverTick();
        // Custom operational tick logic
        if (getOffsetTimer() % 20 == 0) { // Execute once per second
            ItemStack input = inventory.getStackInSlot(0);
            if (!input.isEmpty() && energyContainer.getEnergyStored() >= 100) {
                // Charge or transform item
                energyContainer.removeEnergy(100);
            }
        }
    }
}
```

---

### 💡 Example 4: Scripting Singleblock Machines with KubeJS
Register machines in `startup_scripts/machines.js`:

```js
GTCEuStartupEvents.registry('gtceu:machine', event => {
    // 1. Simple tiered processing machine (LV through HV)
    event.create('crusher', 'simple', GTValues.LV, GTValues.MV, GTValues.HV)
        .recipeType('crusher')
        .workableTieredHullRenderer('gtceu:block/machines/crusher');

    // 2. Simple steam-powered machine (Bronze / Steel)
    event.create('steam_crusher', 'steam')
        .recipeType('crusher');

    // 3. Simple power generator (consumes fuel, emits EU)
    event.create('bio_generator', 'generator', GTValues.LV, GTValues.MV)
        .recipeType('combustion_generator');
});
```

