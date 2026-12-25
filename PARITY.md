# Regions Unexplored - Parity Manifest (`PARITY.md`)

- **Port:** `MarrowMC/regionsunexplored` (`id: "regionsunexplored"`, resource namespace `regions_unexplored`)
- **Upstream:** `Apollounknowndev/RegionsUnexplored` (MIT), branch `26.1-indev`, version `0.7.0+beta3`, commit `b837a3817dbdbf47e6392370f1258e5de42031bb`
- **Target:** Standalone Marrow `0.3.8` (`snap-8fa168a6`, Blood `0.0.22`), unmodified vanilla Minecraft `26.4.1` (`data_major: 129`, `resource_major: 104`)
- **Overall status:** `BLOCKED_ON_CORE` (untagged working slice; `v0.0.1` withheld until every `blocked:*` row reaches `done`)

## Summary Counts

| Surface | Upstream (`0.7.0+beta3`) | Ported & Live | Blocked / Deferred | Status |
| --- | ---: | ---: | ---: | --- |
| Blocks | 830 | 830 | 0 missing (tint/pot/offset polish below) | `partial` (see rows) |
| Wood sets | 25 | 25 | 0 | `done` |
| Sign & hanging-sign blocks | 88 (22 x 4) | 88 | 0 | `done` |
| Natural sets | 44 | 44 | 0 | `done` |
| Colored sets (16 dyes each) | 5 (80 blocks) | 5 (80 blocks) | 0 | `done` |
| Potted plant blocks | 87 | 87 | 87 subclass (`GAP-TC-08`) | `blocked:GAP-TC-08` |
| Items | 726 | 726 | 32 boat-use (`GAP-RU-06`) | `blocked:GAP-RU-06` |
| Creative tabs | 1 (`main`) | 1 (`main`) | 0 | `done` |
| Entities | 33 (1 `ashen` + 32 boats) | 1 (`ashen` base) | 32 boats + `ashen` Zombie model/AI | `blocked:GAP-RU-06,GAP-RU-07` |
| Particle types | 14 (6 simple + 8 colored) | 14 (as simple) | 8 `ColorParticleOption` | `blocked:GAP-RU-07` |
| Sound events | 38 | 38 (vanilla event-routed) | 3 custom `SoundType`s | `blocked:GAP-RU-08` |
| Biomes (JSON registry) | 78 (64 active + 14 removed) | 78 | 2 `ambient_particles` (`#815`) | `blocked:GAP-RU-00a` |
| Natural biome-region injection | 64 placements + 7 groups | 0 (config ready) | 64 + 7 | `blocked:GAP-RU-01` |
| Surface rules (`material_rule`) | 52 OW + 1 Nether | 0 | 53 | `blocked:GAP-RU-02` |
| Worldgen modifiers & overlays | 37 modifiers + 6 overlays | 1 (`painted_planks`) | 37 + 5 | `blocked:GAP-RU-03,GAP-DT-01` |
| `worldgen/feature` | 384 | 192 | 192 | `blocked:GAP-RU-04` |
| `worldgen/placed_feature` | 285 | 173 | 112 | `blocked:GAP-RU-04` |
| `worldgen/noise` | 5 | 5 | 0 | `done` |
| `worldgen/processor_list` | 11 | 0 (all use Lithostitched) | 11 | `blocked:GAP-RU-03` |
| `worldgen/template_pool` + `.nbt` | 1 + 1 | 1 + 1 | 0 | `done` |
| `wolf_variant` | 8 | 8 | 0 | `done` |
| `damage_type` | 2 (`dorcel`, `dusk_trap`) | 2 | 0 | `done` |
| Recipes | 620 + 16 overlay | 621 (incl. 16-color custom) | 0 | `done` |
| Loot tables | 786 | 786 | 0 | `done` |
| Advancements | 636 (16 story + 620 recipe) | 636 | 0 | `done` |
| Tags (`ru`, `minecraft`, `c`) | 328 | 330 (+26.4.1 `supports_*`) | 0 | `done` |
| Locales | 5 (`en_us`, `ja_jp`, `ru_ru`, `uk_ua`, `zh_cn`) | 5 | 0 | `done` |
| Config & `ConfigScreen` | `RUCommonConfig` v2 + `RUClientConfig` | Full + 4-tab GUI | 0 | `done` |

## Detailed Surface Matrix

