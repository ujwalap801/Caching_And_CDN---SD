# Why Do We Use Redis for Caching? Why Not MySQL?

A strong interview answer explains:

- Why Redis is fast
- Why Redis is better than MySQL for caching
- When to choose alternatives

---

# Why Do We Need a Cache?

Suppose your application receives **100,000 requests per second**.

## Without Cache

```text
User
   |
Application
   |
MySQL Database
```

Every request goes to MySQL.

### Problems

- Database becomes overloaded
- High latency
- Expensive disk I/O
- Slow response times

### Example

```text
100,000 Requests

↓

100,000 Database Queries
```

---

## With Redis Cache

```text
User
   |
Application
   |
Redis
   |
MySQL
```

### Request Flow

```text
User requests profile

↓

Redis

↓

Found?

YES
 ↓
Return immediately

NO
 ↓
MySQL
 ↓
Save to Redis
 ↓
Return
```

If **95% of requests are cache hits**:

```text
100,000 Requests

↓

95,000 Redis

5,000 MySQL
```

The database load drops dramatically.

---

# Why Redis?

Redis stands for **REmote DIctionary Server**.

It is an **in-memory key-value data store**.

Unlike MySQL, Redis stores data primarily in **RAM**.

---

# Why Is Redis So Fast?

## 1. In-Memory Storage

MySQL stores data on disk.

```text
Hard Disk / SSD
```

Redis stores data in RAM.

```text
RAM
```

### Approximate Access Times

| Storage | Access Time |
|----------|------------|
| RAM | ~100 nanoseconds |
| SSD | ~100 microseconds |
| HDD | ~5–10 milliseconds |

RAM is **orders of magnitude faster** than disk.

---

## 2. Simple Key-Value Lookup

Redis stores data like:

```text
"user:101"

↓

{
  name: "John",
  age: 25
}
```

Retrieve it with:

```text
GET user:101
```

Redis directly locates the key.

MySQL typically:

- Parses SQL
- Optimizes the query
- Checks indexes
- Reads data pages

Redis avoids this overhead.

---

## 3. No Joins

MySQL supports relational queries like:

```sql
SELECT *
FROM Users
JOIN Orders
JOIN Products;
```

Redis does **not** perform relational joins.

Instead:

```text
GET product:100
```

This simplicity makes reads extremely fast.

---

## 4. Optimized Data Structures

Redis supports much more than strings.

Supported data types include:

- Strings
- Lists
- Hashes
- Sets
- Sorted Sets
- Bitmaps
- HyperLogLog
- Streams

### Example: Leaderboard

```text
Player A → 1000

Player B → 900
```

A **Sorted Set** allows Redis to instantly return the top players.

---

## 5. Single-Threaded Command Execution

A common interview question:

> **Why is Redis single-threaded?**

Redis processes commands sequentially.

### Benefits

- No locks
- No deadlocks
- No thread contention
- Predictable performance

Redis also uses highly efficient I/O mechanisms, enabling it to handle very high request rates.

---

# Redis vs MySQL

| Feature | Redis | MySQL |
|----------|--------|--------|
| Storage | RAM | Disk |
| Speed | Extremely Fast | Slower |
| SQL | ❌ No | ✅ Yes |
| Joins | ❌ No | ✅ Yes |
| Transactions | Limited | Full ACID |
| Best For | Caching | Persistent Storage |

---

## Interview Answer

> Redis is used for caching because it stores data in memory, providing microsecond-level access times. MySQL stores data on disk and is designed for durable relational storage rather than ultra-fast repeated reads.

---

# Example: User Login

## Without Redis

```text
Login

↓

Database

↓

Database

↓

Database
```

Thousands of users repeatedly hit the database.

---

## With Redis

```text
First Login

↓

Database

↓

Redis

↓

Next Logins

↓

Redis
```

The database load is significantly reduced.

---

# Example: Amazon Product Page

Millions of users view the same product.

## Without Cache

```text
Product

↓

MySQL

↓

Millions of Queries
```

---

## With Redis

```text
First User

↓

MySQL

↓

Redis

↓

Millions of Users

↓

Redis
```

---

# What Happens if Redis Restarts?

Redis stores data in memory.

