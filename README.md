# Knowledge Base

This Obsidian vault supports technical learning, course notes, reusable engineering knowledge, and project documentation. It began as a Django/web-development second brain and now has a structured study database for FrontEnd, Backend, System, Research, and AI topics.

Start at [[000 📇Index]], the central hub for lists, maps, study notes, and Dataview dashboards.
if need to edit the dashboard goto - https://github.com/InlitX/Obsidian-Dashboard-Gallery/blob/main/dashboards/Dashboard-Brutalist.md

## Current structure

```text
Knowledge Base/
├── 02💡 Bits/                 # Small, durable atomic notes
├── 03🧰 KnowledgeBase/        # How-tos, runbooks, snippets, and reference notes
├── 04🌍 Sources/              # Notes about external articles, videos, podcasts, and papers
├── 06📓 Study/                # Course and topic notes; active learning system
│   ├── 📓Study Notes.md       # Study DB: category-to-topic map
│   ├── AI/  Backend/  FrontEnd/  Research/  System/
├── 07📆 Journal/              # Daily, weekly, monthly, and yearly notes
├── 08🤹 Projects/             # Project documentation (currently empty)
├── Tech KB/                   # Structured technology reference index and entries
├── Templates/                 # Core Templates and Templater templates
├── scripts/                   # Templater user scripts
└── .obsidian/                 # Obsidian configuration and plugins
```

Older documentation may mention `00📬 Inbox/`, `05📚 Books/`, `09🧑 People/`, `10 attachments/`, or `_templates/`. Those are not active folders. Use the paths above for new notes.

## Learning workflow

```text
000 📇Index → 06📓 Study/📓Study Notes → category → topic index → course notes
```

Each technology/topic gets its own folder and index, for example:

```text
06📓 Study/AI/MCP-ACP/
├── _MCP-ACP Index.md
└── <course or resource notes>.md
```

Topic indexes contain an overview, course/resource table, Dataview list of notes in their folder, and a learning checklist. Put each course note in its topic folder so it appears automatically in that topic index.

`06📓 Study/📓Study Notes.md` is a manually maintained five-column table. When starting a new topic, add its index link in the matching category: `FrontEnd`, `Backend`, `System`, `Research`, or `AI`.

### Durable knowledge

- `02💡 Bits/`: one concept, decision, or pattern per note.
- `03🧰 KnowledgeBase/`: reusable instructions, troubleshooting, code examples, and runbooks.
- `Tech KB/`: structured, long-lived technology entries and master index.
- `04🌍 Sources/`: source notes, your interpretation, and links to extracted concepts.

The learning loop is: course/source note → durable Bit note → reusable Knowledge Base note when appropriate → links between related notes.

## Course-note convention

Use `Templates/Study Course Note.md` as a starter, then place the created note in the right topic folder. Use this frontmatter convention:

```yaml
---
type: course-note
category: AI
tech: Topic name
course: Course or resource title
platform: Provider or source
started: 2026-08-03
status: in-progress
tags: [study, course, ai, topic-tag]
---
```

Add a backlink to the topic index at the top of the note:

```markdown
[[06📓 Study/AI/Topic name/_Topic name Index|← Topic name index]]
```

Write one section per module or lesson. Keep observations and progress in the course note; extract material that will help future work into linked Bits or Knowledge Base notes. Use `[[wikilinks]]` internally and normal Markdown links for external URLs.

### Example: Spec-driven development

For a course on SpecKit and OpenSpec, use the **AI** category:

```text
06📓 Study/AI/Spec Driven Development/
├── _Spec Driven Development Index.md
└── Spec-driven development with SpecKit and OpenSpec.md
```

Adapt an existing AI index such as `06📓 Study/AI/MCP-ACP/_MCP-ACP Index.md`; update its metadata and Dataview path, add its link in the AI column of `📓Study Notes`, then create the course note in the same folder. Suggested modules: principles; requirements and acceptance criteria; SpecKit workflow; OpenSpec workflow; comparison; a small feature; review and iteration; reusable checklist.

## Templates and automation

`Templates/` is configured for both the core Templates plugin and Templater.

- Use core **Templates** for static templates.
- Use **Templater** for templates containing `<% ... %>` code.
- `Templates/quickadd.md` is a custom Templater capture menu using `scripts/QuickAdd.js`; it is not the QuickAdd community plugin.

`Study Notes Template and Plugin Cleanup Plan.md` is a proposed, safety-first migration plan. It describes automated course placement, topic creation, and Study DB updates, but those workflows are not yet implemented. Create the folders and Study DB links manually until the plan has been implemented and tested.

## Plugins

### Enabled community plugins

| Plugin | Practical use |
| --- | --- |
| Dataview | Dynamic tables/lists from frontmatter; powers study indexes and dashboards. |
| Templater | Dynamic templates and JavaScript user scripts. |
| Advanced Tables | Easier Markdown table editing with Tab/Enter navigation. |
| Calendar | Calendar navigation and daily-note creation. |
| Periodic Notes | Daily, weekly, and monthly notes in `07📆 Journal/`. |
| Obsidian Git | Git backup commands; startup pull is enabled, automatic saves are off. |
| Hotkeys for Templates | Shortcuts for individual core or Templater templates. |
| Find Unlinked Files | Finds orphaned notes and unresolved links; review results before deleting. |
| PDF Highlights | Extracts PDF annotations into notes with page links. |
| Image in Editor | Renders images, embeds, PDFs, and iframes while editing. |
| Editor Syntax Highlight | Highlights fenced code blocks in edit mode. |
| Emoji Toolbar | Searches for and inserts emoji. |

Kindle Highlights is installed but disabled. Its configured target folder does not currently exist, so correct that path before enabling it.

Relevant enabled core plugins include Search, Quick Switcher, File Explorer, Graph, Backlinks, Outgoing Links, Tags, Page Preview, Canvas, Templates, Daily Notes, Bookmarks, Command Palette, Outline, File Recovery, and Bases. The Properties plugin is disabled, but YAML frontmatter is still used throughout the vault and is necessary for Dataview.

## Known configuration drift

- Core Daily Notes references an old folder/template. Periodic Notes is the intended journal system, but its configured daily template name also does not match the current file.
- The custom capture menu references old filenames and missing targets. Do not assume an old `Alt+C` QuickAdd shortcut works.
- Find Unlinked Files ignores the former `10📎 attachments/` path rather than the current structure.
- Obsidian Git is configured for `master` and `origin`; verify both before enabling automatic pushes.
- Follow the cleanup plan: back up/commit, change one setting at a time, and test before retiring templates.

## Writing conventions

- Use clear note titles and `[[wikilinks]]` for vault notes.
- Maintain `type`, `category`, `tech`, `status`, and `tags` for notes shown by Dataview.
- Use `course` tags for course notes, plus consistent category and topic tags.
- Label code fences, for example ` ```python `, ` ```bash `, or ` ```json `.
- Use callouts for important warnings or decisions and checkboxes for learning actions.
- Prefer updating the relevant topic index and linked notes over creating disconnected files.

## Entry points

- [[000 📇Index]] — overall hub and Dataview dashboards
- [[06📓 Study/📓Study Notes]] — study database
- [[Tech KB/000 - Tech Index]] — technology reference index
- [[001 ✔️ToDo]] — tasks
- [[002 💭Top of Mind]] — short-term thoughts
- [[Study Notes Template and Plugin Cleanup Plan]] — planned improvements and configuration repair
