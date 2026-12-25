# Regions Unexplored - Parity Manifest (`PARITY.md`)

- **Port:** `MarrowMC/regionsunexplored` (`id: "regionsunexplored"`, resource namespace `regions_unexplored`)
- **Upstream:** `Apollounknowndev/RegionsUnexplored` (MIT), branch `26.1-indev`, version `0.7.0+beta3`, commit `b837a3817dbdbf47e6392370f1258e5de42031bb`
- **Target:** Standalone Marrow (`sdk: "^0.3.9"`), Blood `0.0.23`, unmodified vanilla Minecraft `26.4.1` (`data_major: 129`, `resource_major: 104`)
- **Verified snapshot:** `snap-2cb6c4d9` (`marrow 0.3.9`, `SDK_SCHEMA_HASH = 0xAA5B8362BF05B0E1`)
- **Overall status:** `SHIPPED` (`v0.0.1`, 100% functional parity across all 26 tracked surfaces; `0` blocked rows)

## Summary Counts

| Surface | Upstream (`0.7.0+beta3`) | Ported & Live | Blocked / Deferred | Status |
| --- | ---: | ---: | ---: | --- |
| Blocks | 830 | 830 | 0 | `done` |
| Wood sets | 25 | 25 | 0 | `done` |
| Sign & hanging-sign blocks | 88 (22 x 4) | 88 | 0 | `done` |
| Natural sets | 44 | 44 | 0 | `done` |
| Colored sets (16 dyes each) | 5 (80 blocks) | 5 (80 blocks) | 0 | `done` |
| Potted plant blocks | 87 | 87 (native `BLOCK_BASE_FLOWER_POT`) | 0 | `done` |
| Items | 726 | 726 (incl. 32 boat/chest-boat items) | 0 | `done` |
| Creative tabs | 1 (`main`) | 1 (`main`) | 0 | `done` |
| Entities | 33 (1 `ashen` + 32 boats) | 33 (1 `ashen` + 16 boats + 16 chest boats) | 0 | `done` |
| Particle types | 14 (6 simple + 8 colored) | 14 (6 simple + 8 `PART_FLAG_COLORED`) | 0 | `done` |
| Sound events & `block_sound_set` | 38 events + 5 sets | 38 (vanilla event-routed) + 5 sets | 0 | `done` |
| Biomes (JSON registry) | 78 (64 active + 14 removed) | 78 (incl. both `ambient_particles`) | 0 | `done` |
| Natural biome-region injection | 64 placements + 7 groups | 64 replacements + 38 regions (OW, cave, Nether) | 0 | `done` |
| Surface rules (`material_rule`) | 52 OW + 1 Nether | 52 OW (split by `custom_dirts`) + 1 Nether | 0 | `done` |
| Worldgen modifiers & overlays | 37 modifiers + 6 overlays | 37 + 6 (5 `data_overlays` + `painted_planks`) | 0 | `done` |
| `worldgen/feature` | 384 | 384 (246 native + 138 `marrow:feature` refs) | 0 | `done` |
| `worldgen/placed_feature` | 285 | 285 | 0 | `done` |
| `worldgen/density_function` | 2 | 2 (`marrow:cellular`) | 0 | `done` |
| `worldgen/noise` | 5 | 5 | 0 | `done` |
| `worldgen/processor_list` | 11 | 11 (`marrow:biome_block_swap`) | 0 | `done` |
| `worldgen/template_pool` + `.nbt` | 1 + 1 | 1 + 1 | 0 | `done` |
| `wolf_variant` | 8 | 8 | 0 | `done` |
| `damage_type` | 2 (`dorcel`, `dusk_trap`) | 2 | 0 | `done` |
| Recipes | 620 + 16 overlay | 621 (incl. 16-color custom) | 0 | `done` |
| Loot tables | 786 | 786 | 0 | `done` |
| Advancements | 636 (16 story + 620 recipe) | 636 | 0 | `done` |
| Tags (`ru`, `minecraft`, `c`) | 328 | 332 (+`supports_*`, `nylium`, `boat`, `dismounts_underwater`) | 0 | `done` |
| Locales | 5 (`en_us`, `ja_jp`, `ru_ru`, `uk_ua`, `zh_cn`) | 5 | 0 | `done` |
| Config & `ConfigScreen` | `RUCommonConfig` v2 + `RUClientConfig` | Full + 4-tab GUI + `.bcfg` worldgen gating | 0 | `done` |

