# TRAJ_Social_STGCNN

**PAI-SG Phase 11 `Social-STGCNN` - first-pass (S) check passed: it runs and does better than a simple reference on simple data**

> Trained and tested on KITTI labels (CC BY-NC-SA 3.0): **non-commercial use only**; the data are not included.

Part of the Physical AI Spider Grid (PAI-SG) of the Statera Working Group. **S level**: one fixed setting, no tuning, judged on seed 777, small controlled data. It is not a benchmark and not evidence for a robot, a Jetson or a driving stack.

## Status

| item | function (Taxonomy) | learning paradigm | evidence_level | S verdict (seed 777) | value (seed 777) | seeds passed |
|---|---|---|---|---|---|---|
| Social-STGCNN | `prediction.trajectory_forecast` | supervised | from_scratch, S budget | pass | 0.067 | 5 / 5 |

## Method

Distance-kernel adjacency, graph and temporal convolution, time-extrapolator CNN, bivariate Gaussian output (mean scored). Reference: constant velocity. The loss in the table is the training ADE in metres.

This is a **light re-implementation of the core idea** written for this check (small network, short schedule), not the authors' code and not a reproduction of the paper's numbers.

Paper: Mohamed et al., Social-STGCNN: A social spatio-temporal graph convolutional neural network for human trajectory prediction, CVPR 2020

## Results

Data: KITTI tracking training labels (label_02 + oxts), world frame, 5 Hz, observe 1.4 s, predict 2.4 s; split by sequence (test 0001 0006 0008 0010 0013 0016 0018); scored agents moved >= 0.5 m while observed.

Value: skill = 1 - ADE / ADE of constant velocity (one prediction per agent; higher is better, 0 = no gain).

| seed | run | value | reference | minimum | loss first 10 % -> last 10 % | S verdict |
|---|---|---|---|---|---|---|
| 777 | `tr_stgcnn` | 0.067 | 0.000 | 0.000 | 0.829 -> 0.572 | pass |
| 778 | `tr_stgcnn_s778` | 0.088 | 0.000 | 0.000 | 0.772 -> 0.555 | pass |
| 779 | `tr_stgcnn_s779` | 0.066 | 0.000 | 0.000 | 0.821 -> 0.554 | pass |
| 780 | `tr_stgcnn_s780` | 0.074 | 0.000 | 0.000 | 0.770 -> 0.559 | pass |
| 781 | `tr_stgcnn_s781` | 0.061 | 0.000 | 0.000 | 0.761 -> 0.564 | pass |

All 5 finished seeds: mean 0.071, range 0.061 - 0.088 (failed runs included).

![training loss](curve.png)

<details><summary>Details of the seed-777 run</summary>

| key | value |
|---|---|
| windows_train | 842 |
| windows_test | 331 |
| agents_test | 933 |
| ade_constant_velocity | 0.6354 |
| ade_standing | 7.8572 |
| fde_constant_velocity | 1.4456 |
| params | 7137 |
| ade | 0.5929 |
| fde | 1.3206 |
| train_min | 0.3 |
| peak_vram_gb | 0.03 |

</details>

S rule: completed; mean training loss of the last 10 % of the steps <= 0.8 x the first 10 %; value >= minimum. All limits were fixed before the runs.

## Weights

Release v1.0: `tr_stgcnn_model.pth` (0.0 MB), SHA-256 `ea4e9754ff4a3121e56d1c92da204837fd6b3e3c324e0e43f3961edeb86684df`.

## Reproduce

```bash
export P2_ROOT=$PWD/work && mkdir -p $P2_ROOT/datasets   # put the data named above in $P2_ROOT/datasets
cd code
P2_SEED=777 python p11_traj.py --model stgcnn --name tr_stgcnn
python s_table.py
```

Environment: RTX 4070 Laptop 8 GB, Ubuntu, PyTorch 2.5.1 + CUDA 12.4. Code license: MIT.
