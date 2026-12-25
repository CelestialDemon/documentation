# Legacy TypeScript Decorators: Concepts and Examples

This guide summarizes the decorator examples in this folder and connects them into one mental model. The examples use **legacy TypeScript decorators**, enabled by `experimentalDecorators` in `tsconfig.json`.

> This guide describes the legacy examples under `src/decorator/`. The newer field decorator example is under `src/decorators/field_decorators.ts` (plural `decorators`) and uses the **standard decorator API**, not the legacy API. Its behavior is summarized in the field section below for comparison. `src/decorator/field_decorators.ts` remains empty.

## 1. What a decorator does

A decorator is a function TypeScript invokes while it is defining a class or one of its members. It receives information about the thing it decorates. Depending on its kind, it can inspect or alter a descriptor, register metadata, modify a prototype or constructor, or replace a class constructor.

The key timing distinction is:

- **Decorator application** happens while the class definition is evaluated, typically once for that definition.
- **A wrapper installed by a decorator** runs later, when the decorated method is called or accessor is read/written.
- A decorator is not automatically called again for each instance or each method call.

A decorator factory is an ordinary function that accepts configuration and returns the actual decorator. For example, `@prefixGetter("User: ")` first calls `prefixGetter`, then TypeScript calls the returned decorator with the accessor metadata.

## 2. Configuration and legacy vs standard decorators

