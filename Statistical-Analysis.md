## Statistical significance vs baselines (Paired Wilcoxon, LOSO folds)


## Statistical analysis

Across n = 20 common LOSO folds, paired Wilcoxon signed-rank tests (Holm-corrected across metrics) show that TriSaFe-Trans (all sensors) consistently improves over the baselines: every reported comparison has medianΔ = median(TriSaFe-Trans − baseline) > 0 (positive means TriSaFe-Trans is better). Against GRU(all) and Hybrid(all), TriSaFe-Trans achieves Holm-significant gains on all reported metrics (max p_holm = 0.04276 for GRU(all) and 0.0007839 for Hybrid(all)), with positive rank-biserial correlation (RBC) indicating improvements (GRU(all): RBC 0.581–0.857; Hybrid(all): RBC 0.848–1.000). Against TCN(all), TriSaFe-Trans improves every metric, with Holm-significant gains in task decoding (task_bal_acc medianΔ +0.1493, p_holm 1.335e-05, RBC 1.000; task_macro_f1 medianΔ +0.1821, p_holm 1.335e-05, RBC 1.000; task_acc medianΔ +0.1256, p_holm 0.004253, RBC 0.800) and a Holm-significant improvement in action AUPRC (medianΔ +0.0249, p_holm 0.01944, RBC 0.695). Action balanced accuracy / macro-F1 / accuracy also improve versus TCN(all), but do not remain significant after Holm correction (p_holm = 0.07993).

Notes:
- medianΔ = median(TriSaFe-Trans − baseline). Positive implies TriSaFe-Trans is better.
- p_holm = Holm-corrected p-value across the metric family.
- RBC = rank-biserial correlation effect size (closer to +1 indicates stronger improvement).

### Example: TriSaFe-Trans(all) vs TCN(all) summary (S0, n = 20 folds)

<table>
  <thead>
    <tr>
      <th align="left">Metric</th>
      <th align="right">Ours (mean±std)</th>
      <th align="right">TCN (mean±std)</th>
      <th align="right">medianΔ (Ours−TCN)</th>
      <th align="right">p_holm</th>
      <th align="right">RBC</th>
    </tr>
  </thead>
  <tbody>
    <tr><td>task_bal_acc</td><td align="right">0.658±0.131</td><td align="right">0.478±0.132</td><td align="right">+0.1493</td><td align="right">1.335e-05</td><td align="right">1.000</td></tr>
    <tr><td>task_macro_f1</td><td align="right">0.637±0.143</td><td align="right">0.435±0.150</td><td align="right">+0.1821</td><td align="right">1.335e-05</td><td align="right">1.000</td></tr>
    <tr><td>task_acc</td><td align="right">0.724±0.165</td><td align="right">0.576±0.206</td><td align="right">+0.1256</td><td align="right">0.004253</td><td align="right">0.800</td></tr>
    <tr><td>action_bal_acc</td><td align="right">0.879±0.128</td><td align="right">0.784±0.166</td><td align="right">+0.0958</td><td align="right">0.07993</td><td align="right">0.562</td></tr>
    <tr><td>action_macro_f1</td><td align="right">0.870±0.153</td><td align="right">0.753±0.217</td><td align="right">+0.0977</td><td align="right">0.07993</td><td align="right">0.562</td></tr>
    <tr><td>action_acc</td><td align="right">0.880±0.127</td><td align="right">0.786±0.162</td><td align="right">+0.0940</td><td align="right">0.07993</td><td align="right">0.543</td></tr>
    <tr><td>action_auprc</td><td align="right">0.985±0.033</td><td align="right">0.951±0.058</td><td align="right">+0.0249</td><td align="right">0.01944</td><td align="right">0.695</td></tr>
  </tbody>
</table>











Paired Wilcoxon signed-rank tests compare **TriSaFe-Trans (all sensors)** against each baseline across common LOSO folds.

- **Δ (medianΔ)** = median(TriSaFe-Trans − baseline). Positive means TriSaFe-Trans is better.
- **p_holm** = Holm-corrected p-value (controls family-wise error across the metrics).
- **RBC** = rank-biserial correlation effect size (closer to +1 ⇒ stronger improvement).

