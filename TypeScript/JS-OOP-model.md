# Functions, `this`, constructors, and prototypes

## Functions and `this`

Functions are callable objects. A function exposes ordinary properties such as `name`, `length`, and (for constructable functions) `prototype`; its executable behavior is part of the language model, not a normal property. For ordinary functions, `this` depends on how the function is invoked:

| Invocation | `this` behavior |
| --- | --- |
| `fn()` | `undefined` in strict mode; global this in many sloppy script contexts |
| `obj.fn()` | `obj` |
| `fn.call(obj, ...)` / `fn.apply(obj, ...)` | supplied receiver |
| `fn.bind(obj)` | bound receiver on later calls |
| `new fn()` | newly created receiver, subject to constructor return rules |

`this` does not inherently mean “the current instance.” Arrow functions capture `this` lexically and cannot be constructors.

## `.prototype` and `[[Prototype]]` are different

For a constructor function `Hello`, `Hello.prototype` is an ordinary object used as the `[[Prototype]]` of instances created with `new Hello(...)`. The function object itself has a separate `[[Prototype]]` link.

```text
                    Hello (function object)
                   /                      \\
 [[Prototype]] = Function.prototype    .prototype = Hello.prototype
                                             ^
                                      [[Prototype]] of person
```

`Object.getPrototypeOf(Hello) === Function.prototype`; `Object.getPrototypeOf(person) === Hello.prototype`.

## Constructors, `new`, and lookup

An ordinary function can be used as a constructor. With `new`, JavaScript creates a receiver linked to the constructor's prototype, calls the function with that receiver as `this`, and returns the receiver unless the constructor explicitly returns an object. This is a learning model of the operation, not its literal implementation. Without `new`, a strict-mode normal call has `this === undefined`; writing `this.name` then fails because it assigns a property to `undefined`.

```text
person
  | [[Prototype]]
  v
Hello.prototype  (owns sayGoodbye; constructor normally refers to Hello)
  | [[Prototype]]
  v
Object.prototype
  | [[Prototype]]
  v
null
```

`person.constructor` is normally found through the chain; each instance does not own its own `constructor`. Property lookup checks the object first, then successive prototypes, stopping at a match or `null`.

The function object's own chain is separate:

```text
Hello -> Function.prototype -> Object.prototype -> null
```

Instance data such as `name` is usually stored on each instance. Methods placed on `Hello.prototype` are shared: `a.sayGoodbye === b.sayGoodbye` is true for instances from that constructor.

## Classes

`class` offers constructor and method syntax while instances still use prototypes. A class method such as `sayGoodbye` lives on `Hello.prototype`, and instances find it through `[[Prototype]]`. Classes also add semantics: class bodies are strict, class constructors require `new`, and methods are non-enumerable.
