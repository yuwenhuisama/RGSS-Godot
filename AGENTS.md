# PROJECT KNOWLEDGE BASE

**Generated:** 2026-12-02T07:06:29.457Z
**Commit:** 7dd0c5b
**Branch:** main

## OVERVIEW
Godot 4.6.1 Mono (.NET 8 / C#) reimplementation of the RPG Maker VX Ace RGSS3 runtime, embedding mruby 4.0 and native C extensions to run `RMProject/Data/Scripts.rvdata2` games at 544x416 @ 60 FPS.

## STRUCTURE
```
RGSS-Godot/
├── Scenes/                  # Single Boot.tscn entry scene (43 test/runner refs)
├── Scripts/                 # C# runtime managers, compositor, audio/MIDI, input -> Scripts/AGENTS.md
│   └── RubyClasses/         # Unity::* mruby bindings & *Data structs -> Scripts/RubyClasses/AGENTS.md
├── RGSS/                    # RGSS3 Ruby wrappers, ext/, rpg/ PODs, shims -> RGSS/AGENTS.md
├── Shaders/                 # 11 canvas_item shaders & blend-mode contract -> Shaders/AGENTS.md
├── mruby-ext/               # 4 xmake C extensions (marshal, glob, regexp, zlib) -> mruby-ext/AGENTS.md
│   ├── regexp/Onigmo/       # Vendored Onigmo regex source
│   └── zlib/zlib-1.3.1/     # Vendored zlib source
├── Plugins/                 # Per-OS native libs (libmruby_x64, 4 gems), ffmpeg, TimGM6mb.sf2
├── addons/gut/              # Vendored GUT Godot test addon (enabled in project.godot)
├── tests/                   # 89 SceneTree contracts + GUT smoke test -> tests/AGENTS.md
│   └── fixtures/            # 144 *_reference.rb probes & frozen RGSS300 baselines -> tests/fixtures/AGENTS.md
├── tools/                   # Unified run_tests.gd, test_paths.* loaders -> tools/AGENTS.md
│   └── defined-compiler/    # Pinned mruby 4.0.0 source & defined?/$~ parity oracle -> tools/defined-compiler/AGENTS.md
├── docs/                    # Compatibility ledger (57/57), render/lifetime specs, CHM-converted rgss-reference/
└── .github/workflows/       # cross-platform.yml (Linux/macOS CI) & audio-decoder.yml (FFmpeg 8.1.3)
```

## WHERE TO LOOK
| Task | Location | Notes |
|------|----------|-------|
| Boot sequence, config, input, audio/MIDI | `Scripts/` | See `Scripts/AGENTS.md`; config via `rm_conf.json` & `user://rgss_settings.cfg` |
| Render compositor, viewports, tilemaps | `Scripts/GameRenderManager.cs` | 1726 LOC; single `CanvasLayer(0)` + `BackBufferCopy` + postprocess `CanvasLayer(1)` |
| `Unity::*` mruby bindings & native payloads | `Scripts/RubyClasses/` | See `Scripts/RubyClasses/AGENTS.md`; 20 files, 114 `[Rb*]` attrs |
| RGSS3 Ruby API, `main.rb`, `patch_rmva.rb` | `RGSS/` | See `RGSS/AGENTS.md`; `ext/` & 45 `rpg/` Marshal PODs |
| Screen/Sprite/Window/Plane shaders | `Shaders/` | See `Shaders/AGENTS.md`; runtime `blend_mix` string substitution |
| Native gem builds (`marshal`, `glob`, `regexp`, `zlib`) | `mruby-ext/` | See `mruby-ext/AGENTS.md`; builds with `xmake` against host mruby ABI |
| Compatibility contracts & reference baselines | `tests/`, `tests/fixtures/` | See `tests/AGENTS.md` & `tests/fixtures/AGENTS.md` |
| Suite runner, machine-local path config, `defined?` | `tools/`, `tools/defined-compiler/` | See `tools/AGENTS.md` & `tools/defined-compiler/AGENTS.md` |
| Acceptance status, API inventory, architecture specs | `docs/compatibility/current-status.md` | 57/57 items / 63/63 checks; see `docs/render-conventions.md`, `docs/lifetime-conventions.md` |
| Japanese RGSS3 / VX Ace canonical reference | `docs/rgss-reference/` | Exported from `RPGVXAce.chm` via `tools/chm2md.py` |

## CODE MAP
| Symbol | Type | Location | Refs | Role |
|--------|------|----------|------|------|
| `GameManager` | C# Node | `Scripts/GameManager.cs` | entry | Initializes subsystems, pumps `UnityModule.Update()` at 60 FPS, handles F12 reset |
| `RubyScriptManager` | C# Class | `Scripts/RubyScriptManager.cs` | 12 | Boots mruby VM, resolves native libs, invokes 4 gem P/Invokes |
| `GameRenderManager` | C# Node | `Scripts/GameRenderManager.cs` | 10 | Manages viewports, sprites, planes, windows, tilemaps, shader loading |
| `UnityModule` | C# Module | `Scripts/UnityModule.cs` | core | `[RbModule("Unity")]` Fiber pump, `Scripts.rvdata2` loader, reset/exit |
| `BitmapData` | C# Class | `Scripts/RubyClasses/Bitmap.cs` | 16 | Primary `RubyData` payload (highest ref centrality across bindings) |
| `GlobalConfig` | C# Class | `Scripts/GlobalConfig.cs` | 11 | Loads `rm_conf.json` (exe-adjacent first); special-cases `run_tests.gd` |
| `RMProjectPath` | C# Class | `Scripts/RMProjectPath.cs` | 9 | Resolves `RMProject/` data/graphics/audio root for runtime & tests |
| `Graphics.update` | Ruby Method | `RGSS/graphics.rb` | core | Single cooperative `Fiber.yield` frame barrier |
| `ResourceLifecycle.guard` | Ruby Helper | `RGSS/resource_lifecycle.rb` | 6 | Wraps 6 Ruby resource classes for deterministic disposal |
| `TestPaths` | GDScript/Ruby | `tools/test_paths.gd`, `tests/fixtures/test_paths.rb` | 98 | Synchronized `.test-paths.local.json` path resolver across 5 languages |

## CONVENTIONS
- **Legacy `Unity::` namespace**: Live mruby module stays `Unity::` (with implemented `Unity::Tilemap`) despite Godot port.
- **macOS `_x64` filenames**: `Plugins/macos/*_x64.dylib` are **arm64** Mach-O binaries kept with `_x64` names to match `DllImport` contracts; Intel macOS is unverified.
- **NuGet asset isolation**: `RGSS-Godot.csproj` requires `ExcludeAssets="contentFiles"` on `MRuby.Library` (0.2.0) plus `<Compile Remove="mruby-ext/**/*.cs" />` and `tools/audio-loopback/**/*.cs` to avoid split mruby heaps (`STATUS_HEAP_CORRUPTION`) and duplicate `AssemblyInfo`.
- **Single-layer rendering**: All RMVA objects share `CanvasLayer(layer=0)` (`z_as_relative=false`, unmapped `z_index` 0..200), one `BackBufferCopy`, then `GraphicsPostprocessLayer(layer=1)`; Sprite effects pack into `_PackedA..D` (`_PackedD.w = 0.0`).
- **mruby GC & delegate pinning**: Free Godot nodes only inside mruby RData release callbacks on main thread; pin delegates via `RbNativeObjectLiveKeeper` and call `GC.KeepAlive(func)` after every `State.Protect`.
- **Machine-local test paths**: Put local paths in git-ignored `.test-paths.local.json` (from `.test-paths.example.json`, or `RGSS_TEST_PATHS_FILE`); keep all 5 `tools/test_paths.{gd,ps1,rb,sh,py}` loaders identical.

## ANTI-PATTERNS (THIS PROJECT)
- **NEVER** commit or hardcode drive letters, `/Users/<name>`, or device names in `tests/` or `tools/` (`tools/check_test_paths.py` fails); **NEVER** `git add -f .test-paths.local.json`.
- **NEVER** regenerate frozen baselines (`tests/fixtures/*_original.{tsv,rgba}`, `tools/defined-compiler/defined_yield_super_original.tsv`) or edit `tests/fixtures/third_party/Ace_Core_Engine.rb`.
- **NEVER** run `--rendered` or `--events` suites with `--headless`, treat headless frames as render proof, or set `fullscreen = true` outside `tests/test_original_fullscreen.gd`.
- **NEVER** dispose Godot nodes in C# finalizers or off-thread `QueueFree()`, log Ruby `rescue` errors via `GD.Print*` instead of `RGSSLogger`, or use `Time.delta` for frame counting.
- **NEVER** infer sprite mirror from negative scale, add per-effect Sprite instance uniforms, or attach one `BackBufferCopy` per viewport/pass.
- **NEVER** silently swallow missing `ffmpeg` for WMA; missing decoder (`RGSS_FFMPEG_PATH` or `Plugins/<os>/audio/ffmpeg[.exe]`) must fail explicitly as unsupported WMA.

## UNIQUE STYLES
- `RGSS/main.rb` runs `module Kernel; module_function :eval; end` before booting game scripts inside the Fiber pump.
- `Scripts/GlobalConfig.cs` reads `rm_conf.json` adjacent to the executable first (`project_path` must point to the parent of `RMProject/`).
- `export_presets.cfg` covers Windows only; Linux/macOS exports swap in `tools/{linux,macos}_export_presets.cfg` and `chmod 755` `ffmpeg` (`0644` after Linux export).
- `tools/audio-loopback/Program.cs.txt` is intentional C# source compiled via `AudioLoopback.csproj`.

## COMMANDS
```bash
dotnet restore RGSS-Godot.csproj && dotnet build RGSS-Godot.csproj --no-restore  # C# build (.NET 8)
godot --headless --path . --quit-after 30                                       # Boot smoke (SCRIPTS_LOADED:OK -> MAIN_LOADED:OK)
godot --headless --path . -s tools/run_tests.gd                                 # 22 headless contracts
godot --path . -s tools/run_tests.gd -- --rendered                              # +10 GPU contracts (add --windows-fonts / --events)
godot --headless --path . -s addons/gut/gut_cmdln.gd -gdir=res://tests/ -gexit  # GUT smoke test (test_sample.gd)
python3 tools/check_test_paths.py                                               # Path/machine-name hygiene gate
git submodule update --init --recursive && cd mruby-ext && xmake                # Rebuild 4 native mruby gems
```

## NOTES
- **Stale doc/comment drift**: `GameInputManager.cs` top comment cites `GameManager.RegisterInputActions` (`GameManager._Ready` calls `GameInputManager.RegisterActions()`); `Shaders/TiledBackgroundShader.gdshader` is dead despite `Shaders/README.md`; `docs/compatibility/api-inventory.md` body tables predate `ViewportShader`/`_PackedA..D`/`Tilemap#@viewport` (read its top increment section & `current-status.md`).
- **Known limits**: `docs/compatibility/current-status.md` excludes Intel Mac, notarization, factory-reset macOS, and guaranteed 60 FPS (Mac soak 55-58 FPS; Linux DX12/Xorg 24-29 FPS). C# build emits 7 retained warnings; `docs/fiber-frame-loop-proposal.md` is an unimplemented proposal.