### TriSaFe-Trans(all) vs GRU
| Baseline | Metric | n | medianΔ | p | p_holm | RBC |
|---|---:|---:|---:|---:|---:|---:|
| gru(all) | task_bal_acc | 20 | +0.0964 | 0.000261 | 0.00183 | +0.857 |
| gru(all) | action_bal_acc | 20 | +0.0462 | 0.0121 | 0.0428 | +0.629 |
| gru(all) | task_macro_f1 | 20 | +0.0855 | 0.000322 | 0.00183 | +0.848 |
| gru(all) | action_macro_f1 | 20 | +0.0465 | 0.0121 | 0.0428 | +0.629 |
| gru(all) | task_acc | 20 | +0.0373 | 0.0215 | 0.0428 | +0.581 |
| gru(all) | action_acc | 20 | +0.0462 | 0.0107 | 0.0428 | +0.638 |
| gru(all) | action_auprc | 20 | +0.0157 | 0.000261 | 0.00183 | +0.857 |
| gru(eeg) | task_bal_acc | 20 | +0.5351 | 1.91e-06 | 1.34e-05 | +1.000 |
| gru(eeg) | action_bal_acc | 20 | +0.4397 | 1.91e-06 | 1.34e-05 | +1.000 |
| gru(eeg) | task_macro_f1 | 20 | +0.6388 | 1.91e-06 | 1.34e-05 | +1.000 |
| gru(eeg) | action_macro_f1 | 20 | +0.5988 | 1.91e-06 | 1.34e-05 | +1.000 |
| gru(eeg) | task_acc | 20 | +0.6471 | 1.91e-06 | 1.34e-05 | +1.000 |
| gru(eeg) | action_acc | 20 | +0.4221 | 1.91e-06 | 1.34e-05 | +1.000 |
| gru(eeg) | action_auprc | 20 | +0.3912 | 1.91e-06 | 1.34e-05 | +1.000 |
| gru(emg) | task_bal_acc | 20 | +0.3362 | 3.81e-06 | 2.67e-05 | +0.990 |
| gru(emg) | action_bal_acc | 20 | +0.0712 | 0.00831 | 0.0249 | +0.657 |
| gru(emg) | task_macro_f1 | 20 | +0.3284 | 5.72e-06 | 3.43e-05 | +0.981 |
| gru(emg) | action_macro_f1 | 20 | +0.0695 | 0.0107 | 0.0249 | +0.638 |
| gru(emg) | task_acc | 20 | +0.2052 | 0.000483 | 0.00193 | +0.829 |
| gru(emg) | action_acc | 20 | +0.0679 | 0.0107 | 0.0249 | +0.638 |
| gru(emg) | action_auprc | 20 | +0.0736 | 9.54e-06 | 4.77e-05 | +0.971 |
| gru(et) | task_bal_acc | 20 | +0.1732 | 9.54e-06 | 5.72e-05 | +0.971 |
| gru(et) | action_bal_acc | 20 | +0.1266 | 0.000586 | 0.00234 | +0.819 |
| gru(et) | task_macro_f1 | 20 | +0.1909 | 5.72e-06 | 4.01e-05 | +0.981 |
| gru(et) | action_macro_f1 | 20 | +0.1316 | 0.000586 | 0.00234 | +0.819 |
| gru(et) | task_acc | 20 | +0.1081 | 0.00422 | 0.00422 | +0.705 |
| gru(et) | action_acc | 20 | +0.1272 | 0.000708 | 0.00234 | +0.810 |
| gru(et) | action_auprc | 20 | +0.0280 | 8.2e-05 | 0.00041 | +0.905 |

