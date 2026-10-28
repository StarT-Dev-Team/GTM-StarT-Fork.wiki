# GregTech CEu: Modern (StarT Fork) — Developer Wiki & API Portal

Welcome to the **Developer Wiki** for **GregTech CEu: Modern (StarT Fork)**. This documentation hub serves as the definitive technical reference for developers creating addons, contributing to the core mod, or extending game systems via KubeJS.

**Warning:** This wiki was made by crawling the codebase with AI agents. Take the things written here with a grain of salt, but things are fact checked. Some part will be rewritten by humans. 

---

## Wiki Architecture & Topic Directory

This wiki is organized into dedicated architectural guides, subsystem references, and practical developer cookbooks. Every document includes architectural diagrams, API contracts, clickable code references, and step-by-step guides on how to add or modify features.

```mermaid
flowchart TD
    Core[01. Core Architecture & Addons] --> Mat[02. Materials & Chemistry]
    Core --> Mach[03. Machine System & Traits]
    Core --> Pipes[07. Pipe Networks & Transfer]
    
    Mat --> Rec[05. Recipes & Overclocking]
    Mat --> Items[09. Items, Tools & Armor]
    Mat --> Blocks[10. Blocks & Worldgen]
    
    Mach --> Multi[04. Multiblocks & Patterns]
    Mach --> Rec
    Mach --> Covers[06. Covers & Filters]
    Mach --> GUI[08. GUI & Data Sync]
    Mach --> Caps[11. Capabilities & Integrations]

    Multi --> Rec
    Pipes --> Covers
```

### Core Subsystem Guides

