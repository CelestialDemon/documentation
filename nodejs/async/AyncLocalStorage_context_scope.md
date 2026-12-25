# JavaScript execution and Node.js AsyncLocalStorage

A technical reference covering lexical scope, execution contexts, asynchronous programming, the event loop and asynchronous context propagation.

## 1. Technical glossary

| Concept | Definition |
|---|---|
| Identifier | A name used in source code, such as `count` or `requestId`. |
| Value | A JavaScript primitive or object. |
| Binding | An association between a name and a value in an environment. It may have rules concerning initialization and reassignment. |
| Reference | A means of referring to an entity, such as an object or environment. A conceptual reference is not necessarily a physical memory pointer. ECMAScript also defines a separate internal Reference Record for evaluating expressions such as identifiers and property accesses. |
| Scope | The region of code in which a binding is accessible. |
| Lexical scope | Scope determined by the structure of the source code, rather than the sequence of function calls. |
| Environment Record | An ECMAScript specification structure that manages bindings and has an `[[OuterEnv]]` link to an enclosing environment. |
| Lexical environment | The environment used to resolve identifiers during execution. Modern ECMAScript models this using Environment Records. |
| Function object | A callable JavaScript object that retains information about its code and, for ordinary ECMAScript functions, its defining environment. |
| Closure | A function together with access to its defining lexical environment. |
| Execution context | Specification-level state needed to evaluate code, including environment references, realm and evaluation state. |
| Call stack | The stack of execution contexts involved in the current synchronous execution. |
| Callback | A function supplied to another operation for invocation, either immediately or later. |
| Continuation | The remaining execution to perform after a suspension or asynchronous operation. |
| Synchronous execution | Execution in which the caller does not continue past an operation until that operation returns or throws. |
| Asynchronous programming | A model that separates initiation from completion handling, allowing other work to proceed in the meantime. |
| Blocking | Preventing a thread from progressing with other work while an operation runs or waits. |
| Concurrency | Managing multiple operations whose lifetimes overlap. |
| Parallelism | Executing multiple operations simultaneously. |
| Event loop | Runtime mechanism that coordinates the execution of ready callbacks and events. |
| Microtask | A queued job, such as a promise reaction or `queueMicrotask` callback, processed at microtask checkpoints. |
| Macrotask | Informal term for a larger scheduled task; Node.js has several phase-specific queues rather than one universal macrotask queue. |
| Async resource | A runtime entity associated with an asynchronous operation, such as a timer or promise; it can carry execution-related metadata. |
| Async context | Runtime state associated with a logical execution flow and propagated across supported asynchronous boundaries. |
| AsyncLocalStorage (ALS) | Node.js API for associating application data with the current asynchronous context. |
| Store | The application-provided value associated with an ALS instance in a particular context. |
| AsyncContextFrame | An internal structure in modern Node.js that associates ALS instances with their stores. |
| AsyncResource | Public Node.js class for establishing and restoring an asynchronous resource's execution context. |
| Garbage collection | Automatic reclamation of memory that is no longer reachable. |

**Terminology note:** “Execution scope” is ambiguous. Prefer *lexical scope*, *execution context*, or *asynchronous context*, depending on what you mean.

## 2. Bindings, values and environments

```js
let count = 10;
const user = { name: 'Ada' };
```

`count` and `user` are identifiers. Their declarations establish bindings. The first binding holds a number, and the second holds an object value. A binding is not necessarily a JavaScript object: it is an abstraction that can be imagined as a named slot.

```ts
// Conceptual model, not V8 source code
interface Binding {
  value: unknown;
  mutable: boolean;
  initialized: boolean;
}
interface EnvironmentRecord {
  bindings: Map<string, Binding>;
  outer: EnvironmentRecord | null;
}
```

This model is most useful for ordinary declarative environments; real specification records also support other kinds of bindings, including indirect module imports and object-backed environments.

```js
const a = { count: 0 };
const b = a;
b.count++;
console.log(a.count); // 1
// a = {};           // TypeError
```

There are two bindings but one shared object. `const` prevents reassignment, not mutation of that object. A `let` binding can also exist before initialization (the temporal dead zone).

## 3. Lexical scope and closures

```js
const x = 10;
function print() { console.log(x); }
function execute() {
  const x = 20;
  print();
}
execute(); // 10
```

