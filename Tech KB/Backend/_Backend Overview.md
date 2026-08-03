---
tags: [tech-kb, backend]
---

```dataview
TABLE WITHOUT ID
	link(file.link, tech) AS "Technology",
	status AS "Status",
	proficiency AS "Level",
	summary AS "Summary"
FROM "Tech KB"
WHERE type = "tech-entry" AND category = "Backend"
SORT status ASC
```

### What goes here

Databases, APIs, runtimes, ORMs, auth systems, message queues, and caches.

### Naming convention

Notes go in `Tech KB/Backend/TechName.md`. Run the Templater template on creation.

### Quick add

`Cmd/Ctrl + P` → `Templater: Create new note from template`
