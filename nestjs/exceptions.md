# NestJS: exceptions (`HttpException` and custom exceptions)

Study notes on what happens when something is thrown during a request, what `HttpException` is, and how to build your own exception classes. Companion to `exception-filters.md`.

Based on the official docs: https://docs.nestjs.com/exception-filters

---

## 1. The exceptions layer

Nest wraps every request in an **exceptions layer**. When code running during a request throws, and nothing in your code catches it, the layer catches it and turns it into an HTTP response. The process does not crash.

Out of the box, the layer is Nest's **built-in global exception filter**. It works like this:

| What was thrown | Response the client gets |
|---|---|
| `HttpException` or a subclass | that exception's status code and body |
| An object with `statusCode` and `message` properties (the shape the `http-errors` library produces) | those values (partial support, see §6) |
| Anything else (`Error`, a Prisma error, a string, …) | `500 { "statusCode": 500, "message": "Internal server error" }` |

```json
{
  "statusCode": 500,
  "message": "Internal server error"
}
```

The 500 is deliberate. Nest has no idea what a random error means, so it hides the details (stack trace, SQL, file paths) from the client.

**Logging:** the built-in filter does **not** log `HttpException` or its subclasses. They're treated as expected outcomes (a 404 is not a bug). Unknown errors that become a 500 are logged under `[ExceptionsHandler]`. If you want to log `HttpException`s too, you need a custom filter (see `exception-filters.md`).

---

## 2. `HttpException`

`HttpException` (from `@nestjs/common`) is an error that **carries its own HTTP status code**. That is the whole idea: the error object tells Nest what status to send.

### Constructor

```ts
new HttpException(response, status, options?)
```

| Argument | Required | What it does |
|---|---|---|
| `response` | yes | A **string** replaces only the `message`. An **object** replaces the **whole body** (Nest serializes it to JSON). |
| `status` | yes | The HTTP status code. Use the `HttpStatus` enum. |
| `options` | no | `cause` (kept for logging, **never sent** to the client), `description`, `errorCode` |

### Example: string response

```ts
@Get()
async findAll() {
  throw new HttpException('Forbidden', HttpStatus.FORBIDDEN);
}
```

```json
{ "statusCode": 403, "message": "Forbidden" }
```

### Example: object response + `cause`

```ts
@Get()
async findAll() {
  try {
    await this.service.findAll();
  } catch (error) {
    throw new HttpException(
      { status: HttpStatus.FORBIDDEN, error: 'This is a custom message' },
      HttpStatus.FORBIDDEN,
      { cause: error },            // the original error, for logs only
    );
  }
}
```

```json
{ "status": 403, "error": "This is a custom message" }
```

Notice the body is **exactly** the object you passed. Nest no longer adds `statusCode` for you.

⚠️ Don't pass an `Error` instance as `response`: it's not serialized, and Nest sends the default `{ statusCode, message }` body instead. Put the error in `cause`.

### Useful methods

```ts
exception.getStatus();     // 403
exception.getResponse();   // 'Forbidden' or the object you passed
exception.message;         // the message string
exception.cause;           // whatever you put in options.cause
```

Filters use `getStatus()` and `getResponse()` to build their responses.

---

## 3. Built-in HTTP exceptions

You rarely write `new HttpException(..., 404)` by hand. `@nestjs/common` exports a subclass for each common status, all extending `HttpException`:

| Class | Status |
|---|---|
| `BadRequestException` | 400 |
| `UnauthorizedException` | 401 |
| `ForbiddenException` | 403 |
| `NotFoundException` | 404 |
| `MethodNotAllowedException` | 405 |
| `NotAcceptableException` | 406 |
| `RequestTimeoutException` | 408 |
| `ConflictException` | 409 |
| `GoneException` | 410 |
| `PreconditionFailedException` | 412 |
| `PayloadTooLargeException` | 413 |
| `UnsupportedMediaTypeException` | 415 |
| `ImATeapotException` | 418 |
| `MisdirectedException` | 421 |
| `UnprocessableEntityException` | 422 |
| `InternalServerErrorException` | 500 |
| `NotImplementedException` | 501 |
| `BadGatewayException` | 502 |
| `ServiceUnavailableException` | 503 |
| `GatewayTimeoutException` | 504 |
| `HttpVersionNotSupportedException` | 505 |

They take `(message?, options?)`, where `options` can have `cause`, `description` and `errorCode`:

```ts
throw new BadRequestException('Something bad happened', {
  cause: new Error(),
  description: 'Some error description',
});
```

```json
{
  "message": "Something bad happened",
  "error": "Some error description",
  "statusCode": 400
}
```

### Machine-readable error codes (`errorCode`)

The current docs describe an `errorCode` option that gives clients a stable identifier to branch on, instead of parsing the human message:

```ts
throw new BadRequestException('Password is too weak', {
  errorCode: 'WEAK_PASSWORD',
});
```

```json
{
  "message": "Password is too weak",
  "error": "Bad Request",
  "statusCode": 400,
  "errorCode": "WEAK_PASSWORD"
}
```

This is a recent addition: check that your installed Nest version supports it.

---

## 4. Custom exceptions (extending `HttpException`)

Yes, you can (and often should) create your own classes. Because they **extend `HttpException`**, Nest's built-in filter already knows how to handle them: no filter needed.

### 4.1 Simplest form: fix the message and status

```ts
// common/exceptions/forbidden.exception.ts
import { HttpException, HttpStatus } from '@nestjs/common';

export class ForbiddenException extends HttpException {
  constructor() {
    super('Forbidden', HttpStatus.FORBIDDEN);
  }
}
```

### 4.2 Domain exception with parameters

Put the message-building in one place, so every caller produces the same response:

