# TypeScript --- Declaration Files, `declare`, Compile Time & Runtime

> **Core mental model:** TypeScript checks the *type-level contract*
> before execution. JavaScript provides and executes the *runtime
> implementation*. A `.d.ts` file describes an API; it does not
> implement it.

## 1. Compile time vs. runtime

**Compile time** is when TypeScript analyzes source code, checks types,
and (when configured to emit) generates JavaScript.

**Runtime** is when a JavaScript engine (such as Node.js or a browser)
actually executes the JavaScript.

``` ts
// app.ts
const name: string = "John";
function greet(name: string): string {
    return `Hello ${name}`;
}
console.log(greet(name));
```

After TypeScript compilation, the emitted JavaScript may look like:

``` js
const name = "John";
function greet(name) {
    return `Hello ${name}`;
}
console.log(greet(name));
```

-   **Compile time:** Check that `greet` receives a `string`, check
    return types, remove type annotations during emission.
-   **Runtime:** Initialize `name`, call `greet`, create the returned
    string, print it.
-   Type annotations are erased: they are **not runtime validators**.
-   **Important nuance:** TypeScript can still emit JavaScript despite
    type errors unless options such as `noEmitOnError` prevent it.

### Error contrast

``` ts
function multiply(a: number, b: number) {
    return a * b;
}
multiply("5", 10); // Compile-time type error
```

``` ts
declare function multiply(a: number, b: number): number;
multiply(5, 10); // Type-checks, but ReferenceError at runtime if no function exists
```

**Takeaway:** TypeScript accepting code does not guarantee its
JavaScript dependencies or declared globals actually exist.

## 2. What `declare` means

`declare` introduces an **ambient declaration**: a description of
something expected to be supplied elsewhere at runtime.

``` ts
declare const API_URL: string;
declare function greet(name: string): void;
declare class User {
    name: string;
    constructor(name: string);
}
```

These declarations:

1.  Tell TypeScript the names and types of expected entities.
2.  Provide compile-time checking and editor autocomplete.
3.  **Do not create** variables, functions, or classes in JavaScript.
4.  **Do not guarantee** the runtime implementation exists or matches
    the declaration.

Say **"is expected to exist at runtime"**, not "will be created by
`declare`."

`declare` and `export` are independent:

-   `declare`: ambient/type-only description.
-   `export`: makes a name available to consumers of a module.

## 3. What a `.d.ts` file is

A **declaration file** (`.d.ts`) describes types and API signatures
without providing executable implementations. It is particularly useful
when TypeScript code consumes a JavaScript library.

``` ts
// multiply.d.ts
export declare function multiply(a: number, b: number): number;
```

Within `.d.ts` files, declarations are ambient by nature, so this is
also valid:

``` ts
export function multiply(a: number, b: number): number;
```

Both describe the same exported callable API; neither supplies a
function body.

A declaration file can contain exported functions, classes, interfaces,
type aliases, overloads, and more. Its declarations are for type
checking, not runtime execution.

## 4. Your three-file example

Your uploaded files demonstrate the separation of responsibilities.

### `multiply.js` --- implementation

``` js
// JavaScript library that supplies actual functions
export function multiply(a, b) {
    return a * b;
}

export function sum(a, b) {
    return a + b;
}

export function substract(a, b) {
    return a - b;
}
```

These functions are **real JavaScript runtime values**.

### `multiply.d.ts` --- contract

``` ts
export declare function multiply(a: number, b: number): number;
export declare function sum(a: number, b: number): number;
export declare function substract(a: number, b: number): number;
```

TypeScript uses these signatures to check consumers. Note: `substract`
is the name used in your example; the conventional English spelling is
`subtract`. The exported names must match.

### `testing.ts` --- consumer

``` ts
import { multiply, sum, substract } from "./multiply";

const number1 = 5;
const number2 = 10;

console.log(multiply(number1, number2)); // 50
console.log(sum(number1, number2));      // 15
console.log(substract(number1, number2)); // -5
```

TypeScript infers `number1` and `number2` as `number`. No explicit
annotations are needed.

Try a type mismatch:

``` ts
const number1 = "5";
const number2 = 10;
multiply(number1, number2);
// Error: string is not assignable to number
```

### What happens, step by step?

1.  TypeScript resolves the import and finds the declaration signatures
    for the JavaScript module.
2.  TypeScript checks the argument and return types in `testing.ts`.
3.  TypeScript emits JavaScript (subject to compiler settings).
4.  The JavaScript runtime loads the **actual `multiply.js` module**.
5.  The runtime invokes the functions and prints their results.

