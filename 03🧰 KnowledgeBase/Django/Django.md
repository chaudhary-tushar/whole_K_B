---
tech: Django
category: Backend
status: 🟢 Active
proficiency: ⭐⭐
summary: Python web framework for rapid development with clean, pragmatic design
type: tech-entry
tags: [tech-kb, backend, django, python]
created: 2026-04-01
---

# Django

> Python web framework for rapid development with clean, pragmatic design

**Category:** Backend | **Status:** 🟢 Active | **Level:** ⭐⭐

---

## 📚 Study Notes & Courses

### Django Course Notes
- **Source:** [Course Name/Platform]
- **Started:** YYYY-MM-DD
- **Completed:** 
- **Key takeaways:**
  - MVT architecture (Model-View-Template)
  - ORM and database migrations
  - Admin interface customization
  - Authentication system
  - Class-based views

### Django REST Framework Course Notes
- **Source:** [Course Name/Platform]
- **Started:** YYYY-MM-DD
- **Completed:** 
- **Key takeaways:**
  - Serializers and ModelSerializers
  - ViewSets and Routers
  - Authentication and permissions
  - API versioning

---

## 🎬 YouTube Notes

| Date | Video Title | Channel | Key Takeaways |
|------|-------------|---------|---------------|
| YYYY-MM-DD | [Video Title] | [Channel] | - Key point 1<br>- Key point 2 |
| | | | |

### Detailed YouTube Notes

#### [Video Title] - [Channel]
**Watched:** YYYY-MM-DD  
**Link:** [URL]

**Summary:**


**Key Concepts:**
- 

**Code Examples:**
```python
# Example from video

```

---

## 🧰 Knowledge Base

### Django Fundamentals

#### Project Structure
```
myproject/
├── manage.py
├── myproject/
│   ├── __init__.py
│   ├── settings.py
│   ├── urls.py
│   ├── asgi.py
│   └── wsgi.py
└── myapp/
    ├── __init__.py
    ├── admin.py
    ├── apps.py
    ├── models.py
    ├── tests.py
    ├── views.py
    └── urls.py
```

#### Common Commands
```bash
# Create new project
django-admin startproject myproject

# Create new app
python manage.py startapp myapp

# Run migrations
python manage.py migrate

# Create superuser
python manage.py createsuperuser

# Run development server
python manage.py runserver

# Create migrations
python manage.py makemigrations

# Collect static files
python manage.py collectstatic
```

---

### Django + HTMX Integration

#### Setup HTMX in Django
```html
<!-- base.html -->
<script src="https://unpkg.com/htmx.org@1.9.10"></script>
```

#### HTMX Patterns with Django
```html
<!-- Load more content -->
<button hx-get="/load-more/" hx-target="#content" hx-swap="afterend">
    Load More
</button>

<!-- Inline editing -->
<div hx-get="/edit/{{ object.id }}/" hx-target="this" hx-swap="innerHTML">
    {{ object.content }}
</div>

<!-- Form submission without page reload -->
<form hx-post="/submit/" hx-target="#result" hx-swap="innerHTML">
    {% csrf_token %}
    {{ form.as_p }}
    <button type="submit">Submit</button>
</form>
```

#### Django Views for HTMX
```python
from django.http import HttpResponse
from django.template.loader import render_to_string

def htmx_view(request):
    if request.htmx:
        # HTMX request - return partial template
        return render(request, 'partial_template.html', {'data': data})
    # Regular request - return full page
    return render(request, 'full_template.html', {'data': data})
```

---

### Django + Alpine.js Integration

#### Setup Alpine.js
```html
<!-- base.html -->
<script defer src="https://cdn.jsdelivr.net/npm/alpinejs@3.x.x/dist/cdn.min.js"></script>
```

#### Common Alpine Patterns
```html
<!-- Dropdown -->
<div x-data="{ open: false }">
    <button @click="open = !open">Toggle</button>
    <div x-show="open" @click.outside="open = false">
        Content
    </div>
</div>

<!-- Modal -->
<div x-data="{ showModal: false }">
    <button @click="showModal = true">Open Modal</button>
    <div x-show="showModal" x-trap.inert.noscroll="showModal">
        <!-- Modal content -->
    </div>
</div>

<!-- Fetch data -->
<div x-data="{ results: [] }"
     x-init="results = await (await fetch('/api/data/')).json()">
    <template x-for="item in results" :key="item.id">
        <div x-text="item.name"></div>
    </template>
</div>
```

---

## 🐛 Errors, Fixes & Gotchas

### Common Django Issues

#### Migration Conflicts
**Context:** Migration fails after merging branches  
**Error message / symptom:**
```
django.db.migrations.exceptions.InconsistentMigrationHistory
```
**Root cause:** Conflicting migration files from parallel development  
**Fix:**
```bash
# Show migration status
python manage.py showmigrations

# Fake migration if already applied
python manage.py migrate --fake app_name 0001

# Reset migrations (development only)
python manage.py migrate app_name zero
python manage.py makemigrations app_name
python manage.py migrate app_name
```
**Lesson:** Always coordinate migrations in team environments

#### Static Files Not Loading
**Context:** CSS/JS not found in production  
**Error message / symptom:** 404 errors on static files  
**Root cause:** Missing collectstatic or wrong STATIC_ROOT configuration  
**Fix:**
```python
# settings.py
STATIC_URL = '/static/'
STATIC_ROOT = BASE_DIR / 'staticfiles'
STATICFILES_DIRS = [BASE_DIR / 'static']
```
```bash
python manage.py collectstatic --noinput
```
**Lesson:** Always run collectstatic after deploying

---

## 🔗 Project Usage

### Current Projects Using Django

| Project | Purpose | Apps | Key Features |
|---------|---------|------|--------------|
| [Project Name] | [Description] | [Key apps] | [HTMX, Alpine, etc.] |
| | | | |

---

## 🔗 Related Notes

- [[03🧰 KnowledgeBase/PostgreSQL/PostgreSQL]] - Database backend
- [[Redis]] - Caching and task queues
- [Your Django Project] - Project-specific implementation notes

---

## 📈 Learning Progress

- [ ] Django fundamentals
- [ ] ORM and queries
- [ ] Class-based views
- [ ] HTMX integration
- [ ] Alpine.js integration
- [ ] Django REST Framework
- [ ] Testing
- [ ] Deployment

---

**Last Updated:** 2026-04-01
