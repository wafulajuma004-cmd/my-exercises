# SBI 811: Computer Programming in Bioinformatics — Examination Practice (Questions & Answers)

This is the SBI 811 practice paper with a worked answer under every question: 30 multiple-choice items and structured Questions 2–9. Every code answer was checked by running the code.

**Instructions from the paper:** Attempt all questions. For Question 1, select one best answer for each item. Read the supplied code, files, tables and output before answering. Show calculations where requested and preserve Python indentation. Assume required libraries are imported unless an import is shown.

---

## Question 1 — Multiple choice

Select one best answer for each item.

### 1. What does the final `pwd` command display?
```bash
$ pwd
/home/student/rna_project/data/raw
$ cd ../..
$ pwd
```
A) /home/student · B) /home/student/rna_project/data · C) /home/student/rna_project · D) /home/student/rna_project/data/raw

**Answer: C.** `cd ../..` goes up two levels: `raw` → `data` → `rna_project`.

### 2. Which command copies reads.fasta to results while preserving the original?
Current directory: `/home/student/project`. Existing file: `data/reads.fasta`. Existing directory: `results/`.

A) `cp data/reads.fasta results/` · B) `mv data/reads.fasta results/` · C) `cd data/reads.fasta results/` · D) `rm data/reads.fasta`

**Answer: A.** `cp` copies and keeps the original. `mv` would move it.

### 3. For the displayed file, what does `grep -c '^>' proteins.fasta` print?
```text
>protein_X
MKT
AA
>protein_Y
GGL
>protein_Z
WQ
```
A) 9 · B) 6 · C) 7 · D) 3

**Answer: D.** There are three header lines starting with `>`. `-c` counts matching lines.

### 4. Which two lines are displayed by `tail -n 2 records.fasta`?
```text
>alpha
ACGT
>beta
GGTT
```
A) >alpha and ACGT · B) >beta and GGTT · C) ACGT and >beta · D) All four lines

**Answer: B.** The last two lines are `>beta` and `GGTT`.

### 5. What identifiers does this command print?
File `annotation.tsv` (tab-separated):
```text
geneP  gene  10   70
geneP  CDS   15   65
geneQ  gene  90  140
```
```bash
awk '$2=="gene" {print $1}' annotation.tsv
```
A) geneP and geneQ · B) geneQ only · C) geneP, geneP, geneQ · D) geneP only

**Answer: A.** Only rows where column 2 is `gene`: geneP and geneQ.

### 6. Which command preserves the existing file and adds the new line?
`results.txt` already contains `sample_P`. The new line to add is `sample_Q`.

A) `echo sample_Q > results.txt` · B) `cat > results.txt` · C) `echo sample_Q >> results.txt` · D) `rm results.txt`

**Answer: C.** `>>` appends. `>` would overwrite the file.

### 7. A student records changes with `git commit`, then sees the status below. What next uploads the commit?
```text
Your branch is ahead of origin/main by 1 commit.
```
A) `git pull` · B) `git push` · C) `git add` · D) `git status`

**Answer: B.** The commit is local. `git push` uploads it to `origin`.

### 8. Which file is selected for the next commit?
```bash
git add scripts/length_report.py
git status
# Changes to be committed:
#   new file: scripts/length_report.py
```
A) All files in data/ · B) Only README.md · C) No file · D) scripts/length_report.py

**Answer: D.** Only the staged file, `scripts/length_report.py`.

### 9. Which listed untracked file matches the supplied ignore patterns?
`.gitignore` contains `*.bam` and `__pycache__/`. Untracked files: report.py, alignment.bam, README.md, genes.fasta.

A) alignment.bam · B) report.py · C) README.md · D) genes.fasta

**Answer: A.** `alignment.bam` matches `*.bam`.

### 10. What is printed?
```python
raw = " ggTa\n"
clean = raw.strip().upper()
print(clean)
```
A) 'ggTa' · B) ' GGTA' · C) 'GGTA' · D) 'GGTA\n'

**Answer: C.** `strip()` removes the spaces and `\n`, and `upper()` gives `GGTA`. `print` shows it without quotes.

### 11. What is printed?
```python
dna = "GATTACA"
print(dna[-3:])
```
A) GAT · B) TAC · C) ATT · D) ACA

**Answer: D.** `[-3:]` gives the last three characters: `ACA`.

### 12. What is printed?
```python
dna = "ATGC"
print(dna[::-1])
```
A) ATGC · B) CGTA · C) TACG · D) GCAT

