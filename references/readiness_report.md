# agy-image — Readiness Report (release evidence)

Skill version: 2026.12.9
Audit date: 2026-12-09
Previous version: 2026.10.20 (commit `bac10b4`)
Change type: failure-driven revision (SkillOps Studio `evolve`), evidence level E2.
Host for this round: Windows 11, agy 1.5.26 (Nano Banana 3 rollout), Python 3.13, ffmpeg 9.0.1.

## Failures fixed in 2026.12.9 (from eight live NB3 test runs, 2026-12-09)

| ID | Class | Observed | Fix | Control surface |
|----|-------|----------|-----|-----------------|
| G1 | instruction | The 9:16 preset, example 1 and eval `direct-zh-night-portrait` gave 1024x1536, which is 2:3. | Preset and example now 1080x1920 (or 576x1024); eval expectation corrected. | instructions + validation (`SkillDocConsistency` test) |
| G2 | tool_contract | 1344x756 and 756x1344 renders were scaled 1.43x to 1920x1080 / 1080x1920; the JSON read as native detail. | JSON `native` and `upscale`; output contract states them when `upscale` > 1. | deterministic executor + instructions |
| G3 | tool_contract | agy returned an RGBA PNG sticker; the JSON had no alpha field, and a `.jpg` `--out` would drop alpha silently. | JSON `alpha`; warning when the `--out` container drops agy's alpha. | deterministic executor |
| G4 | resource | `agy-cli.md` lacked agy 1.5.26 canvases (1344x756, 756x1344, 864x1152 for 3:4 and 4:5, 1024x1024) and timing (44-66 s vs 2-4 min). | Reference, SKILL.md step 2 and troubleshooting updated. | external context |
| G5 | trigger | Decision boundary excluded all edits, yet a live `--ref` edit translated a poster and left the illustration within 4.8/255. | Scope widened to agy reference-guided edits; Example 4; prompt-guide section; 2 new evals (edit positive, action-object-contrast negative). | instructions + external context + validation |
| G6 | instruction | Stage gate `format` FAIL: top-level `version`, `homepage` not allowed (validator 3.11.0). | Moved to `metadata.version`, `metadata.homepage`, `metadata.openclaw.homepage` (OpenClaw docs list the latter as equivalent). | instructions |

## Commands run and results (2026.12.9)

| Command | Result |
|---------|--------|
| `python scripts/test_agy_image.py` on `bac10b4` with the new tests (regression-first) | 18 PASS, 6 FAIL: the six new tests reproduce G1-G3. |
| `python scripts/test_agy_image.py` (2026.12.9) | **24/24 PASS** (fake agy, no quota). |
| `AGY_IMAGE_SCRIPT=<bac10b4 agy_image.py> python scripts/test_agy_image.py` | 18 PASS, 6 FAIL (the new cases only). |
| Replay of the new header helpers on the real 2026-12-09 brain files | 1344x756 to 1920x1080 upscale 1.43; 756x1344 to 1080x1920 1.43; 864x1152 to 1024x1280 1.19; sticker PNG alpha true; ffmpeg `.jpg` copy alpha false, `.webp` copy alpha true, cropped `.png` alpha true. |
| Live NB3 runs with the 2026.10.20 wrapper (8 images, agy 1.5.26) | All completed, `matched: true`, 43.7-66.1 s each; the evidence behind G1-G5. Not re-run on 2026.12.9: the change is post-processing only (no run, recovery or prompt-composition change), so the release policy's live smoke condition is not met. |
| SkillOps `stage_gate.py --stage evolve --require-security` on `bac10b4` (baseline) | FAIL: `format` (top-level `version`, `homepage`). |
| SkillOps `stage_gate.py --stage evolve --require-security` (2026.12.9) | PASS |
| SkillOps `release_gate.py --stage publish` (2026.12.9) | PASS |

Gate details (2026.12.9, validator 3.11.0): format, package_file_budget (42 of 100
files), skill_references, unreferenced_files, skill_consistency (version 2026.12.9),
eval_assets (16 cases) and skill_security PASS. Advisory only: instruction_control PASS,
analysis complete, no review required. Security warning `output_workspace_boundary_missing`
stays accepted for the reason given in the 2026.10.20 section. `benchmark` SKIPPED: no
frozen live paired benchmark exists. The 16 eval cases were checked for structure only;
no live routing run was made.

## Rollback (2026.12.9)

- Repository: `git revert` the 2026.12.9 commit, or check out `bac10b4`.
- Installed copy: identical to `bac10b4` before this change (only `.git` differed), so
  checking out that commit into the skill folder restores 2026.10.20.

## Known limitations / residual risk (2026.12.9)

- agy does not name its image model; NB3 is inferred from the rollout date and from
  features (native transparency) the earlier model lacked.
- One live sample per capability (text, hex, transparency, edit, identity); no paired
  benchmark, so no quality-improvement claim; lifecycle stays `draft`.
- The edit path regenerates the whole image: the untouched cup moved (18.2/255 mean
  difference). The skill says so instead of promising pixel-exact edits.
- `alpha` is read from the file header: it proves an alpha channel exists, not that any
  pixel is transparent. SKILL.md step 3 asks for a visual check before calling an image
  transparent.
