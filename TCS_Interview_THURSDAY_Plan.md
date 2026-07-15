# 📅 THURSDAY - 7 HOURS - TCS INTERVIEW PREP (Day 2)

## Goal: Node.js Mastery + System Design + Behavioral Prep + Final Polish

---

## HOUR 1-2: NODE.JS & BACKEND RAPID-FIRE

### Top 15 Node.js Questions You WILL Be Asked

**Q1: What is Node.js? Why use it?**
```
ANSWER:
"Node.js is a JavaScript runtime built on Chrome's V8 engine that allows JavaScript to run on the server.

WHY NODE.JS:
1. JavaScript everywhere (frontend + backend)
2. Non-blocking I/O → handles concurrent requests efficiently
3. NPM ecosystem → huge package library
4. Fast for I/O-heavy tasks (APIs, real-time apps)
5. Microservices-friendly

WHEN NOT TO USE:
- CPU-intensive tasks (video processing, ML)
- Better to use Python/Go for that

MY EXPERIENCE:
- Built REST & GraphQL APIs handling 1000+ requests/sec
- Real-time features with WebSockets
- Microservices architecture in Ecozaar"
```

---

**Q2: Explain Event Loop in Node.js**
```
ANSWER:
"Event Loop is how Node.js handles async operations with single thread.

PHASES:
1. Timers → setTimeout, setInterval callbacks
2. Pending callbacks → I/O callbacks
3. Poll → Retrieve new I/O events
4. Check → setImmediate callbacks
5. Close → close event callbacks

KEY CONCEPT:
- Node.js is single-threaded but non-blocking
- Async operations (file read, DB query) offloaded to system
- When done, callbacks added to event loop queue
- Event loop executes them one by one

EXAMPLE:
console.log('1');
setTimeout(() => console.log('2'), 0);
console.log('3');
// Output: 1, 3, 2 (setTimeout queued in event loop)

WHY IT MATTERS:
- Understanding this prevents blocking operations
- In my code, I use async/await to keep event loop free"
```

---

**Q3: What is middleware in Express.js?**
```
ANSWER:
"Middleware = functions that execute during request-response cycle.

SYNTAX:
app.use((req, res, next) => {
  // Do something
  next(); // Pass to next middleware
});

TYPES:

1. APPLICATION-LEVEL
app.use(express.json()); // Parse JSON bodies

2. ROUTER-LEVEL
router.use(authMiddleware);

3. ERROR-HANDLING
app.use((err, req, res, next) => {
  res.status(500).json({ error: err.message });
});

4. BUILT-IN
express.static(), express.json(), express.urlencoded()

5. THIRD-PARTY
morgan (logging), cors, helmet (security)

MY USAGE:
- Authentication middleware (JWT verification)
- Logging middleware (request/response logs)
- Error handling middleware (centralized error responses)
- CORS middleware for cross-origin requests

EXAMPLE FROM MY CODE:
function authMiddleware(req, res, next) {
  const token = req.headers.authorization;
  if (!token) return res.status(401).json({ error: 'No token' });
  
  try {
    const user = verifyToken(token);
    req.user = user; // Attach to request
    next();
  } catch (err) {
    res.status(403).json({ error: 'Invalid token' });
  }
}"
```

---

**Q4: Explain async/await vs Promises vs Callbacks**
```
ANSWER:
"Three ways to handle async operations:

1. CALLBACKS (Old way - Callback Hell)
fs.readFile('file.txt', (err, data) => {
  if (err) throw err;
  processData(data, (err, result) => {
    if (err) throw err;
    saveResult(result, (err) => {
      // 3 levels deep! Hard to read
    });
  });
});

2. PROMISES (Better)
readFile('file.txt')
  .then(data => processData(data))
  .then(result => saveResult(result))
  .catch(err => console.error(err));

3. ASYNC/AWAIT (Best - I use this)
async function handleFile() {
  try {
    const data = await readFile('file.txt');
    const result = await processData(data);
    await saveResult(result);
  } catch (err) {
    console.error(err);
  }
}

WHY ASYNC/AWAIT:
- Looks like synchronous code
- Easier to read and debug
- Try-catch for error handling
- My preference in all production code"
```

---

**Q5: How do you handle errors in Node.js?**
```
ANSWER:
"Multiple strategies:

1. TRY-CATCH (For async/await)
async function getUser(id) {
  try {
    const user = await db.findUser(id);
    return user;
  } catch (err) {
    logger.error('Database error', err);
    throw new AppError('User not found', 404);
  }
}

2. PROMISE.CATCH (For promises)
promise.catch(err => handleError(err));

3. EXPRESS ERROR MIDDLEWARE
app.use((err, req, res, next) => {
  logger.error(err.stack);
  res.status(err.statusCode || 500).json({
    error: err.message || 'Internal Server Error'
  });
});

4. PROCESS-LEVEL ERROR HANDLERS
process.on('uncaughtException', (err) => {
  logger.fatal('Uncaught Exception', err);
  process.exit(1);
});

process.on('unhandledRejection', (reason, promise) => {
  logger.error('Unhandled Rejection', reason);
});

MY APPROACH:
- Custom error classes (ValidationError, AuthError, etc.)
- Centralized error handling middleware
- Log errors with context (user ID, request ID)
- User-friendly error messages"
```

