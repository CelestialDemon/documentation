# NestJS Interceptors and RxJS

## 1. What is an interceptor?

A NestJS **interceptor** wraps route-handler execution. It can run logic **before** the handler, inspect or transform the result **after** the handler, handle errors, and sometimes replace execution entirely (for example, with a cached response).

Typical uses include logging, timing, response shaping, caching, and request enrichment.

```ts
import {
  Injectable,
  NestInterceptor,
  ExecutionContext,
  CallHandler,
} from '@nestjs/common';
import { Observable, tap } from 'rxjs';

@Injectable()
export class LoggingInterceptor implements NestInterceptor {
  intercept(context: ExecutionContext, next: CallHandler): Observable<unknown> {
    console.log('Before handler');

    return next.handle().pipe(
      tap(() => console.log('Handler emitted a value')),
    );
  }
}
```

`context` provides information about the current execution. `next.handle()` exposes the **remaining execution pipeline** as an Observable; it is not necessarily just a raw Promise returned by the controller.

## 2. What is RxJS?

**RxJS (Reactive Extensions for JavaScript)** is a library for composing and processing streams of values with **Observables**.

- A **Promise** settles once, with one result or error.
- An **Observable** can emit zero, one, or many values, then complete or error.
- Observables can be synchronous or asynchronous; they are not simply Promise wrappers.
- Many Observables are *lazy*: their producer starts when subscribed to.
- A subscription can be unsubscribed from; this does not guarantee that every underlying operation is cancellable.

```ts
import { Observable } from 'rxjs';

const numbers$ = new Observable<number>((subscriber) => {
  subscriber.next(1);
  subscriber.next(2);
  subscriber.next(3);
  subscriber.complete();
});

numbers$.subscribe({
  next: (value) => console.log(value),
  error: (error) => console.error(error),
  complete: () => console.log('Done'),
});
```

The `$` suffix is a naming convention for Observables.

### Operators and `pipe()`

Operators transform or react to the emissions of a stream:

```ts
import { of, filter, map } from 'rxjs';

of(1, 2, 3, 4, 5)
  .pipe(
    filter((n) => n % 2 === 0),
    map((n) => n * 10),
  )
  .subscribe(console.log); // 20, 40
```

Common operators:

| Operator | Purpose |
| --- | --- |
| `map()` | Transform each emitted value |
| `tap()` | Perform a side effect without changing values |
| `filter()` | Emit only values meeting a condition |
| `catchError()` | Recover from or rethrow a stream error |
| `finalize()` | Run cleanup on completion, error, or unsubscription |
| `timeout()` | Error if the stream exceeds a timing constraint |
| `switchMap()` | Switch to a new inner stream, unsubscribing from the previous one |
| `mergeMap()` | Subscribe to inner streams concurrently |
| `concatMap()` | Process inner streams sequentially |
| `scan()` | Accumulate values into running state, emitting each intermediate result |

### Streams that emit over time: `interval` and `timer`

`interval(ms)` returns an `Observable<number>` that emits `0`, `1`, `2`… once per period. The first value arrives after the first period, not at time 0, and the stream never completes on its own:

```ts
import { interval, take } from 'rxjs';

interval(1000).pipe(take(3)).subscribe((n) => console.log(n));
// after 1s: 0, after 2s: 1, after 3s: 2, then complete
```

`timer` has two forms. `timer(2000)` emits `0` once after 2 seconds and completes. `timer(0, 1000)` emits right away and then once per second.

The number is often just a tick, so operators usually replace it with the real work:

```ts
timer(0, 5000).pipe(
  switchMap(() => ajax.getJSON<Status>('/api/status')), // ignore the number, make a request
).subscribe(render);
```

### Values flow through operators in order

Each operator only receives what the previous operator emitted. When `filter` rejects a value, that value is dropped: it never reaches later operators or the subscriber, and nothing replaces it.

```ts
interval(1000).pipe(
  filter((n) => n % 2 === 0), // odd numbers stop here
  map((n) => n * 10),         // only ever receives even numbers
).subscribe(console.log);
```

