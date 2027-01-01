# PLAN_Driving_LAW

<!-- registry:begin (Physical AI Model Taxonomy & Registry v2.1, 13.5) -->
| Registry field | Value |
| --- | --- |
| Primary function | `control.action_policy` |
| Learning paradigm (method) | supervised |
| weights_origin | workshop (trained here) |
| evidence_level | smoke |
| S verdict | **pass**, seed repeats 4/4 pass (see table below) |
| Training / inference / checkpoint / functional validation | S check only / not_tested / not published / not_tested |
<!-- registry:end -->

Part of the *Physical AI* model library of **Statera-Workshop** (PAI-SG Phase 4).

| | |
| --- | --- |
| Check level | **S - first-pass check**: the model runs and converges on a small benchmark under a short fixed budget. Not a performance claim; the detailed verification follows later. |
| What was run | trained here (short fixed budget) |
| Data | KITTI tracking sequences, one front camera |
| Verdict | **pass** - converged, better than the mean trajectory |
| Metric | val way point error in m, 0.5-2 s ahead (lower is better) = **0.7512** (reference: chance / trivial baseline = 6.0349) |
| Training loss, first 10 % → last 10 % | 1.33286 → 0.05268 |
| Compute | 0.034 GPU-h on one RTX 4090, seed 777 |
| Seed repeats (778-781) | 4/4 pass |

![training loss](results/curve.png)

## Notes

LAW (Li et al. 2024): planning from view latents with a latent world model that predicts the next latent from the present one and the planned way points; no perception labels; per step [0.137, 0.43, 0.903, 1.535], reference [2.417, 4.833, 7.244, 9.645]; with the images of other frames 0.7514; continuing the last 0.5 s 0.583 m (uses the measured speed); 4905 train / 813 val windows, 10000 steps, batch 6; peak VRAM 1.7 GiB; seed 777

## Method and Workshop deviations

See the docstring at the top of `code/drive4.py`: it names the paper, what is implemented, and every simplification.

## Run

```bash
# 1. data (see code/prep_*.py where present), 2. the check:
python code/drive4.py --model law
python - <<'EOF'
import json; print(json.load(open("runs/drv4_law/result.json")))
EOF
```

`code/common.py` holds the shared logger, the S pass rule and the reference metrics.

## Licence

Code of this repository: MIT (see LICENSE). Pretrained weights, datasets and third-party code that the scripts
download keep their own licences; check them before redistribution or commercial use.
