# dev-learning-shift

A minimal, reproducible R pipeline analyzing how the shift from traditional learning (2019 pre-LLM baseline) to AI-assisted learning (2026) affects early-career developer tech stack breadth using Stack Overflow Developer Survey data.

## Pipeline Architecture

```         
data/raw/survey_2019.csv ──┐
                           ├──► R/clean_survey.Rmd ──► data/processed/harmonized_survey.rds ──► analysis_report.Rmd ──► analysis_report.html
data/raw/survey_2026.csv ──┘
```

1.  **`R/clean_survey.Rmd`:** Reconciles schema drift across survey waves (`EduOther` vs. `LearnCodeHow`/`LearnAIHow`, `LanguageWorkedWith` vs. `LanguagesHaveWorkedWith`), filters to early-career developers ($\le 3$ years coding), and exports `data/processed/harmonized_survey.rds`.
2.  **`analysis_report.Rmd`:** Consumes the processed `.rds` artifact to run OLS regression (`broom`), non-parametric Kruskal-Wallis tests, and `ggplot2` distribution visualizations.

## Reproducibility

- **Cross-OS Paths:** Anchored via `here::here()` so scripts run identically on Windows, macOS, and Linux.
- **Dependency Lock:** Package versions are pinned in `renv.lock` (`renv::restore()`).
- **Raw Data:** Download the 2019 and 2026 Stack Overflow Developer Survey CSVs into `data/raw/` as `survey_2019.csv` and `survey_2026.csv` (excluded from Git via `.gitignore`).
