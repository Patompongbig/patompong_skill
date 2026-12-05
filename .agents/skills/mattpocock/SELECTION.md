# Matt Pocock selection notes

See the [skill catalog](../../CATALOG.md) for skill paths and status.

## M01: ask-matt

**Overlap:** Overlaps the local catalog and toolkit-maintain routing.

**Compatibility:** Its map assumes almost the whole collection; rewrite to reference only selected skills.

**Example request:** Help me choose a workflow for a multi-session feature.

**Source:** [Pinned upstream](https://github.com/mattpocock/skills/blob/49dd158d1076134a641b33efb035946536778336/skills/engineering/ask-matt/SKILL.md).

## M02: code-review

**Compatibility:** Requires a fixed base, Git tracker configuration, and parallel reviewers; do not install as a duplicate automatic correctness reviewer.

**Example request:** Review this branch against main and the local feature spec.

**Source:** [Pinned upstream](https://github.com/mattpocock/skills/blob/49dd158d1076134a641b33efb035946536778336/skills/engineering/code-review/SKILL.md).

## M03: codebase-design

**Overlap:** Adds architecture vocabulary beyond normal Codex behavior.

**Compatibility:** Requires specific jargon; relax forced terminology for plain-language explanations and make parallel design optional.

**Example request:** Compare two interface designs for this parser.

**Source:** [Pinned upstream](https://github.com/mattpocock/skills/blob/49dd158d1076134a641b33efb035946536778336/skills/engineering/codebase-design/SKILL.md).

## M04: diagnosing-bugs

**Compatibility:** Rigid no-hypothesis-before-reproduction gates can stall restricted environments; use its useful loop guidance to improve the local skill.

**Example request:** Diagnose this intermittent export failure with a repeatable check.

**Source:** [Pinned upstream](https://github.com/mattpocock/skills/blob/49dd158d1076134a641b33efb035946536778336/skills/engineering/diagnosing-bugs/SKILL.md).

## M05: domain-modeling

**Overlap:** Adds persistent project knowledge, not personal toolkit preferences.

**Compatibility:** Writes glossary changes during discussion; agree the project scope and keep outputs outside .agents.

**Example request:** Clarify what job, result, and import mean and record agreed terms.

**Source:** [Pinned upstream](https://github.com/mattpocock/skills/blob/49dd158d1076134a641b33efb035946536778336/skills/engineering/domain-modeling/SKILL.md).

## M06: grill-with-docs

**Overlap:** Alternative to grill-me with persistent documentation.

**Compatibility:** Wrapper is only skill dispatch; both dependencies are needed. Keep deliberate interviews optional rather than asking exhaustively on routine work.

**Example request:** Stress-test this design and document the terms we agree on.

**Source:** [Pinned upstream](https://github.com/mattpocock/skills/blob/49dd158d1076134a641b33efb035946536778336/skills/engineering/grill-with-docs/SKILL.md).

## M08: implement

**Overlap:** Overlaps ordinary implementation work in normal Codex mode.

**Compatibility:** Commits automatically and inherits mandatory checkpoints/subagent assumptions from dependencies; adapt before use.

**Example request:** Implement this approved ticket and verify it.

**Source:** [Pinned upstream](https://github.com/mattpocock/skills/blob/49dd158d1076134a641b33efb035946536778336/skills/engineering/implement/SKILL.md).

## M07: implement-spec

**Overlap:** Heavy alternative to the ordinary implementation workflow.

**Compatibility:** Creates branches, merges, can open/ready PRs and close tickets; requires explicit scope and a host with delegation support.

**Example request:** Implement this approved multi-ticket spec on an integration branch.

**Source:** [Pinned upstream](https://github.com/mattpocock/skills/blob/49dd158d1076134a641b33efb035946536778336/skills/engineering/implement-spec/SKILL.md).

## M09: improve-codebase-architecture

**Compatibility:** Creates a temp HTML report using remote Tailwind/Mermaid; offer offline output and single-agent execution and keep refactors separately authorized.

**Example request:** Survey this subsystem and show the best simplification candidates.

**Source:** [Pinned upstream](https://github.com/mattpocock/skills/blob/49dd158d1076134a641b33efb035946536778336/skills/engineering/improve-codebase-architecture/SKILL.md).

## M10: pr

**Compatibility:** The full template can be heavy for small changes; scale it to change size and retain Dex Horthy/Humanlayer attribution.

**Example request:** Draft a concise PR body for this completed change; do not publish.

**Source:** [Pinned upstream](https://github.com/mattpocock/skills/blob/49dd158d1076134a641b33efb035946536778336/skills/engineering/pr/SKILL.md).

## M11: prototype

**Overlap:** Distinct from production implementation.

**Compatibility:** Upstream commits prototypes to a branch and links tracker issues; make capture fit the project. Omitted hardening applies only to isolated prototypes.

**Example request:** Build a local demo to compare these cancellation states.

**Source:** [Pinned upstream](https://github.com/mattpocock/skills/blob/49dd158d1076134a641b33efb035946536778336/skills/engineering/prototype/SKILL.md).

## M12: research

**Overlap:** Overlaps toolkit-maintain only for skill sourcing; otherwise broader research.

**Compatibility:** Use the current agent when delegation is unavailable or unauthorized; no automatic extra agents.

**Example request:** Research this API contract from official sources and write a short cited note.

**Source:** [Pinned upstream](https://github.com/mattpocock/skills/blob/49dd158d1076134a641b33efb035946536778336/skills/engineering/research/SKILL.md).

## M13: retro

**Overlap:** Useful feedback into toolkit maintenance, with project changes kept separate.

**Compatibility:** Strong preference for deterministic checks can expand scope; recommendations do not authorize edits to global instructions or project tooling.

**Example request:** Review this session and propose the top environment improvements.

**Source:** [Pinned upstream](https://github.com/mattpocock/skills/blob/49dd158d1076134a641b33efb035946536778336/skills/engineering/retro/SKILL.md).

## M14: setup-matt-pocock-skills

**Overlap:** Adds project context; not a replacement for portable personal activation.

**Compatibility:** Configure the project after installation; preserve existing guidance. If triage is installed, upstream setup also creates missing labels in GitHub/GitLab. Local Markdown avoids account dependencies.

**Example request:** Prepare local-Markdown tracker configuration for the selected skills.

**Source:** [Pinned upstream](https://github.com/mattpocock/skills/blob/49dd158d1076134a641b33efb035946536778336/skills/engineering/setup-matt-pocock-skills/SKILL.md).

## M15: tdd

**Overlap:** Adds a specific testing method beyond proportional checks.

**Compatibility:** Requires user confirmation of test seams before any test and moves refactoring into review; preserve known authorization and project test conventions.

**Example request:** Implement this behavior test-first at the existing public interface.

**Source:** [Pinned upstream](https://github.com/mattpocock/skills/blob/49dd158d1076134a641b33efb035946536778336/skills/engineering/tdd/SKILL.md).

## M16: to-spec

**Overlap:** Planning output, not implementation.

**Compatibility:** Publishes to a tracker and asks about test seams; its extensive user-story template may exceed a small feature's needs.

**Example request:** Turn our agreed requirements into a local spec.

**Source:** [Pinned upstream](https://github.com/mattpocock/skills/blob/49dd158d1076134a641b33efb035946536778336/skills/engineering/to-spec/SKILL.md).

## M17: to-tickets

**Overlap:** Adds task breakdown beyond a short plan.

**Compatibility:** Requires approval of breakdown before publication; avoid mandatory prefactoring unrelated to the approved scope.

**Example request:** Split this spec into local tickets with real dependencies.

**Source:** [Pinned upstream](https://github.com/mattpocock/skills/blob/49dd158d1076134a641b33efb035946536778336/skills/engineering/to-tickets/SKILL.md).

## M18: triage

**Overlap:** Overlaps bug diagnosis only at report verification.

**Compatibility:** Can post comments, change labels, and close issues; meaningful external writes need authorization. More useful for a shared issue queue than a tiny solo toolkit.

**Example request:** Review incoming issues and propose triage outcomes.

**Source:** [Pinned upstream](https://github.com/mattpocock/skills/blob/49dd158d1076134a641b33efb035946536778336/skills/engineering/triage/SKILL.md).

## M19: wayfinder

**Overlap:** Heavy planning alternative; not a short task plan.

**Compatibility:** Advanced decision workflow with tracker writes, ticket assignment/closure, and research branch pushes. Keep separate from ordinary feature implementation and select execution scope explicitly.

**Example request:** Map the unresolved decisions for this multi-session product effort.

**Source:** [Pinned upstream](https://github.com/mattpocock/skills/blob/49dd158d1076134a641b33efb035946536778336/skills/engineering/wayfinder/SKILL.md).

## M20: wizard

**Overlap:** A tool-dependent workflow, not instruction-only execution.

**Compatibility:** Generated scripts read/write .env and can change remote secrets; Windows needs Bash or a port. Inspect each generated procedure before execution.

**Example request:** Prepare a guided local setup script for the manual account steps.

**Source:** [Pinned upstream](https://github.com/mattpocock/skills/blob/49dd158d1076134a641b33efb035946536778336/skills/engineering/wizard/SKILL.md).

## M21: grill-me

**Overlap:** Overlaps grill-with-docs; choose the stateless variant when no documentation is needed.

**Compatibility:** Exhaustive interviewing conflicts with routine minimal questions if made always-on; keep it explicitly invoked.

**Example request:** Interview me about this plan before implementation.

**Source:** [Pinned upstream](https://github.com/mattpocock/skills/blob/49dd158d1076134a641b33efb035946536778336/skills/productivity/grill-me/SKILL.md).

## M22: grilling

**Overlap:** Shared dependency of interview-based Matt skills.

**Compatibility:** Waits until all branches are settled and user confirms understanding; adapt intensity and use direct fact-finding when delegation is unavailable.

**Example request:** Stress-test this architecture's unresolved decisions.

**Source:** [Pinned upstream](https://github.com/mattpocock/skills/blob/49dd158d1076134a641b33efb035946536778336/skills/productivity/grilling/SKILL.md).

## M23: handoff

**Overlap:** Adds continuity without storing project context in the toolkit.

**Compatibility:** Keep project-specific handoffs outside .agents and make durable artifact paths clear. Redact private material.

**Example request:** Write a handoff for continuing this feature in a new session.

**Source:** [Pinned upstream](https://github.com/mattpocock/skills/blob/49dd158d1076134a641b33efb035946536778336/skills/productivity/handoff/SKILL.md).

## M24: teach

**Overlap:** Separate learning workflow, not development defaults.

**Compatibility:** Creates several workspace files and shared assets; use a separate teaching project rather than the canonical toolkit folder.

**Example request:** Teach me this concept over short practical sessions.

**Source:** [Pinned upstream](https://github.com/mattpocock/skills/blob/49dd158d1076134a641b33efb035946536778336/skills/productivity/teach/SKILL.md).

## M25: to-questionnaire

**Overlap:** Complements clarification; does not contact the recipient.

**Compatibility:** Interviews you about recipient and goals, then writes a document; sending it is a separate action.

**Example request:** Draft a questionnaire for the maintainer about these API limits.

**Source:** [Pinned upstream](https://github.com/mattpocock/skills/blob/49dd158d1076134a641b33efb035946536778336/skills/productivity/to-questionnaire/SKILL.md).

## M26: wait-what

**Overlap:** Mostly repeats the existing plain-language preference.

**Compatibility:** Very small benefit as a separate skill; can remain a normal prompt.

**Example request:** Re-explain the last point with the missing context.

**Source:** [Pinned upstream](https://github.com/mattpocock/skills/blob/49dd158d1076134a641b33efb035946536778336/skills/productivity/wait-what/SKILL.md).

## M27: writing-for-agents

**Overlap:** Overlaps toolkit-maintain and built-in skill-creator, but adds an editorial lens.

**Compatibility:** Its invocation discussion mixes host-specific mechanics; keep current Codex metadata and check observed behavior rather than assuming zero context cost.

**Example request:** Review this skill's trigger and remove unnecessary instruction overhead.

**Source:** [Pinned upstream](https://github.com/mattpocock/skills/blob/49dd158d1076134a641b33efb035946536778336/skills/productivity/writing-for-agents/SKILL.md).

## M28: git-guardrails-claude-code

**Overlap:** Host integration, not a Codex instruction-only skill.

**Compatibility:** Does not protect Codex just by being copied. Pattern matching is not a complete security boundary; use only for its supported host after script review.

**Example request:** Configure project-only Git guardrails for Claude Code.

**Source:** [Pinned upstream](https://github.com/mattpocock/skills/blob/49dd158d1076134a641b33efb035946536778336/skills/misc/git-guardrails-claude-code/SKILL.md).

## M29: migrate-to-shoehorn

**Overlap:** Specialized migration rather than a general testing skill.

**Compatibility:** Adds a dependency; test-only usage. Skip when the project does not need the library.

**Example request:** Migrate these selected test fixtures to shoehorn.

**Source:** [Pinned upstream](https://github.com/mattpocock/skills/blob/49dd158d1076134a641b33efb035946536778336/skills/misc/migrate-to-shoehorn/SKILL.md).

## M30: scaffold-exercises

**Overlap:** Specialized course-authoring environment.

**Compatibility:** Requires the author's linter/conventions and commits changes; needs a generic adaptation for other course projects.

**Example request:** Scaffold this section in an ai-hero-cli course project.

**Source:** [Pinned upstream](https://github.com/mattpocock/skills/blob/49dd158d1076134a641b33efb035946536778336/skills/misc/scaffold-exercises/SKILL.md).

## M31: setup-pre-commit

**Overlap:** Integration for a project, not portable preference activation.

**Compatibility:** Installs dependencies, writes config/hooks, formats staged files, and commits; preserve existing tooling and separate commit authorization.

**Example request:** Prepare pre-commit checks matching this project's existing tooling.

**Source:** [Pinned upstream](https://github.com/mattpocock/skills/blob/49dd158d1076134a641b33efb035946536778336/skills/misc/setup-pre-commit/SKILL.md).

## M32: chief-of-staff

**Overlap:** Much broader than selective delegation or focused implementation.

**Compatibility:** Requires all work in subagents and proactively improves the environment on every message; conflicts with the small, focused toolkit defaults.

**Example request:** Coordinate this explicitly scoped long-running goal.

**Source:** [Pinned upstream](https://github.com/mattpocock/skills/blob/49dd158d1076134a641b33efb035946536778336/skills/in-progress/chief-of-staff/SKILL.md).

## M33: claude-handoff

**Overlap:** Duplicates handoff plus a Claude-specific launcher.

**Compatibility:** Experimental and host-specific; the plain handoff skill is more portable.

**Example request:** Continue this task in a named Claude background agent.

**Source:** [Pinned upstream](https://github.com/mattpocock/skills/blob/49dd158d1076134a641b33efb035946536778336/skills/in-progress/claude-handoff/SKILL.md).

## M34: loop-me

**Overlap:** Potentially useful later for toolkit growth.

**Compatibility:** Captures personal context and can create/edit/delete specs; keep it outside portable files and keep interview scope bounded.

**Example request:** Help me specify a recurring documentation workflow.

**Source:** [Pinned upstream](https://github.com/mattpocock/skills/blob/49dd158d1076134a641b33efb035946536778336/skills/in-progress/loop-me/SKILL.md).

## M35: setup-ts-deep-modules

**Overlap:** Tool-enforced architecture, not generic module advice.

**Compatibility:** Installs tooling, adds scripts/example package, writes instruction pointers, and enforces a strong folder convention.

**Example request:** Set up agreed TypeScript package-boundary checks.

**Source:** [Pinned upstream](https://github.com/mattpocock/skills/blob/49dd158d1076134a641b33efb035946536778336/skills/in-progress/setup-ts-deep-modules/SKILL.md).

## M36: writing-beats

**Overlap:** Overlaps writing-shape; choose one article-shaping workflow.

**Compatibility:** Slow interactive writing workflow, not technical implementation; preserves user edits but needs frequent decisions.

**Example request:** Shape these notes into an article one beat at a time.

**Source:** [Pinned upstream](https://github.com/mattpocock/skills/blob/49dd158d1076134a641b33efb035946536778336/skills/in-progress/writing-beats/SKILL.md).

## M37: writing-fragments

**Overlap:** Feeds writing-beats or writing-shape rather than replacing either.

**Compatibility:** Appends material as it emerges; personal notes must remain outside the portable toolkit.

**Example request:** Explore these ideas and collect useful article fragments.

**Source:** [Pinned upstream](https://github.com/mattpocock/skills/blob/49dd158d1076134a641b33efb035946536778336/skills/in-progress/writing-fragments/SKILL.md).

## M38: writing-shape

**Overlap:** Alternative to writing-beats; installing both may be unnecessary.

**Compatibility:** Requires frequent choices and format discussion; not a concise automatic writing workflow.

**Example request:** Shape this raw material into a separate article.

**Source:** [Pinned upstream](https://github.com/mattpocock/skills/blob/49dd158d1076134a641b33efb035946536778336/skills/in-progress/writing-shape/SKILL.md).