`print` resolves `x` through its defining environment, not the environment of its caller. The environment chain and the call stack are different structures.

```js
function createCounter() {
  let count = 0;
  return () => ++count;
}
const counter = createCounter();
console.log(counter()); // 1
console.log(counter()); // 2
```

The outer invocation has returned, but its binding remains accessible through the closure. The function retains access to the binding, not a frozen copy of its initial value.

```text
counter binding --> function object
                         |
                         | [[Environment]]
                         v
                   retained environment
                   count --> 2
                         |
                         v
                   enclosing environment
```

## 4. JavaScript execution structures: bottom to top

The following is a conceptual reference graph, not a strict containment hierarchy or physical memory layout.

| Layer | References or contents |
|---|---|
| Value | Primitive data or an object with identity and properties. |
| Binding | Associated value and binding semantics. |
| Environment Record | Bindings and `[[OuterEnv]]`. |
| Function object | Executable code, `[[Environment]]`, realm and other internal slots. |
| Execution context | Current function (if any), lexical/variable/private environments, realm and evaluation state. |
| Execution context stack | Execution contexts participating in synchronous execution. |

```ts
interface FunctionObject {
  code: unknown;
  environment: EnvironmentRecord;
}
interface ExecutionContext {
  function: FunctionObject | null;
  lexicalEnvironment: EnvironmentRecord;
  variableEnvironment: EnvironmentRecord;
  privateEnvironment: unknown;
  realm: unknown;
  evaluationState: unknown;
}
type ExecutionContextStack = ExecutionContext[];
```

`LexicalEnvironment` and `VariableEnvironment` may refer to the same record or different records. The latter is relevant to `var` declarations. The `this` binding is handled through appropriate environment records. These structures are not directly accessible as ordinary JavaScript objects.

```js
const x = 10;
function outer() {
  const y = 20;
  function inner() {
    const z = 30;
    console.log(x, y, z);
  }
  inner();
}
outer();
```

```text
CALL STACK                         ENVIRONMENT CHAIN
(top) inner execution -----------> inner environment: z = 30
           |                                | [[OuterEnv]]
      outer execution -----------> outer environment: y = 20
           |                                | [[OuterEnv]]
      enclosing execution -------> enclosing environment: x = 10
(bottom)
```

The two chains align here because `inner` is defined and invoked inside `outer`. They need not align in general, as the `print` example demonstrated. Engine optimizations may eliminate or rearrange physical storage while preserving the specified behavior.

## 5. Asynchrony, concurrency and parallelism

Asynchrony does not imply parallel execution. It is especially valuable when an operation must wait for external work.

```js
console.log('A');
setTimeout(() => console.log('C'), 1000);
console.log('B');
// A, B, C
```

A timer schedules a callback; it does not run JavaScript continuously while waiting. A timer delay is a threshold, not an exact execution deadline.

By contrast:

```js
async function calculate() {
  let sum = 0;
  for (let i = 0; i < 10_000_000; i++) sum += i;
  return sum;
}
calculate();
console.log('Done scheduling');
```

The loop runs synchronously on the calling JavaScript thread. The `async` keyword changes the return/completion protocol but does not move computation onto another thread. `setImmediate(calculate)` merely postpones the computation; it still blocks while executing.

Node.js can nevertheless overlap work without application-created child processes:

| Operation | Typical execution mechanism |
|---|---|
| JS loops, JSON parsing | Current JavaScript thread |
| Network I/O | OS networking and event notification |
| Async filesystem APIs, selected crypto and compression APIs | libuv worker pool |
| Timers | Runtime scheduling; callback runs on JS thread |
| `worker_threads` | Separate JavaScript threads / isolates |
| `child_process` | Separate OS processes |

Two independent one-second database queries may complete in roughly one second when initiated concurrently, assuming the database can process both concurrently. The JavaScript thread can serve other work while waiting.

For CPU-heavy work, divide it into chunks and yield between them using `setImmediate`, or use workers for actual parallel computation. Yielding improves responsiveness, not necessarily throughput.

## 6. The Node.js event loop

A conceptual cycle (not an exact implementation trace):

```text
 timers -> pending callbacks -> idle/prepare -> poll -> check -> close callbacks
    ^                                                              |
    +--------------------------------------------------------------+
```

Modern libuv (Node.js 20 onward) processes timers after poll rather than both before and after it as in earlier versions; the cycle above is a phase overview, not a guarantee of the starting point or exact timing.

