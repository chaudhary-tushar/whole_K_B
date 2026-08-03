---
title: Study Notes Template and Plugin Cleanup Plan
type: implementation-plan
status: proposed
created: 2026-08-03
tags: [obsidian, study, templates, maintenance]
---

# Study Notes Template and Plugin Cleanup Plan

## Objective

Create a dependable course-note workflow for `06📓 Study` without changing existing notes or settings until each replacement is ready and tested. New course notes must appear automatically in their technology index; new technologies must be placed in the appropriate FrontEnd, Backend, System, Research, or AI column on [[06📓 Study/📓Study Notes]].

## Guardrails

- Do not edit existing notes while setting up the new workflow.
- Do not delete an old template until its replacement has been tested.
- Back up `.obsidian/` and commit the vault before each settings change.
- Make one configuration change at a time, restart/reload Obsidian, and test it before continuing.

---

## Phase 1 — Define the new study templates first

Keep these templates in one folder, for example `Templates/Study/`. This matches the current Templates and Templater folder configuration, so both the core Templates plugin and Templater can discover them.

### 1. `Study Course Note.md`

Use this for a course, book chapter, video series, tutorial, or lesson. The template should prompt for:

- Category: `FrontEnd`, `Backend`, `System`, `Research`, or `AI`
- Technology/topic: for example `Django`, `PostgreSQL`, or `RAG`
- Course or resource title
- Platform/source
- Start date and status

The generated note needs this frontmatter:

```yaml
---
type: course-note
category: Backend
tech: Django
course: Course title
platform: Source or platform
started: 2026-08-03
status: in-progress
tags: [study, course, backend, django]
---
```

The template must move the note to the topic folder, for example:

```text
06📓 Study/Backend/Django/<Course title>.md
```

Its body should include these sections:

```markdown
# <Course title>

[[06📓 Study/Backend/Django/_Django Index|← Django index]]

## Goal

## Module Notes

### Module 1 —

#### Key concepts

#### Examples

#### Questions

## Key Takeaways

## Actions to Practise

- [ ]

## References

## Completed
```

Why this works: every topic index already has a Dataview query for all notes in its own folder. A note placed in the correct folder therefore appears under **Course Notes** automatically, with no manual index edit.

### 2. `Study Topic Index.md`

Use this only when starting a technology/topic that does not yet have a folder and `_… Index.md` file.

The template or its companion Templater script should prompt for:

- Category
- Technology name
- One-line description
- Optional learning checklist

It should create:

```text
06📓 Study/<Category>/<Technology>/_<Technology> Index.md
```

The generated index must contain:

- `type: study-index`, `category`, `tech`, and category/topic tags in frontmatter
- a link back to [[06📓 Study/📓Study Notes]]
- a link to the appropriate category overview
- a Courses & Resources table
- a Dataview list scoped to its own folder
- a learning-progress checklist

### 3. Add the technology to the correct Study DB column

[[06📓 Study/📓Study Notes]] is a static five-column Markdown table. A normal template can create a note but cannot safely place a new technology in a specific table column on its own.

Use a small Templater user script, invoked by `Study Topic Index.md`, to insert one link into the matching column:

| Chosen category | Column to update |
| --- | --- |
| `FrontEnd` | FrontEnd |
| `Backend` | Backend |
| `System` | System |
| `Research` | Research |
| `AI` | AI |

The script must check whether the technology link is already present before writing. It should add only one table cell/link and must leave all existing links and headings unchanged.

### 4. Test the workflow with a disposable topic

1. Create a temporary technology such as `Test Topic` in one category.
2. Confirm that its index is created in the correct folder.
3. Confirm that the link is in the intended Study DB column.
4. Create one course note for it.
5. Confirm that the topic index’s Dataview list displays the course note.
6. Delete only the temporary test note and folder after the test passes.

---

## Phase 2 — Repair the template/plugin wiring

### 1. Standardize template discovery