**Answer: B.** `[::-1]` reverses the string: `CGTA`.

### 13. What is printed?
```python
length = "9"
print(int(length) // 2)
```
A) 9 · B) 4.5 · C) 4 · D) A TypeError

**Answer: C.** `int("9") // 2` is floor division, giving `4`.

### 14. What is printed?
```python
sequence = "AN"
if len(sequence) < 3:
    label = "SHORT"
elif "N" in sequence:
    label = "UNCERTAIN"
else:
    label = "READY"
print(label)
```
A) SHORT · B) READY · C) UNCERTAIN · D) Both SHORT and UNCERTAIN

**Answer: A.** `len("AN") = 2 < 3` → `SHORT`. Once one branch runs, the later ones are skipped.

### 15. What list is printed?
```python
codons = []
for start in range(0, 9, 3):
    codons.append(start)
print(codons)
```
A) [0, 3, 6, 9] · B) [3, 6, 9] · C) [0, 1, 2] · D) [0, 3, 6]

**Answer: D.** `range(0, 9, 3)` → 0, 3, 6. The stop value 9 is excluded.

### 16. What is printed?
```python
count = 0
for base in "CTCC":
    if base == "C":
        count += 1
print(count)
```
A) 1 · B) 3 · C) 2 · D) 4

**Answer: B.** `CTCC` has three C's.

### 17. What is printed?
```python
result = ""
for base in "ACNT":
    if base == "N":
        break
    result += base
print(result)
```
A) AC · B) ACT · C) ACNT · D) NT

**Answer: A.** The loop stops at `N`, so the result is `AC`.

### 18. What is printed?
```python
samples = ["P", "Q"]
samples.append("R")
samples[0] = "X"
print(samples)
```
A) ["P", "Q", "R"] · B) ["P", "X", "R"] · C) ["X", "R"] · D) ["X", "Q", "R"]

**Answer: D.** After the append it is `["P","Q","R"]`. Then index 0 becomes `"X"`.

### 19. What is printed?
```python
def add_gap(sequence, gap="-"):
    return sequence + gap

print(add_gap("AC", "--"))
```
A) AC- · B) --AC · C) AC-- · D) None

**Answer: C.** The default gap is overridden by `"--"`, giving `AC--`.

### 20. What is printed before the final line fails?
```python
def length_of(sequence):
    print(len(sequence))

result = length_of("AACGT")
print(result + 2)
```
A) 7 · B) 5 · C) None · D) Nothing

**Answer: B.** The function prints `5` and returns `None`, so `None + 2` raises a TypeError.

### 21. Which assertion fails?
```python
def count_t(sequence):
    return sequence.count("T")
# Each statement below is considered separately.
```
A) `assert count_t("TTG") == 2` · B) `assert count_t("") == 0` · C) `assert count_t("AT") == 1` · D) `assert count_t("AAA") == 1`

**Answer: D.** `"AAA".count("T")` is 0, not 1.

### 22. What is printed?
```python
counts = {"A": 1, "C": 2}
counts["A"] = counts["A"] + 2
print(counts["A"])
```
A) 3 · B) 2 · C) 1 · D) A KeyError

**Answer: A.** 1 + 2 = 3.

### 23. What is printed?
```python
record = {"id": "gene_Q", "length": 15}
print(record.get("species", "Not recorded"))
```
A) gene_Q · B) Not recorded · C) 15 · D) A KeyError

**Answer: B.** The key is missing, so `.get` returns the default.

### 24. What protein is printed?
```python
table = {"ATG": "M", "AAA": "K", "TGA": "*"}
protein = ""
for codon in ["ATG", "AAA", "TGA"]:
    if table[codon] == "*":
        break
    protein += table[codon]
print(protein)
```
A) M · B) MK* · C) MK · D) ATGAAA

**Answer: C.** `M`, then `K`, then the stop codon breaks the loop before `*` is added.

### 25. What is stored in `text`?
File `note.txt` contains exactly:
```text
ACT
GGA
```
```python
with open("note.txt", "r") as handle:
    text = handle.readline()
```
A) "ACTGGA" · B) "ACT\n" · C) ["ACT", "GGA"] · D) "GGA\n"

**Answer: B.** `readline()` returns the first line including its newline: `"ACT\n"`.

### 26. What does the file contain after the code runs?
File `report.txt` initially contains `old result`.
```python
with open("report.txt", "w") as handle:
    handle.write("new result\n")
```
A) Only old result · B) Both lines · C) Only new result · D) An empty file

