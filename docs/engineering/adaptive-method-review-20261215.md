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

### Auditoria do replay e das fronteiras de estado (2026-12-15)

Baseline `19ad19264e80163d3f7896385adf9dcbc81f5903`, 147 blobs. [js/tests/test-replay.js](https://github.com/Soturine/AIMalexi_RPG_Ficha/blob/19ad19264e80163d3f7896385adf9dcbc81f5903/js/tests/test-replay.js) compara estado sanitizado live/replay, verifica PV, SAN, sorte, mitos, efeitos majorWound, conteúdo do trace, ausência de campos fora do domínio e imutabilidade do consumidor/trace. Reusar este contrato em vez de substituir arquitetura de eventos por metodologia genérica.

**Questão concreta:** o teste de APPLY_DAMAGE exige ADD_STATUS em effects[0]; confirmar se posição é parte do contrato do evento ou detalhe incidental. Se a ordem é causal/serializada, preservar; se efeitos comutativos são admitidos, comparar semântica e estado final mantendo uma negativa com efeito faltante. Não flexibilizar a integridade ou a ordem necessária por conveniência. A comparação sanitizada é projeção de domínio, não prova de igualdade de toda ficha ou estado de campanha. Expandir só se houver consumidor que exija outros campos.

Plano: mapear event ontology, executor, replay, outbox e persistência/testes existentes; caracterizar eventos e versões; property/metamorphic para repetição de trace válido e independência de campos fora do domínio; integração e falhas de persistência para recuperação/sincronização; avaliação humana de jornada de mestre/jogador. Efeito de regras, sincronização e experiência são critérios distintos. Preservar regras autorizadas, não incluir material de livros ou dados de jogadores. Comparar arquitetura atual e ajustes locais por evidência, pesquisar event sourcing/replay e testes contemporâneos quando pertinente. Sem execução ou alteração de runtime. NOT_RUN.
