# Analysis Plan: Fort Hood Archaic Dart Point Morphometrics

- **Status:** Completed (4 of 4 build steps verified)
- **Planning History:** Drafted in Session 1 (Plan mode, Rounds 1 and 2), with finalized `Methods Decided` and `Methods Ruled Out` recorded in `AGENTS.md` once Plan mode concluded; amended during Session 2 (Build mode, Step 2 verification) after catching two agent errors.
- **Dataset:** `data/dart-points-public.csv` (`N = 91`, 15 public columns; `TARL` and `Quad` withheld per `AGENTS.md`).

## Research Questions

1. Do the five Fort Hood Archaic dart point types (`Darl`, `Ensor`, `Pedernales`, `Travis`, `Wells`) differ reliably in overall size (`Length`, `Weight`)?
2. Do the types differ in relative hafting proportion (`haft_ratio = H.Length / Length`)?
3. Do omnibus differences persist when extreme length outliers are excluded in a sensitivity check?

## Planning Revisions and Forking Paths Surfaced in Plan Mode

### Round 1 -> Round 2 Changes (Researcher Steering)

1. **Uncertainty estimator:** The Round 1 draft proposed one-way ANOVA and parametric 95% t-intervals around group means. The researcher rejected this because group sizes are small and unequal (`n = 10` to `n = 32`) and `Length` contains an extreme right-skewed `Pedernales` outlier (`109.5 mm`). Round 2 locked in **group medians with 5,000-resample percentile bootstrap 95% CIs (`boot::boot`, seed `20261125`)** plus **Kruskal-Wallis tests**.
2. **Missing-value rule:** The Round 1 draft suggested filtering to complete cases before summarizing. The researcher flagged that `B.Width` has 22 missing values (11 in `Pedernales`), whereas `Length`, `H.Length`, and `Weight` have zero. Round 2 required **per-variable missing-value accounting** and prohibited global `drop_na()`.
3. **Archaeological proportion variable:** The researcher added `haft_ratio = H.Length / Length` to separate overall point size from relative hafting design (distinguishing short-hafted notched types such as `Ensor` from long-stemmed contracting types such as `Wells`).
4. **Sensitivity check instead of silent deletion:** Rather than discarding extreme specimens, Round 2 specified reporting the full assemblage (`N = 91`) as primary and adding an explicit sensitivity check excluding points above the global `1.5 * IQR` upper length fence (`> 78.2 mm`).

### Amendment During Build Step 2 (After Catching Agent Errors)

- Added mandatory runtime assertion `stopifnot(nrow(dart_points_raw) == 91L, ncol(dart_points_raw) == 15L, sum(is.na(dart_points_raw$Length)) == 0L, sum(is.na(dart_points_raw$H.Length)) == 0L, sum(is.na(dart_points_raw$Weight)) == 0L)` and explicit code-review check confirming `boot::boot()` generates every CI with no calls to `qt()`. See `errors.md`.

## Execution Steps

- [x] **Step 1: Project setup, data audit, and bibliography verification**
  - Verify `data/dart-points-public.csv` has 91 rows, 15 columns, and no `TARL`/`Quad` columns.
  - Verify the initial 6 bibliographic records (`Carlson2017`, `Carlson1987`, `Futato1983`, `CarlsonRoth2021`, `DavisonHinkley1997`, `Wickham2019`) in `references.bib` using `refcheck` MCP.
  - **Verification gate:** Column check passes; all 6 initial DOIs and citations verified against primary metadata.
  - **Simulated commit:** Illustrative Commit 1 (`Step 1: verify public dart point CSV and references`)

- [x] **Step 2: Core metric summaries, bootstrap 95% CIs, and Kruskal-Wallis tests**
  - Write Quarto chunks in `dart-points-analysis.qmd` computing per-type `n`, `n_bwidth`, medians, IQRs, 5,000-resample percentile bootstrap 95% CIs (seed `20261125`) for `Length` and `haft_ratio`, plus Kruskal-Wallis tests for `Length`, `Weight`, and `haft_ratio`.
  - **Verification gate:** Inspect Git diff and output table; confirm `sum(n) == 91` and verify `boot::boot()` generated every CI with no calls to parametric `qt()`. *(Caught and fixed two agent errors here; see `errors.md`.)*
  - **Simulated commit:** Illustrative Commit 2 (`Step 2: add bootstrap median CIs and Kruskal-Wallis tests`)

- [x] **Step 3: Visualizations, outlier sensitivity check, verified references, and IMRaD Discussion**
  - Create two minimal `ggplot2` figures using `theme_minimal()`, `ggplot2` defaults, and ColorBrewer's colorblind-safe `Dark2` palette (`RColorBrewer`): (1) `Length` distribution with `ggbeeswarm::geom_quasirandom()` individual specimen overlays, group medians, and bootstrap 95% CI error bars across types, and (2) `Length` versus `haft_ratio` scatterplot labeling extreme length outliers (`> 1.5 * IQR`). Omit in-plot titles and subtitles and place that description in Quarto figure captions (`fig-cap`).
  - Run sensitivity check excluding points above the global `1.5 * IQR` upper fence on `Length` and compare Kruskal-Wallis results and `Pedernales` median CI against the full sample.
  - Include a brief methodological comparison table (`@tbl-method-check`) showing how the rejected global `drop_na()` and parametric t-CI substitutions alter sample sizes and intervals.
  - Organize the report under generic IMRaD headings (`Introduction`, `Methods`, `Results`, `Discussion`, `References`) with `code-fold: true` in the HTML header, split analysis calculations into four single-purpose chunks (`missing-data-audit`, `size-haft-summary`, `outlier-sensitivity`, and `method-error-comparison`) placed next to their tables and figures, use inline R code for every data-derived number in prose, and follow the no-backticks prose rule (no Markdown backticks around variable names, filenames, package names, or artifact types in narrative text). Open `Discussion` by restating and directly answering each research question with figure and table cross-references, add a `Regional Anthropological Implications` subsection contextualizing the Fort Hood sequence in Central Texas prehistory (`Prewitt1981`, `Collins1995`, `Collins2004`, `Shott1997`), and close with the `Workflow Verification and Reproducibility` callout summarizing the caught errors and naming automation bias.
  - Verify and append the 5 additional references (`Drennan2009`, `Prewitt1981`, `Collins1995`, `Collins2004`, `Shott1997`) to `references.bib` via `refcheck` MCP, bringing the bibliography to all 11 verified entries (`Carlson2017`, `Carlson1987`, `CarlsonRoth2021`, `Collins1995`, `Collins2004`, `DavisonHinkley1997`, `Drennan2009`, `Futato1983`, `Prewitt1981`, `Shott1997`, `Wickham2019`).
  - **Verification gate:** Check figures visually in rendered HTML; verify sensitivity sample size (`n = 88`, 3 `Pedernales` points flagged); confirm all 11 references are verified in `references.bib`; confirm zero hard-coded data numbers and zero narrative backticks remain in prose.
  - **Simulated commit:** Illustrative Commit 3 (`Step 3: add figures, sensitivity check, and IMRaD discussion`)

- [x] **Step 4: Render Quarto report and run independent-review checklist**
  - Render `dart-points-analysis.qmd` to self-contained `dart-points-analysis.html`.
  - Audit prose claims against inline R outputs, confirm all 11 citations resolve cleanly, and record environment versions in `versions.md`.
  - **Verification gate:** Zero Quarto render errors; all numbers match R execution; independent reviewer can rerun from raw CSV in one command.
  - **Simulated commit:** Illustrative Commit 4 (`Step 4: render HTML report and complete audit records`)
