# Caching Interview Questions

Interview Questions with Answers
Q1 What is caching?

Answer: Storing frequently accessed data in fast memory to reduce latency and database load.

Q2 Why use Redis?

Answer: In-memory, extremely fast, supports advanced data structures, replication, and optional persistence.

Q3 Cache Hit?

Answer: Data found in cache.

Q4 Cache Miss?

Answer: Data absent in cache; fetch from DB and populate cache.

Q5 What is TTL?

Answer: The lifetime of a cache entry before it expires automatically.

Q6 What is cache invalidation?

Answer: Removing or refreshing stale cache entries when source data changes.

Q7 Why is cache invalidation difficult?

Answer: Multiple distributed cache layers, concurrent writes, propagation delays, and race conditions make it hard to keep every cache consistent.

Q8 LRU vs LFU?

LRU: Removes least recently used data.

LFU: Removes least frequently used data.

Q9 What is Cache Aside?

Most common pattern.

Application checks cache first; on a miss it loads from the database and stores the result in cache.

Q10 What is Write Through?

Write to cache and database simultaneously.

Q11 Write Back?

Write to cache immediately; database update happens asynchronously.

Q12 Write Around?

Write only to the database. Cache is populated on a later read.

Q13 What is CDN?

A globally distributed network that caches content close to users to reduce latency and offload origin servers.

Q14 Difference between Redis and CDN?
Redis CDN
Dynamic data Mostly static or cacheable HTTP content
Internal application cache Internet edge cache
In-memory key-value store Global edge server network
Q15 What is a Cache Stampede?

Many requests hit the database simultaneously after a popular cache entry expires.

Q16 What is Cache Avalanche?

Many cache entries expire at the same time, overwhelming the backend.

Q17 What is Cache Penetration?

Repeated requests for non-existent data bypass the cache and hit the database.

Q18 What is a Hot Key?

A single cache key receives extremely high traffic, potentially overloading one cache node.

Q19 Where do you place caches?

Browser → CDN → Load Balancer/Reverse Proxy → Application Cache → Redis/Memcached → Database.
Q20 Which cache pattern is most common?

Cache-Aside (Lazy Loading) is the most widely used application caching pattern in production systems and interviews.
Q1. What is caching?
Answer

Caching is the process of storing frequently accessed data in a fast storage layer, usually memory, so future requests can be served without accessing the slower database or backend service.

Example:

Without Cache

User
|
Application
|
Database (50 ms)

Response = 50 ms

With cache

User
|
Application
|
Redis (1 ms)

Response = 1 ms

Benefits:

Faster response time
Reduced database load
Better scalability
Lower infrastructure cost
Q2. Explain Cache Hit vs Cache Miss.
Answer

A Cache Hit occurs when the requested data is already available in the cache.

User
|
Redis
|
Data Found

Time:

~1 ms

A Cache Miss occurs when the data is not found in the cache.

User
|
Redis
|
Miss
|
Database
|
Return Data
|
Store in Cache

Time:

30–100 ms

Interview Tip:

Say:

"A good production system should aim for a cache hit ratio above 90% for frequently accessed data."

Q3. Why do we use caching?
Answer

Caching improves system performance by reducing expensive database calls.

Benefits:

Faster response
Less database load
Better scalability
Better user experience
Lower infrastructure cost

Example:

1 Million Requests

Without Cache

↓

1 Million DB Queries

With Cache

↓

950,000 Redis

50,000 DB
Q4. When should you NOT cache data?
Answer

Don't cache data that changes very frequently or must always be accurate.

Examples:

❌ OTP

❌ Bank balance

❌ Payment status

❌ Live stock prices

❌ Real-time inventory

Reason:

Serving stale data can cause serious problems.

Interview Tip

Mention:

"If consistency is more important than speed, I prefer reading directly from the database."

Q5. What is TTL?
Answer

TTL stands for Time To Live.

It specifies how long data remains in cache before it expires automatically.

Example:

Product Cache

TTL = 10 minutes

After 10 minutes

Cache expires

↓

Next request

↓

Database

↓

Cache updated

Why use TTL?

Prevent stale data
Automatic cleanup
Memory management
Q6. What is Cache Invalidation?
Answer

Cache invalidation is the process of removing or updating cached data after the original data changes.

Example

Database

Laptop Price = ₹80,000

Cache

₹80,000

Price updated

Database

₹75,000

Cache

Still ₹80,000

Wrong.

Need cache invalidation.

Interview Tip

Say:

"Cache invalidation ensures cache consistency with the source of truth."

Q7. Why is Cache Invalidation difficult?
Answer

In distributed systems multiple cache servers may store the same data.

Redis-1

Redis-2

Redis-3

Redis-4

When user updates profile

Need to update

All Redis nodes.

Challenges

Network delay
Concurrent updates
Race conditions
Multiple cache layers
CDN caches

This is why people say

"Cache invalidation is one of the two hard problems in computer science."

Q8. Explain Cache-Aside Pattern.
Answer

Also called

Lazy Loading

Flow

Read Request

↓

Cache

↓

Hit?

Yes

↓

Return

No

↓

Database

↓

Update Cache

↓

Return

Advantages

Most popular
Easy implementation
Cache only what is used

Disadvantages

First request is slow
Possible stale data

Used by

Facebook
Amazon
Netflix
Instagram

Interview Tip

If interviewer asks

Which cache strategy is most common?

Answer

Cache-Aside.

Q9. Explain Write-Through Cache.
Answer

Whenever data is written

Application

↓

Database

AND

↓

Cache

Advantages

Cache always updated
Strong consistency

Disadvantages

Every write updates cache
Higher write latency

Good for

