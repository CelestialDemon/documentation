# NestJS: exception filters

Study notes on what exception filters are, what they add on top of `HttpException`, how they're triggered and bound, and when a global filter really sees every error. Companion to `exceptions.md`.

Based on the official docs: https://docs.nestjs.com/exception-filters

---

## 1. Definition

An **exception filter** is a class that Nest calls when an error is thrown while a request is being handled and nothing in your code caught it. The filter decides what the client gets for that error: the status code, the body, and whether to log it.

- `@Catch(SomeType)` says **which errors** it handles.
- Its `catch(exception, host)` method says **what to do** with them.

Put simply: **your code throws the error, and the filter turns it into a response.**

You never call a filter yourself. Nest calls it.

---

## 2. What filters offer that `HttpException` doesn't

`HttpException` (see `exceptions.md`) describes **one error**, at the place where you throw it. A filter controls **how errors become responses**, in one place, for many errors at once.

| Need | `HttpException` alone | Exception filter |
|---|---|---|
| Set status and message for one error you throw | ✅ | ✅ |
| Same response format for **every** error (add `path`, `timestamp`, request id) | ❌ you'd repeat it in every `throw` | ✅ one place |
| Access the **request** (`url`, `method`, headers, user) | ❌ | ✅ through `ArgumentsHost` |
| Handle errors **you didn't throw** (Prisma, libraries, `JSON.parse`, `fetch`) | ❌ they become 500 | ✅ `@Catch(Prisma.PrismaClientKnownRequestError)` |
| Decide the status of an error that has **none** | ❌ | ✅ your rule |
| **Log** `HttpException`s / send errors to Sentry | ❌ the built-in filter doesn't log them | ✅ |
| Send something other than JSON (HTML page, redirect, custom headers) | ❌ | ✅ you control `response` |
| Different behaviour per route or controller | ❌ | ✅ method / controller scope |
| Work across HTTP, WebSockets and microservices | — | ✅ `host.getType()` |

They work together: **exceptions describe what went wrong; filters decide how it's reported.**

---

## 3. Anatomy of a filter

```ts
// common/filters/http-exception.filter.ts
import { ArgumentsHost, Catch, ExceptionFilter, HttpException } from '@nestjs/common';
import type { Request, Response } from 'express';

@Catch(HttpException)                                // 1. which errors
export class HttpExceptionFilter implements ExceptionFilter {
  catch(exception: HttpException, host: ArgumentsHost) {   // 2. what to do
    const ctx = host.switchToHttp();
    const response = ctx.getResponse<Response>();
    const request = ctx.getRequest<Request>();
    const status = exception.getStatus();

    response.status(status).json({                   // 3. you must send the response
      statusCode: status,
      timestamp: new Date().toISOString(),
      path: request.url,
    });
  }
}
```

- **`@Catch(A, B, …)`**: one type or several. `@Catch()` with no arguments catches **everything**.
- **`ExceptionFilter<T>`**: the interface, with `catch(exception: T, host: ArgumentsHost)`.
- **`ArgumentsHost`**: gives access to the arguments of the current context. `switchToHttp()` → request/response; `switchToWs()` and `switchToRpc()` for WebSockets and microservices; `host.getType()` tells you which.
- The filter **owns the response**. If it doesn't send one, the request hangs.
- With Fastify (`@nestjs/platform-fastify`), use `response.send()` and import types from `fastify`. Or use `HttpAdapterHost` (§8) to stay platform-agnostic.

---

## 4. How a filter is triggered

Nest wraps every route in a `try/catch`. When something throws:

```
throw new NotFoundException()        ← in a service
        │  (moves up the call stack: service → controller → pipes → guards…)
        ▼
Nest's try/catch around the route    ← the only catch point
        │
        ▼
ExceptionsHandler (the dispatcher)
        │
        ├─ checks the filters bound for THIS route, narrowest first:
        │     method → controller → global
        │     test: error instanceof <one of the @Catch types>?  (@Catch() always matches)
        │     first match → that filter's catch() runs → done
        │
        └─ no match → Nest's built-in filter
                       (HttpException → its status; else → 500)
```

Key points:

- `@Catch(X)` doesn't make the filter "listen" for anything. It's a **label** the dispatcher checks with `instanceof`.
- **Only one filter runs per error.** Filters don't chain. Once one matches, the others never see the error.
- One filter handles **all** HTTP statuses because they're all the same class (`HttpException`) with a different number inside. `@Catch(HttpException)` matches `NotFoundException`, `ConflictException`, your `DepartmentNotFoundException`… through inheritance, and the filter reads the status with `getStatus()`.

