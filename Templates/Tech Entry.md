<%*
const tech = await tp.system.prompt("Technology name", "", true);
const techName = tech.trim();
if (!techName) throw new Error("Technology name is required.");

const categoryOptions = ["Backend", "Frontend", "System", "Future"];
const category = await tp.system.suggester(
  categoryOptions,
  categoryOptions,
  true,
  "Select category"
);

const statusOptions = ["🟢 Active", "🟡 Learning", "🔵 Researching", "🔴 Deprecated"];
const status = await tp.system.suggester(
  statusOptions,
  statusOptions,
  true,
  "Select status"
);

const proficiencyOptions = ["⭐ Beginner", "⭐⭐ Intermediate", "⭐⭐⭐ Advanced"];
const proficiency = await tp.system.suggester(
  proficiencyOptions,
  proficiencyOptions,
  true,
  "Select proficiency"
);

const summary = await tp.system.prompt("One-line summary (no period)", "", true);
const proficiencyValue = proficiency.includes("⭐⭐⭐") ? "⭐⭐⭐" : proficiency.includes("⭐⭐") ? "⭐⭐" : "⭐";

await tp.file.rename(techName);
%>
---
tech: <% techName %>
category: <% category %>
status: <% status %>
proficiency: <% proficiencyValue %>
summary: <% summary %>
type: tech-entry
tags: [tech-kb, <% category.toLowerCase() %>]
created: <% tp.date.now("YYYY-MM-DD") %>
---

# <% techName %>

> <% summary %>

**Category:** <% category %> | **Status:** <% status %> | **Level:** <% proficiencyValue %>

---

## 📚 Study Notes & Courses

<!-- One heading per resource. Include source, dates, and key takeaways. -->

### [Course / Book Title]
- **Source:** 
- **Started:** 
- **Completed:** 
- **Key takeaways:**
  - 

---

## ⚡ Quick Tips

<!-- Bite-sized knowledge captured from videos or shorts. Date each entry. -->

| Date | Source | Tip |
|------|--------|-----|
| <% tp.date.now("YYYY-MM-DD") %> |  |  |

---

## 🐛 Errors, Fixes & Gotchas

<!-- Paste the error, describe the cause, and record the fix. -->

### [Error or Issue Title]
**Context:**  
**Error message / symptom:**  
```
paste error here
```
**Root cause:**  
**Fix:**  
**Lesson:**  

---

## 🔗 Related Notes

- 
