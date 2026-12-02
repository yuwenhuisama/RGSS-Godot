# RGSS1 (RPG Maker XP) & RGSS2 (RPG Maker VX) Support Plan

**Status:** Draft plan (ready for execution once switched to Windows with original RMVX/RMXP assets)  
**Baseline:** RGSS3 (RPG Maker VX Ace) runtime at commit `7dd0c5b` (57/57 measured acceptance items passing).  
**Goal:** Extend `RGSS-Godot` into a multi-version runtime supporting **RGSS1 (RMXP)**, **RGSS2 (RMVX)**, and **RGSS3 (RMVA)** from one Godot 4.6.1 Mono host without regressing any existing RGSS3 contracts, and verify RGSS2/RGSS1 with the same dual-mode differential fixture workflow (`*_reference.rb` + frozen `*_original.{tsv,rgba}`) used for RGSS3.

---

## 1. Prerequisites & Windows Handoff Checklist

Before starting implementation on Windows, gather and register the following machine-local inputs in `.test-paths.local.json` (git-ignored; never commit copyrighted game/RTP/DLL files or literal workstation paths):

### 1.1 Official Reference Documentation (CHM -> Markdown)
- **RMVX help** (`RPGVX.chm`, Japanese or English) -> convert via `tools/chm2md.py` (parameterized encoding if needed) into `docs/rgss2-reference/`.
- **RMXP help** (`RPGXP.chm`, Japanese or English) -> convert into `docs/rgss1-reference/`.
- Purpose: exact `RPG::*` class definitions (field lists, `initialize` defaults, `Table` dimensions, RMXP `RPG::Cache`/`RPG::Sprite`/`RPG::Weather`), built-in class signatures, and edge-case semantics.

### 1.2 Local Test Projects & Original Runtimes (`.test-paths.local.json`)
Add optional keys to `.test-paths.example.json` and `.test-paths.local.json` (keeping all 5 `tools/test_paths.{gd,ps1,rb,sh,py}` loaders synchronized):
- `rgss2_game_project` (clean RMVX template project with `Game.exe`, `Game.ini`, `RGSS202E.dll` or `RGSS202J.dll`, `Data/Scripts.rvdata`, `Data/*.rvdata`)
- `rgss2_rtp` (RMVX RTP root)
- `rgss1_game_project` (clean RMXP template project with `Game.exe`, `Game.ini`, `RGSS104E.dll` or `RGSS102J.dll`, `Data/Scripts.rxdata`, `Data/*.rxdata`)
- `rgss1_rtp` (RMXP RTP root)