**Critical limitation:** A `.d.ts` file does not prove that
`multiply.js` follows the contract. If the JS implementation returned a
string or performed the wrong operation, the declaration alone would not
catch that mismatch.

**Execution note:** Running the compiled code also requires a compatible
module configuration/runtime setup. Native Node.js ESM has its own
file-extension and package configuration rules; successful type checking
does not automatically guarantee that module loading succeeds.

## 5. `declare` without `export`

The meaning depends on whether the declaration file is a **global
script** or a **module**.

### A global declaration file

``` ts
// globals.d.ts — no top-level import or export
declare const API_URL: string;
declare function greet(name: string): void;
```

These names are visible globally to TypeScript files in the project that
include this declaration file. They still need real runtime definitions.

### A declaration module

``` ts
// types.d.ts
export declare function greet(): void;
declare const SECRET_KEY: string;
```

Because there is a top-level `export`, this file is a module:

-   `greet` is exported and importable.
-   `SECRET_KEY` is local to that module's declarations.
-   `SECRET_KEY` is **not** automatically global.

### Explicit global augmentation from a module

``` ts
// globals.d.ts
export {};

declare global {
    const API_URL: string;
    interface Window {
        appVersion: string;
    }
}
```

`export {}` makes the file a module; `declare global` explicitly
introduces global declarations.

## 6. Same-name functions and module boundaries

Two independent modules may export functions with the same name:

``` ts
// moduleA.ts
export function greet() { return "A"; }

// moduleB.ts
export function greet() { return "B"; }
```

Import them under different local names:

``` ts
import { greet as greetA } from "./moduleA";
import { greet as greetB } from "./moduleB";
```

The names are scoped to their respective modules. Importing both into
the same scope under the identical local name produces a
duplicate-binding error.

### Function overloads are different

Multiple *signatures* for one function are allowed:

``` ts
export function greet(value: string): string;
export function greet(value: number): string;
export function greet(value: string | number): string {
    return `Hello ${value}`;
}
```

The corresponding `.d.ts` can contain both overload signatures:

``` ts
export declare function greet(value: string): string;
export declare function greet(value: number): string;
```

There is **one implementation** at runtime. Two separate function bodies
with the same name in the same TypeScript module are not valid overload
implementations.

## 7. Connections to classes, prototypes, and decorators

The distinction matches what you studied earlier:

  Operation                                                 Stage
  --------------------------------------------------------- --------------
  TypeScript checks `user.name` is a `string`               Compile time
  TypeScript checks a call against a `.d.ts` signature      Compile time
  `new User()` creates an instance                          Runtime
  A method is looked up through the prototype chain         Runtime
  A JavaScript decorator executes during class evaluation   Runtime
  A function from `multiply.js` is called                   Runtime

A `.d.ts` describes the **shape of an API**, not the underlying
JavaScript objects or execution behavior.

## 8. Common mistakes

  -----------------------------------------------------------------------
  Mistake                             Correct understanding
  ----------------------------------- -----------------------------------
  "`declare` creates a function."     It only describes an expected
                                      function.

  "A `.d.ts` guarantees runtime       It provides a type contract, not
  correctness."                       runtime verification.

  "`declare` always requires          Global ambient declarations can
  `export`."                          exist without exports.

  "Same-name exports always           Different modules have separate
  conflict."                          scopes.

  "A `.d.ts` is compiled into a       It has no executable
  runtime implementation."            implementation.

  "`const x = 5` needs `: number`."   TypeScript infers the number type.

  "TypeScript type errors always stop Emission depends on compiler
  JS emission."                       settings.
  -----------------------------------------------------------------------

## 9. Final mental model

``` text
multiply.d.ts  ── describes types ──┐
                                    ├── TypeScript checks testing.ts
testing.ts     ── imports API ──────┘
                                      |
                                      v
                               Emitted JavaScript
                                      |
                                      v
multiply.js    ── real functions --> JavaScript runtime
```

Remember these four statements:

1.  **Compile time = TypeScript checks code and may emit JavaScript.**
2.  **Runtime = JavaScript actually executes.**
3.  **`declare` = "Trust this type-level description; implementation is
    elsewhere."**
4.  **`.d.ts` = a declaration-only API contract, especially useful for
    JavaScript libraries.**

### Next topics

Study **ambient modules (`declare module`)**, **`@types` packages**,
**automatic declaration generation (`declaration: true`)**, and **module
resolution** before moving to compiler targets such as `target`, `lib`,
and `module`.
