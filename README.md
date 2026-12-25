# Regions Unexplored (Unofficial Marrow Port)

> **Unofficial port notice:** This is an unofficial, clean-room [Marrow](https://marrowmc.com) port of [Regions Unexplored](https://github.com/Apollounknowndev/RegionsUnexplored) (`0.7.0+beta3`, MIT) written in Blood for unmodified vanilla Minecraft `26.4.1`. It is not made by, endorsed by, or affiliated with Apollo, UHQ_Games, Mojang, or Microsoft.

> **Status: `BLOCKED_ON_CORE` (untagged working slice).** All 830 blocks, 726 items, 78 biome definitions, 621 recipes, 786 loot tables, 636 advancements, 330 tags, 192/384 native `26.4.1` features, 173/285 placed features, block behaviors, and the native 4-tab config screen are built and verified live on Minecraft `26.4.1`. No `v0.0.1` release is tagged yet because natural biome-region injection, composable `MaterialRule` (surface rule) injection, custom `Feature` codecs, `Boat`/`ChestBoat` entity bases, and in-world `BlockTintSource` registration are pending in Marrow core. See [`PARITY.md`](PARITY.md) for the full matrix.

## What Works Today

- **830 blocks & 726 items** under the exact upstream `regions_unexplored` namespace:
  - 25 wood sets (22 full sets with standing, wall, ceiling-hanging, and wall-hanging signs = 88 sign blocks, 2 logs-only sets, and `alpha`), plus `bamboo_log`, `stripped_bamboo_log`, and `small_oak_log`.
  - Pixel-exact Minecraft `26.4.1` `32x32` sign/hanging-sign block textures and `24x26` / `16x16` `SignEditScreen` / `HangingSignEditScreen` textures.
  - 16 painted plank/stair/slab colors (recipes gated by `painted_planks` via `marrow:custom_crafting`), 16 snowbelles, 87 potted plants, and 44 natural sets.
  - Chalk (raw, polished, bricks, pillar, stairs, slabs), argillite, mossy stone, peat and silt soil families (dirt, coarse, grass, podzol, path, farmland, mud), alpha grass, glowing bioshrooms, prismarite and translucent prismaglass, redstone cave blocks, Nether nyliums, cobalt obsidian, brimwood magma logs, and saguaro/barrel cacti.
  - Edible `salmonberry`, `duskmelon_slice`, `hanging_earlight_fruit`, and `meadow_sage` (with consume effects), 44 suspicious-stew flowers, 209 compostables, 453 furnace fuels, 403 flammable blocks, and `iridescent_ring` (rainbow name + held sparkle particles).
- **78 registered biomes** (64 active + 14 legacy removed) migrated to `26.4.1` `EnvironmentAttributes` (`minecraft:gameplay/natural_mob_spawns`), usable with `/fillbiome` and `/execute if biome`, plus 192 native `26.4.1` `worldgen/feature/` and 173 `worldgen/placed_feature/` entries usable with `/place feature`.
- **Live block behaviors:** berry/duskmelon/apple harvesting and bonemeal growth, 50 axe-strippable pairs, 17 shovel-flattenable pairs, 8 hoe-tillable pairs, segmented ground-cover stacking (`1..4`), flower-pot insert/extract, 39 procedural sapling/bioshroom growers, `dusktrap`/`dorcel`/cactus/`brimwood_log_magma` hazards, `redstone_bulb` signal `13`, `ash_vent` smoke/lava particles, and neighbor shape updates.
- **Native config screen & command:** Open via Mod Menu (`OPEN_CONFIG`) or `/regionsunexplored config` (alias `/ru config`). Four fused stone tabs (`Biomes`, `Groups`, `Vanilla`, `Misc`) with per-biome toggles, weights, dimension filters, and `marrow.Save` persistence. Subcommands: `/ru [help|config|status|reload]` (`reload` requires permission level 2).
- **Zero unloaded server data:** 621 recipes, 786 loot tables, 636 advancements, 330 tags, 8 wolf variants, 2 damage types, 5 locales (`en_us`, `ja_jp`, `ru_ru`, `uk_ua`, `zh_cn`), 38 sound events, and 14 particle types.

## Build and Test

Requires Marrow `0.3.8+` (`8fa168a6` or newer), Blood `0.0.22`, and JDK 25 for live Minecraft `26.4.1` E2E:

```powershell
marrow check . --strict-wiring
marrow test . --sdk <marrow-sdk-dir> --db <private-temp-db>
marrow fuse --compile . -o regionsunexplored.clot --mc 26.4.1 --release --include-c-tags
```

## Credits and License

- **License:** MIT ([`LICENSE`](LICENSE)). Upstream license preserved verbatim in [`LICENSE-UPSTREAM`](LICENSE-UPSTREAM).
- **Upstream authors & contributors:** Apollo (`Apollounknowndev`), UHQ_Games, KelloVerra (textures), KirboSoftware, voidsongdragonfly, and upstream translators.
- **Asset audit & exclusions:** See [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md) for the exact list of excluded/replaced secondary files (93 `.ogg` files, 2 exact vanilla PNG duplicates, 1 PNG with third-party XMP metadata replaced clean-room, 2 creative-tab GUI sheets, and 4 unused vanilla-named hanging-sign PNGs).
