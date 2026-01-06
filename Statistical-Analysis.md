== Statistical significance vs baselines (Paired Wilcoxon, LOSO folds) ==
Paired Wilcoxon signed-rank tests compare ''TriSaFe-Trans (all sensors)'' against each baseline across common LOSO folds.
* Δ (medianΔ) = (TriSaFe-Trans − baseline). Positive Δ means TriSaFe-Trans performed better.
* p_holm = Holm-corrected p-value (multiple comparisons across metrics).
* RBC = rank-biserial correlation (effect size; closer to +1 indicates stronger improvement).

{| class="wikitable sortable" style="text-align:center; width:100%;"
|+ Wilcoxon results (TriSaFe-Trans(all) vs baselines)
! Baseline family !! Baseline setting !! Metric !! n !! medianΔ !! p !! p_holm !! RBC
|-
| GRU || all || task_bal_acc || 20 || +0.0964 || 0.000261 || 0.00183 || +0.857
|-
| GRU || all || action_bal_acc || 20 || +0.0462 || 0.0121 || 0.0428 || +0.629
|-
| GRU || all || task_macro_f1 || 20 || +0.0855 || 0.000322 || 0.00183 || +0.848
|-
| GRU || all || action_macro_f1 || 20 || +0.0465 || 0.0121 || 0.0428 || +0.629
|-
| GRU || all || task_acc || 20 || +0.0373 || 0.0215 || 0.0428 || +0.581
|-
| GRU || all || action_acc || 20 || +0.0462 || 0.0107 || 0.0428 || +0.638
|-
| GRU || all || action_auprc || 20 || +0.0157 || 0.000261 || 0.00183 || +0.857
|-
| GRU || eeg || task_bal_acc || 20 || +0.5351 || 1.91e-06 || 1.34e-05 || +1.000
|-
| GRU || eeg || action_bal_acc || 20 || +0.4397 || 1.91e-06 || 1.34e-05 || +1.000
|-
| GRU || eeg || task_macro_f1 || 20 || +0.6388 || 1.91e-06 || 1.34e-05 || +1.000
|-
| GRU || eeg || action_macro_f1 || 20 || +0.5988 || 1.91e-06 || 1.34e-05 || +1.000
|-
| GRU || eeg || task_acc || 20 || +0.6471 || 1.91e-06 || 1.34e-05 || +1.000
|-
| GRU || eeg || action_acc || 20 || +0.4221 || 1.91e-06 || 1.34e-05 || +1.000
|-
| GRU || eeg || action_auprc || 20 || +0.3912 || 1.91e-06 || 1.34e-05 || +1.000
|-
| GRU || emg || task_bal_acc || 20 || +0.3362 || 3.81e-06 || 2.67e-05 || +0.990
|-
| GRU || emg || action_bal_acc || 20 || +0.0712 || 0.00831 || 0.0249 || +0.657
|-
| GRU || emg || task_macro_f1 || 20 || +0.3284 || 5.72e-06 || 3.43e-05 || +0.981
|-
| GRU || emg || action_macro_f1 || 20 || +0.0695 || 0.0107 || 0.0249 || +0.638
|-
| GRU || emg || task_acc || 20 || +0.2052 || 0.000483 || 0.00193 || +0.829
|-
| GRU || emg || action_acc || 20 || +0.0679 || 0.0107 || 0.0249 || +0.638
|-
| GRU || emg || action_auprc || 20 || +0.0736 || 9.54e-06 || 4.77e-05 || +0.971
|-
| GRU || et || task_bal_acc || 20 || +0.1732 || 9.54e-06 || 5.72e-05 || +0.971
|-
| GRU || et || action_bal_acc || 20 || +0.1266 || 0.000586 || 0.00234 || +0.819
|-
| GRU || et || task_macro_f1 || 20 || +0.1909 || 5.72e-06 || 4.01e-05 || +0.981
|-
| GRU || et || action_macro_f1 || 20 || +0.1316 || 0.000586 || 0.00234 || +0.819
|-
| GRU || et || task_acc || 20 || +0.1081 || 0.00422 || 0.00422 || +0.705
|-
| GRU || et || action_acc || 20 || +0.1272 || 0.000708 || 0.00234 || +0.810
|-
| GRU || et || action_auprc || 20 || +0.0280 || 8.2e-05 || 0.00041 || +0.905
|-
| TCN || all || task_bal_acc || 20 || +0.1493 || 1.91e-06 || 1.34e-05 || +1.000
|-
| TCN || all || action_bal_acc || 20 || +0.0958 || 0.0266 || 0.0799 || +0.562
|-
| TCN || all || task_macro_f1 || 20 || +0.1821 || 1.91e-06 || 1.34e-05 || +1.000
|-
| TCN || all || action_macro_f1 || 20 || +0.0977 || 0.0266 || 0.0799 || +0.562
|-
| TCN || all || task_acc || 20 || +0.1256 || 0.000851 || 0.00425 || +0.800
|-
| TCN || all || action_acc || 20 || +0.0940 || 0.0328 || 0.0799 || +0.543
|-
| TCN || all || action_auprc || 20 || +0.0249 || 0.00486 || 0.0194 || +0.695
|-
| TCN || eeg || task_bal_acc || 20 || +0.5351 || 1.91e-06 || 1.34e-05 || +1.000
|-
| TCN || eeg || action_bal_acc || 20 || +0.4397 || 1.91e-06 || 1.34e-05 || +1.000
|-
| TCN || eeg || task_macro_f1 || 20 || +0.6370 || 1.91e-06 || 1.34e-05 || +1.000
|-
| TCN || eeg || action_macro_f1 || 20 || +0.5988 || 1.91e-06 || 1.34e-05 || +1.000
|-
| TCN || eeg || task_acc || 20 || +0.6161 || 1.91e-06 || 1.34e-05 || +1.000
|-
| TCN || eeg || action_acc || 20 || +0.4221 || 1.91e-06 || 1.34e-05 || +1.000
|-
| TCN || eeg || action_auprc || 20 || +0.4166 || 1.91e-06 || 1.34e-05 || +1.000
|-
| TCN || emg || task_bal_acc || 20 || +0.3546 || 3.81e-06 || 2.67e-05 || +0.990
|-
| TCN || emg || action_bal_acc || 20 || +0.0558 || 0.0192 || 0.0515 || +0.590
|-
| TCN || emg || task_macro_f1 || 20 || +0.3767 || 5.72e-06 || 3.43e-05 || +0.981
|-
| TCN || emg || action_macro_f1 || 20 || +0.0530 || 0.0172 || 0.0515 || +0.600
|-
| TCN || emg || task_acc || 20 || +0.2066 || 0.000708 || 0.00283 || +0.810
|-
| TCN || emg || action_acc || 20 || +0.0514 || 0.0172 || 0.0515 || +0.600
|-
| TCN || emg || action_auprc || 20 || +0.0658 || 9.54e-06 || 4.77e-05 || +0.971
|-
| TCN || et || task_bal_acc || 20 || +0.2523 || 1.91e-05 || 0.000114 || +0.952
|-
| TCN || et || action_bal_acc || 20 || +0.1250 || 0.00233 || 0.00794 || +0.743
|-
| TCN || et || task_macro_f1 || 20 || +0.2208 || 9.54e-06 || 6.68e-05 || +0.971
|-
| TCN || et || action_macro_f1 || 20 || +0.1333 || 0.00199 || 0.00794 || +0.752
|-
| TCN || et || task_acc || 20 || +0.1494 || 0.00143 || 0.00716 || +0.771
|-
| TCN || et || action_acc || 20 || +0.1298 || 0.00199 || 0.00794 || +0.752
|-
| TCN || et || action_auprc || 19 || +0.0523 || 0.00392 || 0.00794 || +0.726
|-
| Hybrid || all || task_bal_acc || 20 || +0.2689 || 1.91e-06 || 1.34e-05 || +1.000
|-
| Hybrid || all || action_bal_acc || 20 || +0.1148 || 0.000322 || 0.000784 || +0.848
|-
| Hybrid || all || task_macro_f1 || 20 || +0.2306 || 1.91e-06 || 1.34e-05 || +1.000
|-
| Hybrid || all || action_macro_f1 || 20 || +0.1161 || 0.000322 || 0.000784 || +0.848
|-
| Hybrid || all || task_acc || 20 || +0.1566 || 3.62e-05 || 0.000145 || +0.933
|-
| Hybrid || all || action_acc || 20 || +0.1120 || 0.000261 || 0.000784 || +0.857
|-
| Hybrid || all || action_auprc || 20 || +0.0593 || 1.91e-06 || 1.34e-05 || +1.000
|-
| Hybrid || eeg || task_bal_acc || 20 || +0.5432 || 1.91e-06 || 1.34e-05 || +1.000
|-
| Hybrid || eeg || action_bal_acc || 20 || +0.4397 || 1.91e-06 || 1.34e-05 || +1.000
|-
| Hybrid || eeg || task_macro_f1 || 20 || +0.6302 || 1.91e-06 || 1.34e-05 || +1.000
|-
| Hybrid || eeg || action_macro_f1 || 20 || +0.5988 || 1.91e-06 || 1.34e-05 || +1.000
|-
| Hybrid || eeg || task_acc || 20 || +0.6806 || 1.91e-06 || 1.34e-05 || +1.000
|-
| Hybrid || eeg || action_acc || 20 || +0.4221 || 1.91e-06 || 1.34e-05 || +1.000
|-
| Hybrid || eeg || action_auprc || 20 || +0.4579 || 1.91e-06 || 1.34e-05 || +1.000
|-
| Hybrid || emg || task_bal_acc || 20 || +0.4291 || 3.81e-06 || 2.29e-05 || +0.990
|-
| Hybrid || emg || action_bal_acc || 20 || +0.1585 || 0.000586 || 0.00193 || +0.819
|-
| Hybrid || emg || task_macro_f1 || 20 || +0.4277 || 5.72e-06 || 2.86e-05 || +0.981
|-
| Hybrid || emg || action_macro_f1 || 20 || +0.1663 || 0.000708 || 0.00193 || +0.810
|-
| Hybrid || emg || task_acc || 20 || +0.2425 || 0.000483 || 0.00193 || +0.829
|-
| Hybrid || emg || action_acc || 20 || +0.1619 || 0.000586 || 0.00193 || +0.819
|-
| Hybrid || emg || action_auprc || 20 || +0.1126 || 1.91e-06 || 1.34e-05 || +1.000
|-
| Hybrid || et || task_bal_acc || 20 || +0.2939 || 1.91e-06 || 1.34e-05 || +1.000
|-
| Hybrid || et || action_bal_acc || 20 || +0.1512 || 0.000105 || 0.000328 || +0.895
|-
| Hybrid || et || task_macro_f1 || 20 || +0.2876 || 1.91e-06 || 1.34e-05 || +1.000
|-
| Hybrid || et || action_macro_f1 || 20 || +0.1589 || 8.2e-05 || 0.000328 || +0.905
|-
| Hybrid || et || task_acc || 20 || +0.1837 || 3.62e-05 || 0.000181 || +0.933
|-
| Hybrid || et || action_acc || 20 || +0.1512 || 8.2e-05 || 0.000328 || +0.905
|-
| Hybrid || et || action_auprc || 20 || +0.0853 || 0.000168 || 0.000328 || +0.876
|}
