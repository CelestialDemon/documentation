# Modern (Standard) Decorators

Decorators let you **observe or change a class and its members while the class is being defined**. The files in this folder use the **standard (TC39 / TypeScript 5+) decorator API**, which is different from the legacy `experimentalDecorators` API covered in `src/decorator/`.

> **Running these examples**
> The root `tsconfig.json` currently has `"experimentalDecorators": true` (for the legacy folder). With that flag on, TypeScript uses the **legacy** API, and these files fail to type check or behave differently. To run the modern examples, set the flag to `false` (or remove it), or point `tsx` at a tsconfig without it:
>
> ```bash
> npx tsx --tsconfig path/to/modern-tsconfig.json src/decorators/method_decorators.ts
> ```

---

## 1. The core mental model

Every standard decorator is just a function with this shape:

```ts
function decorator(value, context) {
    // runs ONCE, when the class is defined
    return replacement; // optional
}
```

| Piece | What it is |
| --- | --- |
| `value` | The thing being decorated: the original method, getter, setter, or class constructor. For **fields** it is always `undefined`, because a field has no value yet when the class is defined. |
| `context` | An object describing the decorated member, plus helpers. |
| return value | Optional. If you return something, it **replaces** the original (or, for fields, it is an initializer that transforms the starting value). Returning nothing keeps the original. |

### What's inside `context`

`method_decorators.ts` logs the context object. This is the real output:

```txt
{
  kind: 'method',
  name: 'showName',
  metadata: [Object: null prototype] {},
  addInitializer: [Function: addInitializer],
  static: false,
  private: false,
  access: { has: [Function], get: [Function] }
}
```

