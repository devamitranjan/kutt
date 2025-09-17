# System Design Learning Guide: Kutt URL Shortener

## Overview
This guide provides a hands-on approach to learning system design through the **Kutt URL Shortener** codebase. Kutt is a modern, production-ready URL shortener that demonstrates key architectural patterns, scalability techniques, and system design principles.

**What you'll learn:**
- Monolithic architecture patterns with clear separation of concerns
- Database design and ORM usage with Knex.js
- Caching strategies with Redis
- Asynchronous processing with Bull queues
- API design and authentication patterns
- Scalability and performance optimization techniques

---

## 🧱 Part 1: Understanding the Architecture

### 1.1 Architectural Pattern Analysis

**Pattern:** Layered Monolithic Architecture with MVC-like separation

```javascript
// server/server.js - Application entry point
const app = express();

// Middleware stack
app.use(helmet({ contentSecurityPolicy: false }));
app.use(cookieParser());
app.use(express.json());
app.use(passport.initialize());

// Route handlers
app.use("/", routes.render);      // HTML routes
app.use("/api/v2", routes.api);   // API routes
app.get("/:id", asyncHandler(links.redirect)); // Link redirection
```

**Key Architectural Layers:**

1. **Presentation Layer** (`server/routes/`, `server/handlers/`)
2. **Business Logic Layer** (`server/handlers/`, `server/queries/`)
3. **Data Access Layer** (`server/models/`, `server/queries/`)
4. **Infrastructure Layer** (`server/redis.js`, `server/knex.js`)

### 1.2 Separation of Concerns

**Routes → Handlers → Queries → Models Pattern:**

```javascript
// server/routes/link.routes.js
router.post("/", validators.createLink, asyncHandler(links.create));

// server/handlers/links.handler.js
async function create(req, res) {
  const link = await query.link.create({
    address, target, user_id: req.user.id
  });
  return res.status(201).send(utils.sanitize.link(link));
}

// server/queries/link.queries.js
async function create(params) {
  let [link] = await knex("links").insert(params, "*");
  return link;
}
```

### 1.3 Dependency Injection Pattern

**Environment Configuration:**
```javascript
// server/env.js - Centralized configuration
const env = cleanEnv(process.env, {
  DB_CLIENT: str({ choices: supportedDBClients, default: "better-sqlite3" }),
  REDIS_ENABLED: bool({ default: false }),
  JWT_SECRET: str({ devDefault: "securekey" })
});
```

**Database Abstraction:**
```javascript
// server/knex.js - Database connection factory
const knex = require("knex")({
  client: env.DB_CLIENT,
  connection: {
    ...(isSQLite && { filename: env.DB_FILENAME }),
    host: env.DB_HOST,
    database: env.DB_NAME
  }
});
```

---

## 🗄️ Part 2: Database Design & Data Modeling

### 2.1 Entity Relationship Design

**Core Entities:**
```javascript
// server/models/user.model.js
users: {
  id: increments().primary(),
  email: string().unique().notNullable(),
  role: enum([ROLES.USER, ROLES.ADMIN]),
  apikey: string(),
  banned: boolean().defaultTo(false)
}

// server/models/link.model.js  
links: {
  id: increments().primary(),
  address: string().notNullable(),        // Short URL identifier
  target: string(2040).notNullable(),     // Original URL
  user_id: integer().references('users.id'),
  domain_id: integer().references('domains.id'),
  visit_count: integer().defaultTo(0),
  password: string(),                     // Optional protection
  expire_in: dateTime()                   // Optional expiration
}

// server/models/visit.model.js
visits: {
  id: increments().primary(),
  link_id: integer().references('links.id'),
  user_id: integer().references('users.id'),
  total: integer().defaultTo(0),
  countries: jsonb(),                     // Geographic data
  referrers: jsonb(),                     // Traffic sources
  br_chrome, br_firefox, br_safari: integer(), // Browser stats
  os_windows, os_macos, os_linux: integer()    // OS stats
}
```

