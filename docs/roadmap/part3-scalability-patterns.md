# Part 3: Scalability & Reliability Patterns Analysis

## ⚡ Performance & Scalability Deep Dive

### 1. Multi-Level Caching Strategy

**L1 Cache: Redis Implementation**
```javascript
// server/redis.js - Redis Configuration & Key Strategy
const Redis = require("ioredis");

const client = new Redis({
  host: env.REDIS_HOST,
  port: env.REDIS_PORT,
  db: env.REDIS_DB,
  password: env.REDIS_PASSWORD,
  // Connection pooling for high concurrency
  maxRetriesPerRequest: 3,
  retryDelayOnFailover: 100,
  lazyConnect: true
});

// Hierarchical key naming for cache management
const key = {
  link: (address, domain_id) => `l:${address}:${domain_id || ""}`,
  domain: (address) => `d:${address}`,
  stats: (link_id) => `s:${link_id}`,
  user: (idOrKey) => `u:${idOrKey}`
};
```

**Cache-Aside Pattern Implementation:**
```javascript
// server/queries/link.queries.js - Cache-Aside with TTL
async function find(match) {
  // 1. Try cache first (L1)
  if (match.address && match.domain_id !== undefined && env.REDIS_ENABLED) {
    const key = redis.key.link(match.address, match.domain_id);
    const cachedLink = await redis.client.get(key);
    if (cachedLink) {
      console.log('Cache HIT for', key);
      return JSON.parse(cachedLink);
    }
    console.log('Cache MISS for', key);
  }
  
  // 2. Fallback to database (L2)
  const link = await knex("links")
    .select(...selectable)
    .where(normalizeMatch(match))
    .leftJoin("domains", "links.domain_id", "domains.id")
    .first();
  
  // 3. Populate cache with TTL
  if (link && env.REDIS_ENABLED) {
    const key = redis.key.link(link.address, link.domain_id);
    // 15-minute TTL balances freshness vs performance
    redis.client.set(key, JSON.stringify(link), "EX", 60 * 15);
  }
  
  return link;
}
```

**Cache Invalidation Strategy:**
```javascript
// server/redis.js - Proactive Cache Invalidation
const remove = {
  link: (link) => {
    if (!link) return;
    const key = redis.key.link(link.address, link.domain_id);
    return client.del(key);
  },
  
  // Batch invalidation for user operations
  user: (user) => {
    if (!user) return;
    return Promise.all([
      client.del(redis.key.user(user.id)),
      client.del(redis.key.user(user.apikey)),
    ]);
  }
};

// Usage in update operations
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

### 2. Asynchronous Processing with Bull Queues

**Queue Architecture:**
```javascript
// server/queues/queues.js - Queue Configuration
const Queue = require('bull');
const redis = require('../redis');

// Separate queue for analytics to prevent blocking
const visitQueue = new Queue('visit processing', {
  redis: {
    host: env.REDIS_HOST,
    port: env.REDIS_PORT,
    db: env.REDIS_DB
  },
  defaultJobOptions: {
    removeOnComplete: 100,    // Keep last 100 completed jobs
    removeOnFail: 50,         // Keep last 50 failed jobs
    attempts: 3,              // Retry failed jobs
    backoff: {
      type: 'exponential',
      delay: 2000
    }
  }
});

// Process jobs with concurrency
visitQueue.process(5, require('./visit')); // 5 concurrent workers
```

**Non-Blocking Analytics Processing:**
```javascript
// server/handlers/links.handler.js - Event Publishing
async function redirect(req, res, next) {
  const link = await query.link.find({ address, domain_id });
  
  if (!link || link.banned) {
    return res.redirect("/404");
  }
  
  // CRITICAL: Redirect immediately (don't wait for analytics)
  const redirectPromise = res.redirect(link.target);
  
  // Queue analytics processing asynchronously
  const isBot = isbot(req.headers["user-agent"]);
  if (link.user_id && !isBot) {
    // Fire-and-forget: don't await this
    queue.visit.add({
      userAgent: req.headers["user-agent"],
      ip: req.ip,
      country: req.get("cf-ipcountry"),
      referrer: req.get("Referrer"),
      link
    }).catch(err => {
      console.error('Failed to queue visit:', err);
      // Don't fail the redirect if analytics fail
    });
  }
  
  return redirectPromise;
}
```

**Analytics Processing Worker:**
```javascript
// server/queues/visit.js - Background Analytics Processing
const useragent = require("useragent");
const geoip = require("geoip-lite");

