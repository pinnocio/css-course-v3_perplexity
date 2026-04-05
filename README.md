# Computational Social Science with R

A 9-module graduate-level course in Computational Social Science (CSS), designed for interactive self-study in RStudio with a reproducible GitHub workflow.

[![R](https://img.shields.io/badge/R-%3E%3D4.2-blue)](https://www.r-project.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

---

## Course Overview

| # | Module | Key Methods | Core Dataset |
|---|--------|-------------|--------------|
| 1 | Epistemology, Ethics, and Digital Data | Descriptive statistics, longitudinal visualisation, ethics framework | GSS (gssr) |
| 2 | Qualitative Roots, Mixed Methods, and QCA | TF-IDF, LDA, computational GT, focus groups, fsQCA | Simulated interviews + AssociatedPress |
| 3 | Measurement: EFA, CFA, Omega, and Bifactor Models | Factor analysis, CFA, McDonald's omega, bifactor, measurement invariance | bfi (psych) |
| 4 | SEM, Causal Inference, PSM, RD, and DiD | Full SEM, DAGs, IV, LGCM, PSM + Love plots, RDD, DiD | PoliticalDemocracy (lavaan) |
| 5 | LCA, LPA, GoM, MCA, and Growth Mixture Models | Latent classes, profiles, Grade-of-Membership, MCA, GMM | cheating (poLCA), pisaUSA15 |
| 6 | Text Analysis, NLP, and LLM Annotation | LDA, STM, sentiment, GloVe embeddings, IRR, zero-shot LLM | data_corpus_inaugural (quanteda) |
| 7 | Network Analysis: Structure, Dynamics, and SBM | Centrality, community detection, SBM, multilayer networks, segregation, ERGM | karate (igraphdata), florentine |
| 8 | Spatial Social Science and Segregation Indices | Moran's I, LISA, SAR, SEM spatial regression, dissimilarity/isolation indices | nc (sf), ACS/tidycensus |
| 9 | Integration, Reproducibility, and Research Design | Multi-method pipeline, triangulation, renv, multinomial regression | Simulated survey + open-text |

---

## Course Design Principles

**1. Disciplinary pluralism.** CSS sits at the intersection of seven disciplines — sociology, political science, communication, economics, psychology, geography, and computer science. Each module foregrounds the perspective of the discipline that originally developed the core method. Students encounter not just the code but the theoretical tradition behind it.

**2. Methodological pluralism.** Qualitative, quantitative, and computational approaches are treated as complementary rather than competing. Mixed-methods design is not an appendix: it is threaded through Modules 2, 4, 5, and 9. The course builds toward integration, not mere triangulation.

**3. Computational power with human judgment.** Code is the tool; theory is the compass. Every module pairs technical implementation with a "when should I use this?" discussion. Students are repeatedly asked to interrogate what a model assumes, what it cannot see, and how domain knowledge should discipline interpretation.

---

## Prerequisites

- R ≥ 4.2.0 — [download](https://cran.r-project.org/)
- RStudio ≥ 2022.07 — [download](https://posit.co/download/rstudio-desktop/)
- Git — [download](https://git-scm.com/)

Basic R and tidyverse familiarity is assumed. No advanced statistics background is required to start — foundational theory is introduced within each module.

---

## Quick Start

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/css-course.git
cd css-course
```

### 2. Open the RStudio project

Double-click `css-course.Rproj` in RStudio. This sets the working directory correctly so all `here()` paths resolve.

### 3. Install all packages

```r
source("scripts/install_packages.R")
```

This takes 10–20 minutes on a fresh installation. See [INSTALL.md](INSTALL.md) for troubleshooting.

### 4. Knit a module

Open any `modules/0X_*.Rmd` file in RStudio and click **Knit** (or press `Ctrl+Shift+K`). Start with `01_foundations.Rmd`.

---

## Repository Structure

```
css-course/
├── css-course.Rproj          # RStudio project file — always open this first
├── README.md
├── INSTALL.md
├── LICENSE
│
├── modules/                  # One .Rmd per module — open and knit in RStudio
│   ├── 01_foundations.Rmd
│   ├── 02_qualitative_mixed.Rmd
│   ├── 03_measurement_efa_cfa.Rmd
│   ├── 04_sem_causal.Rmd
│   ├── 05_lca_lpa_rca.Rmd
│   ├── 06_text_nlp.Rmd
│   ├── 07_networks.Rmd
│   ├── 08_spatial.Rmd
│   └── 09_integration.Rmd
│
├── scripts/
│   ├── install_packages.R    # Run once to install all dependencies
│   └── course_utilities.R    # Shared helper functions (sourced by each module)
│
├── quizzes/
│   ├── quiz_01_foundations.md
│   ├── quiz_02_qualitative.md
│   ├── quiz_03_measurement.md
│   ├── quiz_04_sem.md
│   ├── quiz_05_lca.md
│   ├── quiz_06_text.md
│   ├── quiz_07_networks.md
│   ├── quiz_08_spatial.md
│   └── quiz_09_integration.md
│
├── exercises/
│   ├── answer_keys/          # Worked solutions (do exercises before opening!)
│   ├── templates/
│   │   ├── replication_template.Rmd   # Scaffold for replication assignment
│   │   └── method_memo_template.md    # Method memo scaffold
│   └── broken_code/
│       └── debug_exercises.Rmd        # 10 debugging challenges
│
├── data/
│   ├── raw/                  # Place downloaded datasets here (gitignored)
│   └── processed/            # Cleaned intermediate files
│
├── assets/
│   └── css/                  # Custom styles for rendered HTML output
│
└── docs/                     # Rendered HTML output (gitignored by default)
```

---

## Module-by-Module Guide

### Module 1 — Epistemology, Ethics, and Digital Data
**Learning objectives:** Situate CSS epistemologically across seven disciplines; load and explore the GSS; visualise longitudinal survey trends; apply Salganik's ethical framework for research in the digital age.

**Data:** GSS via `gssr` (r-universe). A synthetic fallback (`make_synthetic_gss()`) is provided if installation fails.

**Key concepts:** Digital trace data, observational vs. experimental CSS, measurement validity at scale, the "fourth space" of inquiry (digital-physical hybrid contexts), algorithmic confounding (Lazer et al. 2020).

---

### Module 2 — Qualitative Roots, Mixed Methods, and QCA
**Learning objectives:** Understand computational grounded theory (Nelson 2020); apply TF-IDF and LDA to interview data; design sequential exploratory and explanatory mixed-methods studies; conduct a basic fsQCA; evaluate the role of focus groups as a data source.

**Data:** 16-excerpt simulated interview corpus (factory closure); `AssociatedPress` (topicmodels package) for LDA.

**Key concepts:** Abductive reasoning, topic models as pattern-detection tools, qualitative refinement of computational output, necessary vs. sufficient conditions in QCA, mixed-methods design typology (Creswell & Plano Clark).

---

### Module 3 — Measurement: EFA, CFA, Omega, and Bifactor Models
**Learning objectives:** Conduct EFA with parallel analysis; specify and evaluate a CFA; compute McDonald's omega as a reliability estimate; fit a bifactor model and interpret general vs. specific factor loadings; test measurement invariance.

**Data:** `bfi` (25 IPIP Big Five items, N=2,800) from the `psych` package.

**Key concepts:** Factor rotation, discriminant/convergent validity, MLR estimator, ΔCFI, reverse-coded indicators, omega-hierarchical vs. omega-total, the distinction between alpha as a lower-bound and omega as a model-based reliability estimate.

---

### Module 4 — SEM, Causal Inference, PSM, RD, and DiD
**Learning objectives:** Specify a full SEM; draw and analyse a DAG; estimate direct, indirect, and total effects; use PSM with Love plots for balance assessment; run a regression discontinuity design; apply the Callaway-Sant'Anna DiD estimator; introduce instrumental variables (IV) and Latent Growth Curve Models (LGCM).

**Data:** `PoliticalDemocracy` (built into lavaan); simulated panel and RD data.

**Key concepts:** Identification, estimand declaration (Lundberg et al. 2021), collider bias, bootstrap CIs for mediation, weak instruments, first-stage F-statistic, LGCM slope variance as individual heterogeneity, Love plots for PSM covariate balance.

---

### Module 5 — LCA, LPA, GoM, MCA, and Growth Mixture Models
**Learning objectives:** Run and compare LCA models; select classes using BIC and entropy; interpret latent profiles; apply Grade-of-Membership (GoM) analysis for fuzzy class assignment; use Multiple Correspondence Analysis (MCA) for cultural space mapping (Bourdieusian approach); fit a Growth Mixture Model (GMM) with `lcmm`.

**Data:** `cheating` (poLCA), `pisaUSA15` (tidyLPA), simulated cultural schema and longitudinal data.

**Key concepts:** EM algorithm, indicator coding (1-indexed for poLCA), entropy, Adjusted Rand Index, GoM ambivalence scores, MCA Dimension 1 as a capital-volume axis, GMM trajectory classes, cultural dualism.

---

### Module 6 — Text Analysis, NLP, and LLM Annotation
**Learning objectives:** Build a corpus pipeline in quanteda; run LDA and STM; apply dictionary-based sentiment analysis; train GloVe word embeddings; compute inter-rater reliability (Cohen's kappa, Krippendorff's alpha); evaluate zero-shot LLM annotation against human gold standards.

**Data:** `data_corpus_inaugural` and `data_dictionary_LSD2015` (both built into quanteda).

**Key concepts:** TF-IDF, DTM/DFM, topic coherence vs. exclusivity, distributional semantics, corpus size requirements for LDA, LLM zero-shot annotation validation workflow, IRR as a quality check for any annotation task.

---

### Module 7 — Network Analysis: Structure, Dynamics, and SBM
**Learning objectives:** Compute and interpret centrality metrics; detect communities with Louvain and Stochastic Block Models (SBM); visualise networks with ggraph; estimate an ERGM; analyse multilayer and temporal networks; compute network-based segregation indices.

**Data:** `karate` (igraphdata), `florentine` (ergm/network), simulated multilayer network data.

**Key concepts:** Density, transitivity, the small-world property, preferential attachment and scale-free degree distributions, endogenous vs. exogenous tie formation, MCMC sampling in ERGMs, SBM as a generative model, echo chambers and cross-partisan exposure (Bail et al. 2018).

---

### Module 8 — Spatial Social Science and Segregation Indices
**Learning objectives:** Map ACS data; compute global and local Moran's I; classify LISA clusters; choose between SAR and SEM spatial regression models using LM diagnostics; compute dissimilarity and isolation segregation indices; simulate spatial data with `MASS::mvrnorm`.

**Data:** `nc` shapefile (sf, no API key needed) as fallback; Cook County ACS tracts via tidycensus (API key required).

**Key concepts:** Spatial autocorrelation, modifiable areal unit problem (MAUP), spatial lag vs. spatial error, environmental justice, why OLS is inappropriate when Moran's I is significant, substantive interpretation of SAR lag coefficient.

---

### Module 9 — Integration, Reproducibility, and Research Design
**Learning objectives:** Combine survey analysis, text analysis, and SEM in a single reproducible pipeline; triangulate and integrate findings from divergent methods; apply best practices for project organisation, `renv`, and Git; fit multinomial logistic regression as an integrative outcome model.

**Data:** Fully simulated survey dataset (self-contained, N=500).

**Key concepts:** Triangulation vs. integration, researcher degrees of freedom, reproducibility, `here::here()` for path-agnostic file references, `renv` for package snapshots, what to do when quantitative and qualitative findings diverge.

---

## Workflows

### Recommended Study Sequence

1. Open `css-course.Rproj`
2. Run `scripts/install_packages.R` once
3. Work through modules 01 → 09 in order
4. Complete each module's **Exercises** before moving on
5. Answer the **Quiz** (in `quizzes/`)
6. Check your answers against the worked solutions in `exercises/answer_keys/`

### Git Workflow

```bash
git checkout -b module-01-work       # Create a branch for your work
# ... edit, knit, analyse ...
git add modules/01_foundations.Rmd
git commit -m "feat(mod1): complete GSS happiness analysis"
git push origin module-01-work
```

Suggested commit prefixes: `feat:` (new analysis), `fix:` (code correction), `docs:` (notes/comments), `style:` (formatting), `refactor:` (restructured code).

### Rendering to HTML

Knit individual modules from RStudio, or render all from the console:

```r
library(rmarkdown)
purrr::walk(
  list.files("modules", pattern="\\.Rmd$", full.names=TRUE),
  ~ render(.x, output_dir = "docs")
)
```

---

## New Infrastructure Files

The following supporting files have been added since the initial course release:

| File | Purpose |
|------|---------|
| `syllabus.md` | 18-week course syllabus with weekly readings, discussion questions, and assessment schedule |
| `exercises/templates/replication_template.Rmd` | Scaffold for the module replication assignment — pre-filled YAML, setup chunk, and section headers |
| `exercises/broken_code/debug_exercises.Rmd` | 10 purposefully broken code challenges covering common errors across all modules |
| `exercises/templates/method_memo_template.md` | Two-page method memo scaffold for written reflection on analytical choices |

---

## Dataset Registry

All modules provide self-contained fallback data. External datasets unlock richer analyses.

| Dataset | Modules | Access | URL |
|---------|---------|--------|-----|
| GSS | 1, 2, 3, 5, 9 | Free via `gssr` r-universe | https://gss.norc.org/ |
| IPIP Big Five (`bfi`) | 3, 5 | Built into `psych` package | — |
| World Values Survey | 3, 5 | Free registration | https://www.worldvaluessurvey.org/ |
| PISA/TIMSS | 3 | Free download | https://pisadataexplorer.oecd.org/ |
| PROMIS health instruments | 3 | Free | https://www.healthmeasures.net/ |
| PoliticalDemocracy | 4 | Built into `lavaan` | — |
| ANES 2020 | 4, 5, 9 | Free registration | https://electionstudies.org/ |
| Add Health | 5, 7, 9 | ICPSR (free w/ registration) | https://addhealth.cpc.unc.edu/ |
| European Values Study | 5 | Free registration | https://europeanvaluesstudy.eu/ |
| NLSY97 | 5 | Free | https://www.nlsinfo.org/content/cohorts/nlsy97 |
| data_corpus_inaugural | 6 | Built into `quanteda` | — |
| Congressional Record | 6 | Public | https://www.congress.gov/congressional-record |
| UN General Debate Corpus | 6 | Harvard Dataverse | https://doi.org/10.7910/DVN/0TJX8Y |
| Chronicling America | 6 | Public | https://chroniclingamerica.loc.gov/ |
| ParlSpeech V2 | 6 | Harvard Dataverse | https://doi.org/10.7910/DVN/L4OAKN |
| karate club / florentine | 7 | Built into `igraphdata` / `ergm` | — |
| Stanford SNAP | 7 | Public | https://snap.stanford.edu/data/ |
| QDR Archives | 2 | Qualitative Data Repository | https://qdr.syr.edu/ |
| nc shapefile | 8 | Built into `sf` package | — |
| ACS + TIGER | 8 | Free API key required | https://api.census.gov/data/key_signup.html |
| CDC PLACES | 8 | Free | https://www.cdc.gov/places/ |
| MIT Election Data | 8 | Free | https://electionlab.mit.edu/ |
| EPA EJScreen | 8 | Free | https://ejscreen.epa.gov/ |
| Opportunity Insights | 4, 8 | Free | https://opportunityinsights.org/ |
| Great British Class Survey | 5 | UK Data Service (free) | https://ukdataservice.ac.uk/ |
| ESS (European Social Survey) | 1, 5 | Free registration | https://www.europeansocialsurvey.org/ |

All modules provide **self-contained fallback data** so you can run every module without registration.

---

## Supplementary Resources

### Core Texts

- [Bit by Bit: Social Research in the Digital Age](https://www.bitbybitbook.com/) — Salganik (2018), open access. The foundational CSS ethics and design reference.
- [SICSS Teaching Materials](https://sicss.io/) — Summer Institute in CSS. Free video lectures and problem sets.
- [Text Mining with R](https://www.tidytextmining.com/) — Silge & Robinson (2017), open access. Essential companion for Modules 2 and 6.
- [Causal Inference: The Mixtape](https://mixtape.scunning.com/) — Cunningham (2021), open access. Covers IV, DiD, and RD as used in Module 4.
- [Analyzing Social Networks in R](https://www.routledge.com/Analyzing-Social-Networks-in-R/Luke/p/book/9781529731521) — Luke (2023). Accessible network analysis reference for Module 7.

### Package Documentation

- [lavaan Tutorial](https://lavaan.ugent.be/tutorial/)
- [quanteda Tutorials](https://tutorials.quanteda.io/)
- [tidycensus Documentation](https://walker-data.com/tidycensus/)
- [Statnet ERGM Tutorial](https://statnet.org/workshop-ergm/ergm_tutorial.html)

### New Essential References

- [Bail et al. (2018) — Exposure to opposing views on social media can increase political polarization](https://www.pnas.org/doi/10.1073/pnas.1804840115) — Key empirical anchor for Module 7 echo-chamber discussion.
- [Nelson (2020) — Computational Grounded Theory](https://journals.sagepub.com/doi/10.1177/0049124117729703) — Foundational text for Module 2 workflow.
- [Lundberg, Johnson & Stewart (2021) — What Is Your Estimand?](https://journals.sagepub.com/doi/10.1177/00031224211000769) — Estimand framework used across Modules 4 and 9.
- [Linzer & Lewis (2011) — poLCA: Polytomous Variable Latent Class Analysis](https://www.jstatsoft.org/article/view/v042i10) — Technical reference for Module 5 poLCA implementation.
- [Salganik & Watts (2008) — Leading the Herd Astray](https://www.journals.uchicago.edu/doi/10.1086/591248) — MusicLab experiment; anchor for Module 1 digital experiment ethics.

---

## License

MIT License — see [LICENSE](LICENSE). Course materials are free to use, adapt, and distribute with attribution.

---

## Contributing

Found a bug or want to improve a module? Open an issue or pull request. See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.
