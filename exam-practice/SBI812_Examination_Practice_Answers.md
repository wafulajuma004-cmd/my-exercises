# SBI 812: Machine Learning in Bioinformatics — Examination Practice (Questions & Answers)

This is the SBI 812 practice paper with a worked answer under every question: 30 multiple-choice items and structured Questions 2–9. Calculations are shown in full, and the numeric answers were checked in Python.

**Instructions from the paper:** Attempt all questions. For Question 1, select one best answer for each item. Read the supplied code, files, tables and output before answering. Show calculations where requested and preserve Python indentation. Assume required libraries are imported unless an import is shown.

---

## Question 1 — Multiple choice

Select one best answer for each item.

### 1. What is printed?
```python
df = pd.DataFrame({"id": ["X", "Y", "Z", "W"],
                   "gene": [1, 3, 5, 7],
                   "biomass": [6, 9, 12, 15]})
print(df.shape)
```
A) (3, 4) · B) (4, 4) · C) (4, 3) · D) 12

**Answer: C.** 4 rows × 3 columns → `(4, 3)`.

### 2. Which identifier is selected?
```python
df = pd.DataFrame({"id": ["X", "Y", "Z"],
                   "species": ["Bean", "Maize", "Maize"],
                   "biomass": [7, 11, 16]})
selected = df.loc[(df["species"] == "Maize") &
                  (df["biomass"] >= 15), "id"]
```
A) Z · B) Y · C) X · D) Y and Z

**Answer: A.** Only Z is both Maize and ≥ 15 (16). Y is Maize but has 11.

### 3. What is printed?
```python
values = pd.Series([None, 3.0, 5.0, None])
print(values.isna().sum())
```
A) 0 · B) 1 · C) 4 · D) 2

**Answer: D.** Two `None` values.

### 4. What replaces the missing value?
```python
values = pd.Series([1.0, 5.0, None, 9.0])
filled = values.fillna(values.median())
```
A) 1.0 · B) 5.0 · C) 3.0 · D) 9.0

**Answer: B.** The median of 1, 5, 9 is 5.0.

### 5. What is the cleaned label?
```python
label = pd.Series([" high_n "])
print(label.str.strip().str.title().iloc[0])
```
A) High_N · B) HIGH_N · C) high_n · D) High_N

**Answer: A.** `"high_n".title()` → `High_N` (`title()` capitalises after the underscore). *Note: options A and D are printed identically in the paper, so either matches `High_N`.*

### 6. How many rows remain?
```python
df = pd.DataFrame({"id": ["P", "P", "Q"],
                   "gene": [4, 4, 7]})
clean = df.drop_duplicates()
```
A) 1 · B) 3 · C) 2 · D) 0

**Answer: C.** The two `P, 4` rows are exact duplicates, so one is dropped.

### 7. Which identifier appears first after sorting?
```python
df = pd.DataFrame({"id": ["P", "Q", "R"],
                   "biomass": [12, 8, 17]})
result = df.sort_values("biomass", ascending=False)
```
A) P · B) R · C) Q · D) No rows

**Answer: B.** Descending order: R (17) comes first.

### 8. What is the mean for treatment Low_N?
```python
df = pd.DataFrame({"treatment": ["Low_N", "Low_N", "High_N"],
                   "biomass": [6, 10, 18]})
result = df.groupby("treatment")["biomass"].mean()
```
A) 6 · B) 18 · C) 10 · D) 8

**Answer: D.** (6 + 10) / 2 = 8.

### 9. What labels are used on the horizontal and vertical axes, respectively?
```python
sns.boxplot(data=data, x="treatment", y="biomass_g")
```
A) treatment; biomass_g · B) biomass_g; treatment · C) species; biomass_g · D) treatment; gene_expression

**Answer: A.** `x` sets the horizontal axis and `y` sets the vertical axis.

### 10. Which variable controls the point colours?
```python
sns.scatterplot(data=data, x="gene", y="biomass",
                hue="species", style="treatment")
```
A) gene · B) biomass · C) species · D) treatment

**Answer: C.** `hue` sets colour. `style` sets the marker shape.

### 11. Which row indicates the strongest positive linear association?
Pair A: r = −0.90 · Pair B: r = 0.10 · Pair C: r = 0.85 · Pair D: r = −0.20

