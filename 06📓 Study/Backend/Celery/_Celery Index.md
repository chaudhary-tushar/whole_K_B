---
tech: Celery
category: Backend
type: study-index
tags: [study, backend, celery]
---

# Celery ⭐

> Distributed task queue for running background jobs — emails, image processing, scheduled reports.

[[06📓 Study/📓Study Notes|← Study DB]] | [[06📓 Study/Backend/_Backend Overview|Backend]]

**Why MVP?** Any task that can block an HTTP response (emails, webhooks, heavy processing) should be offloaded to Celery. Uses Redis (already in your stack) as broker.

---

## Courses & Resources

| Course | Platform | Started | Completed | Status |
|--------|----------|---------|-----------|--------|
|  |  |  |  | 🔄 |

---

## Course Notes

```dataview
LIST
FROM "06📓 Study/Backend/Celery"
WHERE file.name != "_Celery Index"
SORT file.ctime DESC
```

---

## Learning Progress

- [ ] Celery + Django setup
- [ ] Defining tasks with `@shared_task`
- [ ] Calling tasks (`delay()`, `apply_async()`)
- [ ] Task results & states
- [ ] Redis as broker & result backend
- [ ] Periodic tasks with Celery Beat
- [ ] Retry logic & error handling
- [ ] Monitoring with Flower
- [ ] Railway deployment with worker process