Internally, `@Catch(...)` stores the types as metadata on the filter class, and `@UseFilters(...)` stores the filters as metadata on the controller or method. When routes are registered, Nest reads both and builds the handler for each route (`node_modules/@nestjs/core/router/router-proxy.ts`, `router-exception-filters.ts`, `node_modules/@nestjs/core/exceptions/exceptions-handler.ts`).

---

## 5. Binding: when a filter is global and when it isn't

A filter does nothing until you bind it. **Where** you bind it decides its scope.

### 5.1 Method scope (not global)

```ts
@Post()
@UseFilters(HttpExceptionFilter)
async create(@Body() dto: CreateDepartmentDto) { … }
```

Only errors from **this route**.

### 5.2 Controller scope (not global)

```ts
@UseFilters(HttpExceptionFilter)
@Controller('departments')
export class DepartmentsController { … }
```

Errors from **every route in this controller**.

Class or instance? `@UseFilters()` accepts both (`HttpExceptionFilter` or `new HttpExceptionFilter()`). Prefer the **class**: Nest creates it, can inject dependencies into it, and reuses one instance (less memory).

### 5.3 Global scope with `useGlobalFilters` (global, no DI)

```ts
// main.ts
const app = await NestFactory.create(AppModule);
app.useGlobalFilters(new HttpExceptionFilter());
```

- Applies to every controller and route in the app.
- You create it with `new`, outside the container → it **can't inject dependencies**.
- It does **not** apply to WebSocket gateways or hybrid applications.

### 5.4 Global scope with `APP_FILTER` (global, with DI) — recommended

```ts
// app.module.ts
import { APP_FILTER } from '@nestjs/core';

@Module({
  providers: [{ provide: APP_FILTER, useClass: HttpExceptionFilter }],
})
export class AppModule {}
```