A) Pair A · B) Pair B · C) Pair D · D) Pair C

**Answer: D.** r = 0.85 is the largest positive value. −0.90 is strong but negative.

### 12. A split uses 60 rows. How many test rows are created?
```python
train_test_split(X, y, test_size=0.20, random_state=17)
```
A) 20 · B) 12 · C) 40 · D) 48

**Answer: B.** 60 × 0.20 = 12.

### 13. Which column in X directly reveals the answer?
`response_code` is an exact encoding of `response`.
```python
X = data[["gene", "growth", "response_code"]]
y = data["response"]
```
A) gene · B) growth · C) response_code · D) None

**Answer: C.** `response_code` encodes the target exactly (target leakage).

### 14. Which line reuses training parameters without fitting the scaler again?
```python
scaler = StandardScaler()
train_scaled = scaler.fit_transform(X_train)
test_scaled = ______________________________
```
A) `scaler.transform(X_test)` · B) `scaler.fit_transform(X_test)` · C) `scaler.fit(X_test)` · D) `X_test.transform(scaler)`

**Answer: A.** `transform` reuses the training mean and standard deviation.

### 15. What is the baseline accuracy?
Known labels: 9 Sensitive and 3 Resistant. The baseline predicts Sensitive for all 12 observations.

A) 0.25 · B) 0.50 · C) 1.00 · D) 0.75

**Answer: D.** 9 / 12 = 0.75.

### 16. What is the accuracy of these four predictions?
```text
Known:     S R R S
Predicted: S R S S
```
A) 0.25 · B) 0.75 · C) 0.50 · D) 1.00

**Answer: B.** 3 of 4 correct = 0.75.

### 17. How many known Resistant cases were predicted Sensitive?

|  | Predicted S | Predicted R |
|---|---|---|
| **Known S** | 9 | 1 |
| **Known R** | 4 | 6 |

A) 4 · B) 1 · C) 6 · D) 9

**Answer: A.** Row "Known R", column "Predicted S" = 4.

### 18. Using recall = correctly detected R / all known R, what is Resistant recall?
Known R predicted R: 6. Known R predicted S: 4.

A) 0.40 · B) 1.00 · C) 0.67 · D) 0.60

**Answer: D.** 6 / (6 + 4) = 0.60.

### 19. What prediction is produced?
```python
gene = 6.5
growth = 0.4
if gene <= 4.0:
    prediction = "S"
elif growth <= 0.5:
    prediction = "R"
else:
    prediction = "S"
```
A) S · B) Both · C) R · D) No prediction

**Answer: C.** gene 6.5 > 4.0, so the second branch is checked; growth 0.4 ≤ 0.5 → R.

### 20. Using Gini = 1 − p(S)² − p(R)², what is the node impurity?
Node composition: 3 S and 1 R.

A) 0 · B) 0.375 · C) 0.25 · D) 0.75

**Answer: B.** 1 − 0.75² − 0.25² = 1 − 0.5625 − 0.0625 = 0.375.

### 21. What is the midpoint between these adjacent sorted values?
4.2, 5.8

A) 4.2 · B) 4.8 · C) 5.8 · D) 5.0

**Answer: D.** (4.2 + 5.8) / 2 = 5.0.

### 22. What does the forest predict by majority vote?
Tree votes: S, R, S, S, R

A) S · B) R · C) A tie · D) No prediction

**Answer: A.** S has 3 votes, R has 2.

### 23. With k = 3 and equal votes, what is the prediction?

| Neighbour (nearest to farthest) | Distance | Class |
|---|---|---|
| P | 0.1 | R |
| Q | 0.2 | S |
| R | 0.4 | S |
| T | 0.8 | R |

A) R · B) S · C) A tie · D) T

**Answer: B.** The 3 nearest are P (R), Q (S), R (S), so S wins 2–1.

### 24. Use z = (value − mean) / standard deviation. What scaled value is obtained?
Value = 15; training mean = 9; training standard deviation = 3.

A) 1 · B) 3 · C) 2 · D) 6

**Answer: C.** (15 − 9) / 3 = 2.

### 25. What centroid results from these three members?
(2, 3), (4, 3), (6, 6). Centroid = mean of each coordinate.

