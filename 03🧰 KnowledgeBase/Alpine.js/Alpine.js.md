---
tech: Alpine.js
category: Frontend
status: 🟢 Active
proficiency: ⭐⭐
summary: Lightweight reactive JavaScript framework for server-rendered apps
type: tech-entry
tags: [tech-kb, frontend, alpinejs, django]
created: 2026-04-01
---

# Alpine.js

> Lightweight reactive JavaScript framework for adding interactivity to server-rendered Django templates

**Category:** Frontend | **Status:** 🟢 Active | **Level:** ⭐⭐

---

## 📚 Study Notes & Courses

### Alpine.js Course Notes
- **Source:** [Course Name/Platform]
- **Started:** YYYY-MM-DD
- **Completed:** 
- **Key takeaways:**
  - x-data for component state
  - x-bind and x-on for reactivity
  - x-show, x-if, x-for for DOM manipulation
  - x-fetch for HTTP requests

### Alpine.js + Django Patterns
- **Source:** [Course Name/Platform]
- **Started:** YYYY-MM-DD
- **Completed:** 
- **Key takeaways:**
  - Combining Alpine with HTMX
  - Form validation and feedback
  - Modal and dropdown components
  - Real-time updates with Django Channels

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

### Alpine.js Fundamentals

#### Core Directives
```html
<!-- State -->
<div x-data="{ count: 0 }">
    <button @click="count++">Count: <span x-text="count"></span></button>
</div>

<!-- Show/Hide -->
<div x-data="{ open: false }">
    <button @click="open = !open">Toggle</button>
    <div x-show="open">Content</div>
    <template x-if="open">
        <div>Conditional content</div>
    </template>
</div>

<!-- Loop -->
<div x-data="{ items: [{id: 1, name: 'A'}, {id: 2, name: 'B'}] }">
    <template x-for="item in items" :key="item.id">
        <div x-text="item.name"></div>
    </template>
</div>

<!-- Bind attributes -->
<input x-data="{ disabled: true }" :disabled="disabled">

<!-- Two-way binding -->
<input x-data="{ text: '' }" x-model="text">
```

---

### Common UI Patterns

#### Dropdown Menu
```html
<div x-data="{ open: false }" class="relative">
    <button @click="open = !open" @click.outside="open = false">
        Menu
    </button>
    <div x-show="open" 
         x-transition:enter="transition ease-out duration-100"
         x-transition:enter-start="opacity-0 scale-90"
         x-transition:enter-end="opacity-100 scale-100"
         x-transition:leave="transition ease-in duration-75"
         x-transition:leave-start="opacity-100 scale-100"
         x-transition:leave-end="opacity-0 scale-90">
        <a href="#">Option 1</a>
        <a href="#">Option 2</a>
    </div>
</div>
```

#### Modal Dialog
```html
<div x-data="{ open: false }">
    <button @click="open = true">Open Modal</button>
    
    <div x-show="open" 
         x-trap.inert.noscroll="open"
         @keydown.escape.window="open = false"
         class="fixed inset-0 bg-black bg-opacity-50">
        <div @click.outside="open = false">
            <h2>Modal Title</h2>
            <p>Modal content...</p>
            <button @click="open = false">Close</button>
        </div>
    </div>
</div>
```

#### Tabs
```html
<div x-data="{ activeTab: 'tab1' }">
    <div class="flex">
        <button @click="activeTab = 'tab1'" 
                :class="{ 'active': activeTab === 'tab1' }">
            Tab 1
        </button>
        <button @click="activeTab = 'tab2'" 
                :class="{ 'active': activeTab === 'tab2' }">
            Tab 2
        </button>
    </div>
    
    <div x-show="activeTab === 'tab1'">Tab 1 content</div>
    <div x-show="activeTab === 'tab2'">Tab 2 content</div>
</div>
```

---

### Alpine.js + Django Integration

#### Form Validation
```html
<form x-data="{ 
        errors: {},
        async submitForm() {
            const formData = new FormData(this.$el);
            const response = await fetch(this.$el.action, {
                method: 'POST',
                body: formData,
                headers: {
                    'X-Requested-With': 'XMLHttpRequest'
                }
            });
            
            if (response.ok) {
                window.location.href = '/success/';
            } else {
                this.errors = await response.json();
            }
        }
    }" 
    action="/submit/" 
    method="POST"
    @submit.prevent="submitForm">
    {% csrf_token %}
    
    <input name="email" type="email" x-model="email">
    <div x-show="errors.email" x-text="errors.email[0]"></div>
    
    <button type="submit">Submit</button>
</form>
```

#### Fetch Data from Django API
```html
<div x-data="{ 
        items: [],
        loading: true,
        async init() {
            const response = await fetch('/api/items/');
            this.items = await response.json();
            this.loading = false;
        }
    }">
    <div x-show="loading">Loading...</div>
    <div x-show="!loading">
        <template x-for="item in items" :key="item.id">
            <div x-text="item.name"></div>
        </template>
    </div>
</div>
```

---

## 🐛 Errors, Fixes & Gotchas

### Common Alpine.js Issues

#### Component Not Initializing
**Context:** Alpine directives not working  
**Error message / symptom:** x-show, x-text not functioning  
**Root cause:** Alpine.js not loaded or x-data not properly scoped  
**Fix:**
```html
<!-- Ensure Alpine is loaded -->
<script defer src="https://cdn.jsdelivr.net/npm/alpinejs@3.x.x/dist/cdn.min.js"></script>

<!-- Check x-data scope -->
<div x-data="{ open: false }">
    <!-- Alpine works here -->
    <button @click="open = !open">Toggle</button>
    <div x-show="open">Content</div>
</div>

<!-- Outside x-data won't work -->
<button @click="open = !open">Won't work</button>
```
**Lesson:** Always verify Alpine.js script is loaded and x-data scope is correct

#### Flash of Unstyled Content
**Context:** Content visible before Alpine hides it  
**Error message / symptom:** Brief flash of x-show="false" content  
**Root cause:** Alpine loads after DOM renders  
**Fix:**
```html
<!-- Use x-cloak -->
<div x-data="{ open: false }">
    <div x-show="open" x-cloak>Content</div>
</div>

<!-- Add CSS -->
<style>
    [x-cloak] { display: none !important; }
</style>
```
**Lesson:** Always use x-cloak with x-show to prevent FOUC

---

## 🔗 Project Usage

### Current Projects Using Alpine.js

| Project | Purpose | Features Used | Notes |
|---------|---------|---------------|-------|
| [Project Name] | [Description] | [dropdowns, modals, etc.] | [Implementation notes] |
| | | | |

---

## 🔗 Related Notes

- [[Django]] - Django backend integration
- [[HTMX]] - Server-driven AJAX updates
- [Your Django Project] - Project-specific implementation notes

---

## 📈 Learning Progress

- [ ] Alpine.js fundamentals
- [ ] Core directives (x-data, x-show, x-for, x-model)
- [ ] Transitions and animations
- [ ] Form validation
- [ ] Fetch API integration
- [ ] Alpine + HTMX patterns
- [ ] Custom directives
- [ ] Alpine components

---

**Last Updated:** 2026-04-01
