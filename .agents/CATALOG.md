# Portable skill catalog

Use this index to browse installed skills or resolve a catalog ID. Skill names
link to the installed instructions. Collection notes cover examples and overlap.
For composed workflows, open the [workflow menu](workflows/INDEX.md).

All entries are explicit-only. An `enabled` entry has an active `SKILL.md`
file. Host and tool requirements are described in [compatibility](COMPATIBILITY.md).

## Personal skills

| Name | Purpose | Use when | Requirements | Origin / notes | Status |
| --- | --- | --- | --- | --- | --- |
| [toolkit-maintain](skills/toolkit-maintain/SKILL.md) | Maintain skills and compose editable workflows | Assigned toolkit/catalog/workflow maintenance | File access; Python for checks; network for imports | Original personal toolkit | enabled |

## Matt Pocock collection

[Selection notes](skills/mattpocock/SELECTION.md) cover examples, overlap, and prerequisites.

[Pinned provenance and license](skills/mattpocock/PROVENANCE.md);
[host/runtime compatibility](COMPATIBILITY.md); file inventory in `toolkit/IMPORTS.json` (source repository).
All bundled resources are installed; runtime prerequisites remain per target
project and host. Overlapping skills are retained because the user chose the
whole collection; explicit selection resolves which one is used.

### Matt Pocock / Engineering (20)

