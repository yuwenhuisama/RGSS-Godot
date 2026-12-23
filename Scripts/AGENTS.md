# GODOT ENGINE BRIDGE & RUNTIME MANAGERS

## OVERVIEW
Core C# runtime layer bridging Godot 4.6.1, mruby host/gems, audio, MIDI, input, and RGSS3 rendering (26 `.cs` files, 6,583 LOC; score 15, distinct domain).

## WHERE TO LOOK
| Task | Location | Notes |
|------|----------|-------|
| Boot order & `_Process` pump | `GameManager.cs` | Calls `GlobalConfig`, `GameRenderManager`, `GameAudioManager`, `GameInputManager`, `RubyScriptManager`; F12 reset |
| mruby VM, gems & script load | `RubyScriptManager.cs` | `Ruby.Open`, 4 gem P/Invokes, `NativeLibrary.SetDllImportResolver`, `Protect` + `mrb_open_failure_p` |
| Render compositor & state | `GameRenderManager.cs` | Viewports, sprites, planes, windows, tilemaps, brightness/transition/freeze, rotation/wave |
| Native RGSS `Unity::*` types | `RubyClasses/` | 20 files binding `Unity::Bitmap`..`Unity::Input` + `*Data : RubyData` payloads |
| Audio & WMA decode | `GameAudioManager.cs` | BGM/BGS/ME/SE buses, project-then-RTP probe, `RGSS_FFMPEG_PATH` / `Plugins/<os>/audio/ffmpeg` |
| MIDI playback | `GameMidiPlayer.cs`, `SoftwareMidiOutput.cs` | `winmm.dll` on Windows; MeltySynth 44.1 kHz/512-frame fallback off-Windows |
| Input bindings & recorder | `GameInputManager.cs`, `InputStateRecorder.cs` | 20 `rgss_*` actions, 23/6-frame repeat cadence, dir4/dir8 |
| Settings & Win32 fullscreen | `GameSettings.cs`, `WindowsDisplayMode.cs` | `user://rgss_settings.cfg`, F1/F2/Alt+Enter, Win32 display-mode presenter |
| Kernel, Unity module & paths | `Kernel.cs`, `UnityModule.cs`, `RMProjectPath.cs`, `GlobalConfig.cs` | `Kernel.require` dedup, fiber pump, `RMProject/`, `rm_conf.json` |

## CONVENTIONS
- Namespaces split: boot/mruby host files (`RubyScriptManager`, `Kernel`, `GlobalConfig`, `RMProjectPath`, `BootManager`, `RGSSLogger`) use `RGSSGodot`; engine/bindings use `RGSSUnity`.
- Singleton services (`public static readonly X Instance = new()`) replace Godot autoloads (`GameRenderManager`, `GameAudioManager`, `RubyScriptManager`, `GlobalConfig`, `InputStateRecorder`).
- Godot-derived scripts are `public partial class` with committed `.cs.uid` sidecars; plain services are `sealed` or non-partial.
- Win32 P/Invokes (`user32`, `gdi32`, `winmm`, `kernel32`) are guarded by `OperatingSystem.IsWindows()`.
- `RubyScriptManager` P/Invokes `libmruby_x64` and `libmruby_{marshal_c,dir_glob,onig_regexp,zlib}_ext_x64`; `ConfigureNativeDllPath` resolves `Plugins/<os>/` and `data_<asm>_<os>/Plugins/<os>/`.
- `BootManager.cs` is only a headless smoke-boot node (distinct from `Scenes/Boot.tscn`, which attaches `GameManager.cs`).
- `GameInputManager.ActionTable` is the single source of truth for `rgss_*` actions (stale top comment still says `GameManager.RegisterInputActions`).

## ANTI-PATTERNS
- **Do NOT advance `InputStateRecorder` in `GameManager._Process`** — Ruby's `Input.update` already drives it; a second advance doubles repeat cadence and drops first-press triggers.
- **Do NOT use `AtlasTexture` with `NinePatchRect`** — Godot returns the full atlas RID and bleeds adjacent windowskin pixels; extract sub-regions via `Image.GetRegion()`.
- **Window contents alpha uses `contents_opacity` ONLY**, never window `opacity` (`GameRenderManager.cs`).
- **Freeze immediately after a transition must defer one frame**, or it captures the final dissolve frame (`GameRenderManager.cs`).
- **Audio resolution is project-first, then RTP**, with extension probing (`.ogg`/`.wav`/`.wma`/`.mp3`); never `Path.Combine(rtp, absoluteProjectPath)`.
- **Keep `MRuby.Library >= 0.1.8`** (UTF-8 `LPUTF8Str` marshalling; older versions re-encode to ANSI/GBK) and exclude NuGet `contentFiles` so `Plugins/<os>/libmruby_x64` remains singular.
