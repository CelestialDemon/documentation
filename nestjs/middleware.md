# NestJS: middleware

Study notes on what middleware is, how it's bound with `configure()`, how to exclude routes, and a JWT-validation example (authorization itself stays in a guard). Companion to `exception-filters.md` and `exceptions.md`.

Based on the official docs: https://docs.nestjs.com/middleware

---

## 1. Definition

Middleware is a function (or a class's `use()` method) that runs **before the route handler**, same as Express middleware: it gets `req`, `res`, and `next()`.

```ts
// logger.middleware.ts
import { Injectable, NestMiddleware } from '@nestjs/common';
import { Request, Response, NextFunction } from 'express';

@Injectable()
export class LoggerMiddleware implements NestMiddleware {
  use(req: Request, res: Response, next: NextFunction) {
    console.log('Request...');
    next();
  }
}
```

- `@Injectable()` + `NestMiddleware` → **class middleware**: can inject providers via its constructor (config, logger, etc.).
- A plain function with the same `(req, res, next)` signature → **functional middleware**: use it when there's nothing to inject.
- Forgetting `next()` hangs the request — nothing else runs and no response is ever sent.

---

## 2. Applying middleware: `configure()`

Middleware isn't listed in `@Module()`. A module implements `NestModule` and sets middleware up in `configure(consumer: MiddlewareConsumer)`:

```ts
@Module({ imports: [CatsModule] })
export class AppModule implements NestModule {
  configure(consumer: MiddlewareConsumer) {
    consumer.apply(LoggerMiddleware).forRoutes('cats');
  }
}
```

- `apply(...middleware)` — one or more middleware, classes or functions.
- `forRoutes(...routes)` — a path string, a `{ path, method }` object, or a controller class.
- `configure()` can be `async`.
- Chain several `apply()` calls to give different routes different middleware.
- With the Express adapter, Nest registers body parsers by default. Pass `bodyParser: false` to `NestFactory.create()` to configure your own through `MiddlewareConsumer`.

`configure()` is **only** for middleware — see `middleware.md` → "Where other building blocks go" below if you're tempted to put other setup logic there.

---

## 3. Excluding routes

`exclude()` stops middleware from running on specific routes that `forRoutes()` would otherwise match.

- **Accepted inputs:** a single string, multiple strings, or `RouteInfo` objects (`{ path, method }`).
- **Wildcards:** supported via the `path-to-regexp` package.
- **HTTP methods:** use `RouteInfo` with a `RequestMethod` value (`GET`, `POST`, …) to exclude by method, not just by path.

```ts
consumer
  .apply(LoggerMiddleware)
  .exclude(
    { path: 'cats', method: RequestMethod.GET },
    { path: 'cats', method: RequestMethod.POST },
    'cats/{*splat}',
  )
  .forRoutes(CatsController);
```

This runs the logger on every `CatsController` route **except** `GET /cats`, `POST /cats`, and anything under `cats/`.

### Caveats

- **Global prefix:** exclusion paths are written *without* the global prefix. If a path is also excluded from the global prefix (and has no parameters/wildcards), the middleware is skipped for it too.
- **Case sensitivity:** matching follows the router's own case sensitivity.
- **Wildcard scope:** `health/*splat` skips `/health/ready` but **not** `/health` itself — list `health` separately.

```ts
// main.ts
app.setGlobalPrefix('api', { exclude: ['health', 'health/ready'] });

// app.module.ts
consumer
  .apply(LoggerMiddleware)
  .exclude('health', 'health/*splat')
  .forRoutes('*splat');
```

---

## 4. Global middleware

`app.use()` in `main.ts` applies middleware to every route, but it bypasses Nest's DI container — only functional middleware or an instance you construct yourself works there:

```ts
// main.ts
const app = await NestFactory.create(AppModule);
app.use(requestId); // functional middleware, no DI
```

If global middleware needs dependency injection, use `forRoutes('*')` inside a module's `configure()` instead of `app.use()`.

---

## 5. Example: JWT validation in middleware (authorization stays in guards)

A common split: **middleware verifies the JWT and attaches the decoded user to `req`; a guard later decides if that user is *allowed* to do this.** Middleware runs too early to know which handler/route is about to run, so it can't read route metadata (`@Roles()`, etc.) — that's exactly why authorization belongs in a guard, not here.

```ts
// jwt.middleware.ts
import { Injectable, NestMiddleware, UnauthorizedException } from '@nestjs/common';
import { Request, Response, NextFunction } from 'express';
import { JwtService } from '@nestjs/jwt';

@Injectable()
export class JwtMiddleware implements NestMiddleware {
  constructor(private readonly jwtService: JwtService) {}

  async use(req: Request, res: Response, next: NextFunction) {
    const authHeader = req.headers['authorization'];
    const token = authHeader?.startsWith('Bearer ') ? authHeader.slice(7) : undefined;

    if (!token) {
      throw new UnauthorizedException('Missing token');
    }

    try {
      // authentication only: is the token valid, and who does it belong to?
      req['user'] = await this.jwtService.verifyAsync(token);
    } catch {
      throw new UnauthorizedException('Invalid or expired token');
    }

    next();
  }
}
```

```ts
// app.module.ts
@Module({ imports: [CatsModule] })
export class AppModule implements NestModule {
  configure(consumer: MiddlewareConsumer) {
    consumer
      .apply(JwtMiddleware)
      .exclude(
        { path: 'auth/login', method: RequestMethod.POST },
        { path: 'auth/register', method: RequestMethod.POST },
      )
      .forRoutes('*splat'); // every route, except the excluded ones
  }
}
```

Then a guard reads `req.user` (already verified) and decides on *permissions*:

```ts
// roles.guard.ts
@Injectable()
export class RolesGuard implements CanActivate {
  constructor(private readonly reflector: Reflector) {}

  canActivate(context: ExecutionContext): boolean {
    const requiredRoles = this.reflector.get<string[]>('roles', context.getHandler());
    if (!requiredRoles) return true;

    const { user } = context.switchToHttp().getRequest();
    return requiredRoles.some((role) => user.roles?.includes(role));
  }
}
```

Why split it this way:

| Question | Answered by |
|---|---|
| Is this token real and not expired? (**authentication**) | Middleware |
| Is this user allowed to call *this* handler? (**authorization**) | Guard |

Middleware can't do the guard's job well because it runs before routing — it has no `ExecutionContext`, so it can't see `@Roles()` or which controller method is about to run. Guards can do the middleware's job, but then every guard duplicates the token-decoding logic; doing it once in middleware keeps `req.user` available to everything downstream (guards, interceptors, controllers) without repeating it.

Errors thrown in middleware (like the `UnauthorizedException` above) reach only **global** exception filters — method- and controller-scoped filters never see them, because middleware runs before Nest has picked a controller method (see `exception-filters.md` §6).

---

## 6. Where other building blocks go (not `configure()`)

| What | Where |
|---|---|
| Middleware | `configure(consumer: MiddlewareConsumer)` |
| Guards, interceptors, pipes, filters | Decorators (`@UseGuards()`, …), `app.useGlobal*()` in `main.ts`, or `APP_GUARD` / `APP_INTERCEPTOR` / `APP_PIPE` / `APP_FILTER` providers |
| Providers, imports, exports, controllers | `@Module()` metadata |
| Dynamic config (DB, env, …) | Dynamic modules: `forRoot()` / `forRootAsync()` / `register()` |
| Startup / shutdown logic | Lifecycle hooks: `OnModuleInit`, `OnApplicationBootstrap`, `OnModuleDestroy`, … |

Code placed directly inside `configure()` (outside the `consumer.apply(...)` chain) does run — the method runs during module init — but that's not what it's for; startup logic belongs in a lifecycle hook like `onModuleInit()`.

---

## 7. Execution order

**Middleware → Guards → Interceptors (before) → Pipes → Handler → Interceptors (after) → Exception filters**

---

## 8. Cheat sheet

- Middleware runs before routing; it only gets `req`, `res`, `next()` — no `ExecutionContext`, no route metadata.
- Class middleware (`@Injectable() implements NestMiddleware`) supports DI; functional middleware (plain function) doesn't need it.
- Bind it in a module's `configure(consumer: MiddlewareConsumer)` — never in `@Module()`.
- `apply(...)` picks middleware; `forRoutes(...)` targets routes; `exclude(...)` carves routes back out, with wildcard and per-HTTP-method support.
- `exclude()` wildcards don't cover the bare path itself (`health/*splat` ≠ `health`) — list it too.
- `app.use()` in `main.ts` = global, but no DI; use `forRoutes('*')` in a module for global middleware that needs DI.
- JWT validation (authentication: is the token valid?) is a good middleware job; permission checks (authorization: is this user allowed *here*?) belong in a guard, which can see the route/handler via `ExecutionContext`.
- Errors thrown in middleware only reach **global** exception filters.
- Forgetting `next()` hangs the request.