A) (3, 4) · B) (4, 4) · C) (4, 6) · D) (12, 12)

**Answer: B.** ((2+4+6)/3, (3+3+6)/3) = (4, 4).

### 26. Did the grouping change between runs?

| Observation | Run A | Run B |
|---|---|---|
| P | 0 | 1 |
| Q | 0 | 1 |
| R | 1 | 0 |
| S | 1 | 0 |

A) Yes, all observations moved to new groups · B) Yes, only P changed · C) No, only the group names were swapped · D) The groups cannot be compared

**Answer: C.** The groups are {P, Q} and {R, S} in both runs. Only the label numbers are swapped.

### 27. The rule rejects equal means when p < 0.05. What follows?
Test p-value = 0.032

A) Reject the equal-means null at 0.05 · B) Prove the means equal · C) A 3.2% probability that the null is true · D) No comparison is possible

**Answer: A.** 0.032 < 0.05, so reject the null. A p-value is not the probability that the null is true.

### 28. meandiff is group2 minus group1. Which interpretation follows?
group1 = Control; group2 = High_N; meandiff = +2.5 g; reject = True

A) Control averages 2.5 g more · B) Every High_N plant is 2.5 g heavier · C) Means have been proved equal · D) High_N averages 2.5 g more

**Answer: D.** +2.5 = High_N − Control, so High_N has the higher mean. It is about averages, not every plant.

### 29. Using the supplied fitted model, what biomass is predicted for gene_expression = 3?
Predicted biomass = 4 + 2 × gene_expression

A) 10 · B) 7 · C) 6 · D) 12

**Answer: A.** 4 + 2 × 3 = 10.

### 30. Residual = observed minus predicted. What is the residual?
Observed biomass = 13 g; predicted biomass = 15 g.

A) 2 g · B) −2 g · C) 13 g · D) 28 g

**Answer: B.** 13 − 15 = −2 g.

### Question 1 answer summary

| 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| C | A | D | B | A | C | B | D | A | C | D | B | C | A | D |

| 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 | 24 | 25 | 26 | 27 | 28 | 29 | 30 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| B | A | D | C | B | D | A | B | C | B | C | A | D | A | B |

---

## Question 2 — Data cleaning with pandas

> The table below is loaded as `df`. The empty gene-expression cell is missing; the two P12 rows are exact duplicates. Apply the operations in the supplied order.
>
> | sample_id | species | treatment | gene_expression | biomass_g |
> |---|---|---|---|---|
> | P11 | bean | Control | 3 | 7 |
> | P12 | MAIZE | Low_N | 5 | 11 |
> | P12 | MAIZE | Low_N | 5 | 11 |
> | P13 | Bean | Control | *(missing)* | 9 |
> | P14 | Maize | Low_N | 9 | 17 |
>
> ```python
> clean = df.copy()
> clean["species"] = clean["species"].str.strip().str.title()
> clean = clean.drop_duplicates()
> median_gene = clean["gene_expression"].median()
> clean["gene_expression"] = clean["gene_expression"].fillna(median_gene)
> ```

**(a) State the cleaned species label for P11 and the number of rows remaining.**

P11's species becomes **`Bean`**. After `.str.title()` the two P12 rows are identical (`Maize`), so one is dropped and **4 rows** remain (P11, P12, P13, P14).

**(b) Calculate the median used for imputation and state the gene-expression value assigned to P13.**

The gene-expression values after deduplication are 3, 5, NaN and 9. The median of {3, 5, 9} is **5**, so P13 is assigned **5.0**.

**(c) Complete the filter to select Maize plants whose biomass is at least 15 g.**
```python
selected = clean.loc[
    (clean["species"] == "Maize") &
    (clean["biomass_g"] >= 15), "sample_id"
]
```
→ `P14`

**(d) Calculate the mean biomass of each species after cleaning.**
- Bean: (7 + 9) / 2 = **8.0 g**
- Maize: (11 + 17) / 2 = **14.0 g**

**(e) Complete the code to save the cleaned table without its DataFrame index.**
```python
clean.to_csv("plant_practice_cleaned.csv", index=False)
```

