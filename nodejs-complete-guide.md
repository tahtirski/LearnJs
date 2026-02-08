# Modern Node.js Complete Guide 🚀
> A compact, interview-ready guide for learning Node.js fast

---

## Table of Contents
1. [What is Node.js?](#1-what-is-nodejs)
2. [Installation & Setup](#2-installation--setup)
3. [Node.js Fundamentals](#3-nodejs-fundamentals)
4. [Modules System](#4-modules-system)
5. [Built-in Modules](#5-built-in-modules)
6. [npm & Package Management](#6-npm--package-management)
7. [Asynchronous Programming](#7-asynchronous-programming)
8. [Event Loop Deep Dive](#8-event-loop-deep-dive)
9. [File System Operations](#9-file-system-operations)
10. [HTTP & Web Servers](#10-http--web-servers)
11. [Express.js Framework](#11-expressjs-framework)
12. [REST API Development](#12-rest-api-development)
13. [Middleware](#13-middleware)
14. [Error Handling](#14-error-handling)
15. [Database Integration](#15-database-integration)
16. [Authentication & Security](#16-authentication--security)
17. [Environment Variables](#17-environment-variables)
18. [Testing](#18-testing)
19. [Streams & Buffers](#19-streams--buffers)
20. [Process & Child Processes](#20-process--child-processes)
21. [Clustering & Performance](#21-clustering--performance)
22. [Common Interview Questions](#22-common-interview-questions)

---

## 1. What is Node.js?

Node.js is a **JavaScript runtime** built on Chrome's V8 engine that allows you to run JavaScript on the server-side. It's not a programming language or framework—it's an environment.

### Key Characteristics:
- **Single-threaded**: Uses one main thread for JavaScript execution
- **Non-blocking I/O**: Doesn't wait for operations to complete before moving on
- **Event-driven**: Uses events to handle asynchronous operations
- **Cross-platform**: Runs on Windows, macOS, and Linux

### Why Use Node.js?
```
✅ Same language (JavaScript) for frontend and backend
✅ Excellent for I/O-heavy applications (APIs, real-time apps)
✅ Huge ecosystem (npm has millions of packages)
✅ Fast execution (V8 engine compiles JS to machine code)
✅ Great for microservices architecture
```

### When NOT to Use Node.js:
```
❌ CPU-intensive tasks (heavy calculations, video processing)
❌ Applications requiring multi-threading by design
```

---

## 2. Installation & Setup

### Installing Node.js
Download from [nodejs.org](https://nodejs.org). Choose **LTS (Long Term Support)** for production.

### Verify Installation
```bash
node --version    # Check Node.js version
npm --version     # Check npm version
```

### Running JavaScript Files
```bash
node app.js       # Run a file
node              # Enter REPL (interactive mode)
```

### REPL (Read-Eval-Print Loop)
```bash
$ node
> console.log("Hello")
Hello
> 2 + 2
4
> .exit            # Exit REPL
```

---

## 3. Node.js Fundamentals

### Global Objects
Unlike browsers (where `window` is global), Node.js has different global objects:

```javascript
// These are available everywhere without importing
console.log(__dirname);   // Current directory path
console.log(__filename);  // Current file path
console.log(process);     // Information about the current process
console.log(global);      // Global namespace object

// setTimeout, setInterval, setImmediate are also global
setTimeout(() => console.log("After 1 second"), 1000);
```

### The `process` Object
```javascript
// Command line arguments
console.log(process.argv);        // Array of arguments

// Environment variables
console.log(process.env.PATH);    // Access env variables

// Exit the process
process.exit(0);                  // 0 = success, 1 = error

// Current working directory
console.log(process.cwd());

// Process ID
console.log(process.pid);
```

---

## 4. Modules System

Node.js uses modules to organize code. There are two module systems:

### CommonJS (Traditional - still widely used)
```javascript
// math.js - Exporting
const add = (a, b) => a + b;
const subtract = (a, b) => a - b;

module.exports = { add, subtract };
// OR
module.exports.add = add;
// OR
exports.add = add;  // shorthand (but be careful!)

// app.js - Importing
const math = require('./math');       // Local file
const fs = require('fs');             // Built-in module
const express = require('express');   // npm package

console.log(math.add(2, 3));  // 5

// Destructuring import
const { add, subtract } = require('./math');
```

### ES Modules (Modern - recommended for new projects)
```javascript
// math.js - Exporting
export const add = (a, b) => a + b;
export const subtract = (a, b) => a - b;

// Default export
export default function multiply(a, b) {
  return a * b;
}

// app.js - Importing
import { add, subtract } from './math.js';
import multiply from './math.js';
import * as math from './math.js';  // Import all

// To use ES Modules, either:
// 1. Use .mjs extension
// 2. Add "type": "module" in package.json
```

### Key Difference
| Feature | CommonJS | ES Modules |
|---------|----------|------------|
| Syntax | `require()` / `module.exports` | `import` / `export` |
| Loading | Synchronous | Asynchronous |
| File Extension | `.js` or `.cjs` | `.mjs` or `.js` with config |
| Top-level await | ❌ No | ✅ Yes |

---

## 5. Built-in Modules

Node.js comes with many useful modules—no installation needed!

### path - File Path Utilities
```javascript
const path = require('path');

// Join paths (handles OS differences automatically)
path.join('/users', 'john', 'docs', 'file.txt');
// Output: /users/john/docs/file.txt (Unix)
// Output: \users\john\docs\file.txt (Windows)

// Get file extension
path.extname('file.txt');           // '.txt'

// Get filename
path.basename('/users/file.txt');   // 'file.txt'
path.basename('/users/file.txt', '.txt');  // 'file'

// Get directory name
path.dirname('/users/john/file.txt');  // '/users/john'

// Resolve to absolute path
path.resolve('docs', 'file.txt');   // Full absolute path

// Parse path into object
path.parse('/users/file.txt');
// { root: '/', dir: '/users', base: 'file.txt', ext: '.txt', name: 'file' }
```

### os - Operating System Info
```javascript
const os = require('os');

os.platform();      // 'win32', 'darwin', 'linux'
os.arch();          // 'x64', 'arm64'
os.cpus();          // CPU info array
os.totalmem();      // Total memory in bytes
os.freemem();       // Free memory in bytes
os.homedir();       // User's home directory
os.hostname();      // Computer name
os.uptime();        // System uptime in seconds
```

### url - URL Parsing
```javascript
const { URL } = require('url');

const myUrl = new URL('https://example.com:8080/path?name=john&age=30');

myUrl.hostname;     // 'example.com'
myUrl.port;         // '8080'
myUrl.pathname;     // '/path'
myUrl.searchParams; // URLSearchParams object
myUrl.searchParams.get('name');  // 'john'
myUrl.searchParams.append('city', 'NYC');
myUrl.toString();   // Full URL string
```

### crypto - Cryptography
```javascript
const crypto = require('crypto');

// Hash a password
const hash = crypto.createHash('sha256')
  .update('password123')
  .digest('hex');

// Random bytes
const randomBytes = crypto.randomBytes(16).toString('hex');

// UUID generation
const uuid = crypto.randomUUID();

// HMAC (for API signatures)
const hmac = crypto.createHmac('sha256', 'secret-key')
  .update('message')
  .digest('hex');
```

---

## 6. npm & Package Management

npm (Node Package Manager) manages dependencies for your projects.

### Initializing a Project
```bash
npm init           # Interactive setup
npm init -y        # Quick setup with defaults
```

This creates `package.json` - the heart of your Node.js project.

### package.json Explained
```json
{
  "name": "my-app",
  "version": "1.0.0",
  "description": "My Node.js app",
  "main": "index.js",        // Entry point
  "scripts": {               // Custom commands
    "start": "node index.js",
    "dev": "nodemon index.js",
    "test": "jest"
  },
  "dependencies": {          // Production packages
    "express": "^4.18.2"
  },
  "devDependencies": {       // Development-only packages
    "nodemon": "^3.0.0"
  }
}
```

### Version Numbers (Semantic Versioning)
```
"express": "4.18.2"    → Exactly 4.18.2
"express": "^4.18.2"   → 4.x.x (minor + patch updates)
"express": "~4.18.2"   → 4.18.x (patch updates only)
"express": "*"         → Any version (dangerous!)
```

### Common npm Commands
```bash
# Installing packages
npm install express           # Install & add to dependencies
npm install nodemon -D        # Install as devDependency
npm install                   # Install all from package.json
npm install express@4.17.0    # Specific version

# Removing packages
npm uninstall express

# Updating packages
npm update                    # Update all packages
npm outdated                  # Check for outdated packages

# Global packages (available system-wide)
npm install -g nodemon
npm list -g --depth=0         # List global packages

# Other useful commands
npm run <script-name>         # Run a script from package.json
npm cache clean --force       # Clear npm cache
```

### package-lock.json
Automatically generated. Locks exact versions of ALL dependencies (including sub-dependencies). **Always commit this file!**

### npx - Execute Packages
```bash
npx create-react-app my-app   # Run without installing globally
npx nodemon index.js          # Run package temporarily
```

---

## 7. Asynchronous Programming

This is **THE MOST IMPORTANT** concept in Node.js! JavaScript is single-threaded, so async code prevents blocking.

### 1. Callbacks (Old Way)
```javascript
const fs = require('fs');

// Callback pattern: function(error, result)
fs.readFile('file.txt', 'utf8', (err, data) => {
  if (err) {
    console.error('Error:', err);
    return;
  }
  console.log(data);
});

console.log('This runs BEFORE file is read!');
```

#### Callback Hell (The Problem)
```javascript
// Nested callbacks become unreadable
fs.readFile('file1.txt', (err, data1) => {
  fs.readFile('file2.txt', (err, data2) => {
    fs.readFile('file3.txt', (err, data3) => {
      // This is "callback hell" or "pyramid of doom"
    });
  });
});
```

### 2. Promises (Better)
```javascript
const fs = require('fs').promises;  // Promise-based API

// Creating a Promise
const myPromise = new Promise((resolve, reject) => {
  const success = true;
  if (success) {
    resolve('It worked!');
  } else {
    reject('It failed!');
  }
});

// Consuming Promises
myPromise
  .then(result => console.log(result))
  .catch(error => console.error(error))
  .finally(() => console.log('Always runs'));

// Chaining (solves callback hell)
fs.readFile('file1.txt', 'utf8')
  .then(data1 => {
    console.log(data1);
    return fs.readFile('file2.txt', 'utf8');
  })
  .then(data2 => {
    console.log(data2);
  })
  .catch(err => console.error(err));
```

### 3. Async/Await (Modern - Recommended)
```javascript
const fs = require('fs').promises;

// async function always returns a Promise
async function readFiles() {
  try {
    const data1 = await fs.readFile('file1.txt', 'utf8');
    const data2 = await fs.readFile('file2.txt', 'utf8');
    console.log(data1, data2);
  } catch (error) {
    console.error('Error:', error);
  }
}

readFiles();

// Arrow function version
const fetchData = async () => {
  const response = await fetch('https://api.example.com/data');
  const data = await response.json();
  return data;
};
```

### Parallel vs Sequential Execution
```javascript
// SEQUENTIAL - One after another (slower)
async function sequential() {
  const user = await getUser();       // Wait...
  const posts = await getPosts();     // Then wait...
  const comments = await getComments(); // Then wait...
}

// PARALLEL - All at once (faster!)
async function parallel() {
  const [user, posts, comments] = await Promise.all([
    getUser(),
    getPosts(),
    getComments()
  ]);
}

// Promise.allSettled - Don't stop on error
const results = await Promise.allSettled([
  fetch('/api/1'),
  fetch('/api/2'),  // Even if this fails, others continue
  fetch('/api/3')
]);
// results: [{ status: 'fulfilled', value: ... }, { status: 'rejected', reason: ... }, ...]
```

---

## 8. Event Loop Deep Dive

The event loop is what allows Node.js to perform non-blocking operations despite JavaScript being single-threaded.

### How It Works
```
   ┌───────────────────────────┐
┌─>│           timers          │  ← setTimeout, setInterval
│  └─────────────┬─────────────┘
│  ┌─────────────┴─────────────┐
│  │     pending callbacks     │  ← I/O callbacks
│  └─────────────┬─────────────┘
│  ┌─────────────┴─────────────┐
│  │       idle, prepare       │  ← internal use
│  └─────────────┬─────────────┘
│  ┌─────────────┴─────────────┐
│  │           poll            │  ← retrieve new I/O events
│  └─────────────┬─────────────┘
│  ┌─────────────┴─────────────┐
│  │           check           │  ← setImmediate
│  └─────────────┬─────────────┘
│  ┌─────────────┴─────────────┐
└──┤      close callbacks      │  ← socket.on('close')
   └───────────────────────────┘
```

### Execution Order Example
```javascript
console.log('1: Start');

setTimeout(() => console.log('2: setTimeout'), 0);

setImmediate(() => console.log('3: setImmediate'));

Promise.resolve().then(() => console.log('4: Promise'));

process.nextTick(() => console.log('5: nextTick'));

console.log('6: End');

// Output order:
// 1: Start
// 6: End
// 5: nextTick (Microtask - highest priority)
// 4: Promise (Microtask)
// 2: setTimeout (Timer phase)
// 3: setImmediate (Check phase)
```

### Priority (Highest to Lowest)
1. **process.nextTick()** - Runs before anything else
2. **Promises/Microtasks** - After nextTick, before timers
3. **Timers** - setTimeout, setInterval
4. **I/O callbacks** - File operations, network
5. **setImmediate()** - After I/O, before next loop

### Interview Tip 💡
> "The event loop allows Node.js to handle thousands of concurrent connections with a single thread by offloading I/O operations to the system kernel and using callbacks to process results."

---

## 9. File System Operations

The `fs` module handles all file operations.

### Reading Files
```javascript
const fs = require('fs');
const fsPromises = require('fs').promises;

// Synchronous (BLOCKS - avoid in production)
const data = fs.readFileSync('file.txt', 'utf8');

// Asynchronous with callback
fs.readFile('file.txt', 'utf8', (err, data) => {
  if (err) throw err;
  console.log(data);
});

// Async/Await (recommended)
async function readFile() {
  const data = await fsPromises.readFile('file.txt', 'utf8');
  console.log(data);
}
```

### Writing Files
```javascript
// Write (creates or overwrites)
await fsPromises.writeFile('file.txt', 'Hello World');

// Append to file
await fsPromises.appendFile('file.txt', '\nNew line');

// Write with options
await fsPromises.writeFile('file.txt', 'content', {
  encoding: 'utf8',
  flag: 'w'  // w=write, a=append, wx=fail if exists
});
```

### File & Directory Operations
```javascript
// Check if file exists
const exists = fs.existsSync('file.txt');

// Get file info
const stats = await fsPromises.stat('file.txt');
console.log(stats.isFile());      // true
console.log(stats.isDirectory()); // false
console.log(stats.size);          // Size in bytes

// Delete file
await fsPromises.unlink('file.txt');

// Rename/Move file
await fsPromises.rename('old.txt', 'new.txt');

// Create directory
await fsPromises.mkdir('new-folder');
await fsPromises.mkdir('path/to/folder', { recursive: true });

// Read directory contents
const files = await fsPromises.readdir('folder');

// Delete directory
await fsPromises.rmdir('folder');
await fsPromises.rm('folder', { recursive: true }); // With contents
```

### Watching Files
```javascript
const watcher = fs.watch('file.txt', (eventType, filename) => {
  console.log(`${eventType}: ${filename}`);
});

// Stop watching
watcher.close();
```

---

## 10. HTTP & Web Servers

### Creating a Basic HTTP Server
```javascript
const http = require('http');

const server = http.createServer((req, res) => {
  // req = incoming request, res = outgoing response
  
  console.log(req.method);  // GET, POST, etc.
  console.log(req.url);     // /path
  console.log(req.headers); // Request headers
  
  // Set response headers
  res.setHeader('Content-Type', 'text/html');
  res.statusCode = 200;
  
  // Send response
  res.end('<h1>Hello World!</h1>');
});

const PORT = 3000;
server.listen(PORT, () => {
  console.log(`Server running on http://localhost:${PORT}`);
});
```

### Simple Routing
```javascript
const http = require('http');

const server = http.createServer((req, res) => {
  const { method, url } = req;
  
  // Set content type
  res.setHeader('Content-Type', 'application/json');
  
  if (method === 'GET' && url === '/') {
    res.end(JSON.stringify({ message: 'Home page' }));
  } 
  else if (method === 'GET' && url === '/api/users') {
    res.end(JSON.stringify({ users: ['John', 'Jane'] }));
  }
  else if (method === 'POST' && url === '/api/users') {
    let body = '';
    req.on('data', chunk => body += chunk);
    req.on('end', () => {
      const user = JSON.parse(body);
      res.statusCode = 201;
      res.end(JSON.stringify({ created: user }));
    });
  }
  else {
    res.statusCode = 404;
    res.end(JSON.stringify({ error: 'Not Found' }));
  }
});

server.listen(3000);
```

### Making HTTP Requests
```javascript
// Using built-in fetch (Node 18+)
const response = await fetch('https://api.example.com/data');
const data = await response.json();

// Using https module (older way)
const https = require('https');

https.get('https://api.example.com/data', (res) => {
  let data = '';
  res.on('data', chunk => data += chunk);
  res.on('end', () => console.log(JSON.parse(data)));
});
```

---

## 11. Express.js Framework

Express is the most popular Node.js web framework. It simplifies routing, middleware, and more.

### Setup
```bash
npm install express
```

### Basic Express Server
```javascript
const express = require('express');
const app = express();

// Middleware to parse JSON bodies
app.use(express.json());

// Middleware to parse URL-encoded bodies
app.use(express.urlencoded({ extended: true }));

// Static files
app.use(express.static('public'));

// Routes
app.get('/', (req, res) => {
  res.send('Hello World!');
});

app.get('/api/users', (req, res) => {
  res.json({ users: ['John', 'Jane'] });
});

app.post('/api/users', (req, res) => {
  const { name, email } = req.body;
  res.status(201).json({ id: 1, name, email });
});

// Start server
const PORT = process.env.PORT || 3000;
app.listen(PORT, () => {
  console.log(`Server running on port ${PORT}`);
});
```

### Route Parameters & Query Strings
```javascript
// Route parameters - /users/123
app.get('/users/:id', (req, res) => {
  const userId = req.params.id;  // "123"
  res.json({ userId });
});

// Multiple parameters - /users/123/posts/456
app.get('/users/:userId/posts/:postId', (req, res) => {
  const { userId, postId } = req.params;
  res.json({ userId, postId });
});

// Query strings - /search?q=node&limit=10
app.get('/search', (req, res) => {
  const { q, limit } = req.query;
  res.json({ query: q, limit });
});
```

### Express Router (Organizing Routes)
```javascript
// routes/users.js
const express = require('express');
const router = express.Router();

router.get('/', (req, res) => {
  res.json({ users: [] });
});

router.get('/:id', (req, res) => {
  res.json({ user: { id: req.params.id } });
});

router.post('/', (req, res) => {
  res.status(201).json({ user: req.body });
});

module.exports = router;

// app.js
const userRoutes = require('./routes/users');
app.use('/api/users', userRoutes);

// Now these work:
// GET /api/users
// GET /api/users/123
// POST /api/users
```

---

## 12. REST API Development

### REST Principles
- **GET** - Read data
- **POST** - Create data
- **PUT** - Update entire resource
- **PATCH** - Update partial resource
- **DELETE** - Remove data

### Full CRUD Example
```javascript
const express = require('express');
const app = express();
app.use(express.json());

// In-memory "database"
let users = [
  { id: 1, name: 'John', email: 'john@example.com' },
  { id: 2, name: 'Jane', email: 'jane@example.com' }
];

// GET all users
app.get('/api/users', (req, res) => {
  res.json(users);
});

// GET single user
app.get('/api/users/:id', (req, res) => {
  const user = users.find(u => u.id === parseInt(req.params.id));
  if (!user) {
    return res.status(404).json({ error: 'User not found' });
  }
  res.json(user);
});

// CREATE user
app.post('/api/users', (req, res) => {
  const { name, email } = req.body;
  
  // Validation
  if (!name || !email) {
    return res.status(400).json({ error: 'Name and email are required' });
  }
  
  const newUser = {
    id: users.length + 1,
    name,
    email
  };
  users.push(newUser);
  res.status(201).json(newUser);
});

// UPDATE user (full)
app.put('/api/users/:id', (req, res) => {
  const user = users.find(u => u.id === parseInt(req.params.id));
  if (!user) {
    return res.status(404).json({ error: 'User not found' });
  }
  
  user.name = req.body.name;
  user.email = req.body.email;
  res.json(user);
});

// UPDATE user (partial)
app.patch('/api/users/:id', (req, res) => {
  const user = users.find(u => u.id === parseInt(req.params.id));
  if (!user) {
    return res.status(404).json({ error: 'User not found' });
  }
  
  if (req.body.name) user.name = req.body.name;
  if (req.body.email) user.email = req.body.email;
  res.json(user);
});

// DELETE user
app.delete('/api/users/:id', (req, res) => {
  const index = users.findIndex(u => u.id === parseInt(req.params.id));
  if (index === -1) {
    return res.status(404).json({ error: 'User not found' });
  }
  
  users.splice(index, 1);
  res.status(204).send(); // No content
});

app.listen(3000);
```

### HTTP Status Codes to Know
```
200 OK - Success
201 Created - Resource created
204 No Content - Success, nothing to return
400 Bad Request - Invalid input
401 Unauthorized - Authentication required
403 Forbidden - Authenticated but not allowed
404 Not Found - Resource doesn't exist
409 Conflict - Resource already exists
500 Internal Server Error - Server crashed
```

---

## 13. Middleware

Middleware are functions that execute during the request-response cycle. They can:
- Execute code
- Modify request/response objects
- End the request-response cycle
- Call the next middleware

### Middleware Structure
```javascript
const myMiddleware = (req, res, next) => {
  // Do something
  console.log('Middleware executed');
  
  // Call next() to pass control to the next middleware
  next();
  
  // OR end the cycle
  // res.status(401).json({ error: 'Unauthorized' });
};
```

### Types of Middleware
```javascript
// 1. Application-level middleware
app.use((req, res, next) => {
  console.log(`${req.method} ${req.url}`);
  next();
});

// 2. Route-level middleware
app.get('/protected', authMiddleware, (req, res) => {
  res.json({ secret: 'data' });
});

// 3. Error-handling middleware (4 parameters!)
app.use((err, req, res, next) => {
  console.error(err.stack);
  res.status(500).json({ error: 'Something went wrong!' });
});

// 4. Built-in middleware
app.use(express.json());           // Parse JSON bodies
app.use(express.urlencoded());     // Parse URL-encoded bodies
app.use(express.static('public')); // Serve static files

// 5. Third-party middleware
const cors = require('cors');
const helmet = require('helmet');
const morgan = require('morgan');

app.use(cors());         // Enable CORS
app.use(helmet());       // Security headers
app.use(morgan('dev'));  // Request logging
```

### Practical Middleware Examples
```javascript
// Logging middleware
const logger = (req, res, next) => {
  console.log(`[${new Date().toISOString()}] ${req.method} ${req.url}`);
  next();
};

// Authentication middleware
const authenticate = (req, res, next) => {
  const token = req.headers.authorization?.split(' ')[1];
  
  if (!token) {
    return res.status(401).json({ error: 'Token required' });
  }
  
  try {
    const decoded = jwt.verify(token, process.env.JWT_SECRET);
    req.user = decoded;  // Attach user to request
    next();
  } catch (error) {
    res.status(401).json({ error: 'Invalid token' });
  }
};

// Authorization middleware
const authorize = (...roles) => {
  return (req, res, next) => {
    if (!roles.includes(req.user.role)) {
      return res.status(403).json({ error: 'Access denied' });
    }
    next();
  };
};

// Usage
app.get('/admin', authenticate, authorize('admin'), (req, res) => {
  res.json({ message: 'Admin area' });
});
```

---

## 14. Error Handling

### Synchronous Errors
```javascript
// Express catches these automatically
app.get('/error', (req, res) => {
  throw new Error('Something went wrong!');
});
```

### Asynchronous Errors
```javascript
// Need to pass to next()
app.get('/async-error', async (req, res, next) => {
  try {
    const data = await someAsyncOperation();
    res.json(data);
  } catch (error) {
    next(error);  // Pass to error handler
  }
});

// OR use express-async-errors package
require('express-async-errors');
// Now async errors are caught automatically!
```

### Custom Error Class
```javascript
class AppError extends Error {
  constructor(message, statusCode) {
    super(message);
    this.statusCode = statusCode;
    this.isOperational = true; // vs programming errors
  }
}

// Usage
app.get('/user/:id', async (req, res) => {
  const user = await User.findById(req.params.id);
  if (!user) {
    throw new AppError('User not found', 404);
  }
  res.json(user);
});
```

### Global Error Handler
```javascript
// Must be LAST middleware
app.use((err, req, res, next) => {
  console.error(err.stack);
  
  // Operational, trusted error
  if (err.isOperational) {
    return res.status(err.statusCode).json({
      status: 'error',
      message: err.message
    });
  }
  
  // Programming or unknown error
  res.status(500).json({
    status: 'error',
    message: 'Something went wrong!'
  });
});
```

### Handling Unhandled Errors
```javascript
// Unhandled promise rejections
process.on('unhandledRejection', (reason, promise) => {
  console.error('Unhandled Rejection:', reason);
  // Close server gracefully
  server.close(() => process.exit(1));
});

// Uncaught exceptions
process.on('uncaughtException', (error) => {
  console.error('Uncaught Exception:', error);
  process.exit(1);
});
```

---

## 15. Database Integration

### MongoDB with Mongoose
```bash
npm install mongoose
```

```javascript
const mongoose = require('mongoose');

// Connect to MongoDB
mongoose.connect('mongodb://localhost:27017/myapp')
  .then(() => console.log('Connected to MongoDB'))
  .catch(err => console.error('Connection error:', err));

// Define Schema
const userSchema = new mongoose.Schema({
  name: {
    type: String,
    required: [true, 'Name is required'],
    trim: true,
    minlength: 2,
    maxlength: 50
  },
  email: {
    type: String,
    required: true,
    unique: true,
    lowercase: true
  },
  password: {
    type: String,
    required: true,
    minlength: 8,
    select: false  // Don't return in queries
  },
  role: {
    type: String,
    enum: ['user', 'admin'],
    default: 'user'
  },
  createdAt: {
    type: Date,
    default: Date.now
  }
});

// Create Model
const User = mongoose.model('User', userSchema);

// CRUD Operations
// Create
const user = await User.create({
  name: 'John',
  email: 'john@example.com',
  password: 'hashedpassword'
});

// Read
const users = await User.find();                    // All users
const user = await User.findById(id);               // By ID
const user = await User.findOne({ email });         // By condition
const users = await User.find({ role: 'admin' });   // With filter

// Update
const user = await User.findByIdAndUpdate(
  id,
  { name: 'New Name' },
  { new: true, runValidators: true }  // Return updated doc
);

// Delete
await User.findByIdAndDelete(id);
```

### PostgreSQL with Prisma
```bash
npm install prisma @prisma/client
npx prisma init
```

```javascript
// schema.prisma
datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

generator client {
  provider = "prisma-client-js"
}

model User {
  id        Int      @id @default(autoincrement())
  email     String   @unique
  name      String?
  posts     Post[]
  createdAt DateTime @default(now())
}

model Post {
  id       Int    @id @default(autoincrement())
  title    String
  author   User   @relation(fields: [authorId], references: [id])
  authorId Int
}
```

```javascript
// Usage
const { PrismaClient } = require('@prisma/client');
const prisma = new PrismaClient();

// Create
const user = await prisma.user.create({
  data: { email: 'john@example.com', name: 'John' }
});

// Read
const users = await prisma.user.findMany({
  include: { posts: true }  // Include relations
});

// Update
const user = await prisma.user.update({
  where: { id: 1 },
  data: { name: 'New Name' }
});

// Delete
await prisma.user.delete({ where: { id: 1 } });
```

---

## 16. Authentication & Security

### Password Hashing with bcrypt
```bash
npm install bcrypt
```

```javascript
const bcrypt = require('bcrypt');

// Hash password (during registration)
const salt = await bcrypt.genSalt(10);
const hashedPassword = await bcrypt.hash('password123', salt);
// OR
const hashedPassword = await bcrypt.hash('password123', 10);

// Compare password (during login)
const isMatch = await bcrypt.compare('password123', hashedPassword);
```

### JWT Authentication
```bash
npm install jsonwebtoken
```

```javascript
const jwt = require('jsonwebtoken');

// Generate token (during login)
const token = jwt.sign(
  { userId: user._id, email: user.email },  // Payload
  process.env.JWT_SECRET,                    // Secret key
  { expiresIn: '7d' }                        // Options
);

// Verify token (middleware)
const decoded = jwt.verify(token, process.env.JWT_SECRET);
// decoded = { userId: '...', email: '...', iat: ..., exp: ... }
```

### Complete Auth Example
```javascript
// Register
app.post('/register', async (req, res) => {
  const { email, password } = req.body;
  
  // Check if user exists
  const existingUser = await User.findOne({ email });
  if (existingUser) {
    return res.status(400).json({ error: 'Email already registered' });
  }
  
  // Hash password
  const hashedPassword = await bcrypt.hash(password, 10);
  
  // Create user
  const user = await User.create({
    email,
    password: hashedPassword
  });
  
  // Generate token
  const token = jwt.sign({ userId: user._id }, process.env.JWT_SECRET);
  
  res.status(201).json({ token });
});

// Login
app.post('/login', async (req, res) => {
  const { email, password } = req.body;
  
  // Find user
  const user = await User.findOne({ email }).select('+password');
  if (!user) {
    return res.status(401).json({ error: 'Invalid credentials' });
  }
  
  // Check password
  const isMatch = await bcrypt.compare(password, user.password);
  if (!isMatch) {
    return res.status(401).json({ error: 'Invalid credentials' });
  }
  
  // Generate token
  const token = jwt.sign({ userId: user._id }, process.env.JWT_SECRET);
  
  res.json({ token });
});
```

### Security Best Practices
```javascript
const helmet = require('helmet');     // Security headers
const cors = require('cors');         // Cross-origin resource sharing
const rateLimit = require('express-rate-limit');
const mongoSanitize = require('express-mongo-sanitize');
const xss = require('xss-clean');

// Security headers
app.use(helmet());

// CORS
app.use(cors({
  origin: 'https://yourfrontend.com',
  credentials: true
}));

// Rate limiting
const limiter = rateLimit({
  windowMs: 15 * 60 * 1000,  // 15 minutes
  max: 100                    // Limit each IP to 100 requests
});
app.use('/api', limiter);

// Data sanitization against NoSQL injection
app.use(mongoSanitize());

// Data sanitization against XSS
app.use(xss());

// Prevent parameter pollution
const hpp = require('hpp');
app.use(hpp());
```

---

## 17. Environment Variables

Never hardcode secrets! Use environment variables.

### Using dotenv
```bash
npm install dotenv
```

```javascript
// .env file (add to .gitignore!)
PORT=3000
NODE_ENV=development
DATABASE_URL=mongodb://localhost:27017/myapp
JWT_SECRET=your-super-secret-key
API_KEY=abc123

// Load at the TOP of your entry file
require('dotenv').config();

// Access variables
const port = process.env.PORT || 3000;
const dbUrl = process.env.DATABASE_URL;
```

### Environment-Specific Config
```javascript
// config/config.js
module.exports = {
  development: {
    db: 'mongodb://localhost:27017/dev-db',
    logLevel: 'debug'
  },
  production: {
    db: process.env.DATABASE_URL,
    logLevel: 'error'
  },
  test: {
    db: 'mongodb://localhost:27017/test-db',
    logLevel: 'silent'
  }
};

// Usage
const config = require('./config')[process.env.NODE_ENV || 'development'];
```

### .gitignore
```
# Always ignore these!
node_modules/
.env
.env.local
.env.*.local
*.log
```

---

## 18. Testing

### Jest (Most Popular)
```bash
npm install jest --save-dev
```

```json
// package.json
{
  "scripts": {
    "test": "jest",
    "test:watch": "jest --watch",
    "test:coverage": "jest --coverage"
  }
}
```

### Unit Testing
```javascript
// math.js
const add = (a, b) => a + b;
const multiply = (a, b) => a * b;
module.exports = { add, multiply };

// math.test.js
const { add, multiply } = require('./math');

describe('Math functions', () => {
  test('adds 1 + 2 to equal 3', () => {
    expect(add(1, 2)).toBe(3);
  });

  test('multiplies 3 * 4 to equal 12', () => {
    expect(multiply(3, 4)).toBe(12);
  });
});

// Common matchers
expect(value).toBe(exact);           // Exact equality
expect(value).toEqual(object);       // Deep equality
expect(value).toBeTruthy();          // Truthy value
expect(value).toBeFalsy();           // Falsy value
expect(value).toContain(item);       // Array contains
expect(value).toThrow();             // Function throws
expect(value).toBeNull();            // Is null
expect(value).toBeDefined();         // Is defined
```

### API Testing with Supertest
```bash
npm install supertest --save-dev
```

```javascript
const request = require('supertest');
const app = require('../app');

describe('User API', () => {
  describe('GET /api/users', () => {
    it('should return all users', async () => {
      const res = await request(app)
        .get('/api/users')
        .expect(200);
      
      expect(res.body).toBeInstanceOf(Array);
    });
  });

  describe('POST /api/users', () => {
    it('should create a new user', async () => {
      const res = await request(app)
        .post('/api/users')
        .send({ name: 'John', email: 'john@example.com' })
        .expect(201);
      
      expect(res.body).toHaveProperty('id');
      expect(res.body.name).toBe('John');
    });

    it('should return 400 if name is missing', async () => {
      const res = await request(app)
        .post('/api/users')
        .send({ email: 'john@example.com' })
        .expect(400);
      
      expect(res.body).toHaveProperty('error');
    });
  });
});
```

### Mocking
```javascript
// Mock modules
jest.mock('fs');

// Mock functions
const mockFn = jest.fn();
mockFn.mockReturnValue(42);
mockFn.mockResolvedValue(42);  // For async

// Spying
const spy = jest.spyOn(object, 'method');
```

---

## 19. Streams & Buffers

### Buffers
Buffers handle binary data (files, network data) before JavaScript got Typed Arrays.

```javascript
// Create buffers
const buf1 = Buffer.from('Hello');
const buf2 = Buffer.alloc(10);        // 10 bytes, filled with 0
const buf3 = Buffer.allocUnsafe(10);  // 10 bytes, not cleared (faster)

// Operations
buf1.toString();        // 'Hello'
buf1.length;            // 5 (bytes)
buf1[0];               // 72 (ASCII code for 'H')
Buffer.concat([buf1, buf2]);  // Combine buffers
```

### Streams
Streams process data in chunks, not all at once—essential for large files!

#### Four Types of Streams:
1. **Readable** - Data source (reading from)
2. **Writable** - Data destination (writing to)
3. **Duplex** - Both readable and writable
4. **Transform** - Modify data as it passes through

```javascript
const fs = require('fs');

// WITHOUT streams (bad for large files)
const data = fs.readFileSync('large-file.txt');
fs.writeFileSync('copy.txt', data);

// WITH streams (memory efficient)
const readStream = fs.createReadStream('large-file.txt');
const writeStream = fs.createWriteStream('copy.txt');

readStream.pipe(writeStream);

// Stream events
readStream.on('data', (chunk) => {
  console.log(`Received ${chunk.length} bytes`);
});

readStream.on('end', () => {
  console.log('Finished reading');
});

readStream.on('error', (err) => {
  console.error('Error:', err);
});
```

### Practical Example: File Upload
```javascript
const http = require('http');
const fs = require('fs');

const server = http.createServer((req, res) => {
  if (req.method === 'POST' && req.url === '/upload') {
    const writeStream = fs.createWriteStream('uploaded-file.txt');
    
    req.pipe(writeStream);
    
    req.on('end', () => {
      res.end('Upload complete!');
    });
  }
});
```

### Transform Streams
```javascript
const { Transform } = require('stream');

// Uppercase transform
const upperCaseTransform = new Transform({
  transform(chunk, encoding, callback) {
    this.push(chunk.toString().toUpperCase());
    callback();
  }
});

// Usage
fs.createReadStream('input.txt')
  .pipe(upperCaseTransform)
  .pipe(fs.createWriteStream('output.txt'));
```

---

## 20. Process & Child Processes

### The Process Object
```javascript
// Standard input/output
process.stdin.on('data', (data) => {
  console.log(`You typed: ${data}`);
});

process.stdout.write('Hello\n');  // Same as console.log

// Exit events
process.on('exit', (code) => {
  console.log(`Exiting with code: ${code}`);
});

// Handle signals
process.on('SIGINT', () => {
  console.log('Received SIGINT (Ctrl+C)');
  process.exit(0);
});
```

### Child Processes
Run other programs from Node.js.

```javascript
const { exec, spawn, fork } = require('child_process');

// exec - run command and buffer output
exec('ls -la', (error, stdout, stderr) => {
  if (error) {
    console.error(`Error: ${error.message}`);
    return;
  }
  console.log(stdout);
});

// spawn - for long-running processes with streaming
const child = spawn('ls', ['-la']);

child.stdout.on('data', (data) => {
  console.log(`stdout: ${data}`);
});

child.stderr.on('data', (data) => {
  console.error(`stderr: ${data}`);
});

child.on('close', (code) => {
  console.log(`Process exited with code ${code}`);
});

// fork - for running Node.js scripts
const forked = fork('child-script.js');

// Send message to child
forked.send({ hello: 'world' });

// Receive message from child
forked.on('message', (msg) => {
  console.log('Message from child:', msg);
});
```

---

## 21. Clustering & Performance

### Cluster Module
Node.js is single-threaded, but you can create multiple processes to use all CPU cores.

```javascript
const cluster = require('cluster');
const http = require('http');
const numCPUs = require('os').cpus().length;

if (cluster.isPrimary) {
  console.log(`Primary ${process.pid} is running`);
  
  // Fork workers
  for (let i = 0; i < numCPUs; i++) {
    cluster.fork();
  }
  
  cluster.on('exit', (worker, code, signal) => {
    console.log(`Worker ${worker.process.pid} died`);
    cluster.fork();  // Replace dead worker
  });
} else {
  // Workers share the TCP connection
  http.createServer((req, res) => {
    res.writeHead(200);
    res.end(`Hello from worker ${process.pid}\n`);
  }).listen(8000);
  
  console.log(`Worker ${process.pid} started`);
}
```

### Worker Threads
For CPU-intensive tasks (doesn't block the event loop).

```javascript
const { Worker, isMainThread, parentPort, workerData } = require('worker_threads');

if (isMainThread) {
  // Main thread
  const worker = new Worker(__filename, {
    workerData: { start: 1, end: 1000000 }
  });
  
  worker.on('message', (result) => {
    console.log('Sum:', result);
  });
  
  worker.on('error', (error) => {
    console.error(error);
  });
} else {
  // Worker thread
  let sum = 0;
  for (let i = workerData.start; i <= workerData.end; i++) {
    sum += i;
  }
  parentPort.postMessage(sum);
}
```

### PM2 - Production Process Manager
```bash
npm install pm2 -g

# Start application
pm2 start app.js

# Cluster mode (use all CPUs)
pm2 start app.js -i max

# Monitoring
pm2 monit

# List processes
pm2 list

# Stop/Restart
pm2 stop app
pm2 restart app

# Logs
pm2 logs
```

---

## 22. Common Interview Questions

### 1. What is Node.js?
> Node.js is a JavaScript runtime built on Chrome's V8 engine that allows you to run JavaScript on the server-side. It's event-driven, non-blocking, and single-threaded.

### 2. What is the Event Loop?
> The event loop is what allows Node.js to perform non-blocking I/O operations despite being single-threaded. It offloads operations to the system kernel when possible and uses callbacks to handle results.

### 3. Difference between `process.nextTick()` and `setImmediate()`?
> `process.nextTick()` executes callbacks after the current operation completes, before the event loop continues. `setImmediate()` executes in the check phase of the next event loop iteration.

### 4. What is the difference between `require()` and `import`?
> `require()` is CommonJS (synchronous, older), while `import` is ES Modules (asynchronous, modern). ES Modules support top-level await and static analysis.

### 5. What are Streams in Node.js?
> Streams are objects that let you read or write data piece by piece instead of loading entire files into memory. Types: Readable, Writable, Duplex, Transform.

### 6. What is middleware in Express?
> Middleware are functions that have access to the request and response objects and the next function. They can execute code, modify req/res, end the cycle, or call next().

### 7. How do you handle errors in async code?
> Use try/catch with async/await, or .catch() with Promises. For Express, pass errors to next(error) and use a global error handler.

### 8. What is the purpose of `package-lock.json`?
> It locks the exact versions of all dependencies (and their dependencies) to ensure consistent installs across different machines.

### 9. Explain the difference between PUT and PATCH.
> PUT replaces the entire resource, while PATCH only updates the fields provided.

### 10. How do you secure a Node.js application?
> - Use helmet for security headers
> - Implement rate limiting
> - Validate and sanitize input
> - Use parameterized queries (prevent SQL injection)
> - Hash passwords with bcrypt
> - Use HTTPS
> - Keep dependencies updated

### 11. What is clustering in Node.js?
> Clustering allows you to create multiple Node.js processes that share the same port, utilizing all CPU cores for better performance.

### 12. What are Worker Threads?
> Worker threads allow you to run CPU-intensive JavaScript operations in parallel without blocking the main event loop.

### 13. Difference between `dependencies` and `devDependencies`?
> `dependencies` are required for production, `devDependencies` are only for development (testing, building, etc.).

### 14. What is CORS?
> Cross-Origin Resource Sharing - a security feature that restricts web pages from making requests to a different domain than the one serving the page.

### 15. How does garbage collection work in Node.js?
> V8's garbage collector automatically frees memory that's no longer being used. It uses generational garbage collection with "young" and "old" generations.

---

## Quick Reference Cheat Sheet

### Starting a Project
```bash
mkdir my-project && cd my-project
npm init -y
npm install express dotenv mongoose
npm install nodemon jest --save-dev
```

### Project Structure
```
my-project/
├── src/
│   ├── controllers/
│   ├── models/
│   ├── routes/
│   ├── middleware/
│   ├── utils/
│   └── app.js
├── tests/
├── .env
├── .gitignore
├── package.json
└── server.js
```

### Express Starter Template
```javascript
require('dotenv').config();
const express = require('express');
const helmet = require('helmet');
const cors = require('cors');

const app = express();

// Middleware
app.use(helmet());
app.use(cors());
app.use(express.json());

// Routes
app.use('/api/users', require('./routes/users'));

// Error handler
app.use((err, req, res, next) => {
  console.error(err.stack);
  res.status(500).json({ error: 'Something went wrong!' });
});

const PORT = process.env.PORT || 3000;
app.listen(PORT, () => console.log(`Server running on port ${PORT}`));
```

---

## Essential npm Packages to Know

| Package | Purpose |
|---------|---------|
| `express` | Web framework |
| `mongoose` | MongoDB ODM |
| `prisma` | Modern database toolkit |
| `bcrypt` | Password hashing |
| `jsonwebtoken` | JWT authentication |
| `dotenv` | Environment variables |
| `cors` | Cross-origin requests |
| `helmet` | Security headers |
| `morgan` | HTTP request logger |
| `joi` / `zod` | Validation |
| `nodemon` | Auto-restart during development |
| `jest` | Testing framework |
| `supertest` | HTTP testing |
| `axios` | HTTP client |
| `socket.io` | Real-time communication |
| `pm2` | Production process manager |

---

## Next Steps

1. **Build Projects** - The best way to learn!
   - Todo API
   - Authentication system
   - Blog with comments
   - Real-time chat app

2. **Learn TypeScript** - Adds type safety to Node.js

3. **Explore Frameworks**
   - NestJS - Enterprise-grade framework
   - Fastify - High-performance alternative to Express

4. **Database Deep Dive**
   - MongoDB aggregation pipeline
   - PostgreSQL with raw SQL
   - Redis for caching

5. **DevOps Basics**
   - Docker containerization
   - CI/CD pipelines
   - Cloud deployment (AWS, Vercel, Railway)

---

> **Congratulations!** 🎉 You now have the knowledge to build production-ready Node.js applications and ace your interviews. Remember: **practice is key**. Build projects, read other people's code, and keep learning!
