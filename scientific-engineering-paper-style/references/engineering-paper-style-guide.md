# Scientific engineering paper style guide

## Overall writing profile

A strong engineering paper forms a complete chain from a real system to a mathematical representation, a constructive method, and measurable validation. The paper should connect equations to engineering meaning and use simulations, experiments, or formal analysis to support its claims.

## English grammar and sentence design

### Tense and voice

- Use present tense for established facts, models, definitions, equations, methods, and what figures or tables show.
- Use past tense for completed experiments or a specific study when the venue's style calls for it. Keep tense stable within a paragraph.
- Use passive voice when the operation or object matters more than the actor. Typical patterns are `is proposed`, `are derived`, `is defined`, `was conducted`, and `were compared`.
- Use first-person plural for research actions when it improves clarity. Typical patterns are `we develop`, `we propose`, `we demonstrate`, and `we investigate`.

### Clause patterns

- Open the abstract and introduction with a concrete system or application, then move to method and evidence.
- Use participial and prepositional clauses to express engineering conditions, such as `taking into account the kinematic constraints`, `based on the measured data`, `under changing environmental conditions`, and `in terms of linear matrix inequalities`.
- Use `where` immediately after equations to define symbols. Define one symbol group at a time and include units for physical quantities.
- Use causal and contrastive connectors precisely. Useful choices include `due to`, `therefore`, `however`, `while`, `such that`, `as a result`, and `in comparison with`.
- Use `First`, `Second`, `Third`, and `Finally` when each stage has one clear job.
- Keep each paragraph centered on one technical move. A useful internal pattern is claim, equation or procedure, evidence, and implication.

### Useful phrase patterns

Use these patterns only when they are technically true.

- Problem framing. `is a challenging problem`, `has attracted considerable attention`, `under changing conditions`, `with unknown working conditions`, `for a class of nonlinear systems`
- Method framing. `a novel and general method is proposed`, `the proposed method consists of`, `a constructive design procedure`, `the system is decomposed into`, `the parameters are optimized by`
- Analysis. `It is noted that`, `The following lemma shows`, `Assumption`, `Theorem`, `Proof`, `Remark`, `sufficient conditions`, `stability can be deduced`
- Evidence. `The effectiveness of the proposed method is evaluated`, `the performance is compared with`, `The results suggest that`, `the proposed controller achieves`, `the method can realize`
- Closing. `In summary`, `The main conclusions are`, `The rest of this paper is organized as follows`, `Section 2 introduces`, `Section 3 presents`, `Section 4 reports`

Use evaluative adjectives only with evidence. `novel` should refer to a specific mechanism or formulation. `general` should identify the class of systems covered. `robust` should be supported by uncertainty, disturbance, or a robustness metric. `effective` should be tied to a comparison. `significant` should be tied to a quantitative difference or statistical test.

### Grammar corrections

Correct common nonstandard forms in drafts.

| Nonstandard form | Preferred form |
|---|---|
| `lacking of an effective method` | `lacking an effective method` or `there is no effective method` |
| `an sequential excitation` | `a sequential excitation` |
| `multi criteria is considered` | `multiple criteria are considered` |
| `photovoltaic power stations has` | `photovoltaic power stations have` |
| `during designing trajectories` | `during trajectory design` |
| `the practical operation is good` | report the measured operational metric |
| `the results certify` | `the results demonstrate` or `the results indicate`, followed by evidence |

Run a final pass for articles, plural agreement, countability, subject-verb agreement, spelling, prepositions, hyphenation, and abbreviation expansion.

## Abstract and introduction architecture

### Abstract

Write one compact paragraph with four moves.

1. Establish the application and the unresolved difficulty.
2. State the proposed method and its mechanism.
3. State the validation setting.
4. Report the outcome and engineering implication.

A reliable skeleton is `A [system] suffers from [difficulty]. To address this problem, a [method] is proposed. The method [mechanism]. Numerical and experimental results show [quantified outcome], while [engineering implication].`

### Introduction

Use a funnel.

1. Start with the application and why it matters.
2. Summarize method families with citations grouped by function.
3. Explain the specific weakness that remains.
4. State the method, stages, and contributions in concrete terms.
5. End with a short section roadmap.

Each contribution should name an object, an operation, and a benefit that appears in the results.

## Family-specific section arrangements

### Nonlinear control and stability

Use `Notation`, `System model`, `Problem statement`, `Control design`, `Stability analysis`, `Simulation or experiment`, and `Conclusion` as appropriate. Define the state, input, output, domain, and assumptions before control laws. Use `Lemma`, `Theorem`, `Proof`, and `Remark` for formal results. Explain the role of feedback linearization, forwarding, singular perturbation, saturation, inversion, or other transformations. State the domain of attraction, convergence property, and robustness condition explicitly.

### Energy, photovoltaic systems, and machine learning

