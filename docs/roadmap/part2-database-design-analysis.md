# Part 2: Database Design & Data Modeling Analysis

## 🗄️ Database Schema Deep Dive

### 1. Entity Relationship Analysis

**Core Domain Model:**
```javascript
// server/models/user.model.js - User Entity
CREATE TABLE users (
  id SERIAL PRIMARY KEY,
  email VARCHAR UNIQUE NOT NULL,
  password VARCHAR NOT NULL,
  role ENUM('user', 'admin') DEFAULT 'user',
  apikey VARCHAR,
  banned BOOLEAN DEFAULT false,
  banned_by_id INTEGER REFERENCES users(id),
  verified BOOLEAN DEFAULT false,
  verification_token VARCHAR,
  verification_expires TIMESTAMP,
  reset_password_token VARCHAR,
  reset_password_expires TIMESTAMP,
  change_email_token VARCHAR,
  change_email_address VARCHAR,
  change_email_expires TIMESTAMP,
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);

// server/models/link.model.js - Link Entity (Core Business Object)
CREATE TABLE links (
  id SERIAL PRIMARY KEY,
  address VARCHAR NOT NULL,              -- Short URL identifier (e.g., "abc123")
  target VARCHAR(2040) NOT NULL,         -- Original long URL
  description TEXT,                      -- Optional user description
  password VARCHAR,                      -- Optional password protection
  expire_in TIMESTAMP,                   -- Optional expiration date
  banned BOOLEAN DEFAULT false,
  banned_by_id INTEGER REFERENCES users(id),
  user_id INTEGER REFERENCES users(id) ON DELETE CASCADE,
  domain_id INTEGER REFERENCES domains(id),
  visit_count INTEGER DEFAULT 0,         -- Denormalized counter for performance
  uuid UUID DEFAULT gen_random_uuid(),   -- Public identifier
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);

// server/models/visit.model.js - Analytics Entity
CREATE TABLE visits (
  id SERIAL PRIMARY KEY,
  link_id INTEGER REFERENCES links(id) ON DELETE CASCADE,
  user_id INTEGER REFERENCES users(id) ON DELETE CASCADE,
  total INTEGER DEFAULT 0,
  countries JSONB,                       -- Geographic distribution
  referrers JSONB,                       -- Traffic sources
  -- Browser analytics (denormalized for performance)
  br_chrome INTEGER DEFAULT 0,
  br_firefox INTEGER DEFAULT 0,
  br_safari INTEGER DEFAULT 0,
  br_edge INTEGER DEFAULT 0,
  br_opera INTEGER DEFAULT 0,
  br_ie INTEGER DEFAULT 0,
  br_other INTEGER DEFAULT 0,
  -- OS analytics (denormalized for performance)
  os_windows INTEGER DEFAULT 0,
  os_macos INTEGER DEFAULT 0,
  os_linux INTEGER DEFAULT 0,
  os_android INTEGER DEFAULT 0,
  os_ios INTEGER DEFAULT 0,
  os_other INTEGER DEFAULT 0,
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);

// server/models/domain.model.js - Custom Domain Support
CREATE TABLE domains (
  id SERIAL PRIMARY KEY,
  address VARCHAR UNIQUE NOT NULL,       -- Custom domain (e.g., "short.company.com")
  homepage VARCHAR,                      -- Redirect for domain root
  banned BOOLEAN DEFAULT false,
  banned_by_id INTEGER REFERENCES users(id),
  user_id INTEGER REFERENCES users(id) ON DELETE CASCADE,
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);
```

### 2. Indexing Strategy Analysis

**Performance-Critical Indexes:**
```javascript
// server/migrations/20241223062111_indexes.js - Recent Performance Optimization
exports.up = function(knex) {
  return knex.schema.alterTable('links', function(table) {
    // Composite index for link lookup (most frequent operation)
    table.index(['address', 'domain_id'], 'links_address_domain_id_index');
    
    // User's links lookup
    table.index('user_id', 'links_user_id_index');
    
    // Temporal queries (admin dashboard, cleanup jobs)
    table.index('created_at', 'links_created_at_index');
    
    // Ban management
    table.index('banned', 'links_banned_index');
  });
};

// Visit analytics indexes
exports.up = function(knex) {
  return knex.schema.alterTable('visits', function(table) {
    // Analytics queries by link
    table.index('link_id', 'visits_link_id_index');
    
    // User analytics
    table.index('user_id', 'visits_user_id_index');
    
    // Time-based analytics
    table.index('created_at', 'visits_created_at_index');
  });
};
```