### 2.2 Database Patterns & Optimizations

**Repository Pattern Implementation:**
```javascript
// server/queries/link.queries.js
async function find(match) {
  // 1. Check Redis cache first
  if (match.address && env.REDIS_ENABLED) {
    const key = redis.key.link(match.address, match.domain_id);
    const cachedLink = await redis.client.get(key);
    if (cachedLink) return JSON.parse(cachedLink);
  }
  
  // 2. Query database with joins
  const link = await knex("links")
    .select(...selectable)
    .where(normalizeMatch(match))
    .leftJoin("domains", "links.domain_id", "domains.id")
    .first();
  
  // 3. Cache result
  if (link && env.REDIS_ENABLED) {
    const key = redis.key.link(link.address, link.domain_id);
    redis.client.set(key, JSON.stringify(link), "EX", 60 * 15);
  }
  
  return link;
}
```

**Indexing Strategy:**
```javascript
// Recent migration: server/migrations/20241223062111_indexes.js
exports.up = function(knex) {
  return knex.schema.alterTable('links', function(table) {
    table.index(['address', 'domain_id']); // Composite index for lookups
    table.index('user_id');                // User's links
    table.index('created_at');             // Temporal queries
  });
};
```

### 2.3 Data Validation & Sanitization

**Input Validation:**
```javascript
// server/handlers/validators.handler.js
const createLink = [
  body("target")
    .isURL()
    .isLength({ max: 2040 })
    .withMessage("Please provide a valid URL."),
  body("customurl")
    .optional()
    .isLength({ min: 1, max: 50 })
    .matches(/^[a-zA-Z0-9-_]+$/)
];
```

**Output Sanitization:**
```javascript
// server/utils/utils.js
const sanitize = {
  link: (link) => ({
    id: link.uuid,
    address: link.address,
    target: link.target,
    visit_count: link.visit_count,
    created_at: link.created_at
    // Excludes sensitive fields like password hash
  })
};
```

---

## ⚙️ Part 3: Scalability & Reliability Patterns

### 3.1 Caching Strategy (Redis)

**Multi-level Caching:**
```javascript
// server/redis.js - Cache key strategy
const key = {
  link: (address, domain_id) => `l:${address}:${domain_id || ""}`,
  domain: (address) => `d:${address}`,
  stats: (link_id) => `s:${link_id}`,
  user: (idOrKey) => `u:${idOrKey}`
};

// Cache invalidation on updates
async function update(match, update) {
  // Get links before update for cache invalidation
  let links = []
  if (env.REDIS_ENABLED && (update.address || update.domain_id)) {
    links = await knex("links").select('*').where(match);
  }
  
  await knex("links").where(match).update(update);
  
  // Invalidate affected cache entries
  if (env.REDIS_ENABLED) {
    links.forEach(redis.remove.link);
  }
}
```

### 3.2 Asynchronous Processing (Bull Queues)

**Visit Tracking Queue:**
```javascript
// server/queues/visit.js - Background processing
module.exports = function({ data }) {
  const tasks = [];
  
  // 1. Increment visit counter
  tasks.push(query.link.incrementVisit({ id: data.link.id }));
  
  // 2. Parse user agent and geo data
  const agent = useragent.parse(data.userAgent);
  const country = data.country || geoip.lookup(data.ip)?.country;
  
  // 3. Store detailed analytics
  tasks.push(query.visit.add({
    browser: browser.toLowerCase(),
    country: country || "Unknown",
    link_id: data.link.id,
    user_id: data.link.user_id,
    os: os.toLowerCase(),
    referrer: referrer || "Direct"
  }));

  return Promise.all(tasks);
}

// Usage in link redirect handler
if (link.user_id && !isBot) {
  queue.visit.add({
    userAgent: req.headers["user-agent"],
    ip: req.ip,
    country: req.get("cf-ipcountry"),
    referrer: req.get("Referrer"),
    link
  });
}
```

