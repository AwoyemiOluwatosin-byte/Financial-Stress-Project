Conclusions

**Summary.** This project built a model to predict whether a mobile money customer will experience liquidity stress in the next 30 days, using six months of transaction history and profile information. A LightGBM classifier (Ke et al., 2017) trained on 199 features achieved a cross-validated **Log Loss of 0.2625** and an **ROC-AUC of 0.8969**. For comparison, giving every customer the same 15% probability scores a Log Loss of 0.4227, so the model is about 38% better than that benchmark. The five folds gave very similar scores, and the model's average predicted probability (0.1463) was close to the true stress rate (0.1500).

**Key findings.**
- **Direction matters more than level.** Stressed customers' balances fall in the recent months (median change of about −30%), while non-stressed customers' balances stay steady or rise slightly. The feature comparing recent and older balances, `bal_recent_vs_older`, was the most important feature in the model (about 25% of total importance).
- **Money in is falling and money out is rising.** In recent months, stressed customers receive and deposit less and withdraw more than non-stressed customers.
- **Engineered features did most of the work.** The five most important features were all created in this project, and together they account for about half of the model's total importance.
- **Customer profile adds little.** Only `segment` showed a clear difference in stress rate (HVC 19.0%, LVC 17.2%, MVC 12.6%). None of the profile columns appeared among the 15 most important features.

**Recommendations.** A financial institution could use the predicted probabilities as an early warning list: customers whose balances are falling and whose deposits and incoming transfers are shrinking while withdrawals rise could be contacted first, with support or advice. Because the profile columns include gender, age and region, the institution should also check that using them is appropriate and does not treat groups unfairly.

## Limitations

- **No test score.** The test data has no target, so performance is estimated with cross-validation on the training data. The scores varied only slightly between folds (Log Loss standard deviation about 0.003, AUC about 0.004), so the estimate looks stable, but the true score on new data may still differ somewhat.
- **Default settings.** The model was not tuned. Adjusting its settings might improve the score a little.
- **Simple features.** The trend features compare the three most recent months with the three before. Other ways of measuring change, such as month-by-month slopes, were not explored.
- **Association, not cause.** Feature importance shows what the model relies on, not what causes stress, and correlated features share importance.
- **Limited scope.** The data is a snapshot of one set of customers over six months. The model should be re-checked before being used on a different population or time period, and retrained regularly as customer behaviour changes.