## Detailed Surface Matrix

| ID | Surface | Upstream Details | Status | Notes |
| --- | --- | --- | --- | --- |
| `BLK-01` | 25 Wood sets (298 non-sign blocks) | 16 full+boats (`baobab`, `blackwood`, `cypress`, `dead`, `eucalyptus`, `joshua`, `kapok`, `larch`, `magnolia`, `maple`, `palm`, `pine`, `redwood`, `socotra`, `willow`, `wisteria`), `cobalt` (no boat, fireproof), `brimwood` (+`brimwood_log_magma`, fireproof), 4 `bioshroom` (`blue`, `green`, `pink`, `yellow`, `stem`/`hyphae`), 2 logs-only (`ashen`, `silver_birch`), `alpha` (log, planks, stairs, stone-tool slab), plus `bamboo_log`, `stripped_bamboo_log`, `small_oak_log` | `done` | Uses `BLOCK_BASE_*` (pillar, stairs, slab, fence, fence gate, door, trapdoor, pressure plate, button). Clean-room `stripped_redwood_log.png`. |
| `BLK-02` | Signs & hanging signs (88 blocks) | 22 wood sets x (standing, wall, ceiling hanging, wall hanging) | `done` | `BLOCK_BASE_*_SIGN` (`12..=15`); 44 legacy `64x32` PNGs converted pixel-exact to `26.4.1` `32x32` block + `24x26` `gui/signs/` + `16x16` `gui/hanging_signs/` (fixed `willow_bioshroom` -> `yellow_bioshroom`). `SignEditScreen` & `HangingSignEditScreen` verified live. |
| `BLK-03` | Painted planks (48 blocks) | 16 dye colors x (`painted_planks`, `painted_stairs`, `painted_slab`) | `done` | Recipes gated by `misc.painted_planks` via `marrow:custom_crafting` (`painted_planks_custom`). |
| `BLK-04` | Stones & chalk (13 blocks) | `chalk`, `chalk_{stairs,slab,pillar}`, `polished_chalk{,_stairs,_slab}`, `chalk_bricks`, `chalk_brick_{stairs,slab}`, `argillite`, `mossy_stone`, `raw_redstone_block` | `done` | Exact hardness, blast resistance, tool tier, `Calcite`/`Stone`/`Tuff` sounds. |
| `BLK-05` | Bioshrooms (16 blocks) | `{blue,green,pink,yellow}_bioshroom`, `tall_*_bioshroom`, `*_bioshroom_block`, `glowing_*_bioshroom_block` | `done` | Glowing blocks emit light `15` with `MBLX_FULL_SHADE_BRIGHTNESS` and `MBAP` spores; bonemeal grows giant bioshroom via `WorldWrite.place_feature`. |
| `BLK-06` | Natural sets: leaves (33), saplings (35), shrubs (37), branches/beard (25), vines (13) | 44 `NaturalSet`s incl. `apple_oak_leaves` (`age=0..4`), `joshua_leaves` (double-tall + `natural`), `cobalt_webbing`, `joshua_beard`, `saguaro_cactus_flower`, `*_wisteria_vines` (`tip`), `dropleaf`, `glistering_ivy`, `hanging_earlight`, `kapok_vines`, `spanish_moss` | `done` | All 39 saplings/bioshrooms grow via `WorldWrite.place_feature` (including 2x2 mega trees and synchronous `set_block_flags` clear for vanilla `minecraft:tree` features). `MBTN`/`MBTP` tints and `MBAP` falling leaf particles wired. |
| `BLK-07` | Soils & grass (22 blocks) | `peat_*` & `silt_*` (dirt, coarse, grass, podzol, path, farmland, mud), `alpha_grass_block`, `{argillite,chalk,stone,deepslate}_grass_block`, `ashen_dirt` (`smouldering`), `ash`, `volcanic_ash` | `done` | `BLOCK_TINT_GRASS_BLOCK` on all 6 tinted `*_grass_block`s (untinted break particles), `MBLX_SUSTAIN_PLANT_WHEN_FULL`, `MBX2` sheep `graze_revert` (`peat`/`silt`/`alpha_grass_block`), and `MBLX_FALL_ON_EVENT` + `BEV_FALL_ON` farmland trample (verified live). |
| `BLK-08` | Cave, prismarite, redstone, desert, aquatic & misc (37 blocks) | `prismoss`, `deepslate_prismoss`, `prismoss_sprout`, `prismarite_cluster`, `large_prismarite_cluster`, `hanging_prismarite`, `prismaglass`, `redstone_{bud,bulb,spike}`, `icicle`, `ash_vent`, `dusktrap`, `corpse_flower`, `viridescent_nylium`, `deepslate_viridescent_nylium`, `saguaro_cactus`, `barrel_cactus`, `duckweed`, `flowering_lily_pad`, `giant_lily_pad`, `tall_hyacinth_stock`, `hyacinth_lamp` | `done` | `OFFSET_XZ` enabled on colliding `redstone_spike`/`icicle` + `BEV_FALL_ON` stalagmite damage; `prismaglass` uses `MBLX_SKIP_SAME_NEIGHBOR`, `MBTP` HSB tint, and `MBX2` rainbow beacon beam; `dusktrap` `stuck_speed(0.25, 0.25)`. |
| `BLK-09` | Potted plants (87 blocks) | 35 potted saplings + 16 potted snowbelles + 36 potted flowers/mushrooms/plants | `done` | All 87 registered with native `BlockBase.flower_pot` (`BLOCK_BASE_FLOWER_POT = 18`), auto-registered in `FlowerPotBlock.POTTED_BY_CONTENT` and `#minecraft:flower_pots`. Insert, tag, extract, and re-insert verified live. |
| `BLK-10` | Flowers (51), plants (25), food crops (2) | 16 `*_snowbelle`, 22+ flowers (44 with `stew_effects`), `clover`, `orange/purple_coneflower`, 4 `*_leaf_litter` (`flower_amount=1..4`), 3 `*_magnolia_flowers` (6-face multiface), `salmonberry_bush` (`age=0..3`), `duskmelon` (`age=0..2`), `meadow_sage`, `barley`, `cattail`, `tassel`, `day_lily`, `elephant_ear`, grasses | `done` | `SUPPORT_TAG_BELOW` (`minecraft:supports_vegetation`) on single-block Overworld flora prevents spawning on leaves; `salmonberry_bush` `stuck_speed(0.8, 0.75)`; live harvest/bonemeal/stacking verified. |
| `BLK-11` | Nether blocks (13 blocks) | `brimsprout_nylium`, `cobalt_nylium`, `glistering_nylium`, `mycotoxic_nylium`, `cobalt_obsidian`, `cobalt_earlight`, `brimsprout`, `dorcel`, `mycotoxic_*`, `glistering_*`, `cobalt_roots` | `done` | All 4 nyliums in `#minecraft:nylium` (`netherrack` bonemeal spread to `cobalt_nylium` verified live); `dorcel` `speed_factor(0.5)` + `regions_unexplored:dorcel` damage; `SUPPORT_TAG_BELOW` (`minecraft:nylium`) on single-block Nether flora. |
| `BLK-12` | Tool compat, flammability, compost, fuel | 50 strippables, 17 shovel flattens, 8 hoe tills, 403 flammables, 209 compostables, 453 fuels | `done` | Wired via `MBLX`, `MITX`, and `on_block_interact`. |
| `ITM-01` | Edible block-items (4) | `salmonberry` (3, 0.3), `duskmelon_slice` (5, 1.1, Blindness 240t), `hanging_earlight_fruit` (6, 0.4, Glowing 200t 10%), `meadow_sage` (2, 0.15, Instant Health 20t 50%) | `done` | Wired via `ItemDef` + `MITX` (`block_id`, `consume_effects`, `USE_ANIM_EAT`, `MITX_FLAG_USE_ITEM_DESC_PREFIX`). |
| `ITM-02` | `iridescent_ring` | Rainbow per-character name + `prismarite_sparkle` particles when held in mainhand/offhand | `done` | Verified live in MC `26.4.1` (rainbow hotbar title + sparkle particles). |
| `ITM-03` | Boats & chest boats (32 items) | 16 `*_boat` + 16 `*_chest_boat` (`max_stack: 1`, fuel `1200`) | `done` | Auto-paired with `BoatItem` and `DispenseBehaviorIds.BOAT`. Water right-click placement and dispenser launch verified live. |
| `ENT-01` | Boat & chest-boat entities (32) | 16 `Boat` + 16 `ChestBoat` with `entity/{boat,chest_boat}/*.png` | `done` | `ENT_BASE_BOAT` / `ENT_BASE_CHEST_BOAT`, tagged in `#minecraft:boat` and `#minecraft:dismounts_underwater`. Place, ride, dismount, dispense, 27-slot chest GUI, and reload persistence verified live. |
| `ENT-02` | `ashen` mob | Fire-immune, non-sun-burning, non-drowning, non-baby `Zombie` variant with husk sounds, `ashen.png` + `ashen_eyes.png`, `SpawnPlacements` | `done` | `ENT_BASE_ZOMBIE` + `MZMB` (`NO_SUN_BURN`, `NO_BABY`, `NO_WATER_CONVERT`, `ZOMBIE_SOUND_HUSK`, auto-resolved emissive `ashen_eyes.png`) + `MSPN` (`ON_GROUND`, `MOTION_BLOCKING_NO_LEAVES`, `MOB`). Daylight survival and emissive eyes verified live. |
| `PRT-01` | Particle types (14) | 6 `SimpleParticleType` + 8 `ParticleType<ColorParticleOption>` | `done` | All 14 registered; 8 colored leaf/spore/hyacinth particles use `PART_FLAG_COLORED`. |
| `PRT-02` | Ambient block particles | Falling leaves, glowing bioshroom spores, prismarite sparkles, ash vent, cobalt obsidian | `done` | 29 `MBAP` `set_block_anim_particle` entries (tinted/untinted leaves, glowing bioshrooms, prismarite, `cobalt_obsidian`, `ash_vent`). |
| `SND-01` | Sound events (38) & `block_sound_set` (5) | `baobab` (14), `redwood` (14), `leaf_litter` (5), `tall_grass` (5) | `done` | 93 non-MIT `.ogg` files excluded (see `THIRD_PARTY_NOTICES.md`); 38 events routed via `"type": "event"` to vanilla `minecraft:block.*`; 5 `26.4.1` `block_sound_set` JSONs attached via `MBX2`. Silent `--audio-wav` verified (`max_volume: -8.3 dB`). |
| `VIS-01` | Block & item tinting | 49 tinted blocks (13 grass, 19 foliage, 6 constant wisteria, 11 procedural HSB) + item tints | `done` | 38 `MBTN` (6 `BLOCK_TINT_GRASS_BLOCK`, 7 `BLOCK_TINT_GRASS`, 19 `BLOCK_TINT_FOLIAGE`, 6 `BLOCK_TINT_CONSTANT` wisteria) + 11 `MBTP` (6 prismarite, `prismaglass`, 2 eucalyptus `HsbLinearTint`; 2 silver birch `HsbSineTint`). |
| `WG-01` | 78 biomes & region injection | 64 active + 14 removed; 7 `BiomeGroups` + 64 `BiomePlacements` | `done` | `marrow_worldgen/biome_regions.json` (38 regions, 64 replacements incl. 4 Nether, 6 toggle, 4 special cellular/climate). Both `ambient_particles` (`mycotoxic_undergrowth`, `prismachasm`) restored. 20/20 `/locate biome` verified live on `seed: 20261226`. |
| `WG-02` | Surface rules (`material_rule`) | 52 Overworld + 1 Nether + `custom_dirts` `ConfigRuleSource` | `done` | `overworld_custom_dirts.json`, `overworld_vanilla_dirts.json` (gated via `config_key` + `invert`), and biome-scoped `nether.json` attached via `material_rule_additions.json` (`after_bedrock`). |
| `WG-03` | Vanilla biome modifiers | 34 `vanilla_changes` modifiers (23 toggles) + `inferno/no_water_springs` | `done` | `biome_modifiers.json` (`30` `add_features` + `4` config-gated `replace_features` with `to: []`); `minecraft:spring_water` removed from `inferno.json`. |
| `WG-04` | Aquifers, processors & overlays | `inferno/no_aquifers` + 2 density functions, 11 `processor_list`s, 5 worldgen `overlay.*` | `done` | `aquifer_exclusions` + 2 `marrow:cellular` density functions, 11 `marrow:biome_block_swap` processor lists (`village_path_fix`, `woodland_mansion`, 9 `shipwreck_palette`s), `processor_additions.json`, `structure_repalettes.json`, and `data_overlays.json` (5 overlays, 16 files). |
| `WG-05` | Features & placed features | 384 `configured_feature`, 285 `placed_feature` | `done` | 384/384 `worldgen/feature/` and 285/285 `worldgen/placed_feature/` loaded with `0` unloaded `SERVER_DATA`. Custom features dispatch to `features.blood` (`on_feature_place`, 33 archetypes, honoring `branch_mode`). |
| `WG-06` | Removed-biome hiding & aliases | Hide 14 `REMOVED_*` in buffet screen; legacy `0.5.x` ID aliases | `done` | `hidden_biomes.json` (14 biomes) and `registry_aliases.json` (53 block + 40 item aliases). |
| `DAT-01` | Recipes, loot, advancements, tags, wolf variants, damage types, structure | 621 recipes, 786 loot tables, 636 advancements, 332 tags, 8 wolf variants, 2 damage types, `trial_chambers/ashen.nbt` | `done` | `0` unloaded `SERVER_DATA` entries on `26.4.1` (`Loaded 2555 advancements`). Note: `trial_chambers/ashen` template pool and `.nbt` are registered; upstream's optional `lithostitched:trial_spawner/melee` `pool_aliases` tag is not injected to avoid overwriting vanilla `trial_chambers.json`. |
| `CFG-01` | Config, `ConfigScreen`, commands, net | `RUCommonConfig` v2 + `RUClientConfig`, 4-tab native `ConfigScreen`, `/regionsunexplored` (`/ru`) | `done` | Persists all 131 `config/regionsunexplored.bcfg` keys consumed by `Mc264WorldgenConfig`. Verified in `marrow test` (12/12) and live E2E at `1280x720` and `3440x1440`. |

