# Empirical Code Reviewer Skill

A Claude skill for reviewing empirical research code (Stata, Python, R) in
finance and economics. It applies a comprehensive checklist distilled from
leading faculty guides to catch common bugs, silent data errors, and
reproducibility failures before they reach publication.

---

## What It Does

When you share a do-file, Python script, or R script, the skill performs a
structured review across seven categories, flagging each issue as
**[CRITICAL]**, **[WARNING]**, or **[SUGGESTION]**, and ending with a
prioritized summary table.

### Review Categories

| # | Category | What is checked |
|---|----------|-----------------|
| 1 | **Data Understanding** | Unit of observation, key uniqueness, distributions, missing value handling, random spot-checks |
| 2 | **Merge Integrity** | Merge indicator, key uniqueness before merge, row-count explosion, `_x`/`_y` renaming, match rates |
| 3 | **Data Cleaning** | Raw file protection, winsorization, implausible values, `groupby dropna=False`, `.loc[]` vs chained indexing |
| 4 | **Reproducibility** | Master run script, no hard-coded paths, version control, bundled packages, random seeds |
| 5 | **Analysis** | Automated tables, `assert` on key results, script separation (prep / analysis / output) |
| 6 | **Code Clarity** | Naming conventions, commenting standards, README files, row IDs before export |
| 7 | **Output Quality** | Summary stats at each step, unique entity counts, pre-submission checklist |

---

## Example Triggers

The skill activates automatically when you say things like:

- *"Review my Stata do-file"*
- *"Check if my merge is correct"*
- *"Audit my Python data cleaning script"*
- *"Is this code reproducible?"*
- *"Help me clean this IPEDS dataset"*
- *"How should I organize my empirical project?"*

---

## Quick Reference: Common Finance/Econ Data Traps

| Trap | Fix |
|------|-----|
| Silent m:m merge | `isid` both datasets before merging |
| Row explosion after merge | Compare row count before and after |
| Wrong variable referenced (Stata) | `set varabbrev off` |
| GroupBy silently drops missing groups | `groupby(..., dropna=False)` |
| Pandas chained indexing | Always use `.loc[row_cond, col]` |
| Non-unique sort | `isid` before sort; use `gen double r` for random sorts |
| Negative assets or leverage > 1 | `assert` or `tabstat` after cleaning |
| Winsorization skipped | Add winsorization at end of sample construction |
| Hard-coded absolute paths | Use `here()` (Python) or globals in `profile.do` (Stata) |
| Manual table transcription | Automate with `regsave`/`texsave` or `modelsummary` |
| No random seed | `set seed` / `random.seed()` at top of script |

---

## Installation

Download `SKILL.md` and add it to your Claude skills directory, or install
the `.skill` file directly in Claude.

---

## Sources

This skill synthesizes best practices from:

- **Gentzkow & Shapiro (2014)** — *Code and Data for the Social Sciences: A Practitioner's Guide*  
  https://web.stanford.edu/~gentzkow/research/CodeAndData.xhtml

- **Julian Reif** — *Stata Coding Guide*  
  https://julianreif.com/guide/

- **Sean Higgins (Kellogg/Northwestern)** — *Python Guide* and *StataTools*  
  https://github.com/skhiggins/Python_guide  
  https://github.com/skhiggins/StataTools

- **Guangli Lu (CUHK-SZ)** — *Tips on Coding* (internal document)

---

## License

MIT
