# Apollo Level 2 Web Dev - Assignment 1 (B8A1)
## Problem Solving with TypeScript & OOP

This repository contains the completed solutions for Batch 8 Assignment 1 (B8A1), demonstrating core TypeScript concepts and Object-Oriented Programming (OOP) including basic types, optional and default parameters, readonly tuples, rest parameters with generics, interfaces, type narrowing, class inheritance with access modifiers, and asynchronous promises.

---

## Repository Structure

```text
├── solutions.ts
├── type-vs-interface.md
├── type-narrowing.md
└── README.md
```

---

## Solved Problems Overview (`solutions.ts`)

All required problem implementations are housed inside `solutions.ts` with explicit parameter and return types:

1. **`multiplyValue(value, multiplier?)`**: Multiplies a value by an optional multiplier (defaults to 2 if omitted), correctly handling `0`.
2. **`processInput(input)`**: Accepts a union of `string | number | boolean` and leverages `typeof` type narrowing to return formatted lowercase strings, multiplied numbers, or `"Active"`/`"Inactive"`.
3. **`formatCoordinate(coordinate)`**: Accepts a `readonly [number, number, string]` tuple and returns the exact formatted coordinate string: `"Location: [locationName] ([latitude], [longitude])"`.
4. **`concatenateArrays(...arrays)`**: A generic function utilizing rest parameters (`...arrays: T[][]`) to merge multiple arrays of type `T` into a single combined array.
5. **`getPopularCourses(courses, minStudents)`**: Filters an array of `Course` interface objects based on `isPublished: true` and `students >= minStudents` without mutating the source array.
6. **`pluckValues(items, key)`**: A generic function utilizing `<T, K extends keyof T>` to safely pluck values of key `K` from an array of objects `items`.
7. **`Employee` & `Manager` Classes**: Implements OOP inheritance where `Employee` encapsulates `protected name` and `private baseSalary` with `getDetails()`, and `Manager` adds `private department` with `getRoleInfo()`.
8. **`validateAgeAsync(age)`**: An async function returning `Promise<string>` that resolves `"Access Granted"` after 1000 ms if age $\ge$ 18, or rejects immediately with `new Error("Access Denied: Must be 18 or older")`.

---

## Technical Blog Posts

- **Blog 1:** [Understanding Type Aliases vs Interfaces in TypeScript](./type-vs-interface.md)  
  *Covers core differences, declaration merging, extensibility, and when to choose one over the other.*
- **Blog 2:** [Mastering Type Narrowing in TypeScript](./type-narrowing.md)  
  *Explains type narrowing with practical code examples using `typeof`, `instanceof`, and the `in` operator.*

---

## How to Run & Verify

1. Install dependencies:
   ```bash
   npm install
   ```
2. Type check the TypeScript solution:
   ```bash
   npx tsc --noEmit solutions.ts
   ```
