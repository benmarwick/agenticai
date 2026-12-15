# Worked Example: Researcher-Directed Agentic AI Analysis of Fort Hood Archaic Dart Points

This folder provides the concrete worked example requested during peer review of *"How to Use Agentic AI for Responsible Archaeological Data Analysis"* (*Advances in Archaeological Practice*, Ms. No. Advances-D-26-00068). It demonstrates all three practices in the manuscript on a real, openly licensed stone-artifact dataset (`archdata::DartPoints`, $N = 91$, GPL >= 2; Carlson and Roth 2021; Carlson 2017).

## Transparency Disclosure (Simulated Dialogue + Real Executed Analysis)

- **What is genuinely executed:** `data/dart-points-public.csv` contains the real 91 Archaic dart points from `archdata` v1.2-1 (with locational columns `TARL` and `Quad` removed to demonstrate privacy hygiene). `dart-points-analysis.qmd` was executed live in **R 4.6.1** and rendered with **Quarto 1.11.9** into the self-contained report `dart-points-analysis.html`. Every statistic, bootstrap interval, Kruskal-Wallis test, outlier sensitivity check, figure, and error discrepancy was computed directly from the data.
- **What is simulated:** `chat-transcript.md`, `errors.md`, and the four illustrative commit markers in `plan.md` are **transparently labeled simulated illustrations** of how an archaeologist conducts a two-session OpenCode workflow (Plan mode -> fresh Build mode -> Git diff error catch -> verification). They are provided so reviewers and "AI-curious" readers can inspect the full human-at-the-helm interaction pattern without fabricating an unedited API log.

## Files in This Folder

| File | Purpose |
|---|---|
| `README.md` | This guide, concept-to-reviewer traceability matrix, delegation table, and independent-review rerun instructions |
| `.gitignore` | Git ignore rules excluding `.env` credentials, `data/restricted/`, and transient R and Quarto cache artifacts |
| `chat-transcript.md` | Simulated two-session archaeologist-agent transcript (Plan mode, Build mode, diff inspection, error catch) |
| `dart-points-analysis.qmd` | Executable IMRaD Quarto source (`tidyverse`, `boot`, `knitr`, `scales`, `RColorBrewer`, `ggbeeswarm`) with inline R numbers, `geom_quasirandom()` and `theme_minimal()` plots, sensitivity checks, and regional discussion |
| `dart-points-analysis.html` | Self-contained HTML output rendered from `dart-points-analysis.qmd` (open in any browser offline) |
| `data/dart-points-public.csv` | Real 91-row Fort Hood dart point CSV (`archdata` v1.2-1; GPL >= 2) with `TARL` and `Quad` removed |
| `data/data-dictionary.csv` | Variable definitions, units, missing-value counts, and documentation of the two withheld locational columns |
| `AGENTS.md` | Project-level instructions containing archaeological context, research questions, decided/ruled-out methods, and restricted-data rules |
| `opencode.jsonc` | OpenCode V2 (`v2.3.2`) permission rules blocking `.env`, `data/restricted/*`, raw-data edits, and `git push`, asking before shell/web calls, and noting container isolation |
| `plan.md` | Analysis plan recording Round 1 -> Round 2 researcher revisions, forking paths, verification gates, and Step 2 amendment |
| `errors.md` | Log of the two simulated agent errors caught during Git diff review (silent bootstrap-to-t swap; silent global `drop_na()`) |
| `versions.md` | Verified local software/package versions, illustrative harness/model/skill stack with pinned commit hashes (MIT-only for CRM compatibility), and reproducibility limits |
| `references.bib` | Verified BibTeX bibliography used by `dart-points-analysis.qmd` |

## How This Worked Example Addresses the Paper and Peer Reviews

| Manuscript Concept / Reviewer Request | Where Demonstrated |
|---|---|
| **Practice 1: Reproducible Open-Source Toolkit** (R, Quarto, plain-text Markdown, data dictionary, Git commits with `Assisted-by:`) | `dart-points-analysis.qmd`, `dart-points-analysis.html`, `data/data-dictionary.csv`, commit blocks in `chat-transcript.md` |
| **Practice 2: Local Harness, Permissions & Project `AGENTS.md`** (R2 critique that compendium lacked archaeological `AGENTS.md` and `opencode.jsonc`) | `AGENTS.md`, `opencode.jsonc` (OpenCode V2 rules verified for `v2.3.2`) |
| **Practice 2: Data Protection, Locational Privacy & Security** (R1 data sovereignty, R2 site coordinates, prompt injection, no keys in Git, container isolation) | `TARL` and `Quad` stripped from `data/dart-points-public.csv`; `data/restricted/*` and `*.env` denied in `opencode.jsonc` and ignored in `.gitignore`; container and downstream sovereignty notes in `AGENTS.md` and below; `webfetch` set to `ask` |
| **Practice 2: Plan Mode -> Save `plan.md` -> Fresh Build Session** (2 planning rounds, surfacing forking paths, model switch caveat) | `plan.md`, `chat-transcript.md` (Session 1 -> Session 2 reset), `versions.md` |
| **Practice 3: 4-Part Prompt, Skills & MCP Servers** (context, data+dictionary, reference packages/literature, verification loop; CRM-safe licenses per R2) | `chat-transcript.md` (Session 1 Turn 1; Session 2 `refcheck`, MIT-only skills, shell R execution), `versions.md` |
| **Human at the Helm: Catching Silent Agent Mistakes** (R2 request for a concrete caught mistake, mirroring the swapped bootstrap CI in the paper) | `errors.md`, `chat-transcript.md` (Session 2 Turns 4 to 6), `@tbl-method-check` in `dart-points-analysis.html` |
| **Approachable Entry Point for "AI-Curious" Archaeologists** (R3 request for a simpler, meaningful example separating automation from human judgment) | `dart-points-analysis.qmd` (clear medians, bootstrap CIs, two `ggplot2` plots, one `1.5 * IQR` sensitivity check) and the delegation table below |
| **Independent Review & Reproducibility Boundaries** (R1 fourth component for independent reviewers; R2 clarification of what can and cannot be rerun) | `versions.md` (Section 3), folded executable code in `dart-points-analysis.html`, and the checklist below |

