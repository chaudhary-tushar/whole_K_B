---
tech: HTMX
category: Frontend
status: 🟢 Active
proficiency: ⭐⭐
summary: Hypertext-driven AJAX for building modern UIs with server-rendered HTML
type: tech-entry
tags: [tech-kb, frontend, htmx, django]
created: 2026-04-01
---

# HTMX

> Hypertext-driven AJAX for building modern UIs with server-rendered HTML in Django applications

**Category:** Frontend | **Status:** 🟢 Active | **Level:** ⭐⭐

---

## 📚 Study Notes & Courses

### HTMX Course Notes
- **Source:** [Course Name/Platform]
- **Started:** YYYY-MM-DD
- **Completed:** 
- **Key takeaways:**
  - hx-get, hx-post, hx-put, hx-delete attributes
  - hx-target and hx-swap for DOM manipulation
  - hx-trigger for custom events
  - Out-of-band swaps for multi-element updates

### Django + HTMX Patterns
- **Source:** [Course Name/Platform]
- **Started:** YYYY-MM-DD
- **Completed:** 
- **Key takeaways:**
  - Partial template rendering
  - HX-Request header detection
  - HX-Redirect and HX-Refresh responses
  - Infinite scroll and pagination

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
```html
<!-- Example from video -->

```

---

## 🧰 Knowledge Base

### HTMX Fundamentals

#### Core Attributes
```html
<!-- HTTP Methods -->
<button hx-get="/api/data">Load Data</button>
<button hx-post="/api/submit">Submit</button>
<button hx-put="/api/update">Update</button>
<button hx-delete="/api/delete">Delete</button>

<!-- Target and Swap -->
<div hx-get="/content" hx-target="#result" hx-swap="innerHTML">
    Click to load
</div>
<div id="result"></div>

<!-- Swap Options -->
<!-- innerHTML (default), outerHTML, beforebegin, afterbegin, beforeend, afterend, delete, none -->
```

#### Triggers
```html
<!-- Default: click for buttons, change for inputs -->
<input hx-get="/search" hx-trigger="input changed delay:500ms" hx-target="#results">

<!-- Custom triggers -->
<button hx-get="/load" hx-trigger="click, keyup[key=='Enter'] from:body">Load</button>

<!-- Polling -->
<div hx-get="/updates" hx-trigger="every 2s">Loading...</div>

<!-- Load on visibility -->
<div hx-get="/content" hx-trigger="revealed">Load on scroll</div>
```

---

### Django + HTMX Patterns

#### Detecting HTMX Requests
```python
from django.http import HttpResponse
from django.template.loader import render_to_string

def my_view(request):
    if request.headers.get('HX-Request'):
        # HTMX request - return partial
        return render(request, 'partial.html', context)
    # Full page request
    return render(request, 'full.html', context)

# Or use django-htmx package
from django_htmx.http import HttpResponseClientRedirect, HttpResponseClientRefresh

def redirect_view(request):
    return HttpResponseClientRedirect('/new-url/')

def refresh_view(request):
    return HttpResponseClientRefresh()
```

#### Common Patterns

**Inline Editing**
```html
<!-- Display mode -->
<div id="item-{{ item.id }}" 
     hx-get="/items/{{ item.id }}/edit/" 
     hx-target="#item-{{ item.id }}" 
     hx-swap="outerHTML">
    {{ item.content }}
</div>

<!-- Edit mode (returned by hx-get) -->
<form hx-put="/items/{{ item.id }}/" 
      hx-target="#item-{{ item.id }}" 
      hx-swap="outerHTML">
    {% csrf_token %}
    <input type="text" name="content" value="{{ item.content }}">
    <button type="submit">Save</button>
    <button type="button" hx-get="/items/{{ item.id }}/" hx-target="#item-{{ item.id }}">Cancel</button>
</form>
```

**Infinite Scroll**
```html
<div id="items">
    {% for item in items %}
        <div>{{ item.content }}</div>
    {% endfor %}
</div>

{% if page_obj.has_next %}
<div hx-get="?page={{ page_obj.next_page_number }}"
     hx-trigger="revealed"
     hx-target="#items"
     hx-swap="beforeend"
     hx-indicator=".loading">
</div>
<div class="loading">Loading...</div>
{% endif %}
```

**Active Search**
```html
<form hx-get="/search/" hx-target="#results" hx-trigger="input changed delay:300ms from:#search-input">
    <input type="search" id="search-input" name="q" placeholder="Search...">
</form>
<div id="results"></div>
```

---

### HTMX + Alpine.js Integration

```html
<!-- Alpine manages state, HTMX handles server communication -->
<div x-data="{ open: false, loading: false }">
    <button @click="open = !open" 
            hx-get="/content/" 
            hx-target="#panel"
            @htmx:before-request="loading = true"
            @htmx:after-request="loading = false">
        Toggle
    </button>
    
    <div x-show="open" id="panel">
        <div x-show="loading">Loading...</div>
    </div>
</div>
```

---

## 🐛 Errors, Fixes & Gotchas

### Common HTMX Issues

#### CSRF Token Missing
**Context:** POST requests fail with 403  
**Error message / symptom:**
```
CSRF verification failed. Request aborted.
```
**Root cause:** Missing CSRF token in HTMX requests  
**Fix:**
```html
<!-- Include CSRF token in all forms -->
<form hx-post="/submit/">
    {% csrf_token %}
    <!-- form fields -->
</form>

<!-- Or set globally with JavaScript -->
<script>
    document.body.addEventListener('htmx:configRequest', (event) => {
        event.detail.headers['X-CSRFToken'] = '{{ csrf_token }}';
    });
</script>
```
**Lesson:** Always include CSRF token for POST/PUT/DELETE requests

#### Target Not Found
**Context:** HTMX response doesn't update DOM  
**Error message / symptom:** Response received but no DOM update  
**Root cause:** hx-target selector doesn't match any element  
**Fix:**
```html
<!-- Ensure target exists -->
<div hx-get="/content" hx-target="#result">
    Click
</div>
<div id="result"></div>

<!-- Or use closest/this/find -->
<div hx-get="/content" hx-target="closest .container">
<div hx-get="/content" hx-target="this">
<div hx-get="/content" hx-target="find .inner">
```
**Lesson:** Verify target selectors match existing DOM elements

---

## 🔗 Project Usage

### Current Projects Using HTMX

| Project | Purpose | Features Used | Notes |
|---------|---------|---------------|-------|
| [Project Name] | [Description] | [inline editing, search, etc.] | [Implementation notes] |
| | | | |

---

## 🔗 Related Notes

- [[Django]] - Django backend integration
- [[Alpine.js]] - Client-side interactivity
- [Your Django Project] - Project-specific implementation notes

---

## 📈 Learning Progress

- [ ] HTMX fundamentals
- [ ] Core attributes (hx-get, hx-target, hx-swap)
- [ ] Triggers and events
- [ ] Django integration patterns
- [ ] Inline editing
- [ ] Infinite scroll
- [ ] Active search
- [ ] Out-of-band updates
- [ ] Error handling

---

**Last Updated:** 2026-04-01
