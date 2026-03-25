---
name: empirical-code-reviewer
description: >
  Review, audit, and improve empirical research code (Stata, Python, R) for
  finance and economics projects. Use this skill whenever the user asks to
  review, check, audit, critique, or improve code for empirical research —
  especially when they mention data merging, cleaning, regression analysis,
  panel data, IPEDS, administrative datasets, or reproducibility. Also trigger
  when users say things like "check my do-file", "review my Python script",
  "is my merge correct", "help me clean this dataset", or "how should I
  organize my project". The skill applies a comprehensive checklist distilled
  from Gentzkow & Shapiro, Julian Reif, Sean Higgins, and Guangli Lu, covering
  data quality, merge integrity, reproducibility, project structure, and
  analysis best practices.
---

# Empirical Research Code Reviewer

This skill reviews empirical research code (Stata, Python, R) against a
comprehensive set of best practices distilled from leading finance/economics
faculty guides. When code or a description of code is shared, systematically
check all relevant categories below and flag violations as **[CRITICAL]**,
**[WARNING]**, or **[SUGGESTION]**.

---

## How to Run a Review

1. Read the code or description provided by the user.
2. Work through each category below that is relevant to the code shown.
3. For each issue found, state: what the problem is, why it matters, and the
   correct fix (with a code example where possible).
4. End with a prioritized summary table.

Use these severity labels:
- **[CRITICAL]** — Will likely produce wrong results, silent data errors, or
  irreproducibility. Fix before proceeding.
- **[WARNING]** — Reduces transparency, risks subtle errors, or violates
  reproducibility norms. Should fix.
- **[SUGGESTION]** — Best-practice improvement for clarity, efficiency, or
  robustness. Nice to have.

---

## Category 1 — Data Understanding & Initial Inspection

### 1.1 Identify the unit of observation
Before any processing, determine and document the unit of observation (e.g.,
firm-year, person-month). Check that a unique identifier actually is unique.

**Stata:**
```stata
isid firm_id year          // errors if not unique
duplicates report firm_id year
```

**Python:**
```python
assert df.duplicated(['firm_id', 'year']).sum() == 0, "Non-unique keys found"
df['dup'] = df.duplicated(['firm_id', 'year'], keep=False)
df[df['dup']].sort_values(['firm_id', 'year'])  # inspect duplicates
```

❌ **Flag if:** Code proceeds with merges or aggregations without ever
checking uniqueness.

### 1.2 Check data types and variable formats
```stata
describe         // data types
codebook var1    // ranges, missing, labels
```
```python
df.info()
df.dtypes
df.describe(percentiles=[.01,.05,.25,.5,.75,.95,.99])
```

### 1.3 Inspect missing values explicitly
```stata
misstable summarize
```
```python
df.isnull().sum()
df['var1'].isnull().value_counts()
```

**Decision rules for missing values (from Guangli Lu):**
- If missing means 0 (e.g., R&D = 0 for non-R&D firms): fill with 0 and
  document.
- If it is the main variable of interest: drop missings; never fill.
- If it is a control variable: run two specs (with and without); consider
  backfill/interpolation if panel — do **not** fill with industry average or 0.
- Watch for string "nan" masquerading as valid values in string columns.

### 1.4 Check variable distributions
For continuous variables, always inspect the full distribution — not just
mean/SD. Use detailed percentiles or histograms.
```python
df['var1'].describe(percentiles=[.01,.05,.1,.25,.5,.75,.9,.95,.99])
```
For categorical variables:
```stata
tab var1
```
```python
df['var1'].value_counts()
```

### 1.5 Use random samples for spot-checking, not head/tail
```python
df.sample(1000)  # NOT df.head() or df.tail()
# When checking an entity with multiple rows:
df.merge(df.sample(1000).drop_duplicates('firm_id')[['firm_id']], on='firm_id')
```
```stata
exampleobs 10     // skhiggins/StataTools -- unbiased random obs
```

---

## Category 2 — Merging Datasets

This is the highest-risk operation in empirical work. Every merge must be
explicitly checked.

