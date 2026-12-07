# AI Exposure, Salaries & Academic Footprint by College Major

An interactive flexdashboard exploring how U.S. college majors differ in AI exposure, early-career earnings, and academic scale, built to help high school students decide what they want to study in college and what career they would like to pursue.

## Motivation

Choosing a major is one of the biggest decisions students make, and information about
outcomes is scattered across government tools and academic papers. This dashboard
brings three aspects together in one place:

1. **AI exposure** — how much a major's typical occupations overlap with AI capabilities
2. **Starting salary** — median earnings shortly after graduation
3. **Academic footprint** — number of graduates, institutions offering the major, and occupations graduates enter

## Data sources

The dataset joins three public sources at the level of the college major:

| Source | What it provides |
|---|---|
| [College Scorecard](https://collegescorecard.ed.gov/) (U.S. Dept. of Education) | Median earnings 1 year after graduation for bachelor's-degree fields of study |
| [AI Occupational Exposure (AIOE) index](https://www.aiearthobservatory.org/) — Felten, Raj & Seamans (2021) | 0–100 score of how much each occupation's required abilities overlap with AI capabilities, plus separate language-task and image-task scores |
| [NCES/BLS CIP-to-SOC crosswalk](https://nces.ed.gov/) | Maps fields of study (CIP codes) to the occupations (SOC codes) graduates tend to enter |

## The dashboard

The flexdashboard (`dashboard.Rmd`, `runtime: shiny`) contains:

- **Figure 1 — AI exposure by major** *(interactive)*: how much each major is affected by AI exposure
- **Figure 2 — Academic footprint** *(interactive)*: graduates, institutions offering the major, and occupations available, selectable by metric with a top-N filter
- **Figure 3 — Starting salary**: median starting salary of each major

Selecting a different metric or adjusting the top-N slider re-renders the affected
charts instantly.