| ID | Surface | Upstream Details | Status | Notes |
| --- | --- | --- | --- | --- |
| `BLK-01` | 25 Wood sets (298 non-sign blocks) | 16 full+boats (`baobab`, `blackwood`, `cypress`, `dead`, `eucalyptus`, `joshua`, `kapok`, `larch`, `magnolia`, `maple`, `palm`, `pine`, `redwood`, `socotra`, `willow`, `wisteria`), `cobalt` (no boat, fireproof), `brimwood` (+`brimwood_log_magma`, fireproof), 4 `bioshroom` (`blue`, `green`, `pink`, `yellow`, `stem`/`hyphae`), 2 logs-only (`ashen`, `silver_birch`), `alpha` (log, planks, stairs, stone-tool slab), plus `bamboo_log`, `stripped_bamboo_log`, `small_oak_log` | `done` | Uses `BLOCK_BASE_*` (pillar, stairs, slab, fence, fence gate, door, trapdoor, pressure plate, button). Clean-room `stripped_redwood_log.png`. |
| `BLK-02` | Signs & hanging signs (88 blocks) | 22 wood sets x (standing, wall, ceiling hanging, wall hanging) | `done` | `BLOCK_BASE_*_SIGN` (`12..=15`); 44 legacy `64x32` PNGs converted pixel-exact to `26.4.1` `32x32` block + `24x26` `gui/signs/` + `16x16` `gui/hanging_signs/` (fixed `willow_bioshroom` -> `yellow_bioshroom`). `SignEditScreen` & `HangingSignEditScreen` verified live. |
| `BLK-03` | Painted planks (48 blocks) | 16 dye colors x (`painted_planks`, `painted_stairs`, `painted_slab`) | `done` | Recipes gated by `misc.painted_planks` via `marrow:custom_crafting` (`painted_planks_custom`). |
| `BLK-04` | Stones & chalk (13 blocks) | `chalk`, `chalk_{stairs,slab,pillar}`, `polished_chalk{,_stairs,_slab}`, `chalk_bricks`, `chalk_brick_{stairs,slab}`, `argillite`, `mossy_stone`, `raw_redstone_block` | `done` | Exact hardness, blast resistance, tool tier, `Calcite`/`Stone`/`Tuff` sounds. |
| `BLK-05` | Bioshrooms (16 blocks) | `{blue,green,pink,yellow}_bioshroom`, `tall_*_bioshroom`, `*_bioshroom_block`, `glowing_*_bioshroom_block` | `done` | Glowing blocks emit light `15` with `MBLX_FULL_SHADE_BRIGHTNESS`; bonemeal grows giant bioshroom. |
| `BLK-06` | Natural sets: leaves (33), saplings (35), shrubs (37), branches/beard (25), vines (13) | 44 `NaturalSet`s incl. `apple_oak_leaves` (`age=0..4`), `joshua_leaves` (double-tall + `natural`), `cobalt_webbing`, `joshua_beard`, `saguaro_cactus_flower`, `*_wisteria_vines` (`tip`), `dropleaf`, `glistering_ivy`, `hanging_earlight`, `kapok_vines`, `spanish_moss` | `blocked:GAP-MA-02,GAP-DT-05` | All blocks, shapes, properties, growth, and 39 Blood sapling/bioshroom growers work live; 19 foliage/6 wisteria/2 aspen blocks await `BlockTintSource`, and client `animateTick` falling leaves await `GAP-DT-05`. |
| `BLK-07` | Soils & grass (22 blocks) | `peat_*` & `silt_*` (dirt, coarse, grass, podzol, path, farmland, mud), `alpha_grass_block`, `{argillite,chalk,stone,deepslate}_grass_block`, `ashen_dirt` (`smouldering`), `ash`, `volcanic_ash` | `blocked:GAP-MA-02,GAP-RU-08,GAP-ID-07` | Spread, `snowy`, farmland hydration/drying, 17 shovel flattens, 8 hoe tills, and `26.4.1` `supports_vegetation`/`supports_crops` work live. Grass tint (`GAP-MA-02`), sheep `EatBlockGoal` (`GAP-RU-08`), and farmland trample (`GAP-ID-07`) blocked. |
| `BLK-08` | Cave, prismarite, redstone, desert, aquatic & misc (37 blocks) | `prismoss`, `deepslate_prismoss`, `prismoss_sprout`, `prismarite_cluster`, `large_prismarite_cluster`, `hanging_prismarite`, `prismaglass`, `redstone_{bud,bulb,spike}`, `icicle`, `ash_vent`, `dusktrap`, `corpse_flower`, `viridescent_nylium`, `deepslate_viridescent_nylium`, `saguaro_cactus`, `barrel_cactus`, `duckweed`, `flowering_lily_pad`, `giant_lily_pad`, `tall_hyacinth_stock`, `hyacinth_lamp` | `blocked:GAP-RU-00b,GAP-RU-05,GAP-RFTB-02,GAP-RU-08` | All registered & live (incl. `force_translucent`, `redstone_bulb` power 13, `dusktrap` close/reopen/damage, `ash_vent` smoke/lava, neighbor shapes). `icicle`/`redstone_spike` `OFFSET_XZ` guarded for `#814`; `prismaglass` `skipRendering` + rainbow beacon beam + rainbow tint blocked. |
| `BLK-09` | Potted plants (87 blocks) | 35 potted saplings + 16 potted snowbelles + 36 potted flowers/mushrooms/plants | `blocked:GAP-TC-08` | All 87 registered with `MSH2` pot shape, `clone_item_hash`, and live `HOOK_BLOCK_INTERACT` insert/extract on `minecraft:flower_pot` (verified live). Native `FlowerPotBlock` subclass awaits `BLOCK_BASE_FLOWER_POT`. |
| `BLK-10` | Flowers (51), plants (25), food crops (2) | 16 `*_snowbelle`, 22+ flowers (44 with `stew_effects`), `clover`, `orange/purple_coneflower`, 4 `*_leaf_litter` (`flower_amount=1..4`), 3 `*_magnolia_flowers` (6-face multiface), `salmonberry_bush` (`age=0..3`), `duskmelon` (`age=0..2`), `meadow_sage`, `barley`, `cattail`, `tassel`, `day_lily`, `elephant_ear`, grasses | `done` | Live harvest/bonemeal/stacking verified. (4 `multiface_growth` features tracked under `WG-05`; `salmonberry_bush` stuck-speed under `GAP-RU-08`.) |
| `BLK-11` | Nether blocks (13 blocks) | `brimsprout_nylium`, `cobalt_nylium`, `glistering_nylium`, `mycotoxic_nylium`, `cobalt_obsidian`, `cobalt_earlight`, `brimsprout`, `dorcel`, `mycotoxic_*`, `glistering_*`, `cobalt_roots` | `blocked:GAP-RU-08` | All registered & live (`dorcel` deals `regions_unexplored:dorcel` damage, nylium bonemeal works). `NetherrackBlock` bonemeal spread and `dorcel` `speedFactor(0.5)` await `GAP-RU-08`. |
| `BLK-12` | Tool compat, flammability, compost, fuel | 50 strippables, 17 shovel flattens, 8 hoe tills, 403 flammables, 209 compostables, 453 fuels | `done` | Wired via `MBLX`, `MITX`, and `on_block_interact`. |
| `ITM-01` | Edible block-items (4) | `salmonberry` (3, 0.3), `duskmelon_slice` (5, 1.1, Blindness 240t), `hanging_earlight_fruit` (6, 0.4, Glowing 200t 10%), `meadow_sage` (2, 0.15, Instant Health 20t 50%) | `done` | Wired via `ItemDef` + `MITX` (`block_id`, `consume_effects`, `USE_ANIM_EAT`, `MITX_FLAG_USE_ITEM_DESC_PREFIX`). |
| `ITM-02` | `iridescent_ring` | Rainbow per-character name + `prismarite_sparkle` particles when held in mainhand/offhand | `done` | Verified live in MC `26.4.1` (rainbow hotbar title + sparkle particles). |
| `ITM-03` | Boats & chest boats (32 items) | 16 `*_boat` + 16 `*_chest_boat` (`max_stack: 1`, fuel `1200`) | `blocked:GAP-RU-06` | Items, models, textures, and recipes registered; placing/riding awaits `ENT_BASE_BOAT`/`ENT_BASE_CHEST_BOAT` + `BoatItem`. |
| `ENT-01` | Boat & chest-boat entities (32) | 16 `Boat` + 16 `ChestBoat` with `entity/{boat,chest_boat}/*.png` | `blocked:GAP-RU-06` | Textures preserved in `assets/regions_unexplored/textures/entity/`. |
| `ENT-02` | `ashen` mob | Fire-immune, non-sun-burning, non-drowning, non-baby `Zombie` variant with husk sounds, `ashen.png` + `ashen_eyes.png`, `SpawnPlacements` | `blocked:GAP-RU-07` | Registered in `TBL_ENTITY` (`ENT_FIRE_IMMUNE | ENT_HOSTILE | ENT_MOB_RENDERER | ENT_NO_DROWN`) and `entity_type` tags (`zombies`, `no_anger_from_wind_charge`); `Zombie` model/eyes/AI/spawn placement blocked. |
| `PRT-01` | Particle types (14) | 6 `SimpleParticleType` + 8 `ParticleType<ColorParticleOption>` | `blocked:GAP-RU-07` | All 14 registered with sprite JSONs & textures (0 missing); 8 colored await `PART_FLAG_COLORED`. |
| `PRT-02` | Ambient block particles | Falling leaves, glowing bioshroom spores, prismarite sparkles, ash vent, cobalt obsidian | `blocked:GAP-DT-05` | `ash_vent` and `iridescent_ring` emit live; client `animateTick` on worldgen leaves/bioshrooms awaits `GAP-DT-05`. |
| `SND-01` | Sound events (38) & `SoundType`s | `baobab` (14), `redwood` (14), `leaf_litter` (5), `tall_grass` (5) | `blocked:GAP-RU-08` | 93 non-MIT `.ogg` files excluded (see `THIRD_PARTY_NOTICES.md`); all 38 events routed via `"type": "event"` to vanilla `minecraft:block.*`. Custom `SoundType` attachment awaits `GAP-RU-08`. |
| `VIS-01` | Block & item tinting | 49 tinted blocks (13 grass, 19 foliage, 6 constant wisteria, 11 procedural HSB) + item tints | `blocked:GAP-MA-02,GAP-RU-05` | All `26.4.1` `items/*.json` tints work live; in-world `BlockColors.register` blocked on `GAP-MA-02` (38) and `GAP-RU-05` (11). |
| `WG-01` | 78 biomes & region injection | 64 active + 14 removed; 7 `BiomeGroups` + 64 `BiomePlacements` | `blocked:GAP-RU-00a,GAP-RU-01` | All 78/78 load live in `26.4.1` (`0` unloaded; `/fillbiome` & `/execute if biome` pass). Natural Overworld/Cave/Nether injection blocked on `GAP-RU-01`; 2 `ambient_particles` on `#815`. |
| `WG-02` | Surface rules (`material_rule`) | 52 Overworld + 1 Nether + `custom_dirts` `ConfigRuleSource` | `blocked:GAP-RU-02` | Needs composable `material_rule_additions.json`. |
| `WG-03` | Vanilla biome modifiers | 34 `vanilla_changes` modifiers (23 toggles) + `inferno/no_water_springs` | `blocked:GAP-DT-01,GAP-RU-03` | Config toggles wired in `ConfigScreen`; injection blocked. |
| `WG-04` | Aquifers, processors & overlays | `inferno/no_aquifers` + 2 density functions, 11 `processor_list`s, 5 worldgen `overlay.*` | `blocked:GAP-RU-03` | `overlay.painted_planks` is already `done` via `marrow:custom_crafting`. |
| `WG-05` | Features & placed features | 384 `configured_feature` (53 custom `Feature`, 9 `FoliagePlacer`, 3 `TrunkPlacer`, 6 `TreeDecorator`, 2 `RootPlacer`, 2 `BlockStateProvider`), 285 `placed_feature` | `blocked:GAP-RU-04` | 192/384 features and 173/285 placed features losslessly migrated to `26.4.1` and loaded live (`/place feature` verified). Remaining 192/112 await `marrow:feature` + `marrow:noise_slope` + `marrow:config_condition`. |
| `WG-06` | `Biome` grass/snow & removed-biome hiding | `marsh` 3-band swamp grass, `shouldSnow` precipitation check, hide 14 `REMOVED_*` in buffet screen | `blocked:GAP-RU-08` | Minor polish. |
| `REG-01` | Legacy `0.5.x` ID aliases | 40 block/item aliases (`mauve_*` -> `wisteria_*`, `pointed_redstone` -> `redstone_spike`, etc.) | `blocked:GAP-RU-08` | Only affects upgrading pre-`0.6` worlds. |
| `DAT-01` | Recipes, loot, advancements, tags, wolf variants, damage types, structure | 621 recipes, 786 loot tables, 636 advancements, 330 tags, 8 wolf variants, 2 damage types, `trial_chambers/ashen.nbt` | `done` | `0` unloaded `SERVER_DATA` entries on `26.4.1` (`Loaded 2555 advancements`). |
| `CFG-01` | Config, `ConfigScreen`, commands, net | `RUCommonConfig` v2 (with v1->v2 upgrade, clamping, corrupt-blob rejection) + `RUClientConfig`, 4-tab native `ConfigScreen` (`OPEN_CONFIG`), `/regionsunexplored` (`/ru`) `[help|config|status|reload]`, op-gated `NetC2s` | `done` | Verified in `marrow test` (10/10) and live E2E at `1280x720` and `3440x1440`. |
