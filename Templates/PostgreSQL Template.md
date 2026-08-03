---
tech: PostgreSQL
category: Database
status: 🟢 Active
proficiency: ⭐⭐
summary: PostgreSQL relational database with PostGIS spatial extensions
type: tech-entry
tags: [tech-kb, database, postgresql, postgis]
created: 2026-04-01
---

# PostgreSQL

> PostgreSQL relational database with PostGIS spatial extensions for spatial data management

**Category:** Database | **Status:** 🟢 Active | **Level:** ⭐⭐

---

## 📚 Study Notes & Courses

### PostgreSQL Course Notes
- **Source:** [Course Name/Platform]
- **Started:** YYYY-MM-DD
- **Completed:** 
- **Key takeaways:**
  - Basic SQL queries and joins
  - Indexes and query optimization
  - Transactions and ACID properties
  - User roles and permissions

### PostGIS Course Notes
- **Source:** [Course Name/Platform]
- **Started:** YYYY-MM-DD
- **Completed:** 
- **Key takeaways:**
  - Spatial data types (geometry, geography)
  - Spatial indexes (GiST)
  - Common functions (ST_Distance, ST_Intersects, ST_Buffer)
  - Coordinate reference systems (SRID)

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
```sql
-- Example from video

```

---

## 🧰 Knowledge Base

### PostgreSQL Basics

#### Common Queries
```sql
-- List all tables
SELECT table_name FROM information_schema.tables WHERE table_schema = 'public';

-- Show table structure
\d table_name

-- Explain query performance
EXPLAIN ANALYZE SELECT * FROM table_name WHERE condition;
```

#### Indexes
```sql
-- Create standard index
CREATE INDEX idx_column ON table_name(column);

-- Create composite index
CREATE INDEX idx_composite ON table_name(column1, column2);

-- Create partial index
CREATE INDEX idx_partial ON table_name(column) WHERE condition;
```

---

### PostGIS Spatial Operations

#### Common Spatial Functions
```sql
-- Distance between two geometries (in meters)
SELECT ST_Distance(geom1, geom2) FROM table_name;

-- Check if geometries intersect
SELECT ST_Intersects(geom1, geom2) FROM table_name;

-- Create buffer around geometry
SELECT ST_Buffer(geom, distance_in_meters) FROM table_name;

-- Get area of polygon (in square meters)
SELECT ST_Area(geom::geography) FROM table_name;

-- Get length of linestring (in meters)
SELECT ST_Length(geom::geography) FROM table_name;
```

#### Spatial Queries
```sql
-- Find all points within distance of a location
SELECT * FROM locations 
WHERE ST_DWithin(
    geom::geography, 
    ST_SetSRID(ST_MakePoint(lon, lat), 4326)::geography, 
    distance_in_meters
);

-- Find overlapping polygons
SELECT a.*, b.* 
FROM polygons_a a, polygons_b b 
WHERE ST_Intersects(a.geom, b.geom);

-- Spatial join - find points in polygons
SELECT p.*, poly.name 
FROM points p 
JOIN polygons poly ON ST_Within(p.geom, poly.geom);
```

#### PostGIS Setup
```sql
-- Enable PostGIS extension
CREATE EXTENSION IF NOT EXISTS postgis;

-- Enable PostGIS Topology (optional)
CREATE EXTENSION IF NOT EXISTS postgis_topology;

-- Check PostGIS version
SELECT PostGIS_Version();

-- Add geometry column to existing table
SELECT AddGeometryColumn('schema_name', 'table_name', 'column_name', srid, 'type', dimension);

-- Create spatial index
CREATE INDEX idx_spatial ON table_name USING GIST(geom);
```

---

## 🐛 Errors, Fixes & Gotchas

### Common PostgreSQL Issues

#### Connection Issues
**Context:** Django application cannot connect to PostgreSQL  
**Error message / symptom:**
```
psycopg2.OperationalError: could not connect to server: Connection refused
```
**Root cause:** PostgreSQL service not running or wrong port  
**Fix:**
```bash
# Check if PostgreSQL is running
sudo systemctl status postgresql

# Restart PostgreSQL
sudo systemctl restart postgresql

# Check listening port
sudo netstat -plnt | grep 5432
```
**Lesson:** Always verify PostgreSQL service status and port configuration

#### Permission Denied
**Context:** User cannot access table  
**Error message / symptom:**
```
permission denied for table table_name
```
**Root cause:** Missing GRANT permissions  
**Fix:**
```sql
GRANT ALL PRIVILEGES ON TABLE table_name TO username;
GRANT ALL PRIVILEGES ON SEQUENCE sequence_name TO username;
```
**Lesson:** Remember to grant permissions on sequences for auto-increment fields

