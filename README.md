# Duplicate-aware comparison of eight pretrained CNNs on Chest CT-Scan images

Data files for the SCIBT 2027 paper "Comparing Eight Pretrained CNNs for Four-Class
Lung Cancer CT Classification with Duplicate-Aware Cross-Validation".

Dataset: Kaggle "Chest CT-Scan images" (mohamedhanyyy/chest-ctscan-images). The CT images are not included.

## Files
- `duplicate_screening_all_1000.csv`: status of each of the 1,000 provided images (kept / collapsed / dropped_conflicting_labels)
- `duplicate_groups_and_folds_830.csv`: duplicate group (r > 0.95) and test fold of each of the 830 unique images
- `threshold_sensitivity.csv`: groups and images with a near-duplicate at r > 0.999, 0.99, 0.98, 0.95 and 0.90
- `near_cutoff_examples.png`: image pairs just below and above the cut-offs
- `robust_group090_*.csv`: robustness check with groups formed at r > 0.90
- `fast_full_*.csv`, `naive_vs_aware.csv`, `timing_recheck.csv`: main results, naive-split comparison and CPU timing

## Method
32x32 grayscale thumbnail correlation (a heuristic, not proof of identity); frozen ImageNet backbones;
GAP, Dropout 0.30, Dense softmax(4); 5 grouped stratified folds; seeds 42-46.
The dataset has no patient identifiers, so the split is image-level.
