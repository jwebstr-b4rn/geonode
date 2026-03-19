# GeoNode performance tuning for larger ISP deployments

If you are serving a reasonably large dataset and expect roughly 25 concurrent users, the default development-oriented settings in this repository are not enough. A realistic path to a **10x improvement** is usually possible with configuration alone; a true **100x improvement** normally requires a combination of architecture, cache, database, and dataset changes.

This checklist focuses on the fastest wins already exposed by this codebase.

## 1. Fix the biggest default bottlenecks first

### Disable Django debug mode

Run with:

```env
DEBUG=False
```

`DEBUG` defaults to `True` in `geonode/settings.py`, which is useful for development but adds overhead and should not be used in production. This is the first switch to verify. 【F:geonode/settings.py†L63-L63】

### Turn on shared caching instead of local in-process caches

Out of the box, GeoNode uses `LocMemCache` for the main caches, which means each Django worker keeps its own private cache. In a multi-process deployment that wastes RAM and reduces cache hit rate. Enable Memcached instead:

```env
MEMCACHED_ENABLED=True
MEMCACHED_LOCATION=memcached:11211
```

The settings file already supports this and switches `default` plus `services` caches to Memcached when `MEMCACHED_ENABLED=True`. 【F:geonode/settings.py†L339-L399】

### Make expensive background work asynchronous

A major hidden slowdown is that async signals are disabled by default:

```env
ASYNC_SIGNALS=True
CELERY_TASK_ALWAYS_EAGER=False
CELERY_TASK_EAGER_PROPAGATES=False
BROKER_URL=redis://redis:6379/0
CELERY_RESULT_BACKEND=redis://redis:6379/1
```

When `ASYNC_SIGNALS` is false, the code defaults Celery into eager mode, so work that should happen in the background can execute inline with the user request. For dataset publication, thumbnail generation, and similar workflows, enabling async processing usually gives one of the largest latency reductions for interactive users. 【F:geonode/settings.py†L1593-L1614】

### Reuse database connections

The default database connection age is `0`, which disables persistent connections:

```env
GEONODE_DB_CONN_MAX_AGE=60
GEONODE_DB_CONN_TOUT=5
```

Enabling connection reuse reduces connection churn noticeably under concurrent load. 【F:geonode/settings.py†L131-L147】

## 2. Trim search work if users do not need full-text on everything

GeoNode enables extended resource search by default:

```env
SEARCH_RESOURCES_EXTENDED=False
```

That setting defaults to `True`, which means broader search behavior. If your users mostly search by dataset title, provider, or a few known fields, disabling extended search can materially reduce query cost. 【F:geonode/settings.py†L2169-L2169】

You can also simplify metadata indexing if you maintain a custom deployment and do not need every field indexed. The built-in metadata index profiles are defined here. Narrower indexing lowers write amplification and can improve search/update performance on large catalogs. 【F:geonode/settings.py†L2120-L2132】

## 3. Stop overspending CPU on web workers

The provided `uwsgi.ini` is tuned to allow very large worker counts:

- `processes = 128`
- `cheaper = 8`
- `cheaper-initial = 16`
- `cheaper-step = 16`

For only ~25 concurrent users, that can be too many processes unless you have a very large machine. Too many Python workers often **slows the system down** because of context switching, memory pressure, and cache misses.

Start by sizing workers closer to your actual CPU cores, for example:

```ini
processes = 8
cheaper = 4
cheaper-initial = 4
cheaper-step = 2
```

Then load test and scale from there. The current defaults are here. 【F:uwsgi.ini†L24-L36】

## 4. Keep GeoServer and uploads from stealing request time

This codebase queues a lot of upload and GeoServer work onto Celery queues, including thumbnail generation and import/publish stages. Those queues are already defined in settings, so the fastest production setup is to keep a dedicated Celery worker running and, if needed, split upload-heavy queues from user-facing queues. 【F:geonode/settings.py†L1631-L1728】

If users are uploading large layers while others browse maps, isolate workers by queue so ingestion does not starve regular requests.

## 5. Check your deployment mode

The repository ships a production-style Docker Compose stack with dedicated services for:

- Django/uWSGI
- Celery
- Memcached
- Nginx
- GeoServer
- PostGIS
- Redis

Those services are already declared in `docker-compose.yml`. If you are running a simpler single-container or dev-like setup, moving to this split architecture can be one of the biggest improvements. 【F:docker-compose.yml†L1-L153】

## 6. The database is usually the real limiter

If the dataset is large, PostGIS tuning usually matters more than Python tuning.

Recommended checks:

1. Ensure you are using PostGIS, not SpatiaLite, in production. The default settings fall back to SpatiaLite for development only. 【F:geonode/settings.py†L99-L118】
2. Add or verify indexes on the fields your users actually filter and sort by.
3. Use `EXPLAIN ANALYZE` on the slowest catalog/search/map queries.
4. Increase PostgreSQL shared buffers, work memory, and effective cache size based on available RAM.
5. Separate the database onto fast SSD/NVMe storage.

## 7. Fastest practical action plan

If you need the quickest path to a much faster system, do these in order:

1. Set `DEBUG=False`. 【F:geonode/settings.py†L63-L63】
2. Enable Memcached with `MEMCACHED_ENABLED=True`. 【F:geonode/settings.py†L339-L399】
3. Enable async signals and make Celery truly asynchronous. 【F:geonode/settings.py†L1593-L1614】
4. Set `GEONODE_DB_CONN_MAX_AGE=60`. 【F:geonode/settings.py†L131-L147】
5. Reduce uWSGI worker counts to match CPU cores instead of allowing up to 128 processes. 【F:uwsgi.ini†L24-L36】
6. Disable extended search if users do not need broad full-text matching. 【F:geonode/settings.py†L2169-L2169】
7. Profile PostgreSQL with real slow queries before changing application code. 【F:geonode/settings.py†L99-L118】

## 8. What “100x faster” usually means in practice

For a deployment like an ISP internal/external data portal, “100x faster” is rarely one code change. It usually means:

- cache hits instead of repeated database work,
- background jobs moved off the request path,
- fewer but better-sized worker processes,
- smaller search/index scope,
- PostGIS indexes tuned for your real queries,
- map tiles or WMS responses cached at the GeoServer/Nginx layer.

If you want, the next step should be to measure the current slow path and optimize that exact path:

- slow catalogue/search page,
- slow map rendering,
- slow uploads/publication,
- slow permissions checks,
- or slow GeoServer/WMS requests.

That will let you target the highest-value 2–3 changes instead of guessing.
