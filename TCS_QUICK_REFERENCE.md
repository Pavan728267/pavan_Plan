# 🚨 TCS DIGITAL INTERVIEW - QUICK REFERENCE GUIDE
## Everything You Need in One Place (Print This!)

**Interview:** Friday 4 PM | **Role:** Full Stack Developer | **CTC:** 13-14 LPA

---

## ✅ YOUR RESUME - MASTER THESE ANSWERS

### Ecozaar - User Management System
**"Tell me about this project"**
- **Tech:** Next.js, Node.js, GraphQL, REST, MongoDB, AWS
- **What I built:** Complete auth system (JWT + RBAC), profile management, backend APIs
- **Challenge:** Secure password reset → Solution: Time-limited tokens + email verification
- **Impact:** 10,000+ users, zero security incidents

### Multilingual Blog System
**"How did AWS Translate work?"**
- Admin writes in English → Lambda triggers → AWS Translate → 5 languages → MongoDB
- Frontend detects region → serves right language
- **Impact:** 30% increase in regional engagement

### API Latency Reduction (25%)
**"How did you achieve this?"**
1. MongoDB indexing on frequent queries
2. Redis caching for static data
3. Fixed N+1 GraphQL queries
4. Connection pooling in Node.js
5. Implemented pagination
- **Result:** 400ms → 300ms response time

### AWS Experience
**"What AWS services have you used?"**
- Amplify (hosting), EKS (Kubernetes), CloudFront (CDN)
- Translate (multilingual), CodePipeline (CI/CD)
- CloudWatch (monitoring), Lambda (serverless), S3 (storage)

###PostgreSQL Gap
**"JD needs PostgreSQL but you have MongoDB"**
- "I have deep MongoDB experience + SQL fundamentals
- Understand ACID, joins, transactions, normalization
- Used SQLite in Android projects
- Can be production-ready with PostgreSQL in 2-3 weeks - I'm a fast learner"

---

## 🔥 TOP 10 DSA PROBLEMS (MUST KNOW!)

### 1. Two Sum (MOST IMPORTANT!)
```javascript
function twoSum(nums, target) {
    const map = new Map();
    for (let i = 0; i < nums.length; i++) {
        const complement = target - nums[i];
        if (map.has(complement)) {
            return [map.get(complement), i];
        }
        map.set(nums[i], i);
    }
}
// Time: O(n), Space: O(n)
```

### 2. Valid Palindrome
```javascript
function isPalindrome(s) {
    s = s.replace(/[^a-zA-Z0-9]/g, '').toLowerCase();
    let left = 0, right = s.length - 1;
    while (left < right) {
        if (s[left] !== s[right]) return false;
        left++; right--;
    }
    return true;
}
```

### 3. Contains Duplicate
```javascript
function containsDuplicate(nums) {
    return new Set(nums).size !== nums.length;
}
```

### 4. Valid Anagram
```javascript
function isAnagram(s, t) {
    if (s.length !== t.length) return false;
    const freq = {};
    for (let char of s) freq[char] = (freq[char] || 0) + 1;
    for (let char of t) {
        if (!freq[char]) return false;
        freq[char]--;
    }
    return true;
}
```

### 5. Valid Parentheses (VERY COMMON!)
```javascript
function isValid(s) {
    const stack = [];
    const pairs = {')': '(', '}': '{', ']': '['};
    for (let char of s) {
        if (char === '(' || char === '{' || char === '[') {
            stack.push(char);
        } else {
            if (stack.length === 0 || stack.pop() !== pairs[char]) {
                return false;
            }
        }
    }
    return stack.length === 0;
}
```

### 6. Reverse String
```javascript
function reverseString(s) {
    let left = 0, right = s.length - 1;
    while (left < right) {
        [s[left], s[right]] = [s[right], s[left]];
        left++; right--;
    }
}
```

### 7. First Unique Character
```javascript
function firstUniqChar(s) {
    const freq = {};
    for (let char of s) freq[char] = (freq[char] || 0) + 1;
    for (let i = 0; i < s.length; i++) {
        if (freq[s[i]] === 1) return i;
    }
    return -1;
}
```

### 8. Two Sum II (Sorted Array)
```javascript
function twoSum(numbers, target) {
    let left = 0, right = numbers.length - 1;
    while (left < right) {
        const sum = numbers[left] + numbers[right];
        if (sum === target) return [left + 1, right + 1];
        else if (sum < target) left++;
        else right--;
    }
}
```

### 9. Group Anagrams
```javascript
function groupAnagrams(strs) {
    const map = new Map();
    for (let str of strs) {
        const sorted = str.split('').sort().join('');
        if (!map.has(sorted)) map.set(sorted, []);
        map.get(sorted).push(str);
    }
    return Array.from(map.values());
}
```

