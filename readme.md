# Customer Churn Prediction – Model Comparison

This project evaluates three predictive models for customer churn using a telecommunications dataset: **Linear Regression**, **Logistic Regression**, and **Generalized Additive Model (GAM)**.

### **1. Linear Regression**

* Treats churn as a continuous variable (0 = stay, 1 = churn).
* **Pros:** Simple, interpretable coefficients; shows linear effects.
* **Cons:** Poor fit for binary outcomes; predictions can fall outside \[0,1].
* **Performance:** R² = 0.284 (explains \~28% of variance).

### **2. Logistic Regression**

* Models the probability of churn (binary outcome).
* **Pros:** Well-suited for classification; coefficients interpretable in terms of log-odds.
* **Cons:** Assumes linearity of predictors in log-odds; cannot capture non-linear effects without transformation.
* **Performance:** Accuracy = 0.818, AUC = 0.748, Balanced Accuracy = 0.748.
* **Insights:** Tenure, contract type, paperless billing, and tech support are significant predictors.

### **3. Generalized Additive Model (GAM)**

* Captures **non-linear effects** of continuous and categorical predictors.
* **Pros:** Flexible; reveals complex relationships; interpretable through partial dependence plots.
* **Cons:** Slightly more complex to communicate; requires visualization for interpretation.
* **Insights:** Tenure and charges have non-linear effects on churn; paperless billing and contract type show strong categorical effects.

### **Summary**

* **Linear Regression:** Useful for initial exploration but limited for binary outcomes.
* **Logistic Regression:** Strong baseline for probability prediction; interpretable.
* **GAM:** Best captures non-linear relationships and provides richer insights for targeted interventions.

**Recommendation:** Use **GAM** for understanding feature effects and guiding retention strategies; use **Logistic Regression** for simpler probability-based churn predictions.
