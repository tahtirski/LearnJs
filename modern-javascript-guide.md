# Modern JavaScript: Compact Interview-Ready Guide

> **Goal**: Master modern JavaScript in hours, not weeks. This guide covers everything you need for interviews and real-world development.

---

## Table of Contents
1. [Variables & Data Types](#1-variables--data-types)
2. [Operators & Type Coercion](#2-operators--type-coercion)
3. [Functions](#3-functions)
4. [Arrays & Array Methods](#4-arrays--array-methods)
5. [Objects](#5-objects)
6. [Destructuring](#6-destructuring)
7. [Spread & Rest Operators](#7-spread--rest-operators)
8. [Template Literals](#8-template-literals)
9. [Classes & OOP](#9-classes--oop)
10. [Closures & Scope](#10-closures--scope)
11. [this Keyword](#11-this-keyword)
12. [Prototypes & Inheritance](#12-prototypes--inheritance)
13. [Asynchronous JavaScript](#13-asynchronous-javascript)
14. [Modules](#14-modules)
15. [Error Handling](#15-error-handling)
16. [DOM Manipulation](#16-dom-manipulation)
17. [Event Handling](#17-event-handling)
18. [Modern ES6+ Features](#18-modern-es6-features)
19. [Common Interview Questions](#19-common-interview-questions)
20. [Practice Exercises](#20-practice-exercises)

---

## 1. Variables & Data Types

### Variable Declarations

```javascript
// ❌ OLD WAY - avoid
var name = "John";  // Function-scoped, hoisted, can be redeclared

// ✅ MODERN WAY
let age = 25;           // Block-scoped, can be reassigned
const PI = 3.14159;     // Block-scoped, cannot be reassigned

// const with objects/arrays - reference is constant, content is mutable
const user = { name: "John" };
user.name = "Jane";     // ✅ Works - modifying property
// user = {};           // ❌ Error - can't reassign reference
```

### Data Types

```javascript
// PRIMITIVE TYPES (immutable, stored by value)
let str = "Hello";              // String
let num = 42;                   // Number (integers and floats)
let big = 9007199254740991n;    // BigInt (ES2020)
let bool = true;                // Boolean
let undef = undefined;          // Undefined
let empty = null;               // Null
let sym = Symbol("id");         // Symbol (unique identifier)

// REFERENCE TYPES (mutable, stored by reference)
let arr = [1, 2, 3];            // Array
let obj = { key: "value" };     // Object
let func = function() {};       // Function

// Type checking
typeof "hello"      // "string"
typeof 42           // "number"
typeof true         // "boolean"
typeof undefined    // "undefined"
typeof null         // "object" ⚠️ (historical bug)
typeof Symbol()     // "symbol"
typeof {}           // "object"
typeof []           // "object" ⚠️ (use Array.isArray())
typeof function(){} // "function"

Array.isArray([1,2,3]);  // true - proper array check
```

### 🎯 Interview Tip: `var` vs `let` vs `const`

| Feature | var | let | const |
|---------|-----|-----|-------|
| Scope | Function | Block | Block |
| Hoisting | Yes (undefined) | Yes (TDZ) | Yes (TDZ) |
| Redeclare | Yes | No | No |
| Reassign | Yes | Yes | No |

**TDZ (Temporal Dead Zone)**: `let` and `const` are hoisted but not initialized until declaration line.

```javascript
console.log(x); // undefined (var is hoisted)
var x = 5;

console.log(y); // ReferenceError: Cannot access 'y' before initialization
let y = 5;
```

---

## 2. Operators & Type Coercion

### Comparison Operators

```javascript
// == (loose equality) - performs type coercion
5 == "5"        // true
0 == false      // true
null == undefined // true

// === (strict equality) - no type coercion ✅ ALWAYS USE THIS
5 === "5"       // false
0 === false     // false
null === undefined // false
```

### Truthy & Falsy Values

```javascript
// FALSY VALUES (6 total)
false, 0, -0, "", null, undefined, NaN

// TRUTHY - everything else, including:
"0", "false", [], {}, function(){}

// Practical usage
if (username) {
    // runs if username is truthy
}

// Convert to boolean
Boolean("hello")  // true
!!"hello"         // true (double negation trick)
```

### Nullish Coalescing (??) vs OR (||)

```javascript
// || returns first truthy value
0 || "default"        // "default" (0 is falsy)
"" || "default"       // "default" (empty string is falsy)

// ?? returns first defined value (not null/undefined)
0 ?? "default"        // 0 ✅
"" ?? "default"       // "" ✅
null ?? "default"     // "default"
undefined ?? "default" // "default"
```

### Optional Chaining (?.)

```javascript
const user = { address: { city: "NYC" } };

// Old way
const city = user && user.address && user.address.city;

// Modern way
const city = user?.address?.city;  // "NYC"
const zip = user?.address?.zip;    // undefined (no error)

// With methods
user.getName?.();  // calls if exists, undefined if not

// With arrays
const first = arr?.[0];
```

---

## 3. Functions

### Function Declarations vs Expressions

```javascript
// Function Declaration - hoisted
function greet(name) {
    return `Hello, ${name}!`;
}

// Function Expression - not hoisted
const greet = function(name) {
    return `Hello, ${name}!`;
};

// Arrow Function (ES6) - concise, no own 'this'
const greet = (name) => `Hello, ${name}!`;

// Arrow function variations
const double = x => x * 2;              // Single param: no parens needed
const add = (a, b) => a + b;            // Multiple params: parens required
const log = () => console.log("Hi");    // No params: empty parens
const complex = (a, b) => {             // Multiple statements: braces + return
    const sum = a + b;
    return sum * 2;
};
```

### Default Parameters

```javascript
function greet(name = "Guest", greeting = "Hello") {
    return `${greeting}, ${name}!`;
}

greet();              // "Hello, Guest!"
greet("John");        // "Hello, John!"
greet("John", "Hi");  // "Hi, John!"
```

### Higher-Order Functions

```javascript
// Function that takes function as argument
function operate(a, b, operation) {
    return operation(a, b);
}

operate(5, 3, (x, y) => x + y);  // 8
operate(5, 3, (x, y) => x * y);  // 15

// Function that returns function
function multiplier(factor) {
    return (number) => number * factor;
}

const double = multiplier(2);
const triple = multiplier(3);
double(5);  // 10
triple(5);  // 15
```

### IIFE (Immediately Invoked Function Expression)

```javascript
// Creates private scope
(function() {
    const private = "I'm private";
    console.log(private);
})();

// Arrow function IIFE
(() => {
    console.log("Runs immediately");
})();
```

---

## 4. Arrays & Array Methods

### Creating Arrays

```javascript
const arr = [1, 2, 3];
const arr2 = new Array(5);     // [empty × 5]
const arr3 = Array.from("abc"); // ["a", "b", "c"]
const arr4 = Array.of(1, 2, 3); // [1, 2, 3]
```

### Essential Array Methods (Memorize These!)

```javascript
const numbers = [1, 2, 3, 4, 5];

// 🔄 TRANSFORMING (returns new array)
// map - transform each element
numbers.map(n => n * 2);           // [2, 4, 6, 8, 10]

// filter - keep elements that pass test
numbers.filter(n => n > 2);        // [3, 4, 5]

// reduce - reduce to single value
numbers.reduce((acc, n) => acc + n, 0);  // 15

// 🔍 SEARCHING
// find - first element matching condition
numbers.find(n => n > 3);          // 4

// findIndex - index of first match
numbers.findIndex(n => n > 3);     // 3

// includes - check if exists
numbers.includes(3);               // true

// indexOf - find index
numbers.indexOf(3);                // 2

// some - at least one passes
numbers.some(n => n > 4);          // true

// every - all pass
numbers.every(n => n > 0);         // true

// 📝 MUTATING (modifies original array)
// push/pop - add/remove from end
numbers.push(6);                   // returns length: 6
numbers.pop();                     // returns removed: 6

// unshift/shift - add/remove from start
numbers.unshift(0);                // returns length: 6
numbers.shift();                   // returns removed: 0

// splice - remove/insert at index
numbers.splice(2, 1);              // removes 1 element at index 2
numbers.splice(2, 0, "new");       // inserts at index 2

// sort - sorts in place (⚠️ converts to string by default)
numbers.sort((a, b) => a - b);     // ascending
numbers.sort((a, b) => b - a);     // descending

// reverse - reverses in place
numbers.reverse();

// 📋 NON-MUTATING COPIES
// slice - extract portion
numbers.slice(1, 3);               // [2, 3] (index 1 to 2)
numbers.slice(-2);                 // last 2 elements

// concat - merge arrays
[1, 2].concat([3, 4]);            // [1, 2, 3, 4]

// flat - flatten nested arrays
[[1, 2], [3, 4]].flat();          // [1, 2, 3, 4]
[1, [2, [3]]].flat(2);            // [1, 2, 3] (depth 2)

// flatMap - map then flatten
[1, 2].flatMap(n => [n, n * 2]);  // [1, 2, 2, 4]

// 🔗 ITERATION
// forEach - loop (no return value)
numbers.forEach((n, index) => console.log(n, index));

// join - array to string
[1, 2, 3].join("-");              // "1-2-3"
```

### Chaining Array Methods

```javascript
const users = [
    { name: "John", age: 25, active: true },
    { name: "Jane", age: 30, active: false },
    { name: "Bob", age: 20, active: true }
];

// Get names of active users over 21, sorted alphabetically
const result = users
    .filter(user => user.active && user.age > 21)
    .map(user => user.name)
    .sort();
// ["John"]
```

---

## 5. Objects

### Creating Objects

```javascript
// Object literal
const person = {
    name: "John",
    age: 30,
    greet() {  // Method shorthand (ES6)
        return `Hi, I'm ${this.name}`;
    }
};

// Property shorthand (ES6)
const name = "John";
const age = 30;
const person = { name, age };  // { name: "John", age: 30 }

// Computed property names
const key = "dynamicKey";
const obj = {
    [key]: "value",
    [`${key}_2`]: "value2"
};
// { dynamicKey: "value", dynamicKey_2: "value2" }
```

### Accessing Properties

```javascript
const user = { name: "John", "favorite-color": "blue" };

// Dot notation
user.name;           // "John"

// Bracket notation (required for special characters)
user["favorite-color"];  // "blue"
user["name"];            // "John"

// Dynamic access
const prop = "name";
user[prop];              // "John"
```

### Object Methods

```javascript
const obj = { a: 1, b: 2, c: 3 };

// Keys, values, entries
Object.keys(obj);     // ["a", "b", "c"]
Object.values(obj);   // [1, 2, 3]
Object.entries(obj);  // [["a", 1], ["b", 2], ["c", 3]]

// From entries (reverse)
Object.fromEntries([["a", 1], ["b", 2]]);  // { a: 1, b: 2 }

// Merge/copy objects
const merged = Object.assign({}, obj, { d: 4 });
const copy = { ...obj };  // Spread operator (preferred)

// Freeze & seal
Object.freeze(obj);  // Can't add, remove, or modify
Object.seal(obj);    // Can modify, can't add or remove

// Check properties
obj.hasOwnProperty("a");  // true
"a" in obj;               // true (includes inherited)
Object.hasOwn(obj, "a");  // true (ES2022, preferred)
```

### Iterating Objects

```javascript
const user = { name: "John", age: 30 };

// for...in loop
for (const key in user) {
    console.log(key, user[key]);
}

// Object.entries with destructuring
for (const [key, value] of Object.entries(user)) {
    console.log(key, value);
}

// Using forEach
Object.keys(user).forEach(key => {
    console.log(key, user[key]);
});
```

---

## 6. Destructuring

### Array Destructuring

```javascript
const colors = ["red", "green", "blue"];

// Basic
const [first, second, third] = colors;
// first = "red", second = "green", third = "blue"

// Skip elements
const [, , blue] = colors;  // blue = "blue"

// Rest pattern
const [primary, ...rest] = colors;
// primary = "red", rest = ["green", "blue"]

// Default values
const [a, b, c, d = "yellow"] = colors;
// d = "yellow"

// Swapping variables
let x = 1, y = 2;
[x, y] = [y, x];  // x = 2, y = 1
```

### Object Destructuring

```javascript
const user = { name: "John", age: 30, city: "NYC" };

// Basic
const { name, age } = user;

// Rename variables
const { name: userName, age: userAge } = user;

// Default values
const { name, country = "USA" } = user;

// Rest pattern
const { name, ...rest } = user;  // rest = { age: 30, city: "NYC" }

// Nested destructuring
const data = { 
    user: { 
        profile: { name: "John" } 
    } 
};
const { user: { profile: { name } } } = data;
```

### Function Parameter Destructuring

```javascript
// Object parameter
function greet({ name, age = 18 }) {
    return `${name} is ${age}`;
}
greet({ name: "John", age: 30 });

// Array parameter
function getFirst([first]) {
    return first;
}
getFirst([1, 2, 3]);  // 1

// With defaults for the whole object
function greet({ name = "Guest" } = {}) {
    return `Hello, ${name}`;
}
greet();  // "Hello, Guest"
```

---

## 7. Spread & Rest Operators

### Spread Operator (...) - Expands

```javascript
// Arrays
const arr1 = [1, 2, 3];
const arr2 = [4, 5, 6];
const combined = [...arr1, ...arr2];    // [1, 2, 3, 4, 5, 6]
const copy = [...arr1];                  // [1, 2, 3]
const withMore = [0, ...arr1, 4];       // [0, 1, 2, 3, 4]

// Objects
const obj1 = { a: 1, b: 2 };
const obj2 = { c: 3, d: 4 };
const merged = { ...obj1, ...obj2 };    // { a: 1, b: 2, c: 3, d: 4 }
const updated = { ...obj1, b: 10 };     // { a: 1, b: 10 }

// Function calls
const nums = [1, 2, 3];
Math.max(...nums);  // 3

// Convert string to array
[..."hello"];  // ["h", "e", "l", "l", "o"]
```

### Rest Operator (...) - Collects

```javascript
// Function parameters
function sum(...numbers) {
    return numbers.reduce((a, b) => a + b, 0);
}
sum(1, 2, 3, 4);  // 10

// With regular parameters
function log(first, second, ...rest) {
    console.log(first);   // 1
    console.log(second);  // 2
    console.log(rest);    // [3, 4, 5]
}
log(1, 2, 3, 4, 5);
```

---

## 8. Template Literals

```javascript
const name = "John";
const age = 30;

// Basic interpolation
const greeting = `Hello, ${name}!`;

// Expressions
const info = `${name} is ${age} years old and will be ${age + 10} in 10 years.`;

// Multi-line strings
const html = `
    <div class="user">
        <h1>${name}</h1>
        <p>Age: ${age}</p>
    </div>
`;

// Tagged templates (advanced)
function highlight(strings, ...values) {
    return strings.reduce((result, str, i) => {
        return `${result}${str}<mark>${values[i] || ""}</mark>`;
    }, "");
}
const text = highlight`Hello ${name}, you are ${age}!`;
// "Hello <mark>John</mark>, you are <mark>30</mark>!"
```

---

## 9. Classes & OOP

### Class Syntax

```javascript
class Person {
    // Private field (ES2022)
    #ssn;
    
    // Static property
    static species = "Homo sapiens";
    
    // Constructor
    constructor(name, age) {
        this.name = name;      // Public property
        this.age = age;
        this.#ssn = "hidden";  // Private property
    }
    
    // Instance method
    greet() {
        return `Hi, I'm ${this.name}`;
    }
    
    // Getter
    get birthYear() {
        return new Date().getFullYear() - this.age;
    }
    
    // Setter
    set birthYear(year) {
        this.age = new Date().getFullYear() - year;
    }
    
    // Private method (ES2022)
    #privateMethod() {
        return this.#ssn;
    }
    
    // Static method
    static create(name) {
        return new Person(name, 0);
    }
}

// Usage
const john = new Person("John", 30);
john.greet();           // "Hi, I'm John"
john.birthYear;         // 1996 (getter)
john.birthYear = 1990;  // (setter)
Person.species;         // "Homo sapiens"
Person.create("Baby");  // new Person
```

### Inheritance

```javascript
class Animal {
    constructor(name) {
        this.name = name;
    }
    
    speak() {
        return `${this.name} makes a sound`;
    }
}

class Dog extends Animal {
    constructor(name, breed) {
        super(name);  // MUST call super() first
        this.breed = breed;
    }
    
    // Override parent method
    speak() {
        return `${this.name} barks`;
    }
    
    // Call parent method
    speakLouder() {
        return super.speak() + "!!!";
    }
}

const dog = new Dog("Rex", "German Shepherd");
dog.speak();  // "Rex barks"
dog instanceof Dog;     // true
dog instanceof Animal;  // true
```

---

## 10. Closures & Scope

### Scope Types

```javascript
// Global scope
const globalVar = "I'm global";

function outer() {
    // Function scope
    const outerVar = "I'm in outer";
    
    if (true) {
        // Block scope
        const blockVar = "I'm in block";
        let alsoBlock = "Me too";
        var notBlock = "I'm function scoped!";  // ⚠️ var ignores block
    }
    
    function inner() {
        // Nested scope - has access to outer scopes
        console.log(globalVar);  // ✅
        console.log(outerVar);   // ✅
        // console.log(blockVar); // ❌ ReferenceError
    }
}
```

### Closures - Functions Remember Their Scope

```javascript
function createCounter() {
    let count = 0;  // Private variable
    
    return {
        increment() { return ++count; },
        decrement() { return --count; },
        getCount() { return count; }
    };
}

const counter = createCounter();
counter.increment();  // 1
counter.increment();  // 2
counter.getCount();   // 2
// count is not accessible directly - it's private!

// Practical example: Event handlers
function setupButton(buttonId) {
    let clicks = 0;
    
    document.getElementById(buttonId).addEventListener("click", () => {
        clicks++;  // Closure remembers 'clicks'
        console.log(`Clicked ${clicks} times`);
    });
}

// Common interview question: Loop closure problem
// ❌ Problem with var
for (var i = 0; i < 3; i++) {
    setTimeout(() => console.log(i), 100);
}
// Prints: 3, 3, 3 (all reference same i)

// ✅ Solution with let (block scoped)
for (let i = 0; i < 3; i++) {
    setTimeout(() => console.log(i), 100);
}
// Prints: 0, 1, 2
```

---

## 11. this Keyword

### `this` Context Rules

```javascript
// 1. Global context
console.log(this);  // window (browser) or global (Node)

// 2. Object method - this = object
const obj = {
    name: "Object",
    getName() {
        return this.name;  // "Object"
    }
};

// 3. Arrow functions - this = lexical (from outer scope)
const obj2 = {
    name: "Object",
    getName: () => {
        return this.name;  // undefined! Arrow uses outer this
    },
    getNameDelayed() {
        setTimeout(() => {
            console.log(this.name);  // "Object" ✅ Arrow preserves this
        }, 100);
    }
};

// 4. Constructor/Class - this = new instance
function Person(name) {
    this.name = name;
}

// 5. Event handlers - this = element (unless arrow function)
button.addEventListener("click", function() {
    console.log(this);  // button element
});
button.addEventListener("click", () => {
    console.log(this);  // outer this (probably window)
});
```

### Explicit Binding: call, apply, bind

```javascript
function greet(greeting, punctuation) {
    return `${greeting}, ${this.name}${punctuation}`;
}

const person = { name: "John" };

// call - invoke with this + individual args
greet.call(person, "Hello", "!");  // "Hello, John!"

// apply - invoke with this + args array
greet.apply(person, ["Hi", "?"]);  // "Hi, John?"

// bind - return new function with bound this
const boundGreet = greet.bind(person);
boundGreet("Hey", ".");  // "Hey, John."

const boundWithArgs = greet.bind(person, "Yo");
boundWithArgs("!!");  // "Yo, John!!"
```

---

## 12. Prototypes & Inheritance

### Prototype Chain

```javascript
// Every object has a prototype
const obj = {};
console.log(obj.__proto__ === Object.prototype);  // true

// Arrays inherit from Array.prototype
const arr = [];
arr.__proto__ === Array.prototype;           // true
arr.__proto__.__proto__ === Object.prototype; // true

// How property lookup works
// obj.property → obj.__proto__ → obj.__proto__.__proto__ → null
```

### Prototypal Inheritance

```javascript
// Constructor function pattern
function Animal(name) {
    this.name = name;
}

Animal.prototype.speak = function() {
    return `${this.name} makes a sound`;
};

function Dog(name, breed) {
    Animal.call(this, name);  // Call parent constructor
    this.breed = breed;
}

// Set up inheritance
Dog.prototype = Object.create(Animal.prototype);
Dog.prototype.constructor = Dog;

Dog.prototype.speak = function() {
    return `${this.name} barks`;
};

// Modern alternative: Object.create
const animalProto = {
    speak() {
        return `${this.name} makes a sound`;
    }
};

const dog = Object.create(animalProto);
dog.name = "Rex";
dog.speak();  // "Rex makes a sound"
```

### 🎯 Interview Tip: Class vs Prototype

```javascript
// Classes are syntactic sugar over prototypes
class Person {
    constructor(name) {
        this.name = name;
    }
    greet() {
        return `Hi, I'm ${this.name}`;
    }
}

// Is equivalent to:
function Person(name) {
    this.name = name;
}
Person.prototype.greet = function() {
    return `Hi, I'm ${this.name}`;
};
```

---

## 13. Asynchronous JavaScript

### Callbacks (Old Way)

```javascript
function fetchData(callback) {
    setTimeout(() => {
        callback(null, "Data loaded");
    }, 1000);
}

fetchData((error, data) => {
    if (error) {
        console.error(error);
        return;
    }
    console.log(data);
});

// Callback hell ❌
getData((data) => {
    processData(data, (processed) => {
        saveData(processed, (saved) => {
            notify(saved, () => {
                // Deeply nested...
            });
        });
    });
});
```

### Promises

```javascript
// Creating a Promise
const promise = new Promise((resolve, reject) => {
    const success = true;
    
    setTimeout(() => {
        if (success) {
            resolve("Success!");
        } else {
            reject(new Error("Failed!"));
        }
    }, 1000);
});

// Using Promises
promise
    .then(result => {
        console.log(result);  // "Success!"
        return "Next step";
    })
    .then(next => {
        console.log(next);    // "Next step"
    })
    .catch(error => {
        console.error(error);
    })
    .finally(() => {
        console.log("Always runs");
    });

// Promise static methods
Promise.all([p1, p2, p3])      // Wait for all, fail if any fails
Promise.allSettled([p1, p2])   // Wait for all, return all results
Promise.race([p1, p2])         // First to settle wins
Promise.any([p1, p2])          // First to fulfill wins
Promise.resolve(value)          // Create resolved promise
Promise.reject(error)           // Create rejected promise
```

### Async/Await (Modern Way) ✅

```javascript
// async function always returns a Promise
async function fetchUser(id) {
    try {
        const response = await fetch(`/api/users/${id}`);
        
        if (!response.ok) {
            throw new Error("User not found");
        }
        
        const user = await response.json();
        return user;
    } catch (error) {
        console.error("Error:", error.message);
        throw error;  // Re-throw to let caller handle
    }
}

// Using async function
async function main() {
    const user = await fetchUser(1);
    console.log(user);
}
main();

// Parallel execution
async function fetchAll() {
    // Sequential ❌ (slow)
    const user = await fetchUser(1);
    const posts = await fetchPosts(1);
    
    // Parallel ✅ (fast)
    const [user, posts] = await Promise.all([
        fetchUser(1),
        fetchPosts(1)
    ]);
}

// Arrow function with async
const fetchData = async () => {
    const data = await getData();
    return data;
};

// Async in array methods
const userIds = [1, 2, 3];

// Sequential processing
for (const id of userIds) {
    await processUser(id);  // One at a time
}

// Parallel processing
await Promise.all(userIds.map(id => processUser(id)));
```

### Event Loop & Microtasks

```javascript
console.log("1");                           // Sync

setTimeout(() => console.log("2"), 0);      // Macrotask

Promise.resolve().then(() => console.log("3")); // Microtask

console.log("4");                           // Sync

// Output: 1, 4, 3, 2
// Order: Sync → Microtasks → Macrotasks
```

---

## 14. Modules

### ES Modules (ESM) - Modern Standard

```javascript
// math.js - Named exports
export const PI = 3.14159;
export function add(a, b) {
    return a + b;
}
export function subtract(a, b) {
    return a - b;
}

// Default export (one per file)
export default class Calculator {
    // ...
}

// main.js - Importing
import Calculator, { PI, add, subtract } from "./math.js";
import * as math from "./math.js";  // Import all as namespace
import { add as sum } from "./math.js";  // Rename import

// Dynamic import (code splitting)
const module = await import("./heavy-module.js");
module.doSomething();

// Conditional import
if (condition) {
    const { feature } = await import("./feature.js");
}
```

### CommonJS (Node.js)

```javascript
// math.js
const PI = 3.14159;
function add(a, b) { return a + b; }

module.exports = { PI, add };
// or
exports.PI = PI;
exports.add = add;

// main.js
const { PI, add } = require("./math.js");
const math = require("./math.js");
```

---

## 15. Error Handling

```javascript
// Basic try-catch-finally
try {
    const data = JSON.parse(invalidJson);
    riskyOperation();
} catch (error) {
    console.error("Error:", error.message);
    console.error("Stack:", error.stack);
} finally {
    cleanup();  // Always runs
}

// Throwing errors
function divide(a, b) {
    if (b === 0) {
        throw new Error("Division by zero");
    }
    return a / b;
}

// Custom errors
class ValidationError extends Error {
    constructor(message, field) {
        super(message);
        this.name = "ValidationError";
        this.field = field;
    }
}

throw new ValidationError("Invalid email", "email");

// Error types
new Error("Generic error");
new TypeError("Type error");
new ReferenceError("Reference error");
new SyntaxError("Syntax error");
new RangeError("Range error");

// Async error handling
async function fetchData() {
    try {
        const response = await fetch(url);
        if (!response.ok) {
            throw new Error(`HTTP ${response.status}`);
        }
        return await response.json();
    } catch (error) {
        if (error instanceof TypeError) {
            // Network error
        } else {
            // Other error
        }
    }
}

// Promise error handling
fetch(url)
    .then(handleSuccess)
    .catch(handleError);  // Catches any error in chain
```

---

## 16. DOM Manipulation

### Selecting Elements

```javascript
// Single element
document.getElementById("myId");
document.querySelector(".class");        // First match
document.querySelector("#id .class");    // CSS selector

// Multiple elements (returns NodeList)
document.getElementsByClassName("class"); // Live collection
document.getElementsByTagName("div");     // Live collection
document.querySelectorAll(".class");      // Static NodeList

// Traversing
element.parentElement;
element.children;              // HTMLCollection
element.childNodes;            // NodeList (includes text)
element.firstElementChild;
element.lastElementChild;
element.nextElementSibling;
element.previousElementSibling;
element.closest(".ancestor");  // Closest matching ancestor
```

### Modifying Elements

```javascript
// Content
element.textContent = "Text only";     // Safer
element.innerHTML = "<b>HTML</b>";     // ⚠️ XSS risk
element.innerText = "Visible text";

// Attributes
element.getAttribute("href");
element.setAttribute("href", "/new");
element.removeAttribute("disabled");
element.hasAttribute("disabled");
element.dataset.userId;               // data-user-id attribute

// Classes
element.classList.add("active");
element.classList.remove("active");
element.classList.toggle("active");
element.classList.contains("active");
element.classList.replace("old", "new");
element.className = "class1 class2";  // Replace all

// Styles
element.style.color = "red";
element.style.backgroundColor = "blue";  // camelCase
element.style.cssText = "color: red; font-size: 16px;";
getComputedStyle(element).color;         // Get actual style
```

### Creating & Removing Elements

```javascript
// Create
const div = document.createElement("div");
div.textContent = "New element";
div.classList.add("box");

// Insert
parent.appendChild(child);              // Add at end
parent.insertBefore(new, reference);    // Before reference
parent.append(child1, child2, "text");  // Multiple at end
parent.prepend(child);                  // At beginning

// Modern insertion
element.insertAdjacentHTML("beforeend", "<p>HTML</p>");
element.insertAdjacentElement("afterbegin", newElement);
// Positions: beforebegin, afterbegin, beforeend, afterend

// Remove
element.remove();                  // Modern
parent.removeChild(child);         // Old way

// Replace
parent.replaceChild(newChild, oldChild);
oldElement.replaceWith(newElement);

// Clone
const clone = element.cloneNode(true);  // true = deep clone
```

---

## 17. Event Handling

### Adding Event Listeners

```javascript
// Modern way (can have multiple handlers)
element.addEventListener("click", handler);
element.addEventListener("click", handler, { 
    once: true,      // Remove after first call
    capture: true,   // Capture phase
    passive: true    // Performance optimization
});

// Remove listener
element.removeEventListener("click", handler);

// Inline (avoid ❌)
<button onclick="handleClick()">Click</button>
```

### Event Object

```javascript
element.addEventListener("click", (event) => {
    // Event properties
    event.type;           // "click"
    event.target;         // Clicked element
    event.currentTarget;  // Element with listener
    event.timeStamp;      // When event occurred
    
    // Mouse events
    event.clientX;        // X relative to viewport
    event.clientY;        // Y relative to viewport
    event.pageX;          // X relative to document
    event.button;         // Which mouse button
    
    // Keyboard events
    event.key;            // "Enter", "a", "Shift"
    event.code;           // "Enter", "KeyA", "ShiftLeft"
    event.altKey;         // Alt pressed?
    event.ctrlKey;        // Ctrl pressed?
    event.shiftKey;       // Shift pressed?
    
    // Control
    event.preventDefault();   // Stop default action
    event.stopPropagation();  // Stop bubbling
});
```

### Event Delegation

```javascript
// Instead of listeners on each item...
// Add one listener to parent
document.querySelector(".todo-list").addEventListener("click", (e) => {
    // Check which child was clicked
    if (e.target.matches(".delete-btn")) {
        e.target.closest(".todo-item").remove();
    }
    
    if (e.target.matches(".complete-btn")) {
        e.target.closest(".todo-item").classList.toggle("done");
    }
});

// Benefits:
// - Works for dynamically added elements
// - Better performance (fewer listeners)
// - Less memory usage
```

### Common Events

```javascript
// Mouse
"click", "dblclick", "mousedown", "mouseup", "mousemove", 
"mouseenter", "mouseleave", "mouseover", "mouseout"

// Keyboard
"keydown", "keyup", "keypress" (deprecated)

// Form
"submit", "input", "change", "focus", "blur"

// Window/Document
"load", "DOMContentLoaded", "resize", "scroll", "unload"

// Touch
"touchstart", "touchend", "touchmove"

// Drag & Drop
"dragstart", "drag", "dragend", "dragenter", "dragleave", "drop"
```

---

## 18. Modern ES6+ Features

### Symbol

```javascript
// Unique identifiers
const sym1 = Symbol("description");
const sym2 = Symbol("description");
sym1 === sym2;  // false (always unique)

// Use as object keys
const SECRET_KEY = Symbol("secret");
const obj = {
    [SECRET_KEY]: "hidden value",
    public: "visible"
};
Object.keys(obj);  // ["public"] - symbols not included
obj[SECRET_KEY];   // "hidden value"

// Well-known symbols
Symbol.iterator   // Make object iterable
Symbol.toStringTag  // Customize Object.prototype.toString
```

### Iterators & Generators

```javascript
// Iterator protocol
const iterable = {
    [Symbol.iterator]() {
        let i = 0;
        return {
            next() {
                if (i < 3) {
                    return { value: i++, done: false };
                }
                return { done: true };
            }
        };
    }
};

for (const val of iterable) {
    console.log(val);  // 0, 1, 2
}

// Generator function (easier way)
function* numberGenerator() {
    yield 1;
    yield 2;
    yield 3;
}

const gen = numberGenerator();
gen.next();  // { value: 1, done: false }
gen.next();  // { value: 2, done: false }
gen.next();  // { value: 3, done: false }
gen.next();  // { done: true }

// Practical: Infinite sequence
function* fibonacci() {
    let [a, b] = [0, 1];
    while (true) {
        yield a;
        [a, b] = [b, a + b];
    }
}
```

### Map & Set

```javascript
// Map - key-value pairs (any type as key)
const map = new Map();
map.set("key", "value");
map.set(objKey, "object as key");
map.get("key");        // "value"
map.has("key");        // true
map.delete("key");
map.size;              // number of entries
map.clear();

// Initialize with entries
const map = new Map([
    ["key1", "value1"],
    ["key2", "value2"]
]);

// Iterate
for (const [key, value] of map) {
    console.log(key, value);
}

// Set - unique values only
const set = new Set([1, 2, 3, 3, 3]);  // {1, 2, 3}
set.add(4);
set.has(2);      // true
set.delete(2);
set.size;        // 3

// Common use: Remove duplicates
const unique = [...new Set([1, 1, 2, 2, 3])];  // [1, 2, 3]
```

### WeakMap & WeakSet

```javascript
// WeakMap - keys must be objects, garbage collected
const cache = new WeakMap();
let obj = { data: "important" };
cache.set(obj, "cached value");
obj = null;  // Object can be garbage collected

// Use case: Private data
const privateData = new WeakMap();

class Person {
    constructor(name, secret) {
        this.name = name;
        privateData.set(this, { secret });
    }
    
    getSecret() {
        return privateData.get(this).secret;
    }
}
```

### Proxy & Reflect

```javascript
// Proxy - intercept object operations
const handler = {
    get(target, prop) {
        console.log(`Getting ${prop}`);
        return prop in target ? target[prop] : "default";
    },
    set(target, prop, value) {
        console.log(`Setting ${prop} = ${value}`);
        if (typeof value !== "string") {
            throw new TypeError("Only strings allowed");
        }
        target[prop] = value;
        return true;
    }
};

const proxy = new Proxy({}, handler);
proxy.name = "John";  // "Setting name = John"
proxy.name;           // "Getting name" → "John"
proxy.missing;        // "Getting missing" → "default"

// Reflect - default object operations
Reflect.get(obj, "prop");
Reflect.set(obj, "prop", value);
Reflect.has(obj, "prop");
Reflect.deleteProperty(obj, "prop");
```

### New Array Methods (ES2022+)

```javascript
// Array.at() - negative indexing
const arr = [1, 2, 3, 4, 5];
arr.at(-1);    // 5 (last element)
arr.at(-2);    // 4

// findLast, findLastIndex
[1, 2, 3, 4].findLast(n => n % 2 === 0);       // 4
[1, 2, 3, 4].findLastIndex(n => n % 2 === 0);  // 3

// toReversed, toSorted, toSpliced (non-mutating)
const sorted = arr.toSorted();        // New sorted array
const reversed = arr.toReversed();    // New reversed array
const spliced = arr.toSpliced(1, 2);  // New spliced array

// with() - immutable update at index
arr.with(0, 10);  // [10, 2, 3, 4, 5] (new array)
```

---

## 19. Common Interview Questions

### 1. What is the difference between == and ===?

```javascript
// == performs type coercion
5 == "5"    // true
0 == false  // true

// === checks type AND value
5 === "5"   // false
0 === false // false

// Always use === unless you have a specific reason for ==
```

### 2. Explain event bubbling and capturing

```javascript
// Event phases: Capturing → Target → Bubbling
// Default: Events bubble UP from target to ancestors

document.querySelector(".outer").addEventListener("click", () => {
    console.log("Outer");
});
document.querySelector(".inner").addEventListener("click", () => {
    console.log("Inner");
});
// Clicking inner: "Inner" → "Outer" (bubbling)

// Use capture phase:
element.addEventListener("click", handler, true);  // Capturing
element.addEventListener("click", handler, { capture: true });

// Stop propagation:
event.stopPropagation();
```

### 3. What is a closure?

```javascript
// A closure is a function that remembers its outer scope
function outer() {
    const secret = "I'm enclosed";
    
    return function inner() {
        return secret;  // inner has access to secret
    };
}

const fn = outer();
fn();  // "I'm enclosed" - still has access!
```

### 4. Explain hoisting

```javascript
// JavaScript moves declarations to top of scope
console.log(a);  // undefined (var is hoisted)
var a = 5;

console.log(b);  // ReferenceError (let is in TDZ)
let b = 5;

greet();  // Works! Function declarations are fully hoisted
function greet() { console.log("Hi"); }

greet2();  // TypeError: greet2 is not a function
var greet2 = function() { console.log("Hi"); };
```

### 5. What is the event loop?

```javascript
// JavaScript is single-threaded with an event loop

// Call Stack: Executes synchronous code
// Task Queue (Macrotasks): setTimeout, setInterval, I/O
// Microtask Queue: Promises, queueMicrotask, MutationObserver

console.log("1");                              // Call stack
setTimeout(() => console.log("2"), 0);         // Task queue
Promise.resolve().then(() => console.log("3")); // Microtask
console.log("4");                              // Call stack

// Output: 1, 4, 3, 2
// Microtasks run before macrotasks
```

### 6. Explain `this` keyword

```javascript
// 'this' depends on how function is called
const obj = {
    name: "Object",
    regular() { return this.name; },     // this = obj
    arrow: () => this.name,              // this = outer scope
};

function standalone() { return this; }
standalone();         // window (or undefined in strict mode)

new Constructor();    // this = new instance

func.call(obj);       // this = obj
func.apply(obj);      // this = obj
func.bind(obj)();     // this = obj
```

### 7. Debounce vs Throttle

```javascript
// Debounce: Wait for pause in calls
function debounce(fn, delay) {
    let timeoutId;
    return function(...args) {
        clearTimeout(timeoutId);
        timeoutId = setTimeout(() => fn.apply(this, args), delay);
    };
}

// Use: Search input (wait until user stops typing)
const debouncedSearch = debounce(search, 300);

// Throttle: Max one call per interval
function throttle(fn, limit) {
    let inThrottle;
    return function(...args) {
        if (!inThrottle) {
            fn.apply(this, args);
            inThrottle = true;
            setTimeout(() => inThrottle = false, limit);
        }
    };
}

// Use: Scroll handler (fire at most once per 100ms)
const throttledScroll = throttle(handleScroll, 100);
```

### 8. Deep vs Shallow Copy

```javascript
const original = { a: 1, nested: { b: 2 } };

// Shallow copy - nested objects share reference
const shallow1 = { ...original };
const shallow2 = Object.assign({}, original);

shallow1.nested.b = 99;
console.log(original.nested.b);  // 99 - both changed!

// Deep copy methods
const deep1 = JSON.parse(JSON.stringify(original)); // ⚠️ Loses functions, dates
const deep2 = structuredClone(original);  // ✅ Modern way (ES2022)

deep2.nested.b = 99;
console.log(original.nested.b);  // 2 - unchanged
```

### 9. Implement Promise.all

```javascript
function promiseAll(promises) {
    return new Promise((resolve, reject) => {
        const results = [];
        let completed = 0;
        
        promises.forEach((promise, index) => {
            Promise.resolve(promise)
                .then(value => {
                    results[index] = value;
                    completed++;
                    
                    if (completed === promises.length) {
                        resolve(results);
                    }
                })
                .catch(reject);
        });
        
        if (promises.length === 0) {
            resolve([]);
        }
    });
}
```

### 10. Memoization

```javascript
function memoize(fn) {
    const cache = new Map();
    
    return function(...args) {
        const key = JSON.stringify(args);
        
        if (cache.has(key)) {
            return cache.get(key);
        }
        
        const result = fn.apply(this, args);
        cache.set(key, result);
        return result;
    };
}

// Usage
const expensiveFunc = memoize((n) => {
    console.log("Computing...");
    return n * 2;
});

expensiveFunc(5);  // "Computing..." → 10
expensiveFunc(5);  // 10 (cached, no computation)
```

---

## 20. Practice Exercises

### Exercise 1: Array Manipulation
```javascript
// Given an array of numbers, return the sum of all positive numbers
const numbers = [1, -4, 7, 12, -9, 3, -2, 8];

// Solution
const sumPositive = numbers
    .filter(n => n > 0)
    .reduce((sum, n) => sum + n, 0);
// 31
```

### Exercise 2: Object Transformation
```javascript
// Convert array of objects to object keyed by id
const users = [
    { id: 1, name: "John" },
    { id: 2, name: "Jane" },
    { id: 3, name: "Bob" }
];

// Solution
const usersById = users.reduce((acc, user) => {
    acc[user.id] = user;
    return acc;
}, {});
// { 1: { id: 1, name: "John" }, ... }
```

### Exercise 3: Flatten Nested Array
```javascript
// Flatten deeply nested array
const nested = [1, [2, [3, [4, [5]]]]];

// Solutions
nested.flat(Infinity);  // [1, 2, 3, 4, 5]

// Custom implementation
function flatten(arr) {
    return arr.reduce((flat, item) => {
        return flat.concat(Array.isArray(item) ? flatten(item) : item);
    }, []);
}
```

### Exercise 4: Implement curry
```javascript
function curry(fn) {
    return function curried(...args) {
        if (args.length >= fn.length) {
            return fn.apply(this, args);
        }
        return function(...moreArgs) {
            return curried.apply(this, args.concat(moreArgs));
        };
    };
}

// Usage
const add = (a, b, c) => a + b + c;
const curriedAdd = curry(add);
curriedAdd(1)(2)(3);   // 6
curriedAdd(1, 2)(3);   // 6
curriedAdd(1)(2, 3);   // 6
```

### Exercise 5: Async Data Processing
```javascript
// Fetch user and their posts in parallel
async function getUserWithPosts(userId) {
    const [user, posts] = await Promise.all([
        fetch(`/api/users/${userId}`).then(r => r.json()),
        fetch(`/api/users/${userId}/posts`).then(r => r.json())
    ]);
    
    return { ...user, posts };
}
```

### Exercise 6: Event Emitter
```javascript
class EventEmitter {
    constructor() {
        this.events = {};
    }
    
    on(event, callback) {
        if (!this.events[event]) {
            this.events[event] = [];
        }
        this.events[event].push(callback);
        return this;
    }
    
    off(event, callback) {
        if (this.events[event]) {
            this.events[event] = this.events[event]
                .filter(cb => cb !== callback);
        }
        return this;
    }
    
    emit(event, ...args) {
        if (this.events[event]) {
            this.events[event].forEach(cb => cb(...args));
        }
        return this;
    }
    
    once(event, callback) {
        const wrapper = (...args) => {
            callback(...args);
            this.off(event, wrapper);
        };
        this.on(event, wrapper);
        return this;
    }
}
```

---

## Quick Reference Cheat Sheet

```javascript
// VARIABLES
const x = 1;           // Use for constants
let y = 2;             // Use for variables
// Avoid var

// STRINGS
`Hello ${name}`;       // Template literal
str.includes("x");     // Check substring
str.split(",");        // To array
arr.join(",");         // To string

// ARRAYS
arr.map(x => x * 2);        // Transform
arr.filter(x => x > 0);     // Filter
arr.reduce((a,b) => a+b);   // Reduce
arr.find(x => x > 0);       // Find first
arr.findIndex(x => x > 0);  // Find index
[...arr1, ...arr2];         // Merge

// OBJECTS
{ ...obj1, ...obj2 };       // Merge
Object.keys(obj);           // Get keys
Object.values(obj);         // Get values
Object.entries(obj);        // Get pairs
obj?.nested?.prop;          // Optional chaining
obj.prop ?? "default";      // Nullish coalescing

// DESTRUCTURING
const { a, b } = obj;       // Object
const [x, y] = arr;         // Array
const { a: renamed } = obj; // Rename

// FUNCTIONS
const fn = (x) => x * 2;    // Arrow
const fn = (x = 1) => x;    // Default param
const fn = (...args) => {}; // Rest params

// ASYNC
async function fn() {}      // Async function
await promise;              // Wait for promise
Promise.all([p1, p2]);      // Parallel

// CLASSES
class C extends Parent {
    constructor() { super(); }
    method() {}
    static staticMethod() {}
}

// DOM
document.querySelector(".x");
element.addEventListener("click", fn);
element.classList.add("x");
element.remove();
```

---

## Next Steps

1. **Practice**: Build small projects (todo app, quiz, calculator)
2. **Read MDN**: [developer.mozilla.org](https://developer.mozilla.org)
3. **Coding Challenges**: LeetCode, CodeWars, HackerRank
4. **Frameworks**: React, Vue, or Node.js once comfortable

**Remember**: The best way to learn is by building. Start coding today! 🚀