---

### PostGIS Specific Issues

#### SRID Mismatch
**Context:** Spatial operation fails with SRID error  
**Error message / symptom:**
```
ST_Intersects: Operation on mixed SRID geometries
```
**Root cause:** Geometries have different coordinate reference systems  
**Fix:**
```sql
-- Transform geometry to match SRID
SELECT ST_Intersects(
    ST_Transform(geom1, target_srid), 
    geom2
);

-- Or set SRID if unknown
SELECT ST_SetSRID(geom, 4326);
```
**Lesson:** Always ensure geometries use the same SRID before spatial operations

#### Slow Spatial Queries
**Context:** Spatial queries running slowly  
**Error message / symptom:** Queries take seconds/minutes instead of milliseconds  
**Root cause:** Missing spatial index  
**Fix:**
```sql
-- Create GiST spatial index
CREATE INDEX idx_spatial ON table_name USING GIST(geom);

-- Update statistics
ANALYZE table_name;
```
**Lesson:** Always create spatial indexes on geometry columns used in queries

#### Invalid Geometry
**Context:** Spatial function fails on certain rows  
**Error message / symptom:**
```
GEOSGeometry: TopologyException: side location conflict
```
**Root cause:** Corrupted or invalid geometry data  
**Fix:**
```sql
-- Find invalid geometries
SELECT id, geom FROM table_name WHERE NOT ST_IsValid(geom);

-- Fix invalid geometries
UPDATE table_name 
SET geom = ST_MakeValid(geom) 
WHERE NOT ST_IsValid(geom);
```
**Lesson:** Validate geometries after import or complex operations

---

## 🔗 Django Integration

### Django Models with PostGIS

#### Basic GeoDjango Model
```python
from django.contrib.gis.db import models

class Location(models.Model):
    name = models.CharField(max_length=100)
    point = models.PointField(srid=4326)
    polygon = models.PolygonField(null=True, blank=True)
    
    def __str__(self):
        return self.name
```

#### Spatial Queries in Django
```python
from django.contrib.gis.db.models.functions import Distance
from django.contrib.gis.geos import Point

# Find locations within distance
reference_point = Point(lon, lat, srid=4326)
locations = Location.objects.annotate(
    distance=Distance('point', reference_point)
).filter(point__distance_lte=(reference_point, distance_in_meters)).order_by('distance')

# Find locations that intersect with polygon
locations = Location.objects.filter(point__within=polygon)

# Find overlapping polygons
overlapping = Location.objects.filter(polygon__intersects=other_polygon)
```

#### Django Admin with Map Widget
```python
from django.contrib.gis import admin
from .models import Location

@admin.register(Location)
class LocationAdmin(admin.OSMGeoAdmin):
    list_display = ['name', 'point']
    search_fields = ['name']
```

---

## 📊 Project Usage

### Current Projects Using PostgreSQL

| Project | Purpose | Tables | PostGIS Features |
|---------|---------|--------|------------------|
| [Project Name] | [Description] | [Key tables] | [Spatial features used] |
| | | | |

### Database Schema Notes

#### Key Tables
```sql
-- Example table structure
CREATE TABLE locations (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    geom GEOMETRY(Point, 4326) NOT NULL,
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);

-- Create spatial index
CREATE INDEX idx_locations_geom ON locations USING GIST(geom);
```

### Backup & Migration
```bash
# Backup PostgreSQL database
pg_dump -U username database_name > backup.sql

# Backup with PostGIS data (preserve binary format)
pg_dump -U username -Fc database_name > backup.dump

# Restore
psql -U username database_name < backup.sql

# Or for dump format
pg_restore -U username -d database_name backup.dump
```

---

## 🔗 Related Notes

- [[Django]] - Django ORM integration
- [[Django REST Framework]] - API endpoints for spatial data
- [Your Django Project] - Project-specific implementation notes
- [PostgreSQL Course Notes] - Detailed course summaries
- [PostGIS Tutorial Notes] - Tutorial walkthroughs

---

## 📈 Learning Progress

- [ ] PostgreSQL fundamentals
- [ ] Query optimization
- [ ] PostGIS basics
- [ ] Spatial queries
- [ ] Django + PostGIS integration
- [ ] Advanced spatial analysis
- [ ] Performance tuning

---

**Last Updated:** 2026-04-01