Placing `map` before `filter` makes it run on every value, including the ones that will be dropped. Put expensive work after a `filter` so it only runs for values that pass.

### Observer objects and `this`

An arrow function does not have its own `this`. Inside an object literal, `this` in an arrow function refers to the surrounding scope, not the object. If an observer needs state, use method shorthand:

```ts
const observer = {
  counter: 0,
  next(x: number) {
    console.log(`Value: ${x}, Counter: ${++this.counter}`);
  },
  complete() {
    console.log('Completed');
  },
};

numbers$.subscribe(observer);
```

Passing the method on its own loses `this`, so `numbers$.subscribe(observer.next)` fails. Use `observer.next.bind(observer)` in that case. For reusable stateful observers, implement `Observer<number>` in a class. To count inside the stream instead, use `map((x, index) => ...)` for the position or `scan()` for running state.

## 3. Is an Observable just `async/await` with an after-function?

**For a typical HTTP controller that returns one result, that is a useful mental model.**

An ordinary wrapper might look like:

```ts
async function wrapper() {
  console.log('Before');
  const result = await getUser();
  console.log('After');
  return { success: true, data: result };
}
```

An interceptor can express similar behavior:

```ts
intercept(context: ExecutionContext, next: CallHandler) {
  console.log('Before');
  return next.handle().pipe(
    map((data) => ({ success: true, data })),
  );
}
```

But the abstractions differ:

- `promise.then(transform)` is conceptually similar to `observable.pipe(map(transform))` **when the Observable emits one value**.
- `map()` runs **for every emission**, not only once when an entire stream finishes.
- `tap()` observes emissions without changing them.
- Observables can represent ongoing events, compose multiple asynchronous sources, and support unsubscription.

NestJS supports controller handlers that return plain values, Promises, or Observables. Interceptors get a consistent Observable interface through `next.handle()`. In normal NestJS HTTP handling, the framework consumes the returned Observable: **you should return it, not manually subscribe in the interceptor**.

## 4. Modify the request before controller execution

You can access the HTTP request with:

```ts
const request = context.switchToHttp().getRequest();
```

The method is `switchToHttp().getRequest()`, **not** `request.switch().http()`.

```ts
import {
  Injectable,
  NestInterceptor,
  ExecutionContext,
  CallHandler,
} from '@nestjs/common';
import { Observable, map } from 'rxjs';

@Injectable()
export class EnrichRequestInterceptor implements NestInterceptor {
  intercept(context: ExecutionContext, next: CallHandler): Observable<unknown> {
    const request = context.switchToHttp().getRequest();

    // Runs before the controller handler and its parameter pipes.
    request.customData = 'Hello from interceptor';

    return next.handle().pipe(
      map((data) => ({ success: true, data })),
    );
  }
}
```

The controller can access the same request object:

```ts
import { Controller, Get, Req, UseInterceptors } from '@nestjs/common';
import { EnrichRequestInterceptor } from './enrich-request.interceptor';

@Controller('users')
@UseInterceptors(EnrichRequestInterceptor)
export class UsersController {
  @Get()
  findAll(@Req() request: any) {
    console.log(request.customData); // Hello from interceptor
    return [{ id: 1, name: 'Alice' }];
  }
}
```

It is technically possible to mutate `request.body`, `request.params`, `request.query`, or request headers before the handler. Use care: these are raw incoming values, and modifying them may affect validation and downstream assumptions. Changing the server-side request headers **does not change what the client originally sent**. Prefer pipes for validation and input transformation, guards for authorization, and middleware for general request preprocessing.

## 5. Why isn't the request passed into `next.handle()`?

Because NestJS already maintains the execution context for the request. `next.handle()` advances the downstream pipeline; it does **not** need a request argument.

At a high level:

1. NestJS receives the HTTP request.
2. Middleware and guards run.
3. The interceptor accesses and optionally enriches the request.
4. Calling `next.handle()` allows the remaining interceptors, pipes, and handler to execute.
5. NestJS resolves controller arguments using parameter decorator metadata.
6. The handler returns a value, Promise, or Observable.
7. Interceptor operators can process the downstream emissions before NestJS sends the response.