1. Keep `Templates/` as the configured folder for both Core Templates and Templater.
2. Move or copy the two approved study templates from `_templates/` into `Templates/Study/`.
3. Do not leave a second active template folder. `_templates/` should become an archive until cleanup is complete.
4. Use Templater commands—not the core Templates command—for templates that contain `<% ... %>` code.

### 2. Fix daily-note ownership

Choose one daily-note system:

- Recommended: retain **Periodic Notes** for daily, weekly, and monthly notes; disable the core Daily Notes plugin after migration.

Then:

1. Set Periodic Notes daily template to the actual path `Templates/TMP Daily.md` or to a newly created replacement.
2. Keep daily notes in the existing `07📆 Journal/` folder.
3. Set a valid weekly template before using weekly notes.
4. Either give monthly notes a valid format/template or disable monthly notes.
5. Remove the stale Core Daily Notes path only after Periodic Notes works.

### 3. Repair the custom QuickAdd-style capture template

The vault uses `Templates/quickadd.md` plus `scripts/QuickAdd.js`; this is a Templater user-script workflow, not the installed QuickAdd community plugin.

1. Decide whether to keep this custom workflow or install/configure the actual QuickAdd plugin. Do not run both for the same capture commands.
2. If keeping the custom workflow, assign a tested hotkey to the Templater command for `quickadd.md`.
3. Update its target filenames to exactly match the current vault:
   - `001 ✔️ToDo.md`
   - `002 💭Top of Mind.md`
   - `091 🔖Read Later.md` (create this note first, or remove this capture choice)
4. Correct the Bit template path to `Templates/TMP  bit.md`, or rename the file once the migration is approved.
5. Test every capture choice once before relying on it.

### 4. Correct individual plugin paths

1. **Find Unlinked Files:** change its ignored attachment path from `10📎 attachments/` to `10 attachments/`.
2. **Kindle Highlights:** either create its configured destination `05📚 Buch Notizen/kindle` or change the plugin setting to a current folder; sign in/sync only after verifying the target.
3. **Calendar:** add valid weekly-note folder/template values or turn off its weekly-note shortcut.
4. **Obsidian Git:** choose manual commits or set a non-zero automatic backup interval. Verify the configured `origin` remote and current `main` branch before enabling automatic pushes.

---

## Phase 3 — Retire old templates safely

Do this only after Phase 1 and Phase 2 pass their tests.

### Archive first

Move the following candidates into `Templates/_archive/` for one review cycle rather than deleting them immediately:

- `Templates/TMP Code.md` — empty code block only
- `Templates/TMP book.md` — no active automation
- `_templates/PostgreSQL Template.md` — overly specific legacy template
- `_templates/Tech Entry.md` — old technology-KB workflow
- `_templates/Study Course Note.md` — replace with the tested generalized course template

Also archive, replace, or repair these only after their integrations work:

- `Templates/TMP Daily.md`
- `Templates/TMP  bit.md`
- `Templates/TMP People.md`
- `Templates/TMP Meeting.md`
- `Templates/TMP Source.md`
- `Templates/TMP Knowledge Base.md`
- `Templates/TMP Snippet.md`

### Delete only after verification

At the end of the review period:

1. Search the vault and `.obsidian/` for references to each archived template.
2. Confirm there are no broken commands, hotkeys, or template paths.
3. Commit the working configuration.
4. Delete only templates with no remaining supported workflow.

---

## Completion checklist

- [ ] A study course note can be created without editing YAML manually.
- [ ] It is saved in the correct category/technology folder.
- [ ] It appears automatically in that technology’s index.
- [ ] A new technology index is linked in the correct Study DB column.
- [ ] Daily-note creation uses one valid plugin and one valid template path.
- [ ] Every active capture command writes to an existing target note/folder.
- [ ] Plugin paths have been checked against actual vault paths.
- [ ] Legacy templates have been archived before any deletion.