| Name | Purpose | Use when | Requirements | Origin / notes | Status |
| --- | --- | --- | --- | --- | --- |
| [ask-matt](skills/mattpocock/ask-matt/SKILL.md) | Understand which Matt workflow to use. | You want a guide through the installed collection. | Many other Matt skills are mentioned; no task execution itself | [M01](skills/mattpocock/SELECTION.md#m01-ask-matt); MIT; pinned import | enabled |
| [code-review](skills/mattpocock/code-review/SKILL.md) | Review a fixed Git diff separately against standards and a spec. | Review a branch or changes since a named commit. | Git, two authorized subagents, spec/standards sources; configured issue tracker for tracker specs | [M02](skills/mattpocock/SELECTION.md#m02-code-review); MIT; pinned import | enabled |
| [codebase-design](skills/mattpocock/codebase-design/SKILL.md) | Design a module with useful behavior behind a small interface. | Interface design, testability, or simplifying module structure. | Bundled DEEPENING and DESIGN-IT-TWICE references; subagents only for alternative-design mode | [M03](skills/mattpocock/SELECTION.md#m03-codebase-design); MIT; pinned import | enabled |
| [diagnosing-bugs](skills/mattpocock/diagnosing-bugs/SKILL.md) | Build a precise failing feedback loop, minimize a defect, test hypotheses, and verify a fix. | A hard bug, flaky failure, or performance regression. | Project test/runtime tools; optional Bash human-reproduction template | [M04](skills/mattpocock/SELECTION.md#m04-diagnosing-bugs); MIT; pinned import | enabled |
| [domain-modeling](skills/mattpocock/domain-modeling/SKILL.md) | Clarify project terminology and record significant design choices. | Resolve overloaded domain terms or maintain a glossary and ADRs. | Bundled glossary/ADR formats and project-owned documentation | [M05](skills/mattpocock/SELECTION.md#m05-domain-modeling); MIT; pinned import | enabled |
| [grill-with-docs](skills/mattpocock/grill-with-docs/SKILL.md) | Interview about a design and capture domain terms and decisions. | A substantial design needs deliberate clarification and written context. | grilling and domain-modeling; project documentation layout | [M06](skills/mattpocock/SELECTION.md#m06-grill-with-docs); MIT; pinned import | enabled |
| [implement](skills/mattpocock/implement/SKILL.md) | Build a spec or ticket with test-first work and a closing review. | Implementation of an already agreed scope. | tdd and code-review, Git, project type/test commands; review tracker configuration | [M08](skills/mattpocock/SELECTION.md#m08-implement); MIT; pinned import | enabled |
| [implement-spec](skills/mattpocock/implement-spec/SKILL.md) | Implement a spec's dependency graph across parallel worktrees and an integration branch. | A large ticketed spec should be built by multiple agents. | tdd, code-review; tracker setup, Git/worktrees, several authorized subagents and project checks | [M07](skills/mattpocock/SELECTION.md#m07-implement-spec); MIT; pinned import | enabled |
| [improve-codebase-architecture](skills/mattpocock/improve-codebase-architecture/SKILL.md) | Find architectural friction and present candidates in a visual report. | You explicitly want to assess module structure. | codebase-design, grilling, domain-modeling; authorized subagent, browser, CDN access for the report | [M09](skills/mattpocock/SELECTION.md#m09-improve-codebase-architecture); MIT; pinned import | enabled |
| [pr](skills/mattpocock/pr/SKILL.md) | Write a clear PR description with a compact visual, before/after evidence, and impact. | Drafting or improving a pull-request body. | File/text access; Git/PR service only if publishing is separately requested; retain CREDITS.md | [M10](skills/mattpocock/SELECTION.md#m10-pr); MIT; pinned import | enabled |
| [prototype](skills/mattpocock/prototype/SKILL.md) | Build a disposable logic demo or contrasting UI variants to settle a design question. | A design decision needs something runnable or visual. | Bundled LOGIC/UI references; browser/project runner; upstream capture convention uses Git and an issue | [M11](skills/mattpocock/SELECTION.md#m11-prototype); MIT; pinned import | enabled |
| [research](skills/mattpocock/research/SKILL.md) | Investigate a question using primary sources and save cited findings. | Documentation/API facts or comparative research are needed. | Source/network access, file output, upstream requires a background subagent | [M12](skills/mattpocock/SELECTION.md#m12-research); MIT; pinned import | enabled |
| [retro](skills/mattpocock/retro/SKILL.md) | Look back at an agent session and suggest improvements to its environment. | A session retrospective is explicitly requested. | writing-for-agents; access to the current session or selected logs and project checks | [M13](skills/mattpocock/SELECTION.md#m13-retro); MIT; pinned import | enabled |
| [setup-matt-pocock-skills](skills/mattpocock/setup-matt-pocock-skills/SKILL.md) | Set project tracker, triage labels, and domain-document routing. | You select tracker-dependent Matt engineering workflows. | Bundled GitHub/GitLab/local templates; Git optional; gh/glab and account authorization only for remote tracker work | [M14](skills/mattpocock/SELECTION.md#m14-setup-matt-pocock-skills); MIT; pinned import | enabled |
| [tdd](skills/mattpocock/tdd/SKILL.md) | Build behavior in small red-then-green test/implementation slices. | You explicitly want test-first development. | Project test runner; bundled tests/mocking references; codebase-design if the interface needs design | [M15](skills/mattpocock/SELECTION.md#m15-tdd); MIT; pinned import | enabled |
| [to-spec](skills/mattpocock/to-spec/SKILL.md) | Synthesize an existing conversation into a feature spec. | Requirements have already been discussed and need a durable spec. | Configured tracker via setup; project context; gh/glab only for remote publishing | [M16](skills/mattpocock/SELECTION.md#m16-to-spec); MIT; pinned import | enabled |
| [to-tickets](skills/mattpocock/to-tickets/SKILL.md) | Split a plan into complete verifiable slices and record blocking relationships. | A larger plan needs manageable implementation tickets. | Configured local or remote tracker; local mode needs no service account | [M17](skills/mattpocock/SELECTION.md#m17-to-tickets); MIT; pinned import | enabled |
| [triage](skills/mattpocock/triage/SKILL.md) | Classify incoming issues, verify reports, and prepare agent-ready briefs. | You maintain an incoming bug/feature queue. | Tracker/labels setup; grilling and domain-modeling for interviews; gh/glab for remote queues | [M18](skills/mattpocock/SELECTION.md#m18-triage); MIT; pinned import | enabled |
| [wayfinder](skills/mattpocock/wayfinder/SKILL.md) | Maintain a map of decisions for a project too large to clarify in one session. | A large effort still has important unresolved decisions. | Tracker setup, grilling, domain-modeling; research/prototype for their ticket types; authorized subagents in research flow | [M19](skills/mattpocock/SELECTION.md#m19-wayfinder); MIT; pinned import | enabled |
| [wizard](skills/mattpocock/wizard/SKILL.md) | Generate an interactive Bash guide for setup steps a human must perform. | A repeatable manual setup/cutover needs a guided procedure. | Bash, bundled template, browser opener; gh and credentials for optional GitHub secret writes; shellcheck optional | [M20](skills/mattpocock/SELECTION.md#m20-wizard); MIT; pinned import | enabled |

### Matt Pocock / Productivity (7)

| Name | Purpose | Use when | Requirements | Origin / notes | Status |
| --- | --- | --- | --- | --- | --- |
| [grill-me](skills/mattpocock/grill-me/SKILL.md) | Run a deliberate interview to clarify a plan without saving domain docs. | You specifically request a thorough design interview. | grilling; tool calls must map to the host's skill mechanism | [M21](skills/mattpocock/SELECTION.md#m21-grill-me); MIT; pinned import | enabled |
| [grilling](skills/mattpocock/grilling/SKILL.md) | Work through dependent design questions in rounds. | The user asks for a deep stress-test or another selected interview skill calls it. | Authorized subagents for upstream fact-finding; no service account inherently needed | [M22](skills/mattpocock/SELECTION.md#m22-grilling); MIT; pinned import | enabled |
| [handoff](skills/mattpocock/handoff/SKILL.md) | Write portable context so another agent/session can continue. | Changing session, agent, directory, or handing work to someone else. | File access and OS temp location; references to existing artifacts | [M23](skills/mattpocock/SELECTION.md#m23-handoff); MIT; pinned import | enabled |
| [teach](skills/mattpocock/teach/SKILL.md) | Create a stateful learning workspace with lessons, references, and learning records. | Learning a concept over several sessions. | Project-owned teaching directory, source access, HTML/browser support; bundled formats | [M24](skills/mattpocock/SELECTION.md#m24-teach); MIT; pinned import | enabled |
| [to-questionnaire](skills/mattpocock/to-questionnaire/SKILL.md) | Write a focused questionnaire for a person with missing knowledge. | You need information from a stakeholder before making a decision. | Markdown/file access and recipient/decision context; no sending integration needed | [M25](skills/mattpocock/SELECTION.md#m25-to-questionnaire); MIT; pinned import | enabled |
| [wait-what](skills/mattpocock/wait-what/SKILL.md) | Re-explain a message with missing context and plain terminology. | An explanation did not make sense to you. | Conversation context; project glossary optional | [M26](skills/mattpocock/SELECTION.md#m26-wait-what); MIT; pinned import | enabled |
| [writing-for-agents](skills/mattpocock/writing-for-agents/SKILL.md) | Improve skills, instruction files, and pointed-to docs using focused triggers and progressive disclosure. | Writing or revising agent-facing instructions. | Bundled SKILL-MECHANICS reference; no external tool inherently required | [M27](skills/mattpocock/SELECTION.md#m27-writing-for-agents); MIT; pinned import | enabled |

### Matt Pocock / Specialized tools (4)

| Name | Purpose | Use when | Requirements | Origin / notes | Status |
| --- | --- | --- | --- | --- | --- |
| [git-guardrails-claude-code](skills/mattpocock/git-guardrails-claude-code/SKILL.md) | Install a Claude Code hook that blocks matching dangerous Git commands. | You explicitly want Git safety hooks in Claude Code. | Claude Code hook support, Bash, jq, grep; project/global settings scope | [M28](skills/mattpocock/SELECTION.md#m28-git-guardrails-claude-code); MIT; pinned import | enabled |
| [migrate-to-shoehorn](skills/mattpocock/migrate-to-shoehorn/SKILL.md) | Replace TypeScript test assertions with partial/invalid-data helpers. | You use as-casts in TypeScript tests and want this specific library. | TypeScript, npm/package manager, @total-typescript/shoehorn, type checking | [M29](skills/mattpocock/SELECTION.md#m29-migrate-to-shoehorn); MIT; pinned import | enabled |
| [scaffold-exercises](skills/mattpocock/scaffold-exercises/SKILL.md) | Generate course exercise folders and starter READMEs. | Building lessons in the author's exercise layout. | pnpm, ai-hero-cli internal lint, TypeScript examples, Git commits | [M30](skills/mattpocock/SELECTION.md#m30-scaffold-exercises); MIT; pinned import | enabled |
| [setup-pre-commit](skills/mattpocock/setup-pre-commit/SKILL.md) | Configure Husky, lint-staged, formatting, and project checks before commits. | You explicitly want a JavaScript/TypeScript pre-commit setup. | Git, Node/package manager, husky, lint-staged, prettier; project test/type scripts | [M31](skills/mattpocock/SELECTION.md#m31-setup-pre-commit); MIT; pinned import | enabled |

### Matt Pocock / Experimental: upstream in-progress (7)

| Name | Purpose | Use when | Requirements | Origin / notes | Status |
| --- | --- | --- | --- | --- | --- |
| [chief-of-staff](skills/mattpocock/chief-of-staff/SKILL.md) | Coordinate a long-running goal through subagents and environment improvements. | You want a dedicated orchestration session. | Authorized subagents; optional scheduling/data sources supported by the host | [M32](skills/mattpocock/SELECTION.md#m32-chief-of-staff); MIT; pinned import; experimental | enabled |
| [claude-handoff](skills/mattpocock/claude-handoff/SKILL.md) | Launch a fresh Claude background agent with a handoff summary. | You want a Claude-to-Claude background continuation. | Claude CLI supporting --bg; shell invocation and background-agent authorization | [M33](skills/mattpocock/SELECTION.md#m33-claude-handoff); MIT; pinned import; experimental | enabled |
| [loop-me](skills/mattpocock/loop-me/SKILL.md) | Discover recurring personal workflows and write implementable specs. | You want to design repeatable workflows over several sessions. | grilling discipline; project-owned NOTES.md and workflows files | [M34](skills/mattpocock/SELECTION.md#m34-loop-me); MIT; pinned import; experimental | enabled |
| [setup-ts-deep-modules](skills/mattpocock/setup-ts-deep-modules/SKILL.md) | Enforce TypeScript package entry-point boundaries with dependency-cruiser. | You choose this package structure and want automated import checks. | TypeScript, Node/package manager, dependency-cruiser, codebase-design; bundled config | [M35](skills/mattpocock/SELECTION.md#m35-setup-ts-deep-modules); MIT; pinned import; experimental | enabled |
| [writing-beats](skills/mattpocock/writing-beats/SKILL.md) | Build an article as a sequence of selected narrative beats. | You want to shape existing raw material collaboratively. | Input/output Markdown files and repeated user choices | [M36](skills/mattpocock/SELECTION.md#m36-writing-beats); MIT; pinned import; experimental | enabled |
| [writing-fragments](skills/mattpocock/writing-fragments/SKILL.md) | Collect unstructured writing ideas during an interview. | You want to explore material before choosing an article structure. | Project-owned Markdown output and interview context | [M37](skills/mattpocock/SELECTION.md#m37-writing-fragments); MIT; pinned import; experimental | enabled |
| [writing-shape](skills/mattpocock/writing-shape/SKILL.md) | Turn fixed raw material into an article one agreed block at a time. | You want paragraph-level editorial collaboration. | Read-only raw source and a separate Markdown article file | [M38](skills/mattpocock/SELECTION.md#m38-writing-shape); MIT; pinned import; experimental | enabled |

## Choosing combinations

- Interview: grill-me follows grilling; grill-with-docs also follows domain-modeling.
- Build: implement follows tdd and code-review; implement-spec adds parallel task orchestration.
- Architecture: codebase-design provides design principles; improve-codebase-architecture surveys candidates.
- Continuity: handoff writes portable session context; teach maintains a separate learning workspace.
- Planning: target-project setup chooses local tasks or a tracker; to-spec and to-tickets write the artifacts.

Use workflow <name> to select a composition, or name one author/skill directly.
For example: "Use lone-skill mattpocock/handoff" or
"Use toolkit-maintain to create a workflow combining mattpocock/prototype and mattpocock/code-review."

## Ponytail collection (6)

[Selection notes](skills/ponytail/SELECTION.md) cover examples, overlap, and prerequisites.

[Pinned provenance and license](skills/ponytail/PROVENANCE.md); [compatibility](COMPATIBILITY.md).
All six are installed as explicit-only instruction skills. Select them independently
or compose them in a workflow later; no automatic startup hooks are installed.

| Name | Purpose | Use when | Requirements | Origin / notes | Status |
| --- | --- | --- | --- | --- | --- |
| [ponytail](skills/ponytail/ponytail/SKILL.md) | Build the smallest complete solution using existing code and platform features | Explicitly selected implementation modifier; lite/full/ultra | Relevant code, callers and project checks | P01; Dietrich Gebert; MIT; pinned 5.1.0 | enabled |
| [ponytail-review](skills/ponytail/ponytail-review/SKILL.md) | Review changes for concrete defects, safety, load, tests, speed and complexity | Assigned diff, staged, branch, PR or file review; report only | File/diff access; Git or PR access when applicable | P02; Dietrich Gebert; MIT; pinned 5.1.0 | enabled |
| [ponytail-audit](skills/ponytail/ponytail-audit/SKILL.md) | Map a repository or subsystem and rank quality and maintenance findings | Explicitly scoped repository/folder audit; report only | Repository access; expected load; runtime checks only when run | P03; Dietrich Gebert; MIT; pinned 5.1.0 | enabled |
| [ponytail-debt](skills/ponytail/ponytail-debt/SKILL.md) | Collect deliberate shortcut markers and their upgrade triggers | Assigned shortcut-debt ledger; writes only if requested | rg or equivalent; optional Git blame; marker convention | P04; Dietrich Gebert; MIT; pinned 5.1.0 | enabled |
| [ponytail-gain](skills/ponytail/ponytail-gain/SKILL.md) | Explain published benchmark results without inventing project savings | User asks about Ponytail benchmark impact | Bundled benchmark report and README; no live measurement | P05; Dietrich Gebert; MIT; pinned 5.1.0 | enabled |
| [ponytail-help](skills/ponytail/ponytail-help/SKILL.md) | Explain portable skill selection, modes and paths | User requests a Ponytail usage reference | No plugin, hook or global config required | P06; Dietrich Gebert; MIT; pinned 5.1.0 | enabled |

## Samber collection (1)

[Selection notes](skills/samber/SELECTION.md) cover examples, overlap, and prerequisites.

[Pinned provenance and license](skills/samber/PROVENANCE.md); [compatibility](COMPATIBILITY.md).

| Name | Purpose | Use when | Requirements | Origin / notes | Status |
| --- | --- | --- | --- | --- | --- |
| [deep-research](skills/samber/deep-research/SKILL.md) | Multi-source research with parallel sub-agent tracks, confidence tracking and a cited report | A thorough sourced report is the deliverable (market, competitive, technical, academic, legal, trend and more) | Web search and fetch; sub-agents for parallel tracks; optional pandoc or md-to-pdf | [S01](skills/samber/SELECTION.md#s01-deep-research); Samuel Berthe / samber; MIT; pinned 1.3.0 | enabled |

## Superpowers collection / obra (15)

[Selection notes](skills/obra/SELECTION.md) cover examples, overlap, and prerequisites.

Version 7.0.0, pinned import. [Provenance and MIT license](skills/obra/PROVENANCE.md);
[compatibility and runtime requirements](skills/obra/COMPATIBILITY.md).
All entries are explicit-only. Upstream automatic startup is adapted to your
selected workflow; installation adds no workflow or implicit activation.

### Superpowers / Design and requirements

| Name | Purpose | Use when | Requirements | Origin / notes | Status |
| --- | --- | --- | --- | --- | --- |
| [brainstorming](skills/obra/brainstorming/SKILL.md) | Clarify intent, constraints, choices and scope before building | A substantial new idea needs a design conversation | File/source access; optional browser companion requires Node.js and Bash | Jesse Vincent / obra; MIT; 7.0.0 | enabled |
| [writing-plans](skills/obra/writing-plans/SKILL.md) | Turn an agreed specification into testable implementation tasks | A multi-step task needs exact files, interfaces, tests and commands | Agreed spec; project conventions; execution method chosen at handoff | Jesse Vincent / obra; MIT; 7.0.0 | enabled |

### Superpowers / Implementation

| Name | Purpose | Use when | Requirements | Origin / notes | Status |
| --- | --- | --- | --- | --- | --- |
| [executing-plans](skills/obra/executing-plans/SKILL.md) | Implement an agreed plan inline with a durable progress ledger | You choose the current agent as implementer instead of per-task subagents | Git; project test tools; Bash helpers or documented manual equivalents; final reviewer if supported | Jesse Vincent / obra; MIT; 7.0.0 | enabled |
| [subagent-driven-development](skills/obra/subagent-driven-development/SKILL.md) | Execute planned tasks with independent implementers and review gates | You explicitly select an agent-driven execution method for a scoped plan | Multi-agent tools; Git; project tests; Bash helpers or manual equivalents; more review contexts | Jesse Vincent / obra; MIT; 7.0.0 | enabled |
| [test-driven-development](skills/obra/test-driven-development/SKILL.md) | Write a failing behavior test before code, then pass and refactor | You select test-first feature or bug-fix implementation | Runnable project tests; writing-good-tests.md reference | Jesse Vincent / obra; MIT; 7.0.0 | enabled |

### Superpowers / Debugging and evidence

| Name | Purpose | Use when | Requirements | Origin / notes | Status |
| --- | --- | --- | --- | --- | --- |
| [systematic-debugging](skills/obra/systematic-debugging/SKILL.md) | Reproduce, trace, hypothesize and test the root cause before fixing | A bug, regression, build failure or unexpected behavior needs investigation | Relevant logs/runtime/tests; bundled tracing and waiting techniques | Jesse Vincent / obra; MIT; 7.0.0 | enabled |
| [verification-before-completion](skills/obra/verification-before-completion/SKILL.md) | Require fresh relevant evidence before reporting success | A selected task is about to be called complete, fixed or passing | The commands that actually prove the specific claim | Jesse Vincent / obra; MIT; 7.0.0 | enabled |
| [diagnosing-superpowers](skills/obra/diagnosing-superpowers/SKILL.md) | Investigate a failed agent session from transcripts with cited evidence | You ask why Superpowers repeated work, ignored a plan or used excessive time | Authorized local transcripts; analyst agents; optional issue tools and separately requested scrubbed export | Jesse Vincent / obra; MIT; 7.0.0 | enabled |

### Superpowers / Review and delivery

| Name | Purpose | Use when | Requirements | Origin / notes | Status |
| --- | --- | --- | --- | --- | --- |
| [requesting-code-review](skills/obra/requesting-code-review/SKILL.md) | Request an independent review against requirements and an exact diff range | You select a review gate for a feature, task or pre-merge check | Git diff range; code-reviewer.md; a supported authorized reviewer agent | Jesse Vincent / obra; MIT; 7.0.0 | enabled |
| [receiving-code-review](skills/obra/receiving-code-review/SKILL.md) | Verify review feedback before applying it or pushing back | You assign assessment or implementation of review comments | Feedback, code and relevant tests; posting replies only when authorized | Jesse Vincent / obra; MIT; 7.0.0 | enabled |
| [finishing-a-development-branch](skills/obra/finishing-a-development-branch/SKILL.md) | Verify a branch and prepare the chosen integration or handoff | Implementation is ready and you need to merge, open a PR or keep the branch | Git; passing project checks; forge access for a requested push/PR | Jesse Vincent / obra; MIT; 7.0.0 | enabled |

### Superpowers / Coordination and tooling

| Name | Purpose | Use when | Requirements | Origin / notes | Status |
| --- | --- | --- | --- | --- | --- |
| [using-git-worktrees](skills/obra/using-git-worktrees/SKILL.md) | Detect isolation and create or reuse an appropriate worktree | Feature work or a plan needs an isolated checkout | Git or native worktree tools; project setup and baseline tests | Jesse Vincent / obra; MIT; 7.0.0 | enabled |
| [dispatching-parallel-agents](skills/obra/dispatching-parallel-agents/SKILL.md) | Split independent problems into isolated agent assignments | You select parallel investigation or implementation of independent tasks | Multi-agent tools; disjoint write scopes; integration verification | Jesse Vincent / obra; MIT; 7.0.0 | enabled |
| [using-superpowers](skills/obra/using-superpowers/SKILL.md) | Navigate the selected Superpowers workflow and its needed dependencies | You explicitly ask how to use Superpowers or select its routing skill | Direct file access; only relevant platform reference loaded | Jesse Vincent / obra; MIT; 7.0.0 | enabled |
| [writing-skills](skills/obra/writing-skills/SKILL.md) | Create and improve reusable skill instructions using behavioral scenarios | You select creation or testing of a reusable skill | Bundled authoring references; behavioral tests require agent support; optional Node.js and Graphviz | Jesse Vincent / obra; MIT; 7.0.0 | enabled |

### Choosing among installed collections

Use one principal design/planning/review method per task rather than stacking
equivalent methods. Superpowers is strongest when you want an explicit design →
plan → test-first execution → review → delivery process with progress ledgers.
Matt's collection offers domain/specification and architecture workflows;
Ponytail adds simplification, readable quality reports and shortcut tracking.
No combined workflow is created here; choose its exact skills when you build one.
