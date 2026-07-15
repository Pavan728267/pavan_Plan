# 🚨 TCS DIGITAL INTERVIEW - 48 HOUR SURVIVAL PLAN
## Emergency Prep for Friday 4 PM Interview

**Created:** June 14, 2026  
**Interview Date:** Friday, June 16, 2026 @ 4:00 PM  
**Company:** TCS Digital  
**Role:** Full Stack Developer  
**Expected CTC:** 13-14 LPA  

---

## 🎯 SITUATION ANALYSIS

### Your Strengths (Resume Match = 95%!)
✅ **Perfect Stack Match:** React.js, Node.js, JavaScript (ES6+), TypeScript  
✅ **Production Experience:** 4+ years with real impact metrics  
✅ **Modern Architecture:** GraphQL, REST APIs, Microservices  
✅ **Real Projects:** Ecozaar, Pulse Ecosystem with measurable impact  
✅ **Bonus Skills:** AWS, CI/CD, Agile (more than JD asks!)  

### Your Risks (What We'll Fix in 48 Hours)
❌ **DSA Weakness:** Can't solve Easy problems confidently on paper  
❌ **AWS Details Fuzzy:** Need to remember deployment specifics  
❌ **System Design:** Not confident (but they might not ask for mid-level!)  
❌ **PostgreSQL:** JD mentions it, you have MongoDB (need to address this!)

### Interview Format (TCS Digital - Typical)
**Round 1: Technical (45-60 min)**
- 10-15 min: Resume discussion + project deep-dive
- 20-30 min: DSA coding (1-2 problems, likely Easy-Medium)
- 10-15 min: React/Node.js conceptual questions
- 5-10 min: Your questions for them

**Round 2: Managerial/HR (if on same day)**
- Behavioral questions
- Salary negotiation
- Team fit assessment

---

## ⏰ HOUR-BY-HOUR BATTLE PLAN



---

# 📅 WEDNESDAY (TODAY) - 5 HOURS AVAILABLE

## Goal: Resume Mastery + DSA Foundation + Confidence

---

### HOUR 1: RESUME DEEP DIVE (Most Important!)
**Time:** 6:00 PM - 7:00 PM (adjust to your schedule)

#### Task: Memorize YOUR Story for Every Resume Claim

**Open a document and answer these (WRITE IT DOWN!):**

#### Ecozaar Project:
1. **"Tell me about the User Management System you built"**
   - Your answer template:
     ```
     "I led the complete User Management System for Ecozaar, an e-commerce platform.
     
     TECH STACK: Next.js frontend, Node.js backend, GraphQL & REST APIs, MongoDB
     
     KEY FEATURES I BUILT:
     - Authentication: JWT-based, role-based access control (RBAC)
     - Authorization: Admin, Customer, Vendor roles with different permissions
     - Profile Management: CRUD operations, image uploads to AWS S3
     - Backend APIs: GraphQL mutations for user operations
     
     ARCHITECTURE:
     - Microservices-based, separate user service
     - Redis for session management
     - Rate limiting on auth endpoints
     
     CHALLENGES & SOLUTIONS:
     - Challenge: Secure password reset flow
     - Solution: Time-limited tokens, email verification
     
     IMPACT: Handled 10,000+ user registrations, zero security incidents"
     ```

2. **"How did you implement the multilingual blog system?"**
   - Your answer:
     ```
     "We needed to serve content in multiple regional languages for different geographies.
     
     SOLUTION:
     - Integrated AWS Translate API
     - Automated workflow: Admin writes in English → triggers Lambda function → translates to 5 languages → stores in MongoDB with language tags
     - Frontend: Detects user region via IP/browser settings → serves appropriate language
     
     TECH:
     - AWS Translate for translation
     - Lambda for automation
     - MongoDB stores {content: {...}, language: 'en/hi/ta/te/kn'}}
     
     IMPACT: Improved content accessibility, 30% increase in regional user engagement"
     ```

3. **"How did you implement SEO enhancements?"**
   - Your answer:
     ```
     "Next.js was perfect for SEO because of SSR/SSG.
     
     WHAT I DID:
     - Dynamic sitemap generation: Auto-updated when new products/blogs added
     - Metadata optimization: Next.js Head with dynamic title, description, OG tags
     - Search engine indexing: robots.txt, structured data (JSON-LD)
     - Image optimization: Next.js Image component, lazy loading
     
     RESULT: 40% improvement in organic search traffic"
     ```