---

**Q6: REST API best practices**
```
ANSWER:
"Key principles I follow:

1. PROPER HTTP METHODS
GET /users - List users
POST /users - Create user
GET /users/123 - Get specific user
PUT /users/123 - Update entire user
PATCH /users/123 - Partial update
DELETE /users/123 - Delete user

2. STATUS CODES
200 OK - Success
201 Created - Resource created
400 Bad Request - Invalid input
401 Unauthorized - Not authenticated
403 Forbidden - Not authorized
404 Not Found
500 Internal Server Error

3. VERSIONING
/api/v1/users
/api/v2/users

4. PAGINATION
GET /users?page=2&limit=20

5. FILTERING & SORTING
GET /users?role=admin&sort=-createdAt

6. CONSISTENT RESPONSE FORMAT
{
  success: true,
  data: {...},
  error: null
}

MY EXPERIENCE:
- Designed RESTful APIs for Ecozaar (products, users, orders)
- Implemented pagination for large datasets
- Rate limiting to prevent abuse (100 requests/min per user)"
```

---

**Q7: What is GraphQL? When to use vs REST?**
```
ANSWER:
"GraphQL = Query language for APIs where client specifies exact data needed.

GRAPHQL ADVANTAGES:
1. No over-fetching/under-fetching
2. Single endpoint
3. Strong typing
4. Real-time with subscriptions

REST ADVANTAGES:
1. Simpler to understand
2. Better caching (HTTP caching)
3. Easier to implement
4. Good for CRUD operations

WHEN I USE GRAPHQL:
- Frontend needs flexible data (dashboard with many variations)
- Mobile apps (reduce data transfer)
- Multiple clients with different data needs

WHEN I USE REST:
- Simple CRUD operations
- Public APIs (easier for third parties)
- File uploads
- Heavy caching needs

MY EXPERIENCE:
- Built GraphQL APIs for Ecozaar & Pulse
- Mutations for writes, Queries for reads
- Subscriptions for real-time inventory updates
- Apollo Server on backend, Apollo Client on frontend

EXAMPLE:
query {
  user(id: "123") {
    name
    email
    posts {
      title
    }
  }
}
// Get exactly what you need in one request!"
```

---

**Q8: How do you secure Node.js APIs?**
```
ANSWER:
"Multiple layers of security:

1. AUTHENTICATION (Who are you?)
- JWT tokens (my go-to)
- OAuth for third-party login
- Session-based for traditional apps

2. AUTHORIZATION (What can you do?)
- Role-based access control (RBAC)
- Example: Admin can delete, User can only read

3. INPUT VALIDATION
- Joi or Zod for schema validation
- Prevent SQL injection, XSS
- Sanitize user inputs

4. RATE LIMITING
- Express-rate-limit middleware
- 100 requests/15min per IP

5. HELMET.JS
- Sets security HTTP headers
- app.use(helmet())

6. CORS
- Control which domains can access API
- app.use(cors({ origin: 'https://myapp.com' }))

7. HTTPS
- Always use HTTPS in production
- No plain HTTP!

8. ENVIRONMENT VARIABLES
- Never commit secrets to Git
- Use .env files (dotenv package)

9. DEPENDENCIES
- Regular npm audit
- Update vulnerable packages

MY IMPLEMENTATION:
- JWT with refresh tokens
- Rate limiting on auth endpoints
- Input validation on all routes
- Helmet + CORS configured
- Secrets in AWS Secrets Manager"
```

---

**Q9: What are streams in Node.js?**
```
ANSWER:
"Streams = handle data piece by piece instead of all at once.

TYPES:
1. Readable - read data (fs.createReadStream)
2. Writable - write data (fs.createWriteStream)
3. Duplex - both read & write (net.Socket)
4. Transform - modify data (zlib, crypto)

WHY USE STREAMS:
- Memory efficient (don't load entire file)
- Faster processing (start before download completes)

EXAMPLE:
// Without streams (loads entire 1GB file in memory!)
const data = fs.readFileSync('huge-file.txt');
res.send(data);

// With streams (memory-efficient!)
const stream = fs.createReadStream('huge-file.txt');
stream.pipe(res);

REAL USE CASE:
- File uploads/downloads
- Video streaming
- Processing large CSV files
- Compression/encryption on-the-fly

MY EXPERIENCE:
- Used streams for large file uploads in Pulse Ecosystem
- Implemented video streaming in OTT app
- CSV export for 100K+ records without memory issues"
```

