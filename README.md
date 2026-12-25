# Regions Unexplored (Unofficial Marrow Port)

![Regions Unexplored Wisteria Grove on standalone Minecraft 26.4.1](docs/cover.webp)

> **Unofficial port notice:** This is an unofficial, clean-room [Marrow](https://marrowmc.com) port of [Regions Unexplored](https://github.com/Apollounknowndev/RegionsUnexplored) (`0.7.0+beta3`, MIT) written in Blood for unmodified vanilla Minecraft `26.4.1`. It is not made by, endorsed by, or affiliated with Apollo, UHQ_Games, Mojang, or Microsoft.

**Status: `v0.0.1` (`SHIPPED`, 100% functional parity).** Explore 64 naturally generating Overworld, cave, and Nether biomes (78 registered) with custom trees, surface rules, rainbow-tinted prismarite and eucalyptus, 32 boats and chest boats, the Ashen mob, 830 blocks, 726 items, and a native 4-tab config screen on standalone Minecraft `26.4.1`. See [`PARITY.md`](PARITY.md) for the full matrix and [`CHANGELOG.md`](CHANGELOG.md) for release notes.

## Features

- **Natural Overworld, cave, and Nether worldgen:**
  - 64 active biome placements across 7 configurable biome groups (38 weighted Voronoi regions, 6 climate-gated toggles, and 4 special cellular/climate biomes: `prismachasm`, `redstone_caves`, `inferno` with aquifer exclusion, and `chalk_cliffs`), plus 14 legacy removed biomes hidden from the single-biome screen.
  - All 52 Overworld surface rules (with `custom_dirts` toggling between peat/silt and vanilla dirt) and biome-scoped Nether surface rules, attached via `material_rule_additions.json`.
  - All 384 `worldgen/feature` and 285 `worldgen/placed_feature` entries, including 33 procedural Blood feature archetypes (redwoods, mega/ultra baobabs, maples, magnolias, wisteria, willows, cypress, palms, eucalyptus, kapok, socotra, joshua, larch, pines, silver birch, saguaro cacti, brim willows, cobalt trees, giant bioshrooms, spires, rocks, hanging prismarite, redstone spikes, icicles, giant lily pads, and hyacinth stocks).
  - 34 config-gated vanilla biome modifiers, 5 worldgen data overlays, village path fixes, woodland mansion repalettes, and 9 shipwreck wood palettes.
- **830 blocks & 726 items** under the exact upstream `regions_unexplored` namespace:
  - 25 wood sets (22 full sets with standing, wall, ceiling-hanging, and wall-hanging signs = 88 sign blocks, 2 logs-only sets, and `alpha`), plus `bamboo_log`, `stripped_bamboo_log`, and `small_oak_log`.
  - Pixel-exact Minecraft `26.4.1` `32x32` sign/hanging-sign block textures and `24x26` / `16x16` `SignEditScreen` / `HangingSignEditScreen` textures.
  - 16 painted plank/stair/slab colors (recipes gated by `painted_planks` via `marrow:custom_crafting`), 16 snowbelles, 87 native `FlowerPotBlock` potted plants, and 44 natural sets.
  - Chalk, argillite, mossy stone, peat and silt soil families (with sheep grazing and farmland trampling), alpha grass, glowing bioshrooms, seamless rainbow `prismaglass` (with rainbow beacon beams), prismarite, redstone cave blocks, Nether nyliums (with `netherrack` bonemeal spread), cobalt obsidian, brimwood magma logs, and saguaro/barrel cacti.
  - 49 in-world tinted blocks (biome grass and foliage, constant-tinted sky/lavender/salmon wisteria, and position-based HSB rainbow prismarite, prismaglass, eucalyptus, and golden silver birch) plus 29 ambient block particle emitters and 5 custom `block_sound_set` definitions.
  - Edible `salmonberry`, `duskmelon_slice`, `hanging_earlight_fruit`, and `meadow_sage`, 44 suspicious-stew flowers, 209 compostables, 453 furnace fuels, 403 flammable blocks, and `iridescent_ring` (rainbow name + held sparkle particles).
- **33 entities:**
  - 16 boats and 16 chest boats (placeable, rideable, dispenser-launchable, 27-slot chest storage, persistent across reloads).
  - `ashen` zombie variant (fire-immune, no sun burn, no baby, no drowning conversion, husk sounds, emissive glowing eyes, natural spawn placement).
- **Native config screen & command:** Open via Mod Menu (`OPEN_CONFIG`) or `/regionsunexplored config` (alias `/ru config`). Four fused stone tabs (`Biomes`, `Groups`, `Vanilla`, `Misc`) persist directly to `config/regionsunexplored.bcfg` to gate worldgen. Subcommands: `/ru [help|config|status|reload]` (`reload` requires permission level 2).
- **Complete server data & compatibility:** 621 recipes, 786 loot tables, 636 advancements, 332 tags, 8 wolf variants, 2 damage types, 5 locales (`en_us`, `ja_jp`, `ru_ru`, `uk_ua`, `zh_cn`), 38 sound events, 14 particle types (8 colored), and 93 legacy `0.5.x` block/item registry aliases.

## Build and Test

Requires Marrow `0.3.9+` (`2cb6c4d9` or newer / `v0.3.10+`), Blood `0.0.23`, and JDK 25 for live Minecraft `26.4.1` E2E:

```powershell
marrow check . --strict-wiring
marrow test . --sdk <marrow-sdk-dir> --db <private-temp-db>
marrow fuse --compile . -o regionsunexplored.clot --mc 26.4.1 --release --include-c-tags
```

## Credits and License

- **License:** MIT ([`LICENSE`](LICENSE)). Upstream license preserved verbatim in [`LICENSE-UPSTREAM`](LICENSE-UPSTREAM).
- **Upstream authors & contributors:** Apollo (`Apollounknowndev`), UHQ_Games, KelloVerra (textures), KirboSoftware, voidsongdragonfly, and upstream translators.
- **Asset audit & exclusions:** See [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md) for the exact list of excluded/replaced secondary files (93 `.ogg` files, 2 exact vanilla PNG duplicates, 1 PNG with third-party XMP metadata replaced clean-room, 2 creative-tab GUI sheets, and 4 unused vanilla-named hanging-sign PNGs).