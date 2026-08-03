---
tech: Railway
category: DevOps
status: 🟢 Active
proficiency: ⭐⭐
summary: Cloud platform for deploying Django apps with managed PostgreSQL and Redis
type: tech-entry
tags: [tech-kb, devops, railway, deployment, hosting]
created: 2026-04-01
---

# Railway

> Cloud platform for deploying Django applications with managed PostgreSQL and Redis services

**Category:** DevOps | **Status:** 🟢 Active | **Level:** ⭐⭐

---

## 📚 Study Notes & Courses

### Railway Deployment Course Notes
- **Source:** [Course Name/Platform]
- **Started:** YYYY-MM-DD
- **Completed:** 
- **Key takeaways:**
  - Connecting GitHub repo for auto-deploy
  - Environment variables configuration
  - PostgreSQL and Redis service setup
  - Custom domains and SSL

### Django Deployment Best Practices
- **Source:** [Course Name/Platform]
- **Started:** YYYY-MM-DD
- **Completed:** 
- **Key takeaways:**
  - Production settings separation
  - Static and media files handling
  - Gunicorn configuration
  - Security settings (DEBUG, ALLOWED_HOSTS, CSRF)

---

## 🎬 YouTube Notes

| Date | Video Title | Channel | Key Takeaways |
|------|-------------|---------|---------------|
| YYYY-MM-DD | [Video Title] | [Channel] | - Key point 1<br>- Key point 2 |
| | | | |

### Detailed YouTube Notes

#### [Video Title] - [Channel]
**Watched:** YYYY-MM-DD  
**Link:** [URL]

**Summary:**


**Key Concepts:**
- 

**Code Examples:**
```bash
# Example from video

```

---

## 🧰 Knowledge Base

### Railway Setup

#### Initial Project Setup
```bash
# Install Railway CLI
npm i -g @railway/cli

# Login to Railway
railway login

# Initialize project
railway init

# Link existing project
railway link
```

#### Project Structure for Railway
```
myproject/
├── myproject/
│   ├── settings/
│   │   ├── base.py
│   │   ├── development.py
│   │   └── production.py
│   ├── urls.py
│   └── wsgi.py
├── static/
├── media/
├── requirements.txt
├── Procfile
├── runtime.txt
└── manage.py
```

---

### Django Configuration for Railway

#### Production Settings
```python
# settings/production.py
import os
from .base import *

# Security
DEBUG = False
SECRET_KEY = os.getenv('SECRET_KEY')
ALLOWED_HOSTS = os.getenv('ALLOWED_HOSTS', '').split(',')

# Database (Railway PostgreSQL)
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql',
        'NAME': os.getenv('PGDATABASE'),
        'USER': os.getenv('PGUSER'),
        'PASSWORD': os.getenv('PGPASSWORD'),
        'HOST': os.getenv('PGHOST'),
        'PORT': os.getenv('PGPORT', '5432'),
        'OPTIONS': {
            'sslmode': 'require',
        },
    }
}

# Redis Cache (Railway Redis)
CACHES = {
    "default": {
        "BACKEND": "django.core.cache.backends.redis.RedisCache",
        "LOCATION": os.getenv('REDIS_URL'),
    }
}

# Static files
STATIC_URL = '/static/'
STATIC_ROOT = BASE_DIR / 'staticfiles'
STATICFILES_STORAGE = 'whitenoise.storage.CompressedManifestStaticFilesStorage'

# Media files (use external storage like S3 or Cloudinary)
MEDIA_URL = '/media/'
MEDIA_ROOT = BASE_DIR / 'media'

# Security
SECURE_SSL_REDIRECT = True
SESSION_COOKIE_SECURE = True
CSRF_COOKIE_SECURE = True
SECURE_BROWSER_XSS_FILTER = True
SECURE_CONTENT_TYPE_NOSNIFF = True
X_FRAME_OPTIONS = 'DENY'
SECURE_HSTS_SECONDS = 31536000
SECURE_HSTS_INCLUDE_SUBDOMAINS = True
SECURE_HSTS_PRELOAD = True
```

#### Requirements
```txt
# requirements.txt
Django==5.0.x
gunicorn
psycopg2-binary
redis
whitenoise
django-environ
Pillow
```

#### Procfile
```txt
web: gunicorn myproject.wsgi --log-file -
worker: celery -A myproject worker --loglevel=info
beat: celery -A myproject beat --loglevel=info
```

#### Runtime
```txt
# runtime.txt
python-3.12.1
```

---

### Railway Environment Variables

