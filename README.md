# Django & Web Development Knowledge Base

This Obsidian vault is configured as a **second brain for Django project documentation and course learning**. It combines knowledge management with productivity tracking, inspired by Niklas Luhmann's **Zettelkasten** system.

## 🎯 Primary Use Cases

1. **Django Project Documentation** - Complete documentation for your Django projects
2. **Course Notes** - Track learning progress through Django, Python, and web development courses
3. **Technical Knowledge Base** - Store how-tos, code snippets, and solutions to common problems
4. **Idea Capture** - Quick capture for ideas, tasks, and references

---

## 📁 Directory Structure

```
Knowledge Base/
├── 00📬 Inbox/              # New notes land here before processing
├── 02💡 Bits/               # Atomic notes (smallest knowledge units)
├── 03🧰 KnowledgeBase/      # HowTos, tutorials, runbooks, code snippets
├── 04🌍 Sources/            # External sources (videos, blogs, podcasts)
├── 05📚 Books/              # Literature notes from books
├── 06📓 Study/              # Course notes (Django, Python, certifications)
├── 07📆 Journal/            # Daily, weekly, monthly, yearly notes
├── 08🤹 Projects/           # Django project documentation
├── 09🧑 People/             # Instructors, authors, collaborators
├── 10 attachments/          # Images, PDFs, diagrams
├── _templates/              # Tech entry templates
├── Templates/               # Note templates
└── .obsidian/               # Obsidian configuration
```

---

## 🚀 Quick Start

### 1. Open the Vault
Download this repository and open it as a vault in Obsidian.

### 2. Start Documenting Your Django Project
```
08🤹 Projects/
└── YourProject/
    ├── YourProject.md       # Main overview note
    ├── Setup.md            # Installation guide
    └── Features/           # Feature documentation
```

### 3. Track Your Course Progress
```
06📓 Study/
└── django/
    ├── Django Course Name.md
    └── Key Concepts.md
```

### 4. Capture Quick Tasks & Ideas
- **Alt+C** - QuickAdd for tasks, ideas, bookmarks
- Check [[001 ✔️ToDo]] for all open tasks
- Check [[002 💭Top of Mind]] for short-term ideas

---

## 📝 Note Types

### #💡 [[📃bit notes]] (Atomic Notes)
Smallest units of knowledge - single concepts, patterns, or ideas.
- One concept per note
- Link to related notes
- Use for Django patterns, Python concepts, architecture decisions

### #🧰 [[📃Knowledge Base Notes]]
Practical how-tos, tutorials, runbooks, and code snippets.
- Step-by-step guides
- Command references
- Configuration examples
- Troubleshooting guides

### #🌍 [[📃Source Notes]]
External content with metadata and your remarks.

**Categories:**
- `#🌍/🎬` - Video / YouTube / Movie
- `#🌍/💻` - Website / Blog
- `#🌍/🎧` - Podcast
- `#🌍/📖` - Magazine Article
- `#🌍/📃` - Scientific Papers
- `#🌍/📅` - Events / Presentations / Workshops / Webinars

### #📚 [[📃literature notes]]
Notes from books and technical literature.
- Import from Goodreads using [goodsidian](https://github.com/selfire1/goodsidian) ^866cdf
- Chapter summaries
- Key concepts and quotes

### #🧑 [[📃people notes]]
Authors, instructors, collaborators, and contacts.
- Links to their work (books, courses, projects)
- Collaboration history
- Contact information

### [[📃daily notes]]
Daily work logs, tasks, and meeting notes.
- Tasks for the day
- Meeting notes ([[📃Meeting Notes]])
- Progress on Django projects
- Weekly summaries → Monthly → Yearly (e.g., [[2021]])

### [[🤹Projects]]
Active project documentation with:
- Project overview
- Architecture diagrams
- Setup instructions
- Feature documentation
- API references
- Deployment guides

---

## 🔄 Workflow

### Capture → Process → Organize

1. **Capture** (Inbox)
   - New ideas, tasks, links → `00📬 Inbox/`
   - Use QuickAdd (Alt+C) for fast capture
   - Add to [[001 ✔️ToDo]] or [[002 💭Top of Mind]]

2. **Process** (Study & Extract)
   - Review inbox items
   - Edit and refine notes
   - Extract key concepts to atomic notes

3. **Organize** (File & Link)
   - Move to appropriate folder
   - Add tags and metadata
   - Create backlinks to related notes
   - Update [[000 📇Index]] if needed

### Django Project Documentation Flow

```
New Project → Create folder in 08🤹 Projects/
           → Create main project note
           → Document architecture
           → Add setup guide
           → Document features/modules
           → Link to related study notes & people
```

### Course Learning Flow

```
Start Course → Create note in 06📓 Study/
            → Take notes per module
            → Extract concepts to 02💡 Bits/
            → Create how-tos in 03🧰 KnowledgeBase/
            → Link to relevant projects
```

---

## 🏷️ Tagging System

### Technology Tags
| Tag | Purpose |
|-----|---------|
| `#tech-kb` | Technology knowledge base entries |
| `#django` | Django-related notes |
| `#python` | Python-related notes |
| `#drf` | Django REST Framework |
| `#frontend` | Frontend technologies |
| `#database` | Database notes |
| `#devops` | Deployment, Docker, CI/CD |

### Note Type Tags
| Tag | Purpose |
|-----|---------|
| `#💡` | Bit notes (atomic ideas) |
| `#🧰` | Knowledge Base notes |
| `#📚` | Book/literature notes |
| `#🧑` | People notes |
| `#todo` | Tasks to work on |
| `#course` | Course-related notes |

---

## 🛠️ Configuration

### Theme
- **Dracula** - https://draculatheme.com/obsidian

### Core Plugins
- File Explorer, Search, Quick Switcher
- Graph View, Backlinks, Tag Pane
- Page Preview, Starred, Command Palette
- Templates, Outline, Workspaces
- File Recovery, Open in Default App

### Community Plugins
- **Advanced Tables** - Table editing
- **Calendar** - Date navigation
- **Editor Syntax Highlight** - Code highlighting
- **Find Unlinked Files** - Orphan detection
- **Hotkeys for Templates** - Quick insertion
- **Kindle Highlights** - Import Kindle notes
- **Obsidian Git** - Version control backup
- **PDF Highlights** - PDF annotation import
- **Periodic Notes** - Daily/weekly/monthly notes
- **Templater** - Advanced templating
- **QuickAdd** - Rapid note/task capture

---

## 🔗 Entry Point

Start from the [[000 📇Index]] - it links to all maps, lists, and journal entries. In graph view, it's the central hub of everything.

## 📚 Additional Resources

- [Obsidian Forum - Share & Showcase](https://forum.obsidian.md/c/share-showcase/9)
- [QuickAdd Templater Templates](https://github.com/chhoumann/Templater_Templates) ^e972a8
- [Goodsidian (Goodreads Import)](https://github.com/selfire1/goodsidian)

---

## 💡 Tips for Django Documentation

1. **Use Code Blocks** - Always specify language for syntax highlighting
   ```python
   # Your Django code here
   ```

2. **Create Architecture Diagrams** - Use Mermaid syntax
   ```mermaid
   graph TD
       A[Client] --> B[Django]
       B --> C[Database]
   ```

3. **Link Everything** - Connect models, views, templates, and APIs
4. **Document Errors** - Keep a gotchas section for each project
5. **Version Your Notes** - Note Django/Python versions for compatibility