```ts
// departments/exceptions/department-not-found.exception.ts
import { NotFoundException } from '@nestjs/common';

export class DepartmentNotFoundException extends NotFoundException {
  constructor(public readonly departmentId: number) {     // extra data, available to filters and logs
    super(`Department ${departmentId} not found`);
  }
}
```

```ts
// departments.service.ts
async findOne(id: number) {
  const dep = await this.prisma.department.findUnique({ where: { id } });
  if (!dep) throw new DepartmentNotFoundException(id);
  return dep;
}
```

```json
{ "message": "Department 7 not found", "error": "Not Found", "statusCode": 404 }
```

Extending `NotFoundException` (not `HttpException` directly) keeps the status and `error` label, and makes `exception instanceof NotFoundException` still true.

### 4.3 An app-wide base class with a code and details

A shared base gives every error in your API the same shape:

```ts
// common/exceptions/app.exception.ts
import { HttpException, HttpStatus } from '@nestjs/common';

export class AppException extends HttpException {
  constructor(
    public readonly code: string,          // stable, for the frontend
    message: string,
    status: HttpStatus,
    public readonly details?: unknown,     // optional extra info
    cause?: unknown,
  ) {
    super({ statusCode: status, code, message, details }, status, { cause });
  }
}

export class DepartmentNameTakenException extends AppException {
  constructor(name: string, cause?: unknown) {
    super('DEPARTMENT_NAME_TAKEN', `A department named "${name}" already exists`,
          HttpStatus.CONFLICT, { name }, cause);
  }
}

export class InsufficientStockException extends AppException {
  constructor(productId: number, requested: number, available: number) {
    super('INSUFFICIENT_STOCK', 'Not enough stock', HttpStatus.UNPROCESSABLE_ENTITY,
          { productId, requested, available });
  }
}
```

```ts
throw new InsufficientStockException(42, 10, 3);
```

```json
{
  "statusCode": 422,
  "code": "INSUFFICIENT_STOCK",
  "message": "Not enough stock",
  "details": { "productId": 42, "requested": 10, "available": 3 }
}
```

### What custom exceptions give you

- **One place** for the message, status and code of each kind of error.
- **Readable code**: `throw new DepartmentNotFoundException(id)` says what went wrong.
- **Extra typed data** (`departmentId`, `details`) that filters and loggers can read.
- **A hierarchy** you can catch by type: `@Catch(AppException)` catches all of them.
- No filter needed: the built-in filter already handles anything that extends `HttpException`.

---

## 5. Where you can throw

Anywhere that runs **during a request**:

- controllers and the services they call (any depth)
- guards (returning `false` makes Nest throw a `ForbiddenException`; you can also throw your own)
- pipes (validation pipes throw `BadRequestException` or a subclass of it)
- interceptors
- middleware (but only **global** filters see these, see `exception-filters.md`)

Not caught by the exceptions layer:

- errors at startup or in lifecycle hooks (`onModuleInit`, …): they crash bootstrap
- promises you don't `await`: they reject after the request's `try/catch` is finished
- errors thrown after the response was already sent

---

## 6. If you throw something that is *not* an `HttpException`, where does the status code come from?

It doesn't come from anywhere. **A plain error has no status code**, and nothing guesses one from the message or the error's class.

```ts
throw new Error('DB exploded');                       // no status
throw prismaError;                                    // has .code = 'P2002', but that's a Prisma code, not HTTP
throw 'oops';                                         // a string, no status
```

The status is decided by **whichever filter handles the error**, using its own rules.

### The built-in filter's rules

```
Is it an HttpException?               → yes → exception.getStatus(), exception.getResponse()
        │ no
Does it have statusCode + message?    → yes → use those (http-errors shape)
        │ no
Otherwise                             → 500 "Internal server error" (and log it)
```

About the middle step: the docs call `http-errors` support partial. An error object like `{ statusCode: 502, message: '...' }` is returned with those values. In recent versions, if the error has `expose: false`, Nest sends the standard reason phrase (e.g. `Bad Gateway`) instead of your message. The `http-errors` library sets `expose: false` for 5xx codes, so pass `expose: true` to `createError()` if you want a 5xx message shown.

### Your own filter's rules

In a custom filter **you** write the rule, usually like this:

```ts
const status =
  exception instanceof HttpException ? exception.getStatus() : HttpStatus.INTERNAL_SERVER_ERROR;
```

Or you map specific foreign errors to a status yourself, e.g. Prisma `P2002` → 409 and `P2025` → 404 (example in `exception-filters.md`).

So the rule is: **status comes from the error only if it's an `HttpException` (or http-errors shaped); otherwise the filter assigns one, and the default is 500.**

---

## 7. What `HttpException` can't do on its own

`HttpException` decides **what one error looks like** at the place where you throw it. It can't:

- change the response format for **all** errors at once (add `path`, `timestamp`, a request id)
- **log** errors (the built-in filter doesn't log `HttpException`s)
- translate errors **you don't throw yourself**: Prisma, `fetch`, a library, `JSON.parse`
- send something other than JSON (a rendered HTML error page, a redirect)
- report errors to Sentry or another monitoring tool

All of that is the job of **exception filters** → see `exception-filters.md`.

---

## 8. Cheat sheet

- Unhandled during a request → caught by the exceptions layer, not a crash.
- `HttpException` = an error that carries its own status code.
- `response` string → replaces `message`. Object → replaces the whole body.
- `cause` is for logs, never sent. `errorCode` gives clients a stable code.
- Use the built-in subclasses (`NotFoundException`, `ConflictException`, …).
- Extend `HttpException` (or a subclass) for domain errors: no filter needed.
- Non-`HttpException` errors have **no** status. The filter picks one; default is 500.
- Built-in filter logs only the unknown (500) errors, not `HttpException`s.
