---
tech: Redis
category: Backend
status: 🟢 Active
proficiency: ⭐⭐
summary: In-memory data store for caching, message broker, and real-time features
type: tech-entry
tags: [tech-kb, backend, redis, caching]
created: 2026-04-01
---

# Redis

> In-memory data store for caching, message broker, and real-time features in Django applications

**Category:** Backend | **Status:** 🟢 Active | **Level:** ⭐⭐

---

## 📚 Study Notes & Courses

### Redis Course Notes
- **Source:** [Course Name/Platform]
- **Started:** YYYY-MM-DD
- **Completed:** 
- **Key takeaways:**
  - Data structures (strings, hashes, lists, sets, sorted sets)
  - Pub/Sub messaging
  - Redis as cache vs message broker
  - Persistence options (RDB, AOF)

### Django + Redis Integration
- **Source:** [Course Name/Platform]
- **Started:** YYYY-MM-DD
- **Completed:** 
- **Key takeaways:**
  - Django cache backend configuration
  - Celery with Redis broker
  - Channels for WebSockets
  - Session storage with Redis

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

### Redis Basics

#### Common Commands
```bash
# Connect to Redis CLI
redis-cli

# Set and get values
SET key value
GET key

# Set with expiration (seconds)
SET key value EX 3600

# Check if key exists
EXISTS key

# Delete key
DEL key

# List all keys
KEYS *

# Get key TTL (time to live)
TTL key
```

#### Data Structures
```bash
# Hashes
HSET user:1 name "John" email "john@example.com"
HGET user:1 name
HGETALL user:1

# Lists
LPUSH tasks "task1" "task2" "task3"
LRANGE tasks 0 -1
RPOP tasks

# Sets
SADD tags "python" "django" "redis"
SMEMBERS tags
SISMEMBER tags "python"

# Sorted Sets
ZADD leaderboard 100 "player1" 200 "player2"
ZRANGE leaderboard 0 -1 WITHSCORES
```

---

### Django + Redis Integration

#### Cache Configuration
```python
# settings.py
CACHES = {
    "default": {
        "BACKEND": "django.core.cache.backends.redis.RedisCache",
        "LOCATION": "redis://127.0.0.1:6379/1",
    }
}

# Cache with password
CACHES = {
    "default": {
        "BACKEND": "django.core.cache.backends.redis.RedisCache",
        "LOCATION": "redis://:password@127.0.0.1:6379/1",
    }
}
```

#### Using Cache in Views
```python
from django.core.cache import cache

def my_view(request):
    # Try to get from cache
    data = cache.get('my_key')
    
    if data is None:
        # Cache miss - compute data
        data = expensive_computation()
        # Cache for 15 minutes
        cache.set('my_key', data, 60 * 15)
    
    return render(request, 'template.html', {'data': data})

# Cache entire view
from django.views.decorators.cache import cache_page

@cache_page(60 * 15)  # 15 minutes
def cached_view(request):
    return render(request, 'template.html')

# Template fragment caching
{% load cache %}
{% cache 500 sidebar %}
    ... sidebar content ...
{% endcache %}
```

---

### Redis as Celery Broker

#### Celery Configuration
```python
# settings.py
CELERY_BROKER_URL = 'redis://127.0.0.1:6379/0'
CELERY_RESULT_BACKEND = 'redis://127.0.0.1:6379/0'
CELERY_ACCEPT_CONTENT = ['json']
CELERY_TASK_SERIALIZER = 'json'
CELERY_RESULT_SERIALIZER = 'json'
CELERY_TIMEZONE = 'UTC'
```

#### Running Celery with Redis
```bash
# Start Celery worker
celery -A myproject worker --loglevel=info

# Start Celery beat (scheduled tasks)
celery -A myproject beat --loglevel=info

# Monitor with Flower
celery -A myproject flower
```

---

### Django Channels + Redis

#### Channels Configuration
```python
# settings.py
ASGI_APPLICATION = 'myproject.asgi.application'

CHANNEL_LAYERS = {
    "default": {
        "BACKEND": "channels_redis.core.RedisChannelLayer",
        "CONFIG": {
            "hosts": [("127.0.0.1", 6379)],
        },
    },
}
```