```text
Server Restart

↓

Memory Cleared

↓

Cache Empty
```

Next request:

```text
Redis Miss

↓

MySQL

↓

Redis Updated
```

Redis can optionally persist data to disk, but caching systems commonly accept cache loss because the cache can be rebuilt.

---

# Why Not Cache Everything?

RAM is expensive.

Example:

```text
16 GB RAM

vs

16 GB SSD
```

RAM costs much more.

Cache only:

- Frequently accessed data
- Expensive-to-compute data
- Read-heavy data

---

# Alternatives to Redis

## 1. Memcached

A popular distributed caching solution.

```text
Application

↓

Memcached

↓

Database
```

### Advantages

- Very simple
- Extremely fast
- Easy horizontal scaling

### Disadvantages

- Only key-value pairs
- No persistence
- Fewer features

### Best For

- Session caching
- Simple object caching

---

## 2. Local (In-Process) Cache

Examples:

- Java `HashMap`
- Python `dict`

### Flow

```text
Application

↓

Memory

↓

Database
```

### Advantages

- Fastest possible access
- No network calls

### Disadvantages

- Every server maintains its own cache
- Data may become inconsistent

Example:

```text
Server A

Product = ₹100

Server B

Product = ₹120
```

---

## 3. Redis vs Memcached

| Feature | Redis | Memcached |
|----------|--------|------------|
| Persistence | ✅ Yes | ❌ No |
| Data Types | Many | Strings Only |
| Pub/Sub | ✅ Yes | ❌ No |
| Replication | ✅ Yes | Limited |
| Most Common Today | ✅ Yes | Less Common |

---

## 4. CDN Cache

Used for static content.

Stores:

- Images
- CSS
- JavaScript
- Videos
- Fonts

### Example

```text
User

↓

CDN

↓

Origin Server
```

Popular CDNs:

- Cloudflare
- Amazon CloudFront
- Akamai
- Fastly

---

## 5. Browser Cache

Stores resources on the user's device.

Example:

```text
Logo.png

↓

Browser Cache
```

The next page load may not contact the server.

---

## 6. Database Cache

Many databases cache frequently accessed pages internally.

Example:

```text
MySQL Buffer Pool

↓

Frequently Accessed Data in Memory
```

This differs from Redis because it is managed internally by the database.

---

## 7. Application Cache Libraries

Many programming languages provide in-process caching libraries.

Examples:

| Language | Library |
|-----------|----------|
| Java | Caffeine, Ehcache |
| .NET | MemoryCache |
| Python | functools.lru_cache |
| Go | Ristretto |

Useful for local caching within a single service.

---

# Which Cache Should You Use?

| Scenario | Best Choice |
|-----------|-------------|
| User Sessions | Redis |
| Product Catalog | Redis |
| Static Images | CDN |
| CSS / JavaScript | CDN + Browser Cache |
| API Responses | Redis |
| Frequently Used Local Objects | In-Process Cache |
| Small Single-Server Application | Local Cache |
| Simple Distributed Key-Value Cache | Memcached |

---

# Interview Question

## Why Redis and Not MySQL for Caching?

### Answer

> Redis is designed for extremely fast in-memory access, making it ideal for caching frequently requested data. MySQL is optimized for durable relational storage on disk. By serving most read requests from Redis, we reduce database load, improve response times from milliseconds to microseconds, and make the application more scalable. MySQL remains the source of truth, while Redis acts as a temporary high-speed cache.

---

# Interview Question

## Can Redis Replace MySQL?

### Answer

**No.**

Redis is **not** a replacement for a relational database.

### Use MySQL (or PostgreSQL) For

- Permanent data
- Transactions
- Relationships
- ACID guarantees

### Use Redis For

- Caching
- Sessions
- Rate limiting
- Leaderboards
- Queues
- Frequently accessed data

---

# Typical Production Architecture

```text
Client
   |
Load Balancer
   |
Application
   |
Redis (Cache)
   |
MySQL (Source of Truth)
```

### In This Architecture

- Redis provides **speed**.
- MySQL provides **durability and consistency**.

Together, they deliver both **high performance** and **reliable data storage**, making this architecture one of the most common patterns in modern distributed systems.