**Index Usage in Queries:**
```javascript
// server/queries/link.queries.js - Optimized Link Lookup
async function find(match) {
  // Uses links_address_domain_id_index for O(log n) lookup
  const link = await knex("links")
    .select(...selectable)
    .where({
      address: match.address,           // First part of composite index
      domain_id: match.domain_id        // Second part of composite index
    })
    .leftJoin("domains", "links.domain_id", "domains.id")
    .first();
    
  return link;
}
```

### 3. Data Access Patterns

**Repository Pattern Implementation:**
```javascript
// server/queries/link.queries.js - Link Repository
const LinkRepository = {
  // CREATE operations
  async create(params) {
    // Password hashing before storage
    let encryptedPassword = null;
    if (params.password) {
      const salt = await bcrypt.genSalt(12);
      encryptedPassword = await bcrypt.hash(params.password, salt);
    }
    
    let [link] = await knex("links").insert({
      password: encryptedPassword,
      domain_id: params.domain_id || null,
      user_id: params.user_id || null,
      address: params.address,
      description: params.description || null,
      expire_in: params.expire_in || null,
      target: params.target
    }, "*");

    return link;
  },

  // READ operations with caching
  async find(match) {
    // L1 Cache: Redis lookup
    if (match.address && match.domain_id !== undefined && env.REDIS_ENABLED) {
      const key = redis.key.link(match.address, match.domain_id);
      const cachedLink = await redis.client.get(key);
      if (cachedLink) return JSON.parse(cachedLink);
    }
    
    // L2 Cache: Database with optimized query
    const link = await knex("links")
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
  },

  // UPDATE operations with cache invalidation
  async update(match, update) {
    // Get affected links for cache invalidation
    let links = []
    if (env.REDIS_ENABLED && (update.address || update.domain_id)) {
      links = await knex("links").select('*').where(match);
    }
    
    // Perform update
    await knex("links")
      .where(match)
      .update({ ...update, updated_at: utils.dateToUTC(new Date()) });

    // Get updated records
    const updated_links = await knex("links")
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
};
```

### 4. Data Validation & Sanitization

**Input Validation Pipeline:**
```javascript
// server/handlers/validators.handler.js
const createLink = [
  // URL validation with length limits
  body("target")
    .isURL({ protocols: ['http', 'https'] })
    .isLength({ max: 2040 })
    .withMessage("Please provide a valid URL."),
    
  // Custom URL validation
  body("customurl")
    .optional()
    .isLength({ min: 1, max: 50 })
    .matches(/^[a-zA-Z0-9-_]+$/)
    .withMessage("Custom URL can only contain letters, numbers, hyphens, and underscores."),
    
  // Description validation
  body("description")
    .optional()
    .isLength({ max: 500 })
    .withMessage("Description cannot exceed 500 characters."),
    
  // Password validation
  body("password")
    .optional()
    .isLength({ min: 4, max: 50 })
    .withMessage("Password must be between 4 and 50 characters.")
];

// Domain validation against banned list
async function bannedDomain(domain) {
  const bannedDomain = await query.domain.find({ address: domain, banned: true });
  if (bannedDomain) {
    throw new CustomError("This domain is banned from being shortened.");
  }
}
```

**Output Sanitization:**
```javascript
// server/utils/utils.js - Data Sanitization
const sanitize = {
  // Public API response (excludes sensitive data)
  link: (link) => ({
    id: link.uuid,                    // Use UUID instead of internal ID
    address: link.address,
    target: link.target,
    description: link.description,
    visit_count: link.visit_count,
    created_at: link.created_at,
    // Excludes: password, banned_by_id, internal id
  }),
  
  // Admin view (includes sensitive data)
  link_admin: (link) => ({
    ...sanitize.link(link),
    banned: link.banned,
    banned_by_id: link.banned_by_id,
    user_id: link.user_id,
    email: link.email,               // From JOIN with users table
    password: link.password ? "••••••••" : null
  }),
  
  // HTML view (includes display formatting)
  link_html: (link) => ({
    ...sanitize.link(link),
    created_at_formatted: utils.formatDate(link.created_at),
    target_display: utils.truncateURL(link.target, 50),
    short_url: utils.getShortURL(link.address, link.domain)
  })
};
```

### 5. Denormalization for Performance

