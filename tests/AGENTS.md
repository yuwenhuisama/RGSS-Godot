# COMPATIBILITY & CONTRACT TESTS

## OVERVIEW
89 standalone Godot `SceneTree` contracts, 3 reference generators, and 1 GUT smoke test (`test_sample.gd`); score 11 (distinct test-harness domain).

## WHERE TO LOOK
| Task | Location | Notes |
|------|----------|-------|
| Suite aggregator | `../tools/run_tests.gd` | Runs 22 headless, 10 `--rendered`, 5 `--windows-fonts`, 52 `--events` entries |
| Path configuration | `../tools/test_paths.gd` | Preloaded by 74 scripts; reads `.test-paths.local.json` (`RGSS_TEST_PATHS_FILE`) |
| RGSS API unit suite | `test_rgss_api.gd` | Largest (770 lines); 83 inline Ruby assertions across 12 groups |
| `defined?` parity | `test_defined_runtime.gd` | 77-row diff against `../tools/defined-compiler/defined_yield_super_original.tsv` |
| Audio & WMA contract | `test_audio_formats.gd` | Loads `fixtures/audio/tone.*`, RTP fallback, explicit `RGSS_TEST_FFMPEG` |
| Dense map acceptance | `test_dense_map_runtime.gd` | 96 live map events + `--fixture` 3,001-row TSV check (requires GPU) |
| Fullscreen acceptance | `test_original_fullscreen.gd` | Self-test, `--interactive`, and `--legacy-godot-fullscreen` modes |
| Reference generators | `run_*_reference.gd` | Select fixture via user flags (`--styles`, `--layout`, `--text`, `--sprites`) |
| Fixture corpus | `fixtures/AGENTS.md` | 144 `*_reference.rb` probes + frozen `*_original.tsv` / `.rgba` baselines |

## CONVENTIONS
- Every contract except `test_sample.gd` (`GutTest`) and `probe_system_font.gd` `extends SceneTree`, defers `_run()` from `_initialize()`, prints a `*_PASS` / `*_FAIL` marker, and calls `quit(0 if ok else 1)`.
- Ruby assertions drive `res://Scripts/StressDisposeTestDriver.cs` via `RunRuby(code)` (returns `false` on uncaught `raise`).
- TSV comparisons write generated output under `TestPaths.output(...)` (`.omo/evidence/rmva-compatibility/godot/`), normalize `\r\n` to `\n` + `strip_edges()`, and compare against non-empty `fixtures/*_original.tsv`.
- User flags follow `--` (`--ui`, `--from-title`, `--ruby-exit`, `--immediate-free`, `--close`, `--menu-close`, `--render-drain`); frame timing uses `await process_frame` / `RenderingServer.frame_post_draw`.
- Keep `.uid` sidecars committed beside `.gd` files.

## ANTI-PATTERNS
- **Do NOT run GPU/rendered tests `--headless`**: `run_render_reference.gd`, `test_dense_map_runtime.gd`, `test_graphics_snapshot.gd`, `test_map_screen_render.gd`, `test_window_transparency.gd`, and all `--events` scripts require a real renderer.
- **Do NOT `quit()` in the same call stack holding audio streams** (`test_audio_formats.gd`): release refs, pump 6 frames after `Shutdown()`, and `call_deferred("_finish")` to avoid ObjectDB leaks.
- **Do NOT silently skip a configured unavailable WMA decoder** (`AUDIO_WMA_NO_DECODER` must fail), and do NOT add `BGM/Theme1.ogg` into project audio (breaks RTP-fallback precondition).
- **Do NOT rely on `push_error()` alone to fail CI**: `tools/run_tests.gd` checks exit code 0, the exact `*_PASS` token, and absence of `ERROR: FATAL:` / `ERROR: Leaked unsafe reference`.
- **Do NOT share mutable VM state across `test_rgss_api.gd` clusters** or edit `fixtures/third_party/Ace_Core_Engine.rb` (immutable v1.09 corpus).

## COMMANDS
```sh
godot --headless --path . -s tools/run_tests.gd            # 22 headless contracts
godot --path . -s tools/run_tests.gd -- --rendered         # +10 GPU checks
godot --headless --path . -s tests/test_rgss_api.gd        # Single contract
godot --headless --path . -s addons/gut/gut_cmdln.gd -gdir=res://tests/ -gexit
```