### 3.3 Rate Limiting & Security

**Rate Limiting Configuration:**
```javascript
// Applied conditionally based on environment
if (env.ENABLE_RATE_LIMIT) {
  const rateLimit = require("express-rate-limit");
  const RedisStore = require("rate-limit-redis");
  
  const limiter = rateLimit({
    store: env.REDIS_ENABLED ? new RedisStore({
      client: redis.client
    }) : undefined,
    windowMs: 15 * 60 * 1000, // 15 minutes
    max: 100 // requests per window
  });
}
```

### 3.4 Database Connection Pooling

**Connection Pool Configuration:**
```javascript
// knexfile.js
module.exports = {
  client: env.DB_CLIENT,
  connection: { /* connection config */ },
  pool: {
    min: env.DB_POOL_MIN,  // Default: 0
    max: env.DB_POOL_MAX   // Default: 10
  }
};
```

---

## 🎯 Part 4: System Design Interview Mapping

### 4.1 Interview Question Mapping

**"Design a URL Shortener like bit.ly"**

This codebase directly answers this classic question:

1. **Functional Requirements:**
   - ✅ Shorten long URLs → `links.create()`
   - ✅ Redirect short URLs → `links.redirect()`
   - ✅ Custom aliases → `customurl` parameter
   - ✅ Analytics → `visits` table + queue processing
   - ✅ User accounts → `users` table + authentication

2. **Non-functional Requirements:**
   - ✅ High availability → Connection pooling, Redis caching
   - ✅ Low latency → Multi-level caching, async processing
   - ✅ Scalability → Queue-based analytics, database indexing

### 4.2 Architecture Overview for Interviews

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Load Balancer │────│   Web Servers   │────│   Redis Cache   │
│   (nginx/ALB)   │    │   (Express.js)  │    │   (15min TTL)   │
└─────────────────┘    └─────────────────┘    └─────────────────┘
                                │
                                ▼
                       ┌─────────────────┐    ┌─────────────────┐
                       │   Database      │────│   Bull Queues   │
                       │ (PostgreSQL/    │    │   (Analytics)   │
                       │  MySQL/SQLite)  │    │                 │
                       └─────────────────┘    └─────────────────┘
```

### 4.3 Key Design Decisions & Trade-offs

**1. ID Generation Strategy:**
```javascript
// server/utils/utils.js
async function generateId(query, domain_id) {
  const address = nanoid(env.LINK_LENGTH);
  const link = await query.link.find({ address, domain_id });
  return link ? generateId(query, domain_id) : address;
}
```
- **Trade-off:** Collision checking vs. pre-generated IDs
- **Chosen:** Runtime collision checking (simpler, works for moderate scale)

**2. Analytics Processing:**
```javascript
// Async processing to avoid blocking redirects
if (link.user_id && !isBot) {
  queue.visit.add({ /* analytics data */ });
}
return res.redirect(link.target); // Immediate redirect
```
- **Trade-off:** Real-time analytics vs. redirect performance
- **Chosen:** Eventual consistency for better user experience

**3. Caching Strategy:**
```javascript
// 15-minute TTL with cache invalidation on updates
redis.client.set(key, JSON.stringify(link), "EX", 60 * 15);
```
- **Trade-off:** Cache consistency vs. performance
- **Chosen:** Short TTL with proactive invalidation

### 4.4 Scaling Bottlenecks & Solutions

**Current Bottlenecks:**
1. **Single database** → Solution: Read replicas, sharding by user_id
2. **ID generation collisions** → Solution: Pre-generated ID pools
3. **Analytics processing** → Solution: Separate analytics service

**Scaling Path:**
```javascript
// Current: Single instance
app.listen(env.PORT);