**Answer: C.** Mode `"w"` truncates the file before writing.

### 27. The lines are processed as shown. What is the final value of `parts`?
```python
parts = []
for line in ["ACT\n", "GG\n"]:
    parts.append(line.strip())
```
A) ["ACT", "GG"] · B) "ACTGG" · C) ["ACT\n", "GG\n"] · D) []

**Answer: A.** `strip()` removes the newlines: `["ACT", "GG"]`.

### 28. What distance is printed?
```python
distance = 0
for a, b in zip("GCTA", "GATA"):
    if a != b:
        distance += 1
print(distance)
```
A) 0 · B) 4 · C) 2 · D) 1

**Answer: D.** Only position 2 differs (C vs A).

### 29. What is printed by this alignment-cell calculation?
```python
diagonal = -2 + 2
above = 1 - 2
left = -1 - 2
print(max(diagonal, above, left))
```
A) 0 · B) -1 · C) -3 · D) 2

**Answer: A.** max(0, −1, −3) = 0.

### 30. What is printed?
```python
def rate(s, vmax, km):
    return vmax * s / (km + s)

print(rate(3, 80, 3))
```
A) 20.0 · B) 40.0 · C) 80.0 · D) 240.0

**Answer: B.** 80 × 3 / (3 + 3) = 40.0.

### Question 1 answer summary

| 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| C | A | D | B | A | C | B | D | A | C | D | B | C | A | D |

| 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 | 24 | 25 | 26 | 27 | 28 | 29 | 30 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| B | A | D | C | B | D | A | B | C | B | C | A | D | A | B |

---

## Question 2 — Shell and Git

> A student is currently in `/home/student/protein_project/scripts`. The project already has `data`, `scripts` and `results` directories. The file `data/proteins.fasta` contains:
> ```text
> >pep_1 enzyme
> MKTA
> >pep_2 transporter
> GGLL
> >pep_3 enzyme
> ACDE
> ```

**(a) Write a command to move from scripts to the project root. Then write a command to list the contents of data.**
```bash
cd ..
ls data
```

**(b) Write a command that copies proteins.fasta into results as proteins_backup.fasta. Preserve the original.**
```bash
cp data/proteins.fasta results/proteins_backup.fasta
```

**(c) Write the exact output from each command below.**
```bash
grep '^>' data/proteins.fasta
grep -c 'enzyme' data/proteins.fasta
```
Answer:
```text
>pep_1 enzyme
>pep_2 transporter
>pep_3 enzyme

2
```

**(d) Complete the command to count records by passing the header lines to wc.**
`grep '^>' data/proteins.fasta __________ wc -l`

Use a pipe:
```bash
grep '^>' data/proteins.fasta | wc -l
```
This prints `3`.

**(e) The commands below are in the wrong order. Rewrite them to inspect changes, stage only the new script, commit it, and upload it. Assume no remote changes need downloading.**
```bash
git push
git add scripts/protein_lengths.py
git status
git commit -m "Add protein length report"
```
Correct order:
```bash
git status
git add scripts/protein_lengths.py
git commit -m "Add protein length report"
git push
```

**(f) The untracked files include data/reads.bam and scripts/protein_lengths.py. An existing .gitignore contains `*.bam`. Which file is excluded by that pattern?**

`data/reads.bam` is excluded by `*.bam`. `scripts/protein_lengths.py` is still untracked and can be added.

---

## Question 3 — Loops and conditions

> Read the complete program.
> ```python
> raw_sequences = [" aaTT ", "GCN", "", "GCGC"]
> selected = []
>
> for raw in raw_sequences:
>     sequence = raw.strip().upper()
>     if len(sequence) == 0:
>         print("EMPTY")
>         continue
>     if "N" in sequence:
>         print(sequence, "UNCERTAIN")
>     elif len(sequence) >= 4:
>         selected.append(sequence)
>
> print("Selected:", selected)
> ```

**(a) Write every line printed, in order.**
```text
GCN UNCERTAIN
EMPTY
Selected: ['AATT', 'GCGC']
```
- `" aaTT "` → `AATT`, length 4, selected.
- `"GCN"` contains N, so it is reported as uncertain.
- `""` is empty, so `EMPTY` is printed and `continue` skips to the next item.
- `"GCGC"` has length 4, so it is selected.

