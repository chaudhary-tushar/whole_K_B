# Knowledge Base - QWEN.md

## Directory Overview

This is an **Obsidian Personal Knowledge Management (PKM) vault** configured as a "second brain" system for **Django project documentation and course learning**. It follows a Zettelkasten-inspired methodology for organizing notes, tasks, projects, and learning materials.

**Primary Purpose:** Centralized system for documenting Django projects (with PostgreSQL, Redis, HTMX, Alpine.js, Railway hosting), tracking course progress, capturing technical knowledge, and maintaining a searchable knowledge base for full-stack web development.

---

## Directory Structure

```
Knowledge Base/
├── 00📬 Inbox/              # New notes land here before being processed and filed
├── 02💡 Bits/               # Atomic notes (smallest units of knowledge/ideas)
├── 03🧰 KnowledgeBase/      # HowTos, tutorials, runbooks, code snippets
│   ├── PostgreSQL/          # PostgreSQL & PostGIS documentation
│   ├── Django/              # Django framework documentation
│   ├── Redis/               # Redis cache & message broker
│   ├── HTMX/                # HTMX AJAX library
│   ├── Alpine.js/           # Alpine.js reactive framework
│   └── Railway/             # Railway cloud hosting
├── 04🌍 Sources/            # External source notes (videos, blogs, podcasts, articles)
├── 05📚 Books/              # Literature notes from books
├── 06📓 Study/              # Course notes (Django, Python, certifications, etc.)
├── 07📆 Journal/            # Daily, weekly, monthly, and yearly notes
├── 08🤹 Projects/           # Django project documentation and active projects
├── 09🧑 People/             # People notes (authors, instructors, collaborators)
├── 10 attachments/          # Media files, images, PDFs, diagrams
├── _templates/              # Tech entry templates for technologies
├── Templates/               # Note templates for various note types
└── .obsidian/               # Obsidian configuration (plugins, themes, settings)
```

---

## Key Files

| File | Purpose |
|------|---------|
| `000 📇Index.md` | Central hub/entry point with dataview queries linking to all maps, lists, and journal entries |
| `001 ✔️ToDo.md` | Task overview with query blocks for open tasks, tagged todos, and inbox items |
| `002 💭Top of Mind.md` | Short-term ideas and thoughts to keep in mind |
| `090 🔖Bookmarks.md` | Saved website links |
| `091 🔖Read Later.md` | Articles/videos queued for reading/watching |
| `README.md` | Setup documentation and philosophy explanation |

---

## Note Types & Templates

Located in `Templates/`:

| Template | Use Case |
|----------|----------|
| `TMP bit.md` | Atomic notes (smallest knowledge units) |
| `TMP Knowledge Base.md` | HowTos, tutorials, runbooks |
| `TMP Source.md` | External content notes (with metadata: link, tags, date, author) |
| `TMP People.md` | Person profiles with company, title, and linked notes |
| `TMP Book.md` | Literature notes from books |
| `TMP Daily.md` | Daily notes with work log, tasks, and meeting notes |
| `TMP Meeting.md` | Meeting documentation |
| `TMP Snippet.md` | Code snippets |
| `TMP Code.md` | Code documentation and examples |

Located in `_templates/`:

| Template | Use Case |
|----------|----------|
| `Tech Entry.md` | Technology documentation (Django, Python, DRF, PostgreSQL, etc.) |
| `PostgreSQL Template.md` | PostgreSQL/PostGIS specific template with course notes, YouTube notes, errors, Django integration |

---

## Technology Stack Documentation

The vault is optimized for documenting a **Django-based tech stack**:

### Backend
- **Django** - Web framework (MVT, ORM, admin, authentication)
- **Django REST Framework** - API development
- **PostgreSQL** - Primary database with PostGIS for spatial data
- **Redis** - Caching, Celery message broker, Django Channels

### Frontend
- **HTMX** - Server-driven AJAX updates without JavaScript
- **Alpine.js** - Lightweight reactive components
- **Tailwind CSS** - Utility-first CSS framework (if used)

### DevOps & Hosting
- **Railway** - Cloud hosting with managed PostgreSQL and Redis
- **Gunicorn** - WSGI HTTP server
- **Whitenoise** - Static file serving
- **Celery** - Background task processing

---

## Tagging System

### Source Note Categories
- `#🌍/🎬` - Video/YouTube/Movie
- `#🌍/💻` - Website/Blog
- `#🌍/🎧` - Podcast
- `#🌍/📖` - Magazine Article
- `#🌍/📃` - Scientific Papers
- `#🌍/📅` - Events/Presentations/Workshops/Webinars

### Technology Tags
- `#tech-kb` - Technology knowledge base entries
- `#django` - Django-related notes
- `#python` - Python-related notes
- `#drf` - Django REST Framework notes
- `#postgresql` - PostgreSQL database notes
- `#postgis` - PostGIS spatial extensions
- `#redis` - Redis cache and message broker
- `#htmx` - HTMX AJAX library
- `#alpinejs` - Alpine.js framework
- `#railway` - Railway hosting platform
- `#frontend` - Frontend technologies (HTMX, Alpine, CSS)
- `#backend` - Backend technologies (Django, Python, Redis)
- `#database` - Database notes (PostgreSQL, Redis)
- `#devops` - Deployment, Docker, CI/CD, Railway
- `#caching` - Caching strategies
- `#deployment` - Deployment guides and configurations

