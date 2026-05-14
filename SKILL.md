---
name: long-cycle-collaboration
description: Create, operate, audit, and hand off long-cycle AI-assisted work across many sessions or collaborators. Use when Codex is asked to set up durable project context, maintain continuity for long-running tasks, design multi-session handoff rules, coordinate human/AI collaboration, create README/PLAN/PROGRESS/HANDOFF/RULES/PITFALLS/HUMAN_ACTIONS documents, or recover project state before continuing implementation.
---

# Long-Cycle Collaboration

Use this skill to keep long-running work continuous when chat history is incomplete, tasks span days or weeks, or multiple people/agents may touch the same project.

Core principle: durable project state must live in repo files, not only in conversation memory.

## Operating Modes

Choose the mode that matches the user request:

- **Initialize**: create a long-cycle collaboration document set for a project.
- **Resume**: read existing context files and continue the next task.
- **Checkpoint**: update progress during or after a substantial task.
- **Handoff**: prepare the next session or collaborator to continue safely.
- **Audit**: check whether the project has enough continuity metadata and validation records.

When creating or updating document templates, read `references/document-set.md`.

## Startup Workflow

For any existing long-cycle project:

1. Read the project entry file first, usually `README.md`.
2. Read current state files: `PROGRESS.md` and `HANDOFF.md`.
3. Read rules before editing: `RULES.md`.
4. Read scope files only as needed:
   - `REQUIREMENTS.md` for product scope and non-goals.
   - `PLAN.md` for milestones, architecture, and acceptance criteria.
   - Domain-specific docs or prototypes only when relevant.
5. State the current phase, task objective, intended edit scope, and validation plan before substantial edits.

Do not load future/backlog files by default if the project says they are excluded from current scope.

## Document Ledger

Use separate files for separate kinds of truth:

- `README.md`: entry point, document index, startup instructions.
- `REQUIREMENTS.md`: source requirements, boundaries, non-goals, decisions.
- `PLAN.md`: single plan of record, milestones, architecture, execution route, validation.
- `PROGRESS.md`: current status, completed work, blockers, latest verification, next steps.
- `HANDOFF.md`: concise next-session briefing.
- `RULES.md`: hard workflow rules, test rules, documentation rules, prohibited actions.
- `PITFALLS.md`: discovered risks, traps, avoidance rules, review checkpoints.
- `HUMAN_ACTIONS.md`: human confirmations, manual interventions, external dependencies, exception approvals.

Prefer adding a small project-specific file over overloading one document with all information.

## Execution Loop

For every task:

1. Reconstruct context from the ledger.
2. Identify whether the task changes requirements, plan, code, tests, docs, or handoff state.
3. Execute with the smallest durable change that advances the goal.
4. Validate:
   - Code task: run relevant unit tests.
   - Milestone: run integration tests.
   - Documentation-only task: run structure/path/key-section checks and explicitly record that this replaces code tests.
5. Update `PROGRESS.md` and `HANDOFF.md` before finishing.
6. Update `PITFALLS.md` if a new risk or repeated mistake was found.
7. Update `HUMAN_ACTIONS.md` if the user made a scope decision, approved an exception, or performed an external/manual action.

Never claim completion without either tests or an explicit substitute validation record.

## Handoff Rules

`HANDOFF.md` should be short and operational. Include:

- latest user intent;
- current project phase and status;
- primary files and which ones are authoritative;
- exact next recommended action;
- blockers, missing resources, or assumptions;
- things the next agent must not forget;
- latest validation result.

Keep historical detail in `PROGRESS.md`; keep `HANDOFF.md` optimized for fast restart.

## Multi-Person Collaboration

For human/AI or multi-agent work:

- Treat `PLAN.md` as the shared contract, not the chat transcript.
- Record human decisions in `HUMAN_ACTIONS.md` with reason and impact.
- Do not overwrite unrelated changes; inspect and integrate them.
- Use `PROGRESS.md` to record what was actually completed, not what was intended.
- When concurrent work is likely, define ownership by file/module and record it in `HANDOFF.md` or the relevant plan section.

## Continuity Audit

Before major work or at closeout, check:

- Is there a clear entry file?
- Can a new session identify current phase in under two minutes?
- Are requirements, plan, progress, handoff, rules, pitfalls, and human actions separated?
- Does the latest progress entry include validation?
- Does handoff name the next concrete action?
- Are future/backlog ideas isolated from current scope?
- Are manual decisions auditable?

If any answer is no, fix the ledger before adding more implementation complexity.
