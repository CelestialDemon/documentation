# NestJS Guards — Summary

## What is a Guard?

A **Guard** decides whether an incoming request is allowed to reach a route handler. Guards are commonly used for **authentication** (who are you?) and **authorization** (what may you access?).

> NestJS uses **`@UseGuards()`** to apply guards; there is no standard `@Guard()` decorator.

## How Guards work

1. A request reaches the NestJS application.
2. NestJS executes applicable guards **before** pipes and the controller handler.
3. Each guard's `canActivate()` decides whether processing can continue.
   - `true`: continue to the next stage.
   - `false`: NestJS normally responds with **403 Forbidden**.
   - Throwing an exception (e.g., `UnauthorizedException`) produces the corresponding HTTP response, such as **401 Unauthorized**.

`canActivate()` can return a `boolean`, `Promise<boolean>`, or `Observable<boolean>`.

## Creating a Guard

```typescript
import { Injectable, CanActivate, ExecutionContext } from '@nestjs/common';

@Injectable()
export class AuthGuard implements CanActivate {
  canActivate(context: ExecutionContext): boolean {
    const request = context.switchToHttp().getRequest();
    const token = request.headers.authorization;

    return Boolean(token);
  }
}
```

- **`@Injectable()`**: enables NestJS dependency injection.
- **`CanActivate`**: interface that defines the guard contract.
- **`canActivate()`**: decides whether the request proceeds.
- **`ExecutionContext`**: provides access to request and handler information.

**Important:** This example only checks whether an authorization header exists. It **does not validate** a JWT.

## Applying Guards

### Route-level

```typescript
@Get('profile')
@UseGuards(AuthGuard)
getProfile() {
  return 'Private user profile';
}
```

Only the decorated endpoint is protected.

### Controller-level

```typescript
@Controller('users')
@UseGuards(AuthGuard)
export class UsersController {}
```

All routes in the controller are protected.

### Global-level

```typescript
// main.ts
app.useGlobalGuards(new AuthGuard());
```

Applies across the application. If the guard needs injected dependencies, prefer registering it with the **`APP_GUARD`** provider.

## Guards vs. other NestJS components

| Component | Main responsibility |
| --- | --- |
| Middleware | Process requests early (e.g., logging) |
| Guard | Allow or deny access |
| Pipe | Validate or transform input |
| Interceptor | Wrap handler execution and transform results |
| Exception filter | Handle thrown exceptions |

Simplified request flow:

```text
Request → Middleware → Guards → Interceptors (before)
        → Pipes → Controller → Service
        → Interceptors (after) → Response
```

## Real-world JWT usage

A JWT authentication guard typically:

1. Reads the `Authorization: Bearer <token>` header.
2. Verifies the token's signature and expiration.
3. Identifies the user and attaches user data to the request.
4. Allows the request or throws `UnauthorizedException` (**401**).

A separate **RolesGuard** can then check whether that user has permission to access a route (for example, an `admin` role).

## Key takeaway

**Guards control whether a request may execute a route handler. Controllers define what happens once the request is allowed through.**
