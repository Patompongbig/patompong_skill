# Superpowers selection notes

See the [skill catalog](../../CATALOG.md) for skill paths and status.

## brainstorming

**Benefit:** Turn a feature idea into a design whose assumptions you can review.

**Example:** "Clarify what a batch importer should do before planning its implementation."

**Overlap:** Matt grill-me/grilling; Ponytail lite scope discussion.

**Requirements:** File/source access; optional browser companion requires Node.js and Bash.

**Workflow behavior:** design/plan review gates can pause before implementation. Existing user authorization and the selected execution method are preserved; this is an explicit process choice, not a prerequisite for every task.

**Source:** [Pinned upstream](https://github.com/obra/superpowers/blob/bb92a77741419a4ab5f06e711a283343f1ada0c3/skills/brainstorming/SKILL.md).

## writing-plans

**Benefit:** Leave enough detail for another agent to implement without guessing.

**Example:** "Plan the importer with exact validation tests and task interfaces."

**Overlap:** Matt write-spec and spec-to-issues; different task granularity.

**Requirements:** Agreed spec; project conventions; execution method chosen at handoff.

**Workflow behavior:** design/plan review gates can pause before implementation. Existing user authorization and the selected execution method are preserved; this is an explicit process choice, not a prerequisite for every task.

**Source:** [Pinned upstream](https://github.com/obra/superpowers/blob/bb92a77741419a4ab5f06e711a283343f1ada0c3/skills/writing-plans/SKILL.md).

## executing-plans

**Benefit:** Resume long work reliably while avoiding a new implementer context per task.

**Example:** "Execute an approved plan here and report verification and recorded rulings."

**Overlap:** Matt implement; single implementer with ledger rather than per-task delegation.

**Requirements:** Git; project test tools; Bash helpers or documented manual equivalents; final reviewer if supported.

**Source:** [Pinned upstream](https://github.com/obra/superpowers/blob/bb92a77741419a4ab5f06e711a283343f1ada0c3/skills/executing-plans/SKILL.md).

## subagent-driven-development

**Benefit:** Separate implementation from review and retain evidence across compaction.

**Example:** "Implement an approved plan with a fresh worker and reviewer per meaningful task."

**Overlap:** Matt implement-spec; Superpowers emphasizes task briefs, ledger and bounded review loops.

**Requirements:** Multi-agent tools; Git; project tests; Bash helpers or manual equivalents; more review contexts.

**Cost/scope:** multiple fresh agent contexts can increase cost. Select this when independent checks or transcript dimensions justify it; installed does not mean behavioral tests have been run.

**Source:** [Pinned upstream](https://github.com/obra/superpowers/blob/bb92a77741419a4ab5f06e711a283343f1ada0c3/skills/subagent-driven-development/SKILL.md).

## test-driven-development

**Benefit:** Prove tests detect missing behavior before relying on a green run.

**Example:** "Add a failing test for a malformed import row before implementing validation."

**Overlap:** Matt tdd; this version is particularly strict about red-green evidence.

**Requirements:** Runnable project tests; writing-good-tests.md reference.

**Source:** [Pinned upstream](https://github.com/obra/superpowers/blob/bb92a77741419a4ab5f06e711a283343f1ada0c3/skills/test-driven-development/SKILL.md).

## systematic-debugging

**Benefit:** Replace repeated guesses with evidence about where the failure starts.

**Example:** "Trace an importer failure through parser and caller before changing code."

**Overlap:** Matt diagnosing-bugs.

**Requirements:** Relevant logs/runtime/tests; bundled tracing and waiting techniques.

**Source:** [Pinned upstream](https://github.com/obra/superpowers/blob/bb92a77741419a4ab5f06e711a283343f1ada0c3/skills/systematic-debugging/SKILL.md).

## verification-before-completion

**Benefit:** Prevent claims based on a diff, old test result or worker summary alone.

**Example:** "Verify the reproduction and relevant tests before saying the bug is fixed."

**Overlap:** Existing reporting defaults and review workflows; small verification gate.

**Requirements:** The commands that actually prove the specific claim.

**Source:** [Pinned upstream](https://github.com/obra/superpowers/blob/bb92a77741419a4ab5f06e711a283343f1ada0c3/skills/verification-before-completion/SKILL.md).

## diagnosing-superpowers

**Benefit:** Distinguish observed session behavior from speculation about the skill.

**Example:** "Explain repeated task execution in a specified session without modifying its logs."

**Overlap:** Matt retro; focuses on transcript evidence and maintainer reports.

**Requirements:** Authorized local transcripts; analyst agents; optional issue tools and separately requested scrubbed export.

**Cost/scope:** multiple fresh agent contexts can increase cost. Select this when independent checks or transcript dimensions justify it; installed does not mean behavioral tests have been run.

**Boundaries:** transcript analysis is read-only; report findings with file/line evidence. A scrubbed bundle or GitHub issue is a separately requested action with review gates.

**Source:** [Pinned upstream](https://github.com/obra/superpowers/blob/bb92a77741419a4ab5f06e711a283343f1ada0c3/skills/diagnosing-superpowers/SKILL.md).

## requesting-code-review

**Benefit:** Give a reviewer bounded evidence instead of your full conversation history.

**Example:** "Review this feature branch against the approved importer specification."

**Overlap:** Matt code-review and Ponytail review.

**Requirements:** Git diff range; code-reviewer.md; a supported authorized reviewer agent.

**Source:** [Pinned upstream](https://github.com/obra/superpowers/blob/bb92a77741419a4ab5f06e711a283343f1ada0c3/skills/requesting-code-review/SKILL.md).

## receiving-code-review

**Benefit:** Avoid blindly accepting an incorrect or incompatible suggestion.

**Example:** "Check whether a suggested API change breaks current callers before applying it."

**Overlap:** Complements all reviewers instead of replacing them.

**Requirements:** Feedback, code and relevant tests; posting replies only when authorized.

**Source:** [Pinned upstream](https://github.com/obra/superpowers/blob/bb92a77741419a4ab5f06e711a283343f1ada0c3/skills/receiving-code-review/SKILL.md).

## finishing-a-development-branch

**Benefit:** Make the delivery decision and workspace ownership explicit.

**Example:** "Verify a feature branch and keep it for later, or prepare a requested PR."

**Overlap:** Matt pr covers descriptions; this skill covers integration and worktree lifecycle.

**Requirements:** Git; passing project checks; forge access for a requested push/PR.

**Boundaries:** presenting merge/PR/keep options is not permission to push, merge or discard work; use the user-selected option and actual authorization.

**Source:** [Pinned upstream](https://github.com/obra/superpowers/blob/bb92a77741419a4ab5f06e711a283343f1ada0c3/skills/finishing-a-development-branch/SKILL.md).

## using-git-worktrees

**Benefit:** Keep unrelated work isolated and avoid nesting harness-managed worktrees.

**Example:** "Check existing isolation before setting up a feature worktree."

**Overlap:** Supports both Superpowers execution methods and Matt worktree-based implementation.

**Requirements:** Git or native worktree tools; project setup and baseline tests.

**Source:** [Pinned upstream](https://github.com/obra/superpowers/blob/bb92a77741419a4ab5f06e711a283343f1ada0c3/skills/using-git-worktrees/SKILL.md).

## dispatching-parallel-agents

**Benefit:** Investigate unrelated failures concurrently without sharing unnecessary context.

**Example:** "Investigate three independent subsystem failures with separate assignments."

**Overlap:** Matt research/implement-spec also delegate; this is a general dispatch pattern.

**Requirements:** Multi-agent tools; disjoint write scopes; integration verification.

**Source:** [Pinned upstream](https://github.com/obra/superpowers/blob/bb92a77741419a4ab5f06e711a283343f1ada0c3/skills/dispatching-parallel-agents/SKILL.md).

## using-superpowers

**Benefit:** Explain the collection without making it a mandatory global startup process.

**Example:** "Explain which Superpowers execution method fits this agreed plan."

**Overlap:** Matt ask-matt and your small workflow router; adapted to explicit selection.

**Requirements:** Direct file access; only relevant platform reference loaded.

**Source:** [Pinned upstream](https://github.com/obra/superpowers/blob/bb92a77741419a4ab5f06e711a283343f1ada0c3/skills/using-superpowers/SKILL.md).

## writing-skills

**Benefit:** Check whether instructions change agent behavior rather than only looking well written.

**Example:** "Create a reusable importer review skill and compare behavior with and without it."

**Overlap:** toolkit-maintain and Matt writing-for-agents; adds pressure testing.

**Requirements:** Bundled authoring references; behavioral tests require agent support; optional Node.js and Graphviz.

**Cost/scope:** multiple fresh agent contexts can increase cost. Select this when independent checks or transcript dimensions justify it; installed does not mean behavioral tests have been run.

**Source:** [Pinned upstream](https://github.com/obra/superpowers/blob/bb92a77741419a4ab5f06e711a283343f1ada0c3/skills/writing-skills/SKILL.md).
