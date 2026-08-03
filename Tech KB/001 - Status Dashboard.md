---
tags: [dashboard, tech-kb]
---

## 📊 Overview

```dataview
TABLE WITHOUT ID
	rows AS "Status",
	length(rows) AS "Count"
FROM "Tech KB"
WHERE type = "tech-entry"
GROUP BY status
```

## 🟢 Currently Active

```dataview
TABLE WITHOUT ID
	link(file.link, tech) AS "Technology",
	category AS "Category",
	proficiency AS "Level",
	summary AS "Summary"
FROM "Tech KB"
WHERE type = "tech-entry" AND contains(status, "Active")
SORT category ASC
```

## 🟡 Currently Learning

```dataview
TABLE WITHOUT ID
	link(file.link, tech) AS "Technology",
	category AS "Category",
	proficiency AS "Level",
	summary AS "Summary"
FROM "Tech KB"
WHERE type = "tech-entry" AND contains(status, "Learning")
SORT category ASC
```

## 🔵 On The Radar

```dataview
TABLE WITHOUT ID
	link(file.link, tech) AS "Technology",
	category AS "Category",
	proficiency AS "Level",
	summary AS "Summary"
FROM "Tech KB"
WHERE type = "tech-entry" AND contains(status, "Researching")
SORT category ASC
```

## 🔴 Deprecated / Dropped

```dataview
TABLE WITHOUT ID
	link(file.link, tech) AS "Technology",
	category AS "Category",
	proficiency AS "Level",
	summary AS "Summary"
FROM "Tech KB"
WHERE type = "tech-entry" AND contains(status, "Deprecated")
SORT category ASC
```