| Section | Article | Focus & Key APIs |
|---|---|---|
| **01** | [Core Architecture & Addon System](https://github.com/StarT-Dev-Team/GTM-StarT-Fork/wiki/01.-Core-Architecture-&-Addon-System) | [`GTCEuAPI`](https://github.com/StarT-Dev-Team/GTM-StarT-Fork/blob/develop/src/main/java/com/gregtechceu/gtceu/api/GTCEuAPI.java), [`GTValues`](https://github.com/StarT-Dev-Team/GTM-StarT-Fork/blob/develop/src/main/java/com/gregtechceu/gtceu/api/GTValues.java), [`IGTAddon`](https://github.com/StarT-Dev-Team/GTM-StarT-Fork/blob/develop/src/main/java/com/gregtechceu/gtceu/api/addon/IGTAddon.java), [`GTRegistries`](https://github.com/StarT-Dev-Team/GTM-StarT-Fork/blob/develop/src/main/java/com/gregtechceu/gtceu/api/registry/GTRegistries.java), [`GTRegistrate`](https://github.com/StarT-Dev-Team/GTM-StarT-Fork/blob/develop/src/main/java/com/gregtechceu/gtceu/api/registry/registrate/GTRegistrate.java) |
| **02** | [Materials, Elements & Chemical Framework](https://github.com/StarT-Dev-Team/GTM-StarT-Fork/wiki/02.-Materials,-Elements-&-Chemical-Framework) | [`Material`](https://github.com/StarT-Dev-Team/GTM-StarT-Fork/blob/develop/src/main/java/com/gregtechceu/gtceu/api/data/chemical/material/Material.java), [`PropertyKey`](https://github.com/StarT-Dev-Team/GTM-StarT-Fork/blob/develop/src/main/java/com/gregtechceu/gtceu/api/data/chemical/material/properties/PropertyKey.java), [`ChemicalHelper`](https://github.com/StarT-Dev-Team/GTM-StarT-Fork/blob/develop/src/main/java/com/gregtechceu/gtceu/api/data/chemical/ChemicalHelper.java), [`TagPrefix`](https://github.com/StarT-Dev-Team/GTM-StarT-Fork/blob/develop/src/main/java/com/gregtechceu/gtceu/api/data/chemical/material/stack/TagPrefix.java) |
| **03** | [Machines Architecture & Traits System](https://github.com/StarT-Dev-Team/GTM-StarT-Fork/wiki/03.-Machine-Architecture-&-Traits-System) | [`MetaMachine`](https://github.com/StarT-Dev-Team/GTM-StarT-Fork/blob/develop/src/main/java/com/gregtechceu/gtceu/api/machine/MetaMachine.java), [`MachineDefinition`](https://github.com/StarT-Dev-Team/GTM-StarT-Fork/blob/develop/src/main/java/com/gregtechceu/gtceu/api/machine/MachineDefinition.java), [`MachineTrait`](https://github.com/StarT-Dev-Team/GTM-StarT-Fork/blob/develop/src/main/java/com/gregtechceu/gtceu/api/machine/trait/MachineTrait.java), [`RecipeLogic`](https://github.com/StarT-Dev-Team/GTM-StarT-Fork/blob/develop/src/main/java/com/gregtechceu/gtceu/api/machine/trait/RecipeLogic.java) |
| **04** | [Multiblocks & Structure Pattern Engine](https://github.com/StarT-Dev-Team/GTM-StarT-Fork/wiki/04.-Multiblocks-&-Structure-Pattern-Engine) | [`MultiblockControllerMachine`](https://github.com/StarT-Dev-Team/GTM-StarT-Fork/blob/develop/src/main/java/com/gregtechceu/gtceu/api/machine/multiblock/MultiblockControllerMachine.java), [`FactoryBlockPattern`](https://github.com/StarT-Dev-Team/GTM-StarT-Fork/blob/develop/src/main/java/com/gregtechceu/gtceu/api/pattern/FactoryBlockPattern.java), [`Predicates`](https://github.com/StarT-Dev-Team/GTM-StarT-Fork/blob/develop/src/main/java/com/gregtechceu/gtceu/api/pattern/Predicates.java), [`PartAbility`](https://github.com/StarT-Dev-Team/GTM-StarT-Fork/blob/develop/src/main/java/com/gregtechceu/gtceu/api/machine/multiblock/PartAbility.java) |
| **05** | [Recipe Engine, Overclocking & Distinct Buses](https://github.com/StarT-Dev-Team/GTM-StarT-Fork/wiki/05.-Recipe-Engine,-Overclocking-&-Distinct-Buses) | [`GTRecipeType`](https://github.com/StarT-Dev-Team/GTM-StarT-Fork/blob/develop/src/main/java/com/gregtechceu/gtceu/api/recipe/GTRecipeType.java), [`RecipeModifier`](https://github.com/StarT-Dev-Team/GTM-StarT-Fork/blob/develop/src/main/java/com/gregtechceu/gtceu/api/recipe/modifier/RecipeModifier.java), [`ModifierFunction`](https://github.com/StarT-Dev-Team/GTM-StarT-Fork/blob/develop/src/main/java/com/gregtechceu/gtceu/api/recipe/modifier/ModifierFunction.java), [`OverclockingLogic`](https://github.com/StarT-Dev-Team/GTM-StarT-Fork/blob/develop/src/main/java/com/gregtechceu/gtceu/api/recipe/OverclockingLogic.java) |
| **06** | [Covers & Filter Subsystems](https://github.com/StarT-Dev-Team/GTM-StarT-Fork/wiki/06.-Covers-&-Filter-Subsystems) | [`CoverBehavior`](https://github.com/StarT-Dev-Team/GTM-StarT-Fork/blob/develop/src/main/java/com/gregtechceu/gtceu/api/cover/CoverBehavior.java), [`CoverDefinition`](https://github.com/StarT-Dev-Team/GTM-StarT-Fork/blob/develop/src/main/java/com/gregtechceu/gtceu/api/cover/CoverDefinition.java), [`ICoverable`](https://github.com/StarT-Dev-Team/GTM-StarT-Fork/blob/develop/src/main/java/com/gregtechceu/gtceu/api/capability/ICoverable.java), [`ItemFilter`](https://github.com/StarT-Dev-Team/GTM-StarT-Fork/blob/develop/src/main/java/com/gregtechceu/gtceu/api/cover/filter/ItemFilter.java) |
| **07** | [Pipe Networks, Routing & Resource Transfer](https://github.com/StarT-Dev-Team/GTM-StarT-Fork/wiki/07.-Pipe-Networks,-Routing-&-Resource-Transfer) | [`PipeNet`](https://github.com/StarT-Dev-Team/GTM-StarT-Fork/blob/develop/src/main/java/com/gregtechceu/gtceu/api/pipenet/PipeNet.java), [`LevelPipeNet`](https://github.com/StarT-Dev-Team/GTM-StarT-Fork/blob/develop/src/main/java/com/gregtechceu/gtceu/api/pipenet/LevelPipeNet.java), [`PipeNetWalker`](https://github.com/StarT-Dev-Team/GTM-StarT-Fork/blob/develop/src/main/java/com/gregtechceu/gtceu/api/pipenet/PipeNetWalker.java), Cables, Fluid/Item Pipes, Ducts |
| **08** | [GUI Framework & Network Synchronization](https://github.com/StarT-Dev-Team/GTM-StarT-Fork/wiki/08.-GUI-Framework-&-Network-Synchronization) | Low Drag Library (`ModularUI`), [`GuiTextures`](https://github.com/StarT-Dev-Team/GTM-StarT-Fork/blob/develop/src/main/java/com/gregtechceu/gtceu/api/gui/GuiTextures.java), `@Persisted`, `@DescSynced` |
| **09** | [Items, Tools & Armor APIs](https://github.com/StarT-Dev-Team/GTM-StarT-Fork/wiki/09.-Items,-Tools-&-Armor-APIs) | [`ComponentItem`](https://github.com/StarT-Dev-Team/GTM-StarT-Fork/blob/develop/src/main/java/com/gregtechceu/gtceu/api/item/ComponentItem.java), [`IGTTool`](https://github.com/StarT-Dev-Team/GTM-StarT-Fork/blob/develop/src/main/java/com/gregtechceu/gtceu/api/item/IGTTool.java), [`ToolItem`](https://github.com/StarT-Dev-Team/GTM-StarT-Fork/blob/develop/src/main/java/com/gregtechceu/gtceu/api/item/tool/ToolItem.java), Electric Armor, Hazards |
| **10** | [Blocks, BlockEntities & Worldgen API](https://github.com/StarT-Dev-Team/GTM-StarT-Fork/wiki/10.-Blocks,-BlockEntities-&-Worldgen-API) | [`MaterialBlock`](https://github.com/StarT-Dev-Team/GTM-StarT-Fork/blob/develop/src/main/java/com/gregtechceu/gtceu/api/block/MaterialBlock.java), [`ActiveBlock`](https://github.com/StarT-Dev-Team/GTM-StarT-Fork/blob/develop/src/main/java/com/gregtechceu/gtceu/api/block/ActiveBlock.java), [`MetaMachineBlockEntity`](https://github.com/StarT-Dev-Team/GTM-StarT-Fork/blob/develop/src/main/java/com/gregtechceu/gtceu/api/blockentity/MetaMachineBlockEntity.java), Ore Veins |
| **11** | [Capabilities & Cross-Mod Integrations](https://github.com/StarT-Dev-Team/GTM-StarT-Fork/wiki/11.-Capabilities-&-Cross%E2%80%90Mod-Integrations) | [`GTCapability`](https://github.com/StarT-Dev-Team/GTM-StarT-Fork/blob/develop/src/main/java/com/gregtechceu/gtceu/api/capability/forge/GTCapability.java), [`IEnergyContainer`](https://github.com/StarT-Dev-Team/GTM-StarT-Fork/blob/develop/src/main/java/com/gregtechceu/gtceu/api/capability/IEnergyContainer.java), KubeJS, AE2, Create, EMI / JEI / REI |
| **12** | [Developer Cookbook & How-To Recipes](https://github.com/StarT-Dev-Team/GTM-StarT-Fork/blob/develop/wiki/12_developer_cookbook.md) | Practical end-to-end recipes: Adding a machine, material, multiblock, cover, or custom recipe type from scratch |

---

## Quick Reference: Key Conventions

### 1. Voltage Tiers ([`GTValues`](https://github.com/StarT-Dev-Team/GTM-StarT-Fork/blob/develop/src/main/java/com/gregtechceu/gtceu/api/GTValues.java))
```
Index:  0     1     2     3     4     5     6      7      8      9       10      11      12      13      14
Code:  ULV   LV    MV    HV    EV    IV    LuV    ZPM    UV     UHV     UEV     UIV     UXV     OpV     MAX
Volt:   8    32    128   512  2048  8192  32768 131072 524288 2097152 8388608 3.35e7  1.34e8  5.36e8  2.14e9
```

### 2. Standard Units
- **Material Unit (`GTValues.M`)**: `3,628,800` (divisible by 2, 3, 4, 5, 6, 7, 8, 9, 10, 12, 16 without floating point imprecision).
- **Fluid Ingot Equivalent (`GTValues.L`)**: `144` mB (1 Ingot = 144 mB, 1 Gem = 144 mB, 1 Nugget = 16 mB).

### 3. Repository Technical Guidelines
- **Java Toolchain:** Java 17, Forge 1.20.1.
- **Code Formatting:** Spotless formatting is strictly enforced (`./gradlew spotlessApply`).
- **AI Contributions:** Follow [AGENTS.md](https://github.com/StarT-Dev-Team/GTM-StarT-Fork/blob/develop/AGENTS.md). AI usage is not prohibited, but scrutinized. Use it only for assistance. No vibecoding is allowed in this reporsitory.
