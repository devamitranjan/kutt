# Part 1: Architecture Deep Dive - Code Analysis

## 🏗️ Architectural Patterns in Kutt

### 1. Layered Architecture Implementation

**Entry Point Analysis:**
```javascript
// server/server.js - Application Bootstrap
const app = express();

// 1. Security & Parsing Middleware
app.use(helmet({ contentSecurityPolicy: false }));
app.use(cookieParser());
app.use(express.json());

// 2. Authentication Layer
app.use(passport.initialize());

// 3. Request Context Middleware
app.use(locals.isHTML);    // Detect HTML vs API requests
app.use(locals.config);    // Inject configuration

// 4. Routing Layer
app.use("/", routes.render);           // HTML pages
app.use("/api/v2", routes.api);        // REST API
app.get("/:id", asyncHandler(links.redirect)); // Core functionality

// 5. Error Handling
app.use(helpers.error);
```

**Key Insight:** The middleware stack creates clear separation between concerns - security, parsing, authentication, routing, and error handling.

### 2. MVC-like Pattern Implementation

**Routes → Controllers → Services → Data Access:**

```javascript
// server/routes/link.routes.js - Route Definition
router.post("/", 
  validators.createLink,           // Input validation
  asyncHandler(links.create)      // Controller handler
);

// server/handlers/links.handler.js - Controller Logic
async function create(req, res) {
  const { target, customurl, description } = req.body;
  
  // Business logic validation
  const tasks = await Promise.all([
    reuse && query.link.find({ target, user_id: req.user.id }),
    customurl && query.link.find({ address: customurl }),
    !customurl && utils.generateId(query, domain_id),
    validators.bannedDomain(targetDomain)
  ]);
  
  // Data persistence
  const link = await query.link.create({
    address: customurl || tasks[2],
    target,
    user_id: req.user.id
  });
  
  return res.status(201).send(utils.sanitize.link(link));
}

// server/queries/link.queries.js - Data Access Layer
async function create(params) {
  let [link] = await knex("links").insert({
    address: params.address,
    target: params.target,
    user_id: params.user_id || null,
    password: encryptedPassword,
    domain_id: params.domain_id || null
  }, "*");
  
  return link;
}
```

### 3. Dependency Injection Pattern

**Configuration Injection:**
```javascript
// server/env.js - Environment Configuration Factory
const env = cleanEnv(process.env, {
  DB_CLIENT: str({ choices: supportedDBClients, default: "better-sqlite3" }),
  REDIS_ENABLED: bool({ default: false }),
  PORT: num({ default: 3000 }),
  JWT_SECRET: str({ devDefault: "securekey" })
});

// server/knex.js - Database Factory
const knex = require("knex")({
  client: env.DB_CLIENT,
  connection: {
    ...(isSQLite && { filename: env.DB_FILENAME }),
    host: env.DB_HOST,
    database: env.DB_NAME,
    user: env.DB_USER,
    password: env.DB_PASSWORD
  },
  pool: {
    min: env.DB_POOL_MIN,
    max: env.DB_POOL_MAX
  }
});
```

**Service Injection:**
```javascript
// server/handlers/links.handler.js
const query = require("../queries");      // Data access injection
const utils = require("../utils");        // Utility injection
const queue = require("../queues");       // Queue service injection
const validators = require("./validators.handler"); // Validation injection
```

### 4. Factory Pattern for Database Clients

**Multi-Database Support:**
```javascript
// knexfile.js - Database Client Factory
const supportedDBClients = [
  "pg", "pg-native",           // PostgreSQL
  "sqlite3", "better-sqlite3", // SQLite
  "mysql", "mysql2"            // MySQL/MariaDB
];

const isSQLite = env.DB_CLIENT === "sqlite3" || env.DB_CLIENT === "better-sqlite3";

module.exports = {
  client: env.DB_CLIENT,
  connection: {
    // SQLite configuration
    ...(isSQLite && { filename: env.DB_FILENAME }),
    
    // SQL Server configuration
    host: env.DB_HOST,
    database: env.DB_NAME,
    user: env.DB_USER,
    port: env.DB_PORT,
    password: env.DB_PASSWORD,
    ssl: env.DB_SSL,
  }
};
```

### 5. Strategy Pattern for Request Handling

**HTML vs API Response Strategy:**
```javascript
// server/handlers/links.handler.js
async function create(req, res) {
  const link = await query.link.create(params);
  
  // Strategy pattern based on request type
  if (req.isHTML) {
    // HTML response strategy
    res.setHeader("HX-Trigger", "reloadMainTable");
    const shortURL = utils.getShortURL(link.address, link.domain);
    return res.render("partials/shortener", {
      link: shortURL.link, 
      url: shortURL.url,
    });
  }
  
  // API response strategy
  return res.status(201).send(utils.sanitize.link(link));
}
```

