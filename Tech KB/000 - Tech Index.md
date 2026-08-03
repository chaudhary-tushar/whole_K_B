---
tags: [index, tech-kb]
---

Master index of all technologies tracked in this vault.

## ⚙️ Backend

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

## 🎨 Frontend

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

## 🖥 System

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

## 🔭 Future / Research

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

## 🗂 Full Index

```dataview
TABLE WITHOUT ID
	link(file.link, tech) AS "Technology",
	category AS "Category",
	status AS "Status",
	proficiency AS "Level",
	summary AS "Summary"
FROM "Tech KB"
WHERE type = "tech-entry"
SORT category ASC, tech ASC
```
