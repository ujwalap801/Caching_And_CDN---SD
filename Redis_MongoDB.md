Short Interview Answer

MongoDB is the primary database (source of truth), while Redis is used as a cache to reduce database load and improve response time. MongoDB stores permanent data, whereas Redis stores temporary copies of frequently accessed data in memory.

Why isn't MongoDB enough?

MongoDB is much faster than many traditional relational databases for certain workloads, but it is still a database, not a dedicated cache.

Let's compare:

MongoDB Redis
Stores permanent data Stores temporary data
Primary database Cache
Disk-based storage (with RAM caching) Primarily RAM-based
Queries documents Key-value lookups
Source of truth Not the source of truth

Even though MongoDB keeps frequently accessed data in memory (its internal cache), every query still goes through the database engine.

Example: Instagram User Profile

Suppose Virat Kohli's profile is opened by 5 million users today.

Without Redis:

Users
|
Application
|
MongoDB

Every request hits MongoDB.

5,000,000 Requests

↓

MongoDB

MongoDB now has to process 5 million read operations.

With Redis:

Users
|
Application
|
Redis
|
MongoDB

Flow:

First Request

↓

MongoDB

↓

Redis

↓

Next 4,999,999 Requests

↓

Redis

Now MongoDB receives only one read for that profile (until the cache expires or is invalidated).

Real Architecture
User
|
Load Balancer
|
Application Server
|
--------------------
| |
Redis MongoDB
(Cache) (Permanent Data)
Request Flow

Suppose a user requests:

GET /users/101
Step 1: Check Redis
Redis

↓

User Found?

If Yes:

Return Data

Done

This takes around 1 ms.

Step 2: Cache Miss

If not found:

Redis

↓

Miss

↓

MongoDB

↓

Return Data

↓

Store in Redis

↓

Return to User

The next request is fast.

Why not query MongoDB every time?

Imagine:

100,000 Requests/sec

Without Redis:

100,000 MongoDB Queries/sec

With Redis:

95,000 Redis

5,000 MongoDB

MongoDB handles far less load.

Doesn't MongoDB already have a cache?

Yes.

MongoDB uses an internal cache (through the WiredTiger storage engine) to keep frequently accessed data in RAM.

However, this is not the same as Redis.

MongoDB's cache:

Speeds up disk access
Is managed internally by MongoDB
Still requires MongoDB to process every query

Redis:

Sits in front of the database
Prevents many requests from reaching MongoDB at all
Is optimized for extremely fast key-based access

Think of it like this:

MongoDB Cache

User

↓

MongoDB

↓

Internal Cache

MongoDB is still involved.

With Redis:

User

↓

Redis

↓

MongoDB

Many requests never reach MongoDB.

What data do we cache?

Good candidates:

✅ User profiles

✅ Product details

✅ Blog posts

✅ Search results

✅ Trending videos

✅ Categories

✅ API responses

Avoid caching:

❌ OTPs

❌ Payment status

❌ Bank balances

❌ Rapidly changing inventory (unless carefully managed)

Example: Amazon Product

Product:

iPhone 16

Millions of users open it.

Without Redis:

Users

↓

MongoDB

Millions of reads.

With Redis:

First User

↓

MongoDB

↓

Redis

↓

Everyone Else

↓

Redis
Cache-Aside Pattern (Most Common)

1. User requests product

2. Check Redis

3. If found → return

4. If not found

   ↓

   MongoDB

   ↓

Save in Redis

      ↓

Return

This is the most commonly used caching pattern in production.

When don't we need Redis?

If your application:

Has very low traffic
Has only a few hundred users
Doesn't have repeated reads
Doesn't have performance issues

then MongoDB alone may be sufficient.

Example:

College Project

↓

500 Users

↓

MongoDB Only

Adding Redis would increase complexity without much benefit.

When should we add Redis?

Add Redis when:

Read traffic is high
The same data is requested repeatedly
Database CPU is high
Response times need improvement
You want to reduce database load
The application needs to scale
Interview Question
If MongoDB is already fast, why do we still use Redis?

A strong answer is:

"MongoDB is optimized for storing and querying permanent data, while Redis is optimized for serving frequently accessed data from memory with extremely low latency. Even though MongoDB has its own internal cache, every request still goes through the database engine. By placing Redis in front of MongoDB, we can serve most repeated requests directly from Redis, reducing database load and improving scalability. MongoDB remains the source of truth, and Redis acts as a high-speed cache."

This answer demonstrates that you understand the different responsibilities of a database and a cache, which is exactly what interviewers look for in system design discussions.
