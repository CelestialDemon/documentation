# HTTP Status Codes & NestJS Exceptions — Cheat Sheet

A quick reference of the most commonly used HTTP status codes and how to handle them in **NestJS** using the built-in exceptions from `@nestjs/common`.

---

## Table of Contents

- [How NestJS Exceptions Work](#how-nestjs-exceptions-work)
- [4xx — Client Errors](#4xx--client-errors)
- [5xx — Server Errors](#5xx--server-errors)
- [3xx — Redirections (not errors)](#3xx--redirections-not-errors)
- [Usage Examples](#usage-examples)
- [Tips & Best Practices](#tips--best-practices)

---

## How NestJS Exceptions Work

All built-in exceptions extend `HttpException` and are imported from `@nestjs/common`. When thrown, NestJS automatically returns a JSON response like:

```json
{
  "statusCode": 404,
  "message": "Not Found",
  "error": "Not Found"
}
```

Any error that is **not** an `HttpException` is caught by Nest's global exception filter and returned as a **500 Internal Server Error**.

---

## 4xx — Client Errors

| Code | Name | When to use | NestJS Exception |
|---|---|---|---|
| 400 | Bad Request | Malformed or invalid input (validation failed, wrong types) | `BadRequestException` |
| 401 | Unauthorized | Not authenticated: missing, invalid or expired token | `UnauthorizedException` |
| 402 | Payment Required | Paywall or expired subscription (rarely used) | — use `HttpException` + `HttpStatus.PAYMENT_REQUIRED` |
| 403 | Forbidden | Authenticated but lacks permission | `ForbiddenException` |
| 404 | Not Found | Resource doesn't exist | `NotFoundException` |
| 405 | Method Not Allowed | HTTP method not supported on the route | `MethodNotAllowedException` |
| 406 | Not Acceptable | Can't produce the format requested in `Accept` | `NotAcceptableException` |
| 408 | Request Timeout | Client took too long to send the request | `RequestTimeoutException` |
| 409 | Conflict | State conflict (duplicate email, version clash) | `ConflictException` |
| 410 | Gone | Resource permanently removed | `GoneException` |
| 412 | Precondition Failed | Conditional header failed (`If-Match`, `If-Unmodified-Since`) | `PreconditionFailedException` |
| 413 | Payload Too Large | Body or upload exceeds the limit | `PayloadTooLargeException` |
| 415 | Unsupported Media Type | `Content-Type` not supported | `UnsupportedMediaTypeException` |
| 418 | I'm a Teapot | Easter egg 🫖 | `ImATeapotException` |
| 421 | Misdirected Request | Request sent to a server that can't respond | `MisdirectedException` |
| 422 | Unprocessable Entity | Valid syntax but violates business rules | `UnprocessableEntityException` |
| 429 | Too Many Requests | Rate limit exceeded | — `ThrottlerException` (`@nestjs/throttler`) or `HttpException` + `HttpStatus.TOO_MANY_REQUESTS` |

---

## 5xx — Server Errors

| Code | Name | When to use | NestJS Exception |
|---|---|---|---|
| 500 | Internal Server Error | Unexpected failure | `InternalServerErrorException` |
| 501 | Not Implemented | Feature or endpoint not built yet | `NotImplementedException` |
| 502 | Bad Gateway | Upstream service returned an invalid response | `BadGatewayException` |
| 503 | Service Unavailable | Down, overloaded or under maintenance | `ServiceUnavailableException` |
| 504 | Gateway Timeout | Upstream service didn't respond in time | `GatewayTimeoutException` |
| 505 | HTTP Version Not Supported | Protocol version not supported | `HttpVersionNotSupportedException` |

---

## 3xx — Redirections (not errors)

3xx codes are **not errors**: they tell the client the resource is elsewhere or that its cached copy is still valid. NestJS has **no exception classes** for them; use the `@Redirect()` decorator or the response object instead.

| Code | Name | Meaning |
|---|---|---|
| 300 | Multiple Choices | Several representations available (rare) |
| 301 | Moved Permanently | Resource moved for good; browsers may change POST → GET |
| 302 | Found | Temporary redirect; browsers may change POST → GET |
| 303 | See Other | Redirect with GET, typically after a POST form submit |
| 304 | Not Modified | Cached version is still valid, no body sent (ETag / `If-None-Match`) |
| 307 | Temporary Redirect | Like 302, but **keeps the method and body** |
| 308 | Permanent Redirect | Like 301, but **keeps the method and body** |

Relevant `HttpStatus` enum values: `MOVED_PERMANENTLY`, `FOUND`, `SEE_OTHER`, `NOT_MODIFIED`, `TEMPORARY_REDIRECT`, `PERMANENT_REDIRECT`.

---

## Usage Examples

### Throwing built-in exceptions

```ts
import {
  BadRequestException,
  NotFoundException,
  ConflictException,
} from '@nestjs/common';

// Simple message
throw new NotFoundException(`User ${id} not found`);

// With cause and description
throw new BadRequestException('Invalid payload', {
  cause: err,
  description: 'Email format is invalid',
});

// Business conflict
throw new ConflictException('Email already registered');
```

### Codes without a dedicated class

```ts
import { HttpException, HttpStatus } from '@nestjs/common';

throw new HttpException('Slow down', HttpStatus.TOO_MANY_REQUESTS);
```

### Custom response body

```ts
throw new HttpException(
  { statusCode: HttpStatus.FORBIDDEN, error: 'Forbidden', message: 'Admins only' },
  HttpStatus.FORBIDDEN,
);
```

### Redirects

**Static redirect**

```ts
import { Controller, Get, Redirect } from '@nestjs/common';

@Get('old-docs')
@Redirect('https://docs.nestjs.com', 301)
getDocs() {}
```

**Dynamic redirect** (returning an object overrides the decorator values)

```ts
@Get('docs')
@Redirect('https://docs.nestjs.com', 302)
getDocs(@Query('version') version?: string) {
  if (version === '5') {
    return { url: 'https://docs.nestjs.com/v5/', statusCode: 301 };
  }
}
```

**Using the response object (Express)**

```ts
import { Res } from '@nestjs/common';
import { Response } from 'express';

@Get('go')
go(@Res() res: Response) {
  return res.redirect(307, '/new-location');
}
```

---

## Tips & Best Practices

- **401 vs 403:** 401 = "I don't know who you are". 403 = "I know who you are, but you can't do this".
- **400 vs 422:** use 400 for malformed or invalid input and 422 for well-formed data that breaks business rules. `ValidationPipe` returns 400 by default; change it with the `errorHttpStatusCode` option.
- **Unhandled errors:** anything that isn't an `HttpException` becomes a **500**. Wrap known failures in the right exception.
- **Missing classes:** for any code without a dedicated class, combine `HttpException` with the `HttpStatus` enum.
- **Redirects in APIs:** prefer **307/308** over 302/301 so POST, PUT and PATCH aren't silently turned into GET.
- **304 is automatic:** Express generates ETags and answers 304 when the client's cache matches, so you rarely set it manually.

---

> 📚 Reference: [NestJS — Exception filters](https://docs.nestjs.com/exception-filters) · [MDN — HTTP response status codes](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status)