**Visit Counter Optimization:**
```javascript
// Instead of COUNT(*) on visits table (expensive)
// Maintain denormalized counter on links table

// server/queries/link.queries.js
function incrementVisit(match) {
  // Atomic increment operation
  return knex("links").where(match).increment("visit_count", 1);
}

// Usage in visit processing
// server/queues/visit.js
module.exports = function({ data }) {
  const tasks = [];
  
  // Fast counter update (no JOIN required)
  tasks.push(query.link.incrementVisit({ id: data.link.id }));
  
  // Detailed analytics (separate table)
  tasks.push(query.visit.add({
    link_id: data.link.id,
    browser: browser.toLowerCase(),
    country: country || "Unknown",
    os: os.toLowerCase()
  }));

  return Promise.all(tasks);
}
```

**Analytics Denormalization:**
```javascript
// server/models/visit.model.js
// Instead of storing each visit individually:
// visits: { id, link_id, browser, os, country, timestamp }

// Store aggregated data:
visits: {
  id,
  link_id,
  total: 1500,                    // Total visits
  countries: {                    // Geographic breakdown
    "US": 800,
    "UK": 300,
    "CA": 200,
    "other": 200
  },
  referrers: {                    // Traffic sources
    "google.com": 600,
    "twitter.com": 400,
    "direct": 500
  },
  br_chrome: 900,                 // Browser breakdown
  br_firefox: 300,
  br_safari: 200,
  os_windows: 800,                // OS breakdown
  os_macos: 400,
  os_linux: 300
}
```

### 6. Database Migration Strategy

**Schema Evolution:**
```javascript
// server/migrations/20241103083933_user-roles.js - Adding User Roles
exports.up = function(knex) {
  return knex.schema.alterTable('users', function(table) {
    table.enu('role', ['user', 'admin']).notNullable().defaultTo('user');
  });
};

// server/migrations/20241223103044_visits_user_id.js - Adding User Analytics
exports.up = function(knex) {
  return knex.schema.alterTable('visits', function(table) {
    table.integer('user_id').unsigned();
    table.foreign('user_id')
         .references('id')
         .inTable('users')
         .onDelete('CASCADE');
  });
};

// server/migrations/20250106070444_remove_cooldown.js - Removing Unused Features
exports.up = function(knex) {
  return knex.schema.alterTable('users', function(table) {
    table.dropColumn('cooldown');
  });
};
```

## 🎯 Database Design Interview Questions

### Q1: "How would you handle 1 billion URLs?"
**Answer using Kutt patterns:**
```javascript
// Horizontal partitioning by user_id
const shard = getUserShard(user_id);
const link = await knex(`links_${shard}`).insert(params);

// Or by time-based partitioning
const partition = getTimePartition(created_at);
const link = await knex(`links_${partition}`).insert(params);
```

### Q2: "How do you ensure data consistency?"
**Answer:**
- **ACID transactions** for critical operations
- **Foreign key constraints** with CASCADE deletes
- **Cache invalidation** on updates
- **Optimistic locking** with updated_at timestamps

### Q3: "How would you scale reads vs writes?"
**Answer:**
```javascript
// Read replicas for analytics queries
const analyticsDB = knex({ connection: READ_REPLICA_URL });
const visits = await analyticsDB('visits').where({ link_id });

// Write to primary for link creation
const primaryDB = knex({ connection: PRIMARY_URL });
const link = await primaryDB('links').insert(params);
```

## 🔧 Hands-On Database Exercises

### Exercise 1: Implement Database Sharding
```javascript
// server/utils/sharding.js
function getShardForUser(userId) {
  return `shard_${userId % 4}`;
}

function getShardedConnection(userId) {
  const shard = getShardForUser(userId);
  return knex({
    client: 'pg',
    connection: {
      host: `${shard}.db.company.com`,
      database: 'kutt'
    }
  });
}
```

### Exercise 2: Add Full-Text Search
```javascript
// Migration for search indexes
exports.up = function(knex) {
  return knex.raw(`
    CREATE INDEX links_search_idx ON links 
    USING gin(to_tsvector('english', description || ' ' || target));
  `);
};

// Query with full-text search
async function searchLinks(query, userId) {
  return knex('links')
    .whereRaw(`to_tsvector('english', description || ' ' || target) @@ plainto_tsquery(?)`, [query])
    .andWhere({ user_id: userId });
}
```

### Exercise 3: Implement Read/Write Splitting
```javascript
// server/db/connections.js
const readDB = knex({ connection: env.READ_DB_URL });
const writeDB = knex({ connection: env.WRITE_DB_URL });

const queries = {
  // Read operations use read replica
  find: (match) => readDB('links').where(match).first(),
  get: (match, params) => readDB('links').where(match).limit(params.limit),
  
  // Write operations use primary
  create: (params) => writeDB('links').insert(params),
  update: (match, update) => writeDB('links').where(match).update(update)
};
```

This database design analysis shows how Kutt implements scalable data patterns that work from startup to enterprise scale.