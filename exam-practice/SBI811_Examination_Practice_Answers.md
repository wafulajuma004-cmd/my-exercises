# SBI 811: Computer Programming in Bioinformatics — Examination Practice Answers

Worked answers to the SBI 811 practice paper: 30 multiple-choice items and structured Questions 2–9. Every code answer was checked by running the code.

---

## Question 1 — Multiple choice

| # | Answer | Reason |
|---|:---:|---|
| 1 | **C** | `cd ../..` goes up two levels: `raw` → `data` → `rna_project`. |
| 2 | **A** | `cp` copies and keeps the original. `mv` would move it. |
| 3 | **D** | There are three header lines starting with `>`. `-c` counts matching lines. |
| 4 | **B** | The last two lines are `>beta` and `GGTT`. |
| 5 | **A** | Only rows where column 2 is `gene`: geneP and geneQ. |
| 6 | **C** | `>>` appends. `>` would overwrite the file. |
| 7 | **B** | The commit is local. `git push` uploads it to `origin`. |
| 8 | **D** | Only the staged file, `scripts/length_report.py`. |
| 9 | **A** | `alignment.bam` matches `*.bam`. |
| 10 | **C** | `strip()` removes the spaces and `\n`, and `upper()` gives `GGTA`. `print` shows it without quotes. |
| 11 | **D** | `[-3:]` gives the last three characters: `ACA`. |
| 12 | **B** | `[::-1]` reverses the string: `CGTA`. |
| 13 | **C** | `int("9") // 2` is floor division, giving `4`. |
| 14 | **A** | `len("AN") = 2 < 3` → `SHORT`. Once one branch runs, the later ones are skipped. |
| 15 | **D** | `range(0, 9, 3)` → 0, 3, 6. The stop value 9 is excluded. |
| 16 | **B** | `CTCC` has three C's. |
| 17 | **A** | The loop stops at `N`, so the result is `AC`. |
| 18 | **D** | After the append it is `["P","Q","R"]`. Then index 0 becomes `"X"`. |
| 19 | **C** | The default gap is overridden by `"--"`, giving `AC--`. |
| 20 | **B** | The function prints `5` and returns `None`, so `None + 2` raises a TypeError. |
| 21 | **D** | `"AAA".count("T")` is 0, not 1. |
| 22 | **A** | 1 + 2 = 3. |
| 23 | **B** | The key is missing, so `.get` returns the default. |
| 24 | **C** | `M`, then `K`, then the stop codon breaks the loop before `*` is added. |
| 25 | **B** | `readline()` returns the first line including its newline: `"ACT\n"`. |
| 26 | **C** | Mode `"w"` truncates the file before writing. |
| 27 | **A** | `strip()` removes the newlines: `["ACT", "GG"]`. |
| 28 | **D** | Only position 2 differs (C vs A). |
| 29 | **A** | max(0, −1, −3) = 0. |
| 30 | **B** | 80 × 3 / (3 + 3) = 40.0. |

**Answer string:** C A D B A C B D A C D B C A D B A D C B D A B C B C A D A B

---

## Question 2 — Shell and Git

**(a)**
```bash
cd ..
ls data
```

**(b)**
```bash
cp data/proteins.fasta results/proteins_backup.fasta
```

**(c)**
```text
$ grep '^>' data/proteins.fasta
>pep_1 enzyme
>pep_2 transporter
>pep_3 enzyme

$ grep -c 'enzyme' data/proteins.fasta
2
```

**(d)** Use a pipe:
```bash
grep '^>' data/proteins.fasta | wc -l
```
This prints `3`.

**(e)**
```bash
git status
git add scripts/protein_lengths.py
git commit -m "Add protein length report"
git push
```

**(f)** `data/reads.bam` is excluded by `*.bam`. `scripts/protein_lengths.py` is still untracked and can be added.

---

## Question 3 — Loops and conditions

