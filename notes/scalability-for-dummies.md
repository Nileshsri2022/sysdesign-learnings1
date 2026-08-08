# Scalability for Dummies

> **Source:** `scalability-for-dummies.srt` — the four-part *Scalability for Dummies* blog series
> (Clones · Database · Cache · Asynchronism). Prose article, not a timed transcript, so this file has
> no timestamps.
> **One-line summary:** Four moves that take a web service from one box to massively scalable —
> make servers stateless clones, denormalize the data layer, put an in-memory cache in front of it,
> and push slow work off the request path.

---

## Table of contents

| Part | Topic |
|---|---|
| 1 | [Clones — stateless app servers behind a load balancer](#part-1--clones) |
| 2 | [Database — two paths past the MySQL wall](#part-2--database) |
| 3 | [Cache — in-memory, and cache objects not queries](#part-3--cache) |
| 4 | [Asynchronism — precompute, or queue and workers](#part-4--asynchronism) |

---

## Part 1 — Clones

Public app servers sit hidden behind a **load balancer** that spreads user requests evenly across the
cluster. Steve's first request may be served by server 2, his second by server 9, his third by
server 2 again:

```
                users
                  |
         +------------------+
         |  load balancer   |
         +------------------+
          /       |       \
     [app 1]  [app 2] ... [app 9]     <- identical, stateless clones
          \       |       /
       +--------------------------+
       |  centralized data store  |   <- sessions, uploads: Redis / DB / S3
       +--------------------------+
```

> **The first golden rule:** every server runs *exactly* the same codebase and stores **no**
> user-related data — no sessions, no profile pictures — on local disk or memory.

**Sessions** therefore move to a centralized store reachable by every app server. An external
persistent cache such as **Redis** outperforms an external database here. *External* means it doesn't
live on the app servers — it sits in or near their datacenter.

**Deployment.** Once you have N servers, the hazard is one of them still serving old code after a
change. Use a deployment tool — the article recommends **Capistrano** — so a release reaches every
server. There's a learning curve if you're not in the Ruby on Rails world, but it's worth it.

**Cloning.** With sessions outsourced and one shared codebase, snapshot a server into an image
(**AMI** on AWS) and treat it as a "super-clone" for every new instance. Boot a clone, run an initial
deploy of the latest code, and it's serving traffic.

---

## Part 2 — Database

Cloned app servers get you to thousands of concurrent requests. Then the app slows down and finally
falls over, and the culprit is the database — usually MySQL. Two paths from here:

| | **Path 1 — keep MySQL as-is** | **Path 2 — denormalize early** |
|---|---|---|
| Move | Hire a DBA, do master–slave replication (read from slaves, write to master), and add RAM to the master — then more RAM | Denormalize from day one and stop using joins in queries |
| What follows | Sharding, denormalization, SQL tuning, overtime — each fix costlier and slower than the last | Joins move into application code; stay on MySQL used NoSQL-style, or move to MongoDB/CouchDB |
| Cost curve | Escalating forever | Paid once, and cheapest while the dataset is still small and easy to migrate |

> Even after a clean switch to a NoSQL store with joins done in the app, requests get slow again.
> That's the cue for a cache.

---

## Part 3 — Cache

**Cache means in-memory** — Memcached or Redis. **Never do file-based caching:** it makes cloning and
auto-scaling of servers painful (it reintroduces exactly the local state Part 1 removed).

A cache is a simple key–value store that belongs as a buffering layer *between* the application and
the data store. Every read tries the cache first and only falls through to the main data source on a
miss:

```
   app --> cache (RAM, hundreds of thousands of reads/sec) --> database (only on miss)
```

It's lightning fast because every dataset is held in RAM; writes, especially increments, are very
fast too — try that with a database.

### Two caching patterns

**#1 Cached database queries** *(the common one — and the one to avoid)*
Run a query, store the result set under a key that is a hash of the query, and check the cache before
re-running it.

> **The killer problem is expiration.** With a complex query you can't tell which cached results
> contain a changed row — when one table cell changes you must delete every cached query that might
> include it.

**#2 Cached objects** *(recommended)*
Treat data as the objects your code already has. Let a class assemble its dataset from the database,
then cache the assembled array — better, the whole instance.

```
class Product:
    data = { prices, texts, pictures, customer reviews }   # many hard-to-cache queries

# after the class finishes assembling `data`:
cache.set(f"product:{id}", product)   # store the instance, not the queries
```

Invalidation becomes trivial (drop the one object when something about it changes), the code gets
faster, and it reads more logically. Best of all it enables **asynchronous processing**: an army of
worker servers can assemble objects ahead of time so the application just consumes the latest cached
object and nearly never touches the database.

**Good objects to cache:** user sessions (never the database) · fully rendered blog articles ·
activity streams · user↔friend relationships.

**Redis or Memcached?** The author prefers **Redis** for its extras — persistence, built-in lists and
sets — and notes that with clever keying you might drop the database entirely. If you only need a
cache, **Memcached** scales like a charm.

---

## Part 4 — Asynchronism

The bakery analogy: you ask for bread, there is none, come back in two hours. Annoying — and exactly
what a synchronous web app does to users.

**Async #1 — do the work in advance ("bake at night, sell in the morning").**
Turn dynamic content into static: pre-render pages from your framework or CMS into static HTML on
every change, often via a script run by a cronjob. Upload those pre-rendered pages to a CDN (S3,
CloudFront) and the site becomes super responsive and can absorb millions of visitors per hour.

**Async #2 — queue the work ("the custom birthday cake").**
Some work can't be foreseen, so start it when the user arrives and hand back the result later:

```
user -> frontend --(enqueue job)--> [ job queue ] <--poll-- workers
              |                                              |
   "your job is in work,                            job done -> signal
    keep browsing"                                              |
        frontend polls for "job is done" -----------------------+
                       |
                  inform the user
```

Tooling: **RabbitMQ** (its first three tutorials are the recommended starting point), **ActiveMQ**, or
even a simple **Redis list**. The core idea is just a queue of jobs and workers that process them.
Backends become nearly infinitely scalable and frontends become snappy.

> **Rule of thumb:** if something is time-consuming, always do it asynchronously.

---

## Key takeaways

1. **Statelessness is the precondition for horizontal scaling.** Identical codebase everywhere, and
   no session or user file on a local disk — otherwise the load balancer can't route freely.
2. **Centralize session state in an external persistent cache** (Redis) rather than a database.
3. **Bake cloning into ops:** a machine image plus a deploy tool means new capacity is minutes away
   and no server serves stale code.
4. **Decide your database path while the dataset is small.** Denormalizing and dropping joins early
   is far cheaper than an endless replication/sharding/tuning treadmill later.
5. **Cache in memory, never in files** — file caches destroy cloning and auto-scaling.
6. **Cache objects, not queries.** Query caches are unmaintainable because you can't work out what to
   invalidate.
7. **Move slow work off the request path** — precompute to static/CDN where you can, queue it to
   workers where you can't.

---

## Glossary

| Term | Meaning |
|---|---|
| **Clone** | An interchangeable, stateless app server running the identical codebase |
| **Load balancer** | Distributes incoming requests across the app server cluster |
| **AMI** | Amazon Machine Image — the server snapshot new instances boot from |
| **Capistrano** | Deployment tool that pushes a release to all servers at once |
| **Master–slave replication** | Writes to the master, reads from slaves |
| **Sharding** | Splitting a dataset across multiple database servers |
| **Denormalization** | Restructuring data to avoid joins |
| **Cache key** | The lookup key for a cached value (a query hash, or an object ID) |
| **Cached query vs. cached object** | Caching a result set vs. caching an assembled domain object |
| **CDN** | Content Delivery Network serving static assets from the edge |
| **Job queue / worker** | Queue of pending tasks and the processes that consume them |
| **Asynchronism** | Doing slow work outside the user's request |

---

## Tools & technologies mentioned

**Caching / stores:** Redis · Memcached · MySQL · MongoDB · CouchDB
**Deployment & infrastructure:** Capistrano · AWS AMI · AWS S3 · CloudFront · cron
**Queues:** RabbitMQ · ActiveMQ · Redis lists