module.exports = function({ data }) {
  const tasks = [];
  
  // 1. Fast counter increment (denormalized for performance)
  tasks.push(query.link.incrementVisit({ id: data.link.id }));
  
  // 2. Parse user agent (CPU intensive)
  const agent = useragent.parse(data.userAgent);
  const [browser = "Other"] = browsersList.filter(filterInBrowser(agent));
  const [os = "Other"] = osList.filter(filterInOs(agent));
  
  // 3. GeoIP lookup (network call)
  const country = data.country || geoip.lookup(data.ip)?.country;
  
  // 4. Store detailed analytics
  tasks.push(query.visit.add({
    browser: browser.toLowerCase(),
    country: country || "Unknown",
    link_id: data.link.id,
    user_id: data.link.user_id,
    os: os.toLowerCase().replace(/\s/gi, ""),
    referrer: (referrer && referrer.replace(/\./gi, "[dot]")) || "Direct"
  }));

  // Execute all analytics tasks in parallel
  return Promise.all(tasks);
}
```

### 3. Database Connection Pooling

**Connection Pool Configuration:**
```javascript
// knexfile.js - Production-Ready Pool Settings
module.exports = {
  client: env.DB_CLIENT,
  connection: { /* connection config */ },
  pool: {
    min: env.DB_POOL_MIN || 2,     // Minimum connections (always ready)
    max: env.DB_POOL_MAX || 20,    // Maximum connections (burst capacity)
    acquireTimeoutMillis: 30000,   // Max wait time for connection
    createTimeoutMillis: 30000,    // Max time to create connection
    destroyTimeoutMillis: 5000,    // Max time to destroy connection
    idleTimeoutMillis: 30000,      // Close idle connections after 30s
    reapIntervalMillis: 1000,      // Check for idle connections every 1s
    createRetryIntervalMillis: 100 // Retry connection creation
  },
  acquireConnectionTimeout: 30000
};
```

**Connection Pool Monitoring:**
```javascript
// server/utils/monitoring.js
const knex = require('../knex');

function logPoolStats() {
  const pool = knex.client.pool;
  console.log('DB Pool Stats:', {
    used: pool.numUsed(),
    free: pool.numFree(),
    pending: pool.numPendingAcquires(),
    pendingCreates: pool.numPendingCreates()
  });
}