**(a)** Printed output:
```text
GCN UNCERTAIN
EMPTY
Selected: ['AATT', 'GCGC']
```
- `" aaTT "` → `AATT`, length 4, selected.
- `"GCN"` contains N, so it is reported as uncertain.
- `""` is empty, so `EMPTY` is printed and `continue` skips to the next item.
- `"GCGC"` has length 4, so it is selected.

**(b)** The cleaned sequence is `AATT`, and its length is **4**.

**(c)** `break` ends the loop at the empty string, so `GCGC` is never reached:
```text
Selected: ['AATT']
```

**(d)**
```python
    elif len(sequence) >= 4:
        if sequence.count("C") >= 2:
            selected.append(sequence)
```
With this change only `GCGC` is selected. `AATT` has no C.

**(e)**

| Iteration | number | total |
|---|---|---|
| 1 | 2 | 2 |
| 2 | 5 | 7 |
| 3 | 1 | 8 |

**(f)**
```python
if len(sequence) >= 4 and "N" not in sequence:
    print("ACCEPTED")
```

---

## Question 4 — Functions and tests

**(a)** `AATTGC` has A + T = 2 + 2 = 4 out of 6 bases.
100 × 4 / 6 = **66.66666666666667** is printed.

The final line fails because the function **prints** the value but does not **return** it. So it returns `None`, and `None + 5` raises a **TypeError**.

**(b)**
```python
def at_percentage(sequence):
    sequence = sequence.strip().upper()
    if len(sequence) == 0:
        return None
    at_count = sequence.count("A") + sequence.count("T")
    percentage = 100 * at_count / len(sequence)
    return percentage
```

**(c)**
```python
assert at_percentage(" aatt ") == 100.0
assert at_percentage("GGCC") == 0.0
assert at_percentage(" ") is None
```

**(d)**
- `count_symbol("ANNCT")` → **2** (uses the default symbol `"N"`)
- `count_symbol("ANNCT", "T")` → **1**

**(e)** The `return` must sit outside the loop:
```python
def count_g(sequence):
    total = 0
    for base in sequence:
        if base == "G":
            total += 1
    return total
```

---

## Question 5 — Translation and dictionaries

**(a)** The codons examined are `ATG`, `GAA`, `TTC` and `TAA`. `TAA` is the stop codon, which breaks the loop.
Returned protein: **`MEF`**

**(b)** Returned value: **`"UNKNOWN CODON"`**. The codon responsible is **`CCC`** (the second codon), which is not in `codon_table`.

**(c)** Returned value: **`"ME"`**.
The length is 7, so the loop is `range(0, 7 − 2, 3)` = `range(0, 5, 3)`, which gives positions 0 and 3. Those are `ATG` → M and `GAA` → E. Position 6 is not produced because the stop value 5 is excluded. So the final `A` is never read. It is an incomplete codon and is ignored.

**(d)**
```python
for record in records:
    if record["length"] >= 6:
        print(record["id"])
```
This prints `Q` and `R`.

**(e)**
```python
{'A': 2, 'G': 2}
```

---

## Question 6 — FASTA parser

**(a)**
```python
{'region_P': 'ACGTAA', 'region_Q': 'TTGC', 'region_R': 'GGCC'}
```

**(b)** Right after `>region_Q second region` is processed:
- `current_id = 'region_Q'`
- `parts = []`
- `records = {'region_P': 'ACGTAA'}`

**(c)** Without the final `if` block, the last record is never saved:
```python
{'region_P': 'ACGTAA', 'region_Q': 'TTGC'}
```

**(d)**
```python
with open("long_regions.fasta", "w") as output:
    for identifier, sequence in records.items():
        if len(sequence) >= 5:
            output.write(">" + identifier + "\n")
            output.write(sequence + "\n")
```
Only `region_P` (6 bases) is written.

**(e)**
```python
for identifier, sequence in records.items():
    print(identifier, len(sequence))
```
Output:
```text
region_P 6
region_Q 4
region_R 4
```

---

## Question 7 — Sequence comparison

