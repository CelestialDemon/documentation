# TypeScript basics

This folder introduces value types, data structures, and typed functions. See [basicTypes.ts](./basicTypes.ts), [basicStructures.ts](./basicStructures.ts), and [basicFunctions.ts](./basicFunctions.ts).

## Values and type annotations

A type annotation after a variable name describes the values it can hold. TypeScript checks these types before execution; annotations do not validate external data at runtime.

```ts
let name: string = "Alice";
let age: number = 30;
let active: boolean = true;
let largeNumber: bigint = 123n;
let identifier: symbol = Symbol("id");
let empty: null = null;
let missing: undefined = undefined;

const greeting = `Hello, ${name}! Next year you will be ${age + 1}.`;
// TypeScript infers greeting as string.
```

Use lowercase `string`, `number`, `boolean`, `bigint`, and `symbol` for primitive values. The capitalized types used in some source examples, such as `String` and `Number`, describe wrapper objects and should generally be avoided for ordinary values. BigInt literals require an ES2020 or newer compilation target.

With `strictNullChecks` enabled, `null` and `undefined` need to be included explicitly when a value may be absent:

```ts
let selectedName: string | null = null;
selectedName = "Alice";
```

An object type describes specific properties. Lowercase `object` means a non-primitive value, but does not describe its fields; a concrete shape is usually more useful than `object` or capitalized `Object`.

```ts
const person: { name: string; age: number } = {
    name: "Alice",
    age: 30,
};
```

## Arrays and tuples

An array contains elements of a given type. A tuple additionally describes the expected positions and length.

```ts
const words: string[] = ["Hello", "World"];
const scores: Array<number> = [10, 20]; // Alternative array syntax.
const ageEntry: [string, number] = ["Age", 30];

words.push("TypeScript");
const [label, value] = ageEntry; // label: string; value: number
```

Use an array for a list of similar values and a tuple for a small ordered group with distinct roles. A tuple is not automatically immutable; use `readonly [string, number]` to prevent mutation through that reference.

## Sets and maps

`Set<T>` stores unique values of type `T`. `Map<K, V>` associates keys of type `K` with values of type `V`.

```ts
const numbers = new Set<number>([1, 2, 2, 3]);
numbers.add(4);
numbers.has(2); // true
numbers.size;   // 4: duplicates are not added.

const counts = new Map<string, number>([["apples", 3]]);
counts.set("oranges", 2);
const apples = counts.get("apples"); // number | undefined
const bananas = counts.get("bananas") ?? 0; // Default for a missing key.
```

## Weak collections

`WeakMap` and `WeakSet` let you associate information with objects without keeping those objects alive solely because they are in the collection. They are useful for object metadata and tracking. They cannot be iterated and do not expose a `size` property.

Use object keys and members for these examples, rather than the string wrapper types shown in the source:

```ts
const user = { name: "Alice" };

const metadata = new WeakMap<object, string>();
metadata.set(user, "Last seen today");
metadata.get(user); // "Last seen today"

const visited = new WeakSet<object>();
visited.add(user);
visited.has(user); // true
```

Primitive strings and numbers cannot be weak keys or weak members. WeakMap values, however, can be ordinary primitives, as the string value above shows.

## Functions

Parameters use `name: Type`; the annotation after the parameter list describes the return value.

```ts
function add(a: number, b: number): number {
    return a + b;
}

function greet(name: string, greeting?: string): string {
    return `${greeting ?? "Hello"}, ${name}!`;
}

function multiply(a: number, b: number = 2): number {
    return a * b;
}

add(2, 3);          // 5
greet("Alice");    // "Hello, Alice!"
multiply(4);       // 8
multiply(4, 3);    // 12
```

An optional parameter (`?`) can be omitted and may be `undefined` inside the function. A default parameter receives its default when omitted or explicitly passed `undefined`. Here `??` falls back only for `null` or `undefined`; the source's `||` also replaces an empty string.

A function that performs an action without returning a meaningful result can use `void`:

```ts
function showMessage(message: string): void {
    console.log(message);
}
```
