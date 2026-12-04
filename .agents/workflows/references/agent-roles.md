# Agent roles and coordination

How workflows divide work between the main session and subagents, how models
are chosen, and the formats agents use to hand work to each other. Terms are
defined in the [glossary](glossary.md).

## Coordination levels

Use the lightest level that fits. Each step up costs tokens and review attention.

| Level | Shape | Use when |
| --- | --- | --- |
| **Single session** (default) | Main session does the stage's work; spawns read-only subagents for research and independent review | Almost all work |
| **Orchestrator** (opt-in) | Main session plans, dispatches one implementer subagent per task, integrates, and runs QA; it writes little code itself | Plan has roughly 4+ dependency-ready tasks with disjoint file sets, and the user selects it |

Agent teams, background/cloud agents and parallel worktrees are not used unless
the user explicitly assigns them. If the host cannot delegate, run the role
serially in the main session, as a distinct pass, and label the result
`self-review (no independent context)`.

## Roles

| Role | Default tier | Access | Responsibility |
| --- | --- | --- | --- |
| **Researcher** | Standard | Read-only | Wide reading of code, docs, logs or reference codebases; returns a condensed answer with paths |
| **Author** | Advanced | Writes the stage's owned files | Requirements, contracts, tests and plans; usually the main session |
| **Design reviewer** | Advanced | Read-only | Fresh-context check of a draft artifact against its upstream sources before user review |
| **Implementer** | Standard | Writes code within task scope | Implements one task to Green against the plan, contract and engineering standards |
| **QA verifier** | Advanced | Read-only; may run checks | Independently re-runs checks and reviews the task diff; returns a verdict |
| **Explainer** | Standard | Writes `guide/` only | Produces on-demand implementation explanations |

Roles keep their boundaries: an implementer does not reinterpret requirements, a
reviewer does not rewrite code, a researcher does not decide.

## Model selection

At the **start of each workflow run**, resolve each role's Standard or Advanced
default for the active host using the
[compatibility table](../../COMPATIBILITY.md#agent-roles-and-model-selection).
Show the proposed model and reasoning effort for each role in a single prompt.
Ask the user to confirm or change the choices before starting the run. Use the
exact model name when the host exposes it. If availability is unclear, show
the session model and accept any model name the host supports.

- Explicit model choices take precedence. Use the model name or alias the host
  accepts. If a requested model is unavailable, explain and offer an available
  option from the same host. Never infer an equivalent from another provider.
- Reasoning effort is **medium** on hosts and models that expose it, unless the
  user specifies otherwise.
- Include models named in the invocation in the confirmation. Keep confirmed
  choices across follow-ups in the same run. Ask for confirmation again only
  for a changed model or effort, including a proposed fallback.
- Chat-only workflows (ask-answer, interview, lone-skill) and feature-explain's
  explain mode use defaults without a prompt unless the user selects a model
  or reasoning effort. Confirm that selection before applying it.
- For a main-session role, keep the current model. If the user picks a different
  model, explain how to select it in the host and continue with the current
  model if they prefer.
- If the host cannot set a subagent's model, disclose the actual host default
  or inherited session model when known. Include that fallback in confirmation
  whenever model confirmation applies.

## Writing a brief

Subagents do not inherit the conversation. Every brief states:

1. **Objective** — the single question to answer or task to complete.
2. **Scope** — exact paths, IDs or diff range; what is out of scope.
3. **Inputs** — links to owning files; quote only the clauses that matter.
4. **Constraints** — access rights, protected artifacts, standards to apply.
5. **Output format** — one of the formats below.
6. **Stop condition** — when to return, including when blocked.

Keep briefs self-sufficient but short. Pass references, not pasted documents.

## Return formats

**Researcher.**

```text
ANSWER: 5–10 lines.
EVIDENCE: path:line — what it shows (one per line).
OPEN: unresolved questions or unread areas.
```

**Design reviewer and QA verifier.**

```text
VERDICT: PASS | PASS_WITH_NOTES | FAIL
CHECKS: command — result (only for QA; re-run by the verifier, not copied).
FINDINGS (max 5, BLOCKER/MAJOR only, most severe first):
  [BLOCKER] path:line — defect. Violates: AC-03 / C-02 / engineering.md §Errors.
            Evidence: reproduced | static. Fix direction: one or two lines.
  [MAJOR, deferrable: <reason>] … (only when deferral is justified)
NOTES (optional, max 3, MINOR): one line each.
```

Verdict rules: any BLOCKER → `FAIL`. Any MAJOR → `FAIL`, unless the verifier
marks it `deferrable` with a reason (it does not undermine later tasks or an
acceptance criterion); then `PASS_WITH_NOTES`, and the implementer logs it as
deferred. Deferred MAJORs are listed in the feature-gate report. No findings →
`PASS`. Findings cite the violated clause; a reviewer cannot introduce new
requirements.

## Task packet

What the implementer hands to QA for one task:

```text
TASK: T-04 — <title>. Implements: AC-02, AC-05. Basis: contract.md, plan.md#T-04.
SCOPE: files changed. Review with `git diff -- <these files>`; in single-session
       mode the whole unstaged diff equals this task.
CHECKS RUN: command — result.
CLAIMS: behaviors now satisfied; known limits; deviations from plan with reason.
TESTS REMOVED (if any): path::name — reason — behaviour now covered by <test> | behaviour removed.
```

## Build–verify loop

1. Implementer completes a task and sends the task packet.
2. QA verifier runs in fresh context, re-runs checks, reviews the diff against
   contract, plan and engineering standards, and inspects connected callers
   outside the diff.
3. `PASS` / `PASS_WITH_NOTES` → the task's files are staged (checkpoint), the
   log and `state.json` are updated, the next task starts.
4. `FAIL` → the implementer verifies each finding before acting, fixes confirmed
   ones, may dispute a finding with evidence, and sends a new packet.
5. **Maximum three QA rounds per task.** After the third `FAIL`, or on a dispute
   neither side can settle with evidence, escalate to the user.

Trivial tasks (documentation, configuration, renames) may be batched into the
next task's QA round.

## Feature gate

After all tasks of a feature: run the full acceptance flow and required
quality checks, then dispatch two QA verifiers in parallel — one for spec and
contract conformance, one for engineering standards — over the whole feature
diff. Same verdict format, same loop rules.