**(f) The table is intended for a predictive model. Instead of learning the median from all rows before splitting, indicate which partition should supply the imputation median and why test values should not influence it.**

The imputation median should be learned from the **training partition only**, after splitting. It is then applied to both the training and test sets. If test values help set the median, information from the test set leaks into preprocessing (data leakage). The test set would then no longer be truly unseen, and the model's performance estimate would be too optimistic.

---

## Question 3 — Features, splitting, scaling and evaluation

> A study contains 80 labelled isolates. `response_code` is an exact encoding of `response`. Each `sample_id` is a unique identifier.
> ```python
> X = data[["sample_id", "gene_a", "growth_rate", "response_code"]]
> y = data["response"]
>
> X_train, X_test, y_train, y_test = train_test_split(
>     X, y, test_size=0.25, random_state=17, stratify=y
> )
>
> scaler = StandardScaler()
> X_train_scaled = scaler.fit_transform(X_train)
> X_test_scaled = scaler.fit_transform(X_test)
> ```

**(a) Rewrite X to keep only gene_a and growth_rate.**
```python
X = data[["gene_a", "growth_rate"]]
```
`sample_id` is a unique identifier with no biological meaning. `response_code` exactly encodes the target, which is leakage.

**(b) Rewrite the test-scaling line so that the training parameters are reused.**
```python
X_test_scaled = scaler.transform(X_test)
```

**(c) State the training and test row counts.**

Test = 80 × 0.25 = **20 rows**. Training = **60 rows**.

**(d) Complete the model-fitting and prediction calls.**
```python
model.fit(X_train_scaled, y_train)
predictions = model.predict(X_test_scaled)
```

> On a separate test set, the corrected model gives this confusion matrix. Rows are known classes, columns are predictions.
>
> |  | Predicted Sensitive | Predicted Resistant |
> |---|---|---|
> | **Known Sensitive** | 8 | 2 |
> | **Known Resistant** | 1 | 5 |
>
> Accuracy = correct/total; Resistant recall = correctly predicted Resistant / all known Resistant; Resistant precision = correctly predicted Resistant / all predicted Resistant.

**(e) Calculate accuracy, Resistant recall and Resistant precision.**

Confusion matrix: TN (S→S) = 8, FP (S→R) = 2, FN (R→S) = 1, TP (R→R) = 5. Total = 16.
- **Accuracy** = (8 + 5) / 16 = 13/16 = **0.8125**
- **Resistant recall** = 5 / (5 + 1) = 5/6 ≈ **0.833**
- **Resistant precision** = 5 / (5 + 2) = 5/7 ≈ **0.714**

**(f) An always-Sensitive baseline is correct for 10 of these 16 test isolates. Compare baseline and model accuracy.**

Baseline accuracy = 10/16 = **0.625**. Model accuracy = **0.8125**. The model is 0.1875 higher, which is 3 more isolates correct. Unlike the baseline, it also detects Resistant isolates; the baseline's Resistant recall is 0.

> Two workflows were evaluated on the same split.
>
> | Workflow | Training accuracy | Test accuracy |
> |---|---|---|
> | P | 0.98 | 0.62 |
> | Q | 0.86 | 0.81 |

**(g) Calculate both training–test gaps. Which result raises the stronger concern about performance on unseen data?**
- Workflow P gap: 0.98 − 0.62 = **0.36**
- Workflow Q gap: 0.86 − 0.81 = **0.05**

**Workflow P** raises the stronger concern. Its large gap suggests overfitting, meaning it memorises the training data and generalises poorly. Q also has the higher test accuracy.

---

## Question 4 — Decision trees and random forests

> Follow the supplied decision rules. A condition is evaluated only when its branch is reached.
> ```python
> if efflux_expression <= 4.8:
>     prediction = "Sensitive"
> elif growth_rate <= 0.55:
>     prediction = "Resistant"
> elif efflux_expression <= 7.5:
>     prediction = "Sensitive"
> else:
>     prediction = "Resistant"
> ```
>
> | Isolate | efflux_expression | growth_rate |
> |---|---|---|
> | P | 4.4 | 0.80 |
> | Q | 5.6 | 0.50 |
> | R | 7.0 | 0.70 |
> | S | 8.1 | 0.65 |
> | T | 4.8 | 0.20 |

