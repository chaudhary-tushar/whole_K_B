---
tags: [tech-kb, frontend]
---

```dataview
TABLE WITHOUT ID
	link(file.link, tech) AS "Technology",
	status AS "Status",
	proficiency AS "Level",
	summary AS "Summary"
FROM "Tech KB"
WHERE type = "tech-entry" AND category = "Frontend"
SORT status ASC
```

### What goes here

Frameworks, UI libraries, state managers, build tools, CSS systems, and testing tools.

### Naming convention

Notes go in `Tech KB/Frontend/TechName.md`. Run the Templater template on creation.

### Quick add

`Cmd/Ctrl + P` → `Templater: Create new note from template`
