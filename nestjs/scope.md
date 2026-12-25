# NestJS Request Lifecycle: Who Has Access to What

## Order of execution

```
Incoming request
   ↓
1. Middleware              raw req/res, doesn't know which handler will run
   ↓
2. Guards                  is this request allowed?
   ↓
3. Interceptors (before)   code before the handler call
   ↓
4. Pipes                   transform/validate each argument
   ↓
5. Handler                 your controller method
   ↓
6. Interceptors (after)    can modify the response
   ↓
7. Exception filters       only if something threw an exception
   ↓
Response
```

Within each step, the order is **global → controller → method**. Pipes then continue with **parameter** pipes, left to right.

---

## Access table

| | Receives | Knows which handler/controller runs? | Can read the request | Can change the input | Sees the handler's result | Can change the response | Can stop the request |
|---|---|---|---|---|---|---|---|
| **Middleware** | `req`, `res`, `next` | ❌ No | ✅ Raw `req` | ✅ By modifying `req` | ❌ | ✅ Can reply directly with `res` | ✅ By not calling `next()` or by replying |
| **Guards** | `ExecutionContext` | ✅ Yes | ✅ | ⚠️ Possible but not their job (e.g. set `req.user`) | ❌ | ❌ | ✅ Return `false` (403) or throw (e.g. 401) |
| **Interceptors** | `ExecutionContext`, `CallHandler` | ✅ Yes | ✅ | ✅ Before calling `next.handle()` | ✅ Through the Observable from `next.handle()` | ✅ With `map()` and similar | ✅ By not calling `next.handle()` (e.g. return a cached value) |
| **Pipes** | `value`, `ArgumentMetadata` | ⚠️ Only the argument's metadata (`type`, `data`, `metatype`) | ❌ Only **one argument** | ✅ Returns the new value | ❌ | ❌ | ✅ Throw (usually 400) |
| **Handler** | Its arguments (after pipes) | It **is** the handler | ✅ Through decorators (`@Body`, `@Req`, ...) | — | — | ✅ Its return value is the response body | ✅ Throw |
| **Exception filters** | `exception`, `ArgumentsHost` | ⚠️ Through `ArgumentsHost` (no `getHandler()`) | ✅ | ❌ | ❌ The handler failed | ✅ Builds the error response | — (already the end) |

### What the `ExecutionContext` gives you (guards, interceptors)
```ts
context.switchToHttp().getRequest();   // the request object
context.switchToHttp().getResponse();  // the response object
context.getHandler();                  // the method that will run, e.g. for reading @Roles() metadata
context.getClass();                    // the controller class
```
Middleware doesn't get this, because routing to a specific handler hasn't happened yet.

---

## Signatures

```ts
// Middleware
class LoggerMiddleware implements NestMiddleware {
  use(req: Request, res: Response, next: NextFunction) { next(); }
}

// Guard
class AuthGuard implements CanActivate {
  canActivate(context: ExecutionContext): boolean | Promise<boolean> | Observable<boolean> { return true; }
}

// Interceptor
class TimingInterceptor implements NestInterceptor {
  intercept(context: ExecutionContext, next: CallHandler): Observable<any> {
    return next.handle().pipe(/* tap(), map(), ... */);
  }
}

// Pipe
class ParseSomethingPipe implements PipeTransform {
  transform(value: any, metadata: ArgumentMetadata) { return value; }
}

// Exception filter
@Catch(HttpException)
class HttpErrorFilter implements ExceptionFilter {
  catch(exception: HttpException, host: ArgumentsHost) { /* build the response */ }
}
```

---

## Responsibilities

### Middleware: general-purpose request handling
Runs first and works with the raw Express/Fastify request. It doesn't know which route handler will be chosen.
- Logging requests
- CORS, compression, body parsing, cookies
- Attaching general data to `req` (e.g. a request ID)

### Guards: who is allowed in
Decide whether the request may reach the handler at all.
- **Authentication**: is there a valid token or session? (who you are)
- **Authorization**: does this user have the required role or permission? (what you can do)
- Usually read handler metadata such as `@Roles('admin')` through `context.getHandler()`

### Interceptors: code around the handler
The only step that runs **both before and after** the handler.
- Measuring how long requests take, logging
- Reshaping responses (e.g. wrapping them in `{ data: ... }`)
- Caching (returning a stored value without calling the handler)
- Timeouts, retries, mapping errors

### Pipes: valid input data
Work on **one argument at a time**, just before the handler.
- **Validation**: reject bad data with a 400 (`ValidationPipe`, `ZodValidationPipe`)
- **Transformation**: convert or clean values (`ParseIntPipe`, `TrimStringsPipe`, `SplitByPipe`)

### Handler: business logic
Receives clean, validated arguments and does the actual work, usually by calling a **service**. Should stay thin: no authentication checks, validation or response formatting, since the steps above handle those.

### Exception filters: error responses
Catch exceptions thrown at **any** of the steps above and turn them into an HTTP response.
- Consistent error format across the app
- Logging errors
- Turning library errors (e.g. a database "not found") into proper HTTP errors such as 404
- Nest includes a default filter that already turns `HttpException`s into JSON responses

---

## Which one to use?

| I want to... | Use |
|---|---|
| Do something with every request, regardless of route | Middleware |
| Allow or block the request (login, roles) | Guard |
| Run code before and after the handler, or change the response | Interceptor |
| Validate or convert one argument | Pipe |
| Implement what the endpoint does | Handler (+ service) |
| Control what errors look like | Exception filter |

---

## Where each one can be applied

| | Global | Controller | Method | Parameter |
|---|---|---|---|---|
| Middleware | `app.use()` / `MiddlewareConsumer` | Through route matching in `configure()` | Through route matching | ❌ |
| Guards | `useGlobalGuards` / `APP_GUARD` | `@UseGuards()` | `@UseGuards()` | ❌ |
| Interceptors | `useGlobalInterceptors` / `APP_INTERCEPTOR` | `@UseInterceptors()` | `@UseInterceptors()` | ❌ |
| Pipes | `useGlobalPipes` / `APP_PIPE` | `@UsePipes()` | `@UsePipes()` | `@Body('x', Pipe)` |
| Exception filters | `useGlobalFilters` / `APP_FILTER` | `@UseFilters()` | `@UseFilters()` | ❌ |

Pipes, guards, interceptors and filters used through decorators **don't need to be added to `providers`**. Nest creates them itself in the controller's module, so their own dependencies must be available in that module.