### TriSaFe-Trans(all) vs TCN
| Baseline | Metric | n | medianΔ | p | p_holm | RBC |
|---|---:|---:|---:|---:|---:|---:|
| tcn(all) | task_bal_acc | 20 | +0.1493 | 1.91e-06 | 1.34e-05 | +1.000 |
| tcn(all) | action_bal_acc | 20 | +0.0958 | 0.0266 | 0.0799 | +0.562 |
| tcn(all) | task_macro_f1 | 20 | +0.1821 | 1.91e-06 | 1.34e-05 | +1.000 |
| tcn(all) | action_macro_f1 | 20 | +0.0977 | 0.0266 | 0.0799 | +0.562 |
| tcn(all) | task_acc | 20 | +0.1256 | 0.000851 | 0.00425 | +0.800 |
| tcn(all) | action_acc | 20 | +0.0940 | 0.0328 | 0.0799 | +0.543 |
| tcn(all) | action_auprc | 20 | +0.0249 | 0.00486 | 0.0194 | +0.695 |
| tcn(eeg) | task_bal_acc | 20 | +0.5351 | 1.91e-06 | 1.34e-05 | +1.000 |
| tcn(eeg) | action_bal_acc | 20 | +0.4397 | 1.91e-06 | 1.34e-05 | +1.000 |
| tcn(eeg) | task_macro_f1 | 20 | +0.6370 | 1.91e-06 | 1.34e-05 | +1.000 |
| tcn(eeg) | action_macro_f1 | 20 | +0.5988 | 1.91e-06 | 1.34e-05 | +1.000 |
| tcn(eeg) | task_acc | 20 | +0.6161 | 1.91e-06 | 1.34e-05 | +1.000 |
| tcn(eeg) | action_acc | 20 | +0.4221 | 1.91e-06 | 1.34e-05 | +1.000 |
| tcn(eeg) | action_auprc | 20 | +0.4166 | 1.91e-06 | 1.34e-05 | +1.000 |
| tcn(emg) | task_bal_acc | 20 | +0.3546 | 3.81e-06 | 2.67e-05 | +0.990 |
| tcn(emg) | action_bal_acc | 20 | +0.0558 | 0.0192 | 0.0515 | +0.590 |
| tcn(emg) | task_macro_f1 | 20 | +0.3767 | 5.72e-06 | 3.43e-05 | +0.981 |
| tcn(emg) | action_macro_f1 | 20 | +0.0530 | 0.0172 | 0.0515 | +0.600 |
| tcn(emg) | task_acc | 20 | +0.2066 | 0.000708 | 0.00283 | +0.810 |
| tcn(emg) | action_acc | 20 | +0.0514 | 0.0172 | 0.0515 | +0.600 |
| tcn(emg) | action_auprc | 20 | +0.0658 | 9.54e-06 | 4.77e-05 | +0.971 |
| tcn(et) | task_bal_acc | 20 | +0.2523 | 1.91e-05 | 0.000114 | +0.952 |
| tcn(et) | action_bal_acc | 20 | +0.1250 | 0.00233 | 0.00794 | +0.743 |
| tcn(et) | task_macro_f1 | 20 | +0.2208 | 9.54e-06 | 6.68e-05 | +0.971 |
| tcn(et) | action_macro_f1 | 20 | +0.1333 | 0.00199 | 0.00794 | +0.752 |
| tcn(et) | task_acc | 20 | +0.1494 | 0.00143 | 0.00716 | +0.771 |
| tcn(et) | action_acc | 20 | +0.1298 | 0.00199 | 0.00794 | +0.752 |
| tcn(et) | action_auprc | 19 | +0.0523 | 0.00392 | 0.00794 | +0.726 |

### TriSaFe-Trans(all) vs Hybrid
| Baseline | Metric | n | medianΔ | p | p_holm | RBC |
|---|---:|---:|---:|---:|---:|---:|
| hybrid(all) | task_bal_acc | 20 | +0.2689 | 1.91e-06 | 1.34e-05 | +1.000 |
| hybrid(all) | action_bal_acc | 20 | +0.1148 | 0.000322 | 0.000784 | +0.848 |
| hybrid(all) | task_macro_f1 | 20 | +0.2306 | 1.91e-06 | 1.34e-05 | +1.000 |
| hybrid(all) | action_macro_f1 | 20 | +0.1161 | 0.000322 | 0.000784 | +0.848 |
| hybrid(all) | task_acc | 20 | +0.1566 | 3.62e-05 | 0.000145 | +0.933 |
| hybrid(all) | action_acc | 20 | +0.1120 | 0.000261 | 0.000784 | +0.857 |
| hybrid(all) | action_auprc | 20 | +0.0593 | 1.91e-06 | 1.34e-05 | +1.000 |
| hybrid(eeg) | task_bal_acc | 20 | +0.5432 | 1.91e-06 | 1.34e-05 | +1.000 |
| hybrid(eeg) | action_bal_acc | 20 | +0.4397 | 1.91e-06 | 1.34e-05 | +1.000 |
| hybrid(eeg) | task_macro_f1 | 20 | +0.6302 | 1.91e-06 | 1.34e-05 | +1.000 |
| hybrid(eeg) | action_macro_f1 | 20 | +0.5988 | 1.91e-06 | 1.34e-05 | +1.000 |
| hybrid(eeg) | task_acc | 20 | +0.6806 | 1.91e-06 | 1.34e-05 | +1.000 |
| hybrid(eeg) | action_acc | 20 | +0.4221 | 1.91e-06 | 1.34e-05 | +1.000 |
| hybrid(eeg) | action_auprc | 20 | +0.4579 | 1.91e-06 | 1.34e-05 | +1.000 |
| hybrid(emg) | task_bal_acc | 20 | +0.4291 | 3.81e-06 | 2.29e-05 | +0.990 |
| hybrid(emg) | action_bal_acc | 20 | +0.1585 | 0.000586 | 0.00193 | +0.819 |
| hybrid(emg) | task_macro_f1 | 20 | +0.4277 | 5.72e-06 | 2.86e-05 | +0.981 |
| hybrid(emg) | action_macro_f1 | 20 | +0.1663 | 0.000708 | 0.00193 | +0.810 |
| hybrid(emg) | task_acc | 20 | +0.2425 | 0.000483 | 0.00193 | +0.829 |
| hybrid(emg) | action_acc | 20 | +0.1619 | 0.000586 | 0.00193 | +0.819 |
| hybrid(emg) | action_auprc | 20 | +0.1126 | 1.91e-06 | 1.34e-05 | +1.000 |
| hybrid(et) | task_bal_acc | 20 | +0.2939 | 1.91e-06 | 1.34e-05 | +1.000 |
| hybrid(et) | action_bal_acc | 20 | +0.1512 | 0.000105 | 0.000328 | +0.895 |
| hybrid(et) | task_macro_f1 | 20 | +0.2876 | 1.91e-06 | 1.34e-05 | +1.000 |
| hybrid(et) | action_macro_f1 | 20 | +0.1589 | 8.2e-05 | 0.000328 | +0.905 |
| hybrid(et) | task_acc | 20 | +0.1837 | 3.62e-05 | 0.000181 | +0.933 |
| hybrid(et) | action_acc | 20 | +0.1512 | 8.2e-05 | 0.000328 | +0.905 |
| hybrid(et) | action_auprc | 20 | +0.0853 | 0.000168 | 0.000328 | +0.876 |



