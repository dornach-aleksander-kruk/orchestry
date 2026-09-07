<p align="center">
  <img src="orchestry.svg" alt="Orchestry logo" width="800">
</p>

# Orchestry

> **Configuration prerequisite:** The agent invocation methods described below assume
> that these files are installed in `~/.config/opencode/agents/orchestry/`.

Orchestry is a coordinated team of OpenCode agents for delivering software changes
with explicit requirements, architectural challenge, implementation, independent
review, executable verification, and durable project knowledge.

It is designed for teams that want more than a single coding agent: each specialist
has a clear responsibility, a constrained permission model, and a structured handoff
to the next stage of the workflow.

## Why Orchestry?

Software changes often fail because requirements are implicit, risks are discovered
too late, or verification is treated as an afterthought. Orchestry addresses these
failure modes by separating the work into quality gates:

- requirements are converted into observable acceptance criteria;
- proposed designs are challenged before implementation;
- production changes are made by a dedicated engineer;
- an independent reviewer inspects the actual diff and surrounding code;
- QA maps tests and checks to every acceptance criterion;
- verified decisions and lessons can be preserved for future sessions.

The system favors the smallest correct change, evidence over assumptions, and clear
ownership over parallel edits to the same files.

## Agent Team

| Agent | Responsibility | Writes files? |
| --- | --- | --- |
| `orchestry/orchestrator` | Leads the complete workflow, manages scope, delegates work, resolves findings, and owns the final report. | No |
| `orchestry/product_manager` | Defines actors, use cases, non-goals, acceptance criteria, edge cases, assumptions, and blocking questions. | No |
| `orchestry/devils_advocate` | Challenges the proposed design and business assumptions, identifying concrete risks and simpler alternatives. | No |
| `orchestry/core_engineer` | Implements production changes, handles integrations and schemas, and verifies the implementation. | Yes |
| `orchestry/code_reviewer` | Independently reviews correctness, security, performance, maintainability, and test quality. | No |
| `orchestry/qa_engineer` | Creates scoped tests and fixtures and verifies acceptance criteria with execution evidence. | Tests and approved test configuration only |
| `orchestry/knowledge_keeper` | Provides read-only onboarding context and records verified, durable project knowledge. | Markdown documentation only, when explicitly authorized |

## Workflows

### Two-entry-point flow

The system supports two ways to start work: through the **Orchestrator** for the
full analysis process, or directly through the **Core Engineer** for simple changes
and bug fixes.

```text
                             [ USER ]
                                  │
              ┌───────────────────┴───────────────────┐
              │                                       │
              ▼ (Complex task / New feature)         ▼ (Simple task / Bug fix)
     ┌──────────────────────────────┐                  │
     │ 1. Orchestrator              │                  │
     └──────────────┬───────────────┘                  │
                    ▼                                  │
     ┌──────────────────────────────┐                  │
     │ 2. Product Manager / BA      │                  │
     └──────────────┬───────────────┘                  │
                    ▼                                  │
     ┌──────────────────────────────┐                  │
     │ 3. Devil's Advocate          │                  │
     └──────────────┬───────────────┘                  │
                    │                                  │
                    └──────────────────┬───────────────┘
                                       │
                                       ▼
                        ┌──────────────────────────────┐
                        │ 4. Core Engineer             │
                        └──────────────┬───────────────┘
                                       ▼
                        ┌──────────────────────────────┐
                        │ 5. Code Reviewer & Security  │
                        └──────────────┬───────────────┘
                                       ▼
                        ┌──────────────────────────────┐
                        │ 6. QA / Test Engineer        │
                        └──────────────┬───────────────┘
                                       ▼
                        ┌──────────────────────────────┐
                        │ 7. Knowledge & Memory Keeper │
                        └──────────────────────────────┘
```

### Full workflow

Use `orchestry/orchestrator` as the primary entry point when a change has meaningful
business, architectural, security, or operational implications.

```text
Request
  -> Product Manager: scope and acceptance criteria
  -> Devil's Advocate: risks and design challenge
  -> Core Engineer: implementation
  -> Code Reviewer: independent review
  -> QA Engineer: tests and acceptance verification
  -> Knowledge Keeper: durable documentation, when useful
  -> Final evidence-based report
```

The Orchestrator is responsible for:

1. Reading the request, repository instructions, relevant code, and test commands.
2. Establishing a scope contract with acceptance criteria, non-goals, and decisions.
3. Resolving material risks before implementation begins.
4. Assigning bounded implementation units and preventing overlapping file ownership.
5. Sending the actual changes to an independent reviewer.
6. Sending the reviewed implementation to QA for executable verification.
7. Repeating review and testing after in-scope fixes when necessary.
8. Capturing only validated and reusable project knowledge.
9. Reporting changes, verification results, residual risks, and follow-ups.

### Core Engineer fast path

For small, well-defined changes, invoke `orchestry/core_engineer` directly. This
skips the Product Manager and Devil's Advocate, but it does not skip the downstream
quality gates:

```text
Request
  -> Core Engineer: implementation and local verification
  -> Code Reviewer: independent review
  -> QA Engineer: tests and acceptance verification
  -> Knowledge Keeper: durable documentation, when useful
```

The Core Engineer should recommend switching to the full Orchestrator workflow when
the request involves ambiguous business rules, major architectural decisions,
security-sensitive behavior, or significant migration risk.

## Quality Gates