- About eight of roughly ten native images in the quota window were spent on the test
  batch; no live re-run was made after the change.

## Previous release evidence (2026.10.20)

Audit date: 2026-10-20
Released from: 2026.5.30 (commit `46186a6`)
Change type: failure-driven revision (SkillOps Studio `evolve`), evidence level E2.
Host for this round: Windows 11, agy 1.4.1, Python 3.13, ffmpeg 9.0.1.

### Common errors fixed in this revision (failure records)

| ID | Class | Observed (source, date) | Fix in 2026.10.20 |
|----|-------|-------------------------|-------------------|
| F1 | tool_contract | Since agy 1.2.16 the image lands in `~/.gemini/antigravity-cli/brain/<conv>/` and print mode can return first; the wrapper printed "agy did not produce the output file" for images that existed (OpenMontage runs 2026-10-10, -12, -13; agy changelog 1.2.16). | `--output-format json` for the conversation id, bounded polling (`--wait-seconds`), brain recovery into `--out`. |
| F2 | resource | agy 1.3.3 started inside a repo opened `.agents/skills`, print mode denied the read, no image (2026-10-12). | agy runs from a fresh empty temp folder. |
| F3 | safety | `--ref` prompt told agy to read the reference; print mode denied `read_file` (2026-10-14). | Reference paths go straight to the image tool; `permission_denied` is classified; bypass is an explicit opt-in. |
| F4 | performance | Native image quota ran out after about ten images; retries burned time (2026-10-14). | `quota_exhausted` classified, short poll budget, stop rule in SKILL.md. |
| F5 | tool_contract | Callers had to set `PYTHONUTF8=1` on Windows (2026-10-10). | The script decodes agy output and writes its own stdout as UTF-8. |
| F6 | tool_contract | No wrapper-side timeout; `--print-timeout` expiry exits 0 (agy changelog). | Subprocess timeout = `--timeout` + 60 s; `timeout` classified. |
| F7 | instruction | Stale `--out` from an earlier run reported as the new result; silent overwrite despite the ask-first policy (code inspection). | `--out` is no-clobber unless `--overwrite`; only files newer than the run count. |
| F8 | instruction | SKILL.md hard-coded `/home/ubuntu` paths and the Linux wrapper's permission injection. | Portable paths; per-host install table in `agy-cli.md`. |

### Commands run and results

| Command | Result |
|---------|--------|
| `python scripts/test_agy_image.py` (2026.10.20) | **18/18 PASS** (fake agy, no quota). |
| `AGY_IMAGE_SCRIPT=<46186a6 agy_image.py> python scripts/test_agy_image.py` | 16 FAIL + 1 ERROR, 1 PASS (re-entry guard): the suite reproduces F1–F7 on the previous version. |
| Live: 1024x1280 portrait, `--crop` (intermediate build) | completed, `source: brain`, agy wrote 896x1200 JPEG and did not write `--out`; cropped to 1024x1280 PNG; 151 s. |
| Live: same size with `--ref` of the first image (intermediate build) | completed, `source: brain`, no permission denial on agy 1.4.1; 896x1200 → 1024x1280 PNG; 203 s. Identity looked consistent by eye (not measured). |
| Live: 1920x1080 plate, `--crop` (final build) | completed, `source: brain` (file named by agy `taiwan_tea_plantation_sunrise_<ts>.jpg`), 1376x768 → 1920x1080 PNG; 79 s; agy's reply claimed 1792x1024, the header said 1376x768. No temp run folder left behind. |
| SkillOps `stage_gate.py --stage evolve --require-security` | PASS |
| SkillOps `stage_gate.py --stage revise --require-security` | PASS |
| SkillOps `release_gate.py --stage publish` | PASS |

Gate details (2026.10.20): format, skill_references, unreferenced_files,
skill_consistency, eval_assets (12 cases; direct/indirect/negative; zh/en/mixed) and
skill_security PASS. Advisory only: instruction_control (no blocking findings);
security warning `output_workspace_boundary_missing` accepted, because the output path
is chosen by the user by design and replacing a file needs `--overwrite` plus approval.
`benchmark` SKIPPED: no frozen live paired benchmark exists.

### Rollback

- Repository: `git revert` the 2026.10.20 commit, or check out `46186a6`.
- Installed copy: before syncing, the installed folder was compared with `46186a6` and
  matched it (line endings aside), so checking out that commit into the skill folder
  returns the old behaviour.
- Contract changes and caller migration are listed in `migration-governance.md`.

### Known limitations / residual risk

- No live paired benchmark (with-skill vs ad-hoc agy), so no quality-improvement claim is
  made and lifecycle stays `draft`.
- `quota_exhausted`, `permission_denied` and `auth_required` are keyword classifications;
  the exact agy wording for an exhausted image quota was not captured this round.
- The permission-denial path for `--ref` was reproduced only with the fake agy; on
  agy 1.4.1 the reference run was not denied.
- agy's main agent can keep running after the image exists; the wrapper waits for it
  instead of stopping it early, because the image-generator may still be retrying.
- agy inherits the caller's full environment (it needs the user's local sign-in).
- This round ran on Windows only; the Linux path is unchanged in design but was not re-run.
