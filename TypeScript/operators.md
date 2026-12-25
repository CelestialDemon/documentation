# Type Operators and Type Narrowing

This folder covers operators that inspect, combine, or transform types, plus runtime checks that narrow values inside control flow. Type-level operators are erased when TypeScript compiles; runtime checks such as `typeof`, `in`, and `instanceof` inspect actual values.

See [operators.ts](./operators.ts) for the core operator examples, [typeNarrowing.ts](./typeNarrowing.ts) for runtime narrowing, [advancedTypeManipulation.ts](./advancedTypeManipulation.ts) for `infer` and `satisfies`, and [exercises.ts](./exercises.ts) for a progression of conditional-type exercises.

## Inspecting types

| Operation | What it does | Example |
| --- | --- | --- |
| `keyof T` | Produces a union of the keys of `T`. | `keyof { name: string; age: number }` is `"name" \| "age"`. |
| `T[K]` | Looks up the property type at key `K`. | `{ name: string }["name"]` is `string`. |
| `typeof value` in a type | Gets the type of an existing value. | `typeof config` describes the inferred type of `config`. |
| `typeof value` at runtime | Returns a JavaScript type tag for a value. | `typeof "hello" === "string"`. |
| `T extends U` | Checks assignability; in a conditional type it selects a branch. | `T extends string ? A : B`. |

For a class, `typeof ClassName` is its constructor/static side. Use `InstanceType<typeof ClassName>` when the desired type is the instance shape. `extends` checks structural assignability, not whether a type was declared with a particular class or interface.

## Combining and transforming types

A union (`A | B`) accepts a value matching either alternative. An intersection (`A & B`) requires a value to satisfy both shapes. `Exclude<Union, Members>` removes union members assignable to `Members`; `Extract<Union, Members>` keeps those members. These utilities filter unions and do not subtract fields from object types. `NonNullable<T>` removes `null` and `undefined` from a union.

Mapped types iterate over keys to build properties. The `as` clause can remap each key, including with template literal types:

```ts
type Exercise = {
    name: string;
    score: number;
    difficulty: 1 | 2 | 3;
};

type ExerciseFields = Pick<Exercise, "name" | "score">;
type Prefixed<T> = {
    [Key in keyof T as `exercise-${Key & string}`]: T[Key];
};
type PrefixedExercise = Prefixed<Exercise>;
```

Template literal types construct string types from other types. The built-in `Uppercase`, `Lowercase`, `Capitalize`, and `Uncapitalize` utilities transform string literal types. These operations affect types only; use JavaScript string methods to change runtime strings.

## Conditional types and `infer`

A conditional type selects a result according to assignability. When the checked type is a naked type parameter, the conditional distributes across union members: `IsString<string | number>` evaluates to `true | false`. Wrapping the checked type in a tuple, such as `[T] extends [string]`, checks the union as a whole instead.

`infer` introduces a type variable inside a conditional type pattern. It is useful for extracting nested parts of arrays, promises, and functions:

```ts
type Element<T> = T extends (infer Item)[] ? Item : never;
type Text = Element<string[]>; // string

type StringOrNumberElement<T> = T extends (infer Item)[]
    ? Item extends string | number ? Item : never
    : never;
type NoBooleanElement = StringOrNumberElement<boolean[]>; // never

type PromiseValue<T> = T extends Promise<infer Value> ? Value : never;
type Loaded = PromiseValue<Promise<number>>; // number

type FunctionParts<T> = T extends (...args: infer Args) => infer Result
    ? { arguments: Args; result: Result }
    : never;
```

The exercises also use a nested conditional to filter inferred array elements to `string | number`, and combine extraction steps to get an API user's type from a promise containing an object with a users array. TypeScript provides `ReturnType<typeof fn>` and `Parameters<typeof fn>` for extracting a function's return type and parameter tuple without defining custom equivalents.

## `satisfies`

`value satisfies SomeType` checks that a value is compatible with `SomeType` while keeping the value's inferred type available. It is useful for validating configuration objects and values in a discriminated union without simply annotating the variable as the broader union. A fresh object literal also receives excess-property checking, so unsupported keys are reported there; `satisfies` is not a general exact-object type system.

The `ok` property in the advanced API-result example is a discriminant: after checking it, TypeScript exposes the success fields or error fields appropriate to that branch. This compile-time validation does not create a runtime check.

## Runtime narrowing

Narrowing uses a runtime check and control flow to make a union more specific inside a branch:

| Check | Typical use |
| --- | --- |
| `typeof value === "string"` | Primitive types such as `string`, `number`, and `boolean`. |
| `value instanceof ClassName` | Values constructed by a class. |
| `"property" in value` | Object unions with different properties. |
| `value === "success"` | Literal values and discriminated unions. |
| `if (value)` | Excluding falsy values such as `null`, `undefined`, `false`, `0`, and `""`. |

TypeScript also follows control flow: returning or throwing from a branch removes those cases from later code. Interfaces and type aliases do not exist at runtime, so they cannot be checked with `instanceof`; that operator needs a class or constructor. Truthiness also excludes valid values such as `0` and the empty string, so use explicit null or undefined checks when those values are meaningful.