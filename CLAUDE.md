<!--
File: CLAUDE.md
Description: Project-specific guidance for AI-assisted development on The Village (game 1 of the trilogy, ALttP-inspired).
Author: Jose-Jorge HERNANDEZ
Company: Parlee Conseiller, Inc.
Date: 2026-06-01
Last edit date: 2026-12-10
Version: 2.13.1
-->

# The Village

Top-down 2D action-adventure inspired by *A Link to the Past* — game 1 (prequel) of The Village trilogy.
Game 2 is `I:\DEV\GoDGuilD\TheVillage-ChapelOfDreams` (SotN-style): **the architecture, tooling and testing method are
ported from it** — read its CLAUDE.md for the long list of Godot gotchas already paid for.

- Godot 4.7.2 at `F:\Software\Godot` (use `Godot_v4.7.2-stable_win64_console.exe`).
- Design truth: `docs/GDD.md`; phases: `docs/ROADMAP.md`; code map: `docs/ARCHITECTURE.md`.
- Render 384×216 (owner's choice, same as Chapel), integer scale, nearest filter, 16 px tiles, feet-origin actors.
- World shape (owner's choice): ALttP **Light/Dark mirror worlds**; the four lore dimensions are Dark World regions.
- The 2026 prototype (EventBus/GameManager/SceneManager…) was retired on 2026-10-15; it is in git history only.
- All code, comments and docs in English. Company in headers: Parlee Conseiller, Inc.

## Working rules
- Art is **generated** by `tools/gen_*.py` from `tools/palette.py` (`python -I tools/gen_joe.py`, `gen_tiles.py`).
  Never hand-edit generated PNGs. After generating PNGs run `Godot_console --headless --path . --import`.
- Feel constants live only in `src/player/PlayerTuning.gd`.
- Tests: `Godot_console --headless --fixed-fps 60 --path . -s tests/test_player.gd` must end `0 failed`.
  An action pressed with `Input.action_press` is seen on the *next* physics frame — wait 2 frames before checking.
  Drive movement in tests with `player._input_override = Vector2(...)`.
- Screenshots need a windowed run: `Godot_console --path . -s tools/capture_field.gd` (writes `tmp/field_*.png`).
- Never name a method `_set`/`_get` in a Node script (they are Object virtuals) — `TestField` uses `_put_tile`.
- The filesystem is case-insensitive: the old `Tools/` and the new `tools/` are the same folder.
- `TestField.layout` can be replaced before the node enters the tree (tests build custom arenas this way).
- A HitBox hurts only while `monitorable`; toggle it with `HitBox.set_active()`.
- Write long Python/patch scripts to files; long inline heredocs can break the Bash tool.
- Two suites now (`test_player.gd` 36, `test_combat.gd` 56). In `-s` tests reach autoloads with
  `root.get_node("GameState")` and `load()` enemy scripts - never use autoload-using classes as static types.
  Set `GameState.drops_enabled = false`; force drops with `GameState.force_drop`.
- Sounds only through `Audio.sfx(name)` (files from `tools/gen_sfx.py`), effects only through
  `Juice.play_fx(name, pos, parent)` (`assets/sprites/vfx/vfx_manifest.json`). Hit-stop calls `freeze()` on actors.
- Enemies extend `BaseEnemy` (pack + stats in `_init()`, AI in `_think()`); hit them in tests via the sword or
  `_on_hurt`, never `health.take_damage` (skips flash/knockback/death).
- Contracts: liftable (`can_lift()`, `lift() -> {kind, texture}`, group `liftable`), pickup (`collect(kind)`),
  blockable projectile (`HitBox.blockable` + a `deflect()` on its parent). Physics layer 8 is `Props` (bushes, pots).
- Windowed captures switch Joe's hurt box off so patrolling enemies cannot spoil a scripted shot.
- Phase 3: the main scene is `World` (areas from `src/world/areas/*.json`, written by `tools/gen_areas.py` - must
  print `0 lint problems`; never edit the JSON). Glyphs live in `AreaBuilder.gd` and `docs/LEVEL_DESIGN.md`.
  Three suites now (122 checks). After adding a `class_name` run `--import`, and always wrap Godot runs in `timeout`
  (a compile failure hangs a headless `-s` run). World tests move Joe with `world._enter(area, world.cell_feet(...))`.
- Terrain flags (`ledge`, `door`, `exit`) are TileSet custom data read with `AreaBuilder.flag_at`; nine-slices treat
  off-area cells as the same terrain (seamless edges).
- Phase 4: the main scene is `src/ui/TitleScreen.tscn`; the World hosts `DialogueBox`, `PauseMenu`, `ItemMenu`,
  `GameOver` (all pause the tree; their layers are `PROCESS_MODE_ALWAYS`). Four suites now (185 checks; `test_ui.gd`
  61). Villagers/signs come from the `NPCS`/`SIGNS` tables in `gen_areas.py`; their text is
  `assets/data/dialogue.json` (the lint checks keys). UI colours/layers only via `UiTheme`.
- Never name an autoload-using class statically in a `-s` test (`PauseMenu.ITEM_SAVE` breaks compilation): read
  constants through the instance. Use `roundf()`, not `round()`, for typed variables (warnings are errors).
- Menus read `_unhandled_input`: tests drive them with `Input.parse_input_event` or `confirm()`/`advance()`; UI
  tests and captures set `SaveGame.path` to a throw-away file so the player's save is never touched.
- Phase 5: items live in `src/items/` (`ItemDB` catalogue + wares, `ItemUse` for the item button). Chests, key
  blocks and wares are talkables the World dispatches on by class; `World.item_get(kind)` is the one item-get path.
  World objects come from `OBJECTS`/`WARES` in `gen_areas.py`; their state is GameState flags
  (`<kind>:<area>:<x>,<y>`). Five suites (252 checks; `test_items.gd` 67).
- Never name a CanvasItem member `hidden` (built-in signal); type `filter()` results explicitly. After an item-get
  Joe faces down, and item use holds him 0.2 s: tests re-face him and wait ~15 frames between item presses.
- Phase 6: dungeons are `kind: "dungeon"` areas sharing a `dungeon` id (one scroll group); rooms come from
  `d1_rooms()` in `gen_areas.py` (doorways, 2x2 doors listed in both rooms). Door/shutter/boss state = GameState
  flags; keys are per dungeon (`key_pools`). Pits: TileSet flag `pit` + physics layer 9 (enemies only). Six suites
  (314 checks; `test_dungeon.gd` 62). Never give a variable the name of a method in the same class; a rebuilt
  room frees its nodes (tests fetch them again); blocks press switches directly, not through Area2D overlaps.
- Phase 7 (Act 1 complete): dungeons are listed in `DUNGEONS` in `gen_areas.py` (`make_room`); the keep's entry
  has `ending: "act1"` (no seal) and `World.play_ending` runs the end card. Bosses' weaknesses go through
  `BaseEnemy._resists(hit)`. Seven suites (368 checks; `test_act1.gd` 54). In tests hit with an element by setting
  `hurt_box.last_hit`; never name boss classes or AreaBuilder statically in a test.
- Phase 8: Dark World twins `dw_<id>` share their Light World area's coordinates (group `overworld_dark`); run
  `gen_dark.py` after `gen_tiles.py`. Mirror/rift warps are `World._world_warp(group, mirror)`. Eight suites (396
  checks; `test_dark.gd` 28). Never use z_index < 0 for floor props (they vanish under the ground tiles); every
  new item kind needs a `World.grant()` branch.
- Phase 9 (Umbra): Dark World-only lands are `DARK_ONLY` in `gen_areas.py` (no twin: the mirror says
  `mirror_void`); rooms with `"dark": True` get `World.darkness` until their torches burn. The grapple flies over
  TileSet cells flagged `low` (water, pits) and latches onto group `hookable`; the lint's reachability follows it
  (`grapple_hops`). Crystal dungeons carry `crystal` and no `seal` key. Nine suites (441 checks; `test_umbra.gd`
  45). JSON numbers load as floats: compare positions as Vector2, not arrays; wait ~2 s before reading a typing box.
- Phase 10 (Ignis): lava `!` is a pit + `low` + `lava` cell (ignis_art.py; gen_dark keeps its colours); the ice rod
  freezes it via `AreaBuilder.freeze_at` (crust, timers per cell generation) and the lint follows it (`ice_hops`).
  Element `ice` -> `BaseEnemy._iced()`. Ten suites (477 checks; `test_ignis.gd` 36). Tests reach AreaBuilder only
  through `load()` and read enemy constants through an instance (`slime.ICE_TINT`, never `BaseEnemy.ICE_TINT`).
- Phase 11 (Tempus): AreaBuilder turns glyphs `u`/`n` into `TickBlock`s and `p` into `Peg`s (not OBJECTS: they
  reset on rebuild); the World's clock (`_run_clock`, `tick_phase`) swaps them every `TICK_TIME`. Floor-level props
  that must be drawn under actors move their node up (`SUNK_LIFT`/`FLAT_LIFT`) instead of a negative z. Eleven
  suites (509 checks; `test_tempus.gd` 32). After a scroll test, wait for `World.transitioning` to clear before
  `_enter` (the scroll's end resets Joe's entry point).
- Phase 12 (Silva): deep water collides on physics layer 10 (`LAYER_WATER`, TileSet flag `water`), not the world
  layer; Joe masks it until he has the flippers (`Player.solid_mask()`), enemies and push blocks always do, shots
  fly over it. Swimming is Player state `swim`. `~` in a dungeon paints the grove pools. Twelve suites (544 checks;
  `test_silva.gd` 35). `gen_joe.py` redraws the sword strips slightly differently from the committed PNGs (old
  drift): after running it keep only the strips you meant to change.
- Phase 13 (Caver's tower): the crystal gate is `SealGate` with `crystal = true`; Dark World doors come from
  `DARK_DOORS`. Endings are `World.ENDINGS` (`act1`, `final`); the final one saves Joe at `final_spawn`. A boss room's
  `intro` is said once on entry. `CaverLord` (glyph `y`) is hurt only by batted orbs until knocked down. Thirteen
  suites (595 checks; `test_tower.gd` 51). A lambda that outlives its area must hold a `WeakRef` (typed:
  `var r: WeakRef = weakref(x)`), never the node itself.
- Phase 14 (polish): every player-visible text goes through `PixelText` (translated by `Loc`, tables in
  `localization/`); dialogue lines and names set `translate = false` (DialogueData already returns the reader's
  language); translate *before* measuring or wrapping, and translate the parts of composed labels. Run
  `python -I tools/extract_strings.py` (0 missing) after adding text, `tools/balance_sfx.py` after adding sounds,
  `tools/gen_music.py` for music. `Audio` keeps the settings (`settings_path`); under `-s` it never reads the
  player's file. In a `-s` script the autoloads' `_ready` runs after `_initialize`: await a frame before using
  them. Fourteen suites (656 checks; `test_polish.gd` 61). `gen_ui.py` redraws `icon_sword.png` slightly (Pillow
  drift, like `gen_joe.py`): restore it after running.
