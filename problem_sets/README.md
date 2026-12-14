# Problem Sets — Econometrics and Causal Inference (FGV EPGE 2026)

Numbered references to tables, figures, equations, sections, and results in the problem sets refer to the [Lecture Notes](../notes/Econometrics_and_Causal_Inference.pdf).

## Problem Set 1 — Potential Outcomes, Randomized Experiments, and Selection on Observables (Chapters 1–2)

- **Due date:** Wednesday, December 2, 2026 (deliver in class)
- **PDF:** [`PS1/problem_set_01.pdf`](PS1/problem_set_01.pdf)
- **Data:** [`PS1/job_training.csv`](PS1/job_training.csv)
- **Solutions:** [`PS1/solutions_ps1.pdf`](PS1/solutions_ps1.pdf)

### Codebook: `job_training.csv` (Problem Set 1, Problem 10)

2,935 workers: participants in a job-training program (`sample = program`), an experimental control group (`experimental_control`), and a comparison group from a national household survey (`survey`). Comma-separated with variable names in the first row.

| Variable | Description |
|---|---|
| `id` | Worker identifier |
| `sample` | `program`, `experimental_control`, or `survey` |
| `treat` | 1 if the worker participated in the program; 0 otherwise |
| `age` | Age in years |
| `educ` | Years of schooling |
| `black`, `hisp` | 1 if Black; 1 if Hispanic |
| `married` | 1 if married |
| `nodegree` | 1 if no high-school degree |
| `re74`, `re75` | Earnings in 1974 and 1975 (before the program), US dollars |
| `re78` | Earnings in 1978 (after the program), US dollars |

## Problem Set 2 — Instrumental Variables and Regression Discontinuity Designs (Chapters 3–4)

- **Due date:** Friday, December 11, 2026, at 9:00 AM
- **Submission rule:** Submit the 6 exercises marked with `*` (Problems 2\*, 3\*, 5\*, 7\*, 8\*, and 12\*). The remaining 6 exercises are recommended for practice.
- **PDF:** [`PS2/problem_set_02.pdf`](PS2/problem_set_02.pdf)
- **Data:** [`PS2/drinking_age.csv`](PS2/drinking_age.csv) (Problem 12\*, required) · [`PS2/family_size.csv`](PS2/family_size.csv) (Problem 6, practice)
- **Solutions:** [`PS2/solutions_ps2.pdf`](PS2/solutions_ps2.pdf)

### Codebook: `drinking_age.csv` (Problem Set 2, Problem 12\*)

48 one-month age cells covering US young adults aged 19–23. All outcome variables are death rates per 100,000 person-years. Comma-separated with variable names in the first row.

| Variable | Description |
|---|---|
| `agecell` | Age at the midpoint of the one-month cell, in years |
| `all` | Deaths from all causes |
| `mva` | Motor vehicle accidents |
| `suicide` | Suicide |
| `homicide` | Homicide |
| `alcohol` | Alcohol-related causes (for example, alcohol poisoning) |
| `drugs` | Drug-related causes |
| `internal` | Internal causes (diseases) |
| `external`, `other_external` | All external causes; external causes not listed separately above |

### Codebook: `family_size.csv` (Problem Set 2, Problem 6 — practice)

394,840 mothers aged 21–35 with at least two children, from the 1980 US Census. Comma-separated with variable names in the first row.

| Variable | Description |
|---|---|
| `morekids` | 1 if the mother has more than two children; 0 if exactly two |
| `samesex` | 1 if her first two children are of the same sex; 0 otherwise |
| `boys2`, `girls2` | 1 if her first two children are both boys; both girls |
| `boy1st`, `boy2nd` | 1 if the first (second) child is a boy |
| `age`, `agefst` | Mother's age and age at first birth (in years) |
| `educ` | Mother's years of schooling |
| `black`, `hisp`, `othrace` | Race/ethnicity indicators (white is the omitted group) |
| `married` | 1 if married once, spouse present, first child born within marriage |
| `worked` | 1 if the mother worked for pay in 1979 |
| `weeks`, `hours` | Weeks worked and usual hours worked per week in 1979 |
| `labinc` | Labor income in 1979, in 1995 US dollars |

## Problem Set 3 — Difference-in-Differences and Event Studies (Chapters 5–6)

- **PDF:** [`PS3/problem_set_03.pdf`](PS3/problem_set_03.pdf)
- **Solutions:** [`PS3/solutions_ps3.pdf`](PS3/solutions_ps3.pdf)
