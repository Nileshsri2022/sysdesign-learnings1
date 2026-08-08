# Scalability

> **Source:** `scalability.srt` · CS75 (Harvard Summer, *Building Dynamic Websites*) — Lecture 9
> **Length:** ~1h 45m · **Format:** lecture + live whiteboard design session
> **One-line summary:** How to take a LAMP site running on a single machine and grow it into a
> redundant, multi-tier, multi-datacenter architecture — and what breaks at each step.

---

## Table of contents

| # | Topic | Timestamp |
|---|-------|-----------|
| 1 | [Where to host: shared hosting vs. VPS](#1-where-to-host) | 00:00 |
| 2 | [Vertical scaling (and its ceiling)](#2-vertical-scaling) | 07:29 |
| 3 | [Horizontal scaling & load balancing](#3-horizontal-scaling--load-balancing) | 13:41 |
| 4 | [DNS round robin: simple but dumb](#4-dns-round-robin) | 23:14 |
| 5 | [Sticky sessions](#5-sticky-sessions) | 30:10 |
| 6 | [RAID and single points of failure](#6-raid-and-single-points-of-failure) | 35:37 |
| 7 | [Shared storage options](#7-shared-storage) | 41:46 |
| 8 | [Implementing the load balancer](#8-implementing-the-load-balancer) | 44:33 |
| 9 | [Sticky sessions via cookies](#9-sticky-sessions-via-cookies) | 46:33 |
| 10 | [PHP acceleration](#10-php-acceleration) | 51:23 |
| 11 | [Caching: static HTML, query cache, memcached](#11-caching) | 53:07 |
| 12 | [MySQL storage engines](#12-mysql-storage-engines) | 1:08:04 |
| 13 | [Replication: master–slave and master–master](#13-replication) | 1:11:20 |
| 14 | [Multi-tier architecture](#14-multi-tier-architecture) | 1:18:28 |
| 15 | [Partitioning / sharding](#15-partitioning--sharding) | 1:21:42 |
| 16 | [High availability & heartbeats](#16-high-availability--heartbeats) | 1:23:47 |
| 17 | [Whiteboard: build the whole topology](#17-whiteboard-build-the-whole-topology) | 1:24:30 |
| 18 | [Multiple datacenters & global load balancing](#18-multiple-datacenters--global-load-balancing) | 1:34:00 |
| 19 | [Security: firewalls & least privilege](#19-security-firewalls--least-privilege) | 1:38:00 |

---

## 1. Where to host

**Shared web hosting.** Cheap (~$10/month), and the "unlimited bandwidth / unlimited storage /
unlimited RAM" pitch is only possible because hundreds of customers share one machine. The host is
betting that ~90% of customers never use those resources — which is exactly the wrong bet if *you*
are the customer who does.

Features to actually check before you sign up:

- **SFTP, not FTP.** FTP sends your username and password in the clear; anyone sniffing the network
  between you and the server can read them. The payload (GIFs, JPEGs, video) rarely needs
  encryption — the *credentials* always do.
- **Accessibility.** Some networks, workplaces, or countries block whole IP ranges. Test that your
  host's IPs are reachable from where your users are.

**VPS (virtual private server).** A big machine with lots of RAM/CPU/disk is chopped into the
illusion of many servers by a **hypervisor** (VMware, Citrix, open-source equivalents). You get your
own OS install; no other customer has a user account on it. Costs more ($50+/month instead of $10).

> **Security caveat:** a VPS protects you from other *customers*, not from the *provider*. Whoever
> has physical access can reboot your VM into single-user/diagnostic mode — no root password
> prompt — and read your files. Real privacy means machines only you can physically touch.

**Cloud / EC2** is the self-service version of a VPS: spawn machines by the minute, script the
spawning so you survive a sudden Reddit/Slashdot spike, and power them down when interest subsides.

---

## 2. Vertical scaling

> Scale **up**: buy a better machine.

More RAM, faster CPUs, more cores, faster disks. Easy, requires no architectural change — you throw
money at the problem.

**Disk options, slowest to fastest:**

| Technology | Notes |
|---|---|
| Parallel ATA / IDE | Legacy; you wouldn't buy one today |
| SATA | Typical 7,200 RPM; large and cheap (multi-TB) |
| SAS (serial attached SCSI) | 10,000–15,000 RPM — roughly twice as fast, costs more |
| SSD | No moving parts, electrically much faster, smaller capacity per dollar |

Because databases hit disk constantly (every profile update is a write plus subsequent reads),
SAS/SSD in the *database* tier is where fast disks pay off most.

**Multi-core aside.** A single-core machine only ever did one thing at a time; the OS scheduled
each program a split-second slice and humans are too slow to notice the serialization. A quad-core
server genuinely handles four requests in parallel — and with multiple processes/threads it can
appear to handle far more.

**Why vertical scaling isn't the answer:** there is a hard ceiling. You eventually run out of either
money or state-of-the-art hardware — nobody makes a machine big enough. So you have to get smarter.

---

## 3. Horizontal scaling & load balancing

> Scale **out**: accept the ceiling exists, and stay below it with many cheaper machines.

Buy a bunch of slower/older/cheaper servers instead of one flagship. But now the simple story from
lecture zero (one hostname → one IP → one server) breaks: an inbound HTTP request has to be
distributed across N backends.

Interpose a **load balancer**:

```
        clients (the Internet)
                 |
        +--------------------+
        |   load balancer    |   <- public IP; DNS points here
        +--------------------+
          /        |        \
      server1   server2 ... serverN   <- private IPs (10.x, 172.16.x, 192.168.x)
```

DNS returns the load balancer's IP, and the load balancer decides which backend gets the request.
Two nice side effects of backends living on **private** IPs:

1. **Privacy/security** — by definition the rest of the world cannot address them, so random
   adversaries cannot contact them directly.
2. **IPv4 conservation** — you need one public address, not N, which matters given IPv4 scarcity.

**How does the balancer choose?** Any heuristic: least-loaded (requires querying backends for
"how busy are you?"), round robin, or random.

**Identical backends vs. dedicated backends.** If every server holds identical content, any server
can answer any request — at the cost of N× the disk space. Alternatively, dedicate servers by
content type (`images.example.com`, `videos.example.com`) and route on the HTTP `Host` header — but
then a single failure takes out *all* images, and you're back to square one as soon as one PHP
server can't keep up.

---

## 4. DNS round robin

The lazy load balancer: let the DNS server hand out a different backend IP per query. In BIND
(Berkeley Internet Name Domain) you simply list several `A` records for the same hostname:

```dns
www   IN  A  1.2.3.4
www   IN  A  1.2.3.5
www   IN  A  1.2.3.6
```

`nslookup google.com` shows multiple addresses coming back for exactly this reason (Google's real
solution is far more sophisticated).

**Why it's not enough:**

- **No notion of load.** By bad luck server 1 collects the heavyweight power users, and round robin
  keeps sending it 1/N of all new traffic anyway.
- **Caching defeats the rotation.** Your OS and browser cache DNS answers (that's *good* — otherwise
  every link click pays a lookup), so the power user stays pinned to server 1 for the whole **TTL**
  — five minutes, an hour, a day, whatever the zone says.

A real load balancer avoids the caching problem entirely, because DNS only ever returns one IP: the
balancer's.

---

## 5. Sticky sessions

Load balancing quietly breaks PHP's `$_SESSION`. Sessions are stored **per machine** — serialized
text files in `/tmp` on a Linux box. So:

- Round robin sends Alice to server 2; server 2 has never heard of her → "please log in again."
- Suppose she's a good sport and logs in on all N servers. Now her shopping cart has one book on
  server 1, another on server 2, and checkout can't see the aggregate. Non-trivial breakage.

So you need **sticky sessions**: once Alice lands on server 1, subsequent requests must keep landing
on server 1 (for at least an hour, a day, some window) — or the session state must stop being local.

**Option A — factor out session state** onto a shared file server / database / the balancer itself,
so every backend reads and writes sessions in one place. This works, and immediately introduces a
**single point of failure**: that box dies and nobody is logged in, so nobody can buy anything, and
all the money spent on N redundant web servers was pointless.

> This is the garden-hose problem: plug one leak with your hand and a new one springs up elsewhere.
> Here we traded shared state for lost redundancy.

**Option B — cookies.** See [§9](#9-sticky-sessions-via-cookies).

---

## 6. RAID and single points of failure

**RAID** = redundant array of independent disks. Assumes multiple drives in one machine.

| Level | Drives | Mechanism | You get |
|---|---|---|---|
| RAID 0 | 2+ | **Striping** — write a bit here, a bit there | Speed (≈2× write throughput), **no** redundancy |
| RAID 1 | 2 | **Mirroring** — write both places | Either drive can die; slight write overhead; 50% capacity |
| RAID 5 | 3+ | One drive's worth of parity | Any **one** drive can die; only 1/N capacity lost (5×1 TB → 4 TB usable) |
| RAID 6 | 4+ | Two drives' worth of parity | Any **two** drives can die; costs one more disk |
| RAID 10 | 4 | Striping **+** mirroring | Best of both; costs twice the disks |

The magic is rebuild: a drive dies, you buy an identical-or-bigger one, plug it in, and the array
typically copies itself back automatically (sometimes hot-swappable, no downtime at all).

Real servers extend the same idea beyond disks: multiple RAM banks, and **multiple power supplies**
you can pull out live — the machine keeps running and re-spreads the amperage when the replacement
goes in.

> **Reality check:** RAID lowers the probability of *disk-related* downtime. The box still has one
> power cord to trip over, RAM that can fail, and a motherboard that can die. Redundancy inside one
> chassis is not redundancy.

---

## 7. Shared storage

Ways to actually implement "one place all backends read sessions/files from":

| Technology | Notes |
|---|---|
| **Fiber Channel (FC)** | Very fast, very expensive; datacenter gear |
| **iSCSI** | SCSI over IP/Ethernet — cheaper, but typically attached to a single server |
| **NFS** | Network File System — expose one server's disk to many machines |
| **MySQL** | Already a separate networked server; nothing stops you storing session objects in it |

None of these fixes downtime — every one of them is still a box that can die. The obvious mitigation
is to have *two* and keep them in sync, which is [replication](#13-replication).

---

## 8. Implementing the load balancer

**Software (cheap, recommended first):**

- **HAProxy** — free, open source, genuinely easy to set up; supports round robin and load-aware
  balancing.
- **LVS** (Linux Virtual Server) — free.
- **Amazon Elastic Load Balancer** — point and click.

**Hardware:** Barracuda, Cisco, Citrix, F5 — and they are atrociously priced for what they do,
largely because of support contracts. A modest campus unit ran **$100,000+**, and that's the cheap
one; you typically buy them in *pairs* so either can die.

> Takeaway: the same ideas are available for free in software. Reach for HAProxy before a purchase
> order.

---

## 9. Sticky sessions via cookies

Since the balancer already sits in the middle, let *it* set a cookie (`Set-Cookie`) so returning
users present a hand stamp saying "send me back to server 1."

Three variants, worst to best:

1. **Store the whole session in the cookie.** Bad: leaks contents (your roommates don't need the
   ISBNs in your cart), and cookies cap out at a few kilobytes.
2. **Store the backend's IP/ID.** Better, but the IP can change, and you're publishing your internal
   addressing scheme to the world for no reason.
3. **Store a big random number** and let the balancer keep the number → server mapping in a table —
   exactly PHP's own session-ID trick. No state that can go stale, nothing privacy-revealing, and
   users can't spoof their way onto a chosen backend.

Caveat: cookies disabled → the scheme collapses (as does much of the semester's material).

---

## 10. PHP acceleration

Interpreted languages get a bad rap for performance versus C/C++. Mitigation: PHP already compiles
your source down to **opcodes** (much like Java bytecode) on each request — and then throws them
away. A **PHP accelerator** keeps the opcodes cached, so subsequent requests skip parsing and
interpretation entirely, and you serve more requests per second.

- Gotcha: change a `.php` file and the cached opcodes must be invalidated (the tools normally handle
  this for you).
- Same idea as Python's `.pyc` files next to your `.py` sources.

---

## 11. Caching

### 11a. Static-HTML caching (the Craigslist trick)

Craigslist accepts form input but serves `.html` URLs — it generates the page **once** and saves it
to disk instead of re-rendering from the database on every view. Apache is extremely good at
shoveling raw static bytes; the tuning pain lives in PHP/Python/Ruby.

**Costs:**

- Extra disk (the data also lives in the DB, since posts are editable) — though disk is cheap, and
  Craigslist is far more read-heavy than write-heavy, so the trade pays off.
- Massive duplication: the same `<html>`, `<body>`, `<link>`, `<script>` in every one of tens of
  thousands of files.
- You throw away templating/MVC. Changing the background color or restructuring the markup means
  editing (or regenerating) all 10,000+ pages — arguably why the site still looks like 1996.

### 11b. MySQL query cache

One line in `my.cnf` and a restart:

```ini
query_cache_type = 1
```

An identical `SELECT foo FROM bar WHERE baz = 123` — slow the first time on a big unindexed
table — returns fast on repeat, as long as the underlying rows haven't changed. Great for users
navigating back and forth.

### 11c. memcached

A key–value store held in **RAM**, on the web box or its own machine. Famously leaned on by Facebook.

```php
$mc = memcache_connect($host, $port);
$user = memcache_get($mc, $id);

if ($user === null) {                       // cache miss
    $db   = new PDO($dsn, $user_, $pass);
    $user = $db->query("SELECT * FROM users WHERE id = $id")->fetch();
    memcache_set($mc, $user["id"], $user);  // key = id, value = user object
}
```

**The performance tiers:**

```
disk (slow)  ->  database with indexes  ->  in-memory key-value cache (fast)
XML file on disk    MySQL, primary/unique keys       memcached
parse a DOM,        query optimizer, RAM-resident    "give me X" -> Y
then search         working set
```

**Eviction.** RAM is finite, so a full cache must throw something out rather than erroring —
essentially **LRU**: expire the object that hasn't been touched in longest. On every cache *hit* the
entry's timestamp is refreshed (memcached does this for you), moving hot users to the front of the
line so the coldest entry is evicted next.

**Why caching suits Facebook:** even with status updates, reads outnumber writes — one newsfeed
render is 10–20 lookups, and you don't update your status 30 times in the same span. A profile that
changes rarely may be viewed 10 or 100 times between writes. Every one of those views is an
optimization opportunity.

---

## 12. MySQL storage engines

The storage engine is the underlying on-disk format for your tables.

| Engine | Character |
|---|---|
| **InnoDB** | The modern default; supports **transactions**, row-level locking |
| **MyISAM** | No transactions; full-**table** locks |
| **MEMORY / HEAP** | Table lives only in RAM — lost on restart or power failure. A poor man's cache: two columns, key and value, to avoid touching bigger tables |
| **ARCHIVE** | Compressed by default: much less disk, slower queries. Ideal for logs you write constantly and query almost never |
| **NDB** | Network/clustering engine — a genuine answer to the shared-storage single point of failure, though replication is the simpler route |

---

## 13. Replication

**Master–slave.** One **master** takes reads and writes; every query is copied over the network to
one or more **slaves**, which apply the same statements, so all copies are (in theory) identical.

```
          writes + reads
   app ------------------> [ MASTER ]
                              |  replication
                    +---------+---------+
                    v         v         v
                [slave1]  [slave2]  [slave3]     <- reads
```

Two payoffs:

1. **Redundancy.** No tapes, no backup server — three live, identical databases. If the master dies,
   promote a slave (a little reconfiguration; scriptable if you detect the outage automatically).
2. **Read scaling.** Send every `SELECT` to the slaves and every `INSERT`/`UPDATE`/`DELETE` to the
   master. Perfect for read-heavy sites like early Facebook — writes are rarer and propagate
   automatically, and if reads still hurt you just add more slaves. (You can also put a load
   balancer in front of the slaves — balancers aren't only for HTTP.)

**The remaining flaw:** the master is still a single point of failure *for writes*. People could keep
browsing profiles while status updates stayed broken until a slave was promoted.

**Master–master.** Two masters replicating to each other; write to either one and it propagates.

```
   app --> [ MASTER 1 ] <=====> [ MASTER 2 ] <-- app
              (writes replicate both directions)
```

Either can die and you still have a writable master. You can even do the failover in application
code — if connecting to server 1 fails, connect to server 2 — so no human has to intervene
immediately.

---

## 14. Multi-tier architecture

Uniting the web and database ideas — each horizontal row of servers is a **tier**:

```
                    Internet
                       |
            +----------------------+
            |    load balancer     |
            +----------------------+
             /         |         \
        [ www1 ]   [ www2 ]   [ www3 ]        <- front-end / web tier
             \         |         /   \
              \        |        /     \ writes
           +----------------------+    \
           |  load balancer (DB)  |     ---> [ MySQL MASTER ]
           +----------------------+                 |  replication
             /         |        \                   v
      [ slave1 ]  [ slave2 ] [ slave3 ] <-----------+     <- reads
```

(The two balancers can physically be the same device listening on different ports.)

**Find the single points of failure:** anything traffic funnels *into* and back *out* of. Here: the
MySQL master (→ master–master) and each load balancer (→ a pair). And note the tragedy — you can
spend unlimited money on web and database tiers, but one load balancer that dies takes the whole
site down and makes the rest of the spend pointless.

---

## 15. Partitioning / sharding

Split the *data*, not just the traffic. Facebook's earliest scaling move was one server per school —
`harvard.thefacebook.com`, `mit.thefacebook.com` — literally copying the code and database to a new
box per network. Clean and horizontal: too many users for one server, so give Harvard one and MIT
another.

The generic version: users with last names A–M on this set of servers, N–Z on that set; route at
login. Each partition can still have its own slaves for redundancy, and now you're balancing on
*user attributes* rather than load or round robin.

> **The cost of partitioning:** cross-partition operations. The moment you want to poke someone at
> MIT from Harvard, you're crossing a database boundary — which is why some early features only
> worked *within* your own network until shared state arrived.

---

## 16. High availability & heartbeats

**HA** = a pair (or more) of servers watching each other's **heartbeats** — a packet sent every
second or so — so that if one stops answering, the other assumes the whole burden. Applies to load
balancers, databases, anything.

| Mode | Behavior |
|---|---|
| **Active–active** | Both listen and serve; if the heartbeat from the peer stops, the survivor takes 100% of traffic (the load-balancer analogue of master–master) |
| **Active–passive** | One serves; the passive one detects the missing heartbeat and **promotes itself**, essentially by taking over the peer's IP address |

---

## 17. Whiteboard: build the whole topology

The lecture ends by drawing the architecture from scratch, adding one box per identified failure:

1. **Two web servers** behind a **load balancer**, sticky sessions implemented by the balancer
   inserting a cookie holding a big random number (no shared storage needed — Fiber Channel and
   iSCSI were expensive and complicated).
2. **Database on each web server** → broken: Alice updates her profile on server 1, comes back a
   week later (cookie expired, different computer), lands on server 2, and her profile is gone.
   Only viable if you *partition* users so Alice always lands on the same box.
3. **Factor the database out** → single point of failure.
4. **Two masters in master–master replication**, each web server cross-connected to both → but now
   failover lives in PHP `if` statements, so developers must know the topology. Leaky abstraction.
5. **A second load balancer in front of the databases** → clean abstraction, but note the balancer
   can't route MySQL on last names: MySQL speaks binary, not textual HTTP headers you can inspect.
   Application-layer routing belongs in the front-end balancer or in the PHP code.
6. **That DB balancer is itself a single point of failure** → make it a pair, cross-connected.
7. Cross-connect everything through a **switch** → the switch is a single point of failure → **two
   switches**, with two Ethernet jacks per server, one cable to each. Be careful: switches must be
   intelligent enough to avoid **loops**, or traffic bounces around internally and nothing gets in
   or out.

> The theme: real resilience looks like an ugly mess of cross-connections, and every fix reveals the
> next weakest link.

---

## 18. Multiple datacenters & global load balancing

Keep going and the whole *building* is a single point of failure: power outage, ISP disconnect,
storm, fire.

**Amazon's model:** **availability zones** (e.g. `us-east-1a/b/c`) are separate buildings that in
theory share no power source and no network cabling, grouped into **regions** on multiple continents.
In practice Amazon has suffered outages spanning multiple AZs, taking down many popular sites at once
— which unfairly makes people conclude "the cloud is bad," when cloud computing just means
outsourcing and sharing power, networking, and security across customers.

**Distributing load across datacenters** is where DNS earns its keep after all: return the IP of the
load balancer in building A or building B — **global (geography-based) load balancing**. The many
addresses in `nslookup google.com` are mostly *different buildings*, not one room full of balancers.

Two consequences:

- Sessions almost certainly aren't shared across continents (expensive/slow), so you stay in one
  building for a while once routed there.
- If a whole datacenter goes offline, clients that cached its IP keep trying it until the **TTL**
  expires — minutes or hours of downtime you can't fix from your side.

---

## 19. Security: firewalls & least privilege

What traffic should be allowed where, for a LAMP site?

| Link | Allow | Why |
|---|---|---|
| Internet → load balancer | **TCP 80** and **TCP 443** | HTTP plus HTTPS/SSL — blocking 443 would destroy your ability to encrypt |
| Internet → your network (ops) | **TCP 22** (SSH) or an SSL VPN | Otherwise you've locked yourself out of your own datacenter |
| Load balancer → web servers | **TCP 80** | **SSL termination** at the balancer |
| Web servers → databases | **TCP 3306** | MySQL's default port |
| Internet → databases | *nothing* | No one outside should be able to open a MySQL connection |

**SSL termination / offloading.** Decrypt at the load balancer and speak plain HTTP inside the
datacenter. Upsides: the certificate lives in one place instead of on every web server, and you can
buy expensive balancers to absorb the crypto cost while running cheaper web servers. Downside: if
the balancer is compromised, internal traffic is in the clear.

**Principle of least privilege.** Open only the doors people must walk through. Leaving 3306 exposed
invites unexpected behavior even if nothing is listening. Concretely: if Apache or PHP is
compromised, you want that web server able to do *nothing* but speak MySQL to the database — no SSH
hops, no poking around — so the attacker can't leave the rectangle you drew around it.

---

## Key takeaways

1. **Vertical scaling has a ceiling; horizontal scaling has a topology.** Cheaper machines plus a
   load balancer beats one flagship server, but every added box adds a failure mode.
2. **Every fix introduces the next problem.** Shared sessions cost you redundancy; the load balancer
   becomes a single point of failure; two balancers need two switches. Keep asking "what dies here?"
3. **Sticky sessions are unavoidable once state is local.** Either externalize session state or let
   the balancer pin users with a cookie holding an opaque random ID.
4. **Cache at every tier.** Opcode cache (PHP accelerator), static HTML on disk, MySQL query cache,
   memcached in RAM — each removes work from the tier below it.
5. **Read-heavy workloads love replication.** Reads to slaves, writes to the master; master–master
   when write downtime is unacceptable.
6. **Partition on user attributes when data no longer fits** — and accept that cross-partition
   features get hard.
7. **Redundancy inside one chassis (RAID, dual PSU) is not redundancy.** Neither is one building.
8. **Prefer free software over enterprise hardware.** HAProxy/LVS do what a $100,000 appliance does.
9. **Lock the network down to the ports you actually need.** Least privilege limits the blast radius
   of any single compromise.

---

## Glossary

| Term | Meaning |
|---|---|
| **Vertical scaling** | Adding CPU/RAM/disk to one machine |
| **Horizontal scaling** | Adding more machines |
| **Load balancer** | Device/software distributing requests across backends |
| **Round robin** | Rotating through backends (or DNS records) in order |
| **TTL** | Time-to-live; how long a DNS answer may be cached |
| **Sticky session** | Guaranteeing a user keeps hitting the same backend |
| **RAID** | Redundant array of independent disks (0/1/5/6/10) |
| **Hypervisor** | Software carving one physical machine into many VMs |
| **SPOF** | Single point of failure |
| **Replication** | Automatically copying database writes to other databases |
| **Master–slave / master–master** | Write to one node / write to either node |
| **Partitioning (sharding)** | Splitting data across servers by some key |
| **HA** | High availability, via heartbeats and failover |
| **Active–active / active–passive** | Both nodes serve / standby promotes itself on failure |
| **memcached** | In-RAM key–value cache |
| **PHP accelerator** | Keeps compiled PHP opcodes instead of discarding them |
| **SSL termination** | Decrypting HTTPS at the edge, plain HTTP behind it |
| **Availability zone / region** | Independent datacenter / geographic group of datacenters |
| **Principle of least privilege** | Grant only the access strictly required |

---

## Tools & technologies mentioned

**Load balancing:** HAProxy · LVS · Amazon ELB · Barracuda · Cisco · Citrix · F5
**Caching:** memcached · MySQL query cache · PHP accelerators · static-HTML generation
**Storage:** SATA · SAS · SSD · RAID 0/1/5/6/10 · Fiber Channel · iSCSI · NFS
**Database:** MySQL (InnoDB, MyISAM, MEMORY/HEAP, ARCHIVE, NDB) · PDO · replication
**Infrastructure:** BIND · DNS round robin · hypervisors (VMware, Citrix) · Amazon EC2, availability
zones and regions