User profile
Product details
Q10. Explain Write-Back (Write-Behind)
Answer

Write first goes to cache.

Database updated later.

Write

↓

Cache

↓

Async

↓

Database

Advantages

Very fast writes

Disadvantages

Cache crash may lose data.

Good for

Analytics

Logs

Metrics

Q11. Explain Write-Around Cache.
Answer

Write only updates database.

Write

↓

Database

(No Cache)

Later

Read

↓

Database

↓

Cache

Advantages

Avoid unnecessary cache pollution.

Disadvantages

First read is slow.

Good for

Write-heavy applications.

Q12. Compare all Cache Strategies.
Feature Cache Aside Write Through Write Back Write Around
Read Speed Fast Fast Fast Slow First Time
Write Speed Normal Slow Fast Fast
Cache Consistency Medium High Low-Medium Medium
Complexity Low Medium High Medium
Most Common ✅ Yes Sometimes Less Common Less Common

Interview Tip

Remember

Read Heavy

↓

Cache Aside

Write Heavy

↓

Write Around

Need Strong Consistency

↓

Write Through

Need Fast Writes

↓

Write Back
Q13. How do you handle stale cache?
Answer

Methods

1 TTL

Expire after few minutes.

2 Update cache after DB write
DB Updated

↓

Update Cache
3 Delete cache
DB Updated

↓

Delete Cache

↓

Next Read

↓

DB

↓

Cache
4 Event Driven
Database

↓

Kafka

↓

Redis Update

Common in microservices.

Interview Tip

Say

"Delete cache after successful DB update is often simpler and avoids race conditions."

Q14. What is Cache Stampede?
Answer

One popular cache expires.

Millions request simultaneously.

Cache Expired

↓

1000 Requests

↓

Database

↓

Crash

Solutions

Distributed Lock

Only one request loads DB.

Others wait.

Request Coalescing

Merge identical requests.

Background Refresh

Refresh before expiry.

Random TTL

Avoid simultaneous expiration.

Q15. What is Cache Avalanche?
Answer

Many cache keys expire together.

100,000 Keys

↓

Expired

↓

Database Flood

Solution

Random TTL.

Q16. What is Cache Penetration?
Answer

Users repeatedly request data that doesn't exist.

Product99999999

↓

Cache Miss

↓

Database

↓

Not Found

Every request reaches DB.

Solutions

Cache null values
Bloom Filter
Q17. What is a Hot Key?
Answer

One key receives huge traffic.

Example

IPL Final Score

↓

10 Million Requests

One Redis node overloaded.

Solutions

Replicate hot key
Local cache
Sharding
Never expire hot keys
Q18. Design caching for an E-commerce website.
Answer

Architecture

User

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

Cache

Product details
Product images
Categories
Reviews
Recommendations

Don't cache

Payment
Inventory count
OTP

TTL

Data TTL
Products 30 min
Images 1 day
Categories 6 hours
Reviews 10 min
Cart Session or 30 min
Q19. Design caching for Instagram Feed.
Answer

Cache

Feed

↓

Redis

Cache

User profile
Feed
Followers
Likes
Stories
Comments

Flow

User

↓

Redis

↓

Database

↓

Redis

Trending users

Keep in cache longer.

Q20. Explain CDN.
Answer

CDN stands for

Content Delivery Network.

It stores content closer to users.

Without CDN

India

↓

USA Server

↓

200 ms

With CDN

India

↓

Mumbai Edge

↓

20 ms

Benefits

Faster content delivery
Lower latency
Reduced origin traffic
Better availability
Q21. CDN Architecture
Origin Server

↓

CDN

↓

Edge Server

↓

User

First request

Edge

↓

Origin

↓

Store

↓

Return

Next request

Edge

↓

Return
Q22. CDN Cache Invalidation

Methods

TTL

Expire after 1 hour

Purge

Delete

image.png

Versioning

style_v2.css

instead of

style.css

Very common.

Q23. What should CDN cache?

Cache

✅ Images

✅ CSS

✅ JS

✅ Fonts

✅ Videos

✅ PDFs

Sometimes

HTML

Don't cache

❌ Personalized pages

❌ Payment pages

❌ Banking

❌ OTP

Q24. Redis vs Memcached
Feature Redis Memcached
Storage Memory Memory
Persistence Yes No
Replication Yes Limited
Data Types Rich Simple Key-Value
Pub/Sub Yes No
Transactions Yes No
Most Used ✅ Less

Interview answer

"I generally prefer Redis because it supports persistence, replication, advanced data structures, Pub/Sub, and high availability. Memcached is simpler and can be a good choice when only basic key-value caching is required."

Q25. How do you choose TTL?
Answer

Choose TTL based on how often data changes and how much stale data is acceptable.

Data TTL
User Profile 30 min
Product 15–30 min
Product Image 24 hours
Categories 6 hours
Homepage 5 min
Trending Feed 1–5 min
News 30–60 sec
Live Cricket Score Don't cache or use a very short TTL (1–5 sec)
OTP Don't cache
Bank Balance Usually don't cache
Q26. If the interviewer asks: "How would you design a scalable caching layer?"

A strong answer is:

Place a CDN in front for static assets (images, CSS, JS).
Use a load balancer to distribute traffic.
Use Cache-Aside with Redis for application data.
Set appropriate TTLs based on data volatility.
Invalidate or update cache after database writes.
Prevent cache stampedes using distributed locks, request coalescing, or stale-while-revalidate.
Use Redis clustering and replication for scalability and high availability.
Monitor cache hit ratio, latency, memory usage, and eviction rates.
Fall back gracefully to the database if the cache is unavailable.
Keep the database as the source of truth.
