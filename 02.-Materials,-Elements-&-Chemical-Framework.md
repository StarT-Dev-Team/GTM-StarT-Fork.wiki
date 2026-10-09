# 02. Materials, Elements & Chemical Framework

The GregTech Material System is a decoupled, property-driven framework that governs chemistry, material unification, automated item/block/fluid generation, and recycling.

---

## 1. Architectural Overview & Registration Lifecycle

Materials are dynamic, composable definition objects registered across distinct lifecycle phases to guarantee proper dependency ordering and automated content generation.

```mermaid
flowchart TD
    A[Mod Startup] --> B[MaterialRegistryEvent]
    B -->|Mods create custom MaterialRegistry| C[MaterialEvent - Phase: OPEN]
    C -->|Core GTMaterials initialized| D[MaterialEvent - Phase: REGISTRATION]
    D -->|Addons & KubeJS register Materials| E[MaterialEvent - Phase: CLOSED]
    E --> F[Automated Item / Block / Fluid Generation]
    F --> G[Recipe Auto-Generation: EBF, Macerator, Centrifuge]
```

### 1.1 Material Registry Manager
Material registries are managed by [`IMaterialRegistryManager`](https://github.com/StarT-Dev-Team/GTM-StarT-Fork/blob/develop/src/main/java/com/gregtechceu/gtceu/api/data/chemical/material/IMaterialRegistryManager.java) accessed via `GTCEuAPI.materialManager`. Each mod or addon owns a dedicated [`MaterialRegistry`](https://github.com/StarT-Dev-Team/GTM-StarT-Fork/blob/develop/src/main/java/com/gregtechceu/gtceu/api/data/chemical/material/registry/MaterialRegistry.java) (e.g. `gtceu:material`, `my_addon:material`).

### 1.2 Registration Events
Material registration occurs on Forge's mod bus (`IModBusEvent`):
1. [`MaterialRegistryEvent`](https://github.com/StarT-Dev-Team/GTM-StarT-Fork/blob/develop/src/main/java/com/gregtechceu/gtceu/api/data/chemical/material/event/MaterialRegistryEvent.java): Create your addon's `MaterialRegistry`.
2. [`MaterialEvent`](https://github.com/StarT-Dev-Team/GTM-StarT-Fork/blob/develop/src/main/java/com/gregtechceu/gtceu/api/data/chemical/material/event/MaterialEvent.java): Build and register materials into the registry.

```java
@Mod.EventBusSubscriber(modid = "myaddon", bus = Mod.EventBusSubscriber.Bus.MOD)
public class MyMaterialHandler {

    @SubscribeEvent
    public static void onMaterialRegistry(MaterialRegistryEvent event) {
        GTCEuAPI.materialManager.createRegistry("myaddon");
    }

    @SubscribeEvent
    public static void onMaterialEvent(MaterialEvent event) {
        // Register materials here
    }
}
```

---

## 2. Chemical Elements (`Element`)

Chemical elements represent single atomic species or fundamental isotopes. Defined in [`GTElements`](https://github.com/StarT-Dev-Team/GTM-StarT-Fork/blob/develop/src/main/java/com/gregtechceu/gtceu/common/data/GTElements.java) and registered in [`GTRegistries.ELEMENTS`](https://github.com/StarT-Dev-Team/GTM-StarT-Fork/blob/develop/src/main/java/com/gregtechceu/gtceu/api/registry/GTRegistries.java):

```java
public static final Element VIBRANIUM = GTElements.createAndRegister(
    250,                   // Protons
    350,                   // Neutrons
    -1,                    // Half-life seconds (-1 = stable)
    null,                  // Decay destination element
    "Vibranium",           // Display Name
    "Vb",                  // Chemical Symbol
    false                  // Is isotope
);
```

---

## 3. Comprehensive `Material.Builder` API Reference

A [`Material`](https://github.com/StarT-Dev-Team/GTM-StarT-Fork/blob/develop/src/main/java/com/gregtechceu/gtceu/api/data/chemical/material/Material.java) is created via [`Material.Builder`](https://github.com/StarT-Dev-Team/GTM-StarT-Fork/blob/develop/src/main/java/com/gregtechceu/gtceu/api/data/chemical/material/Material.java#L564). Below is the comprehensive reference for all builder methods:

### 3.1 Identification & Localization
| Method Signature | Description |
|---|---|
| `Builder(ResourceLocation id)` | Constructs a builder with the specified registry key. Translation key defaults to `material.<namespace>.<path>`. |
| `langValue(String name)` | Sets the default US-English localized display name. |
| `formula(String formula)` | Overrides the chemical formula display string with auto-subscripted numbers (e.g. `Fe2O3`). |
| `formula(String formula, boolean format)` | Sets custom chemical formula, with optional subscript number formatting. |
| `element(Element element)` | Associates this material directly with a chemical [`Element`](https://github.com/StarT-Dev-Team/GTM-StarT-Fork/blob/develop/src/main/java/com/gregtechceu/gtceu/api/data/chemical/Element.java). |

### 3.2 Visual Appearance & Icons
| Method Signature | Description |
|---|---|
| `color(int rgb)` | Sets primary RGB hex color (e.g. `0xFF00FF`). Automatically applies to items and fluids. |
| `color(int rgb, boolean hasFluidColor)` | Sets primary RGB hex color, with an option to disable fluid tinting. |
| `secondaryColor(int rgb)` | Sets secondary RGB hex color for dual-tint textures (e.g. gems or ores). |
| `colors(int primary, int secondary)` | Sets both primary and secondary RGB colors in a single call. |
| `colorAverage()` | Calculates the material color dynamically by taking a weighted average of its components. |
| `iconSet(MaterialIconSet iconSet)` | Sets the texture template set: `DULL`, `METALLIC`, `SHINY`, `BRIGHT`, `DIAMOND`, `EMERALD`, `GEM_HORIZONTAL`, `GEM_VERTICAL`, `RUBY`, `OPAL`, `GLASS`, `NETHERSTAR`, `FINE`, `SAND`, `FLINT`, `ROUGH`, `RADIOACTIVE`, `LIGNITE`. |

### 3.3 Physical Forms & Core Properties
| Method Signature | Description |
|---|---|
| `dust()` | Adds [`DustProperty`](https://github.com/StarT-Dev-Team/GTM-StarT-Fork/blob/develop/src/main/java/com/gregtechceu/gtceu/api/data/chemical/material/properties/DustProperty.java) (Harvest level 2, Burn time 0). Enables dust, tiny dust, small dust items. |
| `dust(int harvestLevel)` | Adds `DustProperty` with custom block harvest level (0=Wood, 1=Stone, 2=Iron, 3=Diamond, 4=Netherite). |
| `dust(int harvestLevel, int burnTime)` | Adds `DustProperty` with custom harvest level and furnace fuel burn time in ticks. |
| `ingot()` | Adds [`IngotProperty`](https://github.com/StarT-Dev-Team/GTM-StarT-Fork/blob/develop/src/main/java/com/gregtechceu/gtceu/api/data/chemical/material/properties/IngotProperty.java) and `DustProperty`. Enables ingots, nuggets, plates, and blocks. |
| `ingot(int harvestLevel)` | Adds `IngotProperty` with custom harvest level. |
| `ingot(int harvestLevel, int burnTime)` | Adds `IngotProperty` with custom harvest level and fuel burn time. |
| `gem()` | Adds `GemProperty` and `DustProperty`. Enables gem items (ruby, sapphire, diamond shapes). |
| `gem(int harvestLevel)` | Adds `GemProperty` with custom harvest level. |
| `gem(int harvestLevel, int burnTime)` | Adds `GemProperty` with custom harvest level and fuel burn time. |
| `wood()` / `wood(int level, int burn)` | Marks material as wood. Adds `WoodProperty` and `DustProperty` (burn time defaults to 300 ticks). |
| `polymer()` / `polymer(int level)` | Adds `PolymerProperty`. Marks material as plastic/rubber, altering recycling and processing paths. |
| `burnTime(int ticks)` | Configures furnace fuel burn time in game ticks (e.g. Coal = 1600 ticks). |

### 3.4 Fluids, Gases & Plasmas
| Method Signature | Description |
|---|---|
| `liquid()` | Enqueues standard molten/liquid fluid. Temp defaults to EBF blast temp, or 1200K for dusts, or 293K. |
| `liquid(int temp)` | Enqueues liquid fluid at a specific Kelvin temperature. |
| `liquid(FluidBuilder builder)` | Enqueues liquid fluid with a custom fluid builder (custom textures, density, viscosity, luminance). |
| `gas()` / `gas(int temp)` | Enqueues gas fluid. Automatically enables gas container handling. |
| `gas(FluidBuilder builder)` | Enqueues gas fluid with custom properties. |
| `plasma()` / `plasma(int temp)` | Enqueues high-energy plasma fluid (defaults to 10,000K + blast temp). |
| `plasma(FluidBuilder builder)` | Enqueues plasma fluid with custom properties. |
| `fluid(FluidStorageKey key, FluidBuilder b)` | Generic fluid registration for custom fluid states. |

### 3.5 Metallurgy, Thermal & Electrical Properties
| Method Signature | Description |
|---|---|
| `blastTemp(int kelvin)` | Adds [`BlastProperty`](https://github.com/StarT-Dev-Team/GTM-StarT-Fork/blob/develop/src/main/java/com/gregtechceu/gtceu/api/data/chemical/material/properties/BlastProperty.java). Requires Electric Blast Furnace to smelt. >1750K requires Vacuum Freezer for hot ingots. <1000K allows Primitive Blast Furnace. |
| `blastTemp(int kelvin, GasTier gasTier)` | Adds EBF recipe with a bonus recipe variant utilizing noble gases (Argon, Nitrogen, Helium, Krypton). |
| `blastTemp(int k, GasTier g, int eut)` | Adds EBF recipe with custom EU/t override. |
| `blastTemp(int k, GasTier g, int eut, int duration)` | Adds EBF recipe with custom EU/t and duration overrides. |
| `blast(UnaryOperator<BlastProperty.Builder> b)` | Fluent builder for advanced blast properties. |
| `cableProperties(long V, int A, int loss)` | Adds wire and cable generation. Sets voltage tier $V$, max amperage $A$, and loss per meter. |
| `cableProperties(long V, int A, int loss, boolean isSuperCon)` | When `isSuperCon=true`, cables are omitted and wires have zero cable loss. |
| `cableProperties(long V, int A, int loss, boolean isSuperCon, int critTemp)` | Adds cable properties with custom superconductor critical temperature. |
| `fluidPipeProperties(int maxTemp, int flow, boolean gasProof)` | Adds fluid pipe generation with max temperature, flow rate (mB/t), and gas seal. |
| `fluidPipeProperties(int maxTemp, int flow, boolean gas, boolean acid, boolean cryo, boolean plasma)` | Full fluid pipe configuration with acid proofing, cryogenic proofing, and plasma proofing. |
| `itemPipeProperties(int priority, float stacksPerSec)` | Adds item pipe generation with priority weighting and transfer throughput. |

### 3.6 Tool, Armor & Rotor Stats
| Method Signature | Description |
|---|---|
| `toolStats(ToolProperty toolProp)` | Adds tools (Pickaxe, Axe, Sword, Wrench, Screwdriver, etc.). Configured via [`ToolProperty.Builder.of(damage, speed, durability, harvestLevel)`](https://github.com/StarT-Dev-Team/GTM-StarT-Fork/blob/develop/src/main/java/com/gregtechceu/gtceu/api/data/chemical/material/properties/ToolProperty.java). |
| `armorStats(ArmorProperty armorProp)` | Adds modular armor pieces. Configured via [`ArmorProperty.Builder`](https://github.com/StarT-Dev-Team/GTM-StarT-Fork/blob/develop/src/main/java/com/gregtechceu/gtceu/api/data/chemical/material/properties/ArmorProperty.java). |
| `rotorStats(int power, int eff, float dmg, int dura)` | Generates Large Turbine Rotors with power multiplier, efficiency percentage, and durability. |

### 3.7 Ore Processing & Metallurgy Transformations
| Method Signature | Description |
|---|---|
| `ore()` / `ore(boolean emissive)` | Adds [`OreProperty`](https://github.com/StarT-Dev-Team/GTM-StarT-Fork/blob/develop/src/main/java/com/gregtechceu/gtceu/api/data/chemical/material/properties/OreProperty.java). Enables ore blocks, raw ores, crushed ores, and automated refining recipes. |
| `ore(int oreMult, int byproductMult)` | Adds `OreProperty` with crushed output multiplier and byproduct multiplier. |
| `ore(int oreMult, int byproductMult, boolean emissive)` | Adds `OreProperty` with multipliers and optional glowing emissive overlay. |
| `washedIn(Material liquid)` | Adds Chemical Bath ore washing step using 100L of the specified fluid. |
| `washedIn(Material liquid, int amount)` | Adds Chemical Bath ore washing with custom fluid consumption. |
| `separatedInto(Material... byproducts)` | Adds Electromagnetic Separator outputs to this material's purified dust. |
| `addOreByproducts(Material... byproducts)` | Specifies secondary byproduct materials produced during macerating, centrifuging, and washing. |
| `oreSmeltInto(Material target)` | Sets direct furnace smelting result for ore blocks (e.g. Iron Ore -> Iron Ingot). |
| `polarizesInto(Material target)` | Adds Polarizer recipes converting this metal into a magnetic counterpart. |
| `arcSmeltInto(Material target)` | Sets the output produced when this material is processed in an Arc Furnace. |
| `macerateInto(Material target)` | Sets the material produced when this item is macerated (e.g. Magnetic Iron Ingot -> Iron Dust). |
| `ingotSmeltInto(Material target)` | Sets furnace smelting result for ingots. |

### 3.8 Hazards & Medical Conditions
| Method Signature | Description |
|---|---|
| `radioactiveHazard(float multiplier)` | Sets carcinogenic radiation hazard. Multiplier scales progression speed. |
| `hazard(HazardTrigger trigger, MedicalCondition cond)` | Sets environmental hazard condition (e.g. Toxic gas, Chemical burn). |
| `hazard(HazardTrigger trigger, MedicalCondition cond, float mult, boolean applyToDerivatives)` | Full hazard definition with derivative propagation control. |
| `removeHazard()` | Clears any inherited hazards from component materials. |

### 3.9 Chemical Composition & Flags
| Method Signature | Description |
|---|---|
| `components(Object... pairs)` | Defines chemical composition as pairs of `(Material, Long)` or `(String, Long)`. Used for formula generation and decomposition recipes. |
| `componentStacks(MaterialStack... stacks)` | Defines composition using typed [`MaterialStack`](https://github.com/StarT-Dev-Team/GTM-StarT-Fork/blob/develop/src/main/java/com/gregtechceu/gtceu/api/data/chemical/material/stack/MaterialStack.java) objects. |
| `flags(MaterialFlag... flags)` | Adds generation and behavior flags. Dependent flags are automatically inferred and applied. |
| `appendFlags(Collection<MaterialFlag> c, MaterialFlag... f)` | Adds collections of flags for presets. |
| `ignoredTagPrefixes(TagPrefix... prefixes)` | Explicitly skips generating specific item forms (e.g. ignore plate generation). |
| `customTags(TagKey<Item> tag)` | Binds an additional Forge/Minecraft item tag to all generated items of this material. |
| `buildAndRegister()` | Finalizes the material, registers it into the active registry, and returns the [`Material`](https://github.com/StarT-Dev-Team/GTM-StarT-Fork/blob/develop/src/main/java/com/gregtechceu/gtceu/api/data/chemical/material/Material.java) instance. |

---

## 4. Material Flags Reference ([`MaterialFlags`](https://github.com/StarT-Dev-Team/GTM-StarT-Fork/blob/develop/src/main/java/com/gregtechceu/gtceu/api/data/chemical/material/info/MaterialFlags.java))

| Material Flag | Dependent Requirements | Generated Forms & Behaviors |
|---|---|---|
| `GENERATE_PLATE` | Ingot or Gem | Generates plate item and metal bender/hammer recipes |
| `GENERATE_DENSE_PLATE` | `GENERATE_PLATE` | Generates 9x dense plate item |
| `GENERATE_DOUBLE_PLATE` | `GENERATE_PLATE` | Generates 2x double plate item |
| `GENERATE_ROD` | Ingot, Gem, or Wood | Generates standard rod / stick item |
| `GENERATE_LONG_ROD` | `GENERATE_ROD` | Generates long rod item and lathe recipes |
| `GENERATE_BOLT_SCREW` | `GENERATE_ROD` | Generates bolts, screws, and cutter recipes |
| `GENERATE_RING` | `GENERATE_ROD` | Generates rings for pipes, motors, and coils |
| `GENERATE_GEAR` | `GENERATE_PLATE`, `GENERATE_ROD` | Generates large gear item |
| `GENERATE_SMALL_GEAR` | `GENERATE_PLATE` | Generates small gear item |
| `GENERATE_ROTOR` | `GENERATE_PLATE`, `GENERATE_RING` | Generates turbine rotor and fan blades |
| `GENERATE_FRAME` | Ingot or Wood | Generates structural frame box blocks |
| `GENERATE_SPRING` | `GENERATE_LONG_ROD` | Generates large springs |
| `GENERATE_SPRING_SMALL` | `GENERATE_ROD` | Generates small springs |
| `GENERATE_FOIL` | `GENERATE_PLATE` | Generates ultra-thin foil items |
| `GENERATE_FINE_WIRE` | Ingot or Wire | Generates 0.125A fine wire items for circuits |
| `DECOMPOSITION_BY_CENTRIFUGING` | Has Components | Adds Centrifuge decomposition recipes |
| `DECOMPOSITION_BY_ELECTROLYZING`| Has Components | Adds Electrolyzer decomposition recipes |
| `DISABLE_DECOMPOSITION` | — | Disables all automated chemical decomposition |
| `NO_SMELTING` | Ingot | Disables vanilla furnace smelting into ingots |
| `MORTAR_GRINDABLE` | Dust | Allows grinding chunks/ingots into dust with mortar |

---

## 5. TagPrefixes & `ChemicalHelper`

[`ChemicalHelper`](https://github.com/StarT-Dev-Team/GTM-StarT-Fork/blob/develop/src/main/java/com/gregtechceu/gtceu/api/data/chemical/ChemicalHelper.java) is the primary gateway for querying materials and unified stacks:

```java
// Resolve an ItemStack by prefix and material
ItemStack plateStack = ChemicalHelper.get(TagPrefix.plate, GTMaterials.Steel);
ItemStack fourIngots = ChemicalHelper.get(TagPrefix.ingot, GTMaterials.Aluminium, 4);

// Resolve fluid amounts (144 mB = 1 Ingot)
FluidStack moltenCopper = ChemicalHelper.getFluid(GTMaterials.Copper, GTValues.L);

// Inspect unknown items
MaterialStack materialStack = ChemicalHelper.getMaterial(someItemStack);
TagPrefix prefix = ChemicalHelper.getPrefix(someItemStack);
```

---

## 6. Basic Beginner Material Examples (Java)

Below are simple, common material patterns developers frequently implement:

### 💡 Example 1: Minimal Dust Material (4 Lines)
A simple chemical powder that generates standard dust, small dust, and tiny dust items:

```java
public static Material HaliteSalt;

HaliteSalt = new Material.Builder(new ResourceLocation("myaddon", "halite_salt"))
    .dust()                                     // Enables dust, small dust, tiny dust
    .color(0xF2F2F2)                            // Hex tint color
    .iconSet(MaterialIconSet.FINE)              // Soft powder texture
    .components(GTMaterials.Sodium, 1, GTMaterials.Chlorine, 1) // Auto-generates formula: NaCl
    .buildAndRegister();
```

---

### 💡 Example 2: Standard Metal Ingot with Plates & Rods
A metal that generates ingots, nuggets, blocks, molten fluid, and common mechanical parts:

```java
public static Material RoseGold;

RoseGold = new Material.Builder(new ResourceLocation("myaddon", "rose_gold"))
    .ingot(2)                                   // Mining harvest level 2 (Iron level)
    .liquid(new FluidBuilder().temperature(1337)) // Molten fluid state at 1337 Kelvin
    .color(0xFFA07A)                            // Rose gold tint
    .iconSet(MaterialIconSet.SHINY)
    .flags(
        MaterialFlags.GENERATE_PLATE,
        MaterialFlags.GENERATE_ROD,
        MaterialFlags.GENERATE_BOLT_SCREW
    )
    .components(GTMaterials.Gold, 3, GTMaterials.Copper, 1) // 75% Gold, 25% Copper
    .buildAndRegister();
```

---

### 💡 Example 3: Simple Fluid (Liquid / Gas Only)
A pure fluid with no solid items or ore blocks:

```java
public static Material MineralWater;

MineralWater = new Material.Builder(new ResourceLocation("myaddon", "mineral_water"))
    .liquid(new FluidBuilder().temperature(290)) // Ambient room temperature (290K)
    .color(0x33A1DE)                            // Clear blue fluid tint
    .buildAndRegister();
```

---

### 💡 Example 4: EBF Smelted High-Tier Alloy
A furnace alloy that requires an Electric Blast Furnace with minimum coil heat:

```java
public static Material NichromeAlloy;

NichromeAlloy = new Material.Builder(new ResourceLocation("myaddon", "nichrome_alloy"))
    .ingot(3)                                   // Diamond harvest level
    .liquid(new FluidBuilder().temperature(2400))
    .color(0x4A6B82)
    .iconSet(MaterialIconSet.METALLIC)
    .flags(
        MaterialFlags.GENERATE_PLATE,
        MaterialFlags.GENERATE_ROD,
        MaterialFlags.GENERATE_GEAR
    )
    .components(GTMaterials.Nickel, 4, GTMaterials.Chromium, 1)
    // Requires >= 1700K coil heat, runs at MV voltage (120 EU/t) for 40 seconds (800 ticks)
    .blastTemp(1700, BlastProperty.GasTier.LOW, GTValues.VA[GTValues.MV], 800)
    .buildAndRegister();
```

---

## 7. Advanced Multi-Property Material Example (Java)

A complete end-game material combining tools, superconducting cables, extreme heat, and radiation:

```java
public class MyMaterials {

    public static Material Vibranium;

    public static void register() {
        Vibranium = new Material.Builder(new ResourceLocation("myaddon", "vibranium"))
            .ingot(4)                                              // Netherite mining level
            .liquid(new FluidBuilder().temperature(4500))          // Molten state at 4500K
            .color(0x7A1FA2)                                       // Purple hex color
            .secondaryColor(0xBA68C8)
            .iconSet(MaterialIconSet.SHINY)
            .flags(
                MaterialFlags.GENERATE_PLATE,
                MaterialFlags.GENERATE_ROD,
                MaterialFlags.GENERATE_GEAR,
                MaterialFlags.GENERATE_FRAME
            )
            .components(
                GTMaterials.Titanium, 3,
                GTMaterials.Neutronium, 1
            )
            .blastTemp(5400, BlastProperty.GasTier.HIGHEST, GTValues.VA[GTValues.IV], 2400)
            .toolStats(ToolProperty.Builder.of(16.0F, 12.0F, 4096, 5)
                .enchantability(22)
                .build())
            .cableProperties(GTValues.V[GTValues.UHV], 4, 0, true) // Superconductor
            .buildAndRegister();
    }
}
```

---

## 8. Scripting with KubeJS

Materials can be created dynamically via startup scripts (`startup_scripts/materials.js`):

```js
GTCEuStartupEvents.registry('gtceu:material', event => {
    // 1. Basic Dust
    event.create('potassium_nitrate')
        .dust()
        .color(0xEAEAEA)
        .components('1x potassium', '1x nitrogen', '3x oxygen');

    // 2. Simple Ingot with Plates & Rods
    event.create('brass_alloy')
        .ingot()
        .color(0xE1C16E)
        .flags(GTMaterialFlags.GENERATE_PLATE, GTMaterialFlags.GENERATE_ROD)
        .components('3x copper', '1x zinc');

    // 3. Simple Liquid
    event.create('purified_coolant')
        .liquid(new FluidBuilder().temperature(275))
        .color(0x22DDEE);

    // 4. Advanced High-Tier Alloy with Blast Temp & Cables
    event.create('mystic_alloy')
        .ingot(3)
        .liquid(new FluidBuilder().temperature(2200))
        .color(0x5533AA)
        .iconSet(GTMaterialIconSet.METALLIC)
        .flags(GTMaterialFlags.GENERATE_PLATE, GTMaterialFlags.GENERATE_ROD, GTMaterialFlags.GENERATE_GEAR)
        .blastTemp(1800, 'low', 120, 600)
        .cableProperties(GTValues.V[GTValues.HV], 2, 1)
        .components('2x iron', '1x ender_pearl');
});
```
