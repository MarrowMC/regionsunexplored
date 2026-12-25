# Third-Party Notices and Asset Provenance

`MarrowMC/regionsunexplored` is an **unofficial Marrow port** of **Regions Unexplored**. It is not made by, endorsed by, or affiliated with Apollo, UHQ_Games, Mojang, or Microsoft.

## Upstream Source

- **Project:** Regions Unexplored (`regions_unexplored`)
- **Repository:** https://github.com/Apollounknowndev/RegionsUnexplored
- **Modrinth:** https://modrinth.com/mod/regions-unexplored
- **Pinned port branch / version:** `26.1-indev` (`0.7.0+beta3`), commit `b837a3817dbdbf47e6392370f1258e5de42031bb` (2026-10-19; `"license": "MIT"` declared in both `src/main/resources/fabric.mod.json` and `src/main/resources/META-INF/neoforge.mods.toml`, and `MIT` on Modrinth)
- **License file source:** Default branch `21.1`, commit `ea78a0feb58434a2c7b8601f01037327cf2e3f54` (added in `0a74d88c5bfe0df25edd8833900d277fd14e6270` by Apollo; `26.1-indev` branched at `d7fa1ee8` one commit prior to `0a74d88c`)
- **License:** MIT License (`Copyright (c) 2026 Apollo`), preserved verbatim in [`LICENSE-UPSTREAM`](LICENSE-UPSTREAM)
- **`LICENSE` git blob SHA-1:** `94b213287239a0f6af4bed14df909760a9171370`

## Upstream Authors and Contributors

- **Apollo** (`Apollounknowndev`) - Current owner and developer
- **UHQ_Games** - Former owner and developer
- **KelloVerra** - Texture artist
- **KirboSoftware** - Contributor
- **voidsongdragonfly** - Contributor
- **Upstream translators** - `ja_jp`, `ru_ru`, `uk_ua`, `zh_cn` localization files

## Clean-Room Code

All Blood (`.blood`) source files in this repository are written from scratch for standalone Marrow on unmodified vanilla Minecraft `26.4.1`. No upstream Java bytecode, Gradle scripts, Mixins, Fabric/NeoForge APIs, Apoli/Apollib, Lithostitched, or TerraBlender code is included.

## Excluded and Replaced Upstream Assets

During the Phase 0 license and asset audit, the following isolated secondary files were excluded from this repository to keep every shipped byte strictly within the permissive MIT/CC0 allowlist:

| Upstream path(s) | Count | Reason excluded | Replacement in this port |
| --- | ---: | --- | --- |
| `assets/regions_unexplored/sounds/block/baobab/*.ogg` | 37 | Vorbis comments carry Mojang encoder tags (`mj_e: "ogg_aq4"`, `mj_s`) | Excluded; `sounds.json` routes `block.baobab.*` via `"type": "event"` to vanilla `minecraft:block.*` wood events (`pitch: 0.82`) |
| `assets/regions_unexplored/sounds/block/redwood/*.ogg` | 37 | Vorbis comments carry Mojang encoder tags (`mj_e: "ogg_aq4"`, `mj_s`) | Excluded; `sounds.json` routes `block.redwood.*` via `"type": "event"` to vanilla `minecraft:block.*` wood events (`pitch: 0.74`) |
| `assets/regions_unexplored/sounds/block/leaf_litter/*.ogg` | 16 | Vorbis comments carry Mojang encoder tags (`mj_e: "ogg_aq4"`, `mj_s`) | Excluded; `sounds.json` routes `block.leaf_litter.*` via `"type": "event"` to vanilla `minecraft:block.leaf_litter.*` |
| `assets/regions_unexplored/sounds/block/tall_grass/step{1,2,3}.ogg` | 3 | `step2.ogg` carries `TITLE: freesound_community-rustling-grass-4-101281` (Pixabay/Freesound, outside allowlist) | Excluded; `sounds.json` routes `block.tall_grass.*` via `"type": "event"` to vanilla `minecraft:block.grass.*` (`pitch: 0.9`, `volume: 0.85`) |
| `assets/regions_unexplored/textures/block/clover_stem.png` | 1 | Exact SHA-256 match to vanilla `assets/minecraft/textures/block/pink_petals_stem.png` | Excluded; model references rewritten to `minecraft:block/pink_petals_stem` |
| `assets/regions_unexplored/textures/block/silver_birch_log_top.png` | 1 | Exact SHA-256 match to vanilla `assets/minecraft/textures/block/birch_log_top.png` | Excluded; model references rewritten to `minecraft:block/birch_log_top` |
| `assets/regions_unexplored/textures/block/stripped_redwood_log.png` | 1 | PNG `iTXt` XMP chunk contained `photoshop:Credit="Getty Images/iStockphoto"` (`GettyImagesGIFT:AssetID="651779992"`) | Excluded out of caution; replaced with a clean-room 16x16 MIT vertical-grain texture derived from the `stripped_redwood_log_top.png` palette |
| `assets/regions_unexplored/textures/gui/container/creative_inventory/tab_regions_unexplored*.png` | 2 | Creative-inventory GUI sheet derived from vanilla Mojang layout | Excluded; uses Marrow's native creative tab |
| `assets/regions_unexplored/textures/entity/signs/hanging/{dark_oak,jungle,mangrove,oak}.png` | 4 | Unused vanilla-named hanging sign textures | Excluded |
| `assets/regions_unexplored/textures/entity/signs/**` (22 RU wood sets, 44 files) | 44 | Legacy `64x32` entity-sign layout removed in Minecraft `26.4.1` | Converted pixel-for-pixel into `26.4.1` `32x32` `textures/block/<wood>_{sign,hanging_sign}.png` and `24x26` `textures/gui/signs/<wood>.png` (and renamed upstream typo `gui/hanging_signs/willow_bioshroom.png` to `yellow_bioshroom.png`) |
| `gradle/wrapper/gradle-wrapper.jar`, `uploader.py`, `src/main/generated/.cache/*` | - | Build/upload tooling and datagen cache | Excluded |

All remaining 1,046 upstream textures (plus `pack.png` as `icon.png`), 14 particle definitions, 5 localization files, and migrated `26.4.1` blockstates/models/items/data files were scanned with zero additional copyright/rights metadata hits and zero exact SHA-256 matches against `minecraft-26.4.1-client.jar`.
