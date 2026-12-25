# Working with types

This folder explores composing and transforming types. See [types.ts](./types.ts) for the main reference and [typetesting.ts](./typetesting.ts) for constructor utility types. Examples in separate code blocks can be read independently.

## Aliases, unions, and intersections

A type alias gives a name to a type. A union (`|`) accepts any of its alternatives; an intersection (`&`) must satisfy every combined type.

```ts
type ID = string | number;
type Role = "admin" | "user" | "editor";

type User = {
    id: number;
    name: string;
    email: string;
    age: number;
    active: boolean;
};

type Employee = { employeeId: number; department: string };
type StaffMember = User & Employee; // Requires fields from both types.

const role: Role = "editor";
```

String literal unions restrict values to a known set, making them useful for roles and statuses. Intersections combine requirements; incompatible requirements on the same property can make that property impossible to supply.

## Special types and narrowing

| Type | Meaning |
| --- | --- |
| `any` | Bypasses type checking for the value; errors can go unnoticed. |
| `unknown` | Accepts any value, but requires checks before specific operations. |
| `void` | A function has no meaningful return value for its caller. |
| `never` | No possible value; used for impossible cases or functions that never return normally. |

Narrowing uses runtime checks to refine the type TypeScript sees:

```ts
function format(value: unknown): string {
    if (typeof value === "string") return value.toUpperCase();
    if (typeof value === "number") return value.toFixed(2);
    return "Unsupported value";
}

function fail(message: string): never {
    throw new Error(message);
}
```

## Optional and readonly properties

```ts
type Profile = {
    readonly id: number;
    nickname?: string;
};

const profile: Profile = { id: 1 };
profile.nickname = "Ada";
// profile.id = 2; // Type error: id is readonly.
```

`?` allows a property to be absent. `readonly` prevents assignment through that typed reference; it does not freeze the object at runtime or make nested objects deeply immutable.

## Getting types from existing definitions

Using the `User` type above:

```ts
type UserKey = keyof User; // "id" | "name" | "email" | "age" | "active"
type UserName = User["name"]; // string
type UserField = User["name" | "age"]; // string | number

const settings = { theme: "dark", retries: 3 };
type Settings = typeof settings; // { theme: string; retries: number }
```

`keyof` extracts property names, indexed access (`T[K]`) extracts property types, and `typeof` in a type position derives a type from an existing value. Runtime `typeof`, such as `typeof value === "string"`, instead inspects a value during execution.

## Object utility types

These utilities create new types without changing the original `User` type or modifying runtime objects.

| Utility | Example | Result |
| --- | --- | --- |
| `Partial<T>` | `Partial<User>` | All properties become optional. |
| `Required<T>` | `Required<{ name?: string }>` | All properties become required. |
| `Readonly<T>` | `Readonly<User>` | All properties become readonly. |
| `Pick<T, K>` | `Pick<User, "name" \| "email">` | Keeps selected properties. |
| `Omit<T, K>` | `Omit<User, "id">` | Removes selected properties. |
| `Record<K, V>` | `Record<Role, boolean>` | Maps each role to a boolean. |

```ts
type CreateUser = Omit<User, "id">;
type UpdateUser = Partial<User>;
type PublicUser = Pick<User, "name" | "email">;

const update: UpdateUser = { name: "Jane Doe" };
const permissions: Record<Role, boolean> = {
    admin: true,
    user: true,
    editor: false,
};
```

These transformations are shallow. Also, calling a type `Omit<User, "email">` does not remove an email from an existing object: construct a new object if you need to exclude a field from data you send or display.

## Filtering unions

```ts
type Role = "admin" | "user" | "editor";
type NonAdmin = Exclude<Role, "admin">; // "user" | "editor"
type Elevated = Extract<Role, "admin" | "editor">; // "admin" | "editor"
type PresentName = NonNullable<string | null | undefined>; // string
```

`Exclude` removes union members assignable to its second argument; `Extract` keeps them. `NonNullable` removes `null` and `undefined`. These operate on types, not on runtime values or object properties.

## Mapped, conditional, and template literal types

A mapped type iterates over a union of keys to describe properties:

```ts
type Role = "admin" | "user" | "editor";
type Permissions = { [Key in Role]: boolean }; // Like Record<Role, boolean>.
type Optional<T> = { [Key in keyof T]?: T[Key] }; // Like Partial<T>.
```

A conditional type selects a type based on assignability:

```ts
type IsString<T> = T extends string ? true : false;
type A = IsString<"hello">; // true
type B = IsString<number>; // false
```

Template literal types build string types from other string types. String manipulation utilities transform them at the type level:

```ts
type ApiStatus = "success" | "error" | "loading";
type RealAPIStatus = `api${ApiStatus}`; // "apisuccess" | "apierror" | "apiloading"
type StatusLabel = `api${Capitalize<ApiStatus>}`; // "apiSuccess" | "apiError" | "apiLoading"

type Loud = Uppercase<"hello">; // "HELLO"
type Quiet = Lowercase<"HELLO">; // "hello"
type Title = Capitalize<"hello">; // "Hello"
type LowerFirst = Uncapitalize<"Hello">; // "hello"
```

These utilities do not change strings at runtime; use methods such as `.toUpperCase()` for actual values.

## Constructor utilities and structural typing

```ts
class User {
    constructor(public name: string, public age: number) {}

    greet(): string {
        return `Hello ${this.name}`;
    }
}

type UserInstance = InstanceType<typeof User>;
type Params = ConstructorParameters<typeof User>; // [name: string, age: number]

const params: Params = ["Adrian", 25];
const user: UserInstance = new User(...params);

const matchingObject: UserInstance = {
    name: "Adrian",
    age: 25,
    greet() { return "Hello Adrian"; },
};
```

`typeof User` describes the class constructor. `InstanceType` extracts its instance type, including instance methods; `ConstructorParameters` extracts only its constructor arguments as a tuple.

The plain object is accepted because TypeScript usually compares shapes rather than requiring the same class origin. It is still not a runtime instance of `User` (`matchingObject instanceof User` is false). Private and protected members introduce additional compatibility restrictions.