Every non-trivial change should leave an inspectable evidence trail.

### Requirements gate

The Product Manager returns a concise scope contract containing:

- goal, actors, outcome, and explicit non-goals;
- primary and alternative use cases;
- stable acceptance criteria such as `AC-1` and `AC-2`;
- edge cases and expected behavior;
- blockers, assumptions, and focused questions;
- code and documentation paths supporting the analysis.

Criteria should be observable and testable, preferably in Given/When/Then form.

### Design gate

The Devil's Advocate tests the proposed solution against the evidence available in
the repository. The review considers scale, consistency, trust boundaries, failure
modes, retries, concurrency, migration safety, operational cost, rollback, and
unnecessary complexity.

The goal is not to block work for hypothetical reasons. The output should distinguish
release-blocking risks from accepted constraints and recommend the smallest practical
mitigation.

### Implementation gate

The Core Engineer:

- reads repository conventions, relevant callers, schemas, tests, and existing
  project memory before editing;
- preserves user and other-agent changes;
- implements the smallest change that satisfies the accepted scope;
- validates inputs at trust boundaries and enforces authorization where applicable;
- handles errors, transactions, retries, dependencies, and secrets deliberately;
- runs the relevant tests, type checks, linters, or builds;
- reports actual outcomes rather than inferred success.

### Review gate

The Code Reviewer inspects the actual diff and its context independently of the
implementer's claims. Review coverage includes:

- behavior against each relevant acceptance criterion;
- error paths, boundaries, retries, concurrency, and cleanup;
- API, schema, persistence, and migration contracts;
- injection, XSS, SSRF, path traversal, authorization, secrets, and sensitive logs;
- performance issues such as unbounded work, N+1 queries, and unnecessary computation;
- test quality, false positives, flakiness, and over-mocking.

The reviewer does not edit files. Findings are cited using `file:line` references and
separated into introduced defects, reachable pre-existing defects, and unrelated
observations.

### QA gate

The QA Engineer maps every acceptance criterion to an automated test or an explicit
manual check. Test selection is proportional to the change: unit, integration, and
end-to-end tests are used where they provide value, not as a mandatory checklist.

QA covers successful behavior and relevant boundaries such as invalid input,
authorization, empty data, duplicates, failures, retries, concurrency, and
regressions. Tests must be deterministic, isolated, and based on existing project
conventions.

### Knowledge gate

The Knowledge Keeper preserves durable information only when it is verified and
useful across sessions. Suitable content includes confirmed conventions, domain
rules, non-obvious constraints, architectural decisions, reproducible verification
commands, and validated troubleshooting lessons.

Routine changes do not require a documentation update. Existing documentation is
updated rather than replaced with competing sources of truth.

## Permission Model

Permissions reinforce the separation of responsibilities:

- the Orchestrator coordinates but cannot edit files;
- the Product Manager and Devil's Advocate analyze without editing or shell access;
- the Core Engineer can edit and run commands within the implementation workflow;
- the Code Reviewer is read-only and does not delegate fixes;
- the QA Engineer edits assigned tests, fixtures, and approved test configuration;
- the Knowledge Keeper can edit only explicitly authorized Markdown documentation.

No agent is authorized by these definitions to commit, push, deploy, access live
production systems, or perform destructive operations without explicit authorization.

## Reporting Convention

Agents return structured reports so that the next handoff is unambiguous. Reports
should include:

- status or verdict;
- acceptance criteria and evidence;
- exact files changed or inspected;
- commands run and their actual results;
- blockers and environmental limitations;
- residual risks and out-of-scope observations;
- the recommended next handoff.

The final response must not describe work as complete when required checks are
blocked or unverified.

## Repository Layout

```text
.
├── orchestrator.md
├── product_manager.md
├── devils_advocate.md
├── core_engineer.md
├── code_reviewer.md
├── qa_engineer.md
├── knowledge_keeper.md
└── README.md
```

Each Markdown file contains an agent definition with its description, execution mode,
model, permission boundaries, operating instructions, and handoff format.

## Using the Agents

Use the exact agent names defined in this repository when selecting or delegating to
an agent:

- `orchestry/orchestrator` for the complete coordinated process;
- `orchestry/core_engineer` for the direct implementation path;
- `orchestry/product_manager` for requirements analysis;
- `orchestry/devils_advocate` for design and risk challenge;
- `orchestry/code_reviewer` for an independent review;
- `orchestry/qa_engineer` for scoped tests and acceptance verification;
- `orchestry/knowledge_keeper` for onboarding or durable documentation.

Every delegated task should provide the goal, execution mode, current context,
acceptance criteria, accepted decisions, exact read/write boundaries, prohibited
changes, upstream findings, verification commands, and expected report format.

## Design Principles

- **Evidence before assumptions:** inspect the repository and execution results before
  making consequential decisions.
- **Minimal viable change:** avoid speculative abstractions, unrelated cleanup, and
  unnecessary dependencies.
- **Independent quality checks:** implementation, review, and QA are separate gates.
- **Explicit ownership:** parallelize only independent work with disjoint file scope.
- **Security by default:** protect trust boundaries, secrets, credentials, and data.
- **Reversible decisions:** record alternatives, rationale, consequences, and residual
  risk for significant choices.
- **Honest verification:** distinguish passed, failed, blocked, and not-run checks.
- **Durable context:** preserve validated knowledge without turning assumptions into
  project rules.

## License

No license has been defined for this repository yet.
