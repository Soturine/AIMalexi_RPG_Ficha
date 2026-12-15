# Adaptive engineering and evaluation review — AIMalexi_RPG_Ficha

2026-12-15 | Documentary review / PROPOSED / tests NOT_RUN. Scope: repository entrypoint and open PR metadata; not a full source, runtime or security audit. No change to existing release/requirements.

## Observed baseline
README.md: static web character sheets for CoC 7e, IndexedDB/fallback, JSON backup, keeper and compendium; upstream project attribution and Node test runner.

## Method selection and rationale
Use edition-bound domain rules, specification by example and property tests for derived values/import/export; characterization of existing UI before refactor; manual tabletop usability and browser interaction tests. Semantic assistant/creative features only if actually in scope, no mandatory AI runtime.

## Candidate qualification scenarios
Import/export a fictional character and keeper record, preserve IDs/assets and unknown values across reload/fallback; verify legal roll/attribute calculation per approved edition, invalid input and storage failure. Accept different valid sheet layouts and no exact screenshot mandate.

## Boundaries and next evidence
Keep existing static architecture, source/edition attribution and rights; no distribution of restricted rulebooks or invented implementation. Audit upstream divergence before merging changes.

## Adaptive lifecycle decision
Before material discovery, development, audit, correction or promotion inspect actual code, requirements, tests, prior decisions and risk. Compare current approach, alternative approaches (including novel ones), hybrid and simplification/no change. Research up-to-date primary sources when it can change a material decision; record date/version, evidence, fit, cost and limitations; if unavailable or unauthorized say so. No fixed methodology registry, mandatory TDD or indiscriminate removal of deterministic checks. Audit whether tests protect a capability or essential contract; accept alternate valid solutions; preserve approved criteria/frozen regressions, test negative and benign controls, distinguish real execution from mock, and qualify the grader. Reassess when evidence changes. Use the smallest sufficient process; no new dependencies, universal gate or metric-count target. All proposed examples NOT_RUN.

## Research leads (recheck at adoption)
- https://www.w3.org/WAI/test-evaluate/
- https://agilealliance.org/glossary/atdd/

## Narrow maintenance qualification (NOT_RUN)

Inspect upstream attribution and implemented rule/export functions before making any change. A fictitious character with independently derived values should retain field values and edition-specific calculations after permitted save/export/import; alternative display layouts pass if the same documented data and interactions survive. Missing field or unsupported edition must remain explicit rather than invent a rule. Use native browser walkthrough and independent calculation/round-trip evidence as applicable. Preserve scope and authorship; no universal RPG engine or edition conversion introduced. [W3C WAI](https://www.w3.org/WAI/test-evaluate/).
