# Mastering Type Narrowing in TypeScript

## Introduction
In TypeScript, variables often belong to union types representing diverse data formats. Calling type-specific methods directly on a union triggers compiler errors. Type narrowing solves this issue. It is the control-flow process where TypeScript refines a broad type into a specific subtype during runtime.

## Narrowing with typeof
The `typeof` operator is the simplest way to inspect primitive values, including strings, numbers, and booleans. Inside conditional branches, TypeScript narrows the variable to the confirmed primitive type:

```typescript
function formatValue(input: string | number): string {
  if (typeof input === "string") {
    return input.trim().toLowerCase();
  }
  return (input * 10).toString();
}
```
This check prevents runtime errors when executing string or number methods.

## Narrowing with instanceof
The `instanceof` guard checks an object prototype chain against a class constructor. It is valuable when handling custom classes or error hierarchies:

```typescript
class CustomError extends Error {
  statusCode: number = 400;
}

function handleFailure(error: unknown): string {
  if (error instanceof CustomError) {
    return `Error ${error.statusCode}: ${error.message}`;
  }
  return "An unexpected error occurred.";
}
```
TypeScript safely exposes `statusCode` exclusively inside the matched branch.

## Narrowing with the in Operator
When working with object unions lacking class constructors, the `in` operator provides property validation:

```typescript
interface Admin {
  permissions: string[];
}
interface Guest {
  role: string;
}

function verifyPermission(user: Admin | Guest): boolean {
  if ("permissions" in user) {
    return user.permissions.includes("write");
  }
  return false;
}
```
Testing for `"permissions"` confirms the shape is `Admin` without unsafe casting. It accurately distinguishes between polymorphic object shapes.

## Conclusion
Type narrowing bridges static compile-time declarations with dynamic JavaScript execution. By combining `typeof`, `instanceof`, and the `in` operator, developers eliminate unsafe casting. This guarantees robust error handling and maintainable TypeScript applications.
