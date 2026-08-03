---
category: Backend
type: study-category
tags: [study, backend]
---

# Backend Study

[[06📓 Study/📓Study Notes|← Study DB]]

```dataview
TABLE WITHOUT ID
  link(file.link, tech) AS "Technology",
  length(filter(file.tags, (t) => t = "course")) AS "Courses"
FROM "06📓 Study/Backend"
WHERE type = "study-index"
SORT tech ASC
```
