## Designing forecast evaluation

### background

Predictive accuracy is a compelling source of evidence for learning about the performance of different forecasting techniques, as well as the dynamics of an empirical system.
Gathering such evidence seems simple: compare a modelled prediction to an empirical observation.
Three angles can make this more complicated than it appears;

- Comparing among empirical observations. (When is it fair to compare data-generating processes which are more or less inherently predictable?)
- Comparing among forecasting techniques. (What is a fair baseline from which it becomes clear one technique is more or less performant?)
- Choosing among evaluation methods. (What is a fair metric to summarise across prediction-observation pairs?)

Ignoring these angles risks invalidating our conclusions about what to expect from forecast performance. Instead, studying forecast performance can adopt from traditional study design, experimental or observational, to draw valid descriptions and explanations for forecast performance. 

This repository collects notes, sketches and outputs that develop this idea.

### collaboration

All welcome to collaborate:

- Codebase set up described below
- [Discussions]() for collaboration (LLM-led interaction to be avoided without explicit invitation)
- [Issues]() for code implementation (LLM-led interaction expected with explicit commit-line authorship)

As this is largely intended to be a thought provoking challenge to current practice, LLM use is primarily expected for code implementation and secondarily in review or clean up of authored prose text.

### planning

#### Early 2027

- Specify aim and scope
- Draft the key arguments and narrative
- Create an analysis plan for simulated/empirical data
- Plan target venue for initial outputs


---

Following text maintained by LLM.

## Layout

| Directory | Contents |
|---|---|
| `sources/` | Original notes and sketches, copied unedited. Read-only reference |
| `map.qmd` | Concept by output matrix, with pointers into `sources/` |
| `sim/` | Shared simulator of forecasts, targets and target choice |
| `outputs/` | One directory per planned output |

## Outputs

| Output | Status | Venue |
|---|---|---|
| Theory paper: designs for comparative evaluation | Sketch (`sources/evaluation-design-sketch.qmd`, `sources/eval-by-method-argument.qmd`) | TBC |
| Workflow paper: rules for forecast evaluation | Notes (`sources/workflows_10-simple-rules.md`) | TBC |
| scoringutils vignette: evaluation workflow | Plan (`sources/workflows_evaluation-vignette-plan.md`) | scoringutils pkgdown site |

## Sources

Companion to [eval-by-method](https://github.com/epiforecasts/eval-by-method), which applies part of the framework to the European COVID-19 Forecast Hub.

| File | Origin |
|---|---|
| `evaluation-design-sketch.qmd` | eval-by-method `attic/`, issue [#174](https://github.com/epiforecasts/eval-by-method/issues/174) |
| `workflows_10-simple-rules.md` | Google Doc "10 Simple rules for forecast evaluation" (co-authored), exported to eval-by-method `attic/` |
| `workflows_evaluation-vignette-plan.md` | Claude session, 2026-09-30, then eval-by-method `attic/` |
| `ranking-literature-scoping.qmd`, `ranking-literature.bib` | eval-by-method `attic/` |
| `model-building.qmd` | eval-by-method `attic/`, early cohort framing |
| `dag-reasoning-sketch.qmd` | eval-by-method branch `paper/dag-reasoning`, `report/quarto/supplement/` |
| `eval-by-method-argument.qmd` | eval-by-method Background table, Abstract and Discussion conclusion, moved out after review (eval-by-method#188, #174) |

Linked but not copied: eval-by-method `attic/regime-standardised-scores.qmd` (depends on that repository's data) and `attic/future-work.qmd` (Hub-specific extensions).

## Licence

Text: CC BY 4.0. Code: MIT. See `LICENSE.md`.