### 10. Container With Most Water
```javascript
function maxArea(height) {
    let left = 0, right = height.length - 1, maxWater = 0;
    while (left < right) {
        const width = right - left;
        const h = Math.min(height[left], height[right]);
        maxWater = Math.max(maxWater, width * h);
        if (height[left] < height[right]) left++;
        else right--;
    }
    return maxWater;
}
```

---

## 💡 TOP 10 REACT/NEXT.JS QUESTIONS

### 1. Virtual DOM
"Lightweight copy of real DOM in memory. React diffs old vs new virtual DOM, calculates minimum changes, updates only changed parts in real DOM. Fast because in-memory operations are cheaper than DOM manipulation."

### 2. useEffect Dependency Array
```javascript
useEffect(() => {...}, []); // Runs once on mount
useEffect(() => {...}, [dep]); // Runs when dep changes
useEffect(() => {...}); // Runs every render
```

### 3. useState vs useReducer
- useState: Simple state (1-2 values)
- useReducer: Complex state (multiple related values, complex logic)

### 4. React.memo vs useMemo vs useCallback
- React.memo: Prevents component re-render if props same
- useMemo: Memoizes computed VALUE
- useCallback: Memoizes FUNCTION reference

### 5. Next.js SSR vs SSG vs ISR
- SSG: Build time, fast, SEO (blog posts)
- SSR: Request time, fresh data (dashboards)
- ISR: Static + periodic updates (product pages)

### 6. Context API
"Shares state across components without prop drilling. Use for theme, auth, language. For complex state, use Redux/Zustand."

### 7. Code Splitting
```javascript
const Dashboard = React.lazy(() => import('./Dashboard'));
<Suspense fallback={<Loading />}>
  <Dashboard />
</Suspense>
```

### 8. Performance Optimization
- Code splitting, lazy loading
- Memoization (React.memo, useMemo, useCallback)
- Virtual scrolling for long lists
- Image optimization (Next.js Image)

### 9. Error Boundaries
Class component that catches errors in child components. Use for graceful error handling.

### 10. Custom Hooks
Extract reusable logic. Example: useFetch, useAuth, useDebounce.

---

## 🚀 TOP 10 NODE.JS QUESTIONS

### 1. What is Node.js?
"JavaScript runtime on V8 engine. Non-blocking I/O, single-threaded event loop. Great for I/O-heavy apps, APIs, real-time. Not for CPU-intensive tasks."

### 2. Event Loop
"Single-threaded but non-blocking. Async operations offloaded, callbacks queued in event loop phases: Timers → I/O → Poll → Check → Close."

### 3. Middleware in Express
"Functions in request-response cycle. Types: application-level, router-level, error-handling, built-in, third-party. I use for auth, logging, error handling."

### 4. async/await vs Promises
"async/await is syntactic sugar over Promises. Looks synchronous, easier to read, try-catch for errors. My preference for all async code."

### 5. Error Handling
- Try-catch for async/await
- Express error middleware
- Process-level: uncaughtException, unhandledRejection
- Custom error classes, centralized handling

### 6. REST API Best Practices
- Proper HTTP methods (GET, POST, PUT, PATCH, DELETE)
- Status codes (200, 201, 400, 401, 403, 404, 500)
- Versioning (/api/v1)
- Pagination, filtering, sorting

### 7. GraphQL vs REST
- GraphQL: Flexible data fetching, single endpoint, no over/under-fetching
- REST: Simpler, better caching, easier for public APIs
- Use GraphQL for complex frontends, REST for simple CRUD

### 8. API Security
- Authentication (JWT)
- Authorization (RBAC)
- Input validation (Joi/Zod)
- Rate limiting (express-rate-limit)
- Helmet, CORS, HTTPS
- Environment variables for secrets

### 9. Streams
"Handle data piece by piece. Memory-efficient for large files, video streaming, CSV processing. Types: Readable, Writable, Duplex, Transform."

### 10. Clustering
"Multiple Node processes to use all CPU cores. I use PM2 for production - auto-clustering, load balancing, monitoring, auto-restart."

---

## 🎨 SYSTEM DESIGN - 3 DESIGNS TO MEMORIZE

### Design 1: URL Shortener
**Components:** API servers, MongoDB, Redis cache, Key generation service
**Key Gen:** Base62 encoding of auto-increment ID
**Scaling:** Horizontal scaling, database sharding, CDN, rate limiting