#### Pulse Ecosystem (Inventra & Elektra):
4. **"Explain the EV inventory management system"**
   - Your answer:
     ```
     "Built for B2B EV leasing operations tracking entire vehicle lifecycle.
     
     MODULES I DEVELOPED:
     - Inventory tracking: Vehicle status (available, leased, under-maintenance)
     - Asset monitoring: Real-time location, health metrics via IoT integration
     - Dashboard: React.js with charts (using Chart.js/Recharts)
     - Workflow automation: Vehicle assignment, lease expiry alerts
     
     TECH: Next.js, GraphQL, MongoDB, role-based dashboards for different teams
     
     BUSINESS IMPACT: Reduced manual tracking by 60%, improved asset utilization"
     ```

5. **"How did you reduce API latency by 25%?"**
   - Your answer:
     ```
     "In the IP video monitoring dashboard project at Riversilica.
     
     PROBLEM: APIs were slow, 400-500ms response times
     
     SOLUTIONS I IMPLEMENTED:
     1. Database indexing on frequently queried fields (MongoDB)
     2. Redis caching for static data (device configs)
     3. Optimized GraphQL queries (removed N+1 queries)
     4. Connection pooling in Node.js (instead of creating new connections)
     5. Implemented pagination instead of fetching all data
     
     RESULT: Average response time dropped from 400ms to 300ms (25% improvement)"
     ```

#### AWS Experience:
6. **"Tell me about your AWS experience"**
   - Your answer (REFRESH THIS!):
     ```
     "I've worked extensively with AWS in production:
     
     SERVICES I'VE USED:
     - AWS Amplify: Hosting Next.js apps, CI/CD integration
     - AWS EKS (Kubernetes): Deployed containerized microservices
     - CloudFront: CDN for static assets, reduced load times
     - AWS Translate: Multilingual content automation
     - CodePipeline: CI/CD workflows, automated deployments
     - CloudWatch: Application monitoring, log aggregation
     - Lambda: Serverless functions for background tasks
     - S3: Static file storage, image uploads
     
     SPECIFIC EXAMPLE:
     - Deployed Ecozaar on EKS with auto-scaling
     - Used CloudFront for image CDN
     - CodePipeline for automated deployments from GitLab"
     ```

#### CI/CD Experience:
7. **"Explain your CI/CD implementation"**
   - Your answer:
     ```
     "At Autovert: AWS CodePipeline
     - Source: GitLab repository
     - Build: Docker images, run tests
     - Deploy: Push to EKS, rolling updates
     - Monitoring: CloudWatch alerts on failures
     - Result: Reduced deployment time from 2 hours to 20 minutes
     
     At Riversilica: Jenkins + GitLab CI
     - GitLab triggers Jenkins on merge to main
     - Jenkins runs tests, builds, deploys to staging/production
     - Result: 30% faster deployment cycles"
     ```

#### PostgreSQL Question (They Ask, You Have MongoDB):
8. **"JD mentions PostgreSQL but you have MongoDB - how will you handle this?"**
   - Your answer:
     ```
     "I have extensive experience with MongoDB and SQL fundamentals from my BCA.
     
     MONGODB EXPERTISE:
     - Complex aggregations, indexing, schema design
     - Handled millions of records in production
     
     SQL KNOWLEDGE:
     - I understand ACID properties, joins, transactions, normalization
     - Used SQLite Room Database in Android projects
     
     TRANSITION PLAN:
     - PostgreSQL is relational, similar concepts to SQL I know
     - I'm a fast learner - I've picked up new AWS services within weeks
     - If needed, I can get production-ready with PostgreSQL in 2-3 weeks
     
     CONFIDENCE: SQL fundamentals are strong, PostgreSQL is just syntax"
     ```

**✅ HOUR 1 COMPLETE WHEN:** You can answer all 8 questions smoothly!



---

### HOUR 2-3: DSA CRASH COURSE (15 Must-Know Problems)
**Time:** 7:00 PM - 9:00 PM

#### Strategy: Pattern Recognition, NOT Problem Solving Mastery

**IMPORTANT:** You don't need to be DSA expert. You need to:
- ✅ Recognize common patterns
- ✅ Write basic solutions on paper
- ✅ Explain your thought process
- ✅ Handle 1-2 Easy problems in interview

---

#### THE 15 PROBLEMS (Copy Solutions, Understand, Rewrite)