---

**Q10: Explain clustering in Node.js**
```
ANSWER:
"Clustering = running multiple Node.js processes to utilize all CPU cores.

WHY:
- Node.js is single-threaded
- Multi-core CPUs wasted if only one process
- Clustering creates worker processes

IMPLEMENTATION:
const cluster = require('cluster');
const os = require('os');

if (cluster.isMaster) {
  const numCPUs = os.cpus().length;
  
  for (let i = 0; i < numCPUs; i++) {
    cluster.fork(); // Create worker
  }
  
  cluster.on('exit', (worker) => {
    cluster.fork(); // Restart if worker dies
  });
} else {
  // Worker process runs Express server
  app.listen(3000);
}

PRODUCTION ALTERNATIVE:
- PM2 process manager (I use this!)
- pm2 start app.js -i max (auto-clustering)
- Built-in load balancing, monitoring, auto-restart

MY EXPERIENCE:
- Used PM2 in production for Ecozaar
- 4 worker processes on 4-core server
- Improved throughput, zero-downtime restarts"
```

---

### 🚀 Quick 10-Minute Drill:
Answer these rapid-fire (30 seconds each):
1. What is package.json?
2. Difference between npm and yarn?
3. What is nodemon?
4. Explain module.exports vs exports
5. What is Buffer in Node.js?
6. Difference between process.nextTick() and setImmediate()?
7. How to read environment variables?
8. What is Express.js?
9. How to handle file uploads?
10. What is morgan middleware?

**✅ HOURS 1-2 COMPLETE!**

---

## HOUR 3-4: SYSTEM DESIGN CRASH COURSE

### You Don't Need to Be Expert - Just Sound Smart!

**Strategy:** Learn 3 complete designs you can draw in 15 minutes.

### Design 1: URL Shortener (Like bit.ly)

**REQUIREMENTS (2 min):**
- Given long URL → return short URL
- Short URL redirects to long URL
- Handle 100M URLs
- Low latency

**HIGH-LEVEL DESIGN (5 min):**
```
[User] → [Load Balancer] → [API Servers] → [Database] → [Cache (Redis)]
                                          ↓
                                    [Key Generation Service]
```

**COMPONENTS:**
1. API Server (Node.js/Express)
   - POST /shorten → create short URL
   - GET /:shortCode → redirect to long URL

2. Database (PostgreSQL/MongoDB)
   - Schema: { shortCode: string, longURL: string, createdAt: date }
   - Index on shortCode for fast lookups

3. Cache (Redis)
   - Store popular URLs
   - 80/20 rule: 20% URLs get 80% traffic
   - TTL: 24 hours

4. Key Generation Service
   - Pre-generate short codes (base62: a-z, A-Z, 0-9)
   - 6 characters = 62^6 = 56 billion combinations

**DEEP DIVE:**

How to generate short code?
```javascript
// Option 1: Hash + truncate
function generateShortCode(longURL) {
  const hash = md5(longURL);
  return hash.substring(0, 6); // Collision possible!
}

// Option 2: Base62 encoding of auto-increment ID
function encodeBase62(id) {
  const chars = '0123456789abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ';
  let result = '';
  while (id > 0) {
    result = chars[id % 62] + result;
    id = Math.floor(id / 62);
  }
  return result;
}
// ID 125 → 'bV' (short and unique!)
```

**SCALING:**
- Horizontal scaling: Multiple API servers behind load balancer
- Database sharding: Partition by first letter of shortCode
- CDN for geographic distribution
- Rate limiting: 10 requests/min per IP

**INTERVIEW ANSWER:**
"I'd use Node.js API servers behind a load balancer. MongoDB stores mappings with index on shortCode. Redis caches popular URLs. For shortCode generation, I'd use base62 encoding of auto-increment database ID - guarantees uniqueness and short length. For 100M URLs, I'd shard database and use CDN for global distribution."

---

### Design 2: Instagram News Feed

**REQUIREMENTS:**
- User sees posts from people they follow
- Posts have images, likes, comments
- Real-time updates
- Scale: 1 billion users

**HIGH-LEVEL DESIGN:**
```
[Mobile App] → [API Gateway] → [Feed Service] → [Post Service]
                                      ↓               ↓
                                 [User Service]  [Media Service (S3)]
                                      ↓
                              [Feed Cache (Redis)]
                                      ↓
                              [Database (PostgreSQL)]
```

**KEY COMPONENTS:**

