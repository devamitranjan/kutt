# Part 4: System Design Interview Scenarios & Practice

## 🎯 Interview Question Mapping

### Classic Question: "Design a URL Shortener like bit.ly"

**Kutt provides a perfect real-world implementation to reference during interviews.**

---

## 📋 Interview Structure & Talking Points

### 1. Requirements Gathering (5 minutes)

**Functional Requirements:**
```javascript
// Reference Kutt's feature set
✅ Shorten long URLs → server/handlers/links.handler.js:create()
✅ Redirect short URLs → server/handlers/links.handler.js:redirect()
✅ Custom aliases → customurl parameter in create()
✅ Analytics & statistics → server/queues/visit.js
✅ User accounts & management → server/models/user.model.js
✅ Expiration dates → expire_in field in links table
✅ Password protection → password field with bcrypt hashing
✅ Custom domains → server/models/domain.model.js
```

**Non-Functional Requirements:**
```javascript
// Scale estimates based on Kutt's architecture
- 100M URLs shortened per day = ~1,200 QPS writes
- 10:1 read/write ratio = ~12,000 QPS reads
- 99.9% availability (8.76 hours downtime/year)
- <100ms redirect latency
- Data retention: 5 years = ~180B URLs total
```

### 2. High-Level Architecture (8 minutes)

**System Overview:**
```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   CDN/CloudFlare│────│  Load Balancer  │────│   Web Servers   │
│   (Static Assets)│    │   (nginx/ALB)   │    │  (Express.js)   │
└─────────────────┘    └─────────────────┘    └─────────────────┘
                                │                       │
                                ▼                       ▼
                       ┌─────────────────┐    ┌─────────────────┐
                       │   Redis Cache   │    │   Message Queue │
                       │   (15min TTL)   │    │  (Bull/Redis)   │
                       └─────────────────┘    └─────────────────┘
                                │                       │
                                ▼                       ▼
                       ┌─────────────────┐    ┌─────────────────┐
                       │   Database      │    │  Analytics DB   │
                       │ (PostgreSQL)    │    │  (Time-series)  │
                       └─────────────────┘    └─────────────────┘
```

**Reference Kutt's actual implementation:**
```javascript
// server/server.js - Request flow
app.use(helmet());                    // Security layer
app.use(passport.initialize());       // Authentication
app.use("/api/v2", routes.api);      // API routes
app.get("/:id", links.redirect);     // Core redirect functionality
```

### 3. Database Design (10 minutes)

