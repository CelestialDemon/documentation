# JavaScript Functions, Prototypes & Constructors

> **TypeScript study notes:** a visual, runnable mental model for understanding functions, classes, inheritance and legacy decorators.

## 1. The three things you must not mix up

| Concept | What it is | What it does |
|---|---|---|
| `[[Call]]` | Internal function behavior | Lets `greet()` execute |
| `[[Prototype]]` | Internal reference on an object | Tells property lookup where to go next |
| `.prototype` | Ordinary property on many constructor functions | Supplies the `[[Prototype]]` of objects created with `new` |
| `.constructor` | Ordinary property, often inherited | Conventionally points back to a constructor function; does **not** control inheritance |

**Rule:** `Object.getPrototypeOf(x)` reads `x`'s internal `[[Prototype]]`. It does **not** read `x.prototype` or `x.constructor`.

```ts
function greet() { return 'Hello'; }

greet(); // Works because greet has internal [[Call]].
Object.getPrototypeOf(greet) === Function.prototype; // true
// Function.prototype provides inherited methods such as call/apply/bind.
greet.call(undefined); // Invokes greet through an inherited method.
```

> The engine does not literally call `new Function()` whenever you declare a function. Function declarations and class declarations are created using language-defined internal operations.

## 2. A class is a function object

```ts
class User {
  constructor(public name: string) {}
  sayHello() { return `Hello ${this.name}`; }
  static category() { return 'person'; }
}
const user = new User('Ada');
```

There are **three different objects** to distinguish:

```text
                 CLASS CONSTRUCTOR OBJECT
                 ┌───────────────────────┐
                 │ User                  │
                 │ static category()     │
                 │ .prototype ──────────┼──────────┐
                 └───────────────────────┘          │
                           │ [[Prototype]]          │ ordinary property
                           ▼                        ▼
                 Function.prototype         ┌──────────────────────┐
                 (call, apply, bind)        │ User.prototype       │
                           │                │ constructor → User   │
                           │                │ sayHello()           │
                           ▼                └──────────────────────┘
                 Object.prototype                    ▲
                           │                         │ [[Prototype]]
                           ▼                         │
                          null              ┌──────────────────────┐
                                            │ user                 │
                                            │ name: 'Ada'          │
                                            └──────────────────────┘
```

- `User` is the **class constructor function object**. Static methods live on it.
- `User.prototype` is a **different object**, holding instance methods and the conventional `constructor` property.
- `user` is an **instance**. Its own instance fields (e.g. `name`) live on it.

```ts
Object.getPrototypeOf(User) === Function.prototype; // true (base class)
Object.getPrototypeOf(user) === User.prototype;      // true
Object.getPrototypeOf(User.prototype) === Object.prototype; // true (base class)
```

`user.prototype` is normally `undefined`: ordinary instances do not automatically receive a `.prototype` property. `Object.getPrototypeOf(user)` is the correct operation.

## 3. Why `.constructor` sometimes returns `User` and sometimes `Function`

```ts
User.prototype.constructor === User; // true
user.constructor === User;           // true
User.constructor === Function;       // true
user.constructor.constructor === Function; // true
User.constructor.constructor === Function; // true
```

**Lookup A — `user.constructor`:**

```text
user
  └─ [[Prototype]] → User.prototype
                         └─ .constructor → User
```

**Lookup B — `User.constructor`:**

```text
User (function object)
  └─ [[Prototype]] → Function.prototype
                         └─ .constructor → Function
```

**Lookup C — `Function.constructor`:**

```text
Function
  └─ [[Prototype]] → Function.prototype
                         └─ .constructor → Function
```

So repeated `.constructor` access reaches `Function` and stays there **in this default setup**. Remember that `.constructor` is writable/configurable; code can change these results. It is not a trustworthy history of how an object was created.

## 4. Why `Function` is special

`Function` is a built-in JavaScript constructor and is itself a function object.

```ts
Object.getPrototypeOf(Function) === Function.prototype; // true
Object.getPrototypeOf(String) === Function.prototype;   // true
Object.getPrototypeOf(Array) === Function.prototype;    // true
Object.getPrototypeOf(Object) === Function.prototype;   // true

Function.prototype.constructor === Function; // true
String.prototype.constructor === String;     // true
Array.prototype.constructor === Array;       // true
```

For `Function`, these happen to be the **same object**:

```ts
Function.prototype === Object.getPrototypeOf(Function); // true
```

For ordinary classes and other built-in constructors, they are **not**:

```ts
class User {}
User.prototype === Object.getPrototypeOf(User);     // false
Array.prototype === Object.getPrototypeOf(Array);   // false
```

Why? `Function.prototype` is the common inherited prototype for ordinary function objects. But `Array.prototype` is the prototype for array instances; it is **not** the object that `Array` itself inherits from.

```text
Function (function object)            Array (function object)
         │ [[Prototype]]                       │ [[Prototype]]
         ▼                                     ▼
  Function.prototype  ◄────────────────────────┘
         │ [[Prototype]]
         ▼
  Object.prototype
         │ [[Prototype]]
         ▼
        null

Array.prototype is a separate object used by [] and new Array().
```

## 5. Two inheritance chains created by `extends`