**(a) State the predicted class for P, Q, R, S and T.**

| Isolate | Path | Prediction |
|---|---|---|
| P | 4.4 ≤ 4.8 | **Sensitive** |
| Q | 5.6 > 4.8 → growth 0.50 ≤ 0.55 | **Resistant** |
| R | 7.0 > 4.8 → growth 0.70 > 0.55 → 7.0 ≤ 7.5 | **Sensitive** |
| S | 8.1 > 4.8 → growth 0.65 > 0.55 → 8.1 > 7.5 | **Resistant** |
| T | 4.8 ≤ 4.8 | **Sensitive** |

**(b) For T, state whether growth_rate is checked. Refer to the branch taken.**

**No.** For T, `efflux_expression <= 4.8` is true (4.8 ≤ 4.8), so the first branch runs and the `elif` conditions are never evaluated. T's low growth rate (0.20) therefore plays no part in the prediction.

> A node contains 6 Sensitive and 2 Resistant isolates. A proposed split gives a left child with 4 Sensitive and 0 Resistant, and a right child with 2 Sensitive and 2 Resistant. Use Gini = 1 − p(S)² − p(R)². Weighted child Gini = (n_left/n_total) × Gini_left + (n_right/n_total) × Gini_right.

**(c) Calculate parent impurity, each child impurity and weighted child impurity.**
- Parent (6 S, 2 R): 1 − (6/8)² − (2/8)² = 1 − 0.5625 − 0.0625 = **0.375**
- Left child (4 S, 0 R): 1 − 1² − 0² = **0** (pure)
- Right child (2 S, 2 R): 1 − 0.5² − 0.5² = **0.5**
- Weighted child impurity = (4/8)(0) + (4/8)(0.5) = **0.25**

**(d) Calculate the reduction in impurity produced by the split.**

Reduction = 0.375 − 0.25 = **0.125**

**(e) The adjacent sorted expression values 4.4 and 5.2 are being considered for a split. Calculate their midpoint.**

Midpoint = (4.4 + 5.2) / 2 = **4.8**

> A random forest uses majority vote.
>
> | Isolate | Tree 1 | Tree 2 | Tree 3 | Tree 4 | Tree 5 |
> |---|---|---|---|---|---|
> | U | R | S | S | R | S |
> | V | R | R | S | S | R |

**(f) State the forest prediction for U and V, giving the supporting vote count.**
- U: R, S, S, R, S → 3 S vs 2 R → **Sensitive (3–2)**
- V: R, R, S, S, R → 3 R vs 2 S → **Resistant (3–2)**

---

## Question 5 — k-nearest neighbours and scaling

> Classify a new isolate N = (3, 3) using the common-scale measurements below. Use d = √((x_N − x)² + (y_N − y)²) and equal neighbour votes.
>
> | Isolate | x | y | Known response |
> |---|---|---|---|
> | P | 3 | 2 | Resistant |
> | Q | 4 | 3 | Sensitive |
> | R | 3 | 5 | Sensitive |
> | S | 7 | 3 | Resistant |
> | T | 3 | 8 | Resistant |

**(a) Calculate the distance from N to each listed isolate. Show substitutions for R and S.**

| Isolate | Calculation | Distance |
|---|---|---|
| P (3, 2) | √(0² + 1²) | **1** |
| Q (4, 3) | √(1² + 0²) | **1** |
| R (3, 5) | √((3−3)² + (3−5)²) = √(0 + 4) | **2** |
| S (7, 3) | √((3−7)² + (3−3)²) = √(16 + 0) | **4** |
| T (3, 8) | √(0² + 5²) | **5** |

**(b) Identify the three nearest isolates.**

The three nearest are **P, Q and R** (P and Q are tied at 1).

**(c) Predict N with k = 3 and then k = 5. State the vote counts in each case.**
- **k = 3:** P (Resistant), Q (Sensitive), R (Sensitive) → **Sensitive, 2 votes to 1**
- **k = 5:** Resistant = P, S, T (3); Sensitive = Q, R (2) → **Resistant, 3 votes to 2**

The prediction changes with k, which shows that k is a key hyperparameter.