| API | Scheduling mechanism |
|---|---|
| `process.nextTick(fn)` | Node-specific next-tick queue, not an event loop phase |
| `Promise.then(fn)`, `queueMicrotask(fn)` | V8 microtask queue |
| `await` continuation | Promise job / microtask |
| `setTimeout`, `setInterval` | Timer scheduling |
| `setImmediate` | Check phase queue |
| Many I/O callbacks | Poll or other applicable event loop phases |

Node processes next-tick and microtask work at appropriate checkpoints between JavaScript callbacks. At ordinary CommonJS top level, next-tick callbacks precede promise microtasks; top-level ES modules may exhibit different ordering.

### `setImmediate()` and FIFO

```js
setImmediate(() => console.log('A'));
setImmediate(() => console.log('B'));
setImmediate(() => console.log('C'));
// A, B, C
```

The callbacks join the immediate queue in registration order, not at the front. An immediate scheduled from within an executing immediate runs on a subsequent loop iteration.

```js
// CommonJS (.cjs)
console.log('Sync');
setImmediate(() => console.log('Immediate'));
Promise.resolve().then(() => console.log('Promise'));
process.nextTick(() => console.log('NextTick'));
queueMicrotask(() => console.log('Microtask'));
// Sync, NextTick, Promise, Microtask, Immediate
```

At top level, `setTimeout(fn, 0)` versus `setImmediate(fn)` does not have a universal order. Inside a normal I/O callback, the immediate runs first:

```js
const fs = require('node:fs');
fs.readFile(__filename, () => {
  setTimeout(() => console.log('Timeout'), 0);
  setImmediate(() => console.log('Immediate'));
});
```

## 7. AsyncLocalStorage: the public model

ALS provides implicit access to operation-specific data. It does not schedule work, parallelize computation or change JavaScript lexical scope.

```js
import { AsyncLocalStorage } from 'node:async_hooks';
const als = new AsyncLocalStorage();

function log() { console.log(als.getStore()?.requestId); }
function repository() { setTimeout(log, 50); }
function service() { repository(); }

als.run({ requestId: 'A' }, service);
als.run({ requestId: 'B' }, service);
console.log(als.getStore()); // undefined (assuming no enclosing context/default)
// Later: A and B, each in its own timer context
```

`run(store, callback, ...args)` invokes the callback **synchronously**. It establishes the store for the duration of the invocation, restores the previous association on return or throw, and allows asynchronous operations created inside to inherit the context. The callback's return value is returned by `run`.

Nested calls, functions in other modules, promises, `await`, timers, immediates and other supported async APIs can access the same store through the same ALS instance. You do not need to call `run` again for every function. Worker threads do not automatically inherit it. Custom scheduling mechanisms may require explicit context propagation.

The store is any JavaScript value. With TypeScript:

```ts
import { AsyncLocalStorage } from 'node:async_hooks';
interface RequestContext { requestId: string; userId: number }
const als = new AsyncLocalStorage<RequestContext>();
```

Common uses: request-scoped logging, tracing, transaction propagation, tenant information and per-request caching. Avoid relying on hidden context for security checks without explicit validation.

## 8. Internal async context structure

Modern Node.js uses a frame-based implementation. Conceptually:

```ts
type AsyncContextFrame = Map<AsyncLocalStorage<unknown>, unknown>;
```

The ALS instance is the key, not a container listing every request. The runtime's active frame determines which value is returned for that key.

```text
                    SAME ALS INSTANCES
                   requestALS   authALS
                       |           |
Frame A                v           v
  Map: requestALS --> { requestId: 'A' }
       authALS    --> { userId: 42 }

Frame B
  Map: requestALS --> { requestId: 'B' }
       authALS    --> { userId: 78 }
```

When a new frame is constructed, existing associations may be inherited through shallow map copying, with the relevant ALS entry changed. Store objects themselves are not deep-copied. Implementations can optimize this behavior.

Simplified lookup:

```js
getStore() {
  const frame = getCurrentAsyncFrame();
  return frame?.get(this);
}
```

This omits details such as configured default values. Modern versions use V8 continuation-preserved embedder data to maintain active context. Older Node.js implementations use different internals. These are not public API contracts.

### How timer inheritance works

