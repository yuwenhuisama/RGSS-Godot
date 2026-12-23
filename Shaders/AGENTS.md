# RGSS3 CANVAS SHADERS

## OVERVIEW
Godot `canvas_item` shaders implementing RGSS3 sprite, plane, window, viewport, and fullscreen postprocess effects (11 `.gdshader` files, 548 LOC; score 9, distinct shader/quantization domain).

## WHERE TO LOOK
| Task | Location | Consumer (`Scripts/GameRenderManager.cs`) |
|------|----------|-------------------------------------------|
| Sprite effects & M4 packing | `SpriteShader.gdshader` | `RenderSprite` + `SpriteDataNode.SetBlendType` |
| Plane tiling & blend | `PlaneShader.gdshader` | `RenderPlane` + `GetOrCreatePlaneDrawable` |
| Viewport tone/flash | `ViewportShader.gdshader` | `RegisterViewport` (`ViewportWrapper`) |
| Window layers & clip | `WindowBackgroundShader.gdshader`, `WindowBorderShader.gdshader`, `WindowCursorShader.gdshader`, `WindowPauseShader.gdshader`, `SpriteMaskShader.gdshader` | `RenderWindow` (3×3 nine-slice + alpha mask) |
| Brightness & transitions | `GraphicsPostprocessShader.gdshader`, `TransitionPostprocessShader.gdshader` | `RenderRoot` postprocess / `StartTransition` |
| Dead/unwired shader | `TiledBackgroundShader.gdshader` | Unreferenced in C# (`Shaders/README.md` only) |

## CONVENTIONS
- All shaders use `shader_type canvas_item;` and `render_mode blend_mix, unshaded;` on one line.
- `SpriteShader` and `PlaneShader` switch blend modes via runtime `Code.Replace("blend_mix", ...)` in `GameRenderManager.cs` (`SpriteDataNode.SetBlendType` also rewrites `compose_background` and `COLOR = col;` for add/sub).
- Pixel math preserves 8-bit RGSS quantization (`round(c * 255.0)`, `(alpha + 1.0) / 256.0`, integer luma weights `(77, 150, 29) / 256.0`) instead of smooth float math.
- Fullscreen and background reads sample `SCREEN_UV` with `hint_screen_texture, filter_nearest` (or explicit `textureLod(..., 0.0)`).
- Shared `snake_case` uniforms (`tone`, `mix_color`, `background_texture`) and committed `.gdshader.uid` sidecars.
- `SpriteShader` packs state into instance uniforms `_PackedA.._PackedD`; effect order is fixed (`mirror -> wave -> gray -> tone -> opacity -> color -> bush -> flash`).

## ANTI-PATTERNS
- **NEVER alter or split `render_mode blend_mix, unshaded;`** — runtime string substitution in `GameRenderManager.cs` depends on the literal `blend_mix` (and `compose_background` / `COLOR = col;` in `SpriteShader`).
- **DO NOT sample `TransitionPostprocessShader` textures with local `UV`** — under `viewport` stretch mode (`1088x832` window over `544x416` viewport), local `UV` covers only one quadrant; always use `SCREEN_UV`.
- **DO NOT re-add CPU bitmap shaders** (`FillRect`, `StretchBlt`, `HueChange`, `Blur`, `BitmapClear`, `GradientFillRect`, `RadialBlur`); those live intentionally in `Scripts/RubyClasses/Bitmap.cs`.
- **DO NOT cite `TiledBackgroundShader.gdshader` as an active render path** without wiring it into `GameRenderManager.cs`.
- **DO NOT replace 8-bit byte rounding/flooring with float luma** (`(77, 150, 29) / 256.0`); RGSS color tone/gray parity depends on exact integer truncation.
- **Keep `.gdshader.uid` sidecars committed** next to every `.gdshader` file for Godot resource references.