> A separate scaler has learned these parameters. Use z = (value − training mean) / training standard deviation.
>
> | Feature | Training mean | Training standard deviation |
> |---|---|---|
> | gene_expression | 8 | 2 |
> | growth_rate | 0.4 | 0.1 |

**(d) Calculate scaled coordinates for an isolate with gene_expression = 12 and growth_rate = 0.3.**
- gene_expression: (12 − 8) / 2 = **2**
- growth_rate: (0.3 − 0.4) / 0.1 = **−1**

Scaled coordinates: **(2, −1)**

**(e) Complete the model code.**
```python
knn = KNeighborsClassifier(n_neighbors=5)  # use k = 5
knn.fit(X_train_scaled, y_train)
predicted = knn.predict(X_test_scaled)
```

**(f) The test matrix is scaled with `scaler.fit_transform(X_test)`. Replace this expression so that it reuses the already-fitted training scaler.**
```python
scaler.transform(X_test)
```

---

## Question 6 — K-means clustering

> K-means groups unlabelled protein regions using hydrophobic and charged residue counts. Initial centroids are C1 = (9, 0) and C2 = (1, 8). Use Euclidean distance and assign each region to the closest centroid.
>
> | Region | Hydrophobic | Charged |
> |---|---|---|
> | P | 8 | 1 |
> | Q | 6 | 2 |
> | R | 2 | 6 |
> | S | 1 | 8 |

**(a) Calculate region Q's distance to both initial centroids and assign it to a cluster.**

Q = (6, 2)
- To C1 (9, 0): √((6−9)² + (2−0)²) = √(9 + 4) = √13 ≈ **3.61**
- To C2 (1, 8): √((6−1)² + (2−8)²) = √(25 + 36) = √61 ≈ **7.81**

Q is assigned to **cluster 1**.

**(b) The first assignment places P and Q in cluster 1 and R and S in cluster 2. Calculate both updated centroid coordinates.**
- Updated C1 (P, Q) = ((8+6)/2, (1+2)/2) = **(7, 1.5)**
- Updated C2 (R, S) = ((2+1)/2, (6+8)/2) = **(1.5, 7)**

> The following distance table is obtained using the updated centroids.
>
> | Region | Distance to updated C1 | Distance to updated C2 |
> |---|---|---|
> | P | 1.12 | 8.85 |
> | Q | 1.12 | 6.73 |
> | R | 6.73 | 1.12 |
> | S | 8.85 | 1.12 |

**(c) Use the table to assign all regions again. State whether membership changes and whether another centroid update changes their coordinates.**

P → C1 (1.12 < 8.85), Q → C1 (1.12 < 6.73), R → C2 (1.12 < 6.73), S → C2 (1.12 < 8.85).
Membership **does not change**: {P, Q} and {R, S}. Recalculating the centroids from the same members gives the same coordinates, (7, 1.5) and (1.5, 7), so the algorithm has **converged**.

**(d) Complete the software workflow for two clusters.**
```python
features = data[["hydrophobic", "charged"]]
model = KMeans(n_clusters=2, random_state=17)
model.fit(features)
data["cluster"] = model.labels_
```

**(e) Run A labels P and Q as 0 and R and S as 1. Run B labels P and Q as 1 and R and S as 0. Explain whether the two runs disagree about which regions belong together.**

They **do not disagree**. Both runs group P with Q and R with S. Cluster numbers are arbitrary labels, so swapping 0 and 1 does not change which regions belong together.

**(f) A researcher calls the hydrophobic cluster "experimentally confirmed membrane regions", although no localization measurements were used. Rewrite this as a cautious description of the observed pattern and identify evidence needed for confirmation.**

A cautious rewrite:
> "One cluster contains regions with relatively high hydrophobic and low charged residue counts. This pattern is consistent with, but does not establish, membrane association."

Evidence needed for confirmation: experimental localisation data, such as membrane fractionation, fluorescence microscopy of tagged proteins, or protease-protection assays. Comparison with validated annotations or transmembrane predictions, tested against such data, would also help.

---

## Question 7 — Feature creation and visualisation

> A cleaned plant dataset contains these observations.
>
> | sample_id | species | treatment | gene_expression | biomass_g | leaf_count |
> |---|---|---|---|---|---|
> | P21 | Bean | Control | 2 | 8 | 4 |
> | P22 | Bean | High_N | 4 | 12 | 6 |
> | P23 | Maize | Control | 3 | 15 | 5 |
> | P24 | Maize | High_N | 5 | 21 | 7 |