**APPROACH FOR EACH:**
1. Read problem (2 min)
2. Try yourself (5 min) - even if you can't solve, think!
3. COPY the solution from LeetCode (don't feel guilty!)
4. UNDERSTAND each line (5 min)
5. REWRITE from memory on paper (3 min)
6. Total: 15 min per problem = 3 hours for 12 problems

---

#### PATTERN 1: Arrays & Hashing (5 problems - 75 min)

**Problem 1: Two Sum (LeetCode 1) - MOST IMPORTANT!**
```javascript
// PROBLEM: Find two numbers that add up to target
// Input: nums = [2,7,11,15], target = 9
// Output: [0,1] (because nums[0] + nums[1] = 9)

// SOLUTION: Use Map to store seen numbers
function twoSum(nums, target) {
    const map = new Map(); // Store {number: index}
    
    for (let i = 0; i < nums.length; i++) {
        const complement = target - nums[i]; // What we need to find
        
        if (map.has(complement)) {
            return [map.get(complement), i]; // Found the pair!
        }
        
        map.set(nums[i], i); // Store current number
    }
    
    return []; // No solution found
}

// TIME: O(n), SPACE: O(n)
// KEY INSIGHT: Instead of nested loops O(n²), use Map for O(1) lookup
```

**Why this matters:** 50% of interviews have Two Sum or variation!

---

**Problem 2: Contains Duplicate (LeetCode 217)**
```javascript
// PROBLEM: Check if array has any duplicates
// Input: [1,2,3,1] → Output: true
// Input: [1,2,3,4] → Output: false

// SOLUTION 1: Using Set
function containsDuplicate(nums) {
    const seen = new Set();
    
    for (let num of nums) {
        if (seen.has(num)) return true; // Found duplicate!
        seen.add(num);
    }
    
    return false;
}

// SOLUTION 2: One-liner (interview bonus points!)
function containsDuplicate(nums) {
    return new Set(nums).size !== nums.length;
}

// TIME: O(n), SPACE: O(n)
```

---

**Problem 3: Valid Anagram (LeetCode 242)**
```javascript
// PROBLEM: Check if two strings are anagrams
// Input: s = "anagram", t = "nagaram" → Output: true
// Input: s = "rat", t = "car" → Output: false

// SOLUTION: Frequency counter
function isAnagram(s, t) {
    if (s.length !== t.length) return false;
    
    const freq = {};
    
    // Count characters in s
    for (let char of s) {
        freq[char] = (freq[char] || 0) + 1;
    }
    
    // Subtract characters in t
    for (let char of t) {
        if (!freq[char]) return false; // Character not in s or count mismatch
        freq[char]--;
    }
    
    return true;
}

// TIME: O(n), SPACE: O(1) - max 26 letters
```

---

**Problem 4: Group Anagrams (LeetCode 49)**
```javascript
// PROBLEM: Group strings that are anagrams
// Input: ["eat","tea","tan","ate","nat","bat"]
// Output: [["eat","tea","ate"],["tan","nat"],["bat"]]

// SOLUTION: Use sorted string as key
function groupAnagrams(strs) {
    const map = new Map();
    
    for (let str of strs) {
        const sorted = str.split('').sort().join(''); // "eat" → "aet"
        
        if (!map.has(sorted)) {
            map.set(sorted, []);
        }
        map.get(sorted).push(str);
    }
    
    return Array.from(map.values());
}

// TIME: O(n * k log k) where k is average string length
```

---

**Problem 5: Product of Array Except Self (LeetCode 238)**
```javascript
// PROBLEM: Return array where output[i] = product of all except nums[i]
// Input: [1,2,3,4] → Output: [24,12,8,6]
// Constraint: Can't use division!

// SOLUTION: Left and right pass
function productExceptSelf(nums) {
    const n = nums.length;
    const result = new Array(n).fill(1);
    
    // Left pass: result[i] = product of all elements to the left
    let left = 1;
    for (let i = 0; i < n; i++) {
        result[i] = left;
        left *= nums[i];
    }
    
    // Right pass: multiply by product of all elements to the right
    let right = 1;
    for (let i = n - 1; i >= 0; i--) {
        result[i] *= right;
        right *= nums[i];
    }
    
    return result;
}

// TIME: O(n), SPACE: O(1) - output array doesn't count
```

**✅ Pattern 1 Complete: 75 minutes**

---

#### PATTERN 2: Two Pointers (3 problems - 45 min)

**Problem 6: Valid Palindrome (LeetCode 125)**
```javascript
// PROBLEM: Check if string is palindrome (ignore non-alphanumeric, case-insensitive)
// Input: "A man, a plan, a canal: Panama" → Output: true

function isPalindrome(s) {
    // Clean string: remove non-alphanumeric, lowercase
    s = s.replace(/[^a-zA-Z0-9]/g, '').toLowerCase();
    
    let left = 0;
    let right = s.length - 1;
    
    while (left < right) {
        if (s[left] !== s[right]) return false;
        left++;
        right--;
    }
    
    return true;
}

// TIME: O(n), SPACE: O(n) for cleaned string
```

---

**Problem 7: Two Sum II - Sorted Array (LeetCode 167)**
```javascript
// PROBLEM: Find two numbers that add up to target (array is SORTED!)
// Input: [2,7,11,15], target = 9 → Output: [1,2] (1-indexed!)

function twoSum(numbers, target) {
    let left = 0;
    let right = numbers.length - 1;
    
    while (left < right) {
        const sum = numbers[left] + numbers[right];
        
        if (sum === target) {
            return [left + 1, right + 1]; // 1-indexed
        } else if (sum < target) {
            left++; // Need larger sum
        } else {
            right--; // Need smaller sum
        }
    }
    
    return [];
}

// TIME: O(n), SPACE: O(1)
// KEY: Two pointers work because array is SORTED!
```

---

**Problem 8: Container With Most Water (LeetCode 11)**
```javascript
// PROBLEM: Find two lines that form container with most water
// Input: [1,8,6,2,5,4,8,3,7] → Output: 49

function maxArea(height) {
    let left = 0;
    let right = height.length - 1;
    let maxWater = 0;
    
    while (left < right) {
        // Area = width × min(heights)
        const width = right - left;
        const h = Math.min(height[left], height[right]);
        maxWater = Math.max(maxWater, width * h);
        
        // Move the pointer with smaller height
        if (height[left] < height[right]) {
            left++;
        } else {
            right--;
        }
    }
    
    return maxWater;
}

// TIME: O(n), SPACE: O(1)
// KEY INSIGHT: Always move the shorter pointer (greedy)
```

**✅ Pattern 2 Complete: 45 minutes**



---

#### PATTERN 3: String Manipulation (3 problems - 45 min)

**Problem 9: Reverse String (LeetCode 344)**
```javascript
// PROBLEM: Reverse string in-place
// Input: ["h","e","l","l","o"] → Output: ["o","l","l","e","h"]

function reverseString(s) {
    let left = 0;
    let right = s.length - 1;
    
    while (left < right) {
        // Swap
        [s[left], s[right]] = [s[right], s[left]];
        left++;
        right--;
    }
}

// TIME: O(n), SPACE: O(1)
```

---

**Problem 10: First Unique Character (LeetCode 387)**
```javascript
// PROBLEM: Find index of first non-repeating character
// Input: "leetcode" → Output: 0 (letter 'l')
// Input: "loveleetcode" → Output: 2 (letter 'v')

function firstUniqChar(s) {
    const freq = {};
    
    // Count frequency
    for (let char of s) {
        freq[char] = (freq[char] || 0) + 1;
    }
    
    // Find first with frequency 1
    for (let i = 0; i < s.length; i++) {
        if (freq[s[i]] === 1) return i;
    }
    
    return -1;
}

// TIME: O(n), SPACE: O(1) - max 26 letters
```

---

**Problem 11: Longest Common Prefix (LeetCode 14)**
```javascript
// PROBLEM: Find longest common prefix among strings
// Input: ["flower","flow","flight"] → Output: "fl"

function longestCommonPrefix(strs) {
    if (strs.length === 0) return "";
    
    let prefix = strs[0]; // Start with first string
    
    for (let i = 1; i < strs.length; i++) {
        // Shrink prefix until it matches
        while (strs[i].indexOf(prefix) !== 0) {
            prefix = prefix.slice(0, -1); // Remove last char
            if (prefix === "") return "";
        }
    }
    
    return prefix;
}

// TIME: O(n * m) where m is average string length
```

**✅ Pattern 3 Complete: 45 minutes**

---

#### PATTERN 4: Stack (2 problems - 30 min)

**Problem 12: Valid Parentheses (LeetCode 20) - VERY COMMON!**
```javascript
// PROBLEM: Check if brackets are valid
// Input: "()[]{}",  → Output: true
// Input: "(]" → Output: false

function isValid(s) {
    const stack = [];
    const pairs = {
        ')': '(',
        '}': '{',
        ']': '['
    };
    
    for (let char of s) {
        if (char === '(' || char === '{' || char === '[') {
            stack.push(char); // Opening bracket
        } else {
            // Closing bracket
            if (stack.length === 0 || stack.pop() !== pairs[char]) {
                return false;
            }
        }
    }
    
    return stack.length === 0; // All brackets matched
}

// TIME: O(n), SPACE: O(n)
// KEY INSIGHT: Stack for matching pairs!
```

---

**Problem 13: Min Stack (LeetCode 155)**
```javascript
// PROBLEM: Implement stack with getMin() in O(1)

class MinStack {
    constructor() {
        this.stack = [];
        this.minStack = []; // Tracks minimum at each level
    }
    
    push(val) {
        this.stack.push(val);
        
        // Update min
        const currentMin = this.minStack.length === 0 ? val : 
                          Math.min(val, this.minStack[this.minStack.length - 1]);
        this.minStack.push(currentMin);
    }
    
    pop() {
        this.stack.pop();
        this.minStack.pop();
    }
    
    top() {
        return this.stack[this.stack.length - 1];
    }
    
    getMin() {
        return this.minStack[this.minStack.length - 1];
    }
}

// ALL OPERATIONS: O(1) time
```

**✅ Pattern 4 Complete: 30 minutes**

---

#### BONUS PROBLEMS (If Time Permits - 15 min)

**Problem 14: Merge Two Sorted Arrays (LeetCode 88)**
```javascript
// Merge nums2 into nums1 (nums1 has enough space)
function merge(nums1, m, nums2, n) {
    let i = m - 1; // Last element in nums1
    let j = n - 1; // Last element in nums2
    let k = m + n - 1; // Last position
    
    // Work backwards
    while (j >= 0) {
        if (i >= 0 && nums1[i] > nums2[j]) {
            nums1[k--] = nums1[i--];
        } else {
            nums1[k--] = nums2[j--];
        }
    }
}
```

---

**Problem 15: Reverse Linked List (LeetCode 206)**
```javascript
// If they ask about linked lists (less likely for TCS Digital)
function reverseList(head) {
    let prev = null;
    let curr = head;
    
    while (curr !== null) {
        let next = curr.next;
        curr.next = prev;
        prev = curr;
        curr = next;
    }
    
    return prev;
}
```

---

### 🎯 HOUR 2-3 SUMMARY

**What You Learned:**
- ✅ 15 problems covering 80% of interview questions
- ✅ 4 core patterns: Hashing, Two Pointers, Strings, Stack
- ✅ Template code you can modify for variations

**How to Use in Interview:**
- ✅ Recognize pattern → Apply template → Modify for problem
- ✅ Explain your thought process (they care about this!)
- ✅ Write clean, commented code

**Practice Now:**
- Pick 3 random problems from above
- Try to solve on PAPER (no IDE!)
- Time yourself: 15 min per problem

**✅ HOURS 2-3 COMPLETE!**



---

### HOUR 4-5: REACT/NEXT.JS RAPID-FIRE PREP
**Time:** 9:00 PM - 11:00 PM

#### Top 20 Questions You WILL Be Asked

**Q1: Explain React component lifecycle**
```
ANSWER:
"In functional components with hooks:

MOUNTING:
- Component renders first time
- useEffect with [] runs once (like componentDidMount)

UPDATING:
- State/props change → re-render
- useEffect with dependencies runs when they change

UNMOUNTING:
- Component removed from DOM
- useEffect cleanup function runs (return statement)

EXAMPLE:
useEffect(() => {
  // Mount: Setup
  const subscription = subscribeToAPI();
  
  return () => {
    // Unmount: Cleanup
    subscription.unsubscribe();
  };
}, []); // Empty array = run once on mount
```

---

**Q2: What is Virtual DOM? How does React use it?**
```
ANSWER:
"Virtual DOM is a lightweight copy of the real DOM in memory.

HOW IT WORKS:
1. State changes → React creates new Virtual DOM tree
2. React DIFFS (compares) new tree with old tree (Reconciliation)
3. React calculates minimal changes needed
4. Updates only changed parts in real DOM (efficient!)

WHY IT'S FAST:
- Real DOM manipulation is slow
- Virtual DOM diffing is fast (in-memory)
- Batch updates reduce reflows/repaints

EXAMPLE FROM MY WORK:
In Ecozaar product listing, 1000 products render fast because React only updates changed items, not entire list"
```

---

**Q3: useState vs useReducer - when to use which?**
```
ANSWER:
"useState: Simple state, 1-2 values
- const [count, setCount] = useState(0)
- Good for: toggles, form inputs, simple counters

useReducer: Complex state, multiple related values
- const [state, dispatch] = useReducer(reducer, initialState)
- Good for: objects with multiple fields, complex state logic

EXAMPLE FROM MY WORK:
- User profile form: useReducer (name, email, phone, address all related)
- Dark mode toggle: useState (simple boolean)"
```

---

**Q4: How does useEffect work? Explain dependency array**
```
ANSWER:
"useEffect runs side effects after render.

DEPENDENCY ARRAY CASES:

1. No array → runs after EVERY render
   useEffect(() => { console.log('Every render'); });

2. Empty array [] → runs ONCE on mount
   useEffect(() => { fetchData(); }, []);

3. With dependencies → runs when dependencies change
   useEffect(() => { fetchUser(userId); }, [userId]);

CLEANUP FUNCTION:
useEffect(() => {
  const timer = setInterval(() => {...}, 1000);
  return () => clearInterval(timer); // Cleanup on unmount
}, []);

COMMON MISTAKE: Missing dependencies → stale closures!
```

---

**Q5: Explain React.memo, useMemo, useCallback - differences?**
```
ANSWER:
"All are for performance optimization:

React.memo: Prevents component re-render if props same
- const MyComponent = React.memo(({ data }) => {...});
- Use when: Child re-renders too often but props don't change

useMemo: Memoizes COMPUTED VALUE
- const expensiveValue = useMemo(() => computeExpensive(data), [data]);
- Use when: Heavy calculations you don't want to repeat

useCallback: Memoizes FUNCTION REFERENCE
- const handleClick = useCallback(() => {...}, [deps]);
- Use when: Passing callbacks to React.memo'd children

WHEN I USE THEM:
- Product filtering in Ecozaar: useMemo for filtered list
- Event handlers passed to child components: useCallback
- Heavy list items: React.memo"
```

---

**Q6: What is Context API? When to use vs Redux?**
```
ANSWER:
"Context API: Built-in React state sharing across components without prop drilling

WHEN TO USE CONTEXT:
- Theme (dark/light mode)
- User authentication state
- Language preference
- 2-3 levels of prop drilling

WHEN TO USE REDUX/ZUSTAND:
- Complex state with many actions
- Time-travel debugging needed
- Multiple sources updating same state
- Large apps with 10+ global states

MY EXPERIENCE:
- Used Context for user auth state in Ecozaar
- Theme switching in Pulse Ecosystem
- For complex cart logic, would use Redux"
```

---

**Q7: Explain Next.js SSR, SSG, ISR - when to use each?**
```
ANSWER:
"Next.js has 3 rendering strategies:

1. SSG (Static Site Generation) - Build time
   - Use for: Blog posts, marketing pages, docs
   - Fast, SEO-friendly, cached on CDN
   - export async function getStaticProps()

2. SSR (Server-Side Rendering) - Request time
   - Use for: Personalized dashboards, auth-required pages
   - Fresh data on every request
   - export async function getServerSideProps()

3. ISR (Incremental Static Regeneration)
   - Use for: Product pages, frequently updated content
   - Static but updates periodically
   - getStaticProps with revalidate: 60 (seconds)

MY WORK:
- Ecozaar product pages: ISR (static but update daily)
- User dashboard: SSR (personalized data)
- Blog: SSG (doesn't change often)"
```

---

**Q8: How do you optimize React app performance?**
```
ANSWER:
"Multiple strategies:

1. CODE SPLITTING
   - React.lazy() + Suspense for route-based splitting
   - Reduces initial bundle size

2. MEMOIZATION
   - React.memo, useMemo, useCallback for expensive operations

3. VIRTUAL SCROLLING
   - For long lists (react-window, react-virtualized)
   - Only render visible items

4. IMAGE OPTIMIZATION
   - Next.js Image component (auto lazy load, WebP format)

5. AVOID UNNECESSARY RE-RENDERS
   - Move state down (co-location)
   - Split large components
   - Use proper keys in lists

MY EXPERIENCE:
- In Ecozaar: Lazy loaded admin modules, reduced initial load by 40%
- In Pulse: Virtual scrolling for 10,000+ inventory items"
```

---

**Q9: Explain React keys - why are they important?**
```
ANSWER:
"Keys help React identify which items changed, added, or removed in lists.

WHY IMPORTANT:
- React uses keys for efficient reconciliation
- Without keys or with wrong keys (like index), bugs occur

GOOD KEY:
- Unique, stable identifier (database ID)
<li key={item.id}>{item.name}</li>

BAD KEY:
- Array index (breaks on reorder/delete)
<li key={index}>{item.name}</li>

REAL BUG I FIXED:
- Product list using index as key
- Deleting items caused wrong product to show
- Changed to product.id, fixed the issue"
```

---

**Q10: How do you handle forms in React?**
```
ANSWER:
"Two approaches:

1. CONTROLLED COMPONENTS (I prefer this)
   - React state controls input value
   - const [name, setName] = useState('')
   - <input value={name} onChange={e => setName(e.target.value)} />

2. UNCONTROLLED COMPONENTS
   - DOM manages value, use refs
   - const inputRef = useRef()
   - <input ref={inputRef} />

FOR COMPLEX FORMS:
- I use react-hook-form library
- Validation with Yup or Zod
- Better performance (less re-renders)

EXAMPLE FROM WORK:
- User registration in Ecozaar: react-hook-form + Zod validation
- Real-time validation, good UX"
```

---

**Q11: Explain error boundaries in React**
```
ANSWER:
"Error boundaries catch JavaScript errors in child components.

CLASS COMPONENT (error boundaries must be class):
class ErrorBoundary extends React.Component {
  state = { hasError: false };
  
  static getDerivedStateFromError(error) {
    return { hasError: true };
  }
  
  componentDidCatch(error, errorInfo) {
    logErrorToService(error, errorInfo);
  }
  
  render() {
    if (this.state.hasError) {
      return <h1>Something went wrong</h1>;
    }
    return this.props.children;
  }
}

USAGE:
<ErrorBoundary>
  <MyApp />
</ErrorBoundary>

NOTE: Doesn't catch errors in:
- Event handlers (use try-catch)
- Async code
- SSR
- Errors in error boundary itself"
```

---

**Q12: What are Higher-Order Components (HOC)?**
```
ANSWER:
"HOC is a function that takes a component and returns a new component with added props/logic.

EXAMPLE:
function withAuth(Component) {
  return function AuthComponent(props) {
    const { user } = useAuth();
    
    if (!user) return <Redirect to="/login" />;
    
    return <Component {...props} user={user} />;
  };
}

// Usage
const ProtectedDashboard = withAuth(Dashboard);

MODERN ALTERNATIVE: Custom hooks
- I prefer custom hooks (useAuth) over HOCs
- Easier to understand, better TypeScript support

MY USAGE:
- Previously used HOC for auth wrapper
- Now use custom hook: useAuth() in component"
```

---

**Q13: Explain React Router - how does routing work?**
```
ANSWER:
"React Router enables SPA navigation without page reloads.

KEY CONCEPTS:

1. BROWSER ROUTER
   <BrowserRouter>
     <Routes>
       <Route path="/" element={<Home />} />
       <Route path="/about" element={<About />} />
     </Routes>
   </BrowserRouter>

2. NAVIGATION
   - Link component: <Link to="/about">About</Link>
   - useNavigate hook: const navigate = useNavigate(); navigate('/home');

3. ROUTE PARAMS
   - Route: <Route path="/user/:id" element={<User />} />
   - Access: const { id } = useParams();

4. PROTECTED ROUTES
   - Wrap with auth check
   - Redirect if not authenticated

MY EXPERIENCE:
- Implemented role-based routing in Ecozaar
- Admin routes protected, redirect to login if unauthorized"
```

---

**Q14: How do you handle API calls in React?**
```
ANSWER:
"Multiple approaches:

1. USEEFFECT + FETCH/AXIOS (Basic)
useEffect(() => {
  async function fetchData() {
    const response = await fetch('/api/users');
    const data = await response.json();
    setUsers(data);
  }
  fetchData();
}, []);

2. CUSTOM HOOK (Reusable)
function useFetch(url) {
  const [data, setData] = useState(null);
  const [loading, setLoading] = useState(true);
  
  useEffect(() => {
    fetch(url).then(res => res.json()).then(setData).finally(() => setLoading(false));
  }, [url]);
  
  return { data, loading };
}

3. REACT QUERY / SWR (Production, I prefer)
const { data, isLoading } = useQuery('users', fetchUsers);
- Auto caching, refetching, error handling

MY WORK:
- In Ecozaar: Custom hooks for API calls
- In Pulse: React Query for complex data fetching
- Error handling with try-catch, user-friendly messages"
```

---

**Q15: Explain prop drilling and how to avoid it**
```
ANSWER:
"Prop drilling = passing props through multiple levels of components that don't need them.

PROBLEM:
<App>
  <Parent theme={theme}>
    <Child theme={theme}>
      <GrandChild theme={theme} /> // Only GrandChild needs it!
    </Child>
  </Parent>
</App>

SOLUTIONS:

1. CONTEXT API
const ThemeContext = createContext();
- Provide at top, consume where needed
- No drilling!

2. COMPONENT COMPOSITION
- Pass components as children
- Avoid unnecessary levels

3. STATE MANAGEMENT (Redux/Zustand)
- Global state accessible anywhere

MY APPROACH:
- For 2-3 levels: Just pass props (simple)
- For theme/auth: Context API
- For complex app state: Redux/Zustand"
```

---

**Q16: What is code splitting? How to implement in React?**
```
ANSWER:
"Code splitting = breaking app into smaller chunks, load on demand.

IMPLEMENTATION:

1. ROUTE-BASED SPLITTING (Most common)
import React, { lazy, Suspense } from 'react';

const Dashboard = lazy(() => import('./Dashboard'));
const Profile = lazy(() => import('./Profile'));

function App() {
  return (
    <Suspense fallback={<Loading />}>
      <Routes>
        <Route path="/dashboard" element={<Dashboard />} />
        <Route path="/profile" element={<Profile />} />
      </Routes>
    </Suspense>
  );
}

2. COMPONENT-BASED
const HeavyComponent = lazy(() => import('./HeavyComponent'));

BENEFITS:
- Smaller initial bundle
- Faster first load
- Load heavy features only when needed

MY EXPERIENCE:
- In Ecozaar: Admin panel loaded separately
- Reduced initial bundle from 800KB to 300KB"
```

---

**Q17: How do you test React components?**
```
ANSWER:
"I use Jest + React Testing Library.

TEST TYPES:

1. UNIT TESTS (Components)
test('renders button with text', () => {
  render(<Button>Click me</Button>);
  expect(screen.getByText('Click me')).toBeInTheDocument();
});

2. INTEGRATION TESTS (User flows)
test('user can submit form', async () => {
  render(<Form />);
  userEvent.type(screen.getByLabelText('Name'), 'John');
  userEvent.click(screen.getByRole('button'));
  await waitFor(() => {
    expect(screen.getByText('Success')).toBeInTheDocument();
  });
});

3. SNAPSHOT TESTS
expect(component).toMatchSnapshot();

MY APPROACH:
- Test user behavior, not implementation
- Focus on critical paths
- Mock API calls with MSW

EXPERIENCE:
- Wrote tests for user authentication flow
- Achieved 80% code coverage in critical modules"
```

---

**Q18: Explain React Portals - when to use?**
```
ANSWER:
"Portals render children into a DOM node outside parent hierarchy.

SYNTAX:
ReactDOM.createPortal(child, container)

USE CASES:
1. Modals/Dialogs (render at root level)
2. Tooltips (avoid z-index issues)
3. Dropdowns
4. Notifications/Toasts

EXAMPLE:
function Modal({ children }) {
  return ReactDOM.createPortal(
    <div className="modal">{children}</div>,
    document.getElementById('modal-root')
  );
}

WHY USEFUL:
- Avoids CSS overflow/z-index issues
- Semantic HTML structure
- Event bubbling still works!

MY USAGE:
- Modal dialogs in Ecozaar admin panel
- Toast notifications in Pulse Ecosystem"
```

---

**Q19: What are React Server Components? (Next.js 13+)**
```
ANSWER:
"Server Components render on server, send HTML to client.

DIFFERENCE FROM CLIENT COMPONENTS:

SERVER COMPONENTS (default in Next.js App Router):
- Can access database directly
- Can use server-only packages
- Zero JavaScript to client (smaller bundle!)
- Can't use useState, useEffect, event handlers

CLIENT COMPONENTS ('use client' directive):
- Interactive components
- Can use hooks, event handlers
- Run in browser

WHEN TO USE:
- Server: Static content, data fetching, layouts
- Client: Forms, interactivity, browser APIs

EXAMPLE:
// app/users/page.tsx (Server Component)
async function UsersPage() {
  const users = await db.users.findMany(); // Direct DB access!
  return <UserList users={users} />; // Pass to client component
}

MY UNDERSTANDING:
- Newer Next.js feature (13+)
- I'm learning this, but understand the concept
- Reduces client JavaScript, improves performance"
```

---

**Q20: How do you handle authentication in React apps?**
```
ANSWER:
"Multiple strategies based on requirements:

1. JWT TOKEN APPROACH (I use this)
LOGIN FLOW:
- User submits credentials
- Server returns JWT token
- Store in httpOnly cookie (secure!) or localStorage (less secure)
- Include in Authorization header for API calls

IMPLEMENTATION:
const [user, setUser] = useState(null);

useEffect(() => {
  const token = getToken();
  if (token) {
    verifyToken(token).then(setUser);
  }
}, []);

function ProtectedRoute({ children }) {
  return user ? children : <Navigate to="/login" />;
}

2. SESSION-BASED
- Server maintains sessions
- Client receives session cookie

3. OAUTH (Google/GitHub login)
- Third-party authentication
- Use libraries like next-auth

MY EXPERIENCE:
- Implemented JWT auth in Ecozaar
- Role-based access control (RBAC)
- Refresh token rotation for security
- Protected routes using custom hook"
```

---

### 🎯 PRACTICE DRILL (30 min)

Pick 10 random questions from above, close the notes, and answer them OUT LOUD (simulate interview!).

**Timer: 2-3 min per answer**

If you stumble, review that answer again.

**✅ HOUR 4-5 COMPLETE!**