// Log pool stats every 30 seconds in production
if (env.NODE_ENV === 'production') {
  setInterval(logPoolStats, 30000);
}
```

### 4. Rate Limiting Implementation

**Distributed Rate Limiting with Redis:**
```javascript
// Applied in production environments
if (env.ENABLE_RATE_LIMIT) {
  const rateLimit = require("express-rate-limit");
  const RedisStore = require("rate-limit-redis");
  
  const createLimiter = (windowMs, max, message) => rateLimit({
    store: env.REDIS_ENABLED ? new RedisStore({
      client: redis.client,
      prefix: 'rl:',
    }) : undefined, // Falls back to memory store
    
    windowMs,     // Time window
    max,          // Max requests per window
    message,      // Error message
    
    // Custom key generator for different rate limits
    keyGenerator: (req) => {
      // Rate limit by IP + User ID for authenticated requests
      return req.user ? `${req.ip}:${req.user.id}` : req.ip;
    },
    
    // Skip rate limiting for certain conditions
    skip: (req) => {
      // Skip for admin users
      return req.user?.role === 'admin';
    }
  });
  
  // Different limits for different endpoints
  const apiLimiter = createLimiter(15 * 60 * 1000, 100, 'Too many API requests');
  const createLimiter = createLimiter(60 * 1000, 10, 'Too many links created');
  
  app.use('/api/', apiLimiter);
  app.use('/api/v2/links', createLimiter);
}
```

### 5. Error Handling & Circuit Breaker Pattern

**Graceful Degradation:**
```javascript
// server/handlers/helpers.handler.js - Global Error Handler
const error = (err, req, res, next) => {
  // Log error details
  console.error('Error:', {
    message: err.message,
    stack: err.stack,
    url: req.url,
    method: req.method,
    ip: req.ip,
    userAgent: req.get('User-Agent')
  });
  
  // Graceful degradation based on error type
  if (err.code === 'ECONNREFUSED') {
    // Database connection failed
    return res.status(503).json({
      error: 'Service temporarily unavailable'
    });
  }
  
  if (err.name === 'ValidationError') {
    return res.status(400).json({
      error: err.message,
      details: err.details
    });
  }
  
  // Default error response
  const statusCode = err.statusCode || 500;
  const message = env.NODE_ENV === 'production' 
    ? 'Internal server error' 
    : err.message;
    
  res.status(statusCode).json({ error: message });
};
```

**Circuit Breaker for External Services:**
```javascript
// server/utils/circuitBreaker.js
class CircuitBreaker {
  constructor(fn, options = {}) {
    this.fn = fn;
    this.failureCount = 0;
    this.threshold = options.threshold || 5;
    this.timeout = options.timeout || 60000;
    this.state = 'CLOSED';
    this.nextAttempt = Date.now();
  }
  
  async call(...args) {
    if (this.state === 'OPEN') {
      if (Date.now() < this.nextAttempt) {
        throw new Error('Circuit breaker is OPEN');
      }
      this.state = 'HALF_OPEN';
    }
    
    try {
      const result = await this.fn(...args);
      this.onSuccess();
      return result;
    } catch (error) {
      this.onFailure();
      throw error;
    }
  }
  
  onSuccess() {
    this.failureCount = 0;
    this.state = 'CLOSED';
  }
  
  onFailure() {
    this.failureCount++;
    if (this.failureCount >= this.threshold) {
      this.state = 'OPEN';
      this.nextAttempt = Date.now() + this.timeout;
    }
  }
}

// Usage for Redis operations
const redisBreaker = new CircuitBreaker(redis.client.get.bind(redis.client), {
  threshold: 3,
  timeout: 30000
});

async function getCachedLink(key) {
  try {
    return await redisBreaker.call(key);
  } catch (err) {
    console.warn('Redis circuit breaker open, falling back to database');
    return null; // Fallback to database
  }
}
```

### 6. Monitoring & Observability

**Performance Metrics Collection:**
```javascript
// server/utils/metrics.js
const metrics = {
  requests: {
    total: 0,
    byStatus: {},
    byPath: {}
  },
  
  cache: {
    hits: 0,
    misses: 0,
    hitRate: () => metrics.cache.hits / (metrics.cache.hits + metrics.cache.misses)
  },
  
  database: {
    queries: 0,
    slowQueries: 0,
    avgResponseTime: 0
  }
};

// Middleware to collect request metrics
const metricsMiddleware = (req, res, next) => {
  const start = Date.now();
  
  res.on('finish', () => {
    const duration = Date.now() - start;
    
    metrics.requests.total++;
    metrics.requests.byStatus[res.statusCode] = 
      (metrics.requests.byStatus[res.statusCode] || 0) + 1;
    metrics.requests.byPath[req.path] = 
      (metrics.requests.byPath[req.path] || 0) + 1;
      
    if (duration > 1000) {
      console.warn(`Slow request: ${req.method} ${req.path} - ${duration}ms`);
    }
  });
  
  next();
};
```

### 7. Horizontal Scaling Considerations

**Stateless Application Design:**
```javascript
// server/server.js - Stateless session management
app.use(passport.initialize());
// Note: No passport.session() - uses JWT tokens instead of server sessions