For example:

```ts
@Post(':id')
createUser(
  @Param('id') id: string,
  @Body('name') name: string,
  @Headers('authorization') token: string,
) {
  return { id, name };
}
```

Conceptually, NestJS reads `request.params.id`, `request.body.name`, and `request.headers.authorization`, applies applicable pipes, and invokes the method with those arguments. You do not manually pass the request through the interceptor.

### Dependency injection vs. parameter resolution

These are related framework features, but **not the same mechanism**:

- **Dependency injection (DI)** supplies class dependencies, such as `UsersService` through a controller constructor.
- **Route parameter resolution** uses metadata from `@Body()`, `@Param()`, `@Query()`, `@Headers()`, `@Req()`, etc., to construct arguments for each handler invocation.

```ts
@Controller('users')
export class UsersController {
  constructor(private readonly usersService: UsersService) {} // DI

  @Get(':id')
  findOne(@Param('id') id: string) { // Request parameter resolution
    return this.usersService.findOne(id);
  }
}
```

## 6. Request lifecycle and interceptor nesting

A simplified successful HTTP request lifecycle:

```text
Request
  -> Middleware
  -> Guards
  -> Interceptors (before; outer to inner)
  -> Pipes / argument resolution
  -> Controller handler (typically calls services)
  -> Interceptors (response processing; inner to outer)
  -> HTTP response
```

Exception filters handle uncaught exceptions on error paths; they are not a normal final step on successful requests. Multiple interceptors nest around the handler, so the ordering of their before- and after-logic differs.

## 7. Practical interceptor patterns

### Transform the response

```ts
import { map } from 'rxjs';

return next.handle().pipe(
  map((data) => ({ success: true, data })),
);
```

This is intended for normal JSON responses, not streaming responses or manually managed HTTP responses.

### Log without changing the response

```ts
import { tap } from 'rxjs';

return next.handle().pipe(
  tap((data) => console.log('Returned:', data)),
);
```

### Measure execution time (including errors)

```ts
import { finalize } from 'rxjs';

const startedAt = Date.now();
return next.handle().pipe(
  finalize(() => console.log(`Elapsed: ${Date.now() - startedAt}ms`)),
);
```

### Log and rethrow errors

```ts
import { catchError, throwError } from 'rxjs';

return next.handle().pipe(
  catchError((error) => {
    console.error('Handler failed:', error);
    return throwError(() => error);
  }),
);
```

## 8. Applying an interceptor

At method level:

```ts
@Get()
@UseInterceptors(LoggingInterceptor)
findAll() {
  return this.usersService.findAll();
}
```

At controller level:

```ts
@Controller('users')
@UseInterceptors(LoggingInterceptor)
export class UsersController {}
```

Globally, you can register it through `APP_INTERCEPTOR` so NestJS dependency injection remains available:

```ts
import { Module } from '@nestjs/common';
import { APP_INTERCEPTOR } from '@nestjs/core';

@Module({
  providers: [
    { provide: APP_INTERCEPTOR, useClass: LoggingInterceptor },
  ],
})
export class AppModule {}
```

## 9. When to use which NestJS feature

| Feature | Main job |
| --- | --- |
| Middleware | General preprocessing of incoming requests |
| Guards | Decide whether a request can proceed |
| Pipes | Validate and transform handler arguments |
| Interceptors | Wrap handler execution, enrich context, process results/errors |
| Exception filters | Turn uncaught exceptions into appropriate responses |

## 10. Final mental model

**An interceptor is a wrapper around NestJS's downstream handler pipeline.** Before `next.handle()`, it can inspect or modify the existing request context. `next.handle()` does not need the request as an argument because NestJS already manages it and resolves handler parameters from decorators. Afterward, RxJS operators process the Observable representing downstream execution.

For simple REST endpoints, this often feels like `await handler(); transform(result)`. RxJS is more general, though: it handles streams of values, errors, composition, and unsubscription—not merely Promise resolution.