### Other Tags
- `#💡` - Bit notes (atomic ideas)
- `#🧰` - Knowledge Base notes (practical how-tos)
- `#📚` - Book/literature notes
- `#🧑` - People notes
- `#todo` - Tasks to work on
- `#course` - Course-related notes

---

## Workflow

### Django Project Documentation Workflow

#### 1. Create Project Structure
```
08🤹 Projects/
└── YourProject/
    ├── YourProject.md        # Main project overview with architecture
    ├── Setup.md             # Installation and local setup guide
    ├── Architecture.md      # System architecture diagrams (Mermaid)
    ├── Features/            # Feature-specific documentation
    │   ├── Authentication.md
    │   ├── Search.md
    │   └── Real-time Updates.md
    ├── API/                 # API documentation (if DRF)
    │   ├── Endpoints.md
    │   └── Serializers.md
    ├── Database/            # Models and schema documentation
    │   ├── Models.md
    │   └── Migrations.md
    └── Deployment/          # Deployment guides and configs
        ├── Railway.md
        └── Environment Variables.md
```

#### 2. Document Each Technology
Create tech entry notes in `03🧰 KnowledgeBase/TechnologyName/`:
- Study notes & courses section
- YouTube notes table
- Knowledge base with common patterns and code
- Errors, fixes & gotchas
- Django integration examples
- Project usage table

#### 3. Link Everything Together
- Link project docs to relevant technology notes
- Link technology notes to each other (e.g., Django → PostgreSQL → Redis)
- Use backlinks to discover connections
- Update Index.md dataview queries if adding new categories

---

### Course Learning Workflow

#### 1. Capture Course Notes
```
06📓 Study/
├── django/
│   ├── Django Course Name.md
│   └── Module Notes.md
├── postgresql/
│   ├── PostgreSQL Course.md
│   └── PostGIS Tutorial.md
├── redis/
│   └── Redis Essentials.md
└── deployment/
    └── Railway Deployment Guide.md
```

#### 2. Extract Key Concepts
After completing a module/chapter:
- Create atomic notes in `02💡 Bits/` for single concepts
- Create how-tos in `03🧰 KnowledgeBase/` for practical implementations
- Add to relevant technology note's "Key takeaways" section

#### 3. Track Progress
Update technology note's "Learning Progress" checklist:
```markdown
## 📈 Learning Progress
- [x] PostgreSQL fundamentals
- [x] Query optimization
- [ ] PostGIS basics
- [ ] Spatial queries
- [ ] Django + PostGIS integration
```

---

### General Knowledge Workflow

1. **Capture:** New notes/ideas go to `00📬 Inbox/` via QuickAdd (Hotkey: Alt+C)
2. **Process:** Review inbox, edit, and move notes to appropriate folders
3. **Tasks:** Add tasks to `001 ✔️ToDo.md` → move to daily notes when working on them
4. **Ideas:** Capture thoughts to `002 💭Top of Mind.md` for short-term tracking
5. **Sources:** Save links to `090 🔖Bookmarks.md` or `091 🔖Read Later.md` → transform to source notes after consuming
6. **Knowledge:** Extract concepts → create bit notes → link to related notes
7. **Journal:** Daily notes → Weekly notes → Monthly notes → Yearly notes
8. **Projects:** Maintain project notes in `08🤹 Projects/` with linked people, tasks, and meetings

---

## Dataview Queries in Index

The `000 📇Index.md` uses **Dataview plugin** to create dynamic tables:

### System Architecture Tables
```dataview
TABLE status AS "Status", proficiency AS "Level", summary AS "Summary"
FROM "03🧰 KnowledgeBase"
WHERE contains(tags, "database") OR contains(tags, "postgresql")
SORT file.name ASC
```

This query shows all database-related technologies with their status, proficiency level, and summary.

### All Technologies Table
```dataview
TABLE category AS "Category", status AS "Status", proficiency AS "Level", summary AS "Summary"
FROM "03🧰 KnowledgeBase"
WHERE type = "tech-entry"
SORT category ASC, file.name ASC
```

This shows all technology entries organized by category.

### Active Courses Table
```dataview
TABLE status AS "Status", created AS "Started"
FROM "06📓 Study"
WHERE contains(tags, "course") OR status = "🟡 Learning"
SORT created DESC
```

This shows all active courses being studied.

### Active Projects Table
```dataview
TABLE status AS "Status", created AS "Created"
FROM "08🤹 Projects"
WHERE status = "🟢 Active" OR status = "🟡 In Progress"
SORT created DESC
```

This shows all active projects.

---

## Obsidian Configuration

### Core Plugins Enabled
- File Explorer, Search, Quick Switcher, Graph View
- Backlinks, Tag Pane, Page Preview, Starred
- Command Palette, Templates, Outline, Workspaces
- File Recovery, Open in Default App