**(a) Calculate biomass_per_leaf for each observation, then complete the assignment.**

| sample_id | biomass_g / leaf_count | biomass_per_leaf |
|---|---|---|
| P21 | 8 / 4 | **2.0** |
| P22 | 12 / 6 | **2.0** |
| P23 | 15 / 5 | **3.0** |
| P24 | 21 / 7 | **3.0** |

```python
data["biomass_per_leaf"] = data["biomass_g"] / data["leaf_count"]
```

**(b) Complete this plot using gene_expression horizontally, biomass_g vertically, treatment for colour and species for marker shape.**
```python
sns.scatterplot(
    data=data,
    x="gene_expression",
    y="biomass_g",
    hue="treatment",
    style="species"
)
```

**(c) Calculate the mean biomass for Control and High_N from the supplied observations.**
- Control: (8 + 15) / 2 = **11.5 g**
- High_N: (12 + 21) / 2 = **16.5 g**

**(d) Complete the grouping code for those means.**
```python
means = data.groupby("treatment")["biomass_g"].mean()
```

> A larger study gives the following correlations:
>
> | Pair | Pearson r |
> |---|---|
> | gene_expression and biomass_g | 0.76 |
> | temperature_c and biomass_g | −0.18 |
> | chlorophyll_index and biomass_g | 0.45 |

**(e) Identify the strongest positive linear association and the negative association. Use the supplied values.**
- Strongest positive linear association: **gene_expression and biomass_g (r = 0.76)**
- Negative association: **temperature_c and biomass_g (r = −0.18)**, which is weak

**(f) Complete a histogram of biomass using 8 bins, and write suitable axis labels.**
```python
plt.hist(data["biomass_g"], bins=8)
plt.xlabel("Biomass (g)")
plt.ylabel("Number of plants")
plt.show()
```

---

## Question 8 — Hypothesis testing, ANOVA and Tukey

> Assume independent observations and adequate model assumptions. Use p < 0.05 as the decision rule. A Welch comparison of mean biomass gives:
>
> | Quantity | Output |
> |---|---|
> | Bean sample mean | 10 g |
> | Maize sample mean | 12 g |
> | Test p-value | 0.08 |
> | 95% confidence interval for Bean population mean | 8.5 to 11.5 g |
>
> The null hypothesis is that Bean and Maize have equal population mean biomass; the alternative is that their means differ.

**(a) State the observed mean difference, Maize minus Bean.**

Maize − Bean = 12 − 10 = **2 g**

**(b) Decide whether to reject the supplied null hypothesis. Explain whether this result proves equal population means.**

p = 0.08 ≥ 0.05, so **do not reject** the null hypothesis. This **does not prove** the population means are equal. It only means the data give insufficient evidence of a difference at the 0.05 level. A real difference could exist that this sample could not detect.

**(c) An analyst says "95% of individual Bean plants weigh between 8.5 and 11.5 g". Rewrite the statement so it correctly describes the supplied interval for the mean.**
> "We are 95% confident that the **population mean** biomass of Bean plants lies between 8.5 and 11.5 g."

The interval describes the mean, not the spread of individual plants.

> A separate three-treatment analysis uses this model:
> ```python
> model = ols("biomass_g ~ C(treatment)", data=data).fit()
> result = anova_lm(model, typ=2)
> ```
> The overall treatment p-value is 0.004. The null hypothesis is that all population treatment means are equal. The alternative is that at least one differs.

**(d) Use the overall p-value to decide whether to reject the supplied null.**

p = 0.004 < 0.05, so **reject** the null. There is evidence that at least one treatment's population mean differs.

> Tukey output is shown below. meandiff = mean(group2) − mean(group1), in grams. reject = True indicates evidence of a pairwise difference at the supplied threshold.
>
> | group1 | group2 | meandiff | p-adj | lower | upper | reject |
> |---|---|---|---|---|---|---|
> | Control | Low_N | 0.8 | 0.40 | −0.9 | 2.5 | False |
> | Control | High_N | 3.8 | 0.002 | 2.1 | 5.5 | True |
> | Low_N | High_N | 3.0 | 0.01 | 1.3 | 4.7 | True |