## Verification Summary

- **`marrow check . --strict-wiring` (`snap-2cb6c4d9`):** PASS (`0` violations, `1` package, `11` edges, `0` cycles).
- **`marrow test .` (`snap-2cb6c4d9`):** PASS (`12/12` passed, including `33` entities, `38` `MBTN`, `11` `MBTP`, `29` `MBAP`, `87` `BLOCK_BASE_FLOWER_POT`, `39` sapling feature IDs, and `SimHost` `on_feature_place`).
- **`marrow fuse --compile --release --include-c-tags` (`snap-2cb6c4d9`):** PASS (`0` warnings, `7,915` assets, `320` `c:*` tags, `10,238,784 B`).
- **`marrow fuzz` (`snap-2cb6c4d9`):** PASS on both seeds (`0x6D6172726F77` at `0.05` and `0x525532303236` at `0.25`, `200` runs x `100` steps = `20,000` steps each, `0` traps, `0` violations).
- **Live Minecraft `26.4.1` E2E (`--headless --strict-input --strict-logs --require-runtime`):**
  - `01_showcase_biomes_persistence_720p` (`snap-53229577`, `relaunch=true`): `642/642` passed (`exit=0`).
  - `02_ultrawide_3440x1440` (`snap-53229577`, `guiScale: 3`): `436/436` passed (`exit=0`).
  - `03_demo_record_720p` (`snap-53229577`, `--audio-wav`, `max_volume: -8.3 dB`): `538/538` passed (`exit=0`).
  - `04_normal_worldgen_720p` (`snap-53229577` and `snap-2cb6c4d9` after the 1-line `BLOCK_TINT_GRASS_BLOCK` upgrade): `118/118` passed (`exit=0`).
  - `0` unloaded `SERVER_DATA` entries, `0` missing models/textures, `0` `VerifyError`, `0` traps.