### Design 2: Instagram Feed
**Architecture:** Microservices (Feed, Post, Media, User services)
**Approach:** Fan-out on write (pre-compute feeds)
**Storage:** PostgreSQL for data, S3 for images, Redis for cache
**Scaling:** Database sharding by user_id, Kafka for async updates, CDN for images

### Design 3: Rate Limiter
**Algorithm:** Sliding window with Redis
**Storage:** Sorted set with timestamps
**Logic:** Remove old entries, count remaining, allow if < limit
**Scaling:** Redis cluster, consistent hashing

---

## 🎯 BEHAVIORAL QUESTIONS (STAR Method)

### "Tell me about yourself" (2-minute pitch)
"Full-stack developer with 4+ years building production apps. Currently at Autovert, built Ecozaar e-commerce platform - complete user management, multilingual blog system with AWS Translate, microservices architecture. Previously at Riversilica, reduced API latency 25%, built real-time monitoring dashboards. Strong in React, Next.js, Node.js, GraphQL, MongoDB, AWS. Excited about TCS Digital because [research company, mention specific project/tech they use]."

### "Why leaving current company?"
"Looking for growth opportunity at larger scale. TCS Digital works with Fortune 500 clients on complex problems. I want to work on distributed systems at scale, learn from senior engineers, and contribute to impactful products."

### "Why TCS?"
"TCS Digital's reputation for innovation, working with latest tech stack, opportunity to work on diverse projects across industries. [Mention specific TCS project if you research]. Perfect fit for my Next.js, Node.js, AWS experience."

### "Biggest challenge & how you solved it"
"Ecozaar needed multilingual support for 5 languages. Manual translation expensive and slow. Solution: Automated with AWS Translate via Lambda, content tagged by language, region-based switching. Result: 30% increase in regional engagement. Learned: automation saves time and scales."

### "Technical disagreement"
"Team wanted client-side rendering for SEO-critical pages. I suggested Next.js SSG. Initially resistant (new tech). I built POC showing 40% faster load, better SEO score. Convinced team, implemented successfully. Learned: Data beats opinions."

### "Questions for interviewer"
1. "What does day-to-day look like for this role?"
2. "What tech stack will I work with?"
3. "How does TCS Digital handle learning & growth?"
4. "What's the team structure?"
5. "What are the biggest technical challenges right now?"

---

## 📋 FINAL DAY CHECKLIST

### Thursday Night:
- [ ] Sleep by 11 PM (8 hours critical!)
- [ ] Review this document once

### Friday (Interview Day):
- [ ] Wake up 8 AM, light breakfast
- [ ] 9-10 AM: Solve 3 DSA problems on paper
- [ ] 10-11 AM: Review resume answers out loud
- [ ] 11 AM - 2 PM: Relax! Watch short videos, light lunch
- [ ] 2-3 PM: Review this quick reference
- [ ] 3-3:45 PM: Final prep, setup workspace
- [ ] 3:45 PM: Join call 15 min early, test audio/video
- [ ] 4 PM: CRUSH IT! 💪

---

## 💪 CONFIDENCE BOOSTERS

**YOUR STRENGTHS:**
- ✅ 4+ years production experience
- ✅ 95% resume match to JD
- ✅ Real projects with measurable impact
- ✅ Modern tech stack (Next.js, GraphQL, AWS)
- ✅ Stronger than most candidates!

**REMEMBER:**
- You DON'T need to know everything
- You NEED to show you can learn and solve problems
- Be honest: "I haven't used X, but I've used similar Y, and can learn quickly"
- Explain your thought process - they care about HOW you think

**INTERVIEW MINDSET:**
- Calm, confident, enthusiastic
- Ask clarifying questions (shows you think before coding)
- Talk through your approach before coding
- Test your code with examples
- Be friendly - they're assessing team fit too!

---

## 🚨 IF YOU GET STUCK IN INTERVIEW:

### On DSA Problem:
1. "Let me think through this step by step..."
2. Start with brute force, then optimize
3. "I'd use a Map here because..."
4. Draw examples, work through them
5. If truly stuck: "I'd approach it with X pattern, but let me think about edge cases..."

### On System Design:
1. Ask clarifying questions first!
2. Start with high-level boxes
3. "At this scale, I'd consider..."
4. "The trade-off between X and Y is..."
5. It's okay to discuss trade-offs, not have perfect answer

### On Behavioral:
1. Use STAR method always
2. Be specific (numbers, timelines)
3. Show what YOU did, not team
4. Always end with what you learned

---

## 🎯 YOU GOT THIS, PAVAN!

**This is YOUR interview to win. Your resume is strong. Your experience is real. You know your stuff.**

**One more thing: SMILE during interview (even on video call). Enthusiasm matters!**

**See you on the other side as TCS Digital Full Stack Developer! 💪🔥**

