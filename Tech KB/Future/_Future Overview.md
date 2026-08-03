---
tags: [tech-kb, future]
---

```dataview
TABLE WITHOUT ID
	link(file.link, tech) AS "Technology",
	status AS "Status",
	proficiency AS "Level",
	summary AS "Summary"
FROM "Tech KB"
WHERE type = "tech-entry" AND category = "Future"
SORT status ASC
```

### What goes here

Technologies being researched, evaluated, or on the learning roadmap — not yet in active use.

### Naming convention

Notes go in `Tech KB/Future/TechName.md`. Run the Templater template on creation.

### Quick add

`Cmd/Ctrl + P` → `Templater: Create new note from template`
