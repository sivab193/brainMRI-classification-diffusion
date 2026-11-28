# Validation analysis handoff (2026-11-28)

All analyses use the fixed 363-image validation split. The test split was not run.

## Training artifacts from Colab

- `results/summary/summary_val.csv`: B1 ResNet-18 seed 0 macro-F1 0.9312; B1-effnet five-seed macro-F1 0.9206 ± 0.0011.
- The five B1-effnet `best.pt` files are under `checkpoints/B1-effnet_standard_efficientnet_b0_seed*/`.

## Grad-CAM

| Model | Checkpoints | Tumor mask energy share (95% patient bootstrap CI) | Pointing game (95% CI) | Top 10% IoU |
|---|---:|---:|---:|---:|
| B1 ResNet-18 | 1 | 0.0335 (0.0231–0.0446) | 0.1129 (0.0554–0.1807) | 0.0901 |
| B1-effnet | 5, averaged | 0.0716 (0.0450–0.1007) | 0.1350 (0.0632–0.2219) | 0.0930 |

Figures, per-image CSVs, summaries, and maps are in `results/gradcam_B1_seed0/` and `results/gradcam_B1_effnet_5seed/`. The figures show broad activation beyond the tumor masks. These localization measures do not establish which pixels causally drive predictions.

The local CPU checkpoint inference differs from Colab's saved B1 predictions on two images (paths ending `762.mat` and `1299.mat`). The Grad-CAM run reports 0.9366 accuracy, while the saved Colab prediction CSV reports 0.9421. Use the saved Colab evaluation for classifier accuracy; the attribution metrics above come from the local checkpoint runs.

## Slice orientation

`splits/val_orientations.csv` has one visually reviewed label per validation image: 116 axial, 123 coronal, and 124 sagittal. See `splits/val_orientations_provenance.md` for the labeling method and review caveat. Unlike the earlier expectation that pituitary is mostly coronal, the validation subset is fairly balanced across planes within each class.

| Orientation | Images | B1 ResNet-18 accuracy | B1-effnet accuracy, mean ± SD over 5 seeds |
|---|---:|---:|---:|
| Axial | 116 | 0.9483 | 0.9569 ± 0.0086 |
| Coronal | 123 | 0.9675 | 0.9740 ± 0.0068 |
| Sagittal | 124 | 0.9113 | 0.8629 ± 0.0057 |

Full tables and plots are in `results/orientation_B1_seed0/` and `results/orientation_B1_effnet_5seed/`. The lower sagittal accuracy is a useful shortcut check, but the orientation analysis is observational and should not be described as proof of a shortcut.

## Pending

- Counterfactual overlap awaits Khoa's `counterfactuals_*.npz`.
- Raymond's final frozen test evaluation remains a separate team step.
