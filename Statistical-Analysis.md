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



Why TriSaFe-Trans outperforms TCN (S0, LOSO, paired Wilcoxon + Holm)

TriSaFe-Trans improves TCN on every reported metric (all medianΔ > 0). The largest and Holm-significant gains are in task decoding: task_bal_acc medianΔ +0.1493 (p_holm 1.335e-05, RBC 1.000), task_macro_f1 medianΔ +0.1821 (p_holm 1.335e-05, RBC 1.000), and task_acc medianΔ +0.1256 (p_holm 0.004253, RBC 0.800). For action quality, TriSaFe-Trans also improves action_auprc (medianΔ +0.0249), which remains Holm-significant (p_holm 0.01944, RBC 0.695). Action accuracy/F1 metrics increase as well (e.g., action_acc medianΔ +0.0940), but these do not remain significant after Holm correction (p_holm 0.07993).



