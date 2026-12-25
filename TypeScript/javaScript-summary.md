# JavaScript values, objects, and built-ins

## Values and the primitive/object distinction

The seven primitive types are **string, number, boolean, bigint, symbol, undefined, and null**. `typeof null` reports `"object"` for historical reasons; `null` is still primitive. Objects include ordinary objects, arrays, functions, dates, maps, sets, regular expressions, and class instances. Functions are objects that can also be called.

Primitives are immutable values. Assigning one copies its value. Object variables refer to objects, so two variables can refer to the same mutable object.

## Prototypes and chains

Objects have an internal `[[Prototype]]` relationship. Inspect it with `Object.getPrototypeOf`; primitives themselves do not have `[[Prototype]]`.

```text
array
  | [[Prototype]]
  v
Array.prototype
  | [[Prototype]]
  v
Object.prototype
  | [[Prototype]]
  v
null
```

An ordinary object starts at `Object.prototype`; a function starts at `Function.prototype`. Property lookup follows this chain until a property is found or `null` is reached. This is a language model, not a claim about physical memory layout.

## Wrappers, Number, and primitive property access

`Number(10)` returns the primitive number `10`; `new Number(10)` creates a wrapper object. Prefer primitives. The global `Number` is a function object; `Number.prototype` is a separate object used by Number wrapper instances.

```text
                         Number (function object)
                         /                    \\
 [[Prototype]] = Function.prototype     .prototype = Number.prototype
                                                   ^
                              [[Prototype]] of new Number(10)
```

`Object.getPrototypeOf(Number) === Function.prototype`, while `Object.getPrototypeOf(new Number(10)) === Number.prototype`.

`(10).toFixed(2)` works because property access on primitives follows language-defined behavior associated with their corresponding prototypes. “Boxing” is a useful conceptual explanation; it does not promise a permanent wrapper allocation. The method can also be called explicitly: `Number.prototype.toFixed.call(10, 2)`.

## Built-ins and property descriptors

Common built-in prototypes include `Number.prototype`, `String.prototype`, `Boolean.prototype`, `Array.prototype`, `Function.prototype`, and `Object.prototype`. Their methods are function objects and are generally non-enumerable.

`Object.keys(value)` lists own enumerable string keys. `Object.getOwnPropertyNames(value)` includes non-enumerable own string keys; `Object.getOwnPropertyDescriptors(value)` reveals flags such as `writable`, `enumerable`, and `configurable` (and a data value or accessors). A prototype can look empty in a console or through `Object.keys` while still having methods.

## Specification and engines

ECMAScript defines observable JavaScript behavior. Engines such as V8, SpiderMonkey, and JavaScriptCore implement it. Their internal representations, bytecode, JIT compilation, machine code, built-in implementations, and garbage collectors can differ while preserving specified behavior. Diagrams here show conceptual language relationships, not literal memory layouts.
