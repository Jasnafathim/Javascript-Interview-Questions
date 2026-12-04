
<a id="top"></a>

# JavaScript Interview Questions and Answers

A collection of important JavaScript interview questions and answers.

## Table of Contents

### ES6

| No. | Interview Questions |
|:---:|---|
| 1 | [What is ES6?](#1-what-is-es6) |
| 2 | [What happens if two objects have the same property name?](#2-what-happens-if-two-objects-have-the-same-property-name) |
| 3 | [Is Object.assign() a deep copy?](#3-is-objectassign-a-deep-copy) |
| 4 | [What is the output of the Object.assign() example?](#4-what-is-the-output-of-the-objectassign-example) |
| 5 | [What is the output of array destructuring?](#5-what-is-the-output-of-array-destructuring) |
| 6 | [What is the output when skipping an array element?](#6-what-is-the-output-when-skipping-an-array-element) |
| 7 | [What does the rest operator do here?](#7-what-does-the-rest-operator-do-here) |
| 8 | [What is the output of the rest operator example?](#8-what-is-the-output-of-the-rest-operator-example) |
| 9 | [What is the output of swapping two variables?](#9-what-is-the-output-of-swapping-two-variables) |

---

# Answers

## ES6

### 1. What is ES6?

ES6 stands for ECMAScript 6. ES6 is a major update to JavaScript released in 2015. It introduced many new features that make JavaScript code easier to write, understand and maintain.

[⬆️ Back to Questions](#top)

### 2. What happens if two objects have the same property name?

Later source properties overwrite earlier matching properties.

[⬆️ Back to Questions](#top)

### 3. Is Object.assign() a deep copy?

No, it is a shallow copy. Nested objects are still shared by reference.

[⬆️ Back to Questions](#top)

### 4. What is the output of the Object.assign() example?

```javascript
const a = { name: "Ali" };
const b = Object.assign({}, a);
b.name = "Emily";
console.log(a.name);
```

**Output:**
```javascript
Ali
```

The top-level property is copied to a separate object.

[⬆️ Back to Questions](#top)

### 5. What is the output of array destructuring?

```javascript
const nums = [10, 20, 30];
const [a, b] = nums;
console.log(b);
```

**Output:**
```javascript
20
```

b receives the second array value, 20.

[⬆️ Back to Questions](#top)

### 6. What is the output when skipping an array element?

```javascript
const fruits = ["Apple", "Mango", "Orange"];
const [a, , c] = fruits;
console.log(c);
```

**Output:**
```javascript
Orange
```

The second value is skipped, and c receives Orange.

[⬆️ Back to Questions](#top)

### 7. What does the rest operator do here?

```javascript
const nums = [1, 2, 3, 4];
const [a, ...b] = nums;
```

The rest operator collects all remaining elements into an array.

[⬆️ Back to Questions](#top)

### 8. What is the output of the rest operator example?

```javascript
const nums = [1, 2, 3, 4];
const [a, ...b] = nums;
console.log(b);
```

**Output:**
```javascript
[2, 3, 4]
```

The rest operator collects all remaining elements into an array.

[⬆️ Back to Questions](#top)

### 9. What is the output of swapping two variables?

```javascript
let a = 5;
let b = 10;
[a, b] = [b, a];
console.log(a);
```

**Output:**
```javascript
10
```

The values are swapped, so a becomes 10.

[⬆️ Back to Questions](#top)
