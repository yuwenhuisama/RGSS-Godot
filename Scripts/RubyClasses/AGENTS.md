# RUBY-CSHARP BINDINGS (`Unity::*`)

## OVERVIEW
mruby class/module bindings and `*Data : RubyData` native payloads (20 `.cs` files, 3,866 LOC; score 17, high symbol/export density).

## WHERE TO LOOK
| Task | Location | Notes |
|------|----------|-------|
| Fiber pump, reset & RMVA script loader | `UnityModule.cs` (in `Scripts/`) | `[RbModule("Unity")]`; `register_rmva_script`, `run_rmva_scripts` |
| Graphics fade/freeze/transition/movie | `Graphics.cs` (in `Scripts/`) | `[RbModule("Graphics", "Unity")]` |
| Audio & Input modules | `Audio.cs`, `Input.cs` | `[RbModule(..., "Unity")]` forwarding to `GameAudioManager` / `InputStateRecorder` |
| Pixel & text surface | `Bitmap.cs`, `BitmapData.cs`, `Font.cs`, `FontMetrics.cs` | 24 methods; CPU `DrawText`/`HueChange`/`Blur`/`RadialBlur`, `gdi32` metrics on Windows |
| Scene graph drawables | `Sprite.cs`, `Window.cs`, `Viewport.cs`, `Plane.cs`, `Tilemap.cs` | Each paired with `*Data.cs`; 53 methods on `Sprite`, 52 on `Window` |
| Value types & grid | `Color.cs`, `Tone.cs`, `Rect.cs`, `Table.cs` | `*Data` classes + `Create*` helpers via `RubyScriptManager.GetClassUnderUnityModule` |

## CONVENTIONS
- Each RGSS type is a `static class` with `[RbClass("Name","Object","Unity")]` or `[RbModule("Name","Unity")]`; bound methods are `static RbValue M(RbState, RbValue self, ...)` with `[RbClassMethod]` / `[RbInstanceMethod]` / `[RbModuleMethod]`.
- C# overloads are split into explicitly named Ruby methods (`new_wh`, `new_filename`, `new_with_viewport`, `new_xywh`, `new_xyz`) — no overload dispatch in the binder.
- Managed state lives in `*Data : RubyData` (`Scripts/RubyExtension.cs`, `RGSSUnity.RubyClasses` namespace); retrieve via `GetRDataObject<T>()`, construct via `cls.NewObjectWithRData(data)`. Bitmap payloads use `RDataName + "Bitmap"` with a native finalizer (`ReleaseResources`).
- Optional Ruby arguments use `params RbValue[] args`; required arity uses `RbHelper.MRB_ARGS_REQ(n)` when registered manually.
- Game text must decode explicitly as UTF-8; avoid `RbValue.ToStringUnchecked()` for game-visible text (`Bitmap.DrawText`).
- Commit `.cs.uid` sidecars alongside every new `.cs` file.

## ANTI-PATTERNS
- **NEVER route `Bitmap#dispose` / `disposed?` through `GetBitmapData`** — it throws on disposed bitmaps; double `dispose` MUST be an idempotent no-op (RMVA caches disposed bitmaps and queries `disposed?` later).
- **NEVER replace `ViewportData`'s live `RectData` in `Viewport#rect=`** — mutate `X`/`Y`/`Width`/`Height` in place so existing `viewport.rect` Ruby references remain wired.
- **Table `resize` MUST copy by `(x,y,z)` coordinate with per-axis strides**; out-of-range writes are silent no-ops, never row roll-over.
- **Do NOT depend on Ruby `rescue` catching `state.RaiseRGSSError`** across the mruby→C# boundary; provide non-raising probes like `Bitmap.file_exists?`.
- **Every `dispose` must null managed references** (`Bitmap`, `Sprite`, `Window`, `Plane`, `Tilemap`) and unregister from `GameRenderManager`.

Scope: covers `Unity::*` C# bindings and `*Data` payloads (see parent `Scripts/AGENTS.md` for runtime managers).
