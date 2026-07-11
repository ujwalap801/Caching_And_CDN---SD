# Caching

## 1. What is Caching?

### Definition

Caching is the process of storing frequently accessed data in a fast storage (typically memory) so that future requests can be served much faster instead of repeatedly fetching data from a slow database or service.

Think of it as:

### Without Cache

```text
User
   |
Application
   |
Database (50ms)
```

Every request hits the database.

### With Cache

```text
User
   |
Application
   |
Cache (Redis)
   |
Database (only if cache miss)
```

---

# Why Do We Need Caching?

### Without Cache

```text
1000 requests/sec

↓

1000 Database Queries
```

The database becomes overloaded.

### With Cache

```text
1000 Requests

↓

950 Served from Cache

↓

Only 50 Database Queries
```

Huge performance improvement.

### Benefits

- Lower latency
- Lower database load
- Higher throughput
- Lower infrastructure cost
- Better scalability

---

# Real Example

### Instagram Profile

Suppose **5 million users** open Cristiano Ronaldo's profile.

### Without Cache

```text
Every Request

↓

Database

↓

5 Million Queries
```

The database may become overloaded or crash.

### With Cache

```text
First Request

↓

Database

↓

Redis

↓

Next 4,999,999 Users

↓

Redis
```

The database receives only **one query**.

---

# Cache Hit vs Cache Miss

## Cache Hit

Data already exists in the cache.

```text
Client

↓

Redis

↓

Return Data
```

**Response Time:** **1–2 ms**

---

## Cache Miss

Data does not exist in the cache.

```text
Client

↓

Redis

↓

Not Found

↓

Database

↓

Save in Cache

↓

Return Response
```

**Response Time:** **50–100 ms**

---

# Types of Cache

## 1. Browser Cache

Stores:

- CSS
- JavaScript
- Images

---

## 2. CDN Cache

Stores:

- Videos
- Images
- Static HTML
- Fonts

---

## 3. Application Cache

Stored inside application memory.

Examples:

- Java `HashMap`
- Go `map`
- Python `dictionary`

Very fast.

---

## 4. Distributed Cache

Shared cache across multiple servers.

Examples:

- Redis
- Memcached

---

# Where Can Cache Exist?

```text
Browser

↓

CDN

↓

Load Balancer

↓

Application

↓

Redis

↓

Database
```

Modern systems often use multiple cache layers together:

- Browser Cache
- CDN Cache
- Application Cache
- Distributed Cache
- Database-Level Cache

---

# What Should Be Cached?

## Good Candidates

- ✔ User profile
- ✔ Product details
- ✔ News articles
- ✔ Search results
- ✔ Trending videos
- ✔ Homepage
- ✔ Product catalog

---

## Avoid Caching

- ❌ Bank balance
- ❌ OTP
- ❌ Live stock price
- ❌ Payment status

---

# TTL (Time To Live)

Every cache entry has an expiration time.

### Example

```text
TTL = 10 Minutes

↓

Cache Expires

↓

Next Request

↓

Database

↓

Update Cache
```

---

# Cache Eviction

Cache has limited storage.

When full, old entries must be removed.

## Eviction Policies

### 1. LRU (Least Recently Used)

Most popular eviction policy.

Removes the least recently used item.

Example

```text
Cache

A
B
C

Access A

Now:

B is the oldest.

Insert D

↓

Remove B
```

---

### 2. LFU (Least Frequently Used)

Example

```text
A → Used 100 Times

B → Used 2 Times

↓

Remove B
```

---

### 3. FIFO (First In First Out)

Removes the oldest inserted item.

---

### 4. Random

Removes a random item.

---

# What is Cache Invalidation?

## Definition

Cache invalidation is the process of removing or updating stale cached data after the underlying data changes.

### Example

```text
Database

Price = ₹500

↓

Cache

₹500

↓

Database Updated

₹450

↓

Cache Still

₹500 ❌
```

The cache must be invalidated.

> "There are only two hard things in Computer Science: cache invalidation and naming things."

Distributed systems make invalidation difficult because updates must be coordinated across multiple cache layers and servers.

---

# Why is Cache Invalidation Hard?

Suppose there are:

- 100 Redis servers
- 1 Database

A user updates their profile.

Need to invalidate:

```text
Redis 1

Redis 2

Redis 3

...

Redis 100
```

Some users may still receive stale data.

---

# Cache Invalidation Strategies

## 1. TTL

Cache expires automatically.

### Pros

- Simple

### Cons

- May serve stale data.

---

## 2. Write Through

```text
Write

↓

Database

AND

Cache
```

### Advantages

- Always consistent.

### Disadvantages

- Slower writes.

---

## 3. Write Around

```text
Write

↓

Database

↓

Next Read

↓

Database

↓

Cache
```

Best for write-heavy workloads.

---

## 4. Write Back (Write Behind)

```text
Write

↓

Cache

↓

Later

↓

Database
```

### Advantages

- Very fast writes.

### Risk

- Cache crash before database update.

---

## 5. Cache Aside (Lazy Loading)

Most popular strategy.

```text
Read

↓

Cache

↓

Miss

↓

Database

↓

Update Cache
```

Commonly used with Redis.

---

## 6. Read Through

```text
Application

↓

Cache

↓

Cache Automatically Reads Database
```

The application does not directly access the database.

---

# Common Cache Problems

## Cache Stampede

When many users request the same item after its cache expires.

```text
1000 Users

↓

Product 1

↓

TTL Expired

↓

All Requests Hit Database
```

### Solutions

- Distributed Lock
- Request Coalescing
- Stale-While-Revalidate
- Jittered TTLs

---

## Cache Penetration

Users request data that doesn't exist.

```text
Product99999999

↓

Database
```

### Solutions

- Cache null values
- Bloom Filter

---

## Cache Breakdown (Hot Key)

A popular key expires.

Millions of requests hit the database simultaneously.

### Solutions

- Never expire hot keys
- Background refresh

---

## Cache Avalanche

Many cache keys expire simultaneously.

Thousands of requests hit the database.

### Solution

- Randomize TTL values

---

# CDN (Content Delivery Network)

## Definition

A CDN is a globally distributed network of servers that caches content closer to users.

---

## Without CDN

```text
India User

↓

USA Server

200 ms
```

---

## With CDN

```text
India User

↓

Mumbai Edge Server

20 ms
```

---

# Popular CDNs

- Cloudflare
- Amazon CloudFront
- Akamai Technologies
- Fastly

---

# CDN Architecture

```text
Origin Server

↓

CDN

↓

Edge Server

↓

User
```

---

# What Does a CDN Cache?

- Images
- Videos
- CSS
- JavaScript
- Fonts
- PDFs

Sometimes also:

- HTML
- API Responses

Modern CDNs can cache dynamic content using **Edge Computing**.

---

# CDN Cache Flow

## Cache Hit

```text
User

↓

Edge Server

↓

Cache Hit

↓

Return Response
```

---

## Cache Miss

```text
User

↓

Edge Server

↓

Origin Server

↓

Save in Cache

↓

Return Response
```

---

# CDN Cache Invalidation

Methods:

- TTL
- Purge

Example

```text
Delete image.jpg

↓

Edge Servers Remove It
```

Large CDNs also support:

- Purge by URL
- Purge by Tags (Surrogate Keys)

---

# Redis vs Memcached

| Feature | Redis | Memcached |
|----------|--------|-----------|
| Persistence | Yes | No |
| Data Types | Many | Key-Value |
| Replication | Yes | Limited |
| Pub/Sub | Yes | No |
| Primary Use | Most Common | Simple Caching |