1. **Feed Service**
   - getFeed(userID) → returns posts for user's feed
   - Two approaches:
     a. Fan-out on write (my choice for Instagram):
        - When user posts, push to all followers' feeds (pre-compute)
        - Fast reads, slower writes
     b. Fan-out on read:
        - On feed request, query all followed users' posts
        - Fast writes, slower reads

2. **Post Service**
   - createPost, deletePost, likePost
   - Store in PostgreSQL: posts table

3. **Media Service**
   - Upload images to S3
   - CDN (CloudFront) for fast delivery
   - Image compression, multiple sizes (thumbnail, full)

4. **Feed Cache (Redis)**
   - Store each user's feed (last 100 posts)
   - TTL: 30 minutes
   - 90% requests served from cache

**DATABASE SCHEMA:**
```sql
users: id, username, email, profile_pic
posts: id, user_id, content, image_url, created_at
follows: follower_id, followee_id
likes: user_id, post_id
```

**SCALING:**
- Sharding: Partition users by user_id % 100
- Read replicas for database
- Async processing: Use message queue (Kafka) for feed updates
- Rate limiting on post creation

**INTERVIEW ANSWER:**
"I'd use microservices: Feed Service, Post Service, Media Service. For feed generation, fan-out on write - when user posts, asynchronously push to followers' feeds. Cache feeds in Redis for fast access. Images stored in S3 with CloudFront CDN. Database sharded by user_id. Message queue (Kafka) handles async feed updates to avoid blocking writes."

---

### Design 3: Rate Limiter

**REQUIREMENTS:**
- Limit requests per user: 100 requests/minute
- Distributed system
- Low latency (<10ms)
- No request drop if near limit

**ALGORITHMS:**

**1. Token Bucket (My favorite)**
```
Concept: Bucket holds tokens, each request consumes 1 token
- Bucket refills at constant rate
- Request allowed if token available
- Flexible for burst traffic

Implementation:
{
  user_id: {
    tokens: 100,
    lastRefill: timestamp
  }
}

On request:
1. Calculate tokens to add: (now - lastRefill) * refillRate
2. Add tokens (max 100)
3. If tokens >= 1, allow and decrement
4. Else deny
```

**2. Sliding Window (More accurate)**
```
Store timestamps of requests in Redis sorted set
On new request:
1. Remove requests older than 1 minute
2. Count remaining requests
3. If < 100, allow
4. Else deny
```

**HIGH-LEVEL DESIGN:**
```
[Client] → [API Gateway with Rate Limiter] → [Backend Services]
                         ↓
                   [Redis Cluster]
```

**IMPLEMENTATION (Node.js + Redis):**
```javascript
async function isAllowed(userId) {
  const key = `rate_limit:${userId}`;
  const now = Date.now();
  const windowStart = now - 60000; // 1 minute ago
  
  // Remove old entries
  await redis.zremrangebyscore(key, 0, windowStart);
  
  // Count requests in window
  const count = await redis.zcard(key);
  
  if (count < 100) {
    // Add current request
    await redis.zadd(key, now, `${now}-${Math.random()}`);
    await redis.expire(key, 60); // Cleanup
    return true;
  }
  
  return false;
}
```

**SCALING:**
- Redis cluster for high availability
- Consistent hashing for distribution
- Rate limit per API key, per IP, per user

**INTERVIEW ANSWER:**
"I'd use Redis with sliding window algorithm. Store request timestamps in sorted set, remove old entries, count remaining. If under limit, allow and add timestamp. Redis provides fast atomic operations (<1ms). For distributed system, Redis cluster with consistent hashing. Can implement different limits: per user, per IP, per endpoint. Return 429 status code when limit exceeded with Retry-After header."

---

### 🎯 System Design Interview Tips:

**FRAMEWORK (Use for ANY problem):**
1. **Clarify requirements** (5 min)
   - Functional: What features?
   - Non-functional: Scale? Latency? Consistency?
   
2. **High-level design** (10 min)
   - Draw boxes: clients, servers, database, cache
   - Explain data flow
   
3. **Deep dive** (15 min)
   - Interviewer picks component
   - Explain in detail (database schema, API contracts, algorithms)
   
4. **Scale & optimize** (10 min)
   - What if 10x users?
   - Sharding, caching, CDN, load balancing

**MAGIC PHRASES:**
- "For this scale, I'd use..."
- "The trade-off here is..."
- "To optimize, we could..."
- "If consistency is critical, we use... if availability, we use..."

**TECHNOLOGIES TO MENTION:**
- Database: PostgreSQL (relational), MongoDB (NoSQL), Cassandra (distributed)
- Cache: Redis, Memcached
- Message Queue: Kafka, RabbitMQ
- Load Balancer: Nginx, AWS ALB
- CDN: CloudFront, Cloudflare
- Search: Elasticsearch
- File Storage: S3

**✅ HOURS 3-4 COMPLETE!**

