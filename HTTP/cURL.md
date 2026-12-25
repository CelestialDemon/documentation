# cURL for Testing NestJS Routes

A quick reference for using `curl` to send HTTP requests to a NestJS API from the terminal.

## Table of contents

- [What is cURL?](#what-is-curl)
- [How cURL maps to NestJS decorators](#how-curl-maps-to-nestjs-decorators)
- [Main options](#main-options)
- [Examples against a CRUD resource](#examples-against-a-crud-resource)
- [Inspecting responses](#inspecting-responses)
- [Common mistakes](#common-mistakes)
- [Windows notes](#windows-notes)
- [Cheat sheet](#cheat-sheet)

---

## What is cURL?

`curl` is a command-line tool that sends HTTP requests. Each option you pass sets one part of the request: the method, the path, the headers or the body.

On the server side, Express (or Fastify) parses that request into separate parts. Your NestJS parameter decorators then pick the parts they need and pass them to your handler's arguments.

```
curl request  →  Express parses it into req.params / req.query / req.headers / req.body
              →  Router picks the handler by HTTP method + path
              →  Nest decorators pull the pieces out of req
              →  Your controller method runs
```

---

## How cURL maps to NestJS decorators

| Part of the request | How you set it in cURL         | How NestJS reads it                   |
|---------------------|--------------------------------|---------------------------------------|
| HTTP method         | `-X POST`                      | `@Get()`, `@Post()`, `@Patch()`…      |
| Path                | the URL: `/users/42`           | `@Param('id')` (with `@Get(':id')`)   |
| Query string        | the URL: `?active=true`        | `@Query('active')`                    |
| Headers             | `-H "Authorization: Bearer x"` | `@Headers('authorization')`           |
| Body                | `-d '{"name":"Adrián"}'`       | `@Body()` or `@Body('name')`          |

> Everything that arrives from the URL (params and query) is a **string**. Use pipes such as `ParseIntPipe`, or `ValidationPipe` with `transform: true`, to convert values.

---

## Main options

| Option | Long form     | What it does                                                    |
|--------|---------------|-----------------------------------------------------------------|
| `-X`   | `--request`   | Sets the HTTP method (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`)  |
| `-H`   | `--header`    | Adds a request header. Repeat it for several headers            |
| `-d`   | `--data`      | Sends a request body. Implies `POST` if `-X` isn't given        |
| `-i`   | `--include`   | Shows the response status line and headers                      |
| `-v`   | `--verbose`   | Shows the full request **and** response (for debugging)         |
| `-s`   | `--silent`    | Hides the progress bar and error messages                       |
| `-o`   | `--output`    | Saves the response to a file                                    |
| `-L`   | `--location`  | Follows redirects                                               |
|        | `--json`      | Sends a JSON body and sets the JSON headers (curl ≥ 7.82)       |

---

## Examples against a CRUD resource

These examples match the controller that `nest g resource users` generates, running on `http://localhost:3000`.

### GET all: `findAll()`

```bash
curl http://localhost:3000/users
```

### GET one: `findOne()`

```bash
curl http://localhost:3000/users/42
```

`@Param('id')` receives `'42'`.

### Query string: `@Query()`

```bash
curl "http://localhost:3000/users?active=true&page=2"
```

`@Query('active')` receives `'true'` and `@Query('page')` receives `'2'`. `@Query()` with no key returns the whole object.

### POST with a JSON body: `create()`

```bash
curl -X POST http://localhost:3000/users \
  -H "Content-Type: application/json" \
  -d '{"name": "Adrián", "email": "adrian@example.com"}'
```

`@Body()` receives `{ name: 'Adrián', email: 'adrian@example.com' }`.

Shorter version (curl 7.82 or later):

```bash
curl --json '{"name": "Adrián"}' http://localhost:3000/users
```

### PATCH: `update()`

```bash
curl -X PATCH http://localhost:3000/users/42 \
  -H "Content-Type: application/json" \
  -d '{"name": "Nuevo nombre"}'
```

Uses `@Param('id')` and `@Body()` together.

### DELETE: `remove()`

```bash
curl -X DELETE http://localhost:3000/users/42
```

### Custom headers: `@Headers()`

```bash
curl http://localhost:3000/users \
  -H "Authorization: Bearer abc123" \
  -H "X-API-Version: 2"
```

`@Headers('authorization')` receives `'Bearer abc123'`. Header names are lowercase in Node, so read them in lowercase.

### Sending the body from a file

```bash
curl -X POST http://localhost:3000/users \
  -H "Content-Type: application/json" \
  -d @user.json
```

### Everything at once

```bash
curl -i -X PATCH "http://localhost:3000/users/42?notify=true" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer abc123" \
  -d '{"name": "Adrián"}'
```

```ts
@Patch(':id')
update(
  @Param('id') id: string,                  // '42'
  @Query('notify') notify: string,          // 'true'
  @Headers('authorization') auth: string,   // 'Bearer abc123'
  @Body() dto: UpdateUserDto,               // { name: 'Adrián' }
) { ... }
```

---

## Inspecting responses

Show the status code and response headers:

```bash
curl -i http://localhost:3000/users/42
```

```
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8
...

{"id":42,"name":"Adrián"}
```

Typical NestJS status codes:

| Code | Meaning in NestJS                                                         |
|------|---------------------------------------------------------------------------|
| 200  | OK (default for GET, PATCH, DELETE)                                       |
| 201  | Created (default for POST)                                                |
| 400  | Bad Request: a pipe rejected the input (e.g. `ParseIntPipe` with `abc`)   |
| 401  | Unauthorized: missing or invalid credentials                              |
| 403  | Forbidden: a guard returned `false`                                       |
| 404  | Not Found: no route matches that method + path                            |
| 500  | Internal Server Error: an unhandled exception                             |

Pretty-print JSON (requires `jq`):

```bash
curl -s http://localhost:3000/users | jq
```

Print only the status code:

```bash
curl -s -o /dev/null -w "%{http_code}\n" http://localhost:3000/users
```

See exactly what curl sent (useful when `@Body()` is empty):

```bash
curl -v -X POST http://localhost:3000/users \
  -H "Content-Type: application/json" \
  -d '{"name": "Adrián"}'
```

Lines starting with `>` are the request and lines starting with `<` are the response.

---

## Common mistakes

1. **Forgetting `Content-Type: application/json`.**
   With `-d`, curl sends `application/x-www-form-urlencoded` by default. Nest's JSON parser then skips the body, and `@Body()` comes back as `{}`. Always add `-H "Content-Type: application/json"` or use `--json`.

2. **Not quoting URLs that contain `?` or `&`.**
   The shell treats `&` as "run in the background", so the rest of the query string is lost. Wrap the URL in quotes.

3. **Using `-d` and expecting a GET.**
   `-d` without `-X` sends a **POST**. Use `-X` explicitly when you want another method.

4. **Expecting numbers or booleans from params and query.**
   `/users/42` gives `'42'` (a string) and `?active=true` gives `'true'` (a string). Convert with pipes.

5. **Getting a 404 on a route that exists.**
   Check the method (`-X`) and the full path, including any global prefix (`app.setGlobalPrefix('api')` makes it `/api/users`). The `RouterExplorer` lines in the startup logs list every mapped route.

6. **Invalid JSON.**
   JSON needs double quotes around keys and strings, and no trailing commas. `{'name': 'x'}` and `{"name": "x",}` are both invalid.

---

## Windows notes

The examples above work as written in **Git Bash** and **WSL**.

**CMD**: single quotes don't work, so escape the double quotes inside the body, and use `^` instead of `\` to continue a line:

```cmd
curl -X POST http://localhost:3000/users ^
  -H "Content-Type: application/json" ^
  -d "{\"name\": \"Adrián\"}"
```

**PowerShell**: `curl` may be an alias for `Invoke-WebRequest`. Call `curl.exe` explicitly, and use a backtick (`` ` ``) to continue a line:

```powershell
curl.exe -X POST http://localhost:3000/users `
  -H "Content-Type: application/json" `
  -d '{\"name\": \"Adrián\"}'
```

Sending the body from a file (`-d @user.json`) avoids the quoting problems on every shell.

---

## Cheat sheet

```bash
# Read
curl http://localhost:3000/users
curl http://localhost:3000/users/42
curl "http://localhost:3000/users?active=true"

# Create
curl -X POST http://localhost:3000/users -H "Content-Type: application/json" -d '{"name":"Adrián"}'

# Update
curl -X PATCH http://localhost:3000/users/42 -H "Content-Type: application/json" -d '{"name":"Nuevo"}'

# Delete
curl -X DELETE http://localhost:3000/users/42

# With auth
curl http://localhost:3000/users -H "Authorization: Bearer <token>"

# Debug
curl -i ...   # status + response headers
curl -v ...   # full request and response
```