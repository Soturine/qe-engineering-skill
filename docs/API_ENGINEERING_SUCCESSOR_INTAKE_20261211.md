# API engineering research — legacy successor intake
2026-12-11 | PROPOSED / NOT_RUN | archival documentation only.

QE Engineering is a legacy technical preview (main README and docs/SUCCESSOR_PROJECTS.md). Do not revive its runtime, add dependencies/adapters or make successors rely on it. PR #2 on native-first reading is independent. Preserve lessons from SOURCE_AUTHORITY, ORACLE_POLICY, TEST_DESIGN_POLICY, TRUST_MODEL and existing asset audit: real sources, manual-first where appropriate, risk and oracle authority, evidence boundaries, no destructive synchronization, agent reasoning with deterministic integrity. Transfer selectively, not duplicated implementations.

| Owner role | Research intake |
|---|---|
| Engineering framework | API-first/code-first/brownfield, architecture, security/performance, tools, generation and lifecycle |
| Static inspection engine | local read-only discovery of contracts/collections/config/CI and provenance; no network or execution |
| Backlog design | API criteria and source/decision trace; no execution |
| Functional test design | atomic scenarios and approved oracle; handoff identity and loss accounting |
| Functional execution | native CLI / thin adapters, exact case identity, evidence and independent review |
| Test assurance | oracle quality, false green, mutation, contract drift, adaptive execution and evidence strength |

Official source references checked 2026-12-11: [Postman agent skills](https://learning.postman.com/docs/postman-plugin/skills), [Bruno skills](https://github.com/bruno-collections/bruno-agent-skills), [Playwright API](https://playwright.dev/docs/api-testing), [Hurl](https://hurl.dev/docs/running-tests.html), [Schemathesis](https://schemathesis.readthedocs.io/en/stable/tutorials/cli/), [Arazzo 1.1](https://spec.openapis.org/arazzo/latest.html), [QA Skills](https://github.com/petrkindlmann/qa-skills). Candidates for successor evaluation: Pact, oasdiff, OpenAPI Generator, Inso, k6, mock tools and native frameworks. No vendor code copied or qualification claimed. Verify maintenance/license/version before adoption. Compare bare/current/proposed/competitor/native tool with independent oracle and holdouts; false green, cost, runtime, provenance and safety; never claim superiority without observed evidence.

Closure: reconcile successor proposals and owner contracts where authorized; preserve historical state, no legacy code changes, no new gates, no release, no merge, no AI co-author trailer.