// Scaled: Multiple instances with shared state
if (cluster.isMaster) {
  for (let i = 0; i < numCPUs; i++) {
    cluster.fork();
  }
} else {
  app.listen(env.PORT);
}
```

---

## 📚 Learning Exercises

### Exercise 1: Implement Read Replicas
Modify `server/knex.js` to support read/write splitting:

```javascript
const readDB = knex({ /* read replica config */ });
const writeDB = knex({ /* primary config */ });

// Use in queries
async function find(match) {
  return readDB("links").where(match).first();
}

async function create(params) {
  return writeDB("links").insert(params);
}
```

### Exercise 2: Add Sharding Logic
Implement user-based sharding:

```javascript
function getShardForUser(userId) {
  return `shard_${userId % 4}`;
}

async function createLink(params) {
  const shard = getShardForUser(params.user_id);
  return knex(shard)("links").insert(params);
}
```

### Exercise 3: Implement Circuit Breaker
Add resilience for external dependencies:

```javascript
const CircuitBreaker = require('opossum');

const redisBreaker = new CircuitBreaker(redis.client.get, {
  timeout: 3000,
  errorThresholdPercentage: 50,
  resetTimeout: 30000
});

async function getCachedLink(key) {
  try {
    return await redisBreaker.fire(key);
  } catch (err) {
    // Fallback to database
    return null;
  }
}
```

---

## 🎤 Mock Interview Script

**Interviewer:** "Design a URL shortener that can handle 100M URLs per day"

**Your Response Framework:**

1. **Clarify Requirements** (2-3 minutes)
   - "Based on the Kutt codebase I studied, I'll assume we need..."
   - Functional: Shorten, redirect, analytics, custom URLs
   - Non-functional: 100M/day = ~1,200 QPS, 99.9% availability

2. **High-Level Architecture** (5 minutes)
   ```
   Client → Load Balancer → Web Servers → Cache → Database
                                      ↓
                                   Message Queue → Analytics Service
   ```

3. **Database Design** (5 minutes)
   - Show the exact schema from Kutt
   - Explain indexing strategy: `(address, domain_id)` composite index
   - Discuss partitioning: "We could shard by user_id like in the current user_id foreign key"

4. **Caching Strategy** (3 minutes)
   - "I'll use Redis like in Kutt with 15-minute TTL"
   - Show the cache key strategy: `l:${address}:${domain_id}`

5. **Scale Calculations** (5 minutes)
   - 100M URLs/day = 1,200 QPS writes, ~12,000 QPS reads (10:1 ratio)
   - Database: "Each link ~200 bytes, 100M * 200B = 20GB/day"
   - Cache: "Hot links (20%) = 4GB Redis cluster"

6. **Deep Dive Topics** (10 minutes)
   - ID generation: "Kutt uses nanoid with collision checking, but at scale we'd need base62 encoding with counter"
   - Analytics: "Async processing with Bull queues prevents blocking redirects"
   - Monitoring: "Track cache hit rates, queue depths, database connection pools"

**Key Code References to Mention:**
- Link creation flow: `handlers/links.handler.js:create()`
- Caching implementation: `queries/link.queries.js:find()`
- Analytics processing: `queues/visit.js`
- Database schema: `models/link.model.js`

---

## 🔧 Next Steps

1. **Run the Application:**
   ```bash
   npm install
   npm run migrate
   npm run dev
   ```

2. **Experiment with the Code:**
   - Add logging to understand request flow
   - Modify cache TTL and observe behavior
   - Implement additional analytics metrics

3. **Practice System Design:**
   - Draw the architecture from memory
   - Explain each component's role
   - Identify scaling bottlenecks
   - Propose solutions with code examples

4. **Study Related Systems:**
   - Compare with bit.ly, tinyurl.com architecture
   - Research how Twitter handles t.co
   - Study CDN integration patterns

This guide gives you a solid foundation for understanding distributed systems through real, production-quality code. The patterns you see in Kutt—caching, queuing, database design, API structure—appear in systems at any scale.