# NATIVE MRUBY GEM BUILD

## OVERVIEW
Four xmake extension targets sharing the host mruby ABI; score 7 (retained existing domain guide).

## WHERE TO LOOK
| Directory | Windows DLL | Init export |
|-----------|-------------|-------------|
| `marshal/` | `libmruby_marshal_c_ext_x64.dll` | `mrb_mruby_marshal_c_gem_init` |
| `glob/` | `libmruby_dir_glob_ext_x64.dll` | `mrb_mruby_dir_glob_gem_init` |
| `regexp/` | `libmruby_onig_regexp_ext_x64.dll` | `mrb_mruby_onig_regexp_gem_init` |
| `zlib/` | `libmruby_zlib_ext_x64.dll` | `mrb_mruby_zlib_gem_init` |

## CONVENTIONS
- Root `xmake.lua` includes `glob`, `marshal`, `regexp`, `zlib`; initialize `.gitmodules` forks (`rgss-godot` branch) before native builds.
- `MRUBY_DIR` overrides default `E:/Projects/mruby-for-dotnet/mruby`; headers come from `build/host/include/`.
- `MRB_INT64` and `MRB_UTF8_STRING` are required everywhere; Windows also defines `MRB_USE_DEBUG_HOOK` (verified via `tools/defined-compiler/probe_windows_archive.ps1`).
- Windows links `lib/libmruby_x64.lib` (plus `lib/onigmo_s.lib` for `regexp`) with `lib<ext>_ext_x64.dll`; Linux/macOS omit `lib` prefix and link `mruby_x64` by bare name with `$ORIGIN` / `@loader_path` rpath.
- macOS uses a phony `_ext_x64` target depending on `_ext_universal` (`lipo` over arm64 + x86_64); non-debug lipo expects `release` mode.
- Off-Windows `regexp` compiles the explicit Onigmo source list (never `enc/*.c`, which pulls `mktable.c`); `zlib` compiles `zlib-1.3.1/*.c` with `HAVE_UNISTD_H`.
- Out-of-tree extensions must resolve exception symbols dynamically when host presym tables change (`MRB_ERROR_SYM` -> `mrb_intern_lit` in Marshal's header).

## BUILD
```sh
git submodule update --init --recursive
cd mruby-ext && xmake   # set MRUBY_DIR first on non-default machines
```
- Copy Windows DLLs from `build/windows/x64/<mode>/` to `Plugins/windows/`; see `docs/compatibility/current-status.md` for measured Linux x86-64 / macOS arm64 builds.

## ANTI-PATTERNS
- **Do NOT inline Onigmo on Windows** without `ONIG_EXTERN=extern` — Windows links prebuilt `lib/onigmo_s.lib`.
- **Keep actual DLL/so/dylib basenames, `Scripts/RubyScriptManager.cs` `DllImport` strings, and `_gem_init`/`_gem_final` exports aligned** (`export.def` `LIBRARY` labels are stale/ignored, `EXPORTS` are load-bearing).
- **Keep `MRuby.Library` NuGet `contentFiles` excluded** in `RGSS-Godot.csproj` so `Plugins/<os>/libmruby_x64` is never duplicated (split heap / Adler mismatches).
- **Mirror ABI/platform edits across all four `xmake.lua` files**; never add `mruby-ext/**/*.cs` to C# compilation.