### 2.1 Always use the merge indicator
**Stata:**
```stata
merge 1:1 firm_id year using "file2.dta", keep(1 2 3) gen(_merge)
tab _merge
// Expected: all = 3? Or is partial match intended?
assert _merge == 3 if [condition]   // assert expected outcome
```

**Python:**
```python
df3 = df1.merge(df2, on=['firm_id', 'year'], how='left', indicator=True)
print(df3['_merge'].value_counts())
# If match rate is unexpectedly low, check:
# 1. Data type mismatch: df1.dtypes vs df2.dtypes
# 2. Whitespace in string keys: df['firm_id'].str.strip()
# 3. Case mismatch: df['firm_id'].str.upper()
```

❌ **Flag if:** Any merge is done without checking the merge indicator or
without `tab _merge` / `.value_counts()`.

### 2.2 Check for key uniqueness before merging
A 1:m or m:1 merge is often intentional. An inadvertent m:m merge almost
always indicates a bug and will explode row counts silently.

```stata
isid firm_id year           // in the using dataset before merge
```

### 2.3 Pre-rename conflicting variables
When merging two datasets that share variable names (other than the key),
rename them explicitly before merging to avoid `_x`/`_y` suffixes.
```python
# Find overlap
vlist = [v for v in df1.columns if v in df2.columns and v != 'firm_id']
df2 = df2.rename(columns={v: v + '_df2' for v in vlist})
# Never leave _x / _y variables without renaming and documenting them
```

### 2.4 Check for row-count explosion after merging
```stata
// Before merge
count
// After merge
count
// If rows increased unexpectedly, you have a non-unique key issue
```
```python
print(f"Before: {len(df1)}, After merge: {len(df3)}")
assert len(df3) == len(df1), "Row count changed — check merge keys"
```

### 2.5 Deduplicate after merges
Many merges produce unintended duplicates. After every non-trivial merge:
```stata
duplicates report firm_id year
```
```python
assert df3.duplicated(['firm_id', 'year']).sum() == 0
```

---

## Category 3 — Data Cleaning & Transformations

### 3.1 Never modify raw input files
Raw data should be read-only. All cleaning should happen in scripts that
write to a separate `proc/` or `processed/` folder.

**Folder convention (Higgins / Reif):**
```
analysis/
  data/       ← raw, read-only
  proc/       ← processed/intermediate
  results/    ← figures, tables
  scripts/    ← code
```

### 3.2 Winsorize continuous variables
Always winsorize after defining the final regression sample.

```stata
winsor2 var1, cuts(1 99) suffix(_w)   // or your preferred command
```
```python
from scipy.stats.mstats import winsorize
df['var1_w'] = winsorize(df['var1'], limits=[0.01, 0.01])
```

**Thresholds:** Typically 1%/99%. Can use 5%/95% for noisier variables.
Document the choice and check against the literature. ❌ **Flag if:** No
winsorization before regression on any financial/accounting variable.

### 3.3 Check for implausible values
Finance data specific:
- Negative total assets or sales (unless explicitly meaningful)
- Leverage > 1 (check if intentional)
- Negative equity without explanation

These may indicate: (1) special database coding; (2) data error; or (3) a
cleaning bug. Document which and how you handle each.

### 3.4 GroupBy with dropna=False (Python)
Pandas `groupby` silently drops rows where the grouping variable is missing.
```python
# WRONG:
df2 = df.groupby(['firm_id', 'year'])['revenue'].sum()
# CORRECT:
df2 = df.groupby(['firm_id', 'year'], dropna=False)['revenue'].sum()
```
❌ **Flag if:** `groupby` is used without `dropna=False` when missing keys are
possible.

### 3.5 Use `.loc[]` for assignment — never chained indexing (Python)
```python
# WRONG (SettingWithCopyWarning, may silently not update):
df[df['country'] == 'USA']['state'] = 'Illinois'
# CORRECT:
df.loc[df['country'] == 'USA', 'state'] = 'Illinois'

# WRONG (modifies a view, not a copy):
new_df = df[df['country'] == 'USA']
# CORRECT:
new_df = df[df['country'] == 'USA'].copy()
```

### 3.6 Constant check: save row-counts at each step
When building complex datasets, log the observation count at each key step.
This is the fastest way to diagnose where data is lost or gained.
```stata
di "After clean: " _N
```
```python
print(f"After merge with CRSP: {len(df):,} obs")
```

