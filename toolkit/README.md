# Toolkit maintenance

Source-repository files for maintaining `.agents/`. Never copied into projects;
agents using the toolkit never need them.

| Path | Purpose |
| --- | --- |
| `CHANGELOG.md` | Meaningful toolkit changes |
| `BACKLOG.md` | Parked ideas and decisions not taken |
| `VALIDATION.md` | Historical record of observed checks |
| `IMPORTS.json` | Imported skills: source revisions, licenses, upstream and installed hashes |
| `PREFERENCES.md` | Personal preferences for toolkit work |
| `templates/workflow.md` | Structure for new workflows |
| `templates/skill.md` | Starter for a new personal skill |
| `scripts/validate.py` | Read-only static checks of `.agents/` (metadata, links, integrity, menu) |
| `scripts/activate.py` | Append the activation block from `.agents/README.md` to a project's `AGENTS.md` |

```sh
python toolkit/scripts/validate.py                                   # this repo's .agents
python toolkit/scripts/validate.py --project-root .                  # also check AGENTS.md activation
python toolkit/scripts/validate.py --agents /proj/.agents --project-root /proj
python toolkit/scripts/activate.py --project-root /proj              # after copying .agents into /proj
```

When an imported skill file is edited deliberately, refresh its `installed_sha256`
in `IMPORTS.json` after review and keep `upstream_sha256`. Workflow and skill
maintenance uses the `toolkit-maintain` skill in `.agents/skills/`.

## Authoring conventions

- Use one H1 per file, sentence-case section headings, and relative Markdown
  links for bundled files. Save authored text as UTF-8 with LF endings.

### Workflows

- Use `.agents/workflows/<name>.md` with a lowercase kebab-case name. Follow the
  [workflow template](templates/workflow.md) and add one row to the
  [workflow menu](../.agents/workflows/INDEX.md).
- Keep the workflow focused on the decisions it owns. Give each input, output
  and gate a clear purpose. Link shared rules at the step that needs them.
  Put a long output schema or a mode-specific example in
  `.agents/workflows/references/` when it makes the main path easier to scan.

### Skills

- Put new personal skills in `.agents/skills/patompong/<name>/`. The existing
  flat `toolkit-maintain` path remains a supported selector. Keep imported skills
  grouped by author and preserve their internal layout, license, and provenance.
- Start with the [skill template](templates/skill.md). Match the YAML `name`
  to the lowercase kebab-case directory name. Write a single-line description
  with a specific trigger. Keep `agents/openai.yaml` for Codex metadata with
  `policy.allow_implicit_invocation: false` for this toolkit.
- Use `references/` for material needed only on some paths, `scripts/` for
  executable helpers, and `assets/` for templates or output resources. Create
  each directory when its first file is needed and link it from the relevant
  step.
- Add one row to the [skill catalog](../.agents/CATALOG.md). Put longer examples
  and comparisons in the author's `SELECTION.md` when they help users choose.
  Keep catalog IDs stable and put execution instructions in `SKILL.md` or its
  linked resources.