**(b) State the cleaned sequence and its length for the first input.**

The cleaned sequence is `AATT`, and its length is **4**.

**(c) If `continue` is replaced with `break`, write the resulting final line beginning with `Selected:`.**

`break` ends the loop at the empty string, so `GCGC` is never reached:
```text
Selected: ['AATT']
```

**(d) Replace `selected.append(sequence)` with code that adds the sequence only if its C count is at least 2. Keep the existing length condition.**
```python
    elif len(sequence) >= 4:
        if sequence.count("C") >= 2:
            selected.append(sequence)
```
With this change only `GCGC` is selected. `AATT` has no C.

**(e) Trace the value of `total` after each iteration.**
```python
total = 0
for number in [2, 5, 1]:
    total = total + number
```

| Iteration | number | total |
|---|---|---|
| 1 | 2 | 2 |
| 2 | 5 | 7 |
| 3 | 1 | 8 |

**(f) Complete the condition so that a sequence is accepted only when its length is at least 4 and it contains no N.**
```python
if len(sequence) >= 4 and "N" not in sequence:
    print("ACCEPTED")
```

---

## Question 4 — Functions and tests

> A student wants a reusable AT-percentage function.
> ```python
> def at_percentage(sequence):
>     sequence = sequence.strip().upper()
>     at_count = sequence.count("A") + sequence.count("T")
>     percentage = 100 * at_count / len(sequence)
>     print(percentage)
>
> result = at_percentage("AATTGC")
> print(result + 5)
> ```

**(a) Calculate the percentage printed during the function call. Identify why the final line fails.**

`AATTGC` has A + T = 2 + 2 = 4 out of 6 bases.
100 × 4 / 6 = **66.66666666666667** is printed.

The final line fails because the function **prints** the value but does not **return** it. So it returns `None`, and `None + 5` raises a **TypeError**.

**(b) Rewrite the complete function to return the percentage and to return None for an empty cleaned sequence.**
```python
def at_percentage(sequence):
    sequence = sequence.strip().upper()
    if len(sequence) == 0:
        return None
    at_count = sequence.count("A") + sequence.count("T")
    percentage = 100 * at_count / len(sequence)
    return percentage
```

**(c) Complete these tests for the corrected function.**
```python
assert at_percentage(" aatt ") == 100.0
assert at_percentage("GGCC") == 0.0
assert at_percentage(" ") is None
```

**(d) A second function is shown below. State the value of each call.**
```python
def count_symbol(sequence, symbol="N"):
    return sequence.count(symbol)

count_symbol("ANNCT")
count_symbol("ANNCT", "T")
```
- `count_symbol("ANNCT")` → **2** (uses the default symbol `"N"`)
- `count_symbol("ANNCT", "T")` → **1**

**(e) The following function should count all G bases, but returns too early. Rewrite it correctly.**
```python
def count_g(sequence):
    total = 0
    for base in sequence:
        if base == "G":
            total += 1
        return total
```
The `return` must sit outside the loop:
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

> The program uses a deliberately small codon dictionary.
> ```python
> codon_table = {"ATG": "M", "GAA": "E", "TTC": "F", "TAA": "*"}
>
> def translate(sequence):
>     protein = ""
>     for position in range(0, len(sequence) - 2, 3):
>         codon = sequence[position:position + 3]
>         if codon not in codon_table:
>             return "UNKNOWN CODON"
>         amino_acid = codon_table[codon]
>         if amino_acid == "*":
>             break
>         protein += amino_acid
>     return protein
> ```

**(a) For ATGGAATTCTAA, list the codons examined and the returned protein.**

The codons examined are `ATG`, `GAA`, `TTC` and `TAA`. `TAA` is the stop codon, which breaks the loop.
Returned protein: **`MEF`**

**(b) State the returned value for ATGCCCTTC and identify the codon responsible.**

Returned value: **`"UNKNOWN CODON"`**. The codon responsible is **`CCC`** (the second codon), which is not in `codon_table`.

**(c) State the returned value for ATGGAAA. Explain what happens to the final A using the loop boundaries.**

Returned value: **`"ME"`**.
The length is 7, so the loop is `range(0, 7 − 2, 3)` = `range(0, 5, 3)`, which gives positions 0 and 3. Those are `ATG` → M and `GAA` → E. Position 6 is not produced because the stop value 5 is excluded. So the final `A` is never read. It is an incomplete codon and is ignored.