### 1.3 Immediate Smoke Check on Windows
1. Pull latest `main` (and merge/rebase PR #1 `docs/init-deep` if desired).
2. Confirm existing RGSS3 baseline is green before touching runtime code:
   ```powershell
   dotnet restore RGSS-Godot.csproj && dotnet build RGSS-Godot.csproj --no-restore
   godot --headless --path . -s tools/run_tests.gd
   python tools/check_test_paths.py
   ```
3. Run `tools/extract_scripts.py` (extended for `.rvdata` and `.rxdata`) locally into git-ignored `docs/rmvx-scripts/` and `docs/rmxp-scripts/` for inspecting stock scripts.

---

## 2. Target Architecture: Single Host + Versioned RGSS Profile

Keep one Godot 4.6.1 Mono runtime and one `Unity::*` native binding layer, parameterized by an explicit runtime profile (`RgssVersion`: `Rgss1`, `Rgss2`, `Rgss3`):

| Concern | RGSS3 (existing) | RGSS2 (RMVX) | RGSS1 (RMXP) |
|---|---|---|---|
| Resolution (default) | `544 x 416` | `544 x 416` | `640 x 480` |
| Frame rate (default) | `60` FPS | `60` FPS | `40` FPS |
| Scripts archive | `Data/Scripts.rvdata2` | `Data/Scripts.rvdata` | `Data/Scripts.rxdata` |
| Save files | `Save*.rvdata2` | `Save*.rvdata` | `Save*.rxdata` |
| Main entry model | `rgss_main { ... }` callback | Direct `Main` loop (`$scene.main while $scene`) | Direct `Main` loop (`$scene.main while $scene`) |
| Reset exception | `RGSSReset` | `Reset` | `Reset` |
| Ruby host lineage | Ruby 1.9.2 | Ruby 1.8.1 | Ruby 1.8.1 |
| Windowskin layout | `128 x 128` (tone, padding, openness, arrows) | `128 x 128` (fixed padding 16, `Window.new(viewport=nil)`, `openness`) | `192 x 128` (`stretch`, `Window.new(viewport=nil)`, different opacity math) |
| Tilemap architecture | 9 bitmaps (`A1..A5`, `B..E`), `flags`, 2 layers (`0`/`200`) | 9 bitmaps (`A1..A5`, `B..E`), `passages`, 2 layers (`0`/`200`) | 1 `tileset` + 7 `autotiles[0..6]` (`96x128`, 4-frame), `priorities` (0..5 dynamic Z rows) |
| `RPG::*` library | 45 Marshal PODs (`RGSS/rpg/`) | VX `RPG::*` PODs (`RGSS/rgss2/rpg/`) | XP `RPG::*` PODs + `RPG::Cache`, `RPG::Sprite`, `RPG::Weather` (`RGSS/rgss1/rpg/`) |
| Default Font | `VL Gothic` / `nsimsun`, size 24, `outline=true`, `shadow=false` | `UmePlus Gothic` / `VL Gothic` / locale default, size 20, `shadow=true`, no `outline` | `Arial` / `MS P Gothic`, size 22, no `outline`, no `shadow` |

### Key Architectural Rules
- **Zero regression on RGSS3**: Default behavior when `rgss_version` is omitted and `Scripts.rvdata2` is present remains byte-for-byte compatible with current RGSS3 behavior.
- **No duplicate host binaries**: Reuse the existing mruby 4.0 host + 4 native gems (`marshal`, `glob`, `regexp`, `zlib`) and `Unity::*` namespace.
- **Keep `Graphics.update` as the single cooperative `Fiber.yield` frame barrier**: Works identically for RGSS1/RGSS2 direct `Main` loops and RGSS3 `rgss_main` callbacks.

---

## 3. Phased Execution Plan

### Phase 0: Multi-Version Runtime Foundation & Tooling Prep
**Objective:** Make version, resolution, frame rate, script loading, and differential fixture tooling version-aware without changing RGSS3 semantics.

1. **Version Detection & Config (`Scripts/GlobalConfig.cs`, `Scripts/RMProjectPath.cs`, `Scripts/UnityModule.cs`)**
   - Add optional `rgss_version` (`"auto"` | `"rgss1"` | `"rgss2"` | `"rgss3"`) to `rm_conf.json` / `GlobalConfig`.
   - Implement `"auto"` detection from `Game.ini` (`Scripts=` / `Library=RGSS1*`/`RGSS2*`/`RGSS3*`) and fallback file presence (`Data/Scripts.rvdata2` -> `rgss3`, `Data/Scripts.rvdata` -> `rgss2`, `Data/Scripts.rxdata` -> `rgss1`).
   - Expose `Unity.rgss_version` (`1`, `2`, `3`) and `Unity.scripts_path` to Ruby.
   - Generalize default viewport size & `Engine.MaxFps` initialization in `GameManager.cs` and `GameRenderManager.cs` from the active version profile (`640x480@40` for RGSS1, `544x416@60` for RGSS2/RGSS3), while honoring explicit `Graphics.resize_screen` / `Graphics.frame_rate=`.
2. **Script Directory Layout (`RGSS/`)**
   - Keep `RGSS/main.rb` as the unified bootstrap, branching cleanly on `Unity.rgss_version`:
     - Shared primitives stay in `RGSS/` (`color.rb`, `tone.rb`, `rect.rb`, `table.rb`, `bitmap.rb`, `sprite.rb`, `plane.rb`, `viewport.rb`, `audio.rb`, `input.rb`, `graphics.rb`, `resource_lifecycle.rb`, `type_check_util.rb`, `ext/`).
     - Version-specific data/compat layers live in `RGSS/rgss1/`, `RGSS/rgss2/`, `RGSS/rgss3/` (keep `RGSS/rpg/` for RGSS3 or route `Unity.run_rmva_scripts` by version so existing RGSS3 paths never break).
   - Fix `UnityModule.RegisterRmvaScript` (and script decoding) to handle **non-UTF-8 script encodings** common in RMXP/RMVX (`Shift_JIS` / `CP932`, `GBK`, `UTF-8` with/without BOM) cleanly before compiling in mruby.
3. **Differential Fixture Harness (`tools/prepare_original_fixture.rb`, `tools/test_paths.*`, `tools/run_tests.gd`)**
   - Extend `tools/prepare_original_fixture.rb` with `--rgss1` and `--rgss2` modes:
     - Reads `Game.ini` `Library=` and `Scripts=` (`Data\Scripts.rxdata` / `Data\Scripts.rvdata` / `Data\Scripts.rvdata2`).
     - Supports `--stock-scripts` for all three versions (stripping `Main` and appending probe).
   - Add `tools/run_tests.gd` suite flags `--rgss2` and `--rgss1` (keeping default headless + `--rendered` RGSS3 runs untouched).
   - Create `docs/compatibility/rgss2-api-inventory.md` and `docs/compatibility/rgss1-api-inventory.md` from the converted CHM references.

**Phase 0 Exit Gate:**
- `dotnet build RGSS-Godot.csproj --no-restore` passes.
- All 22 existing headless RGSS3 contracts + `--rendered` pass with zero regressions.
- `prepare_original_fixture.rb --rgss2` and `--rgss1` successfully launch clean probes on Windows original `Game.exe` and capture TSV output.

---

### Phase 1: RGSS2 (RPG Maker VX) Support
**Objective:** Full compatibility for stock RMVX template projects and measured RGSS2 API parity. (Fastest win; validates multi-version architecture and Ruby 1.8 shims.)

1. **Ruby 1.8 Compatibility Shim (`RGSS/ruby18_compat.rb`)**
   - Shared by RGSS2 and RGSS1; loaded before game scripts only when `Unity.rgss_version <= 2`.
   - Cover verified Ruby 1.8 vs mruby 4.0 divergences observed in stock RMVX/RMXP scripts:
     - `Reset` exception class (`class Reset < Exception; end`) wired to F12 reset check in `Graphics.update` (raising `Reset` instead of `RGSSReset` in RGSS1/2).
     - Legacy aliases/methods used by 1.8 scripts (`Hash#index`, `Array#nitems`, `Object#type` if needed, `String#[]` integer-indexing edge cases audited against actual stock scripts—avoid breaking UTF-8 string methods blindly).
     - `Kernel.load_data` / `Kernel.save_data` path resolution for RMVX project root + RTP fallback.
     - Direct `Main` loop execution: `main_fiber` executes game scripts directly (without requiring `rgss_main`), wrapping F12 `Reset` retry cleanly when `Main` handles or re-raises `Reset`.
2. **RMVX `RPG::*` Data Classes (`RGSS/rgss2/rpg/`)**
   - Generate all VX `RPG::*` classes from `docs/rgss2-reference/` (diffing every field and default against the official reference + original Marshal round-trip probe).
   - Verify loading every `Data/*.rvdata` file from a clean RMVX project (`Actors`, `Classes`, `Skills`, `Items`, `Weapons`, `Armors`, `Enemies`, `Troops`, `States`, `Animations`, `CommonEvents`, `System`, `Areas`, `MapInfos`, `Map001`).
3. **RGSS2 Built-in API Deltas**
   - **`Window` (`RGSS/window.rb`, `Scripts/RubyClasses/Window.cs`, `Scripts/GameRenderManager.cs`)**:
     - Support `Window.new(viewport = nil)` signature in RGSS2 mode (uses existing `Unity::Window.new_with_viewport`), fixed padding (`16`), `back_opacity = 200` (verify against original `RGSS202*.dll`), `openness`, `cursor_rect`, `contents`, `windowskin` (`128x128`).
     - Verify whether VX window background/border/cursor rendering has any subtle pixel/alpha delta vs VX Ace via original `.rgba` capture.
   - **`Tilemap` (`RGSS/tilemap.rb`, `Scripts/RubyClasses/Tilemap.cs`, `Scripts/GameRenderManager.cs`, `Scripts/TilemapRenderer.cs`)**:
     - Expose `tilemap.passages` (VX uses `passages` table instead of `flags`; verify exact bitmasks for star/over-player `0x10`, table/counter `0x80`, and shadow/autotile animation timing against original `RGSS202*.dll`).
     - Reuse existing A1–A5/B–E compositing path with any measured VX tile-id / shadow-bit adjustments.
   - **`Font` (`RGSS/font.rb`, `Scripts/RubyClasses/Font.cs`, `Scripts/RubyClasses/Bitmap.cs`)**:
     - Set RGSS2 defaults (`default_size = 20`, `default_shadow = true`, `outline` disabled).
     - Verify text metrics and shadow rendering against original `RGSS202*.dll` captures.
   - **`Audio` / `Graphics` / `Sprite` / `Viewport` / `Bitmap` / `Input`**:
     - Audit every method signature, default argument, and clamping behavior against `RGSS202*.dll` probes (`value_semantics`, `resource_lifecycle`, `graphics_transition`, `audio`, `input`).
4. **RMVX Stock Compatibility Patch (`RGSS/rgss2/patch_rmvx.rb`)**
   - Mirror `patch_rmva.rb` minimally: project-first + RTP fallback for `Cache.load_bitmap` and `Audio.*`, save path routing (`Save*.rvdata`), MRI `Array#sort`/`sort!` float comparator shim.
5. **RGSS2 Differential Fixtures & Contracts (`tests/rgss2/`, `tests/fixtures/rgss2/`)**
   - Capture original `RGSS202*.dll` baselines (`*_original.tsv`, `.rgba`) on Windows and add SceneTree contracts:
     - `test_rgss2_api.gd` (value semantics, resource lifecycle, Window/Tilemap/Font signatures)
     - `test_rgss2_rpg_database.gd` (all `Data/*.rvdata` load + field/default parity)
     - `test_rgss2_tilemap_render.gd` (A1–A5/B–E + `passages` occlusion/animation pixel hash)
     - `test_rgss2_window_render.gd` (128x128 VX windowskin, opacity, openness, cursor)
     - `test_rgss2_stock_flow.gd` (Title -> New Game -> Map move -> Menu -> Save/Load -> Battle -> F12 Reset)

**Phase 1 Exit Gate:**
- Clean RMVX template project runs Title -> Map -> Menu -> Save/Load -> Battle -> F12 Reset cleanly.
- All `tests/rgss2/` contracts pass against frozen `RGSS202*.dll` baselines.
- Existing RGSS3 suite stays 100% green.

---

### Phase 2: RGSS1 (RPG Maker XP) Support
**Objective:** Full compatibility for stock RMXP template projects and measured RGSS1 API/rendering parity.

1. **640x480 & 40 FPS Host Profile (`GameManager.cs`, `GameRenderManager.cs`, `Graphics.cs`)**
   - Boot RGSS1 projects at `640 x 480` native render size and `40` FPS default `Graphics.frame_rate`.
   - Verify `Graphics.transition` (default 8 frames in RGSS1), `Graphics.freeze`, `Graphics.frame_reset`, and `Graphics.frame_count` against `RGSS104*.dll`.
2. **RMXP `RPG::*` Standard Library (`RGSS/rgss1/rpg/`)**
   - Implement all RMXP Marshal PODs from `docs/rgss1-reference/` (`Actor`, `Class`, `Skill`, `Item`, `Weapon`, `Armor`, `Enemy`, `Troop`, `State`, `Animation`, `Tileset`, `CommonEvent`, `System`, `Event`, `Map`, `MapInfo`, `MoveRoute`, `MoveCommand`, `AudioFile`, etc.).
   - Implement the 3 runtime classes built into RMXP's `RPG` module (not present in VX/VXAce):
     - `RPG::Cache` (project-first + RTP fallback via non-raising `Unity::Bitmap.file_exists?`, hue cache, `title`, `gameover`, `battleback`, `battler`, `character`, `fog`, `icon`, `panorama`, `picture`, `tileset`, `autotile`, `windowskin`, `animation`).
     - `RPG::Sprite` (animation frames, loop_animation, damage popups, whiten/blink/appear/escape/collapse effects).
     - `RPG::Weather` (rain/storm/snow particle sprites).
3. **RGSS1 Dedicated Tilemap Renderer (`Scripts/TilemapRendererXp.cs` + `GameRenderManager.cs` + `TilemapData.cs`)**
   - **Data model additions**:
     - `Tilemap#tileset` (single 256px-wide arbitrary-height `Bitmap`),
     - `Tilemap#autotiles` (7-slot proxy array `autotiles[0..6]`, each `96x128` or `384x128` 4-frame strip; single-frame `32x32` / `96x128` supported),
     - `Tilemap#priorities` (1D `Table` with priority values `0..5`),
     - `Tilemap#map_data` (3-layer `Table`: tile ID `0` = empty, `48..383` = autotiles `0..6` with 48 shape variants each, `>= 384` = regular tileset index `(id - 384)` at 8 tiles/row),
     - `Tilemap#flash_data`, `ox`, `oy`, `visible`, `viewport`.
   - **Rendering architecture**:
     - Implement XP 48-shape autotile quadrant lookup table (distinct from VX/VXAce's A1–A4 layout) and 16-frame autotile animation cadence (verify exact frame cadence against `RGSS104*.dll`).
     - **Dynamic Z-priority layering (core XP invariant)**: Priority `0` renders on the ground layer (`z = 0`). Priority `1..5` tiles render at `z = (tile_y * 32 - oy) + priority * 32 + 32` (verify exact formula against `RGSS104*.dll`!), so tall tiles (trees, roofs, bridges) properly interleave with character sprites (`sprite.z = screen_y`). Implement via per-priority row slices or row-grouped CanvasItems inside the viewport's layer without adding extra `BackBufferCopy` nodes.
4. **RGSS1 192x128 Windowskin Renderer (`Scripts/GameRenderManager.cs`, `Shaders/WindowXp*.gdshader`, `WindowData.cs`, `RGSS/window.rb`)**
   - Add `Window#stretch` property (default `true`; stretches `0,0,128,128` background when `true`, tiles it when `false`).
   - Implement XP `192 x 128` Windowskin region slicing:
     - Background: `(0, 0, 128, 128)` inset by 2px inside border;
     - Border (9-slice 16px corners/edges) + scroll arrows: `(128, 0, 64, 64)`;
     - Cursor (9-slice): `(128, 64, 32, 32)`;
     - Pause animation (4 frames of 16x16): `(160, 64, 32, 32)`.
   - Match RGSS1 opacity composition (`opacity`, `back_opacity`, `contents_opacity`) and `Window.new(viewport = nil)` defaults (`back_opacity = 255`, padding 16) against original `RGSS104*.dll` `.rgba` captures.
5. **RGSS1 Built-in API Deltas**
   - **`Font`**: default size 22, `outline = false`, `shadow = false`, no `out_color`, default color white.
   - **`Bitmap` / `Sprite` / `Plane` / `Viewport` / `Audio` / `Input`**:
     - `Bitmap#draw_text` clipping/alignment/color parity, `Bitmap#hue_change`, `Bitmap#fill_rect`, `Bitmap#blt`/`stretch_blt`.
     - `Sprite#blend_type`, `bush_depth`, `color`, `tone`, `flash`, `mirror`, `angle`, `zoom_x`/`zoom_y`.
     - `Input` key mapping and repeat cadence verification (verify if XP repeat cadence differs from VX Ace's 23/6 frames at 40 FPS!).
     - Audio format support: XP heavily uses `.mid`, `.ogg`, `.wav`, `.mp3`, `.wma` (reuse existing `GameAudioManager` + `GameMidiPlayer` + bundled `ffmpeg`).
6. **RGSS1 Stock Compatibility Patch (`RGSS/rgss1/patch_rmxp.rb`)**
   - Save file routing (`Save*.rxdata`), Audio project+RTP fallback, MRI `Array#sort`/`sort!` comparator shim, Ruby 1.8 edge fixes discovered during template playthrough.
7. **RGSS1 Differential Fixtures & Contracts (`tests/rgss1/`, `tests/fixtures/rgss1/`)**
   - Capture original `RGSS104*.dll` baselines (`*_original.tsv`, `.rgba`) on Windows and add SceneTree contracts:
     - `test_rgss1_api.gd` (value semantics, lifecycle, `Reset`, `Input` repeat cadence at 40 FPS)
     - `test_rgss1_rpg_database.gd` (all `Data/*.rxdata` load + `RPG::Cache`/`Sprite`/`Weather`)
     - `test_rgss1_tilemap_render.gd` (single tileset + 7 autotiles + priority 0..5 sprite Z-interleaving pixel hash)
     - `test_rgss1_window_render.gd` (192x128 skin, `stretch` true/false, opacity formulas, cursor, pause)
     - `test_rgss1_stock_flow.gd` (Title -> New Game -> Map -> Event -> Menu -> Save/Load -> Battle -> F12 Reset)

**Phase 2 Exit Gate:**
- Clean RMXP template project runs Title -> Map -> Event -> Menu -> Save/Load -> Battle -> F12 Reset cleanly at 640x480 @ 40 FPS.
- All `tests/rgss1/` contracts pass against frozen `RGSS104*.dll` baselines.
- RGSS2 and RGSS3 suites remain 100% green.

---

### Phase 3 (Optional Follow-Up): Packaged Games & Ecosystem Hardening
Scope only after Phases 0–2 are accepted:
1. **Encrypted Archive VFS (`RGSSAD` v1 / `RGSS2A` v1 / `RGSS3A` v3)**
   - Implement a read-only archive reader in C# (`Scripts/RgssArchiveVfs.cs`) hooked into `RMProjectPath`, `load_data`, `Bitmap.new`, and `GameAudioManager`, with unit tests using synthetic test archives.
2. **Cross-Platform Parity (macOS / Linux)**
   - Re-run `--rgss2` and `--rgss1` suites on macOS Apple Silicon and Linux x86-64; update `docs/compatibility/current-status.md`.
3. **Common Third-Party Script Probes**
   - Validate representative Ruby 1.8 compatibility patterns and clearly document `Win32API` boundary/non-goals (or minimal shims for common calls like `GetKeyState` / `FindWindow`).

---

## 4. Suggested Resume Prompt When Switching to Windows

When resuming on Windows, simply share the paths (or update `.test-paths.local.json`) for:
1. `RPGVX.chm` and `RPGXP.chm`
2. Clean RMVX and RMXP template project folders + RTP folders

First concrete actions on resume:
1. Convert `RPGVX.chm` -> `docs/rgss2-reference/` and `RPGXP.chm` -> `docs/rgss1-reference/`.
2. Execute **Phase 0** (version profile + `prepare_original_fixture.rb` `--rgss2`/`--rgss1`) and confirm RGSS3 regression suite passes.
3. Capture first `RGSS202*.dll` probes and start **Phase 1 (RGSS2)**.