```ts
class LivingThing {
  breathe() {}
  static kingdom() { return 'life'; }
}
class Human extends LivingThing { speak() {} }
class Teacher extends Human { teach() {} }
const teacher = new Teacher();
```

**Instance / method lookup chain:**

```text
teacher
   │ [[Prototype]]
   ▼
Teacher.prototype   ← teach()
   │ [[Prototype]]
   ▼
Human.prototype     ← speak()
   │ [[Prototype]]
   ▼
LivingThing.prototype ← breathe()
   │ [[Prototype]]
   ▼
Object.prototype
   │
   ▼
  null
```

**Constructor / static lookup chain:**

```text
Teacher
   │ [[Prototype]]
   ▼
Human
   │ [[Prototype]]
   ▼
LivingThing          ← static kingdom()
   │ [[Prototype]]
   ▼
Function.prototype   ← call(), apply(), bind()
   │ [[Prototype]]
   ▼
Object.prototype
   │
   ▼
  null
```

Verify them:

```ts
Object.getPrototypeOf(teacher) === Teacher.prototype; // true
Object.getPrototypeOf(Teacher.prototype) === Human.prototype; // true
Object.getPrototypeOf(Human.prototype) === LivingThing.prototype; // true

Object.getPrototypeOf(Teacher) === Human; // true (NOT Human.prototype)
Object.getPrototypeOf(Human) === LivingThing; // true
Object.getPrototypeOf(LivingThing) === Function.prototype; // true

teacher.breathe(); // inherited instance method
Teacher.kingdom(); // inherited static method
```

**Critical:** `Teacher.constructor` is normally `Function`, **not** `Human`. `extends` uses the `[[Prototype]]` links above, not `.constructor`.

## 6. `.constructor` does not make inheritance work

```ts
class Base {}
class Derived extends Base {}
const derived = new Derived();

derived.constructor === Derived; // true

delete Derived.prototype.constructor;

derived.constructor === Base; // true: lookup now finds Base.prototype.constructor
Object.getPrototypeOf(Derived.prototype) === Base.prototype; // still true
derived instanceof Derived; // still true
```

Deleting `.constructor` changed **property lookup**, not the inheritance chain. (`.constructor` is usually configurable, but this behavior can be changed.)

## 7. Calling a function is not the same as inheriting from `Function.prototype`

```ts
function greet() { return 'Hello'; }
Object.setPrototypeOf(greet, null);

greet(); // Still works: [[Call]] is internal to the function object.
// greet.call() would now fail: .call is no longer inherited.
```

Another subtlety: **`[[Call]]` and `[[Construct]]` are distinct.** An arrow function can be called but cannot be invoked with `new`:

```ts
const arrow = () => 42;
arrow(); // 42
// new arrow(); // TypeError at runtime; TypeScript also rejects it.
```

## 8. How this connects to TypeScript decorators

A **legacy class decorator** receives the constructor function itself:

```ts
function inspectClass(target: Function): void {
  console.log(target.name);
  console.log(Object.getOwnPropertyNames(target.prototype)); // instance methods
  console.log(Object.getOwnPropertyNames(target));           // own static properties
}

@inspectClass
class Example {
  method() {}
  static helper() {}
}
```

A **legacy method decorator** receives the class prototype as `target` for an instance method, or the constructor for a static method:

```ts
function inspectMethod(
  target: object,
  propertyKey: string | symbol,
  descriptor: PropertyDescriptor
): void {
  console.log(propertyKey, descriptor.value);
}

class Example {
  @inspectMethod
  method() {}

  @inspectMethod
  static helper() {}
}
```

These examples use **legacy decorators** (`experimentalDecorators: true`). Standard TypeScript decorators use a different `(value, context)` API; do not mix their signatures.

## 9. Quick reference

| Expression | What you get |
|---|---|
| `User.prototype` | Prototype used by `new User()` instances |
| `Object.getPrototypeOf(user)` | `User.prototype` |
| `Object.getPrototypeOf(User)` | `Function.prototype` for a class without `extends` |
| `user.constructor` | Usually `User` |
| `User.prototype.constructor` | Usually `User` |
| `User.constructor` | Usually `Function` |
| `Function.constructor` | `Function` |
| `Object.getPrototypeOf(Teacher)` | `Human` when `Teacher extends Human` |
| `Object.getPrototypeOf(Teacher.prototype)` | `Human.prototype` |
| `user.prototype` | Usually `undefined` |

### Five rules to retain

1. **Every object has an internal `[[Prototype]]` link** (possibly `null`).
2. **`Object.getPrototypeOf(x)` follows that internal link; `.prototype` is a different thing.**
3. **Constructible functions usually expose `.prototype` to define the prototype of their instances.**
4. **`.constructor` is a normal property found by lookup, not a mechanism that controls inheritance or creation.**
5. **`extends` creates an instance-prototype chain and a constructor/static chain.**

### Exercises

Predict before running:

```ts
class A { method() {} static staticMethod() {} }
class B extends A {}
const b = new B();

Object.getPrototypeOf(b) === B.prototype;
Object.getPrototypeOf(B.prototype) === A.prototype;
Object.getPrototypeOf(B) === A;
b.constructor === B;
B.constructor === Function;
B.staticMethod === A.staticMethod;
```

All six expressions evaluate to `true` under these declarations.

---

**Companion runnable module:** [`function-prototypes.ts`](./function-prototypes.ts)