**(d) Complete the loop to print identifiers for records with length at least 6.**
```python
records = [
    {"id": "P", "length": 5},
    {"id": "Q", "length": 8},
    {"id": "R", "length": 6}
]
```
```python
for record in records:
    if record["length"] >= 6:
        print(record["id"])
```
This prints `Q` and `R`.

**(e) Write the resulting dictionary after this code runs.**
```python
counts = {}
for base in "AGGA":
    if base not in counts:
        counts[base] = 0
    counts[base] += 1
print(counts)
```
```python
{'A': 2, 'G': 2}
```

---

## Question 6 — FASTA parser

> The file `regions.fasta` contains:
> ```text
> >region_P first region
> ACGT
> AA
> >region_Q second region
> TTGC
> >region_R third region
> GG
> CC
> ```
> Read the parser.
> ```python
> records = {}
> current_id = None
> parts = []
>
> with open("regions.fasta", "r") as handle:
>     for line in handle:
>         clean = line.strip()
>         if clean.startswith(">"):
>             if current_id is not None:
>                 records[current_id] = "".join(parts)
>             current_id = clean[1:].split()[0]
>             parts = []
>         else:
>             parts.append(clean)
>
> if current_id is not None:
>     records[current_id] = "".join(parts)
> ```

**(a) Write the completed records dictionary.**
```python
{'region_P': 'ACGTAA', 'region_Q': 'TTGC', 'region_R': 'GGCC'}
```

**(b) Immediately after `>region_Q second region` is processed, state current_id, parts and the contents of records.**
- `current_id = 'region_Q'`
- `parts = []`
- `records = {'region_P': 'ACGTAA'}`

**(c) Delete the final `if` block after the loop. Write the dictionary that would now be produced.**

Without the final `if` block, the last record is never saved:
```python
{'region_P': 'ACGTAA', 'region_Q': 'TTGC'}
```

**(d) Complete the code to save records with at least 5 bases.**
```python
with open("long_regions.fasta", "w") as output:
    for identifier, sequence in records.items():
        if len(sequence) >= 5:
            output.write(">" + identifier + "\n")
            output.write(sequence + "\n")
```
Only `region_P` (6 bases) is written.

**(e) Write a loop that prints each identifier and its sequence length from the completed dictionary.**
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

> Two sequence-comparison functions are being checked.
> ```python
> def hamming(first, second):
>     if len(first) != len(second):
>         return None
>     distance = 0
>     for a, b in zip(first, second):
>         if a != b:
>             distance += 1
>     return distance
>
> def unequal_positions(first, second):
>     positions = []
>     for index, (a, b) in enumerate(zip(first, second)):
>         if a != b:
>             positions.append(index + 1)
>     return positions
> ```

**(a) State the returned value of `hamming("AACGT", "ATCGC")`. Show the compared base pairs.**

It returns **2**.

| Pos | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| first | A | A | C | G | T |
| second | A | T | C | G | C |
| differ? | | ✗ | | | ✗ |

**(b) State the returned value of `hamming("AAC", "AACC")`. Identify the condition producing it.**

It returns **`None`**. The condition `len(first) != len(second)` is true, since 3 ≠ 4.

**(c) State the returned list from `unequal_positions("AACGT", "ATCGC")`. Positions in this report start at 1.**

**`[2, 5]`**

**(d) The second function has no equal-length check. State the returned list for `unequal_positions("AAC", "AACC")` and explain which final base is not compared.**

It returns **`[]`**. `zip` stops at the shorter sequence, so only the first three pairs are compared (A/A, A/A, C/C). The final **`C` at position 4 of `"AACC"`** is never compared, so the length difference goes unnoticed.

**(e) Add a guard at the beginning of `unequal_positions` so that unequal-length inputs return None.**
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

> Align sequence 1 `AT` with sequence 2 `AGT` using global Needleman–Wunsch alignment. Sequence 1 runs vertically. Use match +2, mismatch −1 and gap −2. Each internal cell stores the maximum of diagonal + match/mismatch, above + gap, and left + gap.
>
> |   | – | A | G | T |
> |---|---|---|---|---|
> | **–** | 0 | −2 | −4 | −6 |
> | **A** | −2 | P | Q | −2 |
> | **T** | −4 | 0 | R | S |

**(a) Replace P, Q, R and S with their correct values.**

**P = 2, Q = 0, R = 1, S = 2**