#### Required Variables
| Variable | Purpose | Example |
|----------|---------|---------|
| `SECRET_KEY` | Django secret key | `your-secret-key-here` |
| `ALLOWED_HOSTS` | Allowed hostnames | `yourapp.railway.app,yourdomain.com` |
| `DEBUG` | Debug mode | `False` |
| `DATABASE_URL` | Railway auto-injects | `postgresql://...` |
| `REDIS_URL` | Railway auto-injects | `redis://...` |

#### Railway Auto-Injected Variables
Railway automatically injects these variables for connected services:
- **PostgreSQL:** `PGHOST`, `PGPORT`, `PGUSER`, `PGPASSWORD`, `PGDATABASE`, `DATABASE_URL`
- **Redis:** `REDISHOST`, `REDISPORT`, `REDISUSER`, `REDISPASSWORD`, `REDIS_URL`

---

### Deployment Workflow

#### Deploy via GitHub
1. Connect GitHub repo to Railway
2. Add PostgreSQL service
3. Add Redis service (optional)
4. Configure environment variables
5. Railway auto-deploys on push to main branch

#### Deploy via CLI
```bash
# Deploy current branch
railway up

# Deploy with logs
railway up --detach

# View deployment logs
railway logs

# Open deployed app
railway open
```

---

### Static Files with Whitenoise

#### Configuration
```python
# settings/production.py
MIDDLEWARE = [
    'django.middleware.security.SecurityMiddleware',
    'whitenoise.middleware.WhiteNoiseMiddleware',  # Add after SecurityMiddleware
    # ... other middleware
]

STATICFILES_STORAGE = 'whitenoise.storage.CompressedManifestStaticFilesStorage'
```

#### Collect Static Files
```bash
# Run during deployment
python manage.py collectstatic --noinput
```

---

## 🐛 Errors, Fixes & Gotchas

### Common Railway Issues

#### Build Fails
**Context:** Deployment build fails  
**Error message / symptom:**
```
ERROR: Could not find a version that satisfies the requirement package-name
```
**Root cause:** Missing or incorrect requirements.txt  
**Fix:**
```bash
# Freeze exact dependencies
pip freeze > requirements.txt

# Or use pip-compile for better dependency management
pip-compile requirements.in
```
**Lesson:** Always pin dependency versions

#### Database Connection Fails
**Context:** Django cannot connect to Railway PostgreSQL  
**Error message / symptom:**
```
psycopg2.OperationalError: connection to server at "..." timed out
```
**Root cause:** Wrong database credentials or SSL not configured  
**Fix:**
```python
# Ensure SSL is enabled
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql',
        # ... other settings
        'OPTIONS': {
            'sslmode': 'require',
        },
    }
}
```
**Lesson:** Railway PostgreSQL requires SSL connections

#### Static Files 404
**Context:** CSS/JS not loading after deployment  
**Error message / symptom:** 404 errors on /static/ URLs  
**Root cause:** Whitenoise not configured or collectstatic not run  
**Fix:**
```python
# Add Whitenoise to middleware
MIDDLEWARE = [
    'django.middleware.security.SecurityMiddleware',
    'whitenoise.middleware.WhiteNoiseMiddleware',
    # ...
]

# Run collectstatic
python manage.py collectstatic --noinput
```
**Lesson:** Configure Whitenoise before first deployment

---

## 🔗 Project Usage

### Current Projects on Railway

| Project | URL | Services | Status |
|---------|-----|----------|--------|
| [Project Name] | [Railway URL] | PostgreSQL, Redis | [Active/Development] |
| | | | |

### Deployment Checklist
- [ ] Production settings configured
- [ ] Environment variables set in Railway
- [ ] PostgreSQL service added
- [ ] Redis service added (if needed)
- [ ] requirements.txt updated
- [ ] Procfile configured
- [ ] Whitenoise for static files
- [ ] DEBUG=False
- [ ] ALLOWED_HOSTS configured
- [ ] Migrations run
- [ ] Superuser created
- [ ] Custom domain added (optional)
- [ ] SSL certificate active

---

## 🔗 Related Notes

- [[Django]] - Django application
- [[03🧰 KnowledgeBase/PostgreSQL/PostgreSQL]] - Railway PostgreSQL database
- [[Redis]] - Railway Redis cache
- [Your Django Project] - Project-specific deployment notes

---

## 📈 Learning Progress

- [ ] Railway basics
- [ ] Environment variables
- [ ] PostgreSQL setup
- [ ] Redis setup
- [ ] Django production settings
- [ ] Whitenoise configuration
- [ ] Celery deployment
- [ ] Custom domains
- [ ] Monitoring and logs

---

**Last Updated:** 2026-04-01
