# Software, Data, and Session Provenance (`versions.md`)

This record separates the **verified local execution environment** (actually run to produce `data/dart-points-public.csv` and `dart-points-analysis.html`) from the **simulated agent session parameters** (used to illustrate the harness workflow in `chat-transcript.md`).

## 1. Verified Local Execution Environment (Actual Run)

| Component | Verified Value |
|---|---|
| Execution date | 2026-11-25 |
| Operating system / platform | macOS (`aarch64-apple-darwin23`) |
| Quarto version | `1.11.9` |
| R version | `R 4.6.1 (2026-06-24)` |
| `tidyverse` | `2.0.0` |
| `boot` | `1.3.32` |
| `knitr` | `1.52` |
| `scales` | `1.4.0` |
| `RColorBrewer` | `1.1.3` |
| `ggbeeswarm` | `0.7.3` |
| Source dataset package | `archdata` `1.2-1` (CRAN, published 2021-01-12; License: `GPL (>= 2)`) |
| Local harness installed | `opencode v2.3.2` |
| Random seed for bootstrap | `20261125` (`R = 5000` resamples per group) |

## 2. Simulated Agent Session Parameters (Illustrative Walkthrough)

The conversation in `chat-transcript.md` is a transparently labeled simulation illustrating how an archaeologist configures and supervises a local harness. The table below records the illustrative configuration referenced in the transcript.

| Parameter | Illustrative Value in Transcript | Notes on Privacy and Provenance |
|---|---|---|
| Harness | OpenCode `v2.3.2` (MIT) | Open-source local harness; vendor-neutral |
| Planning model (Session 1, Plan mode) | `anthropic/claude-sonnet-4` (via paid ZDR API) | Proprietary remote model; zero data retention enabled; used for multi-step reasoning and critique |
| Execution model (Session 2, Build mode) | `qwen/qwen3-coder` (local Ollama or ZDR endpoint) | Smaller, lower-cost execution model; requires strict diff inspection because smaller models can still misread instructions |
| Restricted-data handling | `TARL` and `Quad` stripped prior to session; `data/restricted/` blocked in `opencode.jsonc` | No site trinomials or coordinates ever sent to any remote API |

*Endpoint selection note: The manuscript Acknowledgments list free-tier OpenRouter models used for non-sensitive literature searching, manuscript drafting, and reference checking. For restricted or sensitive archaeological projects, however, free-tier endpoints often log prompts or permit provider retention, so this worked example instead specifies a paid Zero Data Retention (ZDR) API for planning and a local Ollama or ZDR endpoint for execution after stripping locational columns.*

### Skills and MCP Servers Referenced in Transcript

| Type | Name | Repository | Pinned Commit / Version | License | Commercial / CRM Usability Note |
|---|---|---|---|---|---|
| Skill | `r-style-guide` | `ab604/claude-code-r-skills` | `529de4fcfe68` (2026-09-17; accessed 2026-10-01) | MIT | Permissive; usable in academic, government, and CRM work |
| Skill | `tidyverse-patterns` | `ab604/claude-code-r-skills` | `529de4fcfe68` (2026-09-17; accessed 2026-10-01) | MIT | Permissive; usable in academic, government, and CRM work |
| Skill | `quarto-authoring` | `posit-dev/skills` | `1bb49b8eecba` (2026-09-14; accessed 2026-10-01) | MIT | Permissive; usable in academic, government, and CRM work |
| MCP | `r-mcptools` | `posit-dev/mcptools` | `ff94da04ccb5` (2026-09-28; accessed 2026-10-01) | MIT | Permissive; executes R code in a local session |
| MCP | `refcheck` | `benchoi93/refcheck` | `f274d33a1a5f` (2026-04-05; accessed 2026-10-01) | MIT | Permissive; verifies BibTeX against Crossref and Semantic Scholar |

*Note: Commit hashes above record the default-branch commits current on the manuscript Table 6 access date (2026-10-01), verified via the GitHub API. Practitioners adopting these tools should inspect source files and record the exact commit hash installed in their own project.*

## 3. What Is and Is Not Reproducible

- **Fully reproducible:** Running `quarto render dart-points-analysis.qmd` with `data/dart-points-public.csv`, `references.bib`, and the fixed bootstrap seed `20261125` reproduces every summary statistic, bootstrap confidence interval, Kruskal-Wallis test, sensitivity check, and figure in `dart-points-analysis.html`.
- **Environment specification:** Exact R, Quarto, and package versions are documented in Section 1 rather than lockfile-enforced by a standalone `renv.lock` inside this worked-example folder. Practitioners archiving long-term studies can freeze the software environment by adding `renv::snapshot()` alongside a digest-pinned container image.
- **Not deterministic:** Re-sending the prompts in `chat-transcript.md` to an LLM will not produce identical prose, code, or errors because hosted models update, retire, and sample stochastically. Archiving the plan, configuration, data, executable Quarto script, and error log ensures the **archaeological analysis** remains inspectable and rerunnable even after specific models disappear.
