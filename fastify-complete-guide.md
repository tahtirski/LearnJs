# Fastify Complete Guide - From Zero to Interview Ready

## Table of Contents
1. [What is Fastify?](#what-is-fastify)
2. [Installation & Setup](#installation--setup)
3. [Routing Fundamentals](#routing-fundamentals)
4. [Request & Response](#request--response)
5. [Validation with JSON Schema](#validation-with-json-schema)
6. [Hooks (Lifecycle)](#hooks-lifecycle)
7. [Plugins Architecture](#plugins-architecture)
8. [Decorators](#decorators)
9. [Error Handling](#error-handling)
10. [Authentication & Authorization](#authentication--authorization)
11. [Database Integration](#database-integration)
12. [Testing](#testing)
13. [TypeScript with Fastify](#typescript-with-fastify)
14. [Performance Tips](#performance-tips)
15. [Interview Questions](#interview-questions)

---

## What is Fastify?

Fastify is a **high-performance, low-overhead web framework** for Node.js. It's one of the fastest web frameworks available, capable of handling up to **30,000 requests per second**.

### Why Choose Fastify Over Express?

| Feature | Fastify | Express |
|---------|---------|---------|
| Performance | ~30k req/sec | ~10k req/sec |
| Built-in Validation | ✅ JSON Schema | ❌ Need middleware |
| TypeScript Support | ✅ First-class | ⚠️ Partial |
| Async/Await | ✅ Native | ⚠️ Added later |
| Plugin System | ✅ Encapsulated | ❌ Global middleware |
| Logging | ✅ Pino (built-in) | ❌ Need middleware |

### Core Philosophy
- **Schema-based**: Uses JSON Schema for validation and serialization
- **Plugin-based**: Everything is a plugin (encapsulation by design)
- **Developer-friendly**: Great TypeScript support and intuitive API

---

## Installation & Setup

### Basic Installation

```bash
# Create project
mkdir my-fastify-app && cd my-fastify-app
npm init -y

# Install Fastify
npm install fastify

# For TypeScript
npm install typescript @types/node ts-node --save-dev
```

### Hello World Server

```javascript
// app.js
const fastify = require('fastify')({ logger: true });

// Declare a route
fastify.get('/', async (request, reply) => {
  return { hello: 'world' };
});

// Run the server
const start = async () => {
  try {
    await fastify.listen({ port: 3000, host: '0.0.0.0' });
  } catch (err) {
    fastify.log.error(err);
    process.exit(1);
  }
};

start();
```

### ES Modules Version

```javascript
// app.mjs
import Fastify from 'fastify';

const fastify = Fastify({ logger: true });

fastify.get('/', async () => {
  return { message: 'Hello Fastify!' };
});

await fastify.listen({ port: 3000 });
```

### Fastify Instance Options

```javascript
const fastify = require('fastify')({
  logger: true,                    // Enable Pino logger
  ignoreTrailingSlash: true,       // /user and /user/ are same
  caseSensitive: false,            // /User and /user are same
  maxParamLength: 100,             // Max URL param length
  bodyLimit: 1048576,              // 1MB body limit
  trustProxy: true                 // Trust X-Forwarded-* headers
});
```

---

## Routing Fundamentals

### Basic Routes

```javascript
// GET request
fastify.get('/users', async (request, reply) => {
  return { users: [] };
});

// POST request
fastify.post('/users', async (request, reply) => {
  const { name, email } = request.body;
  return { id: 1, name, email };
});

// PUT request
fastify.put('/users/:id', async (request, reply) => {
  const { id } = request.params;
  return { updated: id };
});

// DELETE request
fastify.delete('/users/:id', async (request, reply) => {
  return { deleted: true };
});

// PATCH request
fastify.patch('/users/:id', async (request, reply) => {
  return { patched: true };
});
```

### Route Parameters

```javascript
// URL Parameters
fastify.get('/users/:userId/posts/:postId', async (request, reply) => {
  const { userId, postId } = request.params;
  return { userId, postId };
});

// Wildcard routes
fastify.get('/files/*', async (request, reply) => {
  const filePath = request.params['*']; // everything after /files/
  return { path: filePath };
});

// Regex constraints
fastify.get('/users/:id(^\\d+$)', async (request, reply) => {
  // Only matches numeric IDs
  return { id: request.params.id };
});
```

### Route Shorthand vs Full Declaration

```javascript
// Shorthand (common use)
fastify.get('/api/users', handler);

// Full declaration (more control)
fastify.route({
  method: 'GET',
  url: '/api/users',
  schema: {
    querystring: {
      type: 'object',
      properties: {
        page: { type: 'integer' }
      }
    },
    response: {
      200: {
        type: 'array',
        items: {
          type: 'object',
          properties: {
            id: { type: 'integer' },
            name: { type: 'string' }
          }
        }
      }
    }
  },
  preHandler: [authenticate],
  handler: async (request, reply) => {
    return [{ id: 1, name: 'John' }];
  }
});
```

### Route Prefixing

```javascript
// Using register with prefix
fastify.register(async function (fastify, opts) {
  fastify.get('/list', async () => {
    return { users: [] };
  });
  
  fastify.get('/:id', async (request) => {
    return { id: request.params.id };
  });
}, { prefix: '/api/v1/users' });

// Results in:
// GET /api/v1/users/list
// GET /api/v1/users/:id
```

---

## Request & Response

### Request Object

```javascript
fastify.post('/api/data', async (request, reply) => {
  // Body (parsed automatically)
  const body = request.body;
  
  // Query parameters: /api/data?page=1&limit=10
  const { page, limit } = request.query;
  
  // URL parameters: /api/data/:id
  const { id } = request.params;
  
  // Headers
  const authHeader = request.headers['authorization'];
  const contentType = request.headers['content-type'];
  
  // Raw request object (Node.js http.IncomingMessage)
  const rawRequest = request.raw;
  
  // IP address
  const ip = request.ip;
  const ips = request.ips; // Array if behind proxies
  
  // Request ID (auto-generated)
  const requestId = request.id;
  
  // HTTP method and URL
  const method = request.method;
  const url = request.url;
  
  return { received: true };
});
```

### Response Object

```javascript
fastify.get('/api/response-examples', async (request, reply) => {
  // Method 1: Return value (auto-serialized to JSON)
  return { status: 'ok' };
});

fastify.get('/api/response-manual', async (request, reply) => {
  // Method 2: Using reply methods
  
  // Set status code
  reply.code(201);
  
  // Set headers
  reply.header('X-Custom-Header', 'value');
  reply.headers({
    'X-Header-1': 'value1',
    'X-Header-2': 'value2'
  });
  
  // Set content type
  reply.type('application/json');
  
  // Send response
  return reply.send({ created: true });
});

// Redirect
fastify.get('/old-route', async (request, reply) => {
  return reply.redirect('/new-route');
  // Or with status: reply.redirect(301, '/new-route');
});

// Send HTML
fastify.get('/html', async (request, reply) => {
  reply.type('text/html');
  return '<h1>Hello World</h1>';
});

// Send file/stream
fastify.get('/file', async (request, reply) => {
  const fs = require('fs');
  const stream = fs.createReadStream('./file.pdf');
  reply.type('application/pdf');
  return reply.send(stream);
});

// 204 No Content
fastify.delete('/users/:id', async (request, reply) => {
  reply.code(204);
  return reply.send();
});
```

### Content Type Parsing

```javascript
// Fastify auto-parses JSON and text
// For other content types, add custom parser

// Parse URL-encoded forms
fastify.addContentTypeParser(
  'application/x-www-form-urlencoded',
  { parseAs: 'string' },
  function (req, body, done) {
    const parsed = new URLSearchParams(body);
    done(null, Object.fromEntries(parsed));
  }
);

// Parse all content types
fastify.addContentTypeParser('*', function (request, payload, done) {
  let data = '';
  payload.on('data', chunk => { data += chunk });
  payload.on('end', () => {
    done(null, data);
  });
});
```

---

## Validation with JSON Schema

Fastify uses **JSON Schema** for validation. This provides automatic validation AND improves serialization performance.

### Request Validation

```javascript
const userSchema = {
  body: {
    type: 'object',
    required: ['name', 'email'],
    properties: {
      name: { 
        type: 'string', 
        minLength: 2, 
        maxLength: 50 
      },
      email: { 
        type: 'string', 
        format: 'email' 
      },
      age: { 
        type: 'integer', 
        minimum: 0, 
        maximum: 150 
      },
      role: {
        type: 'string',
        enum: ['user', 'admin', 'moderator']
      }
    },
    additionalProperties: false // Reject unknown properties
  },
  querystring: {
    type: 'object',
    properties: {
      includeDeleted: { type: 'boolean', default: false }
    }
  },
  params: {
    type: 'object',
    properties: {
      id: { type: 'string', pattern: '^[0-9a-fA-F]{24}$' } // MongoDB ObjectId
    }
  },
  headers: {
    type: 'object',
    required: ['authorization'],
    properties: {
      authorization: { type: 'string' }
    }
  }
};

fastify.post('/users/:id', { schema: userSchema }, async (request, reply) => {
  // request.body is validated and typed
  return { success: true };
});
```

### Response Serialization

```javascript
// Response schema improves performance by 2-3x
const getUserSchema = {
  response: {
    200: {
      type: 'object',
      properties: {
        id: { type: 'string' },
        name: { type: 'string' },
        email: { type: 'string' },
        createdAt: { type: 'string', format: 'date-time' }
      }
    },
    404: {
      type: 'object',
      properties: {
        error: { type: 'string' },
        message: { type: 'string' }
      }
    }
  }
};

fastify.get('/users/:id', { schema: getUserSchema }, async (request, reply) => {
  const user = await findUser(request.params.id);
  if (!user) {
    reply.code(404);
    return { error: 'Not Found', message: 'User not found' };
  }
  return user; // Only properties in schema are sent (strips sensitive data!)
});
```

### Shared Schemas

```javascript
// Define reusable schemas
fastify.addSchema({
  $id: 'user',
  type: 'object',
  properties: {
    id: { type: 'string' },
    name: { type: 'string' },
    email: { type: 'string', format: 'email' }
  }
});

fastify.addSchema({
  $id: 'error',
  type: 'object',
  properties: {
    statusCode: { type: 'integer' },
    error: { type: 'string' },
    message: { type: 'string' }
  }
});

// Reference shared schemas
fastify.get('/users/:id', {
  schema: {
    response: {
      200: { $ref: 'user#' },
      404: { $ref: 'error#' }
    }
  }
}, handler);

// Array of users
fastify.get('/users', {
  schema: {
    response: {
      200: {
        type: 'array',
        items: { $ref: 'user#' }
      }
    }
  }
}, handler);
```

### Custom Validation Errors

```javascript
// Customize error format
fastify.setErrorHandler((error, request, reply) => {
  if (error.validation) {
    reply.status(400).send({
      statusCode: 400,
      error: 'Validation Error',
      message: error.message,
      details: error.validation
    });
    return;
  }
  reply.send(error);
});

// Or use schemaErrorFormatter
const fastify = require('fastify')({
  schemaErrorFormatter: (errors, dataVar) => {
    const message = errors.map(e => `${e.instancePath} ${e.message}`).join(', ');
    return new Error(message);
  }
});
```

---

## Hooks (Lifecycle)

Hooks allow you to intercept requests at various stages. Think of them as middleware on steroids.

### Request Lifecycle Hooks

```javascript
// 1. onRequest - First hook, before parsing
fastify.addHook('onRequest', async (request, reply) => {
  request.startTime = Date.now();
  // Good for: logging, early rejection
});

// 2. preParsing - Before body parsing
fastify.addHook('preParsing', async (request, reply, payload) => {
  // Can modify the payload stream
  return payload; // Must return payload
});

// 3. preValidation - After parsing, before validation
fastify.addHook('preValidation', async (request, reply) => {
  // Modify request.body before validation
  if (request.body) {
    request.body.timestamp = new Date().toISOString();
  }
});

// 4. preHandler - After validation, before handler
fastify.addHook('preHandler', async (request, reply) => {
  // Good for: authentication, authorization
  if (!request.headers.authorization) {
    reply.code(401);
    throw new Error('Unauthorized');
  }
});

// 5. preSerialization - Before response serialization
fastify.addHook('preSerialization', async (request, reply, payload) => {
  // Modify response before sending
  return { ...payload, serverTime: Date.now() };
});

// 6. onSend - After serialization, before sending
fastify.addHook('onSend', async (request, reply, payload) => {
  // Last chance to modify response
  // payload is already string/Buffer
  return payload;
});

// 7. onResponse - After response sent (cleanup)
fastify.addHook('onResponse', async (request, reply) => {
  const duration = Date.now() - request.startTime;
  request.log.info({ duration }, 'Request completed');
});

// 8. onError - When error occurs
fastify.addHook('onError', async (request, reply, error) => {
  // Log errors, send to monitoring
  request.log.error(error);
});

// 9. onTimeout - Request timeout
fastify.addHook('onTimeout', async (request, reply) => {
  request.log.warn('Request timed out');
});
```

### Route-Level Hooks

```javascript
// Hooks for specific routes only
fastify.route({
  method: 'POST',
  url: '/admin/users',
  preHandler: [
    async (request, reply) => {
      // Check admin role
      if (request.user.role !== 'admin') {
        reply.code(403);
        throw new Error('Forbidden');
      }
    }
  ],
  handler: async (request, reply) => {
    return { created: true };
  }
});

// Multiple preHandlers
const authenticate = async (request, reply) => {
  // Verify JWT
};

const authorize = async (request, reply) => {
  // Check permissions
};

const rateLimiter = async (request, reply) => {
  // Rate limiting logic
};

fastify.post('/api/sensitive', {
  preHandler: [authenticate, authorize, rateLimiter]
}, handler);
```

### Application Lifecycle Hooks

```javascript
// Called when server is ready
fastify.addHook('onReady', async function () {
  console.log('Server is ready!');
  // Initialize connections, warm up caches
});

// Called when server is closing
fastify.addHook('onClose', async function (instance) {
  // Cleanup: close database connections
  await instance.db.close();
});

// Called when a new route is registered
fastify.addHook('onRoute', (routeOptions) => {
  console.log('New route:', routeOptions.method, routeOptions.url);
});

// Called when a plugin is registered
fastify.addHook('onRegister', (instance, opts) => {
  console.log('Plugin registered with prefix:', opts.prefix);
});
```

---

## Plugins Architecture

Plugins are Fastify's core architectural pattern. **Everything is a plugin** - routes, utilities, database connections, etc.

### Creating a Plugin

```javascript
// plugins/database.js
async function databasePlugin(fastify, options) {
  const connection = await createDbConnection(options.connectionString);
  
  // Decorate fastify instance
  fastify.decorate('db', connection);
  
  // Cleanup on close
  fastify.addHook('onClose', async () => {
    await connection.close();
  });
}

// Export with fastify-plugin to share across scopes
const fp = require('fastify-plugin');
module.exports = fp(databasePlugin, {
  name: 'database-plugin'
});
```

### Registering Plugins

```javascript
// app.js
const fastify = require('fastify')();

// Register with options
fastify.register(require('./plugins/database'), {
  connectionString: 'mongodb://localhost:27017/mydb'
});

// Register routes plugin with prefix
fastify.register(require('./routes/users'), { prefix: '/api/users' });
fastify.register(require('./routes/posts'), { prefix: '/api/posts' });

// Register multiple plugins
fastify.register(require('@fastify/cors'));
fastify.register(require('@fastify/helmet'));
fastify.register(require('@fastify/rate-limit'), {
  max: 100,
  timeWindow: '1 minute'
});
```

### Plugin Encapsulation

```javascript
// Without fastify-plugin: encapsulated (isolated scope)
async function encapsulatedPlugin(fastify, opts) {
  fastify.decorate('secret', '12345');
  // 'secret' is only available inside this plugin
}

fastify.register(encapsulatedPlugin);
fastify.get('/', async function(request, reply) {
  console.log(this.secret); // undefined - not accessible!
});

// With fastify-plugin: shared scope
const fp = require('fastify-plugin');

async function sharedPlugin(fastify, opts) {
  fastify.decorate('shared', 'available everywhere');
}

module.exports = fp(sharedPlugin);

fastify.register(require('./shared-plugin'));
fastify.get('/', async function(request, reply) {
  console.log(this.shared); // 'available everywhere'
});
```

### Routes as Plugins

```javascript
// routes/users.js
async function userRoutes(fastify, options) {
  // All routes here are prefixed with options.prefix
  
  fastify.get('/', async (request, reply) => {
    const users = await fastify.db.users.find();
    return users;
  });
  
  fastify.get('/:id', async (request, reply) => {
    const user = await fastify.db.users.findById(request.params.id);
    return user;
  });
  
  fastify.post('/', {
    schema: {
      body: {
        type: 'object',
        required: ['name', 'email'],
        properties: {
          name: { type: 'string' },
          email: { type: 'string', format: 'email' }
        }
      }
    }
  }, async (request, reply) => {
    const user = await fastify.db.users.create(request.body);
    reply.code(201);
    return user;
  });
}

module.exports = userRoutes;
```

### Popular Official Plugins

```javascript
// CORS support
fastify.register(require('@fastify/cors'), {
  origin: ['https://example.com'],
  methods: ['GET', 'POST', 'PUT', 'DELETE']
});

// JWT authentication
fastify.register(require('@fastify/jwt'), {
  secret: 'your-secret-key'
});

// Cookie support
fastify.register(require('@fastify/cookie'), {
  secret: 'cookie-secret',
  parseOptions: {}
});

// Rate limiting
fastify.register(require('@fastify/rate-limit'), {
  max: 100,
  timeWindow: '1 minute'
});

// Swagger documentation
fastify.register(require('@fastify/swagger'), {
  swagger: {
    info: { title: 'My API', version: '1.0.0' }
  }
});
fastify.register(require('@fastify/swagger-ui'), {
  routePrefix: '/docs'
});

// Static file serving
fastify.register(require('@fastify/static'), {
  root: path.join(__dirname, 'public'),
  prefix: '/public/'
});

// Multipart/form-data
fastify.register(require('@fastify/multipart'));

// WebSocket support
fastify.register(require('@fastify/websocket'));

// Helmet (security headers)
fastify.register(require('@fastify/helmet'));
```

---

## Decorators

Decorators extend Fastify instance, request, or reply objects with custom properties/methods.

### Decorate Fastify Instance

```javascript
// Add utility function
fastify.decorate('utility', function(a, b) {
  return a + b;
});

// Add configuration
fastify.decorate('config', {
  apiKey: process.env.API_KEY,
  dbUrl: process.env.DATABASE_URL
});

// Usage in routes
fastify.get('/', async function(request, reply) {
  const result = this.utility(1, 2);
  const apiKey = this.config.apiKey;
  return { result, apiKey };
});
```

### Decorate Request

```javascript
// Add custom property to every request
fastify.decorateRequest('user', null);

// Set value in hook
fastify.addHook('preHandler', async (request, reply) => {
  const token = request.headers.authorization?.split(' ')[1];
  if (token) {
    request.user = await verifyToken(token);
  }
});

// Use in handler
fastify.get('/profile', async (request, reply) => {
  if (!request.user) {
    reply.code(401);
    return { error: 'Unauthorized' };
  }
  return { user: request.user };
});
```

### Decorate Reply

```javascript
// Add custom method to reply
fastify.decorateReply('success', function(data) {
  return this.send({
    success: true,
    data,
    timestamp: new Date().toISOString()
  });
});

fastify.decorateReply('error', function(message, statusCode = 400) {
  this.code(statusCode);
  return this.send({
    success: false,
    error: message,
    timestamp: new Date().toISOString()
  });
});

// Usage
fastify.get('/users', async (request, reply) => {
  const users = await getUsers();
  return reply.success(users);
});

fastify.get('/users/:id', async (request, reply) => {
  const user = await getUser(request.params.id);
  if (!user) {
    return reply.error('User not found', 404);
  }
  return reply.success(user);
});
```

### Checking Decorators

```javascript
// Check if decorator exists
if (fastify.hasDecorator('db')) {
  // Safe to use fastify.db
}

if (fastify.hasRequestDecorator('user')) {
  // request.user exists
}

if (fastify.hasReplyDecorator('success')) {
  // reply.success() exists
}
```

---

## Error Handling

### Basic Error Handling

```javascript
// Throwing errors in handlers
fastify.get('/users/:id', async (request, reply) => {
  const user = await findUser(request.params.id);
  
  if (!user) {
    // Option 1: Throw standard error
    throw new Error('User not found');
    
    // Option 2: Use reply
    reply.code(404);
    return { error: 'User not found' };
  }
  
  return user;
});
```

### Custom Error Handler

```javascript
fastify.setErrorHandler(function (error, request, reply) {
  // Log the error
  this.log.error(error);
  
  // Validation errors
  if (error.validation) {
    return reply.status(400).send({
      statusCode: 400,
      error: 'Bad Request',
      message: 'Validation failed',
      details: error.validation
    });
  }
  
  // Custom application errors
  if (error.statusCode) {
    return reply.status(error.statusCode).send({
      statusCode: error.statusCode,
      error: error.name,
      message: error.message
    });
  }
  
  // Unknown errors - don't expose details in production
  const statusCode = error.statusCode || 500;
  reply.status(statusCode).send({
    statusCode,
    error: 'Internal Server Error',
    message: process.env.NODE_ENV === 'production' 
      ? 'Something went wrong' 
      : error.message
  });
});
```

### Custom Error Classes

```javascript
// errors/AppError.js
class AppError extends Error {
  constructor(message, statusCode = 500) {
    super(message);
    this.statusCode = statusCode;
    this.name = this.constructor.name;
    Error.captureStackTrace(this, this.constructor);
  }
}

class NotFoundError extends AppError {
  constructor(resource = 'Resource') {
    super(`${resource} not found`, 404);
  }
}

class UnauthorizedError extends AppError {
  constructor(message = 'Unauthorized') {
    super(message, 401);
  }
}

class ForbiddenError extends AppError {
  constructor(message = 'Forbidden') {
    super(message, 403);
  }
}

class ValidationError extends AppError {
  constructor(message = 'Validation failed') {
    super(message, 400);
  }
}

// Usage
fastify.get('/users/:id', async (request, reply) => {
  const user = await findUser(request.params.id);
  if (!user) {
    throw new NotFoundError('User');
  }
  return user;
});
```

### 404 Handler

```javascript
fastify.setNotFoundHandler((request, reply) => {
  reply.code(404).send({
    statusCode: 404,
    error: 'Not Found',
    message: `Route ${request.method}:${request.url} not found`
  });
});

// Custom 404 for specific prefix
fastify.register((instance, opts, done) => {
  instance.setNotFoundHandler((request, reply) => {
    reply.code(404).send({
      error: 'API endpoint not found'
    });
  });
  done();
}, { prefix: '/api' });
```

---

## Authentication & Authorization

### JWT Authentication

```javascript
// Install: npm install @fastify/jwt

const fastify = require('fastify')();

// Register JWT plugin
fastify.register(require('@fastify/jwt'), {
  secret: process.env.JWT_SECRET || 'supersecretkey'
});

// Decorator for protected routes
fastify.decorate('authenticate', async function(request, reply) {
  try {
    await request.jwtVerify();
  } catch (err) {
    reply.code(401).send({ error: 'Unauthorized' });
  }
});

// Login route
fastify.post('/login', async (request, reply) => {
  const { email, password } = request.body;
  
  const user = await validateCredentials(email, password);
  if (!user) {
    reply.code(401);
    return { error: 'Invalid credentials' };
  }
  
  // Generate token
  const token = fastify.jwt.sign(
    { id: user.id, email: user.email, role: user.role },
    { expiresIn: '7d' }
  );
  
  return { token };
});

// Protected route
fastify.get('/profile', {
  preHandler: [fastify.authenticate]
}, async (request, reply) => {
  // request.user contains decoded JWT payload
  return { user: request.user };
});
```

### Role-Based Authorization

```javascript
// Create authorization decorator
function authorize(allowedRoles) {
  return async function(request, reply) {
    // First authenticate
    try {
      await request.jwtVerify();
    } catch (err) {
      reply.code(401).send({ error: 'Unauthorized' });
      return;
    }
    
    // Then check role
    if (!allowedRoles.includes(request.user.role)) {
      reply.code(403).send({ error: 'Forbidden' });
      return;
    }
  };
}

// Admin only route
fastify.get('/admin/users', {
  preHandler: authorize(['admin'])
}, async (request, reply) => {
  return { users: await getAllUsers() };
});

// Admin or moderator
fastify.delete('/posts/:id', {
  preHandler: authorize(['admin', 'moderator'])
}, async (request, reply) => {
  await deletePost(request.params.id);
  return { deleted: true };
});
```

### Cookie-Based Sessions

```javascript
const fastify = require('fastify')();

fastify.register(require('@fastify/cookie'));
fastify.register(require('@fastify/session'), {
  secret: 'a-very-long-secret-at-least-32-characters',
  cookie: {
    secure: process.env.NODE_ENV === 'production',
    httpOnly: true,
    maxAge: 86400000 // 1 day
  }
});

fastify.post('/login', async (request, reply) => {
  const user = await authenticate(request.body);
  if (user) {
    request.session.userId = user.id;
    request.session.role = user.role;
    return { success: true };
  }
  reply.code(401);
  return { error: 'Invalid credentials' };
});

fastify.get('/profile', async (request, reply) => {
  if (!request.session.userId) {
    reply.code(401);
    return { error: 'Not logged in' };
  }
  const user = await getUser(request.session.userId);
  return { user };
});

fastify.post('/logout', async (request, reply) => {
  request.session.destroy();
  return { success: true };
});
```

---

## Database Integration

### MongoDB with Mongoose

```javascript
// plugins/mongoose.js
const fp = require('fastify-plugin');
const mongoose = require('mongoose');

async function mongoosePlugin(fastify, options) {
  const uri = options.uri || process.env.MONGODB_URI;
  
  try {
    await mongoose.connect(uri);
    fastify.log.info('MongoDB connected');
    
    fastify.decorate('mongoose', mongoose);
    
    fastify.addHook('onClose', async () => {
      await mongoose.connection.close();
    });
  } catch (err) {
    fastify.log.error(err);
    throw err;
  }
}

module.exports = fp(mongoosePlugin, { name: 'mongoose' });

// Usage in app.js
fastify.register(require('./plugins/mongoose'), {
  uri: 'mongodb://localhost:27017/myapp'
});

// models/User.js
const mongoose = require('mongoose');

const userSchema = new mongoose.Schema({
  name: { type: String, required: true },
  email: { type: String, required: true, unique: true },
  password: { type: String, required: true }
}, { timestamps: true });

module.exports = mongoose.model('User', userSchema);

// routes/users.js
const User = require('../models/User');

async function userRoutes(fastify, options) {
  fastify.get('/', async () => {
    return await User.find().select('-password');
  });
  
  fastify.post('/', async (request, reply) => {
    const user = new User(request.body);
    await user.save();
    reply.code(201);
    return user;
  });
}
```

### PostgreSQL with Prisma

```javascript
// plugins/prisma.js
const fp = require('fastify-plugin');
const { PrismaClient } = require('@prisma/client');

async function prismaPlugin(fastify, options) {
  const prisma = new PrismaClient();
  
  await prisma.$connect();
  fastify.log.info('Prisma connected');
  
  fastify.decorate('prisma', prisma);
  
  fastify.addHook('onClose', async () => {
    await prisma.$disconnect();
  });
}

module.exports = fp(prismaPlugin, { name: 'prisma' });

// Usage
fastify.register(require('./plugins/prisma'));

fastify.get('/users', async function(request, reply) {
  const users = await this.prisma.user.findMany({
    select: { id: true, name: true, email: true }
  });
  return users;
});
```

### Redis Integration

```javascript
// plugins/redis.js
const fp = require('fastify-plugin');
const Redis = require('ioredis');

async function redisPlugin(fastify, options) {
  const redis = new Redis(options.url || process.env.REDIS_URL);
  
  redis.on('connect', () => fastify.log.info('Redis connected'));
  redis.on('error', (err) => fastify.log.error(err));
  
  fastify.decorate('redis', redis);
  fastify.decorate('cache', {
    async get(key) {
      const data = await redis.get(key);
      return data ? JSON.parse(data) : null;
    },
    async set(key, value, ttlSeconds = 3600) {
      await redis.setex(key, ttlSeconds, JSON.stringify(value));
    },
    async del(key) {
      await redis.del(key);
    }
  });
  
  fastify.addHook('onClose', async () => {
    await redis.quit();
  });
}

module.exports = fp(redisPlugin, { name: 'redis' });

// Usage with caching
fastify.get('/users/:id', async function(request, reply) {
  const { id } = request.params;
  const cacheKey = `user:${id}`;
  
  // Check cache
  let user = await this.cache.get(cacheKey);
  if (user) {
    return user;
  }
  
  // Fetch from DB
  user = await this.prisma.user.findUnique({ where: { id } });
  if (user) {
    await this.cache.set(cacheKey, user, 300); // Cache for 5 min
  }
  
  return user;
});
```

---

## Testing

### Setup with Node Test Runner

```javascript
// test/app.test.js
const { test } = require('node:test');
const assert = require('node:assert');
const buildApp = require('../app');

test('GET / returns hello world', async (t) => {
  const app = buildApp();
  
  const response = await app.inject({
    method: 'GET',
    url: '/'
  });
  
  assert.strictEqual(response.statusCode, 200);
  assert.deepStrictEqual(JSON.parse(response.payload), { hello: 'world' });
});

test('POST /users creates user', async (t) => {
  const app = buildApp();
  
  const response = await app.inject({
    method: 'POST',
    url: '/users',
    payload: {
      name: 'John Doe',
      email: 'john@example.com'
    },
    headers: {
      'content-type': 'application/json'
    }
  });
  
  assert.strictEqual(response.statusCode, 201);
  const user = JSON.parse(response.payload);
  assert.strictEqual(user.name, 'John Doe');
});
```

### App Factory Pattern (Recommended)

```javascript
// app.js - Export a factory function
function buildApp(opts = {}) {
  const fastify = require('fastify')(opts);
  
  fastify.register(require('./plugins/database'));
  fastify.register(require('./routes/users'), { prefix: '/users' });
  
  return fastify;
}

module.exports = buildApp;

// server.js - Production entry point
const app = require('./app')({ logger: true });

app.listen({ port: 3000 }).then(() => {
  console.log('Server running on port 3000');
});

// test/helper.js
const buildApp = require('../app');

function build() {
  const app = buildApp({
    logger: false // Disable logging in tests
  });
  
  // Add test-specific plugins
  app.register(require('./mocks/database'));
  
  return app;
}

module.exports = { build };
```

### Testing with Jest

```javascript
// Install: npm install --save-dev jest

// test/users.test.js
const buildApp = require('../app');

describe('User API', () => {
  let app;
  
  beforeAll(async () => {
    app = buildApp({ logger: false });
    await app.ready();
  });
  
  afterAll(async () => {
    await app.close();
  });
  
  describe('GET /users', () => {
    it('returns list of users', async () => {
      const response = await app.inject({
        method: 'GET',
        url: '/users'
      });
      
      expect(response.statusCode).toBe(200);
      expect(JSON.parse(response.payload)).toBeInstanceOf(Array);
    });
  });
  
  describe('POST /users', () => {
    it('creates a new user', async () => {
      const response = await app.inject({
        method: 'POST',
        url: '/users',
        payload: { name: 'Test', email: 'test@test.com' }
      });
      
      expect(response.statusCode).toBe(201);
    });
    
    it('returns 400 for invalid data', async () => {
      const response = await app.inject({
        method: 'POST',
        url: '/users',
        payload: { name: '' } // Missing email
      });
      
      expect(response.statusCode).toBe(400);
    });
  });
});
```

### Testing Protected Routes

```javascript
describe('Protected Routes', () => {
  let app;
  let token;
  
  beforeAll(async () => {
    app = buildApp({ logger: false });
    await app.ready();
    
    // Get auth token
    const loginResponse = await app.inject({
      method: 'POST',
      url: '/login',
      payload: { email: 'admin@test.com', password: 'password' }
    });
    token = JSON.parse(loginResponse.payload).token;
  });
  
  it('returns 401 without token', async () => {
    const response = await app.inject({
      method: 'GET',
      url: '/profile'
    });
    expect(response.statusCode).toBe(401);
  });
  
  it('returns profile with valid token', async () => {
    const response = await app.inject({
      method: 'GET',
      url: '/profile',
      headers: {
        authorization: `Bearer ${token}`
      }
    });
    expect(response.statusCode).toBe(200);
  });
});
```

---

## TypeScript with Fastify

### Basic TypeScript Setup

```typescript
// app.ts
import Fastify, { FastifyInstance, FastifyRequest, FastifyReply } from 'fastify';

const server: FastifyInstance = Fastify({ logger: true });

// Typed route handler
server.get('/ping', async (request: FastifyRequest, reply: FastifyReply) => {
  return { pong: 'it works!' };
});

const start = async (): Promise<void> => {
  try {
    await server.listen({ port: 3000 });
  } catch (err) {
    server.log.error(err);
    process.exit(1);
  }
};

start();
```

### Type-Safe Route Schemas

```typescript
import Fastify, { FastifyRequest } from 'fastify';

const server = Fastify();

// Define types for request
interface CreateUserBody {
  name: string;
  email: string;
  age?: number;
}

interface UserParams {
  id: string;
}

interface UserQuerystring {
  includeDeleted?: boolean;
}

// Schema with Type Provider
const createUserSchema = {
  body: {
    type: 'object',
    required: ['name', 'email'],
    properties: {
      name: { type: 'string' },
      email: { type: 'string', format: 'email' },
      age: { type: 'integer' }
    }
  }
} as const;

// Type-safe handler
server.post<{
  Body: CreateUserBody;
  Reply: { id: string; name: string; email: string };
}>('/users', { schema: createUserSchema }, async (request, reply) => {
  const { name, email, age } = request.body; // Typed!
  return { id: '123', name, email };
});

// With params and query
server.get<{
  Params: UserParams;
  Querystring: UserQuerystring;
}>('/users/:id', async (request) => {
  const { id } = request.params; // string
  const { includeDeleted } = request.query; // boolean | undefined
  return { id };
});
```

### Type Providers (@sinclair/typebox)

```typescript
// Install: npm install @sinclair/typebox @fastify/type-provider-typebox

import Fastify from 'fastify';
import { TypeBoxTypeProvider } from '@fastify/type-provider-typebox';
import { Type, Static } from '@sinclair/typebox';

const server = Fastify().withTypeProvider<TypeBoxTypeProvider>();

// Define schema with TypeBox
const UserSchema = Type.Object({
  id: Type.String(),
  name: Type.String(),
  email: Type.String({ format: 'email' }),
  age: Type.Optional(Type.Integer({ minimum: 0 }))
});

type User = Static<typeof UserSchema>;

const CreateUserSchema = Type.Object({
  name: Type.String({ minLength: 2 }),
  email: Type.String({ format: 'email' })
});

// Full type inference!
server.post('/users', {
  schema: {
    body: CreateUserSchema,
    response: {
      201: UserSchema
    }
  }
}, async (request, reply) => {
  // request.body is fully typed
  const { name, email } = request.body;
  
  const user: User = {
    id: crypto.randomUUID(),
    name,
    email
  };
  
  reply.code(201);
  return user;
});
```

### Typed Plugins

```typescript
// plugins/database.ts
import fp from 'fastify-plugin';
import { FastifyInstance } from 'fastify';

interface DatabaseConnection {
  query: (sql: string) => Promise<any[]>;
  close: () => Promise<void>;
}

declare module 'fastify' {
  interface FastifyInstance {
    db: DatabaseConnection;
  }
}

async function databasePlugin(fastify: FastifyInstance): Promise<void> {
  const db: DatabaseConnection = {
    query: async (sql) => [],
    close: async () => {}
  };
  
  fastify.decorate('db', db);
  
  fastify.addHook('onClose', async () => {
    await db.close();
  });
}

export default fp(databasePlugin, { name: 'database' });

// Now fastify.db is typed throughout your app!
```

### Typed Request Decorators

```typescript
// types/fastify.d.ts
import { FastifyRequest } from 'fastify';

interface User {
  id: string;
  email: string;
  role: 'user' | 'admin';
}

declare module 'fastify' {
  interface FastifyRequest {
    user: User | null;
  }
}

// auth.ts
import { FastifyInstance } from 'fastify';

export default async function authPlugin(fastify: FastifyInstance) {
  fastify.decorateRequest('user', null);
  
  fastify.addHook('preHandler', async (request, reply) => {
    const token = request.headers.authorization?.split(' ')[1];
    if (token) {
      request.user = await verifyToken(token);
    }
  });
}

// route.ts - request.user is now typed!
fastify.get('/profile', async (request) => {
  if (!request.user) {
    throw { statusCode: 401, message: 'Unauthorized' };
  }
  return request.user; // Typed as User
});
```

---

## Performance Tips

### 1. Use Response Schemas

```javascript
// Response schemas enable fast-json-stringify
// 2-3x faster serialization
const schema = {
  response: {
    200: {
      type: 'object',
      properties: {
        id: { type: 'string' },
        name: { type: 'string' }
      }
    }
  }
};
```

### 2. Use find-my-way Options

```javascript
const fastify = require('fastify')({
  ignoreTrailingSlash: true,    // Less route matching
  ignoreDuplicateSlashes: true, // /users//list = /users/list
  caseSensitive: false          // /Users = /users
});
```

### 3. Disable Logging in Production (if needed)

```javascript
const fastify = require('fastify')({
  logger: process.env.NODE_ENV !== 'production' || {
    level: 'warn' // Only log warnings and errors
  }
});
```

### 4. Use Connection Pooling

```javascript
// For databases, always use connection pools
const pool = new Pool({
  max: 20,          // Max connections
  idleTimeoutMillis: 30000
});
```

### 5. Implement Caching

```javascript
// Redis caching for expensive operations
fastify.get('/heavy-operation', async (request, reply) => {
  const cached = await redis.get('heavy-key');
  if (cached) return JSON.parse(cached);
  
  const result = await heavyOperation();
  await redis.setex('heavy-key', 300, JSON.stringify(result));
  return result;
});
```

### 6. Use Compression

```javascript
// Install: npm install @fastify/compress
fastify.register(require('@fastify/compress'), {
  encodings: ['gzip', 'deflate']
});
```

### 7. Rate Limiting

```javascript
fastify.register(require('@fastify/rate-limit'), {
  max: 100,
  timeWindow: '1 minute',
  keyGenerator: (request) => request.ip
});
```

---

## Interview Questions

### Basic Questions

**Q1: What is Fastify and why would you use it over Express?**
> Fastify is a high-performance Node.js web framework focused on speed and low overhead. Choose it over Express for: 3x better performance, built-in JSON Schema validation, first-class TypeScript support, encapsulated plugin system, and built-in Pino logging.

**Q2: Explain the Fastify plugin system.**
> Everything in Fastify is a plugin. Plugins are encapsulated by default (isolated scope), but can be shared using fastify-plugin. This enables modular, maintainable code where each plugin can have its own routes, decorators, and hooks without affecting others.

**Q3: What is the difference between `fastify.decorate` and `fastify.decorateRequest`?**
> `fastify.decorate` adds properties to the Fastify instance itself, while `fastify.decorateRequest` adds properties to every request object. Use instance decorators for utilities/configs, request decorators for per-request data like user info.

**Q4: How does validation work in Fastify?**
> Fastify uses JSON Schema for validation. You define schemas for body, params, querystring, headers, and response. Validation happens automatically before the handler runs, and the schema also enables faster serialization.

### Intermediate Questions

**Q5: Explain the request lifecycle hooks in order.**
> 1. `onRequest` - Raw request received
> 2. `preParsing` - Before body parsing  
> 3. `preValidation` - After parsing, before validation
> 4. `preHandler` - After validation, before handler
> 5. `preSerialization` - Before response serialization
> 6. `onSend` - After serialization, before sending
> 7. `onResponse` - After response sent
> 8. `onError` - When an error occurs

**Q6: What is `fastify-plugin` (fp) and when do you use it?**
> `fastify-plugin` breaks encapsulation, making decorators/hooks available to parent and sibling scopes. Use it when creating reusable plugins that should share their decorators (like database connections) across the entire application.

**Q7: How do you implement authentication in Fastify?**
> Use `@fastify/jwt` plugin for token-based auth. Create an authenticate decorator that calls `request.jwtVerify()`, then add it as a `preHandler` hook on protected routes. For session-based, use `@fastify/session` with cookies.

**Q8: Explain how response schemas improve performance.**
> Response schemas enable Fastify to use `fast-json-stringify` instead of `JSON.stringify`. It pre-compiles the schema into a stringify function, making serialization 2-3x faster. It also strips properties not in the schema.

### Advanced Questions

**Q9: How would you handle graceful shutdown in Fastify?**
```javascript
const signals = ['SIGINT', 'SIGTERM'];
signals.forEach(signal => {
  process.on(signal, async () => {
    await fastify.close(); // Triggers onClose hooks
    process.exit(0);
  });
});
```

**Q10: How do you test Fastify applications?**
> Use `fastify.inject()` to simulate HTTP requests without starting the server. Create an app factory function that returns a new Fastify instance for each test, ensuring isolation. Mock external dependencies using test-specific plugins.

**Q11: Explain encapsulation and how to share plugins across scopes.**
> By default, plugins are encapsulated - decorators and hooks only exist within that plugin's scope. To share across scopes, wrap the plugin with `fastify-plugin`. This is useful for database connections or authentication that need to be available everywhere.

**Q12: How would you structure a large Fastify application?**
```
src/
├── app.js              # App factory
├── server.js           # Entry point
├── plugins/            # Reusable plugins (db, auth)
├── routes/             # Route definitions as plugins
│   ├── users/
│   │   ├── index.js
│   │   ├── schema.js
│   │   └── handlers.js
├── services/           # Business logic
├── models/             # Database models
└── utils/              # Helpers
```

**Q13: What's the difference between `reply.send()` and returning a value?**
> Both work, but returning a value is cleaner for async handlers. `reply.send()` is needed for streams, when you need to set headers/status first, or in synchronous code. With async handlers, just return the value.

**Q14: How do you handle file uploads in Fastify?**
> Use `@fastify/multipart` plugin. Access files via `request.file()` for single or `request.files()` for multiple. Configure limits like maxFileSize. Can handle streams or buffer the entire file.

**Q15: How do you implement rate limiting?**
> Use `@fastify/rate-limit` plugin. Configure `max` requests per `timeWindow`. Customize `keyGenerator` for per-user limits (IP, user ID, API key). Store state in Redis for distributed systems.

---

## Quick Reference

### Common Commands
```bash
# Start server
node app.js
npm start

# Development with auto-reload
npm install -D nodemon
npx nodemon app.js

# TypeScript
npx ts-node app.ts
```

### Common Imports
```javascript
const fastify = require('fastify')({ logger: true });
const fp = require('fastify-plugin');
const { Type } = require('@sinclair/typebox');
```

### Essential Plugins
```bash
npm install @fastify/cors @fastify/helmet @fastify/jwt
npm install @fastify/cookie @fastify/session
npm install @fastify/rate-limit @fastify/compress
npm install @fastify/swagger @fastify/swagger-ui
npm install @fastify/multipart @fastify/static
```

### Project Template
```javascript
// app.js
const fastify = require('fastify');

function buildApp(opts = {}) {
  const app = fastify(opts);
  
  app.register(require('@fastify/cors'));
  app.register(require('./plugins/database'));
  app.register(require('./routes/api'), { prefix: '/api' });
  
  return app;
}

module.exports = buildApp;

// server.js
const app = require('./app')({ logger: true });
app.listen({ port: 3000, host: '0.0.0.0' });
```

---

## Next Steps

1. **Build a REST API** - Create CRUD operations for a resource
2. **Add Authentication** - Implement JWT-based auth
3. **Add Database** - Connect MongoDB or PostgreSQL
4. **Write Tests** - Test your routes with inject()
5. **Add Swagger Docs** - Document your API
6. **Deploy** - Docker + Cloud hosting

Good luck with your interviews! 🚀