The project config includes:

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "CommonJS",
    "experimentalDecorators": true,
    "strict": true
  }
}
```

`experimentalDecorators: true` selects TypeScript's **legacy decorator calling convention**. Legacy decorators have kind-specific arguments: method and accessor decorators receive a target, property key, and descriptor; parameter decorators receive a target, optional key, and parameter index. The newer standard decorator model has a different API and does not support parameter decorators. Do not mix the two sets of signatures.

## 3. The object model behind `target`

Understanding where class members live explains the `target` argument:

| Decorated element | `target` in legacy decorator | Where member is defined |
|---|---|---|
| Instance method/accessor/field | `Class.prototype` | Shared instance prototype |
| Static method/accessor | Class constructor | Constructor function itself |
| Constructor parameter | Class constructor | Constructor parameter list |
| Instance or static method parameter | Prototype or constructor respectively | Same owner as that method |
| Class | Decorator receives the class constructor | The class constructor function |

Each ordinary instance has its own fields, but its instance methods and accessors are usually shared via the prototype. Thus a method decorator usually replaces a shared method implementation, not a per-instance function.

Useful relationships:

```text
User                         class constructor function
User.prototype               shared prototype for User instances
User.prototype.constructor   normally User
Object.getPrototypeOf(user)  normally User.prototype
```

`User.constructor` is generally `Function` for a base class; it is not the class constructor argument that a class decorator receives.

## 4. Method decorators

A legacy method decorator has this general shape:

```ts
function decorateMethod(
  target: object,
  propertyKey: string | symbol,
  descriptor: PropertyDescriptor
): void | PropertyDescriptor {
  // inspect or update descriptor
}
```

For a method, `descriptor.value` is the function. A decorator can either mutate the descriptor and return `void`, or return a descriptor to use in its place. The examples demonstrate both approaches.

### Wrapping a method

A typical wrapper saves the original function, installs a new function, performs extra work, and delegates to the original:

```ts
const original = descriptor.value;
descriptor.value = function (this: unknown, ...args: any[]) {
  console.log("Calling method with", args);
  return original.apply(this, args);
};
```

The wrapper should preserve the receiver (`this`), forward arguments, and return the original result if it is meant to preserve the method's contract. `apply(this, args)` and `call(this, ...args)` both let the wrapper explicitly forward the current receiver.

A decorator applied to a static method gets the class constructor as `target`; one applied to an instance method gets the prototype. The wrapper is installed at class-definition time, while its logging/delegation runs at call time.

The examples also inspect the resulting method descriptor and show that instances share the same decorated method through `User.prototype`.

## 5. Accessor decorators

A getter and setter with the same name are represented by one **accessor property descriptor**. Its relevant members are `get`, `set`, `enumerable`, and `configurable`. Unlike a data-property descriptor, it does not use `value` or `writable`.

A legacy accessor decorator receives the same three kinds of arguments as a method decorator:

```ts
function decorateAccessor(
  target: object,
  propertyKey: string | symbol,
  descriptor: PropertyDescriptor
): void | PropertyDescriptor {
  // descriptor.get and/or descriptor.set
}
```

To wrap a getter, keep the original getter and call it with the current receiver:

```ts
const originalGetter = descriptor.get!;
descriptor.get = function () {
  const value = originalGetter.call(this);
  return String(value).toUpperCase();
};
```

To wrap a setter, similarly retain `descriptor.set` and call it with the receiver and new value. One decorator can modify both accessors because they share the descriptor. Instance accessors live on the prototype; static accessors live on the constructor.

The module illustrates getter/setter wrapping, the distinction between decorator-time and access-time execution, a factory that captures a prefix, and composition of multiple accessor decorators. With:

```ts
@addPrefix
@uppercase
get name() { ... }
```

the expressions are evaluated top-to-bottom, while the legacy decorators are applied bottom-to-top. The final getter applies `uppercase` first and then `addPrefix`; at access time the returned value passes through those wrappers in that order. Descriptor flags such as `configurable` and `enumerable` affect the property definition itself, not the returned value.

## 6. Class decorators

A legacy class decorator receives the class constructor function:

```ts
function decorateClass(constructor: Function): void {
  // inspect constructor or constructor.prototype
}
```

It can inspect the constructor, alter its prototype, add static members to the constructor, or return a replacement constructor. The class examples show three patterns:

1. **Inspect:** examine the constructor and prototype properties.
2. **Mutate:** replace or add a method on `constructor.prototype`; all instances using that prototype see the change.
3. **Replace:** return a subclass of the original constructor, adding behavior or state.

A replacement constructor changes runtime behavior and prototype relationships. For a subclass replacement, the new constructor inherits statics from the original constructor, and its prototype inherits from the original class prototype. However, TypeScript does not automatically add dynamically introduced members to the original declared instance type. A type assertion or an explicit type-level design may be needed to access those additions safely.

The examples use `Object.defineProperty` when adding a method or role property, making descriptor flags explicit. This is useful because dynamically added runtime members are otherwise not necessarily defined with the same attributes as ordinary class methods.

Class decorator factories work the same way as other factories: `@addRole("admin")` calls `addRole` for configuration, then applies the returned class decorator to the constructor.

## 7. Parameter decorators and metadata

A legacy parameter decorator receives:

```ts
function decorateParameter(
  target: object,
  propertyKey: string | symbol | undefined,
  parameterIndex: number
): void {
  // register information about this parameter
}
```

- `target` is the prototype for an instance method and the constructor for a static method or constructor parameter.
- `propertyKey` names a method, and is `undefined` for constructor parameters.
- `parameterIndex` is zero-based.

Unlike method decorators, parameter decorators do **not** receive a descriptor. They also do not receive the runtime argument value, so they cannot directly validate or rewrite a value when a method is called. Their common job is to record metadata for another mechanism to consume.

The module demonstrates a `WeakMap` registry keyed by a prototype or constructor. A value can hold multiple registrations, including the method key, parameter index, and custom metadata supplied by a factory. A `WeakMap` requires object keys, fits prototypes and constructors, and does not keep those keys alive solely because they are in the registry. It is not enumerable; code retrieves entries using a known key.

For an instance method, parameter decorators can register metadata against `Class.prototype`; for a static method or constructor parameter, the target is the constructor. Keep `propertyKey` in the stored record so registrations for multiple methods on one prototype remain distinguishable.

### Using metadata to implement behavior

The `@required` plus `@validate` example shows the division of labor:

1. `@required` records parameter indexes in a registry during class definition.
2. `@validate` decorates the method and installs a wrapper.
3. When the method is called, the wrapper reads the registered indexes, checks the actual `args`, then calls the original method.

This is how parameter metadata can influence runtime behavior: the parameter decorator records; a method decorator (or other runtime code) consumes and acts on the record. The parameter decorator alone does not intercept a call.

The examples also note decorator ordering: for the same method, parameter decorators run before the method decorator is applied, so the method decorator can read the registrations made during class definition. Parameter decorators on a parameter list are applied right-to-left (from the last parameter toward the first); do not assume a registry array is stored in source order unless you sort it or key by index.

## 8. Field decorators: legacy behavior and the newer standard example

### Legacy property decorators

In the legacy API, a property decorator is generally called with the target and property key:

```ts
function decorateField(
  target: object,
  propertyKey: string | symbol
): void {
  // inspect/register field metadata
}
```

It does **not** receive a property descriptor or the field's initializer value. It therefore cannot directly replace the initializer or wrap each assignment in the same straightforward way a method decorator wraps `descriptor.value` or an accessor decorator wraps `get`/`set`. A common pattern is to record field metadata, or to define an accessor on the prototype with care. Per-instance initialization and class-field semantics make property interception subtler than method wrapping.

This distinction is especially useful when “attribute decorator” is used informally to mean a decorator on a property: the legacy API calls this a **property decorator**, and it should not be confused with an accessor decorator. To intercept reads and writes, an accessor descriptor is usually the clearer mechanism.

### Standard field decorator in `src/decorators/field_decorators.ts`

The newer plural-folder example uses standard decorators, whose field signature is different:

```ts
function decorateField(
  value: undefined,
  context: ClassFieldDecoratorContext
) {
  return function (initialValue: unknown) {
    return initialValue;
  };
}
```

For an instance field, the decorator receives `undefined` because the instance field initializer has not run at class-definition time. It can return an initializer function. That returned function is called for each instance with the value produced by the declared field initializer, and its result becomes the field's initial value.

In the module, `@uppercase` transforms the initialized `name` value to uppercase, while `@half` divides the initialized `age` value by two. Thus the declared initializers `name = "john"` and `age = 30` would initially yield `"JOHN"` and `15`. `uppercase` also registers a callback with `context.addInitializer(...)`; this is extra initialization work, separate from the returned function that transforms the field value. It logs `variable has been initialized`.

The constructor then explicitly assigns `this.name = name` and `this.age = age`. Those assignments happen after the field initializers and overwrite their transformed results. Therefore `new User("john", 30)` ends with `name === "john"` and `age === 30`; the final age is not halved. The example demonstrates that a field decorator transforms the value supplied by the field initializer, but does not automatically intercept later assignments. To transform or validate every write, use an accessor or another explicit write path.

Keep these two models separate: legacy property decorators receive `(target, propertyKey)` and cannot return a field initializer; standard field decorators receive `(undefined, context)` and may return an initializer function. The plural-folder field example does not change the legacy signatures or the `experimentalDecorators` discussion above.

## 9. Decorator factories and composition

Factories separate configuration from the decorator callback:

```ts
function configured(prefix: string) {
  return function (
    target: object,
    key: string | symbol,
    descriptor: PropertyDescriptor
  ) {
    // prefix is captured by this closure
  };
}
```

The factory runs while the decorator expression is evaluated; the returned decorator is then invoked with TypeScript's decorator arguments. This pattern appears across parameter, accessor, and class examples.

When multiple legacy decorators are stacked, expressions/factories are evaluated from top to bottom and decorator functions are applied from bottom to top. The resulting wrappers compose: each decorator typically wraps the result produced by the decorator below it. Pay attention to this order when decorators transform values or wrap functions.

## 10. Common misconceptions and practical guidance

- **“The decorator runs on every call.”** The decorator usually runs while the class is defined. A wrapper it installs may run on every call.
- **“A parameter decorator can read the argument.”** It cannot; it only receives the parameter index and declaration context.
- **“A class decorator receives an instance.”** It receives the constructor function.
- **“Adding a member at runtime updates the TypeScript class type.”** It does not automatically do that.
- **“An instance method is copied to every object.”** It is normally shared via the prototype.
- **“A property decorator receives a descriptor like a method decorator.”** A legacy property decorator does not.
- **“Static and instance members have the same target.”** Static members are on the constructor; instance members are on the prototype.

When wrapping a method or accessor, preserve `this`, arguments, and return values unless changing those behaviors is intentional. Keep metadata associated with the right owner and member key. If a decorator modifies runtime shape, make the corresponding type visible to TypeScript explicitly.

## 11. Quick reference

| Decorator kind | Legacy callback arguments | Typical use |
|---|---|---|
| Class | Constructor | Inspect/modify class, add prototype behavior, return replacement constructor |
| Method | `target`, `propertyKey`, `descriptor` | Wrap/replace method or change descriptor |
| Accessor | `target`, `propertyKey`, `descriptor` | Wrap getter/setter or change accessor descriptor |
| Property/field (legacy) | `target`, `propertyKey` | Register field metadata; no initializer or descriptor access |
| Field (standard) | `undefined`, `ClassFieldDecoratorContext` | Transform an initialized value by returning an initializer function |
| Parameter | `target`, `propertyKey \| undefined`, `parameterIndex` | Register parameter metadata for later use |

## 12. A compact mental model

Think of a legacy decorator as a **class-definition-time hook** with a callback signature determined by the decorated element:

- A **method/accessor** decorator gets a descriptor it can wrap or alter.
- A **class** decorator gets the constructor it can inspect, mutate, or replace.
- A **property/parameter** decorator mainly records declaration metadata because it lacks a method-style descriptor or runtime argument value.
- A **factory** supplies configuration to any of these callbacks.
- Runtime behavior happens later through wrappers or other code that consumes the registered metadata.

## Modules covered

- `method_decorators.ts` — method descriptors, wrappers, `this`, return values, static vs instance methods.
- `accessor_decorators.ts` — accessor descriptors, getter/setter wrapping, factories, composition, descriptor flags.
- `class_decorators.ts` — constructor inspection, prototype mutation, replacement constructors, runtime/type differences.
- `parameter_decorators.ts` — parameter indexes, metadata registries, `WeakMap`, coordination with method decorators.
- `src/decorator/field_decorators.ts` — currently empty; legacy property behavior is described above.
- `src/decorators/field_decorators.ts` — standard field decorator example with initializer transforms and `addInitializer`.
