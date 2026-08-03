---
tags: [tech-kb, system]
---

```dataview
TABLE WITHOUT ID
	link(file.link, tech) AS "Technology",
	status AS "Status",
	proficiency AS "Level",
	summary AS "Summary"
FROM "Tech KB"
WHERE type = "tech-entry" AND category = "System"
SORT status ASC
```

### What goes here

OS tooling, containers, CI/CD, cloud providers, infrastructure, networking, and shell/scripting tools.

### Naming convention

Notes go in `Tech KB/System/TechName.md`. Run the Templater template on creation.

### Quick add

`Cmd/Ctrl + P` → `Templater: Create new note from template`