## Practical Scope, Security, and Time Investment

These tool choices implement three generalizable objectives (a plain-text literate document combining narrative and executable code, version control, and a permissioned local harness) that transfer directly to Python with Jupyter, Quarto, or MyST and to alternative harnesses. Because this tabular CSV worked example focuses on structured metric data, it uses a minimal MIT-licensed subset of Table 6 (`refcheck` and three coding skills, with R chunks executed via the harness's built-in shell tool) and does not require document converters (`markitdown`) or multi-agent literature-review skills (`Deep-Research-skills`, `paperdoctor`). Archaeologists working primarily in spreadsheets, GIS, or specialist software can adopt this workflow incrementally by exporting a single attribute table as a CSV file into a bounded Quarto report.

Across projects, a global `AGENTS.md` sets baseline rules for credentials, restricted data, and permissions, while project `AGENTS.md` stays cleanly researcher-authored with third-party tool instructions isolated via `opencode.jsonc` `instructions`. Permission rules in `opencode.jsonc` and ignore patterns in `.gitignore` block credentials and `data/restricted/` inside the repository, yet shell commands still run with the host user's filesystem and network authority. For sensitive archaeological or CRM projects, running the harness inside a Docker container or Devcontainer restricts filesystem and network blast radius beyond per-folder permission prompts. Even when local models and containers protect raw data during analysis, publishing code and derived summaries online can expose culturally valued or locational knowledge to scraping or commercial reuse. Release decisions for scripts, tables, and derived outputs therefore require community governance and appropriate access protections rather than default open publication.

**Realistic time investment:** First-time installation and configuration of R, Quarto, Git, and a local harness typically require 1 to 3 hours for researchers already comfortable with R or Python, or half a day to a full day when setting up the stack from scratch. Once that environment is in place, a bounded project session like this Fort Hood analysis typically takes roughly 15 to 25 minutes to draft `AGENTS.md` and complete two-round Plan mode, followed by 30 to 60 minutes for stepped Build execution, Git diff review, error correction, and HTML verification.

## Delegated to Agent vs. Human Judgment

| Workflow Stage | Delegated to Agent | Retained by Archaeologist |
|---|---|---|
| Problem framing and privacy boundaries | Drafts initial task outline from `AGENTS.md` and `data-dictionary.csv` | Defines research questions, strips `TARL` and `Quad`, sets `opencode.jsonc` and `.gitignore` rules, and evaluates community governance obligations |
| Statistical method selection | Proposes candidate summary metrics, tests, and sensitivity checks during Plan mode | Rejects parametric t-intervals and ANOVA for small skewed groups, specifies 5,000-resample bootstrap medians, and sets per-variable missingness rules |
| Code implementation and debugging | Writes Quarto R chunks, bootstrap functions, `ggplot2` plots, and inline R expressions | Inspects every Git diff, catches silent method swaps (`t`-CI for bootstrap; global `drop_na()`), and mandates targeted fixes |
| Verification and citation checks | Runs `Rscript` and `quarto render` via the harness shell to execute `stopifnot()` checks, and queries Crossref and Semantic Scholar via `refcheck` | Checks computed numbers against tables and prose, inspects rendered figures, and verifies that cited sources support each claim |
| Archaeological interpretation | Drafts initial prose descriptions of metric summaries and group differences | Evaluates whether size and hafting patterns reflect Central Texas Archaic chronology, resharpening, and hafting design rather than sampling noise |

## Independent Reviewer Rerun and Audit Checklist

An independent reviewer or stakeholder can verify the entire quantitative analysis in three steps without installing any AI software or API keys:

1. **Inspect the decisions and boundaries:** Read `AGENTS.md`, `opencode.jsonc`, `plan.md`, and `errors.md` to verify why nonparametric bootstrap medians were chosen, what locational metadata were withheld, and how agent errors were caught.
2. **Rerun the analysis from raw CSV:** From inside `analysis/supplementary-materials/worked-example/`, with R (`tidyverse`, `boot`, `knitr`, `scales`, `RColorBrewer`, `ggbeeswarm`) and Quarto installed, run:

   ```bash
   quarto render dart-points-analysis.qmd
   ```

   *(Run this command from inside the `worked-example/` directory rather than the repository root, because the repository root `.Rprofile` activates an `renv` library containing only the packages needed for the main manuscript rather than the worked-example analysis stack.)*

3. **Check exact reproducibility against `dart-points-analysis.html`:**
   - Sample integrity assertion passes (`N = 91`, `15` columns, no `TARL`/`Quad`).
   - Full-sample Kruskal-Wallis tests match (`Length` $\chi^2 = 43.11$, $p = 9.83 \times 10^{-9}$; `haft_ratio` $\chi^2 = 18.90$, $p = 8.22 \times 10^{-4}$; `Weight` $\chi^2 = 49.91$, $p = 3.77 \times 10^{-10}$).
   - `Pedernales` median length (`55.8 mm`, 95% bootstrap CI `[50.0, 60.6]`) and outlier sensitivity sample (`n = 88`, `Pedernales` median `55.0 mm`, `[49.0, 59.8]`) reproduce under seed `20261125`.
   - Both figures render cleanly and all 11 references in `references.bib` resolve without warnings.