```text
1. als.run(storeA, callback) activates frame A
2. callback creates a timer
3. timer retains a reference to frame A
4. run returns; previous frame is restored
5. timer becomes ready; runtime activates frame A
6. timer callback executes; als.getStore() resolves storeA
7. runtime restores the preceding frame
```

The function object is not modified. It is the resource or continuation that retains the async context. This explains why the same function can observe different stores on different invocations.

## 9. `AsyncLocalStorage.bind(fn)` in detail

The method returns a function that invokes `fn` in the async context active at binding time. It does **not** create another ALS instance, copy the store, capture the caller's local variables or preserve the caller's call stack.

```js
const als = new AsyncLocalStorage();
function print() { console.log(als.getStore()); }
const bound = als.run({ id: 'A' }, () => AsyncLocalStorage.bind(print));

print(); // undefined
als.run({ id: 'B' }, () => {
  print(); // { id: 'B' }
  bound(); // { id: 'A' }
  print(); // { id: 'B' }
});
```

In modern Node.js the implementation delegates to `AsyncResource.bind()`. Conceptually, the reference graph is:

```text
bound function
  |-- original fn --> [[Environment]] --> lexical bindings
  |
  +-- AsyncResource --> captured AsyncContextFrame
                              |-- als1 --> store1
                              +-- als2 --> store2
```

A conceptual implementation using the public resource API:

```js
import { AsyncResource } from 'node:async_hooks';
function bind(fn) {
  const resource = new AsyncResource('BoundFunction');
  return function (...args) {
    return resource.runInAsyncScope(fn, this, ...args);
  };
}
```

The wrapper restores the captured context during invocation and restores the caller's context afterward. The ordinary lexical environment of `fn` is unchanged.

### Why it is static

`AsyncLocalStorage.bind()` captures the current context across storage instances, not only one store.

```js
const requestALS = new AsyncLocalStorage();
const authALS = new AsyncLocalStorage();
const bound = requestALS.run({ id: 'A' }, () =>
  authALS.run({ userId: 42 }, () =>
    AsyncLocalStorage.bind(() => {
      console.log(requestALS.getStore()); // { id: 'A' }
      console.log(authALS.getStore());    // { userId: 42 }
    })
  )
);
bound();
```

The first argument to `run` is just one store. The frame is the set of associations. A captured frame retains references to the same store objects, so mutations to those objects can be observed by bound functions.

## 10. Access from outside a context

ALS does not provide `getAll`, `entries`, or lookup by request ID. `getStore()` resolves the current context only. With default configuration and no active association, it returns `undefined`.

### A registry for direct data access

```js
const registry = new Map();
const store = { requestId: 'A' };
registry.set('A', store);
als.run(store, () => { /* work */ });
console.log(registry.get('A')); // same object
registry.delete('A');
```

### A snapshot for executing arbitrary code in a captured context

```js
const enterA = als.run({ id: 'A' }, () => AsyncLocalStorage.snapshot());
console.log(enterA(() => als.getStore())); // { id: 'A' }
```

Unlike `bind`, which fixes the target function, a snapshot returns a runner accepting the function to execute. A registry of snapshots can support explicit context lookup by ID, but it is your own registry, not a native ALS feature.

Remove registry entries when no longer needed. Retaining snapshots, bound callbacks or long-running intervals can also retain store objects. Garbage collection depends on reachability, not merely on whether `run()` has returned.

## 11. Async resources and inspection

`AsyncResource` is public; many built-in resource classes are internal. `setTimeout()` returns a `Timeout` object; `setImmediate()` returns an `Immediate` object. Their internal fields and symbols are version-dependent.

```js
import { AsyncLocalStorage, AsyncResource } from 'node:async_hooks';
const als = new AsyncLocalStorage();
const resource = als.run({ id: 'A' }, () => new AsyncResource('Custom'));
resource.runInAsyncScope(() => console.log(als.getStore())); // { id: 'A' }
resource.emitDestroy(); // when this custom resource is finished
```

`runInAsyncScope` invokes synchronously; it does not enqueue the function. Custom asynchronous abstractions can use resources to associate later execution with the proper context.

For diagnostics, `createHook` exposes lifecycle events, including `init(asyncId, type, triggerAsyncId, resource)`, `before`, `after`, `destroy` and `promiseResolve`.