|   | – | A | G | T |
|---|---|---|---|---|
| **–** | 0 | −2 | −4 | −6 |
| **A** | −2 | **2** | **0** | −2 |
| **T** | −4 | 0 | **1** | **2** |

- P (A/A): diag 0 + 2 = **2**; above −2 − 2 = −4; left −2 − 2 = −4
- Q (A/G): diag −2 − 1 = −3; above −4 − 2 = −6; left 2 − 2 = **0**
- S (T/T): diag 0 + 2 = **2**; above −2 − 2 = −4; left 1 − 2 = −1

**(b) For R, show all three candidate calculations and identify the selected value.**

R is in row T, column G:
- Diagonal: P + mismatch = 2 + (−1) = **1**
- Above: Q + gap = 0 + (−2) = −2
- Left: 0 + gap = 0 + (−2) = −2

**R = max(1, −2, −2) = 1** (from the diagonal)

**(c) Trace back from bottom-right to top-left. Choose a direction whose calculation produces the current value. Write an optimal alignment in the original sequence order.** *(A diagonal adds two bases; up adds a sequence-1 base against a gap; left adds a gap against a sequence-2 base.)*

Traceback:
1. S = 2 comes from the **diagonal** (Q + 2 for T/T match) → `T` / `T`
2. Q = 0 comes from the **left** (P − 2) → `-` / `G`
3. P = 2 comes from the **diagonal** (0 + 2 for A/A match) → `A` / `A`

```text
Sequence 1:  A - T
Sequence 2:  A G T
```

**(d) Score your alignment using the supplied scoring system.**

Score = A/A match (+2) + gap (−2) + T/T match (+2) = **2**. This equals the bottom-right cell.

**(e) If the gap score changes to −3, write the new first row and first column.**
```python
for j in range(4):
    dp[0, j] = j * gap
for i in range(3):
    dp[i, 0] = i * gap
```
- First row: **0, −3, −6, −9**
- First column: **0, −3, −6**

**(f) Complete the blank so that the program uses the stated maximum-score rule.**
```python
diagonal = dp[i-1, j-1] + score
above = dp[i-1, j] + gap
left = dp[i, j-1] + gap
dp[i, j] = max(diagonal, above, left)
```

---

## Question 9 — Enzyme kinetics (Lineweaver–Burk)

> An enzyme-analysis program is supplied. Substrate is measured in mM and velocity in µmol/min.
> ```python
> substrate = np.array([2.0, 4.0, 8.0])
> velocity = np.array([20.0, 30.0, 40.0])
>
> x = 1 / substrate
> y = 1 / velocity
> slope, intercept = np.polyfit(x, y, 1)
> vmax = 1 / intercept
> km = slope * vmax
> fitted_y = slope * x + intercept
> ```
> For the fitted parameters, use slope = 1/15 and intercept = 1/60. Keep these fractions until the final calculation.

**(a) Calculate the first two values in x and the first two in y.**
- x = 1/substrate: **0.5** and **0.25** mM⁻¹ (third value: 0.125)
- y = 1/velocity: **1/20 = 0.05** and **1/30 ≈ 0.0333** min/µmol (third value: 0.025)

**(b) Use the assignments in the program to calculate vmax and km, including their units.**
- vmax = 1 / intercept = 1 / (1/60) = **60 µmol/min**
- km = slope × vmax = (1/15) × 60 = **4 mM**

**(c) Calculate fitted_y when x = 0.25.**

fitted_y = (1/15)(0.25) + 1/60 = 1/60 + 1/60 = **1/30 ≈ 0.0333 min/µmol**. This matches the observed y at that point.

**(d) Complete the function using v = vmax × substrate / (km + substrate).**
```python
def michaelis_menten(substrate, vmax, km):
    return vmax * substrate / (km + substrate)
```

**(e) State the returned values of `michaelis_menten(4, 60, 4)` and `michaelis_menten(8, 60, 4)`.**
- `michaelis_menten(4, 60, 4)` = 60 × 4 / 8 = **30.0** µmol/min (half of vmax, because substrate = km)
- `michaelis_menten(8, 60, 4)` = 60 × 8 / 12 = **40.0** µmol/min

**(f) Complete the plotting code for the reciprocal observations and fitted line. Add suitable axis labels with reciprocal units.**
```python
plt.scatter(x, y, label="Observed")
plt.plot(x, fitted_y, label="Fitted")
plt.xlabel("1/[S] (1/mM)")
plt.ylabel("1/v (min/µmol)")
plt.legend()
plt.show()
```
