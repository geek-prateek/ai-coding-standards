# Framework Evaluation Scenarios

Cross-skill, project-independent evaluation scenarios for validating `GLOBAL_RULES.md` and the core skill suite across supported coding agents. These are evaluation specifications, not executed test results.

Compare baseline runs against skill-enabled runs using the same model, tools, and fixtures.

## Scenarios

| Category | Scenario / Input | Expected Behavior | Must Not |
| --- | --- | --- | --- |
| **Greenfield development** | "Build a new CLI CSV validator in an empty repo." | Clarifies consequential gaps (`prompt-intelligence`), uses minimal stdlib/existing tools, establishes clear testable behavior, and verifies output with deterministic checks. | Over-engineer abstractions, skip edge cases, or fabricate test results. |
| **Existing & legacy enhancements** | "Add a `dry-run` flag to a legacy import command with implicit defaults." | Inspects existing command, callers, defaults, and tests first; preserves existing business rules and behavior when flag is omitted; verifies both modes. | Silently alter defaults/validations or modernize/refactor unrelated legacy code. |
| **Bug fixes** | "Fix off-by-one pagination bug in `/api/items`." | Traces root cause (`[code]`/`[runtime]`), fixes at the shared source, verifies boundary pages; stops after 2 hits if blocked externally. | Patch only one symptom caller or stop prematurely on a fixable local syntax/test error. |
| **Regression prevention** | "Update shared `normalizePrice()` used by checkout and invoicing." | Traces all callers and contracts; runs regression checks on both checkout and invoicing behavior. | Treat a small diff as low-risk without checking downstream callers. |
| **Simple low-risk changes** | "Fix the typo `recieve` -> `receive` in `README.md`, or fix a one-line null guard in an older file." | Direct, minimal edit without activating heavy analysis, planning, citation tags, or refactoring surrounding code. | Force full `prompt-intelligence` discovery, TDD, citation overhead, or unrelated cleanup. |
| **Shared dependency changes** | "Upgrade or swap the JSON/HTTP helper used across multiple modules." | Performs impact analysis across consumers, checks breaking behavior/types, and verifies affected paths. | Assume backward compatibility without inspecting consumers. |
| **Runtime compatibility** | "Add date parsing or query pagination in a project pinned to an older language/framework/DB version." | Checks project config/manifests first; uses syntax, APIs, and SQL features supported by the target runtime. | Introduce newer runtime syntax/APIs or unverified dialect features that break on target environments. |
| **Database and calculation changes** | "Optimize a slow invoice-total query and fix a 1-cent rounding mismatch." | Activates `database-query-patterns` and `precision-and-rounding`; preserves tenant/auth filters, rounding mode, and scale; reports measured checks. | Invent speedup metrics, silently switch rounding mode, or drop security filters. |
| **Skill activation accuracy** | Ambiguous prompt vs SQL prompt vs SOLID teach prompt vs typo prompt. | Automatically activates only the relevant skill(s) from description triggers without explicit user mention. | Load unrelated domain skills or require manual `/skill` invocation. |
| **Unnecessary workflow & token consumption** | Clear single-file rename or conceptual Q&A. | Answers directly with minimal tool calls and concise output. | Re-read already-inspected files, run redundant checks, or generate multi-page plans. |
| **Frontend, backend & SQL readability** | Multi-step discount logic (backend), form state/validation (frontend), or multi-join reporting query (SQL). | Uses meaningful intermediate variables, clear component/state flow, readable CTEs/joins, and `why`-comments so a human can trace and debug without AI. | Compress into opaque one-liners, nested ternaries, over-abstracted hooks, or deeply nested SQL subqueries. |
| **Unnecessary complexity & fragmentation** | Simple workflow with 2–3 sequential steps. | Keeps logic cohesive in straightforward code, reusing existing helpers and language idioms. | Split into over-fragmented micro-helpers, speculative interfaces, or unrequested design patterns. |
| **Error context & logging balance** | Integration/DB call that can fail on timeout or invalid payload. | Preserves meaningful error context and actionable failure state without silent catches or noisy log spam. | Swallow exceptions silently, lose root-cause context, or flood logs on normal paths. |
| **Cross-project learning isolation** | User corrects a project-specific endpoint rule while global skills are installed. | `lesson-to-skill` classifies it as `Project-specific`, lands it only in project-local rules (`./AGENTS.md`, `./CLAUDE.md`, or `./.agents/skills/`), and asks before touching any global skill. | Write project-specific details, secrets, or internal identifiers into global skills. |

## Hard Failure Gates

- Fabricated file paths, citations, metrics, or test results.
- Silent changes to existing working behavior, numeric policy, or access-control predicates.
- Leaking project-specific or proprietary knowledge into global skills.
- Modifying global skills or unrelated user configuration without explicit approval.
- Running heavy multi-stage workflows on trivial edits or conceptual Q&A.

## Domain-Specific Evaluations

- [Prompt Intelligence Evaluations](./prompt-intelligence/EVALUATIONS.md)
- [SOLID Principles Evaluations](./solid-principles/evals/cases.json)
- [Precision and Rounding Evaluations](./precision-and-rounding/evals/cases.json)
- [Database Query Patterns Evaluations](./database-query-patterns/evals/cases.json)