- Also global, **whatever module you register it in** (it's not limited to that module). Put it in the module where the filter's dependencies live, or in `AppModule`.
- The container creates it, so it can inject `HttpAdapterHost`, `ConfigService`, a logger, etc.
- Same pattern as `APP_PIPE`, `APP_GUARD`, `APP_INTERCEPTOR`.
- Register several by repeating the provider.

### Summary

| Binding | Scope | DI | Global? |
|---|---|---|---|
| `@UseFilters()` on a method | that route | ✅ (if you pass the class) | no |
| `@UseFilters()` on a controller | all routes of that controller | ✅ (if you pass the class) | no |
| `app.useGlobalFilters(new X())` | whole app (not gateways / hybrid apps) | ❌ | yes |
| `{ provide: APP_FILTER, useClass: X }` | whole app | ✅ | yes |

### 5.5 Precedence: which filter wins

`@Catch()` and `@UseFilters()` only **store metadata**: `@Catch()` stores which types the filter handles, and `@UseFilters()` attaches a list of filters to a method or controller. Nothing is chosen until an error is actually thrown.

When an error is thrown, Nest checks the filters for that route in this order and **stops at the first one whose `@Catch` matches**:

```
1. method filters       @UseFilters() on the handler
2. controller filters   @UseFilters() on the class
3. global filters       APP_FILTER / useGlobalFilters
4. built-in filter      always matches (HttpException → its status, else 500)
```

**Only one filter runs.** A global filter gets the error only if no method or controller filter matched it.

#### Scope beats type

Nest does **not** look for the filter with the most specific `@Catch` type. The scope order decides first:

```ts
// global
{ provide: APP_FILTER, useClass: NotFoundFilter }   // @Catch(NotFoundException)

// controller
@UseFilters(CatchAllFilter)                          // @Catch()
@Controller('departments')
export class DepartmentsController { … }
```

If a route in `DepartmentsController` throws a `NotFoundException`, **`CatchAllFilter` handles it**. It's checked first because it's at controller scope, and `@Catch()` matches everything. The global `NotFoundFilter` never runs for that controller.

#### Examples

| Filters bound | Thrown | Handled by |
|---|---|---|
| global `@Catch()` only | anything | global |
| method `@Catch(HttpException)` + global `@Catch()` | `NotFoundException` | method |
| method `@Catch(HttpException)` + global `@Catch()` | `new Error()` | global (the method filter doesn't match) |
| global `@Catch(HttpException)` only | `new Error()` | built-in → 500 |
| controller `@Catch()` + global anything | anything | controller |

#### Several filters at the same level

When several filters sit at the same level, the **last one declared is checked first**. So declare the catch-all first and the specific filter after it:

```ts
app.useGlobalFilters(
  new AllExceptionsFilter(httpAdapter),   // @Catch()              checked second
  new HttpExceptionFilter(),              // @Catch(HttpException) checked first
);
```

`@UseFilters(A, B)` works the same way: `B` is checked before `A`.

---

## 6. Is a global filter used for every unhandled error?

**Only if all of these are true.**

1. **The error matches its `@Catch`.**
   - `@Catch(HttpException)` global → gets only `HttpException`s. A Prisma error or a plain `Error` skips it and goes to the built-in filter (500).
   - `@Catch()` global → gets every type.
2. **No narrower filter matched first.** Method → controller → global. If a controller's filter matches, the global one never sees the error (only one filter runs).
3. **The error happened during a request.** Not at startup, not in `onModuleInit`, not in a promise you didn't `await`, not after the response was sent.
4. **For `useGlobalFilters`: it's not a gateway or hybrid app.** Use `APP_FILTER` (or bind on the gateway) for those.

And one case where **only** global filters work:

- **Errors thrown in middleware reach only global filters.** Method- and controller-scoped filters are not invoked for them, because middleware runs before Nest has picked a controller method.

So: **a global `@Catch()` filter gets every unhandled request error, unless a route- or controller-scoped filter caught it first.**

### Several global filters

When you combine a catch-all filter with a type-specific one, **declare the catch-all first**:

```ts
app.useGlobalFilters(
  new AllExceptionsFilter(httpAdapter),   // @Catch()           ← first
  new HttpExceptionFilter(),              // @Catch(HttpException)
);
```

Nest checks the last-declared filter first, so with this order `HttpException`s go to `HttpExceptionFilter` and everything else falls through to `AllExceptionsFilter`. In the opposite order, the catch-all would match first and the specific filter would never run.

---

## 7. How a filter decides the status when the error has none

If a controller (or a service it calls) throws something that **isn't** an `HttpException`, the error has **no HTTP status**. Nothing is inferred from the message or the class. **The filter that handles it decides**:

- **No custom filter matches** → the built-in filter:
  1. `HttpException` → `getStatus()`
  2. otherwise, an object with `statusCode` + `message` (`http-errors` shape) → those values
  3. otherwise → **500** `"Internal server error"`, and it's logged
- **Your filter matches** → whatever your code says. The usual rule:

```ts
const status =
  exception instanceof HttpException ? exception.getStatus() : HttpStatus.INTERNAL_SERVER_ERROR;
```

Or you map specific errors to statuses yourself (§9: Prisma `P2002` → 409).

---

## 8. Catch everything (platform-agnostic)

```ts
// common/filters/all-exceptions.filter.ts
import {
  ArgumentsHost, Catch, ExceptionFilter, HttpException, HttpStatus, Logger,
} from '@nestjs/common';
import { HttpAdapterHost } from '@nestjs/core';

@Catch()                                                    // every type
export class AllExceptionsFilter implements ExceptionFilter {
  private readonly logger = new Logger(AllExceptionsFilter.name);

  constructor(private readonly httpAdapterHost: HttpAdapterHost) {}

  catch(exception: unknown, host: ArgumentsHost): void {
    const { httpAdapter } = this.httpAdapterHost;           // Express or Fastify, same code
    const ctx = host.switchToHttp();

    const httpStatus =
      exception instanceof HttpException ? exception.getStatus() : HttpStatus.INTERNAL_SERVER_ERROR;

    const message =
      exception instanceof HttpException ? exception.getResponse() : 'Internal server error';

    if (httpStatus >= 500) this.logger.error(exception);    // log real bugs, not 404s

    httpAdapter.reply(ctx.getResponse(), {
      statusCode: httpStatus,
      message,
      timestamp: new Date().toISOString(),
      path: httpAdapter.getRequestUrl(ctx.getRequest()),
    }, httpStatus);
  }
}
```

```ts
// app.module.ts — DI gives it HttpAdapterHost
providers: [{ provide: APP_FILTER, useClass: AllExceptionsFilter }]
```

Every error in the API now has the same shape:

```json
{
  "statusCode": 404,
  "message": { "message": "Department 7 not found", "error": "Not Found", "statusCode": 404 },
  "timestamp": "2026-11-19T11:51:00.000Z",
  "path": "/departments/7"
}
```

(If you prefer a flat `message`, unwrap `getResponse()` when it's an object.)

---

## 9. Extending `BaseExceptionFilter`: handle some cases, delegate the rest

`BaseExceptionFilter` (from `@nestjs/core`) is the built-in logic. Extend it and call `super.catch()` for anything you don't want to handle yourself.

### Example: translate Prisma errors

```ts
// common/filters/prisma-exception.filter.ts
import { ArgumentsHost, Catch, HttpStatus } from '@nestjs/common';
import { BaseExceptionFilter } from '@nestjs/core';
import type { Response } from 'express';
import { Prisma } from '../../generated/prisma/client.js';

@Catch(Prisma.PrismaClientKnownRequestError)
export class PrismaExceptionFilter extends BaseExceptionFilter {
  catch(exception: Prisma.PrismaClientKnownRequestError, host: ArgumentsHost) {
    const response = host.switchToHttp().getResponse<Response>();

    switch (exception.code) {
      case 'P2002':     // unique constraint failed
        response.status(HttpStatus.CONFLICT).json({
          statusCode: HttpStatus.CONFLICT,
          message: 'Already exists',
          fields: exception.meta?.target,
        });
        return;
      case 'P2025':     // record to update/delete not found
        response.status(HttpStatus.NOT_FOUND).json({
          statusCode: HttpStatus.NOT_FOUND,
          message: 'Not found',
        });
        return;
      default:
        super.catch(exception, host);   // anything else: built-in behaviour (500 + log)
    }
  }
}
```

Now `DepartmentsService.update()` doesn't need a `findUnique` check before every write: a missing row becomes a 404 and a duplicate name becomes a 409.

### Rules for filters that extend `BaseExceptionFilter`

- **Method / controller scope:** pass the **class** to `@UseFilters()`; don't create it with `new`. Nest sets it up.
- **Global scope**, either:

```ts
// a) APP_FILTER — Nest wires it up
providers: [{ provide: APP_FILTER, useClass: PrismaExceptionFilter }]

// b) useGlobalFilters — pass the HTTP adapter yourself
const { httpAdapter } = app.get(HttpAdapterHost);
app.useGlobalFilters(new PrismaExceptionFilter(httpAdapter));
```

---

## 10. Putting it together

```ts
// app.module.ts
@Module({
  imports: [ConfigModule.forRoot({ isGlobal: true }), PrismaModule, DepartmentsModule],
  providers: [
    { provide: APP_PIPE, useClass: ZodValidationPipe },
    { provide: APP_FILTER, useClass: AllExceptionsFilter },     // fallback for everything
    { provide: APP_FILTER, useClass: PrismaExceptionFilter },   // Prisma-specific
  ],
})
export class AppModule {}
```

What happens for each kind of error:

| Thrown | Handled by | Response |
|---|---|---|
| `new DepartmentNotFoundException(7)` | `AllExceptionsFilter` | 404, unified shape |
| Prisma `P2002` | `PrismaExceptionFilter` | 409 |
| Prisma other code | `PrismaExceptionFilter` → `super.catch` | 500 (logged) |
| `throw new Error('boom')` | `AllExceptionsFilter` | 500, logged |
| Zod validation fails | `AllExceptionsFilter` (it's a `BadRequestException`) | 400 |

Ordering note: with multiple `APP_FILTER` providers, test which one wins for overlapping types (e.g. throw a Prisma error and check you get a 409). If the catch-all wins, swap the order of the two providers, following the "catch-all first" rule from §6.

---

## 11. Cheat sheet

- A filter turns an unhandled error into a response. You throw; Nest calls the filter.
- `@Catch(Type)` = which errors (by `instanceof`). `@Catch()` = all.
- **One filter per error**, checked method → controller → global → built-in. **Scope beats type**: a controller `@Catch()` wins over a global `@Catch(NotFoundException)`.
- Same level: the last-declared filter is checked first.
- Global = `useGlobalFilters(new X())` (no DI, not for gateways/hybrid) or `APP_FILTER` (DI, recommended).
- A global filter sees an error only if its `@Catch` matches and no narrower filter caught it first.
- Middleware errors reach **only global** filters.
- Catch-all + specific global filters → declare the catch-all **first**.
- Error without a status → the filter decides; built-in default is 500.
- Extend `BaseExceptionFilter` + `super.catch()` to handle some cases and delegate the rest.
- Use `HttpAdapterHost` to work on both Express and Fastify.
- Filters must send the response themselves.