---

## Category 4 — Reproducibility & Project Structure

### 4.1 Master run script
Every project must have a single master script that runs everything from raw
data to final output in one click.
```stata
// run.do
version 17           // locks Stata behavior
do "scripts/1_dataprep.do"
do "scripts/2_analysis.do"
do "scripts/3_tables.do"
```
```python
# 00_run.py — controls which scripts run
run_01_dataprep = 1
run_02_regression = 1
```
❌ **Flag if:** No master script exists, or scripts must be run in a specific
undocumented order.

### 4.2 No hard-coded paths
```stata
// WRONG:
use "/Users/jreif/Dropbox/project/data/compustat.dta"
// CORRECT (Reif approach):
global DROPBOX "C:/Users/jreif/Dropbox"    // in profile.do
use "$MyProject/data/compustat.dta"
```
```python
# CORRECT (Higgins approach):
from pyprojroot import here
df = pd.read_csv(here("data/compustat.csv"))
```

### 4.3 Version control
All code must be under Git or equivalent. Do **not** use date-stamped file
names as version control (`analysis_v2_022124.do`).

```bash
git init
git add .
git commit -m "Initial analysis"
```

### 4.4 Bundle user-written packages
For Stata: install add-ons into the project's own `scripts/libraries/stata/`
folder. Do not rely on the user having the same packages installed.
(Reif's `_install_stata_packages.do` pattern.)

### 4.5 Set seed for any randomization
```stata
set seed 12345      // from random.org
```
```python
import random
seed = 12345        # from random.org
random.seed(seed)
np.random.seed(seed)
```

### 4.6 `set varabbrev off` (Stata)
Always include this in `profile.do` or at the top of any do-file. Variable
abbreviation in Stata silently references the wrong variable.
```stata
set varabbrev off
```

### 4.7 `isid` / sort uniqueness checks (Stata)
Before any sort that feeds into a merge or panel operation:
```stata
isid firm_id year
sort firm_id year    // now guaranteed stable
```
For random sorts, always use `double`:
```stata
gen double r = uniform()
isid r               // will fail if not unique
```

---

## Category 5 — Analysis Best Practices

### 5.1 Use forward slashes in file paths (Stata)
```stata
// WRONG (breaks on Mac/Linux):
use "C:\Users\data\file.dta"
// CORRECT:
use "C:/Users/data/file.dta"
```

### 5.2 Automate tables and figures
Do not manually copy numbers from Stata output to Word or LaTeX. Use:
- **Stata:** `regsave` + `texsave` (Reif), or `estout`/`outreg2`
- **Python:** export coefficients to CSV; use `stargazer` or `modelsummary`
- **R:** `modelsummary`, `stargazer`

❌ **Flag if:** Tables appear to be manually assembled.

### 5.3 Include `assert` statements for key outputs
After computing a key result, add a programmatic check:
```stata
// If main result should be approximately 1.2M:
su main_coef
assert abs(r(mean) - 1.2) < 0.1
```
```python
assert abs(main_result - 1.2) < 0.1, "Main result changed unexpectedly"
```

### 5.4 Separate data prep, analysis, and output scripts
Three-script separation (Higgins):
1. `01_dataprep.do` — all data cleaning and construction
2. `02_analysis.do` — regressions; no data transformation
3. `03_tables.do` — formatting and export; no analysis

❌ **Flag if:** A single script cleans data, runs regressions, and outputs
tables.

### 5.5 Label all variables with units (Stata)
```stata
label variable leverage "Book leverage (total debt / total assets)"
label variable log_assets "Log of total assets (USD millions)"
```

### 5.6 Vectorize — avoid row-by-row loops (Python)
```python
# WRONG (extremely slow):
for i in range(len(df)):
    df.at[i, 'flag'] = 1 if df.at[i, 'rev'] > 0 else 0
# CORRECT:
df['flag'] = (df['rev'] > 0).astype(int)
```
Loops are acceptable for processing a batch of files or variables, not for
row-by-row operations on a DataFrame.

### 5.7 Use relative file paths via project root (Python)
```python
from pyprojroot import here
df = pd.read_csv(here("data/raw/compustat.csv"))
df.to_csv(here("proc/compustat_clean.csv"), index=False)
```
Never use `os.chdir()` or absolute paths.

---

## Category 6 — Code Clarity & Style

### 6.1 Naming conventions
- Variables: `snake_case`, short but intuitive (`log_assets` not `la`)
- Rename `_x`/`_y` merge suffixes immediately
- Script files: numbered in execution order (`01_dataprep.do`,
  `02_analysis.do`)
- Version naming: use Git, not `analysis_v3_final_FINAL.do`

### 6.2 Commenting
- Comment at the top of each section/cell, not every line
- Each script should start with: purpose, inputs, outputs
- Use `//` (Stata) or `#` (Python) for inline; `/* */` for block (Stata)

### 6.3 README files
- After each major batch of code, write or update a README with:
  - Path to input files
  - Path to output files
  - Main logic summary
  - Notes on tricky or non-obvious decisions
- Include variable definitions for final output datasets

### 6.4 Add a unique row ID before exporting for manual review
```python
df['tid'] = df.reset_index(drop=True).index   # reset_index avoids dup indices
```
```stata
gen tid = _n
```

---

## Category 7 — Output Quality Checks

### 7.1 Check summary statistics of outputs at each step
After every major transformation:
```stata
sum var1 var2 var3
```
```python
print(df[['var1', 'var2', 'var3']].describe())
```
Unexpected means, zeros, or missing rates will often reveal bugs.

### 7.2 Track unique entity counts, not just row counts
Especially relevant for matched/panel datasets. Use `groupby` to track
distinct firms, persons, etc. at each step — not just `len(df)`.
```python
print(f"Unique firms: {df['firm_id'].nunique()}")
print(f"Unique firm-years: {df.groupby(['firm_id','year']).ngroups}")
```
```stata
unique firm_id         // ssc install unique
bys firm_id: gen n = _n
tab n                  // how many observations per firm?
```

### 7.3 Confirm reproducibility before submission
1. Delete all intermediate files (`proc/`, `results/`)
2. Run master script from scratch
3. Confirm numbers match the paper
4. Bundle all user-written packages
5. Write README

---

## Review Output Template

When completing a review, always end with a prioritized table:

```
## Code Review Summary

| # | Category         | Issue                            | Severity   |
|---|------------------|----------------------------------|------------|
| 1 | Merge integrity  | No _merge indicator checked      | CRITICAL   |
| 2 | Data quality     | No winsorization before reg      | WARNING    |
| 3 | Reproducibility  | Hard-coded absolute paths        | WARNING    |
| 4 | Style            | _x/_y suffixes not renamed       | WARNING    |
| 5 | Efficiency       | Row-by-row loop on DataFrame     | SUGGESTION |
```

---

## Quick Reference: Common Finance/Econ Data Traps

| Trap | Check |
|------|-------|
| Silent m:m merge | `isid` both datasets before merging |
| Row explosion after merge | Compare `len()` before/after |
| Wrong variable referenced (Stata) | `set varabbrev off` |
| GroupBy drops missing groups | `groupby(..., dropna=False)` |
| Pandas chained indexing | Always `.loc[row_cond, col]` |
| Non-unique sort | `isid` before sort; `gen double r` for random sort |
| Negative assets/leverage > 1 | `assert` or `tabstat` after cleaning |
| Winsorization skipped | Add to end of sample construction |
| Absolute/hard-coded paths | Use `here()` / globals in profile |
| Manual table transcription | Automate with `regsave`/`texsave` |
| No seed set | `set seed` / `random.seed()` at top |

---

## Sources

- Gentzkow & Shapiro (2014), *Code and Data for the Social Sciences*
  https://web.stanford.edu/~gentzkow/research/CodeAndData.xhtml
- Julian Reif, *Stata Coding Guide*
  https://julianreif.com/guide/
- Sean Higgins, *Python Guide* and *StataTools*
  https://github.com/skhiggins/Python_guide
  https://github.com/skhiggins/StataTools
- Guangli Lu (CUHK-SZ), *Tips on Coding* (internal document)