```js
import { createHook } from 'node:async_hooks';
import { writeSync } from 'node:fs';
const hook = createHook({
  init(id, type, triggerId, resource) {
    writeSync(1, `${id} ${type} triggered by ${triggerId}\n`);
  }
}).enable();
setTimeout(() => hook.disable(), 10);
```

Use synchronous logging in hooks to avoid creating recursive async events. `executionAsyncId()`, `triggerAsyncId()` and `executionAsyncResource()` provide additional diagnostic information. Async IDs are runtime identifiers, not application request IDs. Node discourages general-purpose reliance on the lower-level hooks; prefer ALS for context tracking.

## 12. A minimal mental implementation

This teaching example models dynamic context activation and timer capture. It is not a replacement for ALS and does not support general promise propagation.

```js
let current;
function run(store, fn) {
  const previous = current;
  current = store;
  try { return fn(); }
  finally { current = previous; }
}
function getStore() { return current; }
function bind(fn) {
  const captured = current;
  return function (...args) {
    return run(captured, () => fn.apply(this, args));
  };
}
function contextualTimeout(fn, delay) {
  return setTimeout(bind(fn), delay);
}
run({ id: 'A' }, () => contextualTimeout(() => console.log(getStore()), 10));
console.log(getStore()); // undefined; later { id: 'A' }
```

The real runtime integrates capture and restoration with async resources and continuations; merely setting a global variable around an async function does not accomplish that.

## 13. Final comparison and practical API reference

| Mechanism | What it does |
|---|---|
| Lexical lookup | Finds an identifier through the environment chain determined by source code. |
| Closure | Retains access to defining bindings. |
| Call stack | Tracks currently executing invocations. |
| Event loop | Determines when ready callbacks execute. |
| ALS | Determines which contextual store is visible to a given execution flow. |
| `run(store, fn)` | Establishes one store association and invokes `fn`. |
| `getStore()` | Reads the association for this ALS instance in the active context. |
| `AsyncLocalStorage.bind(fn)` | Returns a function that executes in the captured context. |
| `AsyncLocalStorage.snapshot()` | Returns a reusable runner for a captured context. |
| `enterWith(store)` | Changes the current context for the remainder of synchronous execution and subsequent async work; prefer `run` for isolation. |
| `exit(fn)` | Executes a callback outside this ALS instance's current store context; check version-specific status. |
| `disable()` | Disables this instance's active contexts; not ordinary per-request cleanup. |
| `AsyncResource.runInAsyncScope(fn)` | Runs a function in the resource's context. |
| External `Map` | Provides explicit lookup by application ID, if required. |

**Central mental model:** JavaScript resolves ordinary variables through lexical environments. Node.js separately propagates asynchronous context through resources and continuations. ALS is a key for looking up a store in that context. Binding a function captures the context, not the entire JavaScript execution state.

## 14. References and further reading

Public API behavior and internal implementation should be distinguished. The following official sources provide the basis for further study; GitHub `main` is a moving branch.

- [Node.js — Asynchronous context tracking](https://nodejs.org/docs/latest/api/async_context.html) (latest docs checked: v26.13.1)
- [Node.js — Async hooks](https://nodejs.org/docs/latest/api/async_hooks.html)
- [Node.js — Timers](https://nodejs.org/docs/latest/api/timers.html)
- [Node.js — Event loop, timers and nextTick](https://nodejs.org/en/learn/asynchronous-work/event-loop-timers-and-nexttick)
- [Node.js — Don't block the event loop](https://nodejs.org/en/learn/asynchronous-work/dont-block-the-event-loop)
- [ECMAScript — Executable code and execution contexts](https://tc39.es/ecma262/multipage/executable-code-and-execution-contexts.html)
- [ECMAScript — Ordinary and exotic objects](https://tc39.es/ecma262/multipage/ordinary-and-exotic-objects-behaviours.html)
- [Node.js source — AsyncContextFrame](https://github.com/nodejs/node/blob/main/lib/internal/async_context_frame.js)
- [Node.js source — ALS frame implementation](https://github.com/nodejs/node/blob/main/lib/internal/async_local_storage/async_context_frame.js)
- [Node.js source — AsyncResource](https://github.com/nodejs/node/blob/main/lib/async_hooks.js)
- [Node.js source — timers](https://github.com/nodejs/node/blob/main/lib/internal/timers.js)

The TypeScript interfaces, diagrams and mental implementation in this document are explanatory abstractions. Code snippets are independent examples unless explicitly connected; they are not a single executable program.