**Schema Design (Reference Kutt's models):**
```sql
-- Core entities from server/models/
CREATE TABLE users (
  id SERIAL PRIMARY KEY,
  email VARCHAR UNIQUE NOT NULL,
  password VARCHAR NOT NULL,
  role ENUM('user', 'admin') DEFAULT 'user',
  apikey VARCHAR,
  created_at TIMESTAMP DEFAULT NOW()
);

CREATE TABLE links (
  id SERIAL PRIMARY KEY,
  address VARCHAR(50) NOT NULL,        -- Short identifier
  target VARCHAR(2040) NOT NULL,       -- Original URL
  user_id INTEGER REFERENCES users(id),
  domain_id INTEGER REFERENCES domains(id),
  visit_count INTEGER DEFAULT 0,       -- Denormalized counter
  password VARCHAR,                    -- Optional protection
  expire_in TIMESTAMP,                 -- Optional expiration
  created_at TIMESTAMP DEFAULT NOW(),
  
  -- Composite index for fast lookups
  INDEX idx_address_domain (address, domain_id)
);

CREATE TABLE visits (
  id SERIAL PRIMARY KEY,
  link_id INTEGER REFERENCES links(id),
  user_id INTEGER REFERENCES users(id),
  total INTEGER DEFAULT 0,
  countries JSONB,                     -- Geographic data
  referrers JSONB,                     -- Traffic sources
  br_chrome INTEGER DEFAULT 0,         -- Browser breakdown
  os_windows INTEGER DEFAULT 0,        -- OS breakdown
  created_at TIMESTAMP DEFAULT NOW()
);
```

**Indexing Strategy:**
```javascript
// Reference server/migrations/20241223062111_indexes.js
"I'll create a composite index on (address, domain_id) since that's our most 
frequent lookup pattern. Based on Kutt's implementation, this covers 99% of 
redirect queries with O(log n) performance."

// Additional indexes for admin queries
- user_id index for user's links
- created_at index for temporal queries  
- banned index for moderation
```

### 4. API Design (5 minutes)

**RESTful API (Reference Kutt's routes):**
```javascript
// server/routes/link.routes.js
POST   /api/v2/links          // Create short URL
GET    /api/v2/links          // List user's URLs  
GET    /api/v2/links/:id      // Get URL details
PUT    /api/v2/links/:id      // Update URL
DELETE /api/v2/links/:id      // Delete URL
GET    /api/v2/links/:id/stats // Get analytics

// Core redirect endpoint
GET    /:id                   // Redirect to target URL
```

**Request/Response Examples:**
```javascript
// Create URL request
POST /api/v2/links
{
  "target": "https://example.com/very/long/url",
  "customurl": "mylink",
  "description": "My custom link",
  "password": "secret123",
  "expire_in": "2024-12-31T23:59:59Z"
}

// Response
{
  "id": "abc123",
  "address": "mylink", 
  "target": "https://example.com/very/long/url",
  "visit_count": 0,
  "created_at": "2024-01-15T10:30:00Z"
}
```

### 5. Deep Dive: ID Generation (8 minutes)

**Current Approach (Kutt's implementation):**
```javascript
// server/utils/utils.js
async function generateId(query, domain_id) {
  const address = nanoid(env.LINK_LENGTH); // Default: 6 characters
  const link = await query.link.find({ address, domain_id });
  return link ? generateId(query, domain_id) : address; // Retry on collision
}
```

**Analysis:**
- **Pros:** Simple, works for moderate scale
- **Cons:** Collision checking requires DB query, recursive calls

**Scaling Solutions:**
```javascript
// Option 1: Base62 encoding with counter
function generateId(counter) {
  const chars = 'abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789';
  let result = '';
  let num = counter;
  
  while (num > 0) {
    result = chars[num % 62] + result;
    num = Math.floor(num / 62);
  }
  
  return result.padStart(6, 'a');
}

// Option 2: Pre-generated ID pools
const idPool = new Set();
async function preGenerateIds() {
  while (idPool.size < 10000) {
    const id = nanoid(6);
    if (!await query.link.find({ address: id })) {
      idPool.add(id);
    }
  }
}

// Option 3: Distributed ID generation (Twitter Snowflake-like)
function generateSnowflakeId() {
  const timestamp = Date.now() - EPOCH;
  const machineId = process.env.MACHINE_ID || 1;
  const sequence = getSequence();
  
  return (timestamp << 22) | (machineId << 12) | sequence;
}
```

### 6. Deep Dive: Caching Strategy (8 minutes)

**Multi-Level Caching (Reference Kutt's implementation):**
```javascript
// server/queries/link.queries.js
async function find(match) {
  // L1: Redis Cache (15-minute TTL)
  if (env.REDIS_ENABLED) {
    const key = redis.key.link(match.address, match.domain_id);
    const cached = await redis.client.get(key);
    if (cached) return JSON.parse(cached);
  }
  
  // L2: Database
  const link = await knex("links")
    .select(...selectable)
    .where(match)
    .first();
  
  // Cache the result
  if (link && env.REDIS_ENABLED) {
    redis.client.set(key, JSON.stringify(link), "EX", 900);
  }
  
  return link;
}
```

**Cache Key Strategy:**
```javascript
// server/redis.js - Hierarchical naming
const key = {
  link: (address, domain_id) => `l:${address}:${domain_id || ""}`,
  user: (id) => `u:${id}`,
  stats: (link_id) => `s:${link_id}`
};
```

**Cache Invalidation:**
```javascript
// Write-through pattern with proactive invalidation
async function updateLink(match, update) {
  // Get affected links for cache invalidation
  const links = await knex("links").select('*').where(match);
  
  // Update database
  await knex("links").where(match).update(update);
  
  // Invalidate cache
  links.forEach(redis.remove.link);
}
```

### 7. Deep Dive: Analytics & Async Processing (6 minutes)

**Non-Blocking Analytics (Reference Kutt's queue system):**
```javascript
// server/handlers/links.handler.js
async function redirect(req, res) {
  const link = await query.link.find({ address });
  
  // CRITICAL: Redirect immediately (don't block on analytics)
  res.redirect(link.target);
  
  // Queue analytics processing asynchronously
  if (link.user_id && !isBot(req.headers["user-agent"])) {
    queue.visit.add({
      userAgent: req.headers["user-agent"],
      ip: req.ip,
      country: req.get("cf-ipcountry"),
      referrer: req.get("Referrer"),
      link
    });
  }
}
```

**Background Processing:**
```javascript
// server/queues/visit.js
module.exports = function({ data }) {
  return Promise.all([
    // Fast counter increment (denormalized)
    query.link.incrementVisit({ id: data.link.id }),
    
    // Detailed analytics processing
    query.visit.add({
      link_id: data.link.id,
      browser: parseBrowser(data.userAgent),
      country: parseCountry(data.ip),
      referrer: parseReferrer(data.referrer)
    })
  ]);
}
```

### 8. Scaling Bottlenecks & Solutions (8 minutes)

**Current Bottlenecks:**
1. **Single Database** → Read replicas, sharding
2. **ID Generation** → Pre-generated pools, distributed generation
3. **Cache Stampede** → Distributed locking
4. **Analytics Processing** → Separate service, time-series DB

**Scaling Solutions:**
```javascript
// 1. Database Read Replicas
const readDB = knex({ connection: READ_REPLICA_URL });
const writeDB = knex({ connection: PRIMARY_URL });

async function find(match) {
  return readDB("links").where(match).first();
}

async function create(params) {
  return writeDB("links").insert(params);
}

// 2. Horizontal Sharding
function getShardForUser(userId) {
  return `shard_${userId % 4}`;
}

// 3. Distributed Caching
const cluster = new Redis.Cluster([
  { host: 'cache1.redis.com' },
  { host: 'cache2.redis.com' },
  { host: 'cache3.redis.com' }
]);

// 4. Separate Analytics Service
const analyticsQueue = new Queue('analytics', {
  redis: ANALYTICS_REDIS_URL
});
```

---

## 🎤 Mock Interview Script

### Opening (2 minutes)
**Interviewer:** "Design a URL shortener that can handle 100 million URLs per day."

**Your Response:**
> "I'll design this based on a production system I've studied called Kutt. Let me start by clarifying requirements and then walk through the architecture, referencing actual implementation patterns."

### Requirements (3 minutes)
**You:** 
> "For functional requirements, I'll assume we need URL shortening, redirection, custom aliases, analytics, and user accounts - similar to bit.ly. For scale, 100M URLs/day is about 1,200 QPS writes and assuming a 10:1 read ratio, that's 12,000 QPS reads. I'll target 99.9% availability and sub-100ms redirect latency."

### Architecture (5 minutes)
**You:**
> "I'll use a layered architecture with load balancers, web servers, caching, and databases. The request flow is: Client → CDN → Load Balancer → Web Server → Cache → Database. For the web layer, I'll use Express.js with middleware for security, authentication, and routing - just like in the Kutt implementation."

### Database Design (8 minutes)
**You:**
> "The core entities are Users, Links, and Visits. The Links table has an address field for the short identifier, target for the original URL, and a composite index on (address, domain_id) for O(log n) lookups. I'll denormalize the visit count on the Links table for performance, and use a separate Visits table for detailed analytics with JSONB fields for flexible data."

### Deep Dive: Caching (5 minutes)
**You:**
> "I'll implement a cache-aside pattern with Redis. The key strategy uses hierarchical naming like 'l:address:domain_id' for links. TTL is 15 minutes to balance freshness and performance. On updates, I'll proactively invalidate affected cache entries to maintain consistency."

### Deep Dive: Analytics (5 minutes)
**You:**
> "Analytics processing is asynchronous to avoid blocking redirects. When a user clicks a short link, I immediately redirect them and queue the analytics processing using Bull queues with Redis. The background worker parses user agents, does GeoIP lookups, and stores detailed statistics."

### Scaling Discussion (7 minutes)
**You:**
> "For 12,000 QPS reads, I'd add read replicas and potentially shard by user_id. The cache hit rate should be 90%+ for popular links. For writes, I'd use pre-generated ID pools to avoid collision checking. Analytics would move to a separate service with a time-series database for better performance."

### Closing (5 minutes)
**Interviewer:** "How would you monitor this system?"

**You:**
> "I'd track cache hit rates, database connection pool usage, queue depths, and response times. Key alerts would be cache hit rate below 85%, queue depth above 1000, or response time above 200ms. I'd also monitor the ID pool size to ensure we never run out of pre-generated IDs."

---

## 🔧 Practice Exercises

### Exercise 1: Explain the Code Flow
Walk through this exact flow from Kutt:
```javascript
// 1. Request comes in
app.get("/:id", asyncHandler(links.redirect));

// 2. Handler processes
async function redirect(req, res) {
  const link = await query.link.find({ address });
  res.redirect(link.target);
  queue.visit.add({ /* analytics */ });
}

// 3. Query checks cache then DB
async function find(match) {
  const cached = await redis.client.get(key);
  if (cached) return JSON.parse(cached);
  return knex("links").where(match).first();
}
```

### Exercise 2: Calculate Storage Requirements
```javascript
// Based on Kutt's schema
const linkSize = 200; // bytes per link record
const dailyLinks = 100_000_000;
const retentionYears = 5;

const totalLinks = dailyLinks * 365 * retentionYears;
const storageGB = (totalLinks * linkSize) / (1024 ** 3);

console.log(`Storage needed: ${storageGB.toFixed(2)} GB`);
// Answer: ~3.4 TB for 5 years
```

### Exercise 3: Design Cache Warming Strategy
```javascript
// Pre-warm cache with popular links
async function warmCache() {
  const popularLinks = await knex("links")
    .where('visit_count', '>', 1000)
    .orderBy('visit_count', 'desc')
    .limit(10000);
    
  for (const link of popularLinks) {
    const key = redis.key.link(link.address, link.domain_id);
    await redis.client.set(key, JSON.stringify(link), 'EX', 900);
  }
}
```

---

## 📊 Key Metrics to Mention

### Performance Metrics
- **Redirect Latency:** <100ms (P99)
- **Cache Hit Rate:** >90% for popular links
- **Database Connection Pool:** 80% utilization max
- **Queue Processing:** <1 second lag

### Scale Metrics  
- **QPS Capacity:** 15,000 reads, 1,500 writes
- **Storage Growth:** ~2GB/day for 100M URLs
- **Cache Memory:** 4GB Redis cluster
- **Database Size:** 200GB for 1B links

### Reliability Metrics
- **Availability:** 99.9% (8.76 hours downtime/year)
- **Error Rate:** <0.1% for redirects
- **Recovery Time:** <5 minutes for cache failures
- **Backup Frequency:** Every 6 hours

---

## 🎯 Common Follow-up Questions

### Q: "How would you handle viral links?"
**A:** "Cache warming, CDN integration, and auto-scaling based on queue depth. Kutt's Redis caching would handle most viral traffic, but I'd add CloudFlare for global distribution."

### Q: "What about malicious URLs?"
**A:** "Kutt has a banned domains table and manual reporting. I'd add real-time URL scanning, reputation services, and automated takedown workflows."

### Q: "How do you ensure data consistency?"
**A:** "ACID transactions for critical operations, foreign key constraints with CASCADE deletes, and cache invalidation on updates. Kutt's approach of immediate cache invalidation works well."

### Q: "What's your disaster recovery plan?"
**A:** "Database replication across regions, Redis persistence with AOF, and automated failover. Recovery time objective of 15 minutes, recovery point objective of 5 minutes."

This interview guide gives you concrete code examples and real-world patterns to reference, making your system design explanations much more credible and detailed.