#### WebSocket Consumer
```python
# consumers.py
import json
from channels.generic.websocket import AsyncWebsocketConsumer

class ChatConsumer(AsyncWebsocketConsumer):
    async def connect(self):
        self.room_name = self.scope['url_route']['kwargs']['room_name']
        self.room_group_name = f'chat_{self.room_name}'
        
        # Join room group
        await self.channel_layer.group_add(
            self.room_group_name,
            self.channel_name
        )
        await self.accept()
    
    async def disconnect(self, close_code):
        # Leave room group
        await self.channel_layer.group_discard(
            self.room_group_name,
            self.channel_name
        )
    
    async def receive(self, text_data):
        text_data_json = json.loads(text_data)
        message = text_data_json['message']
        
        # Send message to room group
        await self.channel_layer.group_send(
            self.room_group_name,
            {
                'type': 'chat_message',
                'message': message
            }
        )
    
    async def chat_message(self, event):
        message = event['message']
        await self.send(text_data=json.dumps({
            'message': message
        }))
```

---

## 🐛 Errors, Fixes & Gotchas

### Common Redis Issues

#### Connection Refused
**Context:** Django cannot connect to Redis  
**Error message / symptom:**
```
redis.exceptions.ConnectionError: Error 111 connecting to 127.0.0.1:6379. Connection refused.
```
**Root cause:** Redis service not running  
**Fix:**
```bash
# Check Redis status
sudo systemctl status redis

# Start Redis
sudo systemctl start redis

# Test connection
redis-cli ping
# Should return: PONG
```
**Lesson:** Always verify Redis is running before debugging application issues

#### Memory Issues
**Context:** Redis using too much memory  
**Error message / symptom:**
```
OOM command not allowed when used memory > 'maxmemory'
```
**Root cause:** Redis reached maxmemory limit  
**Fix:**
```bash
# Check memory usage
redis-cli INFO memory

# Set maxmemory and eviction policy
redis-cli CONFIG SET maxmemory 256mb
redis-cli CONFIG SET maxmemory-policy allkeys-lru

# Or in redis.conf
maxmemory 256mb
maxmemory-policy allkeys-lru
```
**Lesson:** Configure maxmemory and eviction policy for production

#### Cache Not Invalidating
**Context:** Stale data showing in Django  
**Error message / symptom:** Old data persists after updates  
**Root cause:** Cache keys not being invalidated properly  
**Fix:**
```python
# Manual cache invalidation
from django.core.cache import cache

def update_object(obj):
    obj.save()
    # Invalidate related cache keys
    cache.delete(f'object_{obj.id}')
    cache.delete('object_list')

# Use cache versioning
def get_cached_data(obj_id):
    version = cache.get(f'version_{obj_id}', 1)
    cache_key = f'object_{obj_id}_v{version}'
    return cache.get(cache_key)
```
**Lesson:** Plan cache invalidation strategy from the start

---

## 🔗 Project Usage

### Current Projects Using Redis

| Project | Purpose | Features | Configuration |
|---------|---------|----------|---------------|
| [Project Name] | Cache, Celery, Channels | [Features used] | [Railway Redis URL] |
| | | | |

### Railway Redis Setup
```bash
# Railway provides Redis URL in environment variables
# REDIS_URL=redis://default:password@host:port

# In Django settings.py
import os
REDIS_URL = os.getenv('REDIS_URL', 'redis://127.0.0.1:6379/0')

CACHES = {
    "default": {
        "BACKEND": "django.core.cache.backends.redis.RedisCache",
        "LOCATION": REDIS_URL,
    }
}
```

---

## 🔗 Related Notes

- [[Django]] - Django integration
- [[03🧰 KnowledgeBase/PostgreSQL/PostgreSQL]] - Database backend
- [Your Django Project] - Project-specific implementation notes

---

## 📈 Learning Progress

- [ ] Redis fundamentals
- [ ] Data structures
- [ ] Django cache integration
- [ ] Celery message broker
- [ ] Django Channels
- [ ] Pub/Sub patterns
- [ ] Performance optimization

---

**Last Updated:** 2026-04-01
