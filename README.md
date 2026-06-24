# HealReact Artifact Archive

This repository contains the frozen scripts and result artifacts for the paper:

> React 应用 Playwright 测试选择器层面隐性误修复研究

The artifact is intended for paper review and result auditing. It supports the
paper's selector-level empirical claims, not an end-to-end production self-healing
tool release.

## Contents

- `paper-zh-journal/main.pdf` - compiled paper snapshot.
- `bench/ARTIFACT_MANIFEST.md` - commands, model settings, commit identifiers,
  checksums, and known reproducibility gaps.
- `bench/scripts/` - analysis and replay scripts.
- `bench/cases/koenig/_*.json` - frozen koenig result artifacts for F1/F2,
  resolver sensitivity, and the 3-case Docker runtime pilot.
- `bench/cases/payload/_summary.json` - frozen cross-application payload summary.

## Key Results

- F1: 59/75 selector-level false heals under the adversarial missing-target
  probe; Vanilla and Abstain prompts are identical per case.
- F2: four-arm factorial ablation remains 55/57/57/58 exact matches after
  selector syntax validation; the full v1 arm is +3/-0 versus the both-off arm
  but is not statistically significant at n=75.
- Resolver sensitivity: permissive 75/93 versus strict 51/93 reachability.
- Runtime pilot: 3 fixed baselines pass; patched selectors pass 2/3 with one
  runtime failure.

## Reproduction Notes

Most paper tables can be audited directly from the JSON artifacts. To rerun the
scripts, use Python 3 and run from `bench/scripts`.

```bash
python3 -m unittest test_heal_baseline.py
python3 heal_baseline.py --out ../cases/koenig/_abl_w1_f1.json
python3 heal_baseline.py --no-testid-weighting --no-post-filter --out ../cases/koenig/_abl_w0_f0.json
python3 heal_baseline.py --no-post-filter --out ../cases/koenig/_abl_w1_f0.json
python3 heal_baseline.py --no-testid-weighting --out ../cases/koenig/_abl_w0_f1.json
python3 resolver_sensitivity.py
```

Docker replay depends on a local ReproBreak checkout and Docker Desktop:

```bash
./docker_replay_TODO.sh --ids 615,702,703 --timeout-sec 180
```

See `bench/ARTIFACT_MANIFEST.md` for model settings, exact commands, and
checksums.

## Scope And Known Gaps

- The reported repair numbers are static selector-level proxy metrics, not
  end-to-end Playwright self-healing success rates.
- Only a 3-case Docker runtime replay pilot is included.
- The payload cross-application result uses one HEAD snapshot; its exact HEAD
  commit was not recorded in the frozen summary.
- Public review should cite this repository or a release tag as the artifact
  archive for the paper.