**(a)** `hamming("AACGT", "ATCGC")` → **2**

| Pos | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| first | A | A | C | G | T |
| second | A | T | C | G | C |
| differ? | | ✗ | | | ✗ |

**(b)** It returns **`None`**. The condition `len(first) != len(second)` is true, since 3 ≠ 4.

**(c)** **`[2, 5]`**

**(d)** It returns **`[]`**. `zip` stops at the shorter sequence, so only the first three pairs are compared (A/A, A/A, C/C). The final **`C` at position 4 of `"AACC"`** is never compared, so the length difference goes unnoticed.

**(e)**
```python
def unequal_positions(first, second):
    if len(first) != len(second):
        return None
    positions = []
    for index, (a, b) in enumerate(zip(first, second)):
        if a != b:
            positions.append(index + 1)
    return positions
```

---

## Question 8 — Needleman–Wunsch global alignment

Scoring: match +2, mismatch −1, gap −2. Sequence 1 (`AT`) runs down the rows and sequence 2 (`AGT`) runs across the columns.

**(a)** **P = 2, Q = 0, R = 1, S = 2**

|   | – | A | G | T |
|---|---|---|---|---|
| **–** | 0 | −2 | −4 | −6 |
| **A** | −2 | **2** | **0** | −2 |
| **T** | −4 | 0 | **1** | **2** |

- P (A/A): diag 0 + 2 = **2**; above −2 − 2 = −4; left −2 − 2 = −4
- Q (A/G): diag −2 − 1 = −3; above −4 − 2 = −6; left 2 − 2 = **0**
- S (T/T): diag 0 + 2 = **2**; above −2 − 2 = −4; left 1 − 2 = −1

**(b)** R (row T, column G):
- Diagonal: P + mismatch = 2 + (−1) = **1**
- Above: Q + gap = 0 + (−2) = −2
- Left: 0 + gap = 0 + (−2) = −2

**R = max(1, −2, −2) = 1** (from the diagonal)

**(c)** Traceback:
1. S = 2 comes from the **diagonal** (Q + 2 for T/T match) → `T` / `T`
2. Q = 0 comes from the **left** (P − 2) → `-` / `G`
3. P = 2 comes from the **diagonal** (0 + 2 for A/A match) → `A` / `A`

```text
Sequence 1:  A - T
Sequence 2:  A G T
```

**(d)** Score = A/A match (+2) + gap (−2) + T/T match (+2) = **2**. This equals the bottom-right cell.

**(e)** With gap = −3:
- First row: **0, −3, −6, −9**
- First column: **0, −3, −6**

**(f)**
```python
dp[i, j] = max(diagonal, above, left)
```

---

## Question 9 — Enzyme kinetics (Lineweaver–Burk)

**(a)**
- x = 1/substrate: **0.5** and **0.25** mM⁻¹ (third value: 0.125)
- y = 1/velocity: **1/20 = 0.05** and **1/30 ≈ 0.0333** min/µmol (third value: 0.025)

**(b)**
- vmax = 1 / intercept = 1 / (1/60) = **60 µmol/min**
- km = slope × vmax = (1/15) × 60 = **4 mM**

**(c)** fitted_y = (1/15)(0.25) + 1/60 = 1/60 + 1/60 = **1/30 ≈ 0.0333 min/µmol**. This matches the observed y at that point.

**(d)**
```python
def michaelis_menten(substrate, vmax, km):
    return vmax * substrate / (km + substrate)
```

**(e)**
- `michaelis_menten(4, 60, 4)` = 60 × 4 / 8 = **30.0** µmol/min (half of vmax, because substrate = km)
- `michaelis_menten(8, 60, 4)` = 60 × 8 / 12 = **40.0** µmol/min

**(f)**
```python
plt.scatter(x, y, label="Observed")
plt.plot(x, fitted_y, label="Fitted")
plt.xlabel("1/[S] (1/mM)")
plt.ylabel("1/v (min/µmol)")
plt.legend()
plt.show()
```
