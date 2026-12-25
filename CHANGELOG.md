# Changelog

## 2026-12-26 v0.0.1

### Highlights

- **64 Natural Biomes Across Three Realms**: Explore 64 naturally generating Overworld, deep-cave, and Nether biomes on unmodified vanilla Minecraft 26.4.1, complete with custom surface rules, 384 features, and 285 placed features. ([#1](https://github.com/MarrowMC/regionsunexplored/pull/1))
- **25 Wood Sets, 830 Blocks, and 726 Items**: Build with 22 full wood sets (including 88 signs and hanging signs), 16 painted plank colors, chalk, peat and silt soils, glowing bioshrooms, prismarite, and 87 native potted plants. ([`59c6649`](https://github.com/MarrowMC/regionsunexplored/commit/59c6649), [#1](https://github.com/MarrowMC/regionsunexplored/pull/1))
- **Rainbow Tints, Beacon Beams, and Ambient Particles**: See position-based rainbow prismarite, seamless prismaglass with rainbow beacon beams, rainbow eucalyptus trunks, golden silver birch, pastel wisteria, and falling leaf and spore particles. ([#1](https://github.com/MarrowMC/regionsunexplored/pull/1))
- **32 Boats and the Ashen Mob**: Craft, place, ride, and dispense 16 boats and 16 chest boats with 27-slot storage, and encounter the fire-immune, daylight-safe Ashen zombie with glowing eyes. ([#1](https://github.com/MarrowMC/regionsunexplored/pull/1))
- **In-Game Config Screen**: Tune biome toggles, region weights, vanilla biome additions, branch mode, custom dirts, and painted plank recipes with `/ru config` (or `/regionsunexplored config`) and save directly to `config/regionsunexplored.bcfg`. ([`59c6649`](https://github.com/MarrowMC/regionsunexplored/commit/59c6649), [#1](https://github.com/MarrowMC/regionsunexplored/pull/1))

### World Generation

#### Improvements

- Added natural Overworld, cave, and Nether biome injection for all 64 active biomes across 7 configurable biome groups, including `prismachasm`, `redstone_caves`, `inferno` (with aquifer exclusion and no water springs), and `chalk_cliffs`, plus 14 legacy removed biomes hidden from the single-biome picker. ([#1](https://github.com/MarrowMC/regionsunexplored/pull/1))
- Added all 52 Overworld surface rules (split for `custom_dirts` on and off) and biome-scoped Nether surface rules for `blackstone_basin`, `glistering_meadow`, `infernal_holt`, `mycotoxic_undergrowth`, and `redstone_abyss`. ([#1](https://github.com/MarrowMC/regionsunexplored/pull/1))
- Ported all 384 `worldgen/feature` and 285 `worldgen/placed_feature` entries with 33 procedural Blood feature archetypes (redwoods, mega and ultra baobabs, maples, magnolias, wisteria, willows, cypress, palms, eucalyptus, kapok, socotra, joshua, larch, pines, silver birch, saguaro cacti, brim willows, cobalt trees, giant bioshrooms, spires, rocks, hanging prismarite, redstone spikes, icicles, giant lily pads, and hyacinth stocks). ([#1](https://github.com/MarrowMC/regionsunexplored/pull/1))
- Added 34 config-gated vanilla biome modifiers, 5 worldgen data overlays, village peat/silt path processors, woodland mansion repalettes, and 9 shipwreck wood palettes. ([#1](https://github.com/MarrowMC/regionsunexplored/pull/1))
- Restored ambient biome particles in `mycotoxic_undergrowth` and `prismachasm`. ([#1](https://github.com/MarrowMC/regionsunexplored/pull/1))

### Blocks, Items, and Gameplay

#### Improvements

- Registered all 830 blocks and 726 items under `regions_unexplored`, including 88 Minecraft 26.4.1 signs and hanging signs, 4 edible block-items, 44 suspicious-stew flowers, 209 compostables, 453 fuels, 403 flammables, and the rainbow-named `iridescent_ring`. ([`59c6649`](https://github.com/MarrowMC/regionsunexplored/commit/59c6649))
- Wired all 87 `potted_*` blocks as native flower pots in `#minecraft:flower_pots` with vanilla insert, extract, and pick-block behavior. ([#1](https://github.com/MarrowMC/regionsunexplored/pull/1))
- Wired all 39 saplings and bioshrooms (including 2x2 mega trees) to grow their registered worldgen features on bonemeal and random ticks, alongside `netherrack` bonemeal spread for all 4 custom nyliums. ([#1](https://github.com/MarrowMC/regionsunexplored/pull/1))
- Added peat and silt farmland trampling, `redstone_spike` and `icicle` fall damage and XZ offset, sheep grazing on peat/silt/alpha grass blocks, `dorcel` slowdown, `dusktrap` and `salmonberry_bush` movement drag, and 93 legacy block/item registry aliases. ([#1](https://github.com/MarrowMC/regionsunexplored/pull/1))
- Added 621 recipes (including config-gated 16-color painted planks), 786 loot tables, 636 advancements, 332 tags, 8 wolf variants, 2 damage types, and 5 locales (`en_us`, `ja_jp`, `ru_ru`, `uk_ua`, `zh_cn`). ([`59c6649`](https://github.com/MarrowMC/regionsunexplored/commit/59c6649), [#1](https://github.com/MarrowMC/regionsunexplored/pull/1))

### Entities, Visuals, and Audio

#### Improvements

- Added 16 boats and 16 chest boats across all boat-bearing wood sets with water placement, riding, dispenser launching, 27-slot chest storage, and save/reload persistence. ([#1](https://github.com/MarrowMC/regionsunexplored/pull/1))
- Added the `ashen` zombie variant with fire immunity, no sun burn, no baby form, no drowning conversion, husk sounds, emissive glowing eyes, and natural spawn placement. ([#1](https://github.com/MarrowMC/regionsunexplored/pull/1))
- Added 49 in-world block tints (biome grass blocks with untinted break particles, foliage, constant-tinted wisteria, and procedural HSB prismarite, prismaglass, eucalyptus, and silver birch), seamless `prismaglass` neighbor culling, and rainbow beacon beams. ([#1](https://github.com/MarrowMC/regionsunexplored/pull/1))
- Added 14 particle types (8 colored), 29 ambient block particle emitters, and 5 custom `block_sound_set` definitions backed by 38 clean-room sound events routed to vanilla Minecraft sounds. ([#1](https://github.com/MarrowMC/regionsunexplored/pull/1))

### Configuration and Credits

#### Improvements

- Added the 4-tab Minecraft-native config screen (`Biomes`, `Groups`, `Vanilla`, `Misc`) and `/regionsunexplored` (`/ru`) `[help|config|status|reload]` command, persisting all worldgen toggles and weights to `config/regionsunexplored.bcfg`. ([`59c6649`](https://github.com/MarrowMC/regionsunexplored/commit/59c6649), [#1](https://github.com/MarrowMC/regionsunexplored/pull/1))
- Unofficial clean-room port of [Apollounknowndev/RegionsUnexplored](https://github.com/Apollounknowndev/RegionsUnexplored) `0.7.0+beta3` (MIT). Thanks to Apollo, UHQ_Games, KelloVerra, KirboSoftware, voidsongdragonfly, and the upstream translators for the original mod. ([`59c6649`](https://github.com/MarrowMC/regionsunexplored/commit/59c6649))

**Full Changelog**: https://github.com/MarrowMC/regionsunexplored/commits/v0.0.1