---
category: Research
type: study-category
tags: [study, research]
---

# Research Study

[[06📓 Study/📓Study Notes|← Study DB]]

```dataview
TABLE WITHOUT ID
  link(file.link, tech) AS "Technology",
  length(filter(file.tags, (t) => t = "course")) AS "Courses"
FROM "06📓 Study/Research"
WHERE type = "study-index"
SORT tech ASC
```
