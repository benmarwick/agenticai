# Project Instructions: Fort Hood Archaic Dart Point Metric Analysis

This project-level `AGENTS.md` supplies the archaeological context, analytical decisions, coding and reporting preferences, privacy boundaries, and working rules for the worked example accompanying "How to Use Agentic AI for Responsible Archaeological Data Analysis."

## Archaeological Context

- **Assemblage:** 91 Archaic projectile points from pedestrian surface surveys at Fort Hood, central Texas, spanning five regional types (`Darl`, `Ensor`, `Pedernales`, `Travis`, `Wells`).
- **Source and License:** `DartPoints` dataset in the R package `archdata` v1.2-1 (Carlson and Roth 2021; GPL >= 2), originally classified and measured by H. Blaine Ensor following Futato (1983) and published in Carlson et al. (1987) and Carlson (2017).
- **Recording System:** Metric variables are recorded in millimeters (length, width, thickness, basal width, juncture width, haft length) and grams (weight), alongside six categorical shape and orientation attributes.

## Research Questions and Analytical Decisions

*Chronology note: Before Session 1 Plan mode, this file contained only the archaeological context, research questions, coding and reporting preferences, restricted-data rules, and working rules. The "Methods Decided" and "Methods Ruled Out" bullets below were appended after Session 1 finalized `plan.md`, keeping those approved decisions available in the fresh Build session.*

- **Primary Questions:**
  1. Do the five Fort Hood Archaic dart point types differ reliably in overall size (`Length`, `Weight`)?
  2. Do the types differ in relative hafting investment, defined as the haft-to-total-length ratio (`haft_ratio = H.Length / Length`)?
  3. Do substantive group differences persist when extreme length outliers are excluded in a sensitivity check?
- **Unit of Observation:** Individual projectile point specimen (`N = 91`; one row per cataloged artifact in `data/dart-points-public.csv`).
- **Variable Definitions:** Read `data/data-dictionary.csv` before writing analysis code.
- **Methods Decided:**
  - Report sample sizes (`n`), medians, interquartile ranges (IQR), and 5,000-resample percentile bootstrap 95% confidence intervals (`boot::boot`, fixed seed `20261125`) for `Length` and `haft_ratio`. Group sizes are small and unequal (`n = 10` to `n = 32`) and `Length` is right-skewed with extreme `Pedernales` specimens.
  - Use Kruskal-Wallis rank-sum tests (`kruskal.test`) for omnibus multi-group comparisons.
  - Perform a sensitivity check excluding specimens above the global `1.5 * IQR` upper fence on `Length` to verify that outliers do not drive the omnibus conclusions.
  - Handle missing values per variable rather than globally: `B.Width` has 22 missing values, whereas `Length`, `H.Length`, and `Weight` have none.
- **Methods Ruled Out:**
  - Do not substitute parametric normal-theory t-distribution confidence intervals or one-way ANOVA as primary estimates.
  - Do not run global `na.omit()` or `tidyr::drop_na()` across the entire data frame before analyzing `Length` or `haft_ratio`.
- **Reference Packages and Literature:** Load `tidyverse` (rather than individual tidyverse packages), `boot`, `knitr`, `scales`, `RColorBrewer`, and `ggbeeswarm`. Cite Carlson (2017), Drennan (2009), Carlson et al. (1987), Futato (1983), Davison and Hinkley (1997), Prewitt (1981), Collins (1995, 2004), and Shott (1997) via verified BibTeX keys in `references.bib`.

## Coding, Plotting, and Report Writing Preferences

- **R Package Loading:** Load `library(tidyverse)` as a single meta-package instead of separate `readr`, `dplyr`, `tidyr`, and `ggplot2` calls, keeping setup code short and readable.
- **Plotting Style:** Use `theme_minimal()` and `ggplot2` defaults; avoid unnecessary custom `theme()` overrides or manual hex color vectors. Use `ggbeeswarm::geom_quasirandom()` instead of `geom_jitter()` for individual observation overlays, and use colorblind-friendly ColorBrewer palettes (such as `scale_color_brewer(palette = "Dark2")`) via `RColorBrewer`.
- **Plot Titles and Captions:** Omit titles and subtitles inside `ggplot2` plots (`labs()` sets axis and legend labels only). Integrate descriptive context into Quarto figure captions (`#| fig-cap:`).
- **Inline R Reporting and Clean Prose:** Compute every data-derived number mentioned in narrative prose with inline R code rather than hard-coding values, so prose and code outputs never drift apart. Do not use Markdown backticks around variable names, filenames, package names, or artifact types in narrative text.
- **Manuscript Structure:** Organize Quarto reports with generic IMRaD top-level headings (`Introduction`, `Methods`, `Results`, `Discussion`, `References`). Open `Discussion` directly by restating and answering each research question with cross-references to figures and tables (no extra "Answers to the Research Questions" sub-heading), add a short paragraph on regional anthropological implications backed by scholarly citations, and close with a `Workflow Verification and Reproducibility` callout summarizing caught errors and automation bias.

## Restricted Data and Data Sovereignty

- **Locational Privacy Practice:** Although `archdata::DartPoints` is openly published, this worked example treats site numbers (`TARL`) and survey grid codes (`Quad`) as restricted locational metadata. Both columns were removed before creating `data/dart-points-public.csv`.
- **Protected Paths:** Never read `data/restricted/` or any `.env` file (enforced in `opencode.jsonc`). Never edit files under `data/`.
- **Community and Permit Obligations:** For real CRM, tribal, or community-partnered projects, stripping coordinates is a minimum technical precaution and does not replace formal consultation, permits, or CARE Principles for Indigenous Data Governance.
- **Downstream Publication and Data Sovereignty:** Even when local models protect raw records during analysis, publishing code and derived summaries online can expose culturally valued or locational knowledge to scraping or commercial reuse. Release decisions for code and derived outputs therefore require community governance and appropriate access protections rather than default open publication.

## Working Rules for This Project

- Work in **Plan mode** until the researcher approves `plan.md`.
- In **Build mode**, execute exactly one step of `plan.md` per prompt, then stop and report what changed.
- Never alter an approved statistical method without asking first. If code fails, propose a fix that preserves the approved method.
- Include explicit data-integrity assertions (`stopifnot(nrow(dart_points_raw) == 91L)`) in R code before summarizing results.
- After the researcher reviews the Git diff and approves a step, commit with a message naming the plan step and ending with an `Assisted-by:` trailer.
- **Target Audience:** Academic, government, and CRM archaeologists evaluating reproducible AI-assisted workflows.
