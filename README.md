# FEAT_Dense_GLUNet

**PAI-SG Phase 11 `GLU-Net` - first-pass (S) check passed: it runs and does better than a simple reference on simple data**

> Trained and tested on KITTI Object (CC BY-NC-SA 3.0): **the released weights are for non-commercial use only**; the data are not included.

Part of the Physical AI Spider Grid (PAI-SG) of the Statera Working Group. **S level**: one fixed setting, no tuning, judged on seed 777, small controlled data. It is not a benchmark and not evidence for a robot, a Jetson or a driving stack.

## Status

| item | function (Taxonomy) | learning paradigm | evidence_level | S verdict (seed 777) | value (seed 777) | seeds passed |
|---|---|---|---|---|---|---|
| GLU-Net | `representation.local_feature_matching` | supervised (synthetic homographies) | from_scratch, S budget | pass | 0.998 | 5 / 5 |

## Method

Global correlation at 1/16, local correlation refinement at 1/8 and 1/4. Reference: assuming no motion; minimum = reference + 0.20.

This is a **light re-implementation of the core idea** written for this check (small network, short schedule), not the authors' code and not a reproduction of the paper's numbers.

Paper: Truong, Danelljan & Timofte, GLU-Net: Global-local universal network for dense flow and correspondences, CVPR 2020

## Results

Data: KITTI Object images (grey, 128x416, frames 0-2999, every 5th frame is test) and random homographies of them with exact ground truth; 300 test pairs.

Value: share of co-visible points with a flow error of at most 3 px.

| seed | run | value | reference | minimum | loss first 10 % -> last 10 % | S verdict |
|---|---|---|---|---|---|---|
| 777 | `fm_glunet` | 0.998 | 0.044 | 0.244 | 5.547 -> 0.388 | pass |
| 778 | `fm_glunet_s778` | 0.998 | 0.044 | 0.244 | 5.687 -> 0.420 | pass |
| 779 | `fm_glunet_s779` | 0.998 | 0.044 | 0.244 | 5.458 -> 0.382 | pass |
| 780 | `fm_glunet_s780` | 0.998 | 0.044 | 0.244 | 5.543 -> 0.415 | pass |
| 781 | `fm_glunet_s781` | 0.998 | 0.044 | 0.244 | 5.677 -> 0.408 | pass |

All 5 finished seeds: mean 0.998, range 0.998 - 0.998 (failed runs included).

![training loss](curve.png)

<details><summary>Details of the seed-777 run</summary>

| key | value |
|---|---|
| params | 1454726 |
| bs | 8 |
| simple_reference | 0.0438 |
| train_min | 7.7 |
| peak_vram_gb | 1.32 |

</details>

Planar synthetic motion only: this says nothing about real viewpoint change, day/night or indoor benchmarks.

S rule: completed; mean training loss of the last 10 % of the steps <= 0.8 x the first 10 %; value >= minimum. All limits were fixed before the runs.

## Weights

Release v1.0: `fm_glunet_model.pth` (5.9 MB), SHA-256 `78ddb9552f5cf5b14ca990194884517b66f94aa8be957d9174e812b2def02720`.

## Reproduce

```bash
export P2_ROOT=$PWD/work && mkdir -p $P2_ROOT/datasets   # put the data named above in $P2_ROOT/datasets
cd code
P2_SEED=777 python p11_match.py --model glunet --name fm_glunet
python s_table.py
```

Environment: RTX 4070 Laptop 8 GB, Ubuntu, PyTorch 2.5.1 + CUDA 12.4. Code license: MIT.
