---
name: scientific-engineering-paper-style
description: Write or revise English engineering research papers with evidence-based structure, formal technical language, journal-aware layout, and clear figures and tables. Apply when a user asks for scientific paper drafting, revision, organization, or presentation in control, energy, robotics, measurement, or machine-learning engineering.
metadata:
  short-description: Write structured engineering research papers
---

# Scientific engineering paper style

Use this skill to produce an original engineering research paper with a clear chain from physical problem to mathematical model, method, analysis, and measurable validation. Keep scientific claims, data, citations, and visual content grounded in the supplied evidence. Match the target journal instead of forcing one publisher template onto every paper.

## Domain routing and privacy constraint

Route the request before drafting.

- The skill and all of its references must contain no personal names, author names, or other identifying names. Use role descriptions and domain labels instead.
- For control science and closely related engineering requests, including automatic control, nonlinear control, photovoltaic control, maximum-power-point tracking, robotics control, trajectory planning, converter control, system stability, and industrial measurement, read [references/control-science-style-summary.md](references/control-science-style-summary.md) and use its evidence-based summary as the style profile.
- For requests outside those domains, do not apply the control-science profile automatically. Tell the user that the field-specific reference is missing and ask them to provide representative papers or a journal style guide. Continue with the generic engineering-paper guidance only when the user wants a provisional draft.
- If a request mixes control science with another discipline, use the control-science profile for the control-science portion and flag the other discipline for additional references.

The control-science profile guides organization, grammar, formal analysis, visual communication, and result discussion. It does not authorize copying sentences, inventing results, or overriding the target journal's requirements.

## Operating procedure

1. Identify the research family and apply the domain routing rule above. Choose nonlinear control, energy and photovoltaic systems, machine learning and monitoring, measurement and instrumentation, converter design, or robot and trajectory optimization. Use the family-specific outline in the style guide.
2. Define the engineering problem, the gap, the proposed mechanism, and the measurable evidence before drafting prose.
3. Draft the abstract as four moves. Establish the context and gap, state the method, name the validation setting, and report concrete outcomes or the contribution.
4. Draft the introduction as a funnel. Start with the application or system, summarize relevant method families, identify the unresolved issue, state the proposed method and contributions, and give a short section roadmap.
5. Build sections around verifiable objects. Define notation before use, state assumptions, number equations, connect each equation to an interpretation, and separate design, analysis, and validation.
6. Use technical discourse markers in moderation. Prefer phrases such as `In this paper,`, `First,`, `Next,`, `Finally,`, `Based on`, `It is noted that`, `where`, `as shown in Fig.`, and `The results suggest that` when they accurately describe the work.
7. Present results through reproducible comparisons. State the baseline, parameter or data setting, metric, observed trend, and engineering implication. Include physical interpretation when the study permits it.
8. Match the target venue template. Preserve its column layout, heading levels, caption rules, reference style, and nomenclature conventions.
9. Run an English and consistency pass. Correct agreement, articles, countability, spelling, hyphenation, abbreviation expansion, symbol definitions, units, and cross-references.
10. Run a claim audit. Every strong adjective such as `novel`, `general`, `effective`, `robust`, or `significant` needs a defined comparison, theorem, metric, or experiment that supports it.

## Required output behavior

For a new paper, produce a title, abstract, keywords, section outline, and prose that follow the selected family. Include equations, tables, algorithms, and figure specifications when the technical content requires them. Use numeric citations and cross-references only when they match the selected venue.

For a revision, preserve the author's technical meaning and data. Improve organization, transitions, formal definitions, result interpretation, and visual communication. Mark any sentence whose claim cannot be supported by the supplied evidence.

When the user requests a style imitation, create original wording shaped by observable scientific conventions. Do not copy distinctive sentences or fabricate results, citations, data, or author-specific claims.

## Quality gate

Before finishing, verify the following.

- The abstract states problem, method, validation, and result or contribution.
- The introduction contains a real gap and a concrete contribution paragraph.
- The selected family has a coherent section sequence.
- All symbols, acronyms, units, figures, tables, and equations are defined and cross-referenced.
- Figures have readable axes, units, legends, panel labels, and captions that state what is being compared.
- Tables report metrics with units and consistent significant digits.
- Results distinguish simulation, numerical study, and physical experiment.
- English is grammatical and terminology is consistent.
- The target journal template and reference style are respected.
- No result, citation, or visual is invented.
