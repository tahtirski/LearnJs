# Modern TypeScript: Complete Beginner-Friendly Guide

> **What is TypeScript?** TypeScript is JavaScript with superpowers. It adds **static typing** to JavaScript, which means you can catch errors *before* running your code. Think of it as a spell-checker for your code – it warns you about mistakes while you're writing, not after your app crashes.

> **Why Learn TypeScript?**
> - 🐛 **Catch bugs early**: Find errors at compile-time, not runtime
> - 📝 **Better autocomplete**: Your editor knows exactly what methods are available
> - 📖 **Self-documenting code**: Types explain what your code expects
> - 🏢 **Industry standard**: Required for most modern web development jobs
> - 🔧 **Works with JavaScript**: Any valid JS is valid TS

---

## Table of Contents
1. [Getting Started](#1-getting-started)
2. [Basic Types](#2-basic-types)
3. [Type Inference](#3-type-inference)
4. [Arrays & Tuples](#4-arrays--tuples)
5. [Objects & Type Aliases](#5-objects--type-aliases)
6. [Interfaces](#6-interfaces)
7. [Union & Intersection Types](#7-union--intersection-types)
8. [Literal Types](#8-literal-types)
9. [Functions](#9-functions)
10. [Type Narrowing & Guards](#10-type-narrowing--guards)
11. [Generics](#11-generics)
12. [Classes](#12-classes)
13. [Enums](#13-enums)
14. [Type Assertions](#14-type-assertions)
15. [Utility Types](#15-utility-types)
16. [Modules & Namespaces](#16-modules--namespaces)
17. [Declaration Files](#17-declaration-files)
18. [Advanced Types](#18-advanced-types)
19. [Best Practices](#19-best-practices)
20. [Common Interview Questions](#20-common-interview-questions)
21. [Exercises & Solutions](#21-exercises--solutions)

---

## 1. Getting Started

### What Happens When You Use TypeScript?

TypeScript code (.ts files) gets **compiled** into regular JavaScript (.js files). Browsers and Node.js don't understand TypeScript directly – they only run JavaScript. So TypeScript is like a translator that converts your typed code into plain JavaScript.

```
Your Code (.ts) → TypeScript Compiler → JavaScript (.js) → Runs in Browser/Node
```

### Installation & Setup

```bash
# Install TypeScript globally (you only need to do this once)
npm install -g typescript

# Check your TypeScript version
tsc --version

# Initialize a TypeScript project (creates tsconfig.json)
tsc --init
```

### Your First TypeScript File

Create a file called `hello.ts`:

```typescript
// This is TypeScript - notice the ": string" type annotation
function greet(name: string): string {
    return `Hello, ${name}!`;
}

// This works perfectly
console.log(greet("World"));

// This would show an error BEFORE you run the code!
// greet(42);  // Error: Argument of type 'number' is not assignable to parameter of type 'string'
```

Compile and run:
```bash
# Compile TypeScript to JavaScript
tsc hello.ts

# This creates hello.js - run it with Node
node hello.js
```

### Understanding tsconfig.json

When you run `tsc --init`, TypeScript creates a configuration file. Here are the most important settings explained:

```json
{
    "compilerOptions": {
        // Which JavaScript version to compile to
        // "ES5" for older browsers, "ES2020" or higher for modern environments
        "target": "ES2020",
        
        // Where to put the compiled JavaScript files
        "outDir": "./dist",
        
        // Where your TypeScript source files are
        "rootDir": "./src",
        
        // Enable all strict type-checking options (HIGHLY RECOMMENDED)
        // This catches the most bugs but requires more explicit types
        "strict": true,
        
        // How modules work - "ESNext" for modern ES modules
        "module": "ESNext",
        
        // Allow importing JSON files
        "resolveJsonModule": true,
        
        // Ensure consistent casing in imports (important for cross-platform)
        "forceConsistentCasingInFileNames": true,
        
        // Skip type-checking node_modules for faster compilation
        "skipLibCheck": true
    },
    // Which files to compile
    "include": ["src/**/*"],
    // Which files to ignore
    "exclude": ["node_modules"]
}
```

---

## 2. Basic Types

TypeScript has several built-in types that correspond to JavaScript's primitive types, plus some additional ones for better type safety.

### Primitive Types

```typescript
// STRING - for text
// Use: names, messages, IDs, any text content
let username: string = "john_doe";
let greeting: string = `Hello, ${username}`;  // Template literals work too

// NUMBER - for all numbers (integers and decimals)
// Unlike some languages, TypeScript doesn't distinguish between int/float
let age: number = 25;
let price: number = 19.99;
let hex: number = 0xff;        // Hexadecimal
let binary: number = 0b1010;   // Binary
let octal: number = 0o744;     // Octal

// BOOLEAN - true or false only
// Use: flags, toggles, conditions
let isActive: boolean = true;
let hasPermission: boolean = false;

// NULL and UNDEFINED
// null = intentionally empty
// undefined = not yet assigned
let empty: null = null;
let notAssigned: undefined = undefined;

// BIGINT - for very large integers (ES2020+)
// Regular numbers have a max safe value of 9007199254740991
// Use BigInt when you need larger numbers
let bigNumber: bigint = 9007199254740991n;  // Note the 'n' suffix
let anotherBig: bigint = BigInt(9007199254740991);

// SYMBOL - unique identifiers
// Each Symbol is guaranteed to be unique
let id: symbol = Symbol("id");
let anotherId: symbol = Symbol("id");
// id === anotherId is FALSE - they're different symbols
```

### Special Types

```typescript
// ANY - disables type checking (avoid when possible!)
// Use sparingly - it defeats the purpose of TypeScript
let anything: any = "hello";
anything = 42;         // No error
anything = true;       // No error
anything.foo.bar;      // No error (but might crash at runtime!)

// UNKNOWN - safer alternative to 'any'
// You must check the type before using it
let userInput: unknown = getUserInput();

// This would be an error:
// console.log(userInput.toUpperCase());  // Error!

// You must check the type first:
if (typeof userInput === "string") {
    console.log(userInput.toUpperCase());  // Now it's safe!
}

// VOID - for functions that don't return anything
// Common for event handlers, logging functions, etc.
function logMessage(message: string): void {
    console.log(message);
    // No return statement, or just: return;
}

// NEVER - for functions that never return
// Use for functions that always throw or have infinite loops
function throwError(message: string): never {
    throw new Error(message);
    // Code after throw is unreachable
}

function infiniteLoop(): never {
    while (true) {
        // Runs forever
    }
}
```

### When to Use Each Type

| Type | When to Use |
|------|-------------|
| `string` | Text, names, IDs, messages |
| `number` | Counts, prices, calculations |
| `boolean` | Yes/no decisions, toggles |
| `null` | Intentionally empty values |
| `undefined` | Optional values, uninitialized |
| `any` | Migrating JS code (temporary!) |
| `unknown` | When you genuinely don't know the type |
| `void` | Functions with no return value |
| `never` | Functions that throw or never finish |

---

## 3. Type Inference

One of TypeScript's best features is **type inference** – it can automatically figure out types based on the values you assign. You don't always need to write types explicitly!

### How Inference Works

```typescript
// TypeScript INFERS the type from the assigned value
let message = "Hello";      // TypeScript knows this is a string
let count = 42;             // TypeScript knows this is a number
let isValid = true;         // TypeScript knows this is a boolean

// You get the same protection as explicit types:
message = 123;  // Error! Type 'number' is not assignable to type 'string'

// For objects, TypeScript infers the shape
let user = {
    name: "John",
    age: 30
};
// TypeScript infers: { name: string; age: number }

user.email = "john@example.com";  // Error! Property 'email' doesn't exist

// For arrays, TypeScript infers the element type
let numbers = [1, 2, 3];        // number[]
let mixed = [1, "two", true];   // (string | number | boolean)[]
```

### When to Use Explicit Types

While inference is powerful, sometimes explicit types are better:

```typescript
// 1. When declaring without initialization
let username: string;  // Must declare type since no value to infer from
username = "john";

// 2. When you want a more specific or general type
let items: string[] = [];  // Without type, TypeScript infers never[]

// 3. Function parameters ALWAYS need types
// TypeScript can't infer what a function expects
function greet(name: string) {  // ✅ Required
    return `Hello, ${name}`;    // Return type is inferred as string
}

// 4. When you want a union type but initialize with one type
let id: string | number = "abc";  // Could be string OR number
id = 123;  // Works because we declared the union type

// 5. Complex return types for clarity
function getData(): { name: string; age: number } | null {
    // Explicit return type makes the function contract clear
    return null;
}
```

### Best Practice: Let TypeScript Infer When Possible

```typescript
// ❌ Overly verbose - you don't need all these types
const firstName: string = "John";
const age: number = 30;
const isActive: boolean = true;
const numbers: number[] = [1, 2, 3];

// ✅ Clean - TypeScript infers correctly
const firstName = "John";
const age = 30;
const isActive = true;
const numbers = [1, 2, 3];

// ✅ DO add types for function parameters
function add(a: number, b: number) {
    return a + b;  // Return type inferred as number
}
```

---

## 4. Arrays & Tuples

### Arrays

Arrays in TypeScript hold a collection of values of the same type (or multiple types if you specify a union).

```typescript
// Two ways to declare array types - both are equivalent
let numbers: number[] = [1, 2, 3, 4, 5];
let strings: Array<string> = ["a", "b", "c"];  // Generic syntax

// TypeScript protects you from adding wrong types
numbers.push(6);       // ✅ OK
numbers.push("seven"); // ❌ Error: Argument of type 'string' is not assignable

// Arrays of objects
interface User {
    name: string;
    age: number;
}

let users: User[] = [
    { name: "John", age: 30 },
    { name: "Jane", age: 25 }
];

// Mixed arrays with union types
// When an array can hold multiple types
let mixed: (string | number)[] = [1, "two", 3, "four"];

// Readonly arrays - cannot be modified after creation
// Useful for configuration or constants
const PERMISSIONS: readonly string[] = ["read", "write", "delete"];
// PERMISSIONS.push("admin");  // ❌ Error: Property 'push' does not exist

// Alternative readonly syntax
const ROLES: ReadonlyArray<string> = ["user", "admin"];
```

### Tuples

Tuples are arrays with a **fixed number of elements** where each element has a **specific type**. Think of them as a way to group related values together.

```typescript
// A tuple for [x, y] coordinates
let point: [number, number] = [10, 20];

// A tuple for [name, age] pair
let person: [string, number] = ["John", 30];

// Accessing tuple elements - TypeScript knows the type at each index
const name = person[0];  // TypeScript knows this is a string
const age = person[1];   // TypeScript knows this is a number

// ❌ Wrong order causes an error
let wrongPerson: [string, number] = [30, "John"];  // Error!

// ❌ Wrong number of elements causes an error
let incomplete: [string, number] = ["John"];  // Error!

// Named tuples (TypeScript 4.0+) - more readable
type Coordinate = [x: number, y: number, z?: number];  // z is optional
let point2D: Coordinate = [10, 20];
let point3D: Coordinate = [10, 20, 30];

// Common use case: Return multiple values from a function
function getMinMax(numbers: number[]): [min: number, max: number] {
    return [Math.min(...numbers), Math.max(...numbers)];
}

const [min, max] = getMinMax([5, 2, 8, 1, 9]);
console.log(`Min: ${min}, Max: ${max}`);  // Min: 1, Max: 9

// Readonly tuples
const RGB: readonly [number, number, number] = [255, 128, 0];
// RGB[0] = 100;  // ❌ Error: Cannot assign to '0' because it is a read-only property

// Tuples with rest elements
type StringNumberBooleans = [string, number, ...boolean[]];
let data: StringNumberBooleans = ["hello", 42, true, false, true];
```

### Arrays vs Tuples: When to Use Each

| Use Arrays When... | Use Tuples When... |
|--------------------|-------------------|
| Unknown number of items | Fixed number of items |
| All items are same type | Each position has meaning |
| List of users, products, etc. | Return multiple values |
| You'll iterate over them | Destructure into variables |

---

## 5. Objects & Type Aliases

### Object Types

In TypeScript, you can describe the "shape" of an object – what properties it should have and their types.

```typescript
// Inline object type
// The : { name: string; age: number } describes what the object must look like
let person: { name: string; age: number } = {
    name: "John",
    age: 30
};

// Property modifiers

// Optional properties - use ? after the property name
// This means the property might not exist
let config: { 
    host: string; 
    port?: number;  // Optional - doesn't have to be provided
} = {
    host: "localhost"
    // port is omitted, and that's OK!
};

// Readonly properties - cannot be changed after creation
let point: { 
    readonly x: number; 
    readonly y: number; 
} = { x: 10, y: 20 };

// point.x = 15;  // ❌ Error: Cannot assign to 'x' because it is read-only

// Index signatures - when you don't know property names ahead of time
// Useful for dictionaries or dynamic objects
let dictionary: { [key: string]: string } = {};
dictionary["hello"] = "world";
dictionary["foo"] = "bar";
// dictionary["key"] = 123;  // ❌ Error: must be string
```

### Type Aliases

When you reuse the same object type in multiple places, create a **Type Alias**. It's like giving a name to your type so you can reuse it.

```typescript
// Create a type alias with the 'type' keyword
type User = {
    id: number;
    name: string;
    email: string;
    isActive?: boolean;  // Optional
};

// Now you can use 'User' anywhere you need this shape
let john: User = {
    id: 1,
    name: "John Doe",
    email: "john@example.com"
};

let users: User[] = [john];

function createUser(name: string, email: string): User {
    return { id: Date.now(), name, email };
}

// Type aliases can also be used for primitives
// Useful for making your code more readable
type UserId = number;
type Email = string;
type Timestamp = number;

function getUserById(id: UserId): User | null {
    // The 'UserId' type makes it clear what this parameter represents
    return null;
}

// Type aliases for union types
type Status = "pending" | "approved" | "rejected";
type Response = User | Error | null;

// Type aliases for function types
type Callback = (data: User) => void;
type AsyncFunction = () => Promise<User>;

// Complex nested types
type Company = {
    name: string;
    employees: User[];
    address: {
        street: string;
        city: string;
        country: string;
    };
};
```

---

## 6. Interfaces

Interfaces are another way to define object shapes in TypeScript. They're similar to type aliases but with some differences.

### Basic Interface

```typescript
// Define an interface with the 'interface' keyword
interface User {
    id: number;
    name: string;
    email: string;
}

// Use it just like a type alias
const user: User = {
    id: 1,
    name: "John",
    email: "john@example.com"
};

// Optional and readonly work the same way
interface Config {
    readonly apiKey: string;    // Cannot be changed
    timeout?: number;           // Optional
    retries?: number;           // Optional
}
```

### Extending Interfaces

One of the most powerful features of interfaces is **extension**. You can create new interfaces based on existing ones, inheriting all their properties.

```typescript
// Base interface
interface Animal {
    name: string;
    age: number;
}

// Extended interface - has all Animal properties plus new ones
interface Dog extends Animal {
    breed: string;
    bark(): void;
}

// Extended interface with multiple parents
interface Pet extends Animal {
    owner: string;
}

interface ServiceDog extends Dog, Pet {
    // Has: name, age, breed, bark(), owner
    certification: string;
}

// Practical example: API responses
interface BaseResponse {
    success: boolean;
    timestamp: number;
}

interface UserResponse extends BaseResponse {
    data: User;
}

interface UsersResponse extends BaseResponse {
    data: User[];
    pagination: {
        page: number;
        total: number;
    };
}
```

### Declaration Merging

Unlike type aliases, interfaces can be **merged**. If you declare the same interface twice, TypeScript combines them. This is useful for extending third-party types.

```typescript
// First declaration
interface User {
    name: string;
}

// Second declaration - ADDS to the first, doesn't replace
interface User {
    email: string;
}

// The merged interface has BOTH properties
const user: User = {
    name: "John",
    email: "john@example.com"
};

// This is why libraries use interfaces - you can extend them!
// For example, extending Express Request:
interface Request {
    user?: User;  // Now all Request objects can have a user
}
```

### Interface vs Type Alias

| Feature | Interface | Type Alias |
|---------|-----------|------------|
| Object shapes | ✅ Yes | ✅ Yes |
| Primitives | ❌ No | ✅ Yes (`type ID = string`) |
| Union types | ❌ No | ✅ Yes (`type A = B \| C`) |
| Extends | ✅ Yes | ✅ Yes (with `&`) |
| Declaration merging | ✅ Yes | ❌ No |
| Implements (classes) | ✅ Yes | ✅ Yes |

**Rule of thumb**: 
- Use **interfaces** for objects that might be extended or implemented by classes
- Use **type aliases** for unions, primitives, or when you don't need merging

---

## 7. Union & Intersection Types

### Union Types (OR)

A union type means "this can be **one of** these types." It uses the `|` symbol (think of it as "or").

```typescript
// This variable can be EITHER a string OR a number
let id: string | number;

id = "abc123";  // ✅ Valid
id = 12345;     // ✅ Valid
// id = true;   // ❌ Error: Type 'boolean' is not assignable

// Common use case: Nullable types
// A value that might be null or undefined
type MaybeUser = User | null | undefined;

function findUser(id: string): MaybeUser {
    // Could return a User or null if not found
    return null;
}

// Union of literal types - creates an enum-like type
type Direction = "north" | "south" | "east" | "west";
let heading: Direction = "north";  // Only these 4 values allowed

type HttpMethod = "GET" | "POST" | "PUT" | "DELETE";
type StatusCode = 200 | 201 | 400 | 404 | 500;

// Working with union types
function printId(id: string | number) {
    // TypeScript only allows methods that exist on BOTH types
    console.log(id.toString());  // ✅ Both string and number have toString
    
    // console.log(id.toUpperCase());  // ❌ Error: number doesn't have toUpperCase
    
    // You must narrow the type to access specific methods
    if (typeof id === "string") {
        console.log(id.toUpperCase());  // ✅ Now TypeScript knows it's a string
    } else {
        console.log(id.toFixed(2));     // ✅ Now TypeScript knows it's a number
    }
}
```

### Intersection Types (AND)

An intersection type means "this must have **all of** these types." It uses the `&` symbol (think of it as "and").

```typescript
// Combining two types into one
type Person = {
    name: string;
    age: number;
};

type Employee = {
    employeeId: string;
    department: string;
};

// An EmployeePerson MUST have ALL properties from BOTH types
type EmployeePerson = Person & Employee;

const worker: EmployeePerson = {
    name: "John",           // from Person
    age: 30,                // from Person
    employeeId: "E12345",   // from Employee
    department: "Engineering" // from Employee
};

// Practical example: Adding metadata to any object
type WithTimestamp<T> = T & {
    createdAt: Date;
    updatedAt: Date;
};

type TimestampedUser = WithTimestamp<User>;
// Now has: id, name, email, createdAt, updatedAt

// Combining interfaces
interface Printable {
    print(): void;
}

interface Loggable {
    log(): void;
}

type PrintableAndLoggable = Printable & Loggable;

class Document implements PrintableAndLoggable {
    print() { console.log("Printing..."); }
    log() { console.log("Logging..."); }
}
```

### Discriminated Unions (Powerful Pattern!)

A discriminated union uses a common property to distinguish between types. This is extremely useful for handling different cases.

```typescript
// Each type has a 'kind' property that identifies it
type Circle = {
    kind: "circle";      // Discriminant
    radius: number;
};

type Rectangle = {
    kind: "rectangle";   // Discriminant
    width: number;
    height: number;
};

type Triangle = {
    kind: "triangle";    // Discriminant
    base: number;
    height: number;
};

type Shape = Circle | Rectangle | Triangle;

function getArea(shape: Shape): number {
    // TypeScript knows which properties are available based on 'kind'
    switch (shape.kind) {
        case "circle":
            // TypeScript knows shape is Circle here
            return Math.PI * shape.radius ** 2;
            
        case "rectangle":
            // TypeScript knows shape is Rectangle here
            return shape.width * shape.height;
            
        case "triangle":
            // TypeScript knows shape is Triangle here
            return (shape.base * shape.height) / 2;
            
        default:
            // This ensures we handle all cases
            const exhaustiveCheck: never = shape;
            throw new Error(`Unknown shape: ${exhaustiveCheck}`);
    }
}

// Common in Redux actions, API responses, etc.
type ApiResponse = 
    | { status: "loading" }
    | { status: "success"; data: User }
    | { status: "error"; error: string };

function handleResponse(response: ApiResponse) {
    switch (response.status) {
        case "loading":
            showSpinner();
            break;
        case "success":
            displayUser(response.data);  // TypeScript knows data exists
            break;
        case "error":
            showError(response.error);   // TypeScript knows error exists
            break;
    }
}
```

---

## 8. Literal Types

Literal types let you specify **exact values** a variable can have, not just the general type. They're more specific than saying "any string" or "any number."

```typescript
// String literal type - only this EXACT string is allowed
let direction: "north" = "north";
// direction = "south";  // ❌ Error: Type '"south"' is not assignable

// Usually combined with unions for multiple options
type CardinalDirection = "north" | "south" | "east" | "west";
let heading: CardinalDirection = "north";
heading = "south";  // ✅ OK
// heading = "up";   // ❌ Error: not one of the allowed values

// Number literal types
type DiceRoll = 1 | 2 | 3 | 4 | 5 | 6;
let roll: DiceRoll = 3;  // ✅ OK
// roll = 7;             // ❌ Error

// Boolean literal types (less common but valid)
type True = true;
type AlwaysFalse = false;

// Literal types in function parameters
function setVolume(level: 0 | 25 | 50 | 75 | 100) {
    console.log(`Volume: ${level}%`);
}

setVolume(50);   // ✅ OK
// setVolume(30); // ❌ Error: not one of the allowed values

// Template literal types (TypeScript 4.1+)
// Create string patterns from other types
type Color = "red" | "blue" | "green";
type Size = "small" | "medium" | "large";

type TShirt = `${Size}-${Color}`;
// Results in: "small-red" | "small-blue" | "small-green" | 
//             "medium-red" | "medium-blue" | "medium-green" | 
//             "large-red" | "large-blue" | "large-green"

let shirt: TShirt = "medium-blue";  // ✅ OK
// let shirt: TShirt = "extra-large-red";  // ❌ Error
```

### const Assertions

When you use `as const`, TypeScript treats values as their literal types instead of widening to general types.

```typescript
// Without 'as const' - TypeScript widens the type
let direction = "north";  // Type: string (widened)

// With 'as const' - keeps the literal type
let exactDirection = "north" as const;  // Type: "north" (exact)

// Very useful with objects and arrays
const config = {
    url: "https://api.example.com",
    method: "GET"
};
// Type: { url: string; method: string }

const configConst = {
    url: "https://api.example.com",
    method: "GET"
} as const;
// Type: { readonly url: "https://api.example.com"; readonly method: "GET" }

// Array as const
const colors = ["red", "green", "blue"] as const;
// Type: readonly ["red", "green", "blue"]
// Now it's a tuple with exact values, not just string[]

// Common pattern: Create union from array
const STATUSES = ["pending", "active", "inactive"] as const;
type Status = typeof STATUSES[number];  // "pending" | "active" | "inactive"
```

---

## 9. Functions

TypeScript brings type safety to functions – you can specify types for parameters, return values, and even the function itself.

### Function Type Annotations

```typescript
// Basic function with typed parameters and return type
function add(a: number, b: number): number {
    return a + b;
}

// Arrow function with types
const multiply = (a: number, b: number): number => {
    return a * b;
};

// Return type is often inferred - you don't always need to write it
const divide = (a: number, b: number) => {  // TypeScript infers: number
    return a / b;
};

// Void return type - function doesn't return anything meaningful
function logMessage(message: string): void {
    console.log(message);
    // No return, or just: return;
}

// Functions that return never (never finish or always throw)
function fail(message: string): never {
    throw new Error(message);
}
```

### Optional and Default Parameters

```typescript
// Optional parameter - use ? after the parameter name
// Must come AFTER required parameters
function greet(name: string, greeting?: string): string {
    // greeting might be undefined, so provide a default
    return `${greeting || "Hello"}, ${name}!`;
}

greet("John");           // "Hello, John!"
greet("John", "Hi");     // "Hi, John!"

// Default parameter - provides a default value if not given
// Better than optional when you have a sensible default
function createUser(
    name: string, 
    role: string = "user",  // Default value
    active: boolean = true
) {
    return { name, role, active };
}

createUser("John");                    // { name: "John", role: "user", active: true }
createUser("Admin", "admin", true);    // { name: "Admin", role: "admin", active: true }

// Rest parameters - collect multiple arguments into an array
function sum(...numbers: number[]): number {
    return numbers.reduce((total, n) => total + n, 0);
}

sum(1, 2, 3, 4, 5);  // 15
```

### Function Types

You can define the type of a function itself, which is useful for callbacks and higher-order functions.

```typescript
// Function type - describes what parameters and return type a function has
type MathOperation = (a: number, b: number) => number;

const add: MathOperation = (a, b) => a + b;
const subtract: MathOperation = (a, b) => a - b;

// Using function types in parameters (callbacks)
function calculate(
    a: number, 
    b: number, 
    operation: MathOperation
): number {
    return operation(a, b);
}

calculate(10, 5, add);       // 15
calculate(10, 5, subtract);  // 5

// More complex callback types
type FetchCallback = (error: Error | null, data?: string) => void;

function fetchData(url: string, callback: FetchCallback): void {
    // Simulated async operation
    callback(null, "data from " + url);
}

// Interface for function with properties
interface SearchFunction {
    (query: string, limit?: number): Promise<string[]>;
    maxResults: number;
}
```

### Function Overloads

Sometimes a function behaves differently based on its input types. Function overloads let you describe these different cases.

```typescript
// Overload signatures - describe the different ways to call the function
function format(value: string): string;
function format(value: number): string;
function format(value: Date): string;

// Implementation signature - must handle all cases
function format(value: string | number | Date): string {
    if (typeof value === "string") {
        return value.trim();
    } else if (typeof value === "number") {
        return value.toFixed(2);
    } else {
        return value.toISOString();
    }
}

format("hello");           // OK, returns string
format(42.1234);           // OK, returns "42.12"
format(new Date());        // OK, returns ISO string

// More practical example: DOM querySelector
function querySelector(selector: string): Element | null;
function querySelector<K extends keyof HTMLElementTagNameMap>(
    selector: K
): HTMLElementTagNameMap[K] | null;
function querySelector(selector: string): Element | null {
    return document.querySelector(selector);
}
```

### Generic Functions

Generics let you write flexible, reusable functions that work with multiple types while maintaining type safety.

```typescript
// Generic function - T is a type parameter (placeholder)
function identity<T>(value: T): T {
    return value;
}

// TypeScript infers the type from the argument
identity("hello");    // T is string, returns string
identity(42);         // T is number, returns number
identity(true);       // T is boolean, returns boolean

// Explicit type argument
identity<string>("hello");  // Explicitly set T to string

// Generic with constraints - T must have certain properties
function getLength<T extends { length: number }>(item: T): number {
    return item.length;
}

getLength("hello");      // 5 (strings have length)
getLength([1, 2, 3]);    // 3 (arrays have length)
// getLength(42);        // ❌ Error: number doesn't have length

// Multiple type parameters
function map<T, U>(array: T[], transform: (item: T) => U): U[] {
    return array.map(transform);
}

map([1, 2, 3], n => n.toString());  // ["1", "2", "3"]
// T is number, U is string

// Generic with default type
function createContainer<T = string>(value: T): { value: T } {
    return { value };
}

createContainer("hello");  // { value: string }
createContainer(42);       // { value: number }
```

---

## 10. Type Narrowing & Guards

TypeScript is smart about narrowing types based on your code. When you check the type of something, TypeScript understands and adjusts the type accordingly.

### typeof Guards

```typescript
function processValue(value: string | number) {
    // TypeScript knows value is string | number here
    
    if (typeof value === "string") {
        // Inside this block, value is ONLY string
        console.log(value.toUpperCase());  // ✅ String methods available
    } else {
        // Inside this block, value is ONLY number
        console.log(value.toFixed(2));     // ✅ Number methods available
    }
}

// typeof works for: "string", "number", "boolean", "undefined", 
//                   "object", "function", "symbol", "bigint"
```

### instanceof Guards

```typescript
class Dog {
    bark() { return "Woof!"; }
}

class Cat {
    meow() { return "Meow!"; }
}

function makeSound(animal: Dog | Cat) {
    if (animal instanceof Dog) {
        // TypeScript knows animal is Dog here
        console.log(animal.bark());
    } else {
        // TypeScript knows animal is Cat here
        console.log(animal.meow());
    }
}
```

### Truthiness Narrowing

```typescript
function printName(name: string | null | undefined) {
    if (name) {
        // name is string here (truthy check eliminates null/undefined)
        console.log(name.toUpperCase());
    } else {
        console.log("No name provided");
    }
}

// Also works with && and ||
function getLength(str: string | null) {
    return str && str.length;  // Returns undefined if null, otherwise length
}
```

### Equality Narrowing

```typescript
function example(x: string | number, y: string | boolean) {
    if (x === y) {
        // x and y must BOTH be string (the only common type)
        console.log(x.toUpperCase());
        console.log(y.toLowerCase());
    }
}
```

### The `in` Operator

```typescript
type Fish = { swim: () => void };
type Bird = { fly: () => void };

function move(animal: Fish | Bird) {
    if ("swim" in animal) {
        // animal is Fish (has swim property)
        animal.swim();
    } else {
        // animal is Bird
        animal.fly();
    }
}
```

### Custom Type Guards

You can create your own type guard functions for complex checks.

```typescript
// Type predicate: "value is Type"
function isString(value: unknown): value is string {
    return typeof value === "string";
}

function processInput(input: unknown) {
    if (isString(input)) {
        // TypeScript knows input is string here
        console.log(input.toUpperCase());
    }
}

// More complex type guard
interface User {
    type: "user";
    name: string;
}

interface Admin {
    type: "admin";
    name: string;
    permissions: string[];
}

function isAdmin(person: User | Admin): person is Admin {
    return person.type === "admin";
}

function greetPerson(person: User | Admin) {
    console.log(`Hello, ${person.name}`);
    
    if (isAdmin(person)) {
        // TypeScript knows person is Admin
        console.log(`Permissions: ${person.permissions.join(", ")}`);
    }
}
```

### Assertion Functions

```typescript
// Assert that a condition is true
function assertIsString(value: unknown): asserts value is string {
    if (typeof value !== "string") {
        throw new Error("Value must be a string");
    }
}

function processValue(value: unknown) {
    assertIsString(value);
    // After assertion, TypeScript knows value is string
    console.log(value.toUpperCase());
}

// Non-null assertion
function assertNonNull<T>(value: T | null | undefined): asserts value is T {
    if (value === null || value === undefined) {
        throw new Error("Value cannot be null or undefined");
    }
}
```

---

## 11. Generics

Generics are one of the most powerful features in TypeScript. They let you write code that works with multiple types while maintaining type safety. Think of generics as "type variables" – placeholders for types that will be filled in later.

### Why Generics?

```typescript
// Without generics - you'd need separate functions for each type
function identityString(value: string): string { return value; }
function identityNumber(value: number): number { return value; }

// Or use 'any' and lose type safety
function identityAny(value: any): any { return value; }

// With generics - one function works for ALL types with full type safety
function identity<T>(value: T): T {
    return value;
}

identity("hello");    // Returns string, TypeScript knows it
identity(42);         // Returns number, TypeScript knows it
identity(true);       // Returns boolean, TypeScript knows it
```

### Generic Interfaces and Types

```typescript
// Generic interface - works with any type T
interface Box<T> {
    contents: T;
    label: string;
}

// Using the generic interface with specific types
const stringBox: Box<string> = { contents: "Hello", label: "Greeting" };
const numberBox: Box<number> = { contents: 42, label: "Answer" };

// Generic type alias
type Response<T> = {
    data: T;
    status: number;
    message: string;
};

type UserResponse = Response<User>;        // data is User
type UsersResponse = Response<User[]>;     // data is User[]
type StringResponse = Response<string>;    // data is string

// Multiple type parameters
interface Pair<K, V> {
    key: K;
    value: V;
}

const pair: Pair<string, number> = { key: "age", value: 30 };
```

### Generic Constraints

Sometimes you want to limit what types can be used with your generic. Use `extends` to add constraints.

```typescript
// T must have a 'length' property
function getLength<T extends { length: number }>(item: T): number {
    return item.length;
}

getLength("hello");      // ✅ Strings have length
getLength([1, 2, 3]);    // ✅ Arrays have length
getLength({ length: 5 }); // ✅ Object has length property
// getLength(42);         // ❌ Error: number doesn't have length

// Constraint using interface
interface HasId {
    id: number;
}

function findById<T extends HasId>(items: T[], id: number): T | undefined {
    return items.find(item => item.id === id);
}

// T must have at least an 'id' property
findById([{ id: 1, name: "John" }, { id: 2, name: "Jane" }], 1);

// Constraint using keyof
function getProperty<T, K extends keyof T>(obj: T, key: K): T[K] {
    return obj[key];
}

const person = { name: "John", age: 30 };
getProperty(person, "name");  // Returns string
getProperty(person, "age");   // Returns number
// getProperty(person, "email");  // ❌ Error: "email" doesn't exist on person
```

### Generic Classes

```typescript
// A generic class that works with any type
class Stack<T> {
    private items: T[] = [];
    
    push(item: T): void {
        this.items.push(item);
    }
    
    pop(): T | undefined {
        return this.items.pop();
    }
    
    peek(): T | undefined {
        return this.items[this.items.length - 1];
    }
    
    isEmpty(): boolean {
        return this.items.length === 0;
    }
}

// Create type-specific stacks
const numberStack = new Stack<number>();
numberStack.push(1);
numberStack.push(2);
const num = numberStack.pop();  // TypeScript knows this is number | undefined

const stringStack = new Stack<string>();
stringStack.push("hello");
stringStack.push("world");
const str = stringStack.pop();  // TypeScript knows this is string | undefined
```

### Common Generic Patterns

```typescript
// Generic with default type
type Container<T = string> = { value: T };
const c1: Container = { value: "hello" };        // T defaults to string
const c2: Container<number> = { value: 42 };     // T is number

// Conditional types with generics
type NonNullable<T> = T extends null | undefined ? never : T;
type StringOrNumber = NonNullable<string | null>;  // string

// Mapped types with generics
type Readonly<T> = {
    readonly [P in keyof T]: T[P];
};

// Creating optional versions
type Partial<T> = {
    [P in keyof T]?: T[P];
};

// Using built-in generic utility types
type PartialUser = Partial<User>;       // All properties optional
type ReadonlyUser = Readonly<User>;     // All properties readonly
type UserKeys = keyof User;             // "id" | "name" | "email"
```

---

## 12. Classes

TypeScript enhances JavaScript classes with type annotations and access modifiers.

### Basic Class Syntax

```typescript
class User {
    // Property declarations with types
    name: string;
    age: number;
    
    // Constructor
    constructor(name: string, age: number) {
        this.name = name;
        this.age = age;
    }
    
    // Method
    greet(): string {
        return `Hello, I'm ${this.name}`;
    }
}

const user = new User("John", 30);
console.log(user.greet());  // "Hello, I'm John"
```

### Access Modifiers

TypeScript adds three access modifiers that control visibility of class members:

```typescript
class Employee {
    // PUBLIC - accessible from anywhere (default)
    public name: string;
    
    // PRIVATE - only accessible within this class
    private salary: number;
    
    // PROTECTED - accessible within this class and subclasses
    protected department: string;
    
    // READONLY - can only be set in constructor
    readonly id: number;
    
    constructor(name: string, salary: number, department: string, id: number) {
        this.name = name;
        this.salary = salary;
        this.department = department;
        this.id = id;
    }
    
    // Private method
    private calculateBonus(): number {
        return this.salary * 0.1;
    }
    
    // Public method can use private members
    public getInfo(): string {
        return `${this.name} earns bonus: ${this.calculateBonus()}`;
    }
}

const emp = new Employee("John", 50000, "Engineering", 1);
emp.name;           // ✅ OK - public
// emp.salary;      // ❌ Error - private
// emp.department;  // ❌ Error - protected
emp.id;             // ✅ OK - readonly but accessible
// emp.id = 2;      // ❌ Error - readonly
```

### Parameter Properties (Shorthand)

TypeScript has a shortcut for declaring and initializing class properties:

```typescript
// Long way
class UserLong {
    name: string;
    age: number;
    
    constructor(name: string, age: number) {
        this.name = name;
        this.age = age;
    }
}

// Short way - add modifier in constructor parameters
class UserShort {
    constructor(
        public name: string,      // Creates and assigns this.name
        public age: number,       // Creates and assigns this.age
        private secret: string    // Creates and assigns this.secret (private)
    ) {
        // No body needed! Properties are automatically created and assigned
    }
}

const user = new UserShort("John", 30, "hidden");
user.name;    // ✅ "John"
user.age;     // ✅ 30
// user.secret;  // ❌ Error - private
```

### Getters and Setters

```typescript
class Circle {
    constructor(private _radius: number) {}
    
    // Getter - access like a property: circle.radius
    get radius(): number {
        return this._radius;
    }
    
    // Setter - assign like a property: circle.radius = 10
    set radius(value: number) {
        if (value < 0) {
            throw new Error("Radius cannot be negative");
        }
        this._radius = value;
    }
    
    // Computed property getter
    get area(): number {
        return Math.PI * this._radius ** 2;
    }
}

const circle = new Circle(5);
console.log(circle.radius);  // 5 (uses getter)
console.log(circle.area);    // 78.54... (computed)

circle.radius = 10;          // Uses setter
// circle.radius = -5;       // Would throw error
```

### Static Members

Static members belong to the class itself, not to instances.

```typescript
class MathUtils {
    static PI = 3.14159;
    
    static add(a: number, b: number): number {
        return a + b;
    }
    
    static circleArea(radius: number): number {
        return MathUtils.PI * radius ** 2;
    }
}

// Access without creating an instance
console.log(MathUtils.PI);           // 3.14159
console.log(MathUtils.add(5, 3));    // 8
console.log(MathUtils.circleArea(5)); // 78.54...
```

### Inheritance

```typescript
class Animal {
    constructor(public name: string) {}
    
    speak(): string {
        return `${this.name} makes a sound`;
    }
}

class Dog extends Animal {
    constructor(name: string, public breed: string) {
        super(name);  // MUST call super() first
    }
    
    // Override parent method
    speak(): string {
        return `${this.name} barks`;
    }
    
    // New method
    fetch(): string {
        return `${this.name} fetches the ball`;
    }
}

const dog = new Dog("Rex", "German Shepherd");
dog.speak();   // "Rex barks"
dog.fetch();   // "Rex fetches the ball"
```

### Abstract Classes

Abstract classes are base classes that cannot be instantiated directly. They can have abstract methods that subclasses must implement.

```typescript
abstract class Shape {
    constructor(public color: string) {}
    
    // Abstract method - no implementation, MUST be implemented by subclasses
    abstract getArea(): number;
    
    // Concrete method - has implementation, can be used as-is
    describe(): string {
        return `A ${this.color} shape with area ${this.getArea()}`;
    }
}

class Circle extends Shape {
    constructor(color: string, public radius: number) {
        super(color);
    }
    
    // MUST implement abstract method
    getArea(): number {
        return Math.PI * this.radius ** 2;
    }
}

class Rectangle extends Shape {
    constructor(color: string, public width: number, public height: number) {
        super(color);
    }
    
    getArea(): number {
        return this.width * this.height;
    }
}

// const shape = new Shape("red");  // ❌ Error: Cannot create instance of abstract class
const circle = new Circle("red", 5);
const rectangle = new Rectangle("blue", 4, 6);
```

### Implementing Interfaces

Classes can implement interfaces to guarantee they have certain methods and properties.

```typescript
interface Flyable {
    fly(): void;
    altitude: number;
}

interface Swimmable {
    swim(): void;
    depth: number;
}

// Class can implement multiple interfaces
class Duck implements Flyable, Swimmable {
    altitude: number = 0;
    depth: number = 0;
    
    fly(): void {
        this.altitude = 100;
        console.log("Duck is flying");
    }
    
    swim(): void {
        this.depth = 5;
        console.log("Duck is swimming");
    }
}

const duck = new Duck();
duck.fly();
duck.swim();
```

---

## 13. Enums

Enums allow you to define a set of named constants. They make your code more readable and help prevent invalid values.

### Numeric Enums

```typescript
// By default, enum values are numbers starting from 0
enum Direction {
    North,    // 0
    East,     // 1
    South,    // 2
    West      // 3
}

let heading: Direction = Direction.North;
console.log(heading);           // 0
console.log(Direction.South);   // 2

// Custom starting number
enum StatusCode {
    OK = 200,
    Created = 201,
    BadRequest = 400,
    NotFound = 404,
    ServerError = 500
}

console.log(StatusCode.OK);        // 200
console.log(StatusCode.NotFound);  // 404

// Reverse mapping (only for numeric enums)
console.log(StatusCode[200]);  // "OK"
```

### String Enums

String enums are often preferred because they're more readable in debugging and logs.

```typescript
enum Color {
    Red = "RED",
    Green = "GREEN",
    Blue = "BLUE"
}

console.log(Color.Red);  // "RED"

// No reverse mapping for string enums
// console.log(Color["RED"]);  // Would not give you "Red"

// Common use: API statuses
enum OrderStatus {
    Pending = "PENDING",
    Processing = "PROCESSING",
    Shipped = "SHIPPED",
    Delivered = "DELIVERED",
    Cancelled = "CANCELLED"
}

function processOrder(status: OrderStatus) {
    if (status === OrderStatus.Pending) {
        console.log("Start processing...");
    }
}
```

### const Enums

`const enum` is completely removed during compilation, resulting in smaller bundle size.

```typescript
const enum Direction {
    North = "NORTH",
    South = "SOUTH",
    East = "EAST",
    West = "WEST"
}

// This compiles to just the literal value
let heading = Direction.North;  // Becomes: let heading = "NORTH"
```

### Enum Alternative: Union Types

Many developers prefer union types over enums because they're simpler and don't add runtime code.

```typescript
// Instead of:
enum Status {
    Pending = "pending",
    Active = "active",
    Inactive = "inactive"
}

// Consider:
type Status = "pending" | "active" | "inactive";

// Both provide type safety:
let status: Status = "pending";   // ✅ OK
// status = "invalid";            // ❌ Error

// Union types are simpler and don't generate extra JavaScript
```

---

## 14. Type Assertions

Type assertions tell TypeScript "trust me, I know what type this is." Use them when you have more information about a type than TypeScript can infer.

### Basic Assertions

```typescript
// "as" syntax (preferred)
const input = document.getElementById("username") as HTMLInputElement;
input.value = "John";  // Now TypeScript knows it's an input element

// Angle bracket syntax (same thing, can't use in JSX/React)
const input2 = <HTMLInputElement>document.getElementById("username");

// When would you use this?
// - DOM elements
// - Data from APIs before you parse it
// - When you know more than TypeScript
```

### Non-null Assertion

The `!` operator tells TypeScript a value is definitely not null or undefined.

```typescript
// Without assertion
function getElement(id: string) {
    const element = document.getElementById(id);  // Type: HTMLElement | null
    
    // TypeScript makes you check for null
    if (element) {
        element.innerHTML = "Hello";
    }
}

// With non-null assertion (use carefully!)
function getElementUnsafe(id: string) {
    const element = document.getElementById(id)!;  // Type: HTMLElement
    element.innerHTML = "Hello";  // No null check needed
}

// ⚠️ WARNING: If the element doesn't exist, you'll get a runtime error!
// Only use ! when you're 100% sure the value exists
```

### const Assertion

```typescript
// Regular object - types are widened
const config = {
    url: "https://api.example.com",
    method: "GET"
};
// Type: { url: string; method: string }

// With const assertion - types are narrowed to literals
const configConst = {
    url: "https://api.example.com",
    method: "GET"
} as const;
// Type: { readonly url: "https://api.example.com"; readonly method: "GET" }

// Useful for creating unions from arrays
const roles = ["admin", "user", "guest"] as const;
type Role = typeof roles[number];  // "admin" | "user" | "guest"
```

### When NOT to Use Assertions

```typescript
// ❌ DON'T use assertions to lie about types
const user = { name: "John" } as { name: string; email: string };
// user.email is undefined, but TypeScript thinks it's string!

// ❌ DON'T use assertions when you can narrow types
function process(value: string | number) {
    // BAD
    const str = value as string;
    
    // GOOD
    if (typeof value === "string") {
        // value is string here
    }
}

// ✅ DO use assertions when:
// - Working with DOM
// - You genuinely know more than TypeScript
// - Interfacing with external data you've validated
```

---

## 15. Utility Types

TypeScript provides built-in utility types that help you transform types. These are incredibly useful and save you from writing repetitive type definitions.

### Partial<T>

Makes all properties optional. Great for update functions where you only want to change some fields.

```typescript
interface User {
    id: number;
    name: string;
    email: string;
    age: number;
}

// All properties are now optional
type PartialUser = Partial<User>;
// Same as: { id?: number; name?: string; email?: string; age?: number }

// Perfect for update functions
function updateUser(id: number, updates: Partial<User>): User {
    const user = getUserById(id);
    return { ...user, ...updates };
}

updateUser(1, { name: "New Name" });  // Only update name
updateUser(1, { age: 31, email: "new@email.com" });  // Update multiple
```

### Required<T>

Makes all properties required (opposite of Partial).

```typescript
interface Config {
    host?: string;
    port?: number;
    ssl?: boolean;
}

// All properties are now required
type RequiredConfig = Required<Config>;
// Same as: { host: string; port: number; ssl: boolean }
```

### Readonly<T>

Makes all properties readonly.

```typescript
type ReadonlyUser = Readonly<User>;

const user: ReadonlyUser = {
    id: 1,
    name: "John",
    email: "john@example.com",
    age: 30
};

// user.name = "Jane";  // ❌ Error: Cannot assign to 'name' because it is read-only
```

### Pick<T, K>

Creates a type with only the specified properties.

```typescript
// Only include id and name
type UserPreview = Pick<User, "id" | "name">;
// Same as: { id: number; name: string }

const preview: UserPreview = {
    id: 1,
    name: "John"
    // No email or age needed
};
```

### Omit<T, K>

Creates a type without the specified properties (opposite of Pick).

```typescript
// Everything except id
type NewUser = Omit<User, "id">;
// Same as: { name: string; email: string; age: number }

// Useful for create functions where ID is auto-generated
function createUser(data: NewUser): User {
    return { id: generateId(), ...data };
}
```

### Record<K, V>

Creates an object type with keys of type K and values of type V.

```typescript
// Object with string keys and number values
type StringToNumber = Record<string, number>;

const ages: StringToNumber = {
    john: 30,
    jane: 25,
    bob: 40
};

// Object with specific keys
type Role = "admin" | "user" | "guest";
type RolePermissions = Record<Role, string[]>;

const permissions: RolePermissions = {
    admin: ["read", "write", "delete"],
    user: ["read", "write"],
    guest: ["read"]
};
```

### Extract<T, U> and Exclude<T, U>

Filter union types.

```typescript
type AllTypes = string | number | boolean | null | undefined;

// Keep only types assignable to string | number
type Primitive = Extract<AllTypes, string | number>;
// Result: string | number

// Remove string and number
type NonPrimitive = Exclude<AllTypes, string | number>;
// Result: boolean | null | undefined
```

### NonNullable<T>

Removes null and undefined from a type.

```typescript
type MaybeString = string | null | undefined;
type DefinitelyString = NonNullable<MaybeString>;
// Result: string
```

### ReturnType<T> and Parameters<T>

Extract return type or parameter types from functions.

```typescript
function createUser(name: string, age: number): User {
    return { id: 1, name, email: "", age };
}

// Get the return type
type CreateUserReturn = ReturnType<typeof createUser>;
// Result: User

// Get the parameter types as a tuple
type CreateUserParams = Parameters<typeof createUser>;
// Result: [name: string, age: number]
```

### Awaited<T>

Gets the type a Promise resolves to.

```typescript
type PromiseUser = Promise<User>;
type ResolvedUser = Awaited<PromiseUser>;
// Result: User

// Works with nested promises too
type NestedPromise = Promise<Promise<string>>;
type Resolved = Awaited<NestedPromise>;
// Result: string
```

---

## 16. Modules & Namespaces

### ES Modules (Standard)

Modern TypeScript uses ES modules, just like modern JavaScript.

```typescript
// math.ts - Exporting
export const PI = 3.14159;

export function add(a: number, b: number): number {
    return a + b;
}

export function subtract(a: number, b: number): number {
    return a - b;
}

// Default export (one per file)
export default class Calculator {
    // ...
}

// main.ts - Importing
import Calculator, { PI, add, subtract } from "./math";
import * as math from "./math";  // Import all as namespace
import { add as sum } from "./math";  // Rename import

// Type-only imports (removed at compile time)
import type { User } from "./types";
import { type User, createUser } from "./user";
```

### Exporting Types

```typescript
// types.ts
export interface User {
    id: number;
    name: string;
}

export type Status = "active" | "inactive";

// Can export types and values from same file
export function createUser(name: string): User {
    return { id: Date.now(), name };
}
```

### Re-exporting

```typescript
// index.ts - Barrel file (combines exports)
export { User, Status } from "./types";
export { createUser, updateUser } from "./user";
export { default as UserService } from "./UserService";

// Now consumers can import from one place:
import { User, createUser, UserService } from "./user-module";
```

### Namespaces (Legacy)

Namespaces were TypeScript's original module system. They're still used in some codebases and declaration files.

```typescript
// Using namespace (less common today)
namespace Validation {
    export interface StringValidator {
        isValid(s: string): boolean;
    }
    
    export class EmailValidator implements StringValidator {
        isValid(s: string): boolean {
            return s.includes("@");
        }
    }
}

// Usage
const validator = new Validation.EmailValidator();
validator.isValid("test@example.com");

// Modern alternative: just use modules
// validation.ts
export interface StringValidator {
    isValid(s: string): boolean;
}

export class EmailValidator implements StringValidator {
    isValid(s: string): boolean {
        return s.includes("@");
    }
}
```

---

## 17. Declaration Files

Declaration files (`.d.ts`) describe the types for JavaScript libraries that don't have built-in TypeScript support.

### Understanding Declaration Files

```typescript
// When you import a JavaScript library without types,
// TypeScript doesn't know what types it exports.

// Declaration files solve this by describing the types:
// jquery.d.ts
declare const $: JQueryStatic;

interface JQueryStatic {
    (selector: string): JQuery;
    ajax(settings: AjaxSettings): Promise<any>;
}

interface JQuery {
    html(content: string): JQuery;
    css(property: string, value: string): JQuery;
    click(handler: () => void): JQuery;
}
```

### Using DefinitelyTyped

Most popular libraries have community-maintained types in the DefinitelyTyped repository.

```bash
# Install types for a library
npm install --save-dev @types/lodash
npm install --save-dev @types/node
npm install --save-dev @types/express

# Then just import - types are automatic
import _ from "lodash";  # TypeScript knows all lodash types
```

### Creating Your Own Declaration Files

```typescript
// For a local JavaScript file (legacy.js)
// Create legacy.d.ts

// Declare module types
declare module "legacy" {
    export function doSomething(input: string): number;
    export const VERSION: string;
}

// For global variables
declare const API_KEY: string;
declare function legacyFunction(data: any): void;

// For extending existing types
declare global {
    interface Window {
        myApp: {
            version: string;
            init(): void;
        };
    }
}
```

### Module Augmentation

Add types to existing modules:

```typescript
// Extend Express Request type
import { Request } from "express";

declare module "express" {
    interface Request {
        user?: {
            id: string;
            email: string;
        };
    }
}

// Now you can use request.user in your Express handlers
```

---

## 18. Advanced Types

### Mapped Types

Create new types by transforming each property of an existing type.

```typescript
// Make all properties optional (this is how Partial works internally)
type MyPartial<T> = {
    [P in keyof T]?: T[P];
};

// Make all properties readonly
type MyReadonly<T> = {
    readonly [P in keyof T]: T[P];
};

// Make all properties nullable
type Nullable<T> = {
    [P in keyof T]: T[P] | null;
};

// Transform property names
type Getters<T> = {
    [P in keyof T as `get${Capitalize<string & P>}`]: () => T[P];
};

interface User {
    name: string;
    age: number;
}

type UserGetters = Getters<User>;
// { getName: () => string; getAge: () => number }
```

### Conditional Types

Types that depend on a condition.

```typescript
// Basic conditional type
type IsString<T> = T extends string ? true : false;

type A = IsString<string>;   // true
type B = IsString<number>;   // false

// Practical example: Unwrap promises
type Unwrap<T> = T extends Promise<infer U> ? U : T;

type A = Unwrap<Promise<string>>;  // string
type B = Unwrap<number>;           // number

// Extract array element type
type ElementType<T> = T extends (infer E)[] ? E : never;

type A = ElementType<string[]>;  // string
type B = ElementType<number[]>;  // number

// Distributive conditional types
type ToArray<T> = T extends any ? T[] : never;
type A = ToArray<string | number>;  // string[] | number[]
```

### Template Literal Types

Create string types from patterns.

```typescript
// Basic template literal type
type Greeting = `Hello, ${string}!`;
const g1: Greeting = "Hello, World!";  // ✅
const g2: Greeting = "Hi, World!";     // ❌

// Combining with unions
type Color = "red" | "blue" | "green";
type Size = "small" | "medium" | "large";
type ColoredSize = `${Color}-${Size}`;
// "red-small" | "red-medium" | "red-large" | "blue-small" | ...

// Practical: CSS property names
type CSSProperty = 
    | "margin-top" | "margin-right" | "margin-bottom" | "margin-left"
    | "padding-top" | "padding-right" | "padding-bottom" | "padding-left";

// With utility types
type UppercaseColor = Uppercase<Color>;    // "RED" | "BLUE" | "GREEN"
type CapitalizedColor = Capitalize<Color>; // "Red" | "Blue" | "Green"
```

### Indexed Access Types

Access types of properties using indexing.

```typescript
interface User {
    id: number;
    name: string;
    address: {
        street: string;
        city: string;
    };
}

// Get type of specific property
type UserName = User["name"];  // string
type UserId = User["id"];      // number

// Get type of nested property
type City = User["address"]["city"];  // string

// Get union of all property types
type UserPropertyTypes = User[keyof User];
// number | string | { street: string; city: string }

// Get array element type
type StringArrayElement = string[][number];  // string
```

### infer Keyword

Extract types from within other types.

```typescript
// Extract return type of a function
type GetReturnType<T> = T extends (...args: any[]) => infer R ? R : never;

type A = GetReturnType<() => string>;           // string
type B = GetReturnType<(x: number) => boolean>; // boolean

// Extract first element of tuple
type First<T extends any[]> = T extends [infer F, ...any[]] ? F : never;

type A = First<[string, number, boolean]>;  // string
type B = First<[number]>;                    // number

// Extract promise type
type UnwrapPromise<T> = T extends Promise<infer U> ? U : T;

// Extract array type
type Flatten<T> = T extends Array<infer Item> ? Item : T;
```

---

## 19. Best Practices

### DO's ✅

```typescript
// 1. Use strict mode in tsconfig.json
{
    "compilerOptions": {
        "strict": true
    }
}

// 2. Prefer 'unknown' over 'any' when type is truly unknown
function processInput(input: unknown) {
    if (typeof input === "string") {
        // Now it's safe
    }
}

// 3. Use const assertions for literal types
const config = {
    mode: "development"
} as const;

// 4. Use union types instead of enums when possible
type Status = "pending" | "active" | "inactive";

// 5. Use interface for objects that might be extended
interface User {
    name: string;
}

interface Admin extends User {
    permissions: string[];
}

// 6. Use type for unions, primitives, and tuples
type ID = string | number;
type Coordinate = [number, number];

// 7. Return type inference is usually fine
function add(a: number, b: number) {
    return a + b;  // Return type is inferred
}

// 8. Use readonly for data that shouldn't change
interface Config {
    readonly apiKey: string;
    readonly baseUrl: string;
}

// 9. Use discriminated unions for complex state
type State = 
    | { status: "loading" }
    | { status: "success"; data: User }
    | { status: "error"; error: string };

// 10. Prefer explicit function parameter types
function greet(name: string) {  // Always type parameters
    return `Hello, ${name}`;
}
```

### DON'Ts ❌

```typescript
// 1. Don't use 'any' without good reason
function bad(x: any) {}  // Loses all type safety

// 2. Don't use assertions to lie about types
const user = {} as User;  // user.name is actually undefined!

// 3. Don't ignore TypeScript errors
// @ts-ignore
somethingWrong();  // Don't do this

// 4. Don't over-type inferred values
const name: string = "John";  // Unnecessary, TypeScript infers this

// 5. Don't use non-null assertion (!) carelessly
const element = document.getElementById("id")!;  // Might crash

// 6. Don't mutate function parameters
function bad(user: User) {
    user.name = "Changed";  // Unexpected mutation
}

// Better: return new object
function good(user: User): User {
    return { ...user, name: "Changed" };
}

// 7. Don't export 'any' from modules
export function getData(): any { }  // Makes consumers unsafe

// 8. Don't use Object or {} as types
function bad(obj: Object) { }   // Too generic
function bad2(obj: {}) { }      // Almost anything passes

// Better: Be specific
function good(obj: Record<string, unknown>) { }
```

---

## 20. Common Interview Questions

### 1. What's the difference between `interface` and `type`?

```typescript
// Interface: For objects, can be extended and merged
interface User {
    name: string;
}
interface User {  // Declaration merging
    age: number;
}
// User now has both name and age

// Type: For unions, primitives, tuples, and computed types
type ID = string | number;
type Coordinate = [number, number];
type ReadonlyUser = Readonly<User>;

// Key differences:
// - Interfaces can merge, types cannot
// - Types can create unions, interfaces cannot
// - Both can extend each other
// - Use interface for public API, type for internal/complex types
```

### 2. What is a generic and when would you use one?

```typescript
// Generic: A type placeholder that gets filled in when used
// Use when you want a function/class to work with multiple types

// Without generics - need separate functions
function identityString(x: string): string { return x; }
function identityNumber(x: number): number { return x; }

// With generics - one function works for all types
function identity<T>(x: T): T {
    return x;
}

identity("hello");  // T = string
identity(42);       // T = number

// Common use cases:
// - Arrays: T[]
// - API responses: Response<T>
// - Data structures: Map<K, V>
```

### 3. Explain type narrowing

```typescript
// Type narrowing: Refining a broad type to a more specific one

function process(value: string | number) {
    // Type is string | number
    
    if (typeof value === "string") {
        // Type narrowed to string
        value.toUpperCase();
    } else {
        // Type narrowed to number
        value.toFixed(2);
    }
}

// Narrowing methods:
// - typeof: primitives
// - instanceof: classes
// - in: property existence
// - Truthiness checks
// - Discriminated unions
// - Type guards (custom functions)
```

### 4. What's the difference between `any` and `unknown`?

```typescript
// any: Disables type checking completely
let anything: any = "hello";
anything.foo.bar();  // No error, but might crash!

// unknown: Type-safe alternative, requires checks before use
let something: unknown = "hello";
// something.toUpperCase();  // Error! Must check type first

if (typeof something === "string") {
    something.toUpperCase();  // Now it's safe
}

// Rule: Prefer unknown over any when type is truly unknown
```

### 5. How do utility types work?

```typescript
// Utility types transform existing types

interface User {
    id: number;
    name: string;
    email: string;
}

Partial<User>   // All properties optional
Required<User>  // All properties required
Readonly<User>  // All properties readonly
Pick<User, "id" | "name">  // Only id and name
Omit<User, "id">           // Everything except id
Record<string, User>       // { [key: string]: User }

// They're implemented with mapped types:
type Partial<T> = {
    [P in keyof T]?: T[P];
};
```

### 6. What is declaration merging?

```typescript
// Interfaces with the same name are automatically merged
interface Box {
    height: number;
}

interface Box {
    width: number;
}

// Box now has both height and width
const box: Box = { height: 5, width: 10 };

// Types cannot be merged (error if redeclared)
type Point = { x: number };
// type Point = { y: number };  // Error!

// Useful for: Extending third-party types
declare module "express" {
    interface Request {
        user?: User;  // Add user to all requests
    }
}
```

### 7. Explain the `infer` keyword

```typescript
// infer creates a type variable within a conditional type

// Extract return type
type ReturnType<T> = T extends (...args: any[]) => infer R ? R : never;

// Extract promise value
type Awaited<T> = T extends Promise<infer U> ? U : T;

// Extract array element
type ElementType<T> = T extends (infer E)[] ? E : never;

type A = ReturnType<() => string>;     // string
type B = Awaited<Promise<number>>;     // number
type C = ElementType<boolean[]>;       // boolean
```

### 8. What are conditional types?

```typescript
// Types that depend on a condition
type Check<T> = T extends string ? "string" : "not string";

type A = Check<string>;   // "string"
type B = Check<number>;   // "not string"

// Distributive over unions
type ToArray<T> = T extends any ? T[] : never;
type C = ToArray<string | number>;  // string[] | number[]

// Practical: Filter union types
type OnlyStrings<T> = T extends string ? T : never;
type D = OnlyStrings<"a" | 1 | "b" | 2>;  // "a" | "b"
```

---

## 21. Exercises & Solutions

### Exercise 1: Basic Types

```typescript
// Create a function that takes a user object and returns a greeting
// User should have: name (required), age (optional), isAdmin (optional)

// Solution
interface User {
    name: string;
    age?: number;
    isAdmin?: boolean;
}

function greet(user: User): string {
    let greeting = `Hello, ${user.name}!`;
    
    if (user.age !== undefined) {
        greeting += ` You are ${user.age} years old.`;
    }
    
    if (user.isAdmin) {
        greeting += " You have admin privileges.";
    }
    
    return greeting;
}

console.log(greet({ name: "John" }));
console.log(greet({ name: "Jane", age: 30 }));
console.log(greet({ name: "Admin", isAdmin: true }));
```

### Exercise 2: Generic Function

```typescript
// Create a generic function that takes an array and a property name,
// and returns an array of that property's values

// Solution
function pluck<T, K extends keyof T>(items: T[], key: K): T[K][] {
    return items.map(item => item[key]);
}

const users = [
    { id: 1, name: "John", age: 30 },
    { id: 2, name: "Jane", age: 25 },
    { id: 3, name: "Bob", age: 40 }
];

const names = pluck(users, "name");  // string[]
const ages = pluck(users, "age");    // number[]
console.log(names);  // ["John", "Jane", "Bob"]
console.log(ages);   // [30, 25, 40]
```

### Exercise 3: Discriminated Union

```typescript
// Create a type for different API responses: loading, success, error
// Write a function to handle each case

// Solution
type ApiResponse<T> = 
    | { status: "loading" }
    | { status: "success"; data: T }
    | { status: "error"; error: string };

function handleResponse<T>(response: ApiResponse<T>): string {
    switch (response.status) {
        case "loading":
            return "Loading...";
        case "success":
            return `Data: ${JSON.stringify(response.data)}`;
        case "error":
            return `Error: ${response.error}`;
    }
}

const loading: ApiResponse<string> = { status: "loading" };
const success: ApiResponse<string> = { status: "success", data: "Hello" };
const error: ApiResponse<string> = { status: "error", error: "Not found" };

console.log(handleResponse(loading));  // "Loading..."
console.log(handleResponse(success));  // "Data: "Hello""
console.log(handleResponse(error));    // "Error: Not found"
```

### Exercise 4: Mapped Type

```typescript
// Create a utility type that makes all properties of an object
// have a getter method instead of direct access

// Solution
type Getters<T> = {
    [K in keyof T as `get${Capitalize<string & K>}`]: () => T[K];
};

interface Person {
    name: string;
    age: number;
    email: string;
}

type PersonGetters = Getters<Person>;
// {
//     getName: () => string;
//     getAge: () => number;
//     getEmail: () => string;
// }

// Implementation
function createGetters<T extends object>(obj: T): Getters<T> {
    const getters = {} as Getters<T>;
    
    for (const key in obj) {
        const getterName = `get${key.charAt(0).toUpperCase()}${key.slice(1)}` as keyof Getters<T>;
        (getters as any)[getterName] = () => obj[key];
    }
    
    return getters;
}

const person = { name: "John", age: 30, email: "john@example.com" };
const personGetters = createGetters(person);
console.log(personGetters.getName());   // "John"
console.log(personGetters.getAge());    // 30
console.log(personGetters.getEmail());  // "john@example.com"
```

### Exercise 5: Type Guard

```typescript
// Create a type guard function to check if an object is a specific type

// Solution
interface Cat {
    meow(): void;
    purr(): void;
}

interface Dog {
    bark(): void;
    fetch(): void;
}

type Pet = Cat | Dog;

// Type guard function
function isCat(pet: Pet): pet is Cat {
    return "meow" in pet;
}

function isDog(pet: Pet): pet is Dog {
    return "bark" in pet;
}

function handlePet(pet: Pet) {
    if (isCat(pet)) {
        pet.meow();
        pet.purr();
    } else {
        pet.bark();
        pet.fetch();
    }
}
```

### Exercise 6: Async Function with Proper Types

```typescript
// Create a typed fetch wrapper

// Solution
interface ApiError {
    code: number;
    message: string;
}

type Result<T> = 
    | { success: true; data: T }
    | { success: false; error: ApiError };

async function fetchJson<T>(url: string): Promise<Result<T>> {
    try {
        const response = await fetch(url);
        
        if (!response.ok) {
            return {
                success: false,
                error: {
                    code: response.status,
                    message: response.statusText
                }
            };
        }
        
        const data: T = await response.json();
        return { success: true, data };
    } catch (e) {
        return {
            success: false,
            error: {
                code: 0,
                message: e instanceof Error ? e.message : "Unknown error"
            }
        };
    }
}

// Usage
interface User {
    id: number;
    name: string;
}

async function getUser(id: number) {
    const result = await fetchJson<User>(`/api/users/${id}`);
    
    if (result.success) {
        console.log(result.data.name);  // TypeScript knows data exists
    } else {
        console.error(result.error.message);  // TypeScript knows error exists
    }
}
```

---

## Quick Reference Cheat Sheet

```typescript
// BASIC TYPES
let str: string = "hello";
let num: number = 42;
let bool: boolean = true;
let arr: number[] = [1, 2, 3];
let tuple: [string, number] = ["age", 30];
let obj: { name: string } = { name: "John" };

// SPECIAL TYPES
let any: any = "anything";       // Avoid!
let unknown: unknown = "safer";  // Check before use
let never: never;                // Never returns
function noReturn(): void {}     // No return value

// UNION & INTERSECTION
type StringOrNumber = string | number;
type Combined = TypeA & TypeB;

// INTERFACE
interface User {
    readonly id: number;
    name: string;
    age?: number;
}

// TYPE ALIAS
type Status = "active" | "inactive";
type Callback = (data: string) => void;

// GENERICS
function identity<T>(value: T): T { return value; }
interface Box<T> { value: T; }
type Result<T, E> = { data: T } | { error: E };

// UTILITY TYPES
Partial<T>       // All optional
Required<T>      // All required
Readonly<T>      // All readonly
Pick<T, K>       // Keep only K properties
Omit<T, K>       // Remove K properties
Record<K, V>     // Object with K keys, V values
ReturnType<F>    // Function return type
Parameters<F>    // Function parameters

// TYPE NARROWING
if (typeof x === "string") { }
if (x instanceof Date) { }
if ("property" in obj) { }
function isType(x: any): x is Type { }

// CLASS
class MyClass {
    constructor(
        public name: string,
        private secret: string,
        readonly id: number
    ) {}
    
    get computed() { return this.name; }
    static helper() { }
}

// ASSERTIONS
const el = document.getElementById("id") as HTMLInputElement;
const config = { mode: "dev" } as const;
value!  // Non-null assertion (careful!)
```

---

## Next Steps

1. **Practice**: Rewrite existing JavaScript projects in TypeScript
2. **Explore**: TypeScript with React, Node.js, or your framework of choice
3. **Read**: Official TypeScript Handbook at typescriptlang.org
4. **Configure**: Experiment with tsconfig.json options
5. **Contribute**: Use TypeScript in open source projects

**Remember**: TypeScript is JavaScript with superpowers. Every JavaScript developer can benefit from learning it! 🚀