### 6. Middleware Pattern for Cross-Cutting Concerns

**Authentication Middleware:**
```javascript
// server/passport.js - Authentication Strategy
passport.use(new JWTStrategy({
  jwtFromRequest: ExtractJwt.fromAuthHeaderAsBearerToken(),
  secretOrKey: env.JWT_SECRET
}, async (payload, done) => {
  const user = await query.user.find({ id: payload.sub });
  return user ? done(null, user) : done(null, false);
}));
```

**Request Context Middleware:**
```javascript
// server/handlers/locals.handler.js
const isHTML = (req, res, next) => {
  req.isHTML = req.headers.accept?.includes("text/html");
  next();
};

const config = (req, res, next) => {
  res.locals.config = {
    SITE_NAME: env.SITE_NAME,
    DEFAULT_DOMAIN: env.DEFAULT_DOMAIN,
    DISALLOW_REGISTRATION: env.DISALLOW_REGISTRATION
  };
  next();
};
```

### 7. Observer Pattern for Analytics

**Event-Driven Analytics:**
```javascript
// server/handlers/links.handler.js - Event Publisher
async function redirect(req, res, next) {
  const link = await query.link.find({ address, domain_id });
  
  // Publish visit event (non-blocking)
  const isBot = isbot(req.headers["user-agent"]);
  if (link.user_id && !isBot) {
    queue.visit.add({
      userAgent: req.headers["user-agent"],
      ip: req.ip,
      country: req.get("cf-ipcountry"),
      referrer: req.get("Referrer"),
      link
    });
  }
  
  return res.redirect(link.target);
}

// server/queues/visit.js - Event Subscriber
module.exports = function({ data }) {
  const tasks = [];
  
  // Process visit analytics
  tasks.push(query.link.incrementVisit({ id: data.link.id }));
  tasks.push(query.visit.add({
    browser: browser.toLowerCase(),
    country: country || "Unknown",
    link_id: data.link.id,
    user_id: data.link.user_id
  }));

  return Promise.all(tasks);
}
```

## 🔍 Architecture Analysis Questions

### Q1: How does the application handle different database types?
**Answer:** Factory pattern in `knexfile.js` with conditional configuration based on `DB_CLIENT` environment variable.

### Q2: Where is business logic separated from data access?
**Answer:** 
- **Business Logic:** `server/handlers/` - validation, authorization, workflow
- **Data Access:** `server/queries/` - database operations, caching
- **Models:** `server/models/` - schema definitions

### Q3: How are cross-cutting concerns handled?
**Answer:** Middleware pattern with Express.js middleware stack for authentication, logging, request parsing, and error handling.

### Q4: What design patterns enable testability?
**Answer:** 
- Dependency injection for database and services
- Strategy pattern for response formatting
- Factory pattern for database clients
- Clear separation of concerns in layers

## 🎯 Interview Talking Points

1. **"This is a well-structured monolith with clear separation of concerns"**
2. **"The middleware pattern handles cross-cutting concerns elegantly"**
3. **"Factory pattern enables multi-database support without code changes"**
4. **"Observer pattern decouples analytics from core redirect functionality"**
5. **"Strategy pattern allows serving both HTML and API clients from same endpoints"**

## 🔧 Hands-On Exercises

### Exercise 1: Add New Database Support
Add MongoDB support to the factory pattern:

```javascript
// In knexfile.js, add MongoDB configuration
const isNoSQL = env.DB_CLIENT === "mongodb";

if (isNoSQL) {
  // Return MongoDB connection config
  module.exports = {
    client: 'mongodb',
    connection: env.MONGODB_URL
  };
}
```

### Exercise 2: Implement Request Logging Middleware
```javascript
// server/middleware/logging.js
const requestLogger = (req, res, next) => {
  const start = Date.now();
  
  res.on('finish', () => {
    const duration = Date.now() - start;
    console.log(`${req.method} ${req.path} - ${res.statusCode} - ${duration}ms`);
  });
  
  next();
};
```

### Exercise 3: Add Circuit Breaker Pattern
```javascript
// server/utils/circuitBreaker.js
class CircuitBreaker {
  constructor(fn, options = {}) {
    this.fn = fn;
    this.failureCount = 0;
    this.threshold = options.threshold || 5;
    this.timeout = options.timeout || 60000;
    this.state = 'CLOSED'; // CLOSED, OPEN, HALF_OPEN
  }
  
  async call(...args) {
    if (this.state === 'OPEN') {
      throw new Error('Circuit breaker is OPEN');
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
}
```

This architecture analysis shows how Kutt implements enterprise-grade patterns in a clean, maintainable way that scales well for system design interviews.