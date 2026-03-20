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

## 9. Why it can still be slow even after all the obvious tuning

If you do **all** of the checklist above and it is still noticeably slow, the remaining bottleneck is usually one of these:

### A. Permission filtering on large catalogs

A lot of GeoNode request paths ask django-guardian for the set of objects a user can see, then filter the main queryset against that permission set. You can see this pattern in the security registry, base autocomplete, and API views. On a large catalog, object-level permissions can become one of the most expensive parts of list/search requests. 【F:geonode/security/registry.py†L255-L320】【F:geonode/security/registry.py†L372-L390】【F:geonode/base/views.py†L187-L202】【F:geonode/base/api/views.py†L309-L336】

Why this matters:

- every visible-resource query has to consider object permissions,
- permission changes can invalidate caches,
- and anonymous/public access can still involve large permission sets.

There is permission caching in the code, but when permissions are cleared globally it wipes the whole default cache, so frequent permission churn can reduce cache effectiveness. 【F:geonode/security/registry.py†L244-L249】【F:geonode/security/registry.py†L465-L470】

### B. Too many public/default permissions to synchronize

Uploaded resources are public and downloadable by default unless you change the defaults:

```env
DEFAULT_ANONYMOUS_VIEW_PERMISSION=False
DEFAULT_ANONYMOUS_DOWNLOAD_PERMISSION=False
```

If your ISP workflow does **not** require new uploads to be public immediately, changing those defaults can reduce permission fan-out and simplify visibility checks for newly created content. The defaults are currently both `True`. 【F:geonode/settings.py†L1866-L1873】

### C. Search endpoints are doing more than they look like

The main resource API combines dynamic filters, sorting, search, extent filtering, permission filtering, favorites, and pagination on the same base queryset. That is convenient, but on large datasets it means catalogue pages can become expensive very quickly, especially when users search broad text fields or sort on non-indexed columns. 【F:geonode/base/api/views.py†L314-L328】

If catalogue/search is your pain point, treat it like a database problem first:

- measure the exact SQL,
- add the missing indexes for your real filters/sorts,
- and narrow the search surface.

### D. Thumbnail generation and publication side effects

Dataset and map save flows can trigger thumbnail creation work. Even when that work is queued, it still adds backend load; if it runs eagerly or the worker pool is undersized, users will feel it during import/publication spikes. 【F:geonode/geoserver/signals.py†L117-L160】

### E. Upload concurrency can swamp the node

The default maximum parallel uploads per user is `5`. For a large ISP dataset with heavy files, that can saturate disk, CPU, GeoServer publication, and PostGIS import pipelines faster than the web UI itself. Lowering this is often one of the simplest ways to stabilize the whole system during busy periods. 【F:geonode/settings.py†L2165-L2167】

### F. Dynamic WMS rendering instead of cached tiles

GeoNode serves dynamic maps via WMS, and the project documentation explicitly calls out GeoWebCache as the mechanism that makes maps more responsive by caching tiles. If users are mostly browsing the same base layers repeatedly and you are still hitting live WMS rendering for each pan/zoom, map responsiveness will remain poor no matter how fast Django gets. 【F:geonode/templates/developer.html†L28-L32】【F:geonode/templates/developer.html†L66-L69】

### G. GeoServer/PostGIS, not Django, is the true bottleneck

Once you fix Python-side issues, the slow part is usually one of:

- spatial queries missing the right indexes,
- very complex styles,
- large rasters,
- expensive reprojection,
- or too much concurrent import/render work on the same machine.

At that point, keep optimizing the data path, not just the app container.

## 10. The most likely “major noticeable” reasons for slowness

If I had to rank the biggest remaining causes for a large deployment, I would check them in this order:

1. **PostGIS query plan / missing indexes** on the catalogue queries users actually run. 【F:geonode/base/api/views.py†L314-L328】
2. **Object-permission filtering overhead** from django-guardian on large result sets. 【F:geonode/security/registry.py†L255-L320】【F:geonode/security/registry.py†L372-L390】
3. **GeoServer rendering uncached WMS** instead of serving cached tiles. 【F:geonode/templates/developer.html†L31-L32】【F:geonode/templates/developer.html†L68-L69】
4. **Inline or overloaded background work** from publication, thumbnails, and imports. 【F:geonode/geoserver/signals.py†L117-L160】
5. **Too many worker processes or too much upload concurrency** for the hardware. 【F:uwsgi.ini†L30-L38】【F:geonode/settings.py†L2165-L2167】

## 11. What I would do next on a real ISP deployment

1. Capture the 3 slowest URLs by real user time.
2. Split them into:
   - catalogue/search,
   - upload/publication,
   - or map rendering.
3. For catalogue/search, inspect the SQL and `EXPLAIN ANALYZE`.
4. For maps, verify whether requests are being served from cached tiles or uncached WMS.
5. For uploads, cap parallel uploads and isolate import workers from browse traffic.

That workflow is usually what turns “it feels slow” into a concrete fix list.
