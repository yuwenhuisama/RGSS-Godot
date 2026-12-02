# RGSS300 COMPATIBILITY FIXTURES

## OVERVIEW
144 dual-mode `*_reference.rb` probes, 29 frozen `*_original.tsv` captures, 47 `.rgba` golden frames, synthetic media, and shared `TestPaths` Ruby resolver; score 11 (distinct test-oracle corpus).

## WHERE TO LOOK
| Task | Location | Notes |
|------|----------|-------|
| Shared Ruby path resolver | `test_paths.rb` | Defines `TestPaths` (`repo`, `fixture`, `game`, `rtp`, `output`); prepended by `TestPaths.ruby_setup()` |
| Provenance & licensing | `README.md` | Ground-truth retention policy, DB hashes, third-party SHA256 |
| Synthetic audio inputs | `audio/` | `tone.{wav,ogg,mp3,wma}`, `loop-tagged.ogg` (~0.5s 440Hz); `tone.wma` has no `.import` |
| Font/text pixel tables | `rgss300-font-styles/`, `rgss300-text-layout/` | Raw row-major RGBA golden frames (`35` + `12` `.rgba` files) |
| Third-party corpus | `third_party/Ace_Core_Engine.rb` | Unmodified Yanfly Ace Core Engine v1.09 (1,002 lines) |
| Dense traces (>1k lines) | `dense_map_original.tsv`, `cursor_tail_original.tsv` | Frozen RGSS300 trace dumps (3,002 and 1,891 lines) |

## CONVENTIONS
- **Dual-artifact contract**: `<topic>_reference.rb` runs on both original `RGSS300.dll` (`prepare_original_fixture.rb`) and Godot; `<topic>_original.tsv` holds the frozen RGSS300 output it must match.
- Host branches gate on `$<topic>_host` or `$rgss_compat_output` and write `<name>_reference.tsv` (or `.rgba`) into `$rgss_compat_output`.
- Normalize Windows backslashes and CRLF (`tr('\\', '/')`, `.replace("\r\n", "\n")`); numeric assertions expect Ruby 1.9.2 formatting (`%.9f`, `to_i` truncation).
- Keep committed `.import` and `.uid` sidecars (`loop-tagged.ogg.import` intentionally sets `loop=false`; runtime tests loop tags).

## ANTI-PATTERNS
- **NEVER regenerate `*_original.tsv`, `.rgba`, or font/text tables to make a host test pass**; they are ground truth from original `RGSS300.dll`.
- **NEVER edit `third_party/Ace_Core_Engine.rb`** (SHA256 `71b90cbe...fdd6e2` pinned by `test_third_party_core.gd`).
- **NEVER hardcode workstation paths in new probes** (existing original-only capture branches are grandfathered per `README.md`); always call `TestPaths.fixture/game/rtp/output`.
- **NEVER rename fixtures** without updating `tests/*.gd`, `tools/*.sh`, and `docs/compatibility/*.md` callers.
- **Avoid typos in `$<topic>_host` globals**: undefined Ruby globals evaluate falsy and silently take the original-capture `exit` path.

## COMMANDS
```sh
ruby ../tools/test_path_contract.rb                 # Verify TestPaths parity
ruby ../tools/create_midi_fixture.rb                # Regenerate synthetic MIDI inputs
ruby ../tools/update_movie_observe_fixture.rb       # Update movie-observe fixture
```