// JWT-based authentication (stateless)
passport.use(new JWTStrategy({
  jwtFromRequest: ExtractJwt.fromAuthHeaderAsBearerToken(),
  secretOrKey: env.JWT_SECRET
}, async (payload, done) => {
  // No server-side session storage required
  const user = await query.user.find({ id: payload.sub });
  return user ? done(null, user) : done(null, false);
}));
```

**Load Balancer Ready:**
```javascript
// server/server.js - Proxy-aware configuration
if (env.TRUST_PROXY) {
  app.set("trust proxy", true); // Get real IP from load balancer
}

// Health check endpoint for load balancer
app.get('/health', (req, res) => {
  res.json({
    status: 'healthy',
    timestamp: new Date().toISOString(),
    uptime: process.uptime(),
    memory: process.memoryUsage()
  });
});
```

## 🎯 Scalability Interview Questions

### Q1: "How would you handle 10,000 requests per second?"
**Answer using Kutt patterns:**
```javascript
// 1. Horizontal scaling with load balancer
// 2. Redis cluster for distributed caching
// 3. Database read replicas
// 4. CDN for static assets
// 5. Queue workers on separate instances

const cluster = require('cluster');
const numCPUs = require('os').cpus().length;

if (cluster.isMaster) {
  for (let i = 0; i < numCPUs; i++) {
    cluster.fork();
  }
} else {
  require('./server');
}
```

### Q2: "How do you prevent cache stampede?"
**Answer:**
```javascript
// Distributed locking with Redis
async function getWithLock(key, fetchFn) {
  const lockKey = `lock:${key}`;
  const lockValue = Date.now() + 30000; // 30s expiry
  
  const acquired = await redis.client.set(lockKey, lockValue, 'PX', 30000, 'NX');
  
  if (acquired) {
    try {
      const data = await fetchFn();
      await redis.client.set(key, JSON.stringify(data), 'EX', 900);
      return data;
    } finally {
      await redis.client.del(lockKey);
    }
  } else {
    // Wait and retry
    await new Promise(resolve => setTimeout(resolve, 100));
    return getCachedLink(key);
  }
}
```

### Q3: "How do you handle database failover?"
**Answer:**
```javascript
// Connection retry with exponential backoff
const knex = require('knex')({
  client: 'pg',
  connection: {
    host: env.DB_HOST,
    database: env.DB_NAME
  },
  pool: {
    afterCreate: (conn, done) => {
      // Test connection health
      conn.query('SELECT 1', (err) => {
        done(err, conn);
      });
    }
  },
  // Automatic reconnection
  acquireConnectionTimeout: 30000
});
```

## 🔧 Hands-On Scaling Exercises

### Exercise 1: Implement Database Sharding
```javascript
// server/utils/sharding.js
const shards = [
  { host: 'shard1.db.com', weight: 1 },
  { host: 'shard2.db.com', weight: 1 },
  { host: 'shard3.db.com', weight: 2 }
];

function getShardForUser(userId) {
  const hash = userId % shards.length;
  return shards[hash];
}
```

### Exercise 2: Add Distributed Caching
```javascript
// server/cache/distributed.js
const Redis = require('ioredis');

const cluster = new Redis.Cluster([
  { host: 'cache1.redis.com', port: 6379 },
  { host: 'cache2.redis.com', port: 6379 },
  { host: 'cache3.redis.com', port: 6379 }
]);

async function distributedGet(key) {
  return cluster.get(key);
}
```

### Exercise 3: Implement Auto-Scaling Metrics
```javascript
// server/monitoring/autoscale.js
function checkScalingMetrics() {
  const metrics = {
    cpuUsage: process.cpuUsage(),
    memoryUsage: process.memoryUsage(),
    activeConnections: server.connections,
    queueDepth: visitQueue.waiting()
  };
  
  if (metrics.queueDepth > 1000) {
    console.log('SCALE_UP: Queue depth high');
  }
  
  if (metrics.memoryUsage.heapUsed > 500 * 1024 * 1024) {
    console.log('SCALE_UP: Memory usage high');
  }
}
```

This scalability analysis shows how Kutt implements production-ready patterns that can scale from thousands to millions of users.