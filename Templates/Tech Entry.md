<%*
const tech = await tp.system.suggester("Technology name", [""]);
const category = await tp.system.suggester("Category", ["Backend", "Frontend", "System", "Future"]);
const status = await tp.system.suggester("Status", ["🟢 Active", "🟡 Learning", "🔵 Researching", "🔴 Deprecated"]);
const proficiency = await tp.system.suggester("Proficiency", ["⭐ Beginner", "⭐⭐ Intermediate", "⭐⭐⭐ Advanced"]);
const summary = await tp.system.prompt("One-line summary (no period)");

const proficiencyValue = proficiency.includes("⭐⭐⭐") ? "⭐⭐⭐" : proficiency.includes("⭐⭐") ? "⭐⭐" : "⭐";

await tp.file.rename(tech);
%>
---
tech: <% tech %>
category: <% category %>
status: <% status %>
proficiency: <% proficiencyValue %>
summary: <% summary %>
type: tech-entry
tags: [tech-kb, <% category.toLowerCase() %>]
created: <% tp.date.now("YYYY-MM-DD") %>
---

# <% tech %>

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
