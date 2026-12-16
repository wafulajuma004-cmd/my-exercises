# SBI 812: Machine Learning in Bioinformatics — Examination Practice Answers

Worked answers to the SBI 812 practice paper: 30 multiple-choice items and structured Questions 2–9. Calculations are shown in full, and the numeric answers were checked in Python.

---

## Question 1 — Multiple choice

| # | Answer | Reason |
|---|:---:|---|
| 1 | **C** | 4 rows × 3 columns → `(4, 3)`. |
| 2 | **A** | Only Z is both Maize and ≥ 15 (16). Y is Maize but has 11. |
| 3 | **D** | Two `None` values. |
| 4 | **B** | The median of 1, 5, 9 is 5.0. |
| 5 | **A** | `"high_n".title()` → `High_N` (`title()` capitalises after the underscore). *Note: options A and D are printed identically in the paper, so either matches `High_N`.* |
| 6 | **C** | The two `P, 4` rows are exact duplicates, so one is dropped. |
| 7 | **B** | Descending order: R (17) comes first. |
| 8 | **D** | (6 + 10) / 2 = 8. |
| 9 | **A** | `x` sets the horizontal axis and `y` sets the vertical axis. |
| 10 | **C** | `hue` sets colour. `style` sets the marker shape. |
| 11 | **D** | r = 0.85 is the largest positive value. −0.90 is strong but negative. |
| 12 | **B** | 60 × 0.20 = 12. |
| 13 | **C** | `response_code` encodes the target exactly (target leakage). |
| 14 | **A** | `transform` reuses the training mean and standard deviation. |
| 15 | **D** | 9 / 12 = 0.75. |
| 16 | **B** | 3 of 4 correct = 0.75. |
| 17 | **A** | Row "Known R", column "Predicted S" = 4. |
| 18 | **D** | 6 / (6 + 4) = 0.60. |
| 19 | **C** | gene 6.5 > 4.0, so the second branch is checked; growth 0.4 ≤ 0.5 → R. |
| 20 | **B** | 1 − 0.75² − 0.25² = 1 − 0.5625 − 0.0625 = 0.375. |
| 21 | **D** | (4.2 + 5.8) / 2 = 5.0. |
| 22 | **A** | S has 3 votes, R has 2. |
| 23 | **B** | The 3 nearest are P (R), Q (S), R (S), so S wins 2–1. |
| 24 | **C** | (15 − 9) / 3 = 2. |
| 25 | **B** | ((2+4+6)/3, (3+3+6)/3) = (4, 4). |
| 26 | **C** | The groups are {P, Q} and {R, S} in both runs. Only the label numbers are swapped. |
| 27 | **A** | 0.032 < 0.05, so reject the null. A p-value is not the probability that the null is true. |
| 28 | **D** | +2.5 = High_N − Control, so High_N has the higher mean. It is about averages, not every plant. |
| 29 | **A** | 4 + 2 × 3 = 10. |
| 30 | **B** | 13 − 15 = −2 g. |

**Answer string:** C A D B A C B D A C D B C A D B A D C B D A B C B C A D A B

---

## Question 2 — Data cleaning with pandas

**(a)** P11's species becomes **`Bean`**. After `.str.title()` the two P12 rows are identical (`Maize`), so one is dropped and **4 rows** remain (P11, P12, P13, P14).

**(b)** The gene-expression values after deduplication are 3, 5, NaN and 9. The median of {3, 5, 9} is **5**, so P13 is assigned **5.0**.

**(c)**
```python
selected = clean.loc[
    (clean["species"] == "Maize") &
    (clean["biomass_g"] >= 15), "sample_id"
]
```
→ `P14`

**(d)**
- Bean: (7 + 9) / 2 = **8.0 g**
- Maize: (11 + 17) / 2 = **14.0 g**

**(e)**
```python
clean.to_csv("plant_practice_cleaned.csv", index=False)
```

**(f)** The imputation median should be learned from the **training partition only**, after splitting. It is then applied to both the training and test sets. If test values help set the median, information from the test set leaks into preprocessing (data leakage). The test set would then no longer be truly unseen, and the model's performance estimate would be too optimistic.

---

## Question 3 — Features, splitting, scaling and evaluation

**(a)**
```python
X = data[["gene_a", "growth_rate"]]
```
`sample_id` is a unique identifier with no biological meaning. `response_code` exactly encodes the target, which is leakage.

**(b)**
```python
X_test_scaled = scaler.transform(X_test)
```

**(c)** Test = 80 × 0.25 = **20 rows**. Training = **60 rows**.

**(d)**
```python
model.fit(X_train_scaled, y_train)
predictions = model.predict(X_test_scaled)
```

**(e)** Confusion matrix: TN (S→S) = 8, FP (S→R) = 2, FN (R→S) = 1, TP (R→R) = 5. Total = 16.
- **Accuracy** = (8 + 5) / 16 = 13/16 = **0.8125**
- **Resistant recall** = 5 / (5 + 1) = 5/6 ≈ **0.833**
- **Resistant precision** = 5 / (5 + 2) = 5/7 ≈ **0.714**

