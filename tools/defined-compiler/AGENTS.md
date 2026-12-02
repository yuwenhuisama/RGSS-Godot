# BOUNDED `defined?` MRUBY COMPILER UNIT

## OVERVIEW
Modified mruby 4.0.0 source archive, 10/12-file compiler patches, 77-row `defined?` + `$~` parity oracle, and pinned Windows/Linux/macOS ABI rebuild harnesses; score 11 (distinct compiler/ABI domain).

## WHERE TO LOOK
| Task | Location | Notes |
|------|----------|-------|
| Recoverable source | `source/mruby-current-source.zip` | 756 files; SHA256 `354d38673ef8775a1f0bda4e2525cfd11321b0279e4d5a04565669cfd6a02783` |
| Windows archive rebuild | `run_windows_archive.ps1` | `-Name <dir>`, `-Resume`, `-SharedOnly`; never deploys production DLLs |
| Windows ABI/ext probe | `probe_windows_archive.ps1`, `extended_host_probe.c` | Asserts offset `18800`, size `18864`, 4 extension DLLs, Ruby/Zlib fixtures |
| Authoritative parity oracle | `defined_yield_super_reference.rb`, `defined_yield_super_original.tsv` | 77-row fixture driven by `tests/test_defined_runtime.gd` |
| Unevaluated semantics suite | `test_defined_semantics.rb` | 65 cases; emits `DEFINED_SEMANTICS_PASS:65` |
| Host build configs | `build_config_{linux,macos,windows_archive}.rb` | Pinned `MRB_CORE`, `MRB_INT64`, `MRB_UTF8_STRING`, `MRB_LIB` (+ debug hook on Win) |
| Compiler diffs | `mruby-4.0.0-defined-compiler.{source,full}.patch` | Reviewable 10-file diff vs 12-file diff with `lex.def` / `y.tab.c` |

## CONVENTIONS
- Pinned host ABI: `offsetof(mrb_state, eStandardError_class) == 18800`, `sizeof(mrb_state) == 18864`, `MRB_METHOD_CACHE_SIZE == 256`; Windows uses `visualcpp` x64 `/MD` with `MRB_USE_DEBUG_HOOK`.
- Every archive rebuild checks `source/mruby-current-source.zip` SHA256 first (`run_windows_archive.ps1`, `tools/build_linux_current_mruby.sh`, `tools/build_macos_native.sh`, `tools/build_linux_shared_host.sh`).
- `$~` is tracked per lexical Ruby frame `(mrb_context*, ci_idx)` and promoted to `REnv*` on `cipop` without altering `mrb_state` or `REnv` layout.
- `defined?` never evaluates arguments, RHS, indices, or `yield`/`super` args (`$runtime_defined_side_effect == 0`, `$defined_ys_side_effects == 0`).

## ANTI-PATTERNS
- **NEVER change `mrb_state` size/offsets** or break `MRB_METHOD_CACHE_SIZE == 256` (breaks all four out-of-tree native extension DLLs).
- **NEVER evaluate operands inside `defined?`** or revert `OP_DEFINED` placement without updating all bytecode/VM assumptions (`.mrb` wire format incompatible).
- **NEVER hand-edit `mruby-4.0.0-defined-compiler.full.patch`** or delete `mruby/vc140.pdb` inside the archive (kept for byte-identical SHA256 provenance).
- **NEVER deploy rebuilt Windows DLLs automatically**: `deploy_verified_host.ps1` is gated on exact 77/77 TSV parity and backs up prior DLLs.
- **DO NOT treat legacy `build_and_verify.ps1` temp-tree scripts as current clean-clone builders**; use `run_windows_archive.ps1` + `probe_windows_archive.ps1`.

## COMMANDS
```sh
pwsh tools/defined-compiler/run_windows_archive.ps1 -Name <run-name>
pwsh tools/defined-compiler/probe_windows_archive.ps1
mruby tools/defined-compiler/test_defined_semantics.rb
bash tools/build_linux_current_mruby.sh    # or tools/build_macos_native.sh
```
