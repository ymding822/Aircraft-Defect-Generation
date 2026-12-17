# Experimental results

These six UTF-8 CSV files transcribe Tables 3–8 of *Aircraft Surface Defect Generation via Counterfactual Prompt Learning and MLLM-Based Quality Control*. Each row represents a reported configuration at manuscript precision. These are aggregate results, not individual ratings, predictions or independent runs.

| Table | Data | Rows | Comparison |
|---|---|---:|---|
| 3 | [Generation metrics](Generation_Metrics.csv) | 8 | Aircraft and KolektorSDD, 500 generated images per method per dataset |
| 4 | [MPEE scores](MPEE_Scores.csv) | 8 | Aircraft candidates before selection |
| 5 | [Aircraft detection](Aircraft_Detection_Results.csv) | 33 | Real-only control and four augmentation budgets |
| 6 | [KolektorSDD detection](KolektorSDD_Detection_Results.csv) | 9 | Real-only control and 200 additional images per method |
| 7 | [CPL ablation](CPL_Ablation.csv) | 3 | Aircraft training captions with spatial guidance enabled |
| 8 | [MPEE selection](MPEE_Selection.csv) | 3 | YOLOv8s on aircraft, comparing real-only training with random and MPEE selection |

## Reading the columns

- **FID and LPIPS** measure feature-distribution distance and paired perceptual distance, respectively. Lower values are better in these comparisons. The prefixes aircraft and kolektor identify the dataset.
- **Fidelity, harmony and semantics** measure defect appearance, compatibility with the surrounding surface and agreement with the requested category. Each score is averaged on a 1–5 scale. The mean score weights all three dimensions equally. Higher is better.
- **Synthetic images** counts additional training images, not total dataset size. The prefixes v5s, v8s and 11s denote YOLOv5s, YOLOv8s and YOLO11s. Both map50 (mean average precision at IoU 0.5) and recall are percentages. Higher is better. Subtract scores to obtain differences in percentage points.
- **Configuration** in Table 7 identifies the training caption. Complete caption includes the trigger, context and defect description. Trigger only omits both descriptions. CPL retains the trigger and context but omits the defect description.

## Cross-checks

Table 8 compares random and MPEE selection from the same pool with the same sample count and category allocation. The MPEE thresholds (fidelity ≥ 3, harmony ≥ 3 and semantics ≥ 4) apply jointly to individual candidates, not to the averages in Table 4.

For example, the YOLOv8s results in Table 5 for 1,000 additional images from the proposed method match the MPEE selection row in Table 8. Relative to real-only training, the gains are 83.3 − 79.8 = 3.5 points in mAP@0.5 and 76.6 − 70.3 = 6.3 points in recall.

Run `python checks/check_tables.py` from this directory with Python 3 to verify table structure, means and shared entries. This script checks the reported numbers only. It cannot recompute metrics from images or detector predictions.
