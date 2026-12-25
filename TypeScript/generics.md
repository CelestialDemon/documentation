# Generics

[generics.ts](./generics.ts) demonstrates reusable types, functions, interfaces, and classes. A generic type parameter such as `T` represents a type chosen when the definition is used. This preserves relationships between inputs and outputs while allowing reuse.

## Generic type aliases

```ts
type Box<T> = { value: T };
type Identity<T> = (arg: T) => T;
type PairFunction<T, U> = (first: T, second: U) => [T, U];

const box: Box<string> = { value: "Hello" };
const identityNumber: Identity<number> = value => value;
const pair: PairFunction<number, string> = (first, second) => [first, second];

identityNumber(42); // number
pair(1, "one");   // [number, string]
```

`Identity<number>` specializes the alias for numbers. Multiple parameters, such as `T` and `U`, represent independently chosen types; they can also be the same type.

## Generic functions and inference

A generic function can choose a new type argument on every call. TypeScript can often infer it from the input:

```ts
function identity<T>(value: T): T {
    return value;
}

const name = identity("Alice");
const count = identity<number>(42); // Explicit type argument.

function repeat<T>(value: T, count: number): T[] {
    return Array<T>(count).fill(value);
}

repeat("hi", 3); // ["hi", "hi", "hi"], typed string[].
repeat(10, 2);   // [10, 10], typed number[].
```

Unlike an `any` input and output, the shared `T` preserves the input's type in the result. For `repeat`, the caller must supply a valid array length; annotating `count` as `number` does not enforce a nonnegative integer at runtime.

`fill` repeats the same value, so repeated objects share a reference:

```ts
const entries = repeat({ score: 0 }, 2);
entries[0]!.score = 5;
console.log(entries[1]!.score); // 5: both elements refer to the same object.

const independent = Array.from({ length: 2 }, () => ({ score: 0 }));
```

The `!` assertions here tell TypeScript those array elements exist; they add no runtime check. `Array.from` calls the factory for each element, creating separate objects.

## Generic interfaces and classes

```ts
interface ErrorDetails<Message, Code> {
    message: Message;
    code: Code;
}

class AppError<Message, Code> implements ErrorDetails<Message, Code> {
    constructor(public message: Message, public code: Code) {}

    showError(): void {
        console.error(`Error: ${this.message}, Code: ${this.code}`);
    }
}

const error = new AppError<string, number>("Not found", 404);
error.showError();
```

The class carries the chosen types into its fields. Descriptive parameter names can be clearer than `T` and `U`. This example models an error record; it does not inherit from JavaScript's built-in `Error` class.

## Built-in generic collections

```ts
const labels = new Map<number, string>();
labels.set(1, "one");
const label = labels.get(1); // string | undefined: the key might be absent.

const uniqueNumbers = new Set<number>([1, 1, 2]);
uniqueNumbers.size; // 2
uniqueNumbers.has(2); // true
```

`Map<K, V>` uses separate key and value types, while `Set<T>` uses one member type. Their generic arguments describe allowed values without changing the collections' runtime behavior.

## Promises

`Promise<T>` describes an asynchronous operation whose successful result is a `T`.

```ts
const answer: Promise<number> = new Promise(resolve => {
    setTimeout(() => resolve(42), 1000);
});

answer.then(value => {
    console.log(value.toFixed(0)); // value is number.
});

async function getAnswer(): Promise<number> {
    return await answer;
}
```

Awaiting a `Promise<number>` produces a number if it fulfills. Its type argument describes the success value, not the rejection reason; the operation may still fail.

## Constraints with extends

A constraint limits which types a caller can supply while preserving the specific input type:

```ts
function echoWithLength<T extends { length: number }>(value: T): T {
    console.log(value.length);
    return value;
}

echoWithLength("hello"); // string has length.
echoWithLength([1, 2]);  // arrays have length.
// echoWithLength(42);   // Type error: number has no length property.
```

Here `extends` means “must be assignable to this shape”; it does not mean class inheritance.

Constraints can also relate two type parameters:

```ts
function getProperty<T, K extends keyof T>(object: T, key: K): T[K] {
    return object[key];
}

const person = { name: "Alice", age: 30 };
const age = getProperty(person, "age"); // number
// getProperty(person, "email"); // Type error: not a key of person.
```

## Conditional return types

The source combines a constraint with a conditional type:

```ts
type ConditionalResult<T extends string | number> =
    T extends string ? string : number;

function echoIfString<T extends string | number>(value: T): ConditionalResult<T> {
    return value as ConditionalResult<T>;
}

const text = echoIfString("hello"); // string
const number = echoIfString(42);    // number
```

The constraint only allows strings and numbers. The conditional maps string inputs to `string` and numeric inputs to `number`, widening literal inputs. For `string | number`, this conditional distributes over the union and produces `string | number`.

The assertion is needed in this implementation because TypeScript does not generally resolve a conditional return type from checks on a generic value. An assertion asks the compiler to trust you; it does not prove the implementation correct or convert the value. For simply returning an input unchanged, `identity<T>(value: T): T` is clearer and also preserves literal types.