**(f)** Baseline accuracy = 10/16 = **0.625**. Model accuracy = **0.8125**. The model is 0.1875 higher, which is 3 more isolates correct. Unlike the baseline, it also detects Resistant isolates; the baseline's Resistant recall is 0.

**(g)**
- Workflow P gap: 0.98 − 0.62 = **0.36**
- Workflow Q gap: 0.86 − 0.81 = **0.05**

**Workflow P** raises the stronger concern. Its large gap suggests overfitting, meaning it memorises the training data and generalises poorly. Q also has the higher test accuracy.

---

## Question 4 — Decision trees and random forests

**(a)**

| Isolate | Path | Prediction |
|---|---|---|
| P | 4.4 ≤ 4.8 | **Sensitive** |
| Q | 5.6 > 4.8 → growth 0.50 ≤ 0.55 | **Resistant** |
| R | 7.0 > 4.8 → growth 0.70 > 0.55 → 7.0 ≤ 7.5 | **Sensitive** |
| S | 8.1 > 4.8 → growth 0.65 > 0.55 → 8.1 > 7.5 | **Resistant** |
| T | 4.8 ≤ 4.8 | **Sensitive** |

**(b)** **No.** For T, `efflux_expression <= 4.8` is true (4.8 ≤ 4.8), so the first branch runs and the `elif` conditions are never evaluated. T's low growth rate (0.20) therefore plays no part in the prediction.

**(c)**
- Parent (6 S, 2 R): 1 − (6/8)² − (2/8)² = 1 − 0.5625 − 0.0625 = **0.375**
- Left child (4 S, 0 R): 1 − 1² − 0² = **0** (pure)
- Right child (2 S, 2 R): 1 − 0.5² − 0.5² = **0.5**
- Weighted child impurity = (4/8)(0) + (4/8)(0.5) = **0.25**

**(d)** Reduction = 0.375 − 0.25 = **0.125**

**(e)** Midpoint = (4.4 + 5.2) / 2 = **4.8**

**(f)**
- U: R, S, S, R, S → 3 S vs 2 R → **Sensitive (3–2)**
- V: R, R, S, S, R → 3 R vs 2 S → **Resistant (3–2)**

---

## Question 5 — k-nearest neighbours and scaling

**(a)** N = (3, 3)

| Isolate | Calculation | Distance |
|---|---|---|
| P (3, 2) | √(0² + 1²) | **1** |
| Q (4, 3) | √(1² + 0²) | **1** |
| R (3, 5) | √((3−3)² + (3−5)²) = √(0 + 4) | **2** |
| S (7, 3) | √((3−7)² + (3−3)²) = √(16 + 0) | **4** |
| T (3, 8) | √(0² + 5²) | **5** |

**(b)** The three nearest are **P, Q and R** (P and Q are tied at 1).

**(c)**
- **k = 3:** P (Resistant), Q (Sensitive), R (Sensitive) → **Sensitive, 2 votes to 1**
- **k = 5:** Resistant = P, S, T (3); Sensitive = Q, R (2) → **Resistant, 3 votes to 2**

The prediction changes with k, which shows that k is a key hyperparameter.

**(d)**
- gene_expression: (12 − 8) / 2 = **2**
- growth_rate: (0.3 − 0.4) / 0.1 = **−1**

Scaled coordinates: **(2, −1)**

**(e)**
```python
knn = KNeighborsClassifier(n_neighbors=5)  # use k = 5
knn.fit(X_train_scaled, y_train)
predicted = knn.predict(X_test_scaled)
```

**(f)**
```python
scaler.transform(X_test)
```

---

## Question 6 — K-means clustering

**(a)** Q = (6, 2)
- To C1 (9, 0): √((6−9)² + (2−0)²) = √(9 + 4) = √13 ≈ **3.61**
- To C2 (1, 8): √((6−1)² + (2−8)²) = √(25 + 36) = √61 ≈ **7.81**

Q is assigned to **cluster 1**.

**(b)**
- Updated C1 (P, Q) = ((8+6)/2, (1+2)/2) = **(7, 1.5)**
- Updated C2 (R, S) = ((2+1)/2, (6+8)/2) = **(1.5, 7)**

**(c)** P → C1 (1.12 < 8.85), Q → C1 (1.12 < 6.73), R → C2 (1.12 < 6.73), S → C2 (1.12 < 8.85).
Membership **does not change**: {P, Q} and {R, S}. Recalculating the centroids from the same members gives the same coordinates, (7, 1.5) and (1.5, 7), so the algorithm has **converged**.

**(d)**
```python
features = data[["hydrophobic", "charged"]]
model = KMeans(n_clusters=2, random_state=17)
model.fit(features)
data["cluster"] = model.labels_
```

