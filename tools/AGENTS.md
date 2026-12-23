# VERIFICATION, TEST-PATH, AND BUILD TOOLS

## OVERVIEW
Contract suite runner, 5 synchronized `.test-paths.local.json` loaders, syntax/path hygiene gates, and platform experiment harnesses; score 13 (distinct tooling domain).

## WHERE TO LOOK
| Task | Location | Notes |
|------|----------|-------|
| Suite runner | `run_tests.gd` | Executes `HEADLESS_TESTS`, `RENDERED_TESTS`, `WINDOWS_FONT_TESTS`, `EVENT_TESTS`; supports `--start-at=N` |
| Test-path loaders | `test_paths.{gd,ps1,rb,sh,py}` | Mirror loaders for `.test-paths.local.json` / `RGSS_TEST_PATHS_FILE` |
| Original fixture builder | `prepare_original_fixture.rb` | Copies `Game.exe` + `RGSS300.dll` + probe script into isolated `Scripts.rvdata2` |
| Hygiene gates | `check_submission.ps1`, `check_test_paths.py` | Syntax-checks all `.ps1`/`.sh`; rejects literal machine paths |
| Golden image diff | `golden_diff.gd` | Viewport capture (`--golden`) and RGBA8 diff (`--compare`, `GOLDEN_DIFF:PASS/FAIL`) |
| Compiler rebuild & ABI | `defined-compiler/AGENTS.md` | Modified mruby 4.0.0 source archive, patches, 77-row oracle, ABI probes |
| Audio capture probes | `audio-loopback/`, `se-original-capture/` | Windows WASAPI (`Program.cs.txt` + NAudio) and DirectShow SE signal analyzers |
| Reference extractors | `chm2md.py`, `extract_scripts.py` | Regenerate `docs/rgss-reference` and `docs/rmva-scripts/` |

## CONVENTIONS
- Keep all five `test_paths.*` loaders behaviorally identical: honor `RGSS_TEST_PATHS_FILE`, strip UTF-8 BOM, resolve relative paths from the config file's directory, and fail naming missing key + config path.
- Verifiers emit uppercase sentinel markers (`*_PASS` / `*_FAIL`) and exit non-zero on failure; `run_tests.gd` requires exit 0, marker match, and zero `ERROR: FATAL:` / `ERROR: Leaked unsafe reference` lines.
- Godot tools extend `SceneTree` and parse `OS.get_cmdline_user_args()`; Bash scripts use `set -euo pipefail`; PowerShell scripts use `$ErrorActionPreference = 'Stop'`.
- Write test evidence to `.omo/evidence/...` and scratch fixtures to `.omo/compatibility-run-tmp/<name>`.
- Export presets (`linux_export_presets.cfg`, `macos_export_presets.cfg`) exclude `.test-paths.local.json`, `.omo/*`, `tests/*`, `tools/*`.

## ANTI-PATTERNS
- **NEVER write into the configured `game_project`** or run `prepare_original_fixture.rb` against an existing destination directory.
- **NEVER hardcode machine paths** (`C:\...`, `/Users/<name>`, `Voicemeeter Out`) in `tests/` or `tools/` (`check_test_paths.py` fails); **NEVER `git add -f` `.test-paths.local.json`**.
- **DO NOT treat `run_linux_*`, `prepare_macos_*`, or older build scripts as clean-clone entrypoints**: `README.md` marks them as recorded experiment harnesses requiring prebuilt `.omo/evidence` or container images.
- **DO NOT edit `Program.cs.txt` as a capture or rename it**: `audio-loopback/AudioLoopback.csproj` explicitly compiles it with `EnableDefaultCompileItems=false`.
- **DO NOT run `chmod`less Linux exports**: Godot copies bundled `ffmpeg` as `0644`, so Linux release scripts must `chmod 755` before playback verification.
- **DO NOT delete** raw logs, captures, or licensed local game/RTP directories during submission cleanup.

## COMMANDS
```sh
godot --headless --path . -s tools/run_tests.gd        # Run headless contracts
python tools/check_test_paths.py                       # Scan for literal paths
pwsh -File tools/check_submission.ps1                  # Syntax check .ps1/.sh
```
