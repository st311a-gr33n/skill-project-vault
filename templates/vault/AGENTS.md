---
type: Note
---

# AGENTS.md — {{VAULT_NAME}}

This is a [Tolaria](https://github.com/refactoringhq/tolaria) / Obsidian vault that
serves as the persistent memory for the **{{PROJECT_TITLE}}** project
(`{{PROJECT_NAME}}`). The vault lives inside the project repository so agents can
read and write it alongside the code.

{{PROJECT_DESCRIPTION}}

Keep this file focused on vault conventions and the agent memory workflow. For
general Tolaria behavior, use the bundled Tolaria agent docs provided by the app
session context.

## Where the code lives

The project source is at the repository root (`{{PROJECT_PATH}}`); this vault is
the `{{VAULT_NAME}}/` subdirectory inside it.

## What this vault tracks

Architecture, components, decisions (ADRs), source files, progress, references,
types, views, and a prioritized gap register.

## Core conventions

- Notes are Markdown files.
- Use the first H1 as the note title. Tolaria uses this title in the note list,
  wikilinks, search, and other display surfaces.
- Store the note type in the `type:` frontmatter field. Folders are a human
  convenience only — **never infer type or meaning from the folder**.
- Use wikilinks in body text and frontmatter fields to connect notes. Link to a
  note's **filename**, never its H1 title (see "Filenames, wikilinks, and tags").
- Tolaria reads notes recursively from all folders and stores new notes in the
  vault root by default.
- Saved views live in `views/*.yml`.
- Files in `attachments/` are assets, not notes.
- Frontmatter properties that start with `_` are Tolaria-managed state. Leave
  them alone unless the user explicitly asks for them to change.

## Note types

| Type | Folder | Purpose |
|---|---|---|
| `Project` | root | Project-level metadata and index notes |
| `Phase` | `phases/` | Stage with objectives, dependencies, deliverables, and completion criteria |
| `Milestone` | `milestones/` | Measurable achievement used for progress calculation |
| `Daily Note` | `daily-notes/` | Dated work log and task records |
| `Architecture` | `architecture/` | System-level design and data flow |
| `Component` | `components/` | One module or package |
| `Decision` | `decisions/` | ADR-style immutable decision record |
| `Source File` | `files/` | Lightweight index of one source file |
| `Progress` | `progress/` | State, phases, changelog, worklog, sessions |
| `Reference` | `references/` | Papers, tools, links |
| `Gap` | `gaps/` | Known gap, bug, or future work |

Type documents (notes with `type: Type`) live in `types/`.

## Relationships

Any frontmatter property whose value contains wikilink syntax is treated as a
relationship. This vault uses:

- `related_to` — general association
- `depends_on` — component/module dependency
- `supersedes` / `superseded_by` — decision lineage
- `component` — a `Source File` points at its `Component`
- `belongs_to` — a note's parent architecture/project note

Use quoted wikilinks for scalar frontmatter values and YAML lists for
multi-value relationships.

## Identifier scheme

- Phases: `PH-001`, `PH-002`, …; milestones: `MS-001`, `MS-002`, …
  (stable, never reused; unique within the project). Tasks use stable
  project-scoped block IDs such as `^task-{{PROJECT_NAME}}-001`.
- `PROJECT.md` is canonical machine-readable metadata (`schema_version: "0.1"`);
  `Home.md` remains the human dashboard.

## Project planning schema

Use `phases/` and `milestones/` for individual notes. Phase status is
`planned`, `active`, `on_hold`, `completed`, or `cancelled`; milestone status
is `planned`, `in_progress`, `blocked`, `completed`, or `cancelled`.
Milestones have a project ID, phase ID, numeric non-negative weight, and
`required` flag. Required active milestone weights in a phase total 100.
Phase weights represent contribution to project progress. Progress is based
on completed required milestones, then weighted phase progress; tasks never
complete milestones automatically. If weights are missing or invalid, progress
is undefined. Cancelled milestones leave the denominator.

Daily task records live under `daily-notes/YYYY-MM-DD.md`, only inside `## Tasks`.
Use `- [ ]` for pending and `- [x]` for complete, with a stable block ID and
optional metadata (`scheduled_date`, `due_date`, `completed_date`, `priority`,
`phase_id`, `milestone_id`, `gap_id`, `assignee`). Checking a box records
`completed_date:: YYYY-MM-DD` in the same block — //DASH statistics and the
activity heatmap count completed tasks on that date, and the parser falls back
to the daily note's `date` when it is missing. Scheduled and due dates differ;
a past scheduled date never implies completion. Preserve Markdown when updating
tasks.

- Decisions: `ADR-0001`, `ADR-0002`, … (`id` property, immutable)
- Gaps: `GAP-001`, `GAP-002`, … (`id` property, never reused)
- Phase names: `Phase 0` … `Phase N`

## Gap priority vocabulary

`priority` is exactly one of: `high`, `medium`, `low`, `feature`.
`status` is one of: `Open`, `In Progress`, `Resolved`, `Won't Fix`, `Deferred`.

## Agent memory workflow

When starting any work on the project:

1. Read `progress/current-state.md` first — it is the single source of current truth.
2. Check the `open-gaps` and priority views before choosing what to work on.
3. Read the relevant `components/` and `decisions/` notes before editing code.
4. Build/test with `{{BUILD_CMD}}` after code changes.
When finishing work:

1. Append a dated entry to `progress/worklog.md` (append-only; never rewrite history).
2. Update `progress/changelog.md` if user-facing behavior changed.
3. Update `progress/current-state.md` (phase, what works, active gaps).
4. Open a `Gap` note for anything unresolved; close gaps by setting `status`.
5. Update or add `Component` / `Source File` notes if structure changed.
6. Assign or refresh `tags` on every note you touch, using the vocabulary above.
7. Never edit an `ADR` after it is accepted — write a new ADR that supersedes it.

## Views

Saved views live in `views/*.yml` (kebab-case filename = stable view id). The
gap views filter `type = Gap` by `priority`.

`Gap Kanban.base` is an [Obsidian Bases](https://obsidian.md/bases) kanban that
groups all `Gap` notes by `status` and shows `type`, `priority`, and `tags`. Open
it whenever you need a status board; keep a gap's `tags` accurate so the board
stays useful.

## Filenames, wikilinks, and tags

- Filenames are kebab-case: `my-note-title.md`. One note per file.
- **Wikilinks must target a note's filename.** Obsidian (and Tolaria) resolve
  `[[...]]` by filename, not H1 title. Always write the filename, adding an alias
  for readability: `[[my-note|My Note]]`. Linking with the bare title
  (`[[My Note]]`) looks broken and creates an empty note when clicked.
- Reserve wikilinks for real relationships (`depends_on`, parent/child,
  `ADR`↔component, `Gap`↔component); use **tags** for broad cross-cutting
  classification (see below).

## Tags

Tags are how notes across different types are correlated, so never leave a note
untagged. Follow these rules:

- Every note (except `types/`) carries **at least one domain tag** for the
  subsystem or facet it touches. Aim for 2–5 tags per note.
- Tags are lowercase kebab-case with no leading `#`, no trailing colon, and no
  spaces (`nfc`, `qr-rendering`, `app-ui`).
- Use a **controlled vocabulary**: reuse an existing tag before inventing a new
  one, and record new tags in the Domain row below so agents stay consistent.
- Tag a `Gap` with the same domain tags as the component/subsystem it affects, so
  gaps correlate with the rest of the vault (and group correctly in the kanban).

### Starter vocabulary

| Kind | Tags |
|---|---|
| Kind | `architecture`, `component`, `decision`, `gap`, `progress`, `project`, `reference`, `source-file` |
| Reference kind | `spec`, `analysis`, `guide`, `sdk`, `paper` |
| Facet | `build`, `test`, `docs`, `security`, `performance`, `ui`, `config` |
| Domain | _project-specific — derive at init from the stack and description, then extend as the project grows_ |

## What agents should avoid

- Do not infer note type or meaning from folders.
- Do not treat files in `attachments/` as notes, types, or view definitions.
- Do not silently overwrite this `AGENTS.md`.
- Do not edit accepted decisions; supersede them.
- Do not duplicate the root `README.md` content — reference it by path instead.
