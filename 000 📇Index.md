# 📇 Index

This is the entry point and central hub of the vault.

---

## 📋 Lists

[[001 ✔️ToDo]]
[[002 💭Top of Mind]]
[[090 🔖Bookmarks]]
[[091 🔖Read Later]]
[[📓Study Notes]]

---

## 🗺️ Maps

### Knowledge & Learning
[[🔍Interessts]]
[[🧑People]]
[[📓Study Notes]]
[[📚 Books]]

### Projects
[[🤹Projects]]

### Technologies
- [[03🧰 KnowledgeBase/PostgreSQL/PostgreSQL]] - Relational database with PostGIS spatial extensions
- [[Django]] - Web framework documentation & projects
- [[Python]] - Language fundamentals & advanced topics
- [[Django REST Framework]] - API development
- [[HTMX]] - Hypertext-driven AJAX for modern UIs
- [[Alpine.js]] - Lightweight reactive JavaScript
- [[Redis]] - In-memory cache, message broker, WebSockets
- [[Railway]] - Cloud hosting platform for Django apps
- [[Frontend]] - HTML, CSS, JavaScript, Tailwind

---

## 🏗️ System Architecture

### Databases
```dataview
TABLE status AS "Status", proficiency AS "Level", summary AS "Summary"
FROM "03🧰 KnowledgeBase"
WHERE contains(tags, "database") OR contains(tags, "postgresql")
SORT file.name ASC
```

### Backend
```dataview
TABLE status AS "Status", proficiency AS "Level", summary AS "Summary"
FROM "03🧰 KnowledgeBase"
WHERE contains(tags, "backend") OR contains(tags, "django") OR contains(tags, "python") OR contains(tags, "drf") OR contains(tags, "redis")
SORT file.name ASC
```

### Frontend
```dataview
TABLE status AS "Status", proficiency AS "Level", summary AS "Summary"
FROM "03🧰 KnowledgeBase"
WHERE contains(tags, "frontend") OR contains(tags, "htmx") OR contains(tags, "alpinejs")
SORT file.name ASC
```

### DevOps & Hosting
```dataview
TABLE status AS "Status", proficiency AS "Level", summary AS "Summary"
FROM "03🧰 KnowledgeBase"
WHERE contains(tags, "devops") OR contains(tags, "railway") OR contains(tags, "deployment") OR contains(tags, "hosting") OR contains(tags, "docker")
SORT file.name ASC
```

### All Technologies
```dataview
TABLE category AS "Category", status AS "Status", proficiency AS "Level", summary AS "Summary"
FROM "03🧰 KnowledgeBase"
WHERE type = "tech-entry"
SORT category ASC, file.name ASC
```

---

## 🧰 Knowledge Base

### Django
- Models & ORM
- Views & URL Routing
- Templates & Template Tags
- Forms & Validation
- Authentication & Authorization
- Admin Customization
- Testing (pytest, unittest)
- HTMX Integration
- Alpine.js Integration
- Deployment (Railway, Gunicorn, Whitenoise)

### PostgreSQL & PostGIS
- SQL Fundamentals
- Indexes & Query Optimization
- Spatial Data Types
- Common Spatial Functions
- Django GeoDjango Integration

### Redis
- Caching Strategies
- Celery Message Broker
- Django Channels & WebSockets
- Pub/Sub Patterns

### Frontend (HTMX + Alpine.js)
- HTMX Core Attributes
- Alpine.js Directives
- Combined Patterns
- Form Validation
- Real-time Updates

### Deployment (Railway)
- Project Setup
- Environment Variables
- Production Settings
- Static Files (Whitenoise)
- Database Migrations
- Monitoring & Logs

---

## 📓 Study & Courses

### Active Courses
```dataview
TABLE status AS "Status", created AS "Started"
FROM "06📓 Study"
WHERE contains(tags, "course") OR status = "🟡 Learning"
SORT created DESC
```

### Django Courses
- Django for Beginners
- Django REST Framework
- Django + HTMX Patterns
- Django Deployment

### Python Courses
- Python Fundamentals
- Advanced Python
- AsyncIO & Concurrency

### Database Courses
- PostgreSQL Essentials
- PostGIS & Spatial Data

### DevOps Courses
- Railway Deployment
- Docker & Containerization
- CI/CD Pipelines

### Completed Courses
- Archive of finished courses with key takeaways

### Learning Paths
- Backend Development (Django Focus)
- Full-Stack Development (Django + HTMX + Alpine)
- DevOps for Django Applications

---

## 🤹 Projects

### Active Projects
```dataview
TABLE status AS "Status", created AS "Created"
FROM "08🤹 Projects"
WHERE status = "🟢 Active" OR status = "🟡 In Progress"
SORT created DESC
```

### Django Projects
- Web applications with PostgreSQL, Redis, HTMX, Alpine.js
- API projects with Django REST Framework
- Real-time applications with Django Channels

### Project Archive
- Completed projects
- Reference implementations

---

## 📅 Journal

[[2021]]

---

## 🔗 Quick Links

### Entry Points
- [[000 📇Index]] - This file (central hub)
- [[README]] - Setup guide and philosophy
- [[QWEN]] - Detailed documentation

### Templates
- `_templates/Tech Entry.md` - Technology documentation template
- `_templates/PostgreSQL Template.md` - PostgreSQL/PostGIS template
- `Templates/TMP bit.md` - Atomic note template
- `Templates/TMP Knowledge Base.md` - HowTo template
- `Templates/TMP Source.md` - External source template
- `Templates/TMP Daily.md` - Daily note template
- `Templates/TMP Meeting.md` - Meeting note template
- `Templates/TMP Snippet.md` - Code snippet template

---

## Sources

When clicked on the tag it appears in the search.

#🌍/🎬 video / youtube / movie
#🌍/💻 website / blog
#🌍/🎧 podcast
#🌍/📖 magazine article
#🌍/📃 scientific papers
#🌍/📅 events / presentations / workshops / weninars etc.

---

## 🏷️ Common Tags

| Tag | Description |
|-----|-------------|
| `#tech-kb` | Technology knowledge base |
| `#django` | Django-related notes |
| `#python` | Python-related notes |
| `#drf` | Django REST Framework |
| `#postgresql` | PostgreSQL database |
| `#postgis` | PostGIS spatial extensions |
| `#redis` | Redis cache & message broker |
| `#htmx` | HTMX AJAX library |
| `#alpinejs` | Alpine.js framework |
| `#railway` | Railway hosting platform |
| `#frontend` | Frontend technologies |
| `#backend` | Backend technologies |
| `#database` | Database notes |
| `#devops` | Deployment & operations |
| `#💡` | Atomic notes (bits) |
| `#🧰` | Knowledge base (how-tos) |
| `#📚` | Book notes |
| `#🧑` | People notes |
| `#todo` | Tasks |
| `#course` | Course notes |
