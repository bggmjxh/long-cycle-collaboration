# Long-Cycle Document Set

Use this reference when creating or repairing the document ledger for a long-running project.

## Minimal Set

Create these files for a project expected to span many sessions:

| File | Purpose | Update Frequency |
| --- | --- | --- |
| `README.md` | Entry point, document index, startup flow | When document map or startup flow changes |
| `REQUIREMENTS.md` | Source requirements, boundaries, decisions, non-goals | When user changes product scope |
| `PLAN.md` | Plan of record, milestones, architecture, validation | When route or acceptance criteria changes |
| `PROGRESS.md` | Current status, completed work, blockers, verification, next steps | Every task |
| `HANDOFF.md` | Short restart brief for next session/collaborator | Every task |
| `RULES.md` | Hard workflow, testing, docs, prohibitions | When collaboration rules change |
| `PITFALLS.md` | Risks, traps, avoidance rules, checkpoints | When a new risk is discovered |
| `HUMAN_ACTIONS.md` | Human confirmations, manual actions, external dependencies | When manual intervention or explicit confirmation occurs |

## README.md Template

```markdown
# <Project Name> Collaboration Entry

This directory contains the durable context for <project>.

## Project Core Idea

<One short paragraph describing the product or workstream.>

## Document Map

| File/Directory | Responsibility |
| --- | --- |
| `README.md` | Entry point and startup flow |
| `REQUIREMENTS.md` | Requirements and scope boundaries |
| `PLAN.md` | Plan, milestones, architecture, validation |
| `PROGRESS.md` | Current status and verification |
| `HANDOFF.md` | Next-session handoff |
| `RULES.md` | Workflow and testing rules |
| `PITFALLS.md` | Risks and avoidance rules |
| `HUMAN_ACTIONS.md` | Human confirmations and external actions |

## Startup Flow

1. Read `README.md`.
2. Read `PROGRESS.md` and `HANDOFF.md`.
3. Read `RULES.md`.
4. Read `REQUIREMENTS.md`, `PLAN.md`, or other files only as needed.
5. State objective, edit scope, and validation plan before substantial edits.
```

## PROGRESS.md Template

```markdown
# Progress

Updated: YYYY-MM-DD

## Current Phase

- Milestone:
- Status:
- Next milestone:

## Completed

- ...

## Blockers

- None.

## Latest Verification

- Command/check:
- Result:

## Next Steps

1. ...

## Progress Log

### YYYY-MM-DD - <Task>

Result:

- ...

Validation:

- ...

Remaining:

- ...
```

## HANDOFF.md Template

```markdown
# Handoff

Updated: YYYY-MM-DD

## Latest User Intent

<What the user most recently asked for or confirmed.>

## Current State

- Phase:
- Status:
- Main authoritative files:

## Next Recommended Action

<One concrete action.>

## Do Not Forget

- ...

## Latest Verification

- ...
```

## RULES.md Template

```markdown
# Collaboration Rules

## Startup

1. Read `README.md`.
2. Read `PROGRESS.md` and `HANDOFF.md`.
3. Read `RULES.md`.
4. Read scope/design files only as needed.

## Validation

- Every implementation task requires relevant unit tests.
- Every milestone requires integration tests.
- Documentation-only tasks may use structure/path/key-section checks as substitute validation.
- If tests cannot run, record reason, impact, and substitute verification in `PROGRESS.md`.

## Closeout

- Update `PROGRESS.md`.
- Update `HANDOFF.md`.
- Update `PITFALLS.md` if a risk was found.
- Update `HUMAN_ACTIONS.md` if a manual decision or external action occurred.

## Prohibitions

- Do not overwrite source requirements unless explicitly asked.
- Do not mix future/backlog ideas into current scope unless explicitly approved.
- Do not claim completion without validation.
```

## PITFALLS.md Template

```markdown
# Pitfalls

## Record Template

## YYYY-MM-DD - <Title>

- Background:
- Problem:
- Impact:
- Avoidance rule:
- Future checkpoint:
```

## HUMAN_ACTIONS.md Template

```markdown
# Human Actions

## Use Rules

Record explicit user confirmations, manual operations, external dependencies, and exception approvals.

## Record Template

## YYYY-MM-DD HH:mm - <Action>

- Type: confirmation / manual action / external dependency / exception approval
- Initiator:
- Action:
- Reason:
- Impact:
- Follow-up:
```

## Validation Checks

For document-only setup, run or manually verify:

- all required files exist;
- README document map matches actual files;
- PROGRESS has current phase, latest verification, and next steps;
- HANDOFF has next action and latest validation;
- RULES contains startup, validation, closeout, and prohibitions;
- future/backlog files are isolated from current execution if present.