| Property | Meaning |
| --- | --- |
| `kind` | `"class"`, `"method"`, `"getter"`, `"setter"`, `"field"` or `"accessor"` |
| `name` | The member's name (`"showName"`, `"fullName"`, …). Prefer this over `value.name`. |
| `static` | `true` for `static` members |
| `private` | `true` for `#private` members (this is **not** TypeScript's `private` keyword) |
| `access` | `get`/`set`/`has` helpers to read or write the member on an object |
| `addInitializer(fn)` | Registers a callback to run later, during initialization (see the timing table below) |
| `metadata` | A shared object where decorators can store metadata about the class |

A class decorator's context only has `kind`, `name`, `metadata`, and `addInitializer`, because `static`, `private`, and `access` only make sense for members.

### When does each part run?

| Moment | What runs |
| --- | --- |
| **Class definition** (once) | The decorator functions themselves, and decorator factory calls |
| **Every `new User()`** | Field initializers returned by field decorators, plus `addInitializer` callbacks from method, field, getter, and setter decorators |
| **Every call or access** | The replacement function you returned (method, getter, or setter wrapper) |
| **Right after the class is defined** | `addInitializer` callbacks from **class** decorators |

### Prototype vs instance

```txt
              User.prototype                 ← shared BEHAVIOR
        ┌─────────────────────────┐            (methods, getters, setters,
        │ showName()  (wrapped)   │             including decorated replacements)
        │ get name    (wrapped)   │
        │ set name    (wrapped)   │
        └─────────────────────────┘
               ▲             ▲
             user1         user2               ← individual STATE
          ┌────────┐     ┌────────┐              (fields)
          │ _name  │     │ _name  │
          └────────┘     └────────┘
```

Method and accessor decorators replace the function **once**, on the prototype, and every instance shares it. Field decorators affect what gets stored **on each instance**.

---

## 2. `method_decorators.ts`: wrapping a method

A method decorator receives the original method and a `ClassMethodDecoratorContext`. If it returns a function, that function **becomes** the method on `User.prototype`.

```ts
function myDecorator(value: Function, context: ClassMethodDecoratorContext) {
    return function (this: User, ...args: any[]) {
        console.log("Before executing the original method");
        value.call(this, ...args);                 // call the original once…
        const result = value.call(this, ...args);  // …and again
        console.log("After executing the original method");
        return result;                             // keep the original return value
    };
}

class User {
    constructor(public name: string, public surname: string) {}

    @myDecorator
    showName(): void {
        console.log(this.name);
        console.log(this.surname);
    }
}

new User("John", "Doe").showName();
```

Output:

```txt
Before executing the original method
John
Doe
John
Doe
After executing the original method
```

### Why `value.call(this, ...args)`?

- `value` is the **original** `showName`, captured when the class was defined.
- Inside the wrapper, `this` is whatever object the method was called on (`user.showName()` gives `this === user`).
- `value(...args)` on its own would lose `this`, so `this.name` would crash. `.call(this, ...args)` runs the original **as if it were called on the same instance**, forwarding all arguments. `value.apply(this, args)` does the same with an array.

The file also calls `User.prototype.showName.call(user)`. This shows that the decorated method really lives on the prototype, and that `.call()` lets you choose `this` explicitly. It prints the same output as `user.showName()`.

### Things to remember

- The wrapper decides what happens: here the original runs **twice**, so its side effects happen twice. A good wrapper deliberately preserves (or changes) the arguments, the return value, and the side effects.
- `this: User` in the wrapper's parameter list is a **TypeScript-only annotation** describing what `this` will be. It is not a real argument.
- Class methods are not constructors, so they have no `.prototype` property of their own. `Object.getPrototypeOf(value)` is `Function.prototype`.

---

## 3. `accessor_decorators.ts`: getters and setters

Getter and setter decorators work like method decorators, with kind-specific contexts:

```ts
function logGetter(
    value: (this: User) => string,
    context: ClassGetterDecoratorContext<User, string>
) {
    console.log(`Decorating getter: ${String(context.name)}`);  // once
    return function (this: User): string {
        console.log(`Reading: ${String(context.name)}`);        // every read
        return value.call(this);
    };
}

function logSetter(
    value: (this: User, value: string) => void,
    context: ClassSetterDecoratorContext<User, string>
) {
    return function (this: User, newValue: string): void {
        console.log(`Setting ${String(context.name)} to "${newValue}"`);
        value.call(this, newValue);
    };
}

function returnUppercase(
    value: (this: User) => string,
    context: ClassGetterDecoratorContext<User, string>
) {
    return function (this: User): string {
        return value.call(this).toUpperCase();   // change the RESULT
    };
}
```

```ts
class User {
    private _name: string;      // instance state
    private _surname: string;

    @logGetter       get name()               { return this._name; }
    @logSetter       set name(name: string)   { this._name = name; }
    @returnUppercase get surname()            { return this._surname; }
    @logSetter       set surname(s: string)   { this._surname = s; }
    @logGetter       get fullName()           { return `${this._name} ${this._surname}`; }
}
```

Output (abridged):

```txt
Decorating getter: name          ← class definition, once per accessor
Decorating setter: name
Decorating setter: surname
Decorating getter: fullName
Reading: name                    ← user1.name
Adrian
Setting name to "Carlos"         ← user1.name = "Carlos"
Reading: name
Carlos
MERINO                           ← user1.surname, uppercased by the decorator
```

Notice:

- The `Decorating …` lines appear **before** any instance exists, and they never appear again, not even when `user2` is created.
- `get name` and `set name` are decorated **separately**. Each decorator only replaces the half it is attached to.
- `returnUppercase` doesn't touch `_surname`. It only transforms what the getter **returns**: `"Merino"` → `value.call(this)` → `"MERINO"`.
- Use `context.name` to find out which property you're decorating.

---

## 4. `field_decorators.ts`: transforming field initial values

A field has no value when the class is defined, so a field decorator receives `undefined`. To affect the field, it returns an **initializer function**. That function runs **for every new instance**, receives the field's initial value, and returns the value that will actually be stored.

```ts
function uppercase(value: undefined, context: ClassFieldDecoratorContext) {
    context.addInitializer(() => {
        console.log(`variable has been initialized`);
    });
    return function (initialValue: string) {
        return initialValue.toUpperCase();
    };
}

function half(value: undefined, context: ClassFieldDecoratorContext) {
    return function (initialValue: number) {
        return initialValue / 2;
    };
}
```

### The initialization order (step by step)

For this class:

```ts
class User {
    @uppercase name = "john";
    @half      age  = 30;

    constructor(name: string, age: number) {
        this.name = name;   // ← overwrites the decorated value!
        this.age  = age;
    }
}
```

`new User("john", 30)` runs in this order:

```txt
1. name initializer:  "john"  → uppercase  → this.name = "JOHN"
2. addInitializer callback runs             → "variable has been initialized"
3. age initializer:   30      → half       → this.age  = 15
4. constructor body:  this.name = "john", this.age = 30   ← plain assignments
```

So the file prints:

```txt
variable has been initialized
john
30
```

**not** `JOHN` and `15`. The decorators did work, but the constructor overwrote their results afterwards. A field decorator only transforms the **initial value** (the `= "john"` part). It does **not** intercept later assignments.

If you remove the constructor assignments, you can see the decorated values:

```ts
class User {
    @uppercase name = "john";
    @half      age  = 30;
}
const u = new User();
console.log(u.name, u.age); // JOHN 15
```

To transform **every** assignment, use a setter decorator (section 3) or an `accessor` field with an accessor decorator.

### Returned initializer vs `addInitializer`

| | Returned function | `context.addInitializer(fn)` |
| --- | --- | --- |
| Purpose | **Transforms** the field's value | Runs **extra work** (logging, registering, binding…) |
| Receives | The initial value | Nothing; `this` is the instance if you use a regular `function` |
| Return value | Becomes the stored value | Ignored |
| Runs | Once per instance | Once per instance |

The `normalUser` class in the file is the "no decorators" comparison: it does the transformation by hand (`String('John').toLowerCase()`, `30/2`), and its constructor overwrites those values in the same way.

---

## 5. `class_decorators.ts`: decorating the class itself

The key idea: **a class is a constructor function at runtime** (`typeof User === "function"`). A class decorator receives that constructor and a `ClassDecoratorContext`.

```ts
function myFirstDecorator(value: typeof User, context: ClassDecoratorContext) {
    console.log(context);  // { kind: 'class', name: 'User', metadata: {}, addInitializer: [Function] }

    // Add or overwrite methods on the prototype → every instance gets them
    value.prototype.showName = function () {
        console.log(`Name: ${this.getName}, Surname: ${this.getSurname}`);
    };
    value.prototype.setNameSurname = function (name: string, surname: string) {
        this.setName = name;
        this.setSurname = surname;
    };

    return value;  // keep the same class
}

@myFirstDecorator
class User { /* private name/surname, getters getName/getSurname, setters setName/setSurname … */ }

const adrian = new User("adrian", "merino");
adrian.showName();  // Name: adrian, Surname: merino
```

Things to notice:

- `User` already declares `showName` and `setNameSurname`. Those declarations are needed so **TypeScript knows the methods exist**. At runtime, the decorator **overwrites** them on `User.prototype`. A class decorator **can't add new members to the TypeScript type**, so if you only added them at runtime, `adrian.showName()` would be a type error.
- The added methods use the existing getters and setters (`this.getName`, `this.setName = …`) to read and write the `private` fields.
- Typing `value` as `typeof User` ties the decorator to this one class. A reusable version is generic:

  ```ts
  function myDecorator<T extends new (...args: any[]) => any>(
      value: T,
      context: ClassDecoratorContext<T>
  ) { /* … */ }
  ```

- Returning `value` (or nothing) keeps the class. Returning a **different** class (for example `class extends value { … }`) replaces the `User` binding, which affects construction and typing.
- `context.addInitializer(fn)` in a class decorator runs **once, right after the class is fully defined** (not per instance).

---

## 6. `decorator_factories.ts`: configurable decorators

A **decorator factory** is an ordinary function that **takes configuration and returns a decorator**.

```txt
@decorator            → TypeScript calls decorator(value, context)
@factory(args)        → 1. factory(args) runs and returns a decorator
                        2. TypeScript calls thatDecorator(value, context)
```

### Basic factory: just logging

```ts
function logMethod(message: string) {
    return function (value: Function, context: ClassMethodDecoratorContext) {
        console.log(message);
        console.log(`Decorating: ${String(context.name)}`);
    };  // returns nothing → original method is kept
}

class Example1 {
    @logMethod("Custom message!")
    sayHello() { console.log("Hello!"); }
}
```

### Factory that replaces the method: `@repeat(3)`

```ts
function repeat(times: number) {
    return function <T extends (...args: any[]) => any>(
        value: T,
        context: ClassMethodDecoratorContext
    ) {
        return function (this: ThisParameterType<T>, ...args: Parameters<T>) {
            for (let i = 0; i < times; i++) {
                value.apply(this, args);
            }
        };
    };
}

class Example2 {
    constructor(public name: string) {}
    @repeat(3)
    sayHello() { console.log(`Hello, ${this.name}`); }
}

new Example2("John").sayHello();
// Hello, John
// Hello, John
// Hello, John
```

The generic `<T extends (...args: any[]) => any>` together with `ThisParameterType<T>`, `Parameters<T>`, and `ReturnType<T>` keeps the wrapper **type-safe** for any method signature, without `any` leaking everywhere.

### Multiple options and preserving the return value

```ts
function log(prefix: string, enabled: boolean) {
    return function <T extends (...args: any[]) => any>(value: T, context: ClassMethodDecoratorContext) {
        return function (this: ThisParameterType<T>, ...args: Parameters<T>): ReturnType<T> {
            if (enabled) console.log(`${prefix}: ${String(context.name)}`);
            return value.apply(this, args);   // ← don't forget the return!
        };
    };
}

class Example3 {
    @log("DEBUG", true)
    getName() { return "John"; }
}
console.log(new Example3().getName());
// DEBUG: getName
// John
```

### Closures: why the configuration is still available later

```ts
function multiplyResult(multiplier: number) {
    return function (value: (this: any, ...args: number[]) => number, context: ClassMethodDecoratorContext) {
        return function (this: any, ...args: number[]) {
            return value.apply(this, args) * multiplier;
        };
    };
}

class Calculator {
    @multiplyResult(10)
    add(a: number, b: number) { return a + b; }
}
new Calculator().add(2, 3); // 50
```

`multiplyResult(10)` finished running when the class was defined, but the returned wrapper **closes over** `multiplier`, so each later call to `add` can still use it.

### Stacking decorators: execution order

```ts
class Example5 {
    @first("A")
    @second("B")
    sayHello() {}
}
```

```txt
Factory FIRST: A          ← factories evaluate TOP → BOTTOM
Factory SECOND: B
Decorator SECOND: sayHello  ← decorators apply BOTTOM → TOP
Decorator FIRST: sayHello
```

Think of it as `first("A")(second("B")(sayHello))`. If both returned wrappers, `first`'s decorator would receive the function **already wrapped by `second`**, so at call time the outer wrapper (`first`) runs first.

### Proof that the replacement lives on the prototype

```ts
const user1 = new Example2("Alice");
const user2 = new Example2("Bob");

Object.getPrototypeOf(user1) === Object.getPrototypeOf(user2); // true
user1.sayHello === user2.sayHello;                             // true  (same wrapper)
Object.hasOwn(user1, "sayHello");                              // false (not on the instance)
Object.hasOwn(Example2.prototype, "sayHello");                 // true
```

### Connection to NestJS

`@Controller("users")`, `@Get(":id")`, and `@Param("id")` are all **decorator factories**. They mostly **record metadata** that the framework reads later to set up routing, dependency injection, and validation. NestJS uses the **legacy** decorator API, though, so its decorators have different signatures from the ones in this folder (and parameter decorators like `@Param` only exist in the legacy API).

---

## 7. `factory_decorators.ts`

This file is currently a **near-duplicate of `decorator_factories.ts`** (same examples, but without the trailing `export {}`). Without `export {}`, the file is treated as a global script, so its top-level names (`Example1`, `repeat`, `user1`, …) can clash with other non-module files. Consider deleting it, or adding `export {};` at the end.

---

## 8. Cheat sheet

| Kind | `value` received | Context type | What returning does |
| --- | --- | --- | --- |
| Class | The constructor | `ClassDecoratorContext` | Replaces the class |
| Method | The original method | `ClassMethodDecoratorContext` | Replaces the method (on the prototype) |
| Getter | The original getter | `ClassGetterDecoratorContext` | Replaces the getter |
| Setter | The original setter | `ClassSetterDecoratorContext` | Replaces the setter |
| Field | `undefined` | `ClassFieldDecoratorContext` | Initializer that transforms the **initial** value, per instance |
| `accessor` field | `{ get, set }` | `ClassAccessorDecoratorContext` | `{ get?, set?, init? }` replacing the auto-accessor *(not covered in these files)* |

**Rules of thumb**

1. Decorators run **once, at class definition**, not on every `new`.
2. Wrappers must forward `this`: use `value.call(this, ...args)` or `value.apply(this, args)`.
3. Return the original result unless you mean to change it.
4. Field decorators only affect the **initial** value; later assignments (including in the constructor) bypass them.
5. Factories run top → bottom; decorators apply bottom → top.
6. A class decorator can change runtime behavior, but it can't change the TypeScript type of the class.

---

## 9. Standard vs legacy decorators

| | **Standard** (this folder) | **Legacy** (`src/decorator/`, `experimentalDecorators: true`) |
| --- | --- | --- |
| Method signature | `(value, context)` | `(target, propertyKey, descriptor)` |
| Field signature | `(undefined, context)` → initializer | `(target, propertyKey)` with no way to set the value directly |
| Parameter decorators | ❌ not supported | ✅ (`@Param`, `@Inject`, …) |
| Metadata | `context.metadata` | `reflect-metadata` + `emitDecoratorMetadata` |
| Used by | Modern TS/JS, future frameworks | NestJS, Angular, TypeORM (today) |

The two APIs are **not interchangeable**: a decorator written for one won't work unchanged with the other. Which one TypeScript uses depends entirely on the `experimentalDecorators` compiler flag.