### Community Plugins
- **Advanced Tables** - Table editing
- **Calendar** - Date navigation
- **Editor Syntax Highlight** - Code highlighting
- **Find Unlinked Files** - Orphaned file detection
- **Hotkeys for Templates** - Quick template insertion
- **Kindle Highlights** - Import Kindle notes
- **Obsidian Git** - Version control backup
- **PDF Highlights** - PDF annotation import
- **Periodic Notes** - Daily/weekly/monthly note generation
- **Templater** - Advanced templating with JavaScript
- **QuickAdd** - Rapid note/task capture
- **Dataview** - Dynamic queries across vault (CRITICAL for Index)

### Theme
- **Dracula** - Dark theme (https://draculatheme.com/obsidian)

---

## Automation & Scripts

### QuickAdd.js (`scripts/QuickAdd.js`)
JavaScript automation for capturing tasks, ideas, and bookmarks via hotkeys. Integrates with Templater for dynamic note creation.

### Templater Variables
Templates use `<% tp.* %>` syntax for dynamic content:
- `<% tp.date.now("YYYY-MM-DD") %>` - Current date
- `<% tp.file.title %>` - Current file name

---

## Query Language

The vault uses Obsidian's query syntax for dynamic content:

```markdown
```query
task-todo:""
```
```
Shows all open tasks across the vault.

```markdown
```query
tag:todo
```
Shows all notes tagged with `#todo`.

```markdown
```query
[[NoteName]]
```
Shows all backlinks to a specific note.

### Dataview Queries
```markdown
```dataview
TABLE status, proficiency, summary
FROM "03🧰 KnowledgeBase"
WHERE contains(tags, "django")
```
```
Shows all Django-related tech entries with metadata.

---

## Journaling Structure

- **Daily Notes:** `YYYY-MM-DD.md` - Tasks, meetings, notes for the day
- **Weekly Notes:** `YYYY-Www.md` - Weekly summaries
- **Monthly Notes:** `YYYY-MM.md` - Monthly overviews (embedded in yearly)
- **Yearly Notes:** `YYYY.md` - Annual index embedding all monthly notes

---

## Technology Entry Structure

Each technology note in `03🧰 KnowledgeBase/` follows this structure:

```markdown
---
tech: TechnologyName
category: Backend|Frontend|Database|DevOps
status: 🟢 Active|🟡 Learning|🔵 Researching|🔴 Deprecated
proficiency: ⭐|⭐⭐|⭐⭐⭐
summary: One-line description
type: tech-entry
tags: [tech-kb, category-tag, technology-tag]
created: YYYY-MM-DD
---

# TechnologyName

> Summary

**Category:** Category | **Status:** Status | **Level:** Proficiency

---

## 📚 Study Notes & Courses
- Course notes with source, dates, key takeaways

## 🎬 YouTube Notes
- Table of video notes
- Detailed notes per video

## 🧰 Knowledge Base
- Common patterns and code examples
- Best practices
- Configuration guides

## 🐛 Errors, Fixes & Gotchas
- Common issues with context, error messages, root causes, fixes, lessons

## 🔗 Django Integration
- How to use this technology with Django
- Code examples
- Configuration

## 📊 Project Usage
- Table of projects using this technology
- Project-specific notes

## 🔗 Related Notes
- Links to related technology notes
- Links to project documentation

## 📈 Learning Progress
- [ ] Checklist of topics
```

---

## Usage Guidelines

1. **Entry Point:** Start from `000 📇Index.md` for navigation
2. **Linking:** Use Obsidian's `[[wikilink]]` syntax to connect related notes
3. **Backlinks:** Leverage the backlink pane to discover connections
4. **Graph View:** Use for visual exploration of note relationships
5. **Git Backup:** `.obsidian-git-data` is ignored; use Obsidian Git plugin for versioning
6. **Code Snippets:** Use triple backticks with language specification for syntax highlighting
7. **Diagrams:** Use Mermaid syntax in code blocks for architecture diagrams
8. **Dataview:** Ensure frontmatter has correct tags for Index tables to populate

---

## External Integrations

- **Goodreads Import:** Uses goodsidian script to import reading data
- **Kindle:** Kindle Highlights plugin for importing annotations
- **PDF:** PDF Highlights plugin for importing PDF annotations

---

## Quick Reference: Django + Tech Stack

### Local Development
```bash
# Start PostgreSQL
sudo systemctl start postgresql

# Start Redis
sudo systemctl start redis

# Run Django
python manage.py runserver

# Run Celery worker
celery -A myproject worker --loglevel=info
```

### Deployment to Railway
```bash
# Install Railway CLI
npm i -g @railway/cli

# Login and deploy
railway login
railway up
```

### Common Patterns
- **HTMX + Django:** Server-rendered HTML with AJAX updates
- **Alpine.js + Django:** Client-side reactivity for modals, dropdowns, forms
- **HTMX + Alpine.js:** HTMX for server communication, Alpine for UI state
- **Redis + Django:** Cache backend, Celery broker, Channels layer
- **PostgreSQL + Django:** Primary database with PostGIS for spatial data
- **Railway:** Hosting with managed PostgreSQL and Redis