**(e)** They **do not disagree**. Both runs group P with Q and R with S. Cluster numbers are arbitrary labels, so swapping 0 and 1 does not change which regions belong together.

**(f)** A cautious rewrite:
> "One cluster contains regions with relatively high hydrophobic and low charged residue counts. This pattern is consistent with, but does not establish, membrane association."

Evidence needed for confirmation: experimental localisation data, such as membrane fractionation, fluorescence microscopy of tagged proteins, or protease-protection assays. Comparison with validated annotations or transmembrane predictions, tested against such data, would also help.

---

## Question 7 — Feature creation and visualisation

**(a)**

| sample_id | biomass_g / leaf_count | biomass_per_leaf |
|---|---|---|
| P21 | 8 / 4 | **2.0** |
| P22 | 12 / 6 | **2.0** |
| P23 | 15 / 5 | **3.0** |
| P24 | 21 / 7 | **3.0** |

```python
data["biomass_per_leaf"] = data["biomass_g"] / data["leaf_count"]
```

**(b)**
```python
sns.scatterplot(
    data=data,
    x="gene_expression",
    y="biomass_g",
    hue="treatment",
    style="species"
)
```

**(c)**
- Control: (8 + 15) / 2 = **11.5 g**
- High_N: (12 + 21) / 2 = **16.5 g**

**(d)**
```python
means = data.groupby("treatment")["biomass_g"].mean()
```

**(e)**
- Strongest positive linear association: **gene_expression and biomass_g (r = 0.76)**
- Negative association: **temperature_c and biomass_g (r = −0.18)**, which is weak

**(f)**
```python
plt.hist(data["biomass_g"], bins=8)
plt.xlabel("Biomass (g)")
plt.ylabel("Number of plants")
plt.show()
```

---

## Question 8 — Hypothesis testing, ANOVA and Tukey

**(a)** Maize − Bean = 12 − 10 = **2 g**

**(b)** p = 0.08 ≥ 0.05, so **do not reject** the null hypothesis. This **does not prove** the population means are equal. It only means the data give insufficient evidence of a difference at the 0.05 level. A real difference could exist that this sample could not detect.

**(c)**
> "We are 95% confident that the **population mean** biomass of Bean plants lies between 8.5 and 11.5 g."

The interval describes the mean, not the spread of individual plants.

**(d)** p = 0.004 < 0.05, so **reject** the null. There is evidence that at least one treatment's population mean differs.

**(e)** Pairs with evidence of a difference:
- **Control vs High_N:** High_N averages **3.8 g more** than Control (p-adj = 0.002, 95% CI 2.1 to 5.5 g)
- **Low_N vs High_N:** High_N averages **3.0 g more** than Low_N (p-adj = 0.01, 95% CI 1.3 to 4.7 g)

**(f)** The interval −0.9 to 2.5 **includes zero**, and reject = False. There is **no evidence of a difference** between Control and Low_N mean biomass at this threshold. This is not proof that the means are equal.

**(g)** The result is **statistically significant** (p = 0.001 < 0.05), but the effect of 0.02 g is far below the 1 g threshold, so it is **biologically negligible**. The difference is probably real but too small to matter in practice. Statistical significance alone does not mean importance.

---

## Question 9 — Linear regression

**(a)** Predicted = 3.0 + 2.0 × 4 = **11 g**. Residual = 10 − 11 = **−1 g**, so the model overpredicts this plant by 1 g.

**(b)** Each 1-unit increase in gene expression is associated with an average increase of **2.0 g** in biomass (95% CI 1.2 to 2.8 g per unit).

**(c)** **No.** The 95% interval (1.2 to 2.8) excludes zero, so a zero slope is not compatible with the data at the 95% level. This is evidence of a positive association.

**(d)** R² = 0.72 → **72%** of the variation in biomass is explained by gene expression in this model. It is **not** classification accuracy. R² measures how much variance a continuous regression explains, while accuracy is the proportion of correct class labels.

**(e)** The extended model also accounts for **treatment** and **species**.
Interpretation: among plants of the same treatment and species, each 1-unit increase in gene expression is associated with an average increase of **1.1 g** in biomass. The coefficient drops from 2.0 to 1.1, which suggests part of the simple association came from differences between treatments or species.

**(f)** The spread widening as predicted biomass increases indicates **non-constant variance (heteroscedasticity)**. This breaks the constant-variance assumption, so the confidence intervals and p-values may be unreliable. It is worth investigating, for example with a log transformation of biomass or robust standard errors.

**(g)** A suitable conclusion:
> "Higher gene expression was associated with higher biomass in this study (positive correlation; slope 2.0 g per unit, 1.1 g after adjusting for treatment and species). The data are observational, so this association does not show that gene expression causes the increase in biomass. Other factors could explain it, and a controlled experiment (for example, manipulating expression) would be needed to test causation."