<table>
  <thead>
    <tr>
      <th align="left">Metric</th>
      <th align="right">Ours (mean±std)</th>
      <th align="right">TCN (mean±std)</th>
      <th align="right">medianΔ (Ours−TCN)</th>
      <th align="right">p_holm</th>
      <th align="right">RBC</th>
    </tr>
  </thead>
  <tbody>
    <tr><td>task_bal_acc</td><td align="right">0.658±0.131</td><td align="right">0.478±0.132</td><td align="right">+0.1493</td><td align="right">1.335e-05</td><td align="right">1.000</td></tr>
    <tr><td>task_macro_f1</td><td align="right">0.637±0.143</td><td align="right">0.435±0.150</td><td align="right">+0.1821</td><td align="right">1.335e-05</td><td align="right">1.000</td></tr>
    <tr><td>task_acc</td><td align="right">0.724±0.165</td><td align="right">0.576±0.206</td><td align="right">+0.1256</td><td align="right">0.004253</td><td align="right">0.800</td></tr>
    <tr><td>action_bal_acc</td><td align="right">0.879±0.128</td><td align="right">0.784±0.166</td><td align="right">+0.0958</td><td align="right">0.07993</td><td align="right">0.562</td></tr>
    <tr><td>action_macro_f1</td><td align="right">0.870±0.153</td><td align="right">0.753±0.217</td><td align="right">+0.0977</td><td align="right">0.07993</td><td align="right">0.562</td></tr>
    <tr><td>action_acc</td><td align="right">0.880±0.127</td><td align="right">0.786±0.162</td><td align="right">+0.0940</td><td align="right">0.07993</td><td align="right">0.543</td></tr>
    <tr><td>action_auprc</td><td align="right">0.985±0.033</td><td align="right">0.951±0.058</td><td align="right">+0.0249</td><td align="right">0.01944</td><td align="right">0.695</td></tr>
  </tbody>
</table>

**Why TriSaFe-Trans is best vs TCN:** It outperforms TCN on every metric (all medianΔ > 0), with large and Holm-significant gains in task decoding—Task Bal-Acc **+0.1493** (p_holm=**1.335e-05**, RBC=**1.000**), Task Macro-F1 **+0.1821** (p_holm=**1.335e-05**, RBC=**1.000**), and Task Acc **+0.1256** (p_holm=**0.004253**, RBC=**0.800**)—and a significant improvement in action quality via AUPRC **+0.0249** (p_holm=**0.01944**, RBC=**0.695**); action accuracy/F1 metrics also improve (e.g., Action Acc **+0.0940**) but do not survive Holm (p_holm=**0.07993**).