Use `System model or industrial motivation`, `Data acquisition or operating conditions`, `Feature extraction, image formation, clustering, or classifier`, `Training or decision rule`, `Performance metrics`, `Experimental results`, `Physical implication`, and `Conclusion` as needed. Describe physical conditions and data processing before the learning method. Link classification or clustering output back to a physical state. Report class-wise metrics, baselines, and operating ranges.

### Measurement and instrumentation

Use `Problem formulation`, `Motivation`, `Instrument or calibration architecture`, `Nonlinear characterization`, `Measured quantities`, `Experiments and discussion`, and `Conclusion`. Show sensing geometry and calibration flow early. Define the measured quantity, error source, reference instrument, repeatability, and accuracy metric. Compare with a conventional measurement method.

### Converter and energy-storage design

Use `Problem statement`, `Hybrid or averaged model`, `Continuous nonlinear model`, `Linear model`, `Design principles`, `Optimization or matching procedure`, `Case study`, `Small-signal results`, `Large-signal results`, and `Conclusion`. Keep specification matching, model-order matching, and parameter matching visible when they are part of the design. Connect component choices to ripple, transient response, stability, or efficiency. Distinguish analytical, numerical, and hardware validation.

### Robot and trajectory optimization

Use `Application and requirements`, `Kinematics and dynamics`, `Path or trajectory parameterization`, `Objective functions and constraints`, `Optimization algorithm`, `Simulation environment`, `Results and comparison`, `Physical or practical discussion`, and `Conclusion`. State time, energy, smoothness, jerk, collision avoidance, and joint limits explicitly when they are objectives or constraints. Define the Pareto or scalarization rule and the decision procedure. Report feasibility, trajectory quality, and computational cost together.

## Layout and equation conventions

Treat layout as venue-specific while preserving a consistent visual grammar.

- Use numbered sections and subsections. IEEE papers often use Roman numerals and capitalized headings, while other publishers often use Arabic numbering.
- Keep the title compact and technical.
- Add keywords when required by the venue.
- Add a nomenclature block when symbols are numerous. Define symbols before first use in the body as well.
- Center displayed equations and number them consecutively. Keep variables italic, operators upright, and units consistent.
- Use `Fig. 1` or `Figure 1` consistently with the venue. Refer to every figure, table, algorithm, and equation in the text.
- Put figure captions below figures and table captions above tables unless the template says otherwise.
- Use panel labels `(a)` and `(b)` consistently.
- Keep columns, margins, fonts, and heading typography under the publisher template.

## Figure and table design

Use figures as part of the argument.

- Begin with a system schematic, circuit, geometry, workflow, or block diagram that makes the method concrete.
- Use model or algorithm figures when a transformation is central.
- Use line plots for trajectories, characteristic curves, transient responses, errors, and convergence. Put units in axis labels and use named methods in legends.
- Use heatmaps, image formations, confusion matrices, or clustered time series when the method turns signals into spatial or class information.
- Keep color, marker, and line conventions stable across related plots. Make curves distinguishable in grayscale.
- Use tables for parameters, datasets, controller settings, class metrics, ablations, or numerical comparisons. Include units, sample counts, and consistent precision.
- Every visual should answer a question. The surrounding paragraph should state the question, point to the visual, summarize the trend, and explain its engineering meaning.

## Results and discussion pattern

For each result block, use this order.

1. State the setup and baseline.
2. State the metric or visual quantity.
3. Report the observed trend with numbers when available.
4. Explain why the proposed mechanism produces that trend.
5. State the engineering implication and any limitation.

Use separate subsections for numerical simulation, comparison, sensitivity or robustness, and physical experiment when appropriate. Distinguish transient from steady-state response. For control, report tracking error, settling time, overshoot, oscillation, control effort, or stability domain as appropriate. For machine learning, report accuracy, precision, recall, F-measure, confusion information, data split, and operating conditions as appropriate. For trajectory planning, report time, energy, smoothness or jerk, feasibility, collision status, and computational cost.

## Citation and cross-reference habits

Use numeric citations such as `[1]`, `[1–3]`, and `[4,5]` where the venue uses numeric references. Group citations by the method family they support. Avoid citation strings that do not connect to a claim. Use cross-references such as `Fig. 2`, `Table 1`, `Section 3`, and `Theorem 1` consistently.

## Final revision checklist

- The problem and gap can be identified from the first page.
- The abstract includes method and evidence rather than only motivation.
- The introduction ends with concrete contributions and a roadmap.
- The section sequence matches the paper family.
- Equations have defined symbols, units, assumptions, and interpretations.
- Figures and tables are numbered, cited, legible, and necessary.
- Baselines and metrics are explicit.
- Strong claims have quantitative or formal support.
- English is grammatical and terminology is consistent.
- No data, citation, result, or figure has been invented.
