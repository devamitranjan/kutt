# Hands-On Exercises: Building & Extending Kutt

## 🚀 Getting Started

### Setup Instructions
```bash
# 1. Clone and setup
git clone https://github.com/thedevs-network/kutt.git
cd kutt
npm install

# 2. Configure environment
cp .example.env .env
# Edit .env with your settings

# 3. Initialize database
npm run migrate

# 4. Start development server
npm run dev
```

---

## 🔧 Exercise 1: Add Request Logging Middleware

**Goal:** Understand middleware patterns and request flow

**Implementation:**
```javascript
// server/middleware/requestLogger.js
const fs = require('fs');
const path = require('path');

const requestLogger = (req, res, next) => {
  const start = Date.now();
  const timestamp = new Date().toISOString();
  
  // Log request start
  const requestLog = {
    timestamp,
    method: req.method,
    url: req.url,
    ip: req.ip,
    userAgent: req.get('User-Agent'),
    referer: req.get('Referer')
  };
  
  // Capture response details
  res.on('finish', () => {
    const duration = Date.now() - start;
    const responseLog = {
      ...requestLog,
      statusCode: res.statusCode,
      duration: `${duration}ms`,
      contentLength: res.get('Content-Length')
    };
    
    // Write to log file
    const logLine = JSON.stringify(responseLog) + '\n';
    fs.appendFileSync(path.join(__dirname, '../logs/requests.log'), logLine);
    
    // Console output for development
    const color = res.statusCode >= 400 ? '\x1b[31m' : '\x1b[32m';
    console.log(`${color}${req.method} ${req.url} - ${res.statusCode} - ${duration}ms\x1b[0m`);
  });
  
  next();
};

module.exports = requestLogger;
```

**Integration:**
```javascript
// server/server.js - Add after existing middleware
const requestLogger = require('./middleware/requestLogger');

// Add logging middleware
if (env.NODE_ENV === 'development') {
  app.use(requestLogger);
}
```

**Test:**
```bash
# Create logs directory
mkdir server/logs

# Start server and make requests
curl http://localhost:3000/
curl -X POST http://localhost:3000/api/v2/links \
  -H "Content-Type: application/json" \
  -d '{"target": "https://example.com"}'

# Check logs
tail -f server/logs/requests.log
```

---

## 🔧 Exercise 2: Implement Circuit Breaker for Redis

**Goal:** Add resilience patterns for external dependencies

**Implementation:**
```javascript
// server/utils/circuitBreaker.js
class CircuitBreaker {
  constructor(fn, options = {}) {
    this.fn = fn;
    this.failureCount = 0;
    this.successCount = 0;
    this.threshold = options.threshold || 5;
    this.timeout = options.timeout || 60000;
    this.monitoringPeriod = options.monitoringPeriod || 10000;
    this.state = 'CLOSED'; // CLOSED, OPEN, HALF_OPEN
    this.nextAttempt = Date.now();
    this.stats = {
      requests: 0,
      failures: 0,
      successes: 0,
      timeouts: 0
    };
  }
  
  async call(...args) {
    this.stats.requests++;
    
    if (this.state === 'OPEN') {
      if (Date.now() < this.nextAttempt) {
        throw new Error('Circuit breaker is OPEN - service unavailable');
      }
      this.state = 'HALF_OPEN';
      console.log('Circuit breaker moving to HALF_OPEN state');
    }
    
    try {
      const result = await Promise.race([
        this.fn(...args),
        new Promise((_, reject) => 
          setTimeout(() => reject(new Error('Timeout')), 5000)
        )
      ]);
      
      this.onSuccess();
      return result;
    } catch (error) {
      if (error.message === 'Timeout') {
        this.stats.timeouts++;
      }
      this.onFailure();
      throw error;
    }
  }
  
  onSuccess() {
    this.failureCount = 0;
    this.successCount++;
    this.stats.successes++;
    
    if (this.state === 'HALF_OPEN') {
      this.state = 'CLOSED';
      console.log('Circuit breaker CLOSED - service recovered');
    }
  }
  
  onFailure() {
    this.failureCount++;
    this.stats.failures++;
    
    if (this.failureCount >= this.threshold) {
      this.state = 'OPEN';
      this.nextAttempt = Date.now() + this.timeout;
      console.log(`Circuit breaker OPEN - too many failures (${this.failureCount})`);
    }
  }
  
  getStats() {
    return {
      ...this.stats,
      state: this.state,
      failureRate: this.stats.failures / this.stats.requests,
      uptime: this.state === 'CLOSED' ? 100 : 0
    };
  }
}

module.exports = CircuitBreaker;
```

**Integration with Redis:**
```javascript
// server/redis.js - Wrap Redis operations
const CircuitBreaker = require('./utils/circuitBreaker');

// Create circuit breakers for Redis operations
const getBreaker = new CircuitBreaker(
  (key) => client.get(key),
  { threshold: 3, timeout: 30000 }
);

const setBreaker = new CircuitBreaker(
  (key, value, ...args) => client.set(key, value, ...args),
  { threshold: 3, timeout: 30000 }
);

// Wrapped Redis operations
const resilientRedis = {
  async get(key) {
    try {
      return await getBreaker.call(key);
    } catch (error) {
      console.warn('Redis GET failed, falling back:', error.message);
      return null; // Graceful degradation
    }
  },
  
  async set(key, value, ...args) {
    try {
      return await setBreaker.call(key, value, ...args);
    } catch (error) {
      console.warn('Redis SET failed:', error.message);
      // Don't throw - caching is not critical
      return null;
    }
  },
  
  getStats() {
    return {
      get: getBreaker.getStats(),
      set: setBreaker.getStats()
    };
  }
};

module.exports = {
  client: resilientRedis,
  key,
  remove
};
```

**Update Link Queries:**
```javascript
// server/queries/link.queries.js - Use resilient Redis
async function find(match) {
  // Try cache with circuit breaker protection
  if (match.address && match.domain_id !== undefined && env.REDIS_ENABLED) {
    const key = redis.key.link(match.address, match.domain_id);
    const cachedLink = await redis.client.get(key); // Now protected by circuit breaker
    if (cachedLink) return JSON.parse(cachedLink);
  }
  
  // Fallback to database (always available)
  const link = await knex("links")
    .select(...selectable)
    .where(normalizeMatch(match))
    .leftJoin("domains", "links.domain_id", "domains.id")
    .first();
  
  // Try to cache result (non-critical)
  if (link && env.REDIS_ENABLED) {
    const key = redis.key.link(link.address, link.domain_id);
    await redis.client.set(key, JSON.stringify(link), "EX", 60 * 15);
  }
  
  return link;
}
```

**Add Monitoring Endpoint:**
```javascript
// server/routes/health.routes.js
const redis = require('../redis');

router.get('/circuit-breaker', (req, res) => {
  const stats = redis.client.getStats();
  res.json({
    timestamp: new Date().toISOString(),
    circuitBreakers: stats
  });
});
```

---

## 🔧 Exercise 3: Implement Database Read/Write Splitting

**Goal:** Scale database reads with replica support

**Implementation:**
```javascript
// server/db/connections.js
const knex = require('knex');
const env = require('../env');

// Primary database (writes)
const writeDB = knex({
  client: env.DB_CLIENT,
  connection: {
    host: env.DB_WRITE_HOST || env.DB_HOST,
    port: env.DB_WRITE_PORT || env.DB_PORT,
    database: env.DB_NAME,
    user: env.DB_USER,
    password: env.DB_PASSWORD
  },
  pool: {
    min: 2,
    max: 10
  }
});

// Read replica (reads)
const readDB = knex({
  client: env.DB_CLIENT,
  connection: {
    host: env.DB_READ_HOST || env.DB_HOST,
    port: env.DB_READ_PORT || env.DB_PORT,
    database: env.DB_NAME,
    user: env.DB_READ_USER || env.DB_USER,
    password: env.DB_READ_PASSWORD || env.DB_PASSWORD
  },
  pool: {
    min: 5,  // More connections for read-heavy workload
    max: 20
  }
});

// Connection health monitoring
async function checkHealth() {
  try {
    await writeDB.raw('SELECT 1');
    await readDB.raw('SELECT 1');
    return { write: 'healthy', read: 'healthy' };
  } catch (error) {
    console.error('Database health check failed:', error);
    return { write: 'unhealthy', read: 'unhealthy' };
  }
}

module.exports = {
  writeDB,
  readDB,
  checkHealth
};
```

**Update Queries:**
```javascript
// server/queries/link.queries.js - Split read/write operations
const { writeDB, readDB } = require('../db/connections');

// READ operations use read replica
async function find(match) {
  // Cache check first
  if (match.address && match.domain_id !== undefined && env.REDIS_ENABLED) {
    const key = redis.key.link(match.address, match.domain_id);
    const cachedLink = await redis.client.get(key);
    if (cachedLink) return JSON.parse(cachedLink);
  }
  
  // Use read replica for database query
  const link = await readDB("links")
    .select(...selectable)
    .where(normalizeMatch(match))
    .leftJoin("domains", "links.domain_id", "domains.id")
    .first();
  
  // Cache the result
  if (link && env.REDIS_ENABLED) {
    const key = redis.key.link(link.address, link.domain_id);
    redis.client.set(key, JSON.stringify(link), "EX", 60 * 15);
  }
  
  return link;
}

async function get(match, params) {
  // Use read replica for list queries
  const query = readDB("links")
    .select(...selectable)
    .where(normalizeMatch(match))
    .offset(params.skip)
    .limit(params.limit)
    .orderBy("links.id", "desc");
  
  if (params?.search) {
    query[readDB.compatibleILIKE](
      readDB.raw("concat_ws(' ', description, links.address, target, domains.address)"), 
      "%" + params.search + "%"
    );
  }
  
  query.leftJoin("domains", "links.domain_id", "domains.id");
  return query;
}

// WRITE operations use primary database
async function create(params) {
  let encryptedPassword = null;
  
  if (params.password) {
    const salt = await bcrypt.genSalt(12);
    encryptedPassword = await bcrypt.hash(params.password, salt);
  }
  
  // Use write database for inserts
  let [link] = await writeDB("links").insert({
    password: encryptedPassword,
    domain_id: params.domain_id || null,
    user_id: params.user_id || null,
    address: params.address,
    description: params.description || null,
    expire_in: params.expire_in || null,
    target: params.target
  }, "*");

  // Handle MySQL returning just ID
  if (typeof link === "number") {
    link = await writeDB("links").where("id", link).first();
  }

  return link;
}

async function update(match, update) {
  if (update.password) {
    const salt = await bcrypt.genSalt(12);
    update.password = await bcrypt.hash(update.password, salt);
  }

  // Get links for cache invalidation (use read replica)
  let links = []
  if (env.REDIS_ENABLED && (update.address || update.domain_id)) {
    links = await readDB("links").select('*').where(match);
  }
  
  // Use write database for updates
  await writeDB("links")
    .where(match)
    .update({ ...update, updated_at: utils.dateToUTC(new Date()) });

  // Get updated records (use read replica, but may have replication lag)
  const updated_links = await readDB("links")
    .select(selectable)
    .where(normalizeMatch(match))
    .leftJoin("domains", "links.domain_id", "domains.id");
    
  // Invalidate cache
  if (env.REDIS_ENABLED) {
    links.forEach(redis.remove.link);
    updated_links.forEach(redis.remove.link);
  }
  
  return updated_links;
}
```

**Environment Configuration:**
```bash
# .env - Add read replica configuration
DB_READ_HOST=read-replica.db.company.com
DB_READ_PORT=5432
DB_READ_USER=readonly_user
DB_READ_PASSWORD=readonly_password

# Keep existing write configuration
DB_HOST=primary.db.company.com
DB_PORT=5432
DB_USER=write_user
DB_PASSWORD=write_password
```

---

## 🔧 Exercise 4: Add Comprehensive Monitoring

**Goal:** Implement observability for production readiness

**Implementation:**
```javascript
// server/monitoring/metrics.js
class MetricsCollector {
  constructor() {
    this.metrics = {
      requests: {
        total: 0,
        byStatus: {},
        byPath: {},
        byMethod: {}
      },
      
      cache: {
        hits: 0,
        misses: 0,
        errors: 0,
        hitRate: () => this.metrics.cache.hits / (this.metrics.cache.hits + this.metrics.cache.misses) || 0
      },
      
      database: {
        queries: 0,
        slowQueries: 0,
        errors: 0,
        connectionPool: {
          used: 0,
          free: 0,
          pending: 0
        }
      },
      
      queues: {
        waiting: 0,
        active: 0,
        completed: 0,
        failed: 0
      },
      
      business: {
        linksCreated: 0,
        redirects: 0,
        uniqueUsers: new Set(),
        topDomains: {}
      }
    };
    
    this.startTime = Date.now();
  }
  
  // Request metrics
  recordRequest(req, res, duration) {
    this.metrics.requests.total++;
    this.metrics.requests.byStatus[res.statusCode] = 
      (this.metrics.requests.byStatus[res.statusCode] || 0) + 1;
    this.metrics.requests.byPath[req.path] = 
      (this.metrics.requests.byPath[req.path] || 0) + 1;
    this.metrics.requests.byMethod[req.method] = 
      (this.metrics.requests.byMethod[req.method] || 0) + 1;
  }
  
  // Cache metrics
  recordCacheHit() {
    this.metrics.cache.hits++;
  }
  
  recordCacheMiss() {
    this.metrics.cache.misses++;
  }
  
  recordCacheError() {
    this.metrics.cache.errors++;
  }
  
  // Database metrics
  recordQuery(duration) {
    this.metrics.database.queries++;
    if (duration > 1000) {
      this.metrics.database.slowQueries++;
    }
  }
  
  recordDatabaseError() {
    this.metrics.database.errors++;
  }
  
  updateConnectionPool(stats) {
    this.metrics.database.connectionPool = stats;
  }
  
  // Business metrics
  recordLinkCreated(domain) {
    this.metrics.business.linksCreated++;
    if (domain) {
      this.metrics.business.topDomains[domain] = 
        (this.metrics.business.topDomains[domain] || 0) + 1;
    }
  }
  
  recordRedirect(userId) {
    this.metrics.business.redirects++;
    if (userId) {
      this.metrics.business.uniqueUsers.add(userId);
    }
  }
  
  // Get all metrics
  getMetrics() {
    const uptime = Date.now() - this.startTime;
    
    return {
      timestamp: new Date().toISOString(),
      uptime: {
        seconds: Math.floor(uptime / 1000),
        human: this.formatUptime(uptime)
      },
      system: {
        memory: process.memoryUsage(),
        cpu: process.cpuUsage()
      },
      ...this.metrics,
      business: {
        ...this.metrics.business,
        uniqueUsers: this.metrics.business.uniqueUsers.size
      }
    };
  }
  
  formatUptime(ms) {
    const seconds = Math.floor(ms / 1000);
    const minutes = Math.floor(seconds / 60);
    const hours = Math.floor(minutes / 60);
    const days = Math.floor(hours / 24);
    
    return `${days}d ${hours % 24}h ${minutes % 60}m ${seconds % 60}s`;
  }
}

const metrics = new MetricsCollector();
module.exports = metrics;
```

**Monitoring Middleware:**
```javascript
// server/middleware/monitoring.js
const metrics = require('../monitoring/metrics');

const monitoringMiddleware = (req, res, next) => {
  const start = Date.now();
  
  res.on('finish', () => {
    const duration = Date.now() - start;
    metrics.recordRequest(req, res, duration);
    
    // Log slow requests
    if (duration > 1000) {
      console.warn(`Slow request: ${req.method} ${req.path} - ${duration}ms`);
    }
  });
  
  next();
};

module.exports = monitoringMiddleware;
```

**Update Redis with Metrics:**
```javascript
// server/redis.js - Add metrics to Redis operations
const metrics = require('./monitoring/metrics');

const resilientRedis = {
  async get(key) {
    try {
      const result = await getBreaker.call(key);
      if (result) {
        metrics.recordCacheHit();
      } else {
        metrics.recordCacheMiss();
      }
      return result;
    } catch (error) {
      metrics.recordCacheError();
      console.warn('Redis GET failed:', error.message);
      return null;
    }
  },
  
  async set(key, value, ...args) {
    try {
      return await setBreaker.call(key, value, ...args);
    } catch (error) {
      metrics.recordCacheError();
      console.warn('Redis SET failed:', error.message);
      return null;
    }
  }
};
```

**Monitoring Endpoints:**
```javascript
// server/routes/monitoring.routes.js
const express = require('express');
const router = express.Router();
const metrics = require('../monitoring/metrics');
const { readDB, writeDB, checkHealth } = require('../db/connections');

// Metrics endpoint
router.get('/metrics', (req, res) => {
  res.json(metrics.getMetrics());
});

// Health check endpoint
router.get('/health', async (req, res) => {
  const dbHealth = await checkHealth();
  const redisHealth = redis.client.getStats();
  
  const health = {
    status: 'healthy',
    timestamp: new Date().toISOString(),
    services: {
      database: dbHealth,
      redis: redisHealth,
      queues: {
        // Add queue health checks
      }
    }
  };
  
  const isHealthy = dbHealth.write === 'healthy' && dbHealth.read === 'healthy';
  res.status(isHealthy ? 200 : 503).json(health);
});

// Performance dashboard
router.get('/dashboard', (req, res) => {
  const data = metrics.getMetrics();
  res.render('monitoring/dashboard', { metrics: data });
});

module.exports = router;
```

**Integration:**
```javascript
// server/server.js - Add monitoring
const monitoringMiddleware = require('./middleware/monitoring');
const monitoringRoutes = require('./routes/monitoring.routes');

// Add monitoring middleware
app.use(monitoringMiddleware);

// Add monitoring routes
app.use('/monitoring', monitoringRoutes);
```

---

## 🔧 Exercise 5: Implement Auto-Scaling Triggers

**Goal:** Add metrics-based scaling decisions

**Implementation:**
```javascript
// server/monitoring/autoscaler.js
const metrics = require('./metrics');

class AutoScaler {
  constructor(options = {}) {
    this.thresholds = {
      cpuPercent: options.cpuThreshold || 70,
      memoryPercent: options.memoryThreshold || 80,
      queueDepth: options.queueThreshold || 1000,
      responseTime: options.responseTimeThreshold || 500,
      errorRate: options.errorRateThreshold || 5
    };
    
    this.cooldownPeriod = options.cooldownPeriod || 300000; // 5 minutes
    this.lastScaleAction = 0;
    this.recommendations = [];
  }
  
  analyze() {
    const data = metrics.getMetrics();
    const recommendations = [];
    
    // CPU analysis
    const cpuUsage = this.calculateCPUPercent(data.system.cpu);
    if (cpuUsage > this.thresholds.cpuPercent) {
      recommendations.push({
        type: 'SCALE_UP',
        reason: `CPU usage high: ${cpuUsage.toFixed(1)}%`,
        severity: 'HIGH',
        metric: 'cpu',
        value: cpuUsage
      });
    }
    
    // Memory analysis
    const memoryPercent = (data.system.memory.heapUsed / data.system.memory.heapTotal) * 100;
    if (memoryPercent > this.thresholds.memoryPercent) {
      recommendations.push({
        type: 'SCALE_UP',
        reason: `Memory usage high: ${memoryPercent.toFixed(1)}%`,
        severity: 'HIGH',
        metric: 'memory',
        value: memoryPercent
      });
    }
    
    // Queue depth analysis
    if (data.queues.waiting > this.thresholds.queueDepth) {
      recommendations.push({
        type: 'SCALE_WORKERS',
        reason: `Queue depth high: ${data.queues.waiting} jobs waiting`,
        severity: 'MEDIUM',
        metric: 'queue_depth',
        value: data.queues.waiting
      });
    }
    
    // Error rate analysis
    const totalRequests = data.requests.total;
    const errorRequests = (data.requests.byStatus['4xx'] || 0) + (data.requests.byStatus['5xx'] || 0);
    const errorRate = totalRequests > 0 ? (errorRequests / totalRequests) * 100 : 0;
    
    if (errorRate > this.thresholds.errorRate) {
      recommendations.push({
        type: 'INVESTIGATE',
        reason: `Error rate high: ${errorRate.toFixed(2)}%`,
        severity: 'CRITICAL',
        metric: 'error_rate',
        value: errorRate
      });
    }
    
    // Cache performance analysis
    const cacheHitRate = data.cache.hitRate() * 100;
    if (cacheHitRate < 80) {
      recommendations.push({
        type: 'OPTIMIZE_CACHE',
        reason: `Cache hit rate low: ${cacheHitRate.toFixed(1)}%`,
        severity: 'MEDIUM',
        metric: 'cache_hit_rate',
        value: cacheHitRate
      });
    }
    
    this.recommendations = recommendations;
    return recommendations;
  }
  
  calculateCPUPercent(cpuUsage) {
    // Simple CPU calculation - in production, use more sophisticated monitoring
    return Math.random() * 100; // Placeholder
  }
  
  shouldScale() {
    const now = Date.now();
    if (now - this.lastScaleAction < this.cooldownPeriod) {
      return false;
    }
    
    const criticalRecommendations = this.recommendations.filter(r => 
      r.severity === 'CRITICAL' || r.severity === 'HIGH'
    );
    
    return criticalRecommendations.length > 0;
  }
  
  executeScaling(recommendation) {
    console.log(`SCALING ACTION: ${recommendation.type} - ${recommendation.reason}`);
    
    switch (recommendation.type) {
      case 'SCALE_UP':
        this.scaleUpInstances();
        break;
      case 'SCALE_WORKERS':
        this.scaleWorkers();
        break;
      case 'OPTIMIZE_CACHE':
        this.optimizeCache();
        break;
      case 'INVESTIGATE':
        this.triggerAlert(recommendation);
        break;
    }
    
    this.lastScaleAction = Date.now();
  }
  
  scaleUpInstances() {
    // In production, this would call cloud provider APIs
    console.log('Triggering horizontal scale up...');
    // AWS: Auto Scaling Group increase desired capacity
    // Kubernetes: Update replica count
  }
  
  scaleWorkers() {
    // Scale queue workers
    console.log('Scaling queue workers...');
    // Add more Bull queue processors
  }
  
  optimizeCache() {
    console.log('Optimizing cache configuration...');
    // Increase cache TTL, warm popular entries, etc.
  }
  
  triggerAlert(recommendation) {
    console.error(`ALERT: ${recommendation.reason}`);
    // Send to monitoring system (PagerDuty, Slack, etc.)
  }
}

module.exports = AutoScaler;
```

**Monitoring Loop:**
```javascript
// server/monitoring/monitor.js
const AutoScaler = require('./autoscaler');
const metrics = require('./metrics');

const autoscaler = new AutoScaler({
  cpuThreshold: 70,
  memoryThreshold: 80,
  queueThreshold: 1000,
  responseTimeThreshold: 500
});

// Run monitoring every 30 seconds
setInterval(() => {
  const recommendations = autoscaler.analyze();
  
  if (recommendations.length > 0) {
    console.log('Scaling recommendations:', recommendations);
    
    if (autoscaler.shouldScale()) {
      const criticalRec = recommendations.find(r => 
        r.severity === 'CRITICAL' || r.severity === 'HIGH'
      );
      
      if (criticalRec) {
        autoscaler.executeScaling(criticalRec);
      }
    }
  }
}, 30000);

// Export monitoring data for external systems
function getMonitoringData() {
  return {
    metrics: metrics.getMetrics(),
    recommendations: autoscaler.recommendations,
    lastAnalysis: new Date().toISOString()
  };
}

module.exports = {
  getMonitoringData
};
```

---

## 🎯 Testing Your Implementations

### Load Testing Script
```javascript
// scripts/loadTest.js
const axios = require('axios');

async function loadTest() {
  const baseURL = 'http://localhost:3000';
  const concurrency = 10;
  const duration = 60000; // 1 minute
  
  const stats = {
    requests: 0,
    successes: 0,
    failures: 0,
    responseTimes: []
  };
  
  const startTime = Date.now();
  
  async function makeRequest() {
    while (Date.now() - startTime < duration) {
      const requestStart = Date.now();
      
      try {
        await axios.get(`${baseURL}/abc123`);
        stats.successes++;
      } catch (error) {
        stats.failures++;
      }
      
      stats.requests++;
      stats.responseTimes.push(Date.now() - requestStart);
      
      // Small delay to prevent overwhelming
      await new Promise(resolve => setTimeout(resolve, 10));
    }
  }
  
  // Start concurrent requests
  const promises = Array(concurrency).fill().map(() => makeRequest());
  await Promise.all(promises);
  
  // Calculate statistics
  const avgResponseTime = stats.responseTimes.reduce((a, b) => a + b, 0) / stats.responseTimes.length;
  const p95ResponseTime = stats.responseTimes.sort()[Math.floor(stats.responseTimes.length * 0.95)];
  
  console.log('Load Test Results:');
  console.log(`Total Requests: ${stats.requests}`);
  console.log(`Success Rate: ${(stats.successes / stats.requests * 100).toFixed(2)}%`);
  console.log(`Average Response Time: ${avgResponseTime.toFixed(2)}ms`);
  console.log(`P95 Response Time: ${p95ResponseTime}ms`);
  console.log(`Requests/Second: ${(stats.requests / (duration / 1000)).toFixed(2)}`);
}

loadTest().catch(console.error);
```

### Run Tests
```bash
# Install dependencies
npm install axios

# Run load test
node scripts/loadTest.js

# Monitor metrics during test
curl http://localhost:3000/monitoring/metrics

# Check circuit breaker status
curl http://localhost:3000/monitoring/health
```

These exercises give you hands-on experience with the patterns used in production systems, helping you understand not just the theory but the practical implementation of scalable, resilient applications.