**(e) List the pairs with evidence of a difference. For each, report the direction and mean difference.**
- **Control vs High_N:** High_N averages **3.8 g more** than Control (p-adj = 0.002, 95% CI 2.1 to 5.5 g)
- **Low_N vs High_N:** High_N averages **3.0 g more** than Low_N (p-adj = 0.01, 95% CI 1.3 to 4.7 g)

**(f) For Control versus Low_N, state whether the interval includes zero and what conclusion is supported.**

The interval −0.9 to 2.5 **includes zero**, and reject = False. There is **no evidence of a difference** between Control and Low_N mean biomass at this threshold. This is not proof that the means are equal.

**(g) Another experiment reports a treatment difference of 0.02 g with p = 0.001. Its team considers differences below 1 g biologically negligible. Interpret this result using both supplied criteria.**

The result is **statistically significant** (p = 0.001 < 0.05), but the effect of 0.02 g is far below the 1 g threshold, so it is **biologically negligible**. The difference is probably real but too small to matter in practice. Statistical significance alone does not mean importance.

---

## Question 9 — Linear regression

> A regression model is fitted to the plant measurements.
> ```python
> simple_model = ols("biomass_g ~ gene_expression", data=data).fit()
> ```
>
> | Term | Coefficient | 95% confidence interval |
> |---|---|---|
> | Intercept | 3.0 | 1.0 to 5.0 |
> | gene_expression | 2.0 | 1.2 to 2.8 |
>
> Predicted biomass = intercept + slope × gene expression. Residual = observed − predicted. R-squared = 0.72.

**(a) Calculate predicted biomass at gene_expression = 4. If the observed biomass is 10 g, calculate the residual.**

Predicted = 3.0 + 2.0 × 4 = **11 g**. Residual = 10 − 11 = **−1 g**, so the model overpredicts this plant by 1 g.

**(b) Interpret the slope in grams per gene-expression unit.**

Each 1-unit increase in gene expression is associated with an average increase of **2.0 g** in biomass (95% CI 1.2 to 2.8 g per unit).

**(c) The slope interval excludes zero. State whether it is compatible with a zero slope at this interval level.**

**No.** The 95% interval (1.2 to 2.8) excludes zero, so a zero slope is not compatible with the data at the 95% level. This is evidence of a positive association.

**(d) Express the explained proportion of biomass variation as a percentage. Does it describe classification accuracy?**

R² = 0.72 → **72%** of the variation in biomass is explained by gene expression in this model. It is **not** classification accuracy. R² measures how much variance a continuous regression explains, while accuracy is the proportion of correct class labels.

> The analysis is extended:
> ```python
> multiple_model = ols(
>     "biomass_g ~ gene_expression + C(treatment) + C(species)",
>     data=data
> ).fit()
> ```
> The multiple-model gene-expression coefficient is 1.1.

**(e) State which two additional variables the extended model accounts for. Interpret its gene-expression coefficient while holding those variables constant.**

The extended model also accounts for **treatment** and **species**.
Interpretation: among plants of the same treatment and species, each 1-unit increase in gene expression is associated with an average increase of **1.1 g** in biomass. The coefficient drops from 2.0 to 1.1, which suggests part of the simple association came from differences between treatments or species.

> A residual plot shows a widening vertical spread as predicted biomass increases. The study also reports a positive gene-expression/biomass correlation.

**(f) State which aspect of residual behaviour should be investigated, given the widening spread.**

The spread widening as predicted biomass increases indicates **non-constant variance (heteroscedasticity)**. This breaks the constant-variance assumption, so the confidence intervals and p-values may be unreliable. It is worth investigating, for example with a log transformation of biomass or robust standard errors.

**(g) Write a suitable conclusion about the observed association without claiming that the correlation proves causation.**
> "Higher gene expression was associated with higher biomass in this study (positive correlation; slope 2.0 g per unit, 1.1 g after adjusting for treatment and species). The data are observational, so this association does not show that gene expression causes the increase in biomass. Other factors could explain it, and a controlled experiment (for example, manipulating expression) would be needed to test causation."
