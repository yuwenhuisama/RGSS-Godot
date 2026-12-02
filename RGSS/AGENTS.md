# RUBY RGSS3 WRAPPERS AND RMVA DATA

## OVERVIEW
Ruby bootstrap, compatibility patches, and Marshal data classes (21 `.rb` files, ~2,062 LOC; score 18, distinct domain, updated from existing).

## WHERE TO LOOK
| Task | Location | Contract |
|------|----------|----------|
| Entry and built-in load order | `main.rb` | Publishes `Kernel.eval`, requires builtins, constructs main fiber, runs scripts |
| Callback and data IO | `kernel.rb` | `rgss_main`, `rgss_stop`, reset retry, Marshal `load_data`/`save_data` |
| Frame barrier and waits | `graphics.rb` | Native update, reset check, then one `Fiber.yield` |
| Stock-script compatibility | `patch_rmva.rb` | `SceneManager`, `DataManager`/`Audio` RMProject/RTP reroute, MRI `Array#sort` |
| Disposed resource guards | `resource_lifecycle.rb` | Wraps public instance methods of six resource classes |
| Argument checks | `type_check_util.rb` | Ruby `TypeError`/`ArgumentError` before native boundary |
| Native gem shims | `ext/` | `dir_glob.rb` (428 lines), `dir.rb`, `onig_regexp.rb` (`String`/Regexp shims) |
| Serialized RPG objects | `rpg/` | 45 Marshal-compatible classes (`event.page.condition.rb` -> `RPG::Event::Page::Condition`) |

## CONVENTIONS
- `main.rb` runs `module Kernel; module_function :eval; end` before loading any game code; damage formulas depend on that exact method entry for caller locals `a`, `b`, `v`.
- `run_scripts` Marshal-loads `RMProject/Data/Scripts.rvdata2`, registers zlib streams, then `Unity.run_rmva_scripts` loads `ext/`, `rpg/`, and game-script procs.
- `patch_rmva` loads after game scripts only when `DataManager`, `Cache`, and `SceneManager` exist.
- Wrappers store the native `Unity::*` handle in `@__handler__`; pass `child.__handler__` across the C# boundary and keep the `Unity::` module name.
- `ResourceLifecycle.guard` wraps `Bitmap`, `Plane`, `Sprite`, `Tilemap`, `Viewport`, `Window` (exempts `initialize`, `dispose`, `disposed?`, `__handler__`, `hash`, `eql?`).
- `Value` types (`Color`, `Tone`, `Rect`, `Table`) implement Marshal `_dump`/`_load`; `rpg/` constructors preserve procedural defaults (`RPG::Class` 8x100 `Table`, `RPG::Tileset` 8192 flags).

## ANTI-PATTERNS
- **Do NOT restore per-callsite `Fiber.yield`** in stock scenes (`Scene_Base`, fades, battle waits): `Graphics.update` is the single frame barrier; double yields halve frame rate.
- **Keep `alias_method` native fallbacks** in `patch_rmva.rb` and `ext/onig_regexp.rb`; `Array#sort`/`sort!` must coerce comparator sign (`__rgss_mri_cmpint__`) for Float comparisons.
- **Do NOT rely on Ruby `rescue` across native callbacks**: `Cache` probes `Unity::Bitmap.file_exists?` before `Bitmap.new`; rescue paths call `Unity.on_top_exception(format_exc_string(e))`.
- **Do NOT "enable" `dir_glob.rb`'s dead `gc[ec_key]` cache** (`ec_key` is always `nil`, `gc` is undefined); brace expansion must not recurse into `.glob` on literal `{`.
- **Do NOT add a third definition** of `frame_rate`/`frame_count`/`brightness` in `graphics.rb` (already defined twice; second wins); note `Sprite::TYPE_CHECK_MAP` is dead (unused).
