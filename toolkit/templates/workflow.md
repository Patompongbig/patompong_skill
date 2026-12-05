# <workflow-name> workflow

> <One sentence describing the outcome.>

<!-- Keep the applicable sections in this order. Link shared rules where needed. -->

## Purpose

<Where this workflow fits and when to select it. Add context beyond the summary.>

## Modes

| Mode | Use when | Writes | Ends with |
| --- | --- | --- | --- |
| review | <trigger> | Chat findings | <exit condition> |
| create | <trigger> | <owned files> | <exit artifact> |
| update | <trigger> | <owned files> | <exit artifact> |

<Default mode when the request does not name one.>

## Inputs

<Required and optional inputs, with their owning files. State which missing
input blocks the stage and which only limits it.>

## Outputs

<Artifacts, their paths relative to the target project, and which files this
workflow owns.>

## Roles and models

| Role | Default tier | Access | Responsibility |
| --- | --- | --- | --- |
| <role> | <Standard or Advanced> | <read-only / writes owned files> | <one line> |

<Link the shared [model-selection rules](references/agent-roles.md#model-selection)
when this workflow uses them.>

## Skills

<Link each skill used by this workflow and say when to load it.>

## Content standard

<Describe output requirements or link to a longer schema if this workflow needs one.>

## Procedure

1. **<Phase name>.** <Intent, key obligations and judgement calls. Describe what
   good looks like, not keystrokes.> *Exit:* <observable condition>.
2. **<Phase name>.** <...> *Exit:* <...>.

## Gates

- **Entry:** <conditions that must hold before the first write>.
- **Exit:** <conditions that must hold before the stage reports done>.

## Boundaries

<Scope, write access and actions specific to this workflow.>

## Done when

<Observable completion conditions, including what is handed to the next stage.>

## Example invocations

- "Use workflow <workflow-name> to <task>."

<!-- Links are written for the destination. Store as .agents/workflows/<workflow-name>.md and add one row to
workflows/INDEX.md. Use target-project-relative paths for project outputs. -->
