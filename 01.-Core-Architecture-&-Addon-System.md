
# 01. Core Architecture & Addon System

The GregTech CEu: Modern (StarT Fork) architecture is designed around modularity, strict lifecycle phases, unified registration, and dynamic addon discovery.

---

## 1. Top-Level Entrypoints & Constants

### 1.1 `GTCEuAPI`
The [`GTCEuAPI`](https://github.com/StarT-Dev-Team/GTM-StarT-Fork/blob/develop/src/main/java/com/gregtechceu/gtceu/api/GTCEuAPI.java) class provides the static global anchor for GregTech systems:

- `GTCEuAPI.instance`: The singleton mod instance of [`GTCEu`](https://github.com/StarT-Dev-Team/GTM-StarT-Fork/blob/develop/src/main/java/com/gregtechceu/gtceu/GTCEu.java).
- `GTCEuAPI.materialManager`: The global [`IMaterialRegistryManager`](https://github.com/StarT-Dev-Team/GTM-StarT-Fork/blob/develop/src/main/java/com/gregtechceu/gtceu/api/data/chemical/material/IMaterialRegistryManager.java), initialized during the mod construction stage.
- `GTCEuAPI.isHighTier()`: Returns whether UHV+ (tier 9 to 14) content is enabled. It is enabled if configured in `ConfigHolder.INSTANCE.machines.highTierContent`, if any active addon declares `requiresHighTier() == true`, or if running in a development environment (`GTCEu.isDev()`).
- Global block registries: `HEATING_COILS`, `CLEANROOM_FILTERS`, and `PSS_BATTERIES`.

### 1.2 `GTValues`
The [`GTValues`](https://github.com/StarT-Dev-Team/GTM-StarT-Fork/blob/develop/src/main/java/com/gregtechceu/gtceu/api/GTValues.java) class defines core constants used across materials, machines, recipes, and rendering:

```java
// Tiers (0 to 14)
public static final int ULV = 0, LV = 1, MV = 2, HV = 3, EV = 4, IV = 5,
                        LuV = 6, ZPM = 7, UV = 8, UHV = 9, UEV = 10,
                        UIV = 11, UXV = 12, OpV = 13, MAX = 14;

// Voltage nominal values
public static final long[] V = new long[] {
    8L, 32L, 128L, 512L, 2048L, 8192L, 32768L, 131072L, 524288L,
    2097152L, 8388608L, 33554432L, 134217728L, 536870912L, 2147483648L
};

// Cable Loss Adjusted (VA)
public static final long[] VA = new long[] {
    7L, 30L, 120L, 480L, 1920L, 7680L, 30720L, 122880L, 491520L,
    1966080L, 7864320L, 31457280L, 125829120L, 503316480L, 2013265920L
};

// Tier abbreviations
public static final String[] VN = new String[] {
    "ULV", "LV", "MV", "HV", "EV", "IV", "LuV", "ZPM", "UV", "UHV", "UEV", "UIV", "UXV", "OpV", "MAX"
};

// Standard material and fluid calculation units
public static final long M = 3628800L; // 1 Material Unit (divisible by 1..10, 12, 16)
public static final int L = 144;       // 1 Ingot / Gem fluid volume in mB
```

---

## 2. The Addon System (`IGTAddon`)

Addons are external mods that register new materials, machines, recipes, covers, or worldgen into GregTech without needing to fork or modify the core codebase.

### 2.1 Addon Discovery Lifecycle
GregTech automatically scans mods at launch via [`AddonFinder`](https://github.com/StarT-Dev-Team/GTM-StarT-Fork/blob/develop/src/main/java/com/gregtechceu/gtceu/api/addon/AddonFinder.java). Addons are detected via ASM metadata scanning for the [`@GTAddon`](https://github.com/StarT-Dev-Team/GTM-StarT-Fork/blob/develop/src/main/java/com/gregtechceu/gtceu/api/addon/GTAddon.java) annotation.

```mermaid
sequenceDiagram
    autonumber
    participant Forge as Forge Mod Loading
    participant Finder as AddonFinder
    participant Addon as @GTAddon (IGTAddon)
    participant GT as GTCEu Core
    
    Forge->>Finder: Scan ModFileScanData for @GTAddon
    Finder->>Addon: Instantiate zero-arg constructor
    GT->>Addon: registerTagPrefixes()
    GT->>Addon: registerElements()
    Forge->>Addon: MaterialRegistryEvent & MaterialEvent
    GT->>Addon: registerCovers(), registerSounds(), etc.
    GT->>Addon: initializeAddon()
    GT->>Addon: addRecipes()
```

### 2.2 Implementing `IGTAddon`
To create an addon, implement [`IGTAddon`](https://github.com/StarT-Dev-Team/GTM-StarT-Fork/blob/develop/src/main/java/com/gregtechceu/gtceu/api/addon/IGTAddon.java) and annotate the class with [`@GTAddon`](https://github.com/StarT-Dev-Team/GTM-StarT-Fork/blob/develop/src/main/java/com/gregtechceu/gtceu/api/addon/GTAddon.java):

```java
package com.example.myaddon;

import com.gregtechceu.gtceu.api.addon.GTAddon;
import com.gregtechceu.gtceu.api.addon.IGTAddon;
import com.gregtechceu.gtceu.api.registry.registrate.GTRegistrate;
import net.minecraft.data.recipes.FinishedRecipe;
import net.minecraft.resources.ResourceLocation;

import java.util.function.Consumer;

@GTAddon
public class MyGTAddon implements IGTAddon {

    public static final String MOD_ID = "myaddon";
    private final GTRegistrate registrate = GTRegistrate.create(MOD_ID);

    @Override
    public GTRegistrate getRegistrate() {
        return this.registrate;
    }

    @Override
    public void initializeAddon() {
        // Runs after GTCEu has initialized its core content
        this.registrate.registerRegistrate();
    }

    @Override
    public String addonModId() {
        return MOD_ID;
    }

    @Override
    public void registerTagPrefixes() {
        // Initialize custom TagPrefixes here
    }

    @Override
    public void registerElements() {
        // Initialize custom chemical elements here
    }

    @Override
    public void registerSounds() {
        // Initialize custom sounds here
    }

    @Override
    public void registerCovers() {
        // Register custom CoverDefinitions here
    }

    @Override
    public void addRecipes(Consumer<FinishedRecipe> provider) {
        // Register data-generated recipes
    }

    @Override
    public boolean requiresHighTier() {
        return false; // Set to true if this addon requires UHV+ tiers
    }
}
```

---

## 3. Registries Architecture (`GTRegistries`)

GregTech provides both custom internal registries and wrappers for Forge deferred registries in [`GTRegistries`](https://github.com/StarT-Dev-Team/GTM-StarT-Fork/blob/develop/src/main/java/com/gregtechceu/gtceu/api/registry/GTRegistries.java):

| Registry Constant | Key Type | Stored Class | Usage Description |
|---|---|---|---|
| `ELEMENTS` | `String` | [`Element`](https://github.com/StarT-Dev-Team/GTM-StarT-Fork/blob/develop/src/main/java/com/gregtechceu/gtceu/api/data/chemical/Element.java) | Periodic table and fictional chemical elements |
| `MACHINES` | `ResourceLocation` | [`MachineDefinition`](https://github.com/StarT-Dev-Team/GTM-StarT-Fork/blob/develop/src/main/java/com/gregtechceu/gtceu/api/machine/MachineDefinition.java) | All singleblock, multiblock, and hatch definitions |
| `RECIPE_TYPES` | `ResourceLocation` | [`GTRecipeType`](https://github.com/StarT-Dev-Team/GTM-StarT-Fork/blob/develop/src/main/java/com/gregtechceu/gtceu/api/recipe/GTRecipeType.java) | Machine recipe categories (EBF, Assembler, etc.) |
| `RECIPE_CATEGORIES` | `ResourceLocation` | [`GTRecipeCategory`](https://github.com/StarT-Dev-Team/GTM-StarT-Fork/blob/develop/src/main/java/com/gregtechceu/gtceu/api/recipe/category/GTRecipeCategory.java) | Grouping for recipe viewers (EMI/JEI/REI) |
| `COVERS` | `ResourceLocation` | [`CoverDefinition`](https://github.com/StarT-Dev-Team/GTM-StarT-Fork/blob/develop/src/main/java/com/gregtechceu/gtceu/api/cover/CoverDefinition.java) | Side-attached attachments |
| `RECIPE_CAPABILITIES` | `String` | [`RecipeCapability<?>`](https://github.com/StarT-Dev-Team/GTM-StarT-Fork/blob/develop/src/main/java/com/gregtechceu/gtceu/api/capability/recipe/RecipeCapability.java) | Input/output types (Item, Fluid, EU, CWU) |
| `RECIPE_CONDITIONS` | `String` | [`RecipeConditionType<?>`](https://github.com/StarT-Dev-Team/GTM-StarT-Fork/blob/develop/src/main/java/com/gregtechceu/gtceu/api/recipe/condition/RecipeConditionType.java) | Execution constraints (Cleanroom, Coil Heat, Biome) |
| `CHANCE_LOGICS` | `String` | [`ChanceLogic`](https://github.com/StarT-Dev-Team/GTM-StarT-Fork/blob/develop/src/main/java/com/gregtechceu/gtceu/api/recipe/chance/logic/ChanceLogic.java) | Output chance calculations (Overclock boost, Fixed) |
| `SOUNDS` | `ResourceLocation` | [`SoundEntry`](https://github.com/StarT-Dev-Team/GTM-StarT-Fork/blob/develop/src/main/java/com/gregtechceu/gtceu/api/sound/SoundEntry.java) | Machine sound loops and one-shots |
| `ORE_VEINS` | `ResourceLocation` | [`GTOreDefinition`](https://github.com/StarT-Dev-Team/GTM-StarT-Fork/blob/develop/src/main/java/com/gregtechceu/gtceu/api/data/worldgen/GTOreDefinition.java) | Worldgen ore veins |
| `BEDROCK_FLUID_DEFINITIONS`| `ResourceLocation` | [`BedrockFluidDefinition`](https://github.com/StarT-Dev-Team/GTM-StarT-Fork/blob/develop/src/main/java/com/gregtechceu/gtceu/api/data/worldgen/bedrockfluid/BedrockFluidDefinition.java) | Infinite drilling fluid reservoirs |
| `BEDROCK_ORE_DEFINITIONS`  | `ResourceLocation` | [`BedrockOreDefinition`](https://github.com/StarT-Dev-Team/GTM-StarT-Fork/blob/develop/src/main/java/com/gregtechceu/gtceu/api/data/worldgen/bedrockore/BedrockOreDefinition.java)   | Bedrock ore miner reservoirs |

### 3.1 Listening to Custom Registration Events
To register objects into `GTRegistries`, hook into [`GTCEuAPI.RegisterEvent`](https://github.com/StarT-Dev-Team/GTM-StarT-Fork/blob/develop/src/main/java/com/gregtechceu/gtceu/api/GTCEuAPI.java#L57-L83) on the Forge mod event bus:

```java
@Mod.EventBusSubscriber(modid = "myaddon", bus = Mod.EventBusSubscriber.Bus.MOD)
public class MyRegistryEvents {

    @SubscribeEvent
    public static void registerRecipeTypes(GTCEuAPI.RegisterEvent.RL<GTRecipeType> event) {
        event.register(new ResourceLocation("myaddon", "super_collider"), MY_RECIPE_TYPE);
    }
}
```

---

## 4. Fluent Registrate Integration (`GTRegistrate`)

GregTech utilizes **Registrate** via [`GTRegistrate`](https://github.com/StarT-Dev-Team/GTM-StarT-Fork/blob/develop/src/main/java/com/gregtechceu/gtceu/api/registry/registrate/GTRegistrate.java) to streamline block, item, fluid, and block entity registration with automatic data generation (models, blockstates, tags, localization, loot tables).

```java
GTRegistrate registrate = GTRegistrate.create("myaddon");

// Registering a block with auto-generated cube-all model, tags, and block entity
public static final BlockEntry<Block> MY_CASING = registrate
    .block("my_special_casing", Block::new)
    .initialProperties(Material.STONE)
    .properties(p -> p.strength(5.0f, 6.0f).sound(SoundType.METAL))
    .tag(BlockTags.MINEABLE_WITH_PICKAXE)
    .simpleItem()
    .register();
```
