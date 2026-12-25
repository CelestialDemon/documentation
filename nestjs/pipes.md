# NestJS Pipes

A **pipe** transforms or validates **one argument** of a route handler, just before the handler runs. It either returns the (possibly changed) value or throws an exception. A thrown exception, usually `BadRequestException`, becomes a **400** response, and the handler never runs.

A pipe is **any class that implements `PipeTransform`** (one `transform(value, metadata)` method). It doesn't have to extend `ValidationPipe`. `ParseIntPipe`, `ValidationPipe`, `ZodValidationPipe` and your own pipes are all just classes like that.

## Where pipes fit in the request lifecycle

```
Request
  → Middleware             raw req/res, doesn't know which handler will run
  → Guards                 is this caller allowed? (authentication/authorization → 401/403)
  → Interceptors (before)  wrap the handler call
  → Pipes                  transform/validate each argument (→ 400)
  → Handler
  → Interceptors (after)   can modify the response
  → Exception filters      only if something threw an exception
Response
```

Guards run before pipes, so a request that isn't allowed is rejected before any of its data is validated.

---

# Part 1: Normal pipes

## Writing a pipe

```ts
import { Injectable, PipeTransform, ArgumentMetadata } from '@nestjs/common';

@Injectable()
export class TrimStringsPipe implements PipeTransform {
  transform(value: unknown, metadata: ArgumentMetadata) {
    return typeof value === 'string' ? value.trim() : value;
  }
}
```

`metadata` (`ArgumentMetadata`) describes the argument being processed:
- `type`: `'body' | 'query' | 'param' | 'custom'`. `'custom'` means the value comes from a custom parameter decorator made with `createParamDecorator` (e.g. `@User()`).
- `data`: the key passed to the decorator, e.g. `'id'` in `@Param('id')`
- `metatype`: the parameter's TypeScript type at runtime, e.g. `Number` or `CreateUserDto`. This requires `emitDecoratorMetadata` in `tsconfig.json`. A `type` alias or `interface` is erased, so it shows up as `Object`.

Generic pipes use these fields to decide whether a parameter concerns them (see "How each pipe decides" below).

## Pipes that take parameters

Pass the parameter through the **constructor**, then create the instance yourself with `new`:

```ts
@Injectable()
export class SplitByPipe implements PipeTransform {
  constructor(private readonly separator: string) {}

  transform(value: unknown) {
    return typeof value === 'string'
      ? value.split(this.separator).map((s) => s.trim())
      : value;
  }
}

// Optional helper so it reads nicely
export const splitBy = (separator: string) => new SplitByPipe(separator);
```

```ts
@Get()
findAll(@Query('tags', new SplitByPipe(',')) tags: string[]) {}
// GET /items?tags=a, b ,c  →  ['a', 'b', 'c']
```

- **Pass the class** (`TrimStringsPipe`) when the constructor needs no arguments. Nest creates the instance through dependency injection.
- **Pass an instance** (`new SplitByPipe(',')`) when the constructor needs arguments. If you passed the class instead, Nest would try to inject a `string` for `separator` and fail at startup.
- The built-in pipes work the same way: `new ParseIntPipe({ errorHttpStatusCode: 400 })`, `new DefaultValuePipe(0)`.

## Applying pipes to parameters

```ts
@Query('tags', new TrimStringsPipe(), new SplitByPipe(','))
//      ^key    ^runs 1st              ^runs 2nd, receives the 1st's output
```

- The first argument is the **key**. It's optional: without it, the pipe gets the whole object.
  ```ts
  @Body(SomePipe) body          // the entire body
  @Body('name', SomePipe) name  // only body.name
  ```
- Pipes run **left to right**, and each one receives the previous one's output.
- This works the same in `@Param`, `@Query`, `@Body` and custom parameter decorators (`@User('email', SomePipe)`).

## Built-in pipes

`ParseIntPipe`, `ParseFloatPipe`, `ParseBoolPipe`, `ParseUUIDPipe`, `ParseEnumPipe`, `ParseArrayPipe`, `DefaultValuePipe`, `ValidationPipe`, and (Nest 11) `StandardSchemaValidationPipe`.

## When normal pipes work well

They're a good fit for **simple, separate values** such as route params and single query values:

```ts
@Get(':id/username/:username')
showAll(
  @Param('id', ParseIntPipe) id: number,
  @Param('username', TrimStringsPipe) username: string,
) {}
```

For **whole objects** like a `@Body()` or a full `@Query()` with many fields, writing a specific pipe for each field doesn't scale. That's where the schema approach comes in.

---

# Part 2: Binding scopes and execution order

## The four places to bind a pipe

```ts
app.useGlobalPipes(pipe)            // or APP_PIPE: every parameter of every route
@UsePipes(pipe) on a controller     // every parameter of that controller's routes
@UsePipes(pipe) on a method         // every parameter of that route
@Body(pipe) / @Param('id', pipe)    // only that parameter
```

These scopes are **independent**. Registering a pipe globally doesn't tell Nest that "this kind of pipe" exists; it's just the widest scope. A pipe in `@Body(new X())` works with no global pipe at all.

## All bound pipes run, in a chain

Pipes from different scopes **don't replace each other**. Every pipe that applies to a parameter runs, one after another, and each one gets the previous one's output:

```
global → controller → method → parameter (left to right)
```

- With `useGlobalPipes(a, b)`, `a` runs before `b`. With several `APP_PIPE` providers, check the order once in a test rather than assuming it.
- This is unlike **exception filters**, where only one filter handles each error.

Example: a global validation pipe plus a parameter pipe:

```ts
@Query('tags', new SplitByPipe(',')) tags: string[]
// global validation pipe → string, nothing to validate → passes through
// SplitByPipe(',')       → ['a', 'b', 'c']
```

## Nest doesn't decide which pipe applies: each pipe decides

Nest hands every parameter to every bound pipe. A generic pipe looks at `metadata` and either does its job or returns the value unchanged.

| Pipe | Acts when |
|---|---|
| `ValidationPipe` | the parameter's type (`metatype`) is **any class**, not a primitive/`Object`/`Array`, and `type` isn't `'custom'` (unless `validateCustomDecorators: true`) |
| `ZodValidationPipe` (`nestjs-zod`, global or `@UsePipes`) | the parameter's type is a `createZodDto` class |
| `ZodValidationPipe(schema)` / your own `ZodPipe(schema)` on a parameter | always (the schema was given to it) |
| `StandardSchemaValidationPipe` | the parameter declares a `{ schema }` option (custom decorators only with `validateCustomDecorators: true`) |

`ValidationPipe`'s rule is the broad one, which is why it's the pipe that conflicts with others (see "Combining global pipes").

---

# Part 3: Schema validation

Describe the object's shape **once** as a schema or DTO, and let **one generic pipe** check it. It's still a pipe: the rules move into the schema, and the pipe only runs them.

| | Defines the rules | Checks them |
|---|---|---|
| class-validator + class-transformer | Decorators on a DTO class | `ValidationPipe` (built into Nest) |
| Zod (via `nestjs-zod`) | A `z.object(...)` schema, wrapped with `createZodDto` | `ZodValidationPipe` |
| Any Standard Schema library (Zod, Valibot, ArkType) | A schema passed in `@Body({ schema })` | `StandardSchemaValidationPipe` (Nest 11) |

**A DTO or schema with no pipe does nothing.** The request goes through unchecked, and no error is raised. It's like `@Roles('admin')` without a `RolesGuard`.

## Option A: class-validator + class-transformer

```bash
npm i class-validator class-transformer
```

```ts
// users/dto/create-user.dto.ts
import { IsString, IsEmail, IsOptional, MinLength } from 'class-validator';

export class CreateUserDto {
  @IsString()
  @MinLength(2)
  name: string;

  @IsEmail()
  email: string;

  @IsOptional()
  @IsString()
  bio?: string;
}
```

```ts
@Post()
create(@Body() dto: CreateUserDto) {}
```

### How `ValidationPipe` works

`new ValidationPipe(...)` **holds no rules**. It's a generic checker: on each request it takes the class written as the parameter's type and checks the value against that class's decorators.

1. When the DTO file loads, the decorators **record** their rules in class-validator's internal storage. Nothing is checked yet.
2. Nest passes the parameter's type (`CreateUserDto`) to the pipe as `metadata.metatype`.
3. The pipe (simplified):

```ts
transform(value, { metatype, type }: ArgumentMetadata) {
  if (type === 'custom' && !this.validateCustomDecorators) return value;   // skips custom decorators
  if (!metatype || [String, Number, Boolean, Array, Object].includes(metatype))
    return value;                                    // nothing to validate (also type aliases → Object)

  const instance = plainToInstance(metatype, value); // class-transformer: JSON → CreateUserDto instance
  const errors = await validate(instance, options);  // class-validator: runs @IsString(), @MinLength()…
  if (errors.length) throw new BadRequestException(messages);   // 400

  return this.transform ? instance : value;          // instance only with transform: true
}
```

So the same pipe validates `@Body() dto: CreateUserDto` with `CreateUserDto`'s rules and `@Body() dto: UpdateUserDto` with `UpdateUserDto`'s rules, and skips `@Param('id') id: string`.

**The DTO must be a class.** Interfaces and plain types are erased at runtime, so `metatype` would be `Object`. The pipe would find no rules and silently accept everything.

### Options

| Option | What it does |
|---|---|
| `whitelist: true` | Strips properties that have no validation decorator |
| `forbidNonWhitelisted: true` | Rejects unknown properties with a 400 instead of stripping them (needs `whitelist`) |
| `transform: true` | Handler gets a real DTO instance; also converts primitives (`@Param('id') id: number`: `"5"` → `5`) |
| `transformOptions: { enableImplicitConversion: true }` | Converts query/param strings to the declared types without `@Type()` |
| `validateCustomDecorators: true` | Also validates values from `createParamDecorator` decorators |
| `exceptionFactory` | Builds your own exception from the errors |
| `errorHttpStatusCode` | Status other than 400 (for example 422) |
| `disableErrorMessages: true` | Sends errors without details (production) |
| `stopAtFirstError`, `skipMissingProperties`, `groups` | Passed through to class-validator |

- `whitelist` protects against **mass assignment**, where a client sets fields you never meant to accept (e.g. `isAdmin: true`).
- `transform` is useful for `@Param` and `@Query` values, which are always strings in the URL.

### Example: what `whitelist` does

Body sent: `{ "name": "Tom", "email": "tom@x.com", "isAdmin": true }`

| Options | Handler receives |
|---|---|
| (none) | `{ name, email, isAdmin }`: `isAdmin` reaches your code |
| `whitelist: true` | `{ name, email }`: `isAdmin` silently removed |
| `whitelist: true, forbidNonWhitelisted: true` | nothing: 400 `"property isAdmin should not exist"` |

Default error body when a rule fails:

```json
{
  "statusCode": 400,
  "message": ["name must be longer than or equal to 2 characters", "email must be an email"],
  "error": "Bad Request"
}
```

## Option B: Zod

A Zod schema is plain TypeScript with no dependency on Nest, so the **same schema can be shared with a frontend** (monorepo or shared package). The frontend can use it for form validation and types, and the rules can't drift apart.

```ts
import { z } from 'zod';

export const createUserSchema = z.object({
  name: z.string().min(2),
  email: z.email(),          // Zod v4. In v3: z.string().email()
});

export type CreateUser = z.infer<typeof createUserSchema>;
```

`z` comes from the `zod` package. In **Zod v4**, string formats are top-level: `z.email()`, `z.uuid()`, `z.url()`. The v3 forms (`z.string().email()`, `z.string().uuid()`) still work but are deprecated. `z.uuid()` is strict (valid RFC 9562 version/variant bits); `z.guid()` accepts any 8-4-4-4-12 hex pattern.

A Zod schema is a value, not the parameter's type, so a generic pipe **can't find it on its own**. There are three ways to connect them.

### B1: Per parameter, passing the schema to the pipe

```ts
import { ZodValidationPipe } from 'nestjs-zod';

@Body(new ZodValidationPipe(createUserSchema)) body: CreateUser
```

This is a parameterized pipe, like `SplitByPipe(',')`. No global pipe and no DTO class are needed, so a plain `type` works.

### B2: A DTO class that carries the schema (`nestjs-zod`)

`createZodDto` creates a **class that carries the schema**. That gives the pipe a `metatype` to read, the same way `ValidationPipe` works with class-validator.

```ts
import { createZodDto } from 'nestjs-zod';

export class CreateUserDto extends createZodDto(createUserSchema) {}
```

```ts
@Post()
create(@Body() dto: CreateUserDto) {}
```

How the pipe finds the schema:

1. `createZodDto(schema)` returns a class that keeps the schema as a static property.
2. You use that class as the parameter type: `dto: CreateUserDto`.
3. TypeScript emits `design:paramtypes` → `[CreateUserDto]`.
4. Nest passes the class to the pipe as `metadata.metatype`.
5. `ZodValidationPipe` checks whether `metatype` carries a schema. Yes → parse. No → pass through.

`createZodDto` **does not register the pipe**. You still have to bind `ZodValidationPipe`, globally (see below) or locally:

```ts
@UsePipes(ZodValidationPipe)          // controller or method level, the class: Nest creates it
@Controller('users')
export class UsersController {}
```

⚠️ **It must be a class, not a `type`:**

```ts
export type CreateUser = z.infer<typeof createUserSchema>;
create(@Body() dto: CreateUser) {}     // compiles fine, validates NOTHING (metatype = Object)
```

DTO classes from `createZodDto` give you the **parsed plain object**, not a real instance: `dto instanceof CreateUserDto` is `false`, so don't put methods or getters on them.

### B3: Your own Zod pipe (no library)

```ts
// common/pipes/zod.pipe.ts
import { BadRequestException, PipeTransform } from '@nestjs/common';
import { z, ZodType } from 'zod';

export class ZodPipe<T extends ZodType> implements PipeTransform {
  constructor(private readonly schema: T) {}

  transform(value: unknown): z.infer<T> {
    const result = this.schema.safeParse(value);
    if (!result.success) {
      throw new BadRequestException(
        result.error.issues.map((i) => `${i.path.join('.') || 'value'}: ${i.message}`),
      );
    }
    return result.data;   // parsed output: coerced, defaults applied, unknown keys stripped
  }
}
```

```ts
@Post()
create(@Body(new ZodPipe(createUserSchema)) user: CreateUser) {}

@Get(':id')
findOne(@Param('id', new ZodPipe(z.coerce.number().int().positive())) id: number) {}
```

It doesn't check `metadata.type`, so it also runs on custom decorators.

## Option C: the `schema` option + `StandardSchemaValidationPipe` (Nest 11)

`@Body()`, `@Query()`, `@Param()`, `@MessageBody()`, `@Payload()` and custom decorators made with `createParamDecorator()` accept a `schema` option. The schema can come from any **Standard Schema** library (Zod, Valibot, ArkType).

```ts
@Post()
create(@Body({ schema: createUserSchema }) dto: CreateUser) {}

@Post('invitations')
invite(@Body('email', { schema: z.email() }) email: string) {}
```

**The decorator doesn't validate.** It only **stores** the schema in the parameter's metadata, the same way it stores `'email'` as `data`. A schema-aware pipe reads it later:

```
@Body('email', { schema: z.email() }) email: string
        │              │
        │              └─ stored with the parameter's metadata (at class definition)
        └─ data → which property of the body

Request:
  1. Nest extracts body.email                         → value
  2. Bound pipes run, receiving ArgumentMetadata (incl. the schema)
  3. StandardSchemaValidationPipe finds a schema → validates → 400 or OK
  4. Handler receives the value (or the schema's output)
```

The `string` after `email:` is only a TypeScript annotation. It isn't checked against the schema.

The docs examples assume the pipe is **registered globally**, which is why it isn't written on the line:

```ts
// main.ts
app.useGlobalPipes(new StandardSchemaValidationPipe());

// or app.module.ts
providers: [{ provide: APP_PIPE, useFactory: () => new StandardSchemaValidationPipe() }]
```

If no schema-aware pipe is bound, `{ schema }` is **silently ignored**. You can also bind it with `@UsePipes(new StandardSchemaValidationPipe())` on a controller or method.

Behaviour:

- It validates **only parameters that declare a schema** and passes everything else through, so registering it globally is safe.
- `transform: true` (default): the handler gets the schema's **output** (coercion, defaults, transforms). `transform: false`: the original input after validation (type it with `z.input<typeof schema>`).
- Failures → `400 Bad Request`, each message prefixed with the property path (`"email: Invalid email address"`).
- Options: `validateCustomDecorators`, `exceptionFactory` (receives the issues), `errorHttpStatusCode`, `validateOptions`, `maxErrorMessagesLength`.

Check that your installed `@nestjs/common` version has it (it's in 11.1.19).

## Three ways a schema reaches a pipe

| Style | Where the schema is | Who validates | Param type |
|---|---|---|---|
| `@Body(new ZodValidationPipe(schema)) x: T` | the pipe's constructor | that pipe, for this one parameter | anything |
| `@Body() x: CreateUserDto` (`createZodDto`) | static on the DTO class, found through `metatype` | `ZodValidationPipe` bound globally or with `@UsePipes` | must be the DTO class |
| `@Body({ schema }) x: T` | the parameter's metadata | `StandardSchemaValidationPipe` | anything |

`ValidationPipe` + class-validator works like the second row, with decorators instead of a schema.

---

# Part 4: Pipes on custom parameter decorators

Nest treats custom decorators (`createParamDecorator`) like `@Body()` or `@Param()`, so **bound pipes run on their value**, with `metadata.type === 'custom'`.

```ts
export const User = createParamDecorator((data: string | undefined, ctx: ExecutionContext) => {
  const user = ctx.switchToHttp().getRequest().user;
  return data ? user?.[data] : user;
});
```

Nest **does** run pipes on custom decorators. Some generic validation pipes choose to **skip** them by default:

| Pipe | On `type: 'custom'` |
|---|---|
| `ValidationPipe` | skips unless `validateCustomDecorators: true` |
| `StandardSchemaValidationPipe` | skips unless `validateCustomDecorators: true` |
| Your own pipe / `new ZodPipe(schema)` | runs (it doesn't check `type`) |
| `ParseIntPipe` and other simple pipes | run |

Examples:

```ts
// class-validator: rules come from the UserDto type, the pipe is written in the decorator
@Get()
findOne(@User(new ValidationPipe({ validateCustomDecorators: true })) user: UserDto) {}
```

Here the pipe instance is generic: the **rules come from `: UserDto`** (through `metatype`), not from the pipe. Change the type to `AdminDto` and the same pipe validates against `AdminDto`.

```ts
// schema option: the pipe is registered elsewhere
app.useGlobalPipes(new StandardSchemaValidationPipe({ validateCustomDecorators: true }));

@Get()
findOne(@User('email', { schema: z.email() }) email: string) {}
```

```ts
// your own pipe: no flag needed
@Get('me')
me(@User('email', new ZodPipe(z.email())) email: string) {}
```

| | `@User(new ValidationPipe(...)) user: UserDto` | `@User('email', { schema: z.email() }) email: string` |
|---|---|---|
| Which pipe | written in the decorator | **not written**: registered globally or with `@UsePipes` |
| Rules come from | the parameter's **type** (class + class-validator decorators) | the **`schema` option** |
| Can the type be a plain `type`/`string`? | no, it must be a class | yes |
| Flag needed | `validateCustomDecorators: true` | `validateCustomDecorators: true` |

⚠️ A global `nestjs-zod` `ZodValidationPipe` also receives custom-decorator arguments. Check how it treats `type: 'custom'` in your version before relying on it.

---

# Part 5: Registering the validation pipe globally

Making the validation pipe global is the usual approach:

- All data coming from clients is untrusted, so every input should be checked.
- You can't forget it on an endpoint. (With local binding, a route where you forget the pipe isn't validated at all.)
- It doesn't apply the same transformation to everything. It validates each parameter against **its own** DTO or schema and skips parameters that have none.

### In `main.ts`

```ts
app.useGlobalPipes(new ValidationPipe({ whitelist: true, forbidNonWhitelisted: true, transform: true }));
// or, for Zod:
app.useGlobalPipes(new ZodValidationPipe());
```

### As an `APP_PIPE` provider (recommended)

```ts
import { APP_PIPE } from '@nestjs/core';

@Module({
  providers: [
    { provide: APP_PIPE, useClass: ZodValidationPipe },
    // or: { provide: APP_PIPE, useValue: new ValidationPipe({ whitelist: true }) },
  ],
})
export class AppModule {}
```

Advantages over `main.ts`:
- The pipe is created through dependency injection, so it can inject services.
- It also applies in e2e tests, which build the app from `AppModule` and don't run `main.ts`.

## Validation without a global pipe

Remove the `APP_PIPE` provider and bind locally instead:

```ts
@UsePipes(ZodValidationPipe)                  // whole controller, DTO classes
@Controller('cats')
export class CatsController {
  @Post()
  create(@Body() cat: CatDto) {}              // CatDto extends createZodDto(CatSchema)

  @Post('quick')
  quick(@Body(new ZodValidationPipe(CatSchema)) cat: z.infer<typeof CatSchema>) {}   // one parameter
}
```

| Binding | Schema source | Param type | Good for |
|---|---|---|---|
| `@UsePipes(ZodValidationPipe)` + DTO | the `createZodDto` class | DTO class | whole controllers, Swagger via `nestjs-zod` |
| `@Body(new ZodValidationPipe(Schema))` | constructor | anything | one-off parameters |
| `@Body(new ZodPipe(Schema))` (yours) | constructor | anything | no extra library, full control of the error format |

## Mixing libraries: global Zod + local `ValidationPipe`

You can keep Zod global and use class-validator on some controllers:

```ts
// app.module.ts
{ provide: APP_PIPE, useClass: ZodValidationPipe }

// legacy.controller.ts
@UsePipes(new ValidationPipe({ whitelist: true }))
@Controller('legacy')
export class LegacyController {
  @Post() create(@Body() dto: OldClassValidatorDto) {}
}
```

Both pipes run on every parameter of `LegacyController`, but only one does anything: the global Zod pipe finds no schema on `OldClassValidatorDto` and passes it through, then `ValidationPipe` validates it. Useful during a migration. (Don't put Zod DTOs in that controller, see below.)

## Combining global pipes

Several global pipes are allowed. They all run, in order, on every parameter. Whether a combination is safe depends on whether their "acts when" rules overlap.

| Global pipes | Result |
|---|---|
| `ZodValidationPipe` + `StandardSchemaValidationPipe` | ✅ safe. One acts on `createZodDto` types, the other on `{ schema }` options. No overlap. |
| `ValidationPipe` + `StandardSchemaValidationPipe` | ✅ safe. Lets you adopt schemas gradually: `ValidationPipe` only validates class types, `StandardSchemaValidationPipe` only parameters that declare a schema. |
| `ZodValidationPipe` + `ValidationPipe` | ⚠️ **breaks Zod DTOs** (see below) |

Why `ZodValidationPipe` + `ValidationPipe({ whitelist: true })` breaks: a `createZodDto` class is still a **class**, so `ValidationPipe` doesn't skip it. It finds no class-validator decorators and, with `whitelist`, removes every property:

```
body:            { "name": "Tom", "age": 3 }
ZodValidationPipe → valid → { name: 'Tom', age: 3 }
ValidationPipe    → CatDto has no @IsString()... → strips everything → {}
handler gets:       {}
```

With `forbidNonWhitelisted: true` you'd get a 400 instead. Without `whitelist` nothing breaks, but `ValidationPipe` does no useful work. If you need both during a migration, keep one global and bind the other with `@UsePipes`.

### Things to avoid

- **Two global validators that act on the same DTOs** (the table above). Pick one library for global validation.
- **Adding the same validation pipe globally and on a parameter.** The global one runs first, so the data gets validated twice for no benefit. A stricter pipe on the parameter also can't reject properties the global `whitelist` already removed. Put the strict options on the global pipe instead.

---

# Summary

| Case | Approach |
|---|---|
| Simple separate values (`:id`, `?page=`) | Built-in or custom pipes on each parameter (`ParseIntPipe`, `TrimStringsPipe`, `new SplitByPipe(',')`) |
| Whole objects (`@Body()`, full `@Query()`) | DTO or schema + a **global** validation pipe |
| Backend only, the "Nest way" | class-validator + class-transformer + `ValidationPipe` |
| Schemas shared with a frontend | Zod + `nestjs-zod` (`createZodDto` + `ZodValidationPipe`) |
| Schemas without DTO classes | `{ schema }` option + global `StandardSchemaValidationPipe` (Nest 11) |
| One-off validation, nothing global | `@Body(new ZodValidationPipe(schema))` or your own `ZodPipe` |
| Custom decorators (`@User()`) | `validateCustomDecorators: true`, or a pipe that doesn't skip `'custom'` |

Key rules:

- A pipe is any `PipeTransform`. Global is just the widest scope, not a registration of a "kind" of pipe.
- All bound pipes run: global → controller → method → parameter (left to right), each getting the previous output.
- Nest doesn't choose; each generic pipe decides from `metadata` whether a parameter concerns it.
- `ValidationPipe` holds no rules: they come from the parameter's class type.
- A DTO, schema or `{ schema }` option with no matching pipe validates nothing, silently.
- Types and interfaces are erased: class-based pipes need a class as the parameter type.
- Don't combine global `ValidationPipe` with global `ZodValidationPipe`.

# Folder conventions

```
src/
├── common/              shared across features
│   ├── pipes/
│   ├── interceptors/
│   ├── guards/
│   └── filters/
└── users/               one feature
    ├── dto/             DTOs belong to their feature
    ├── users.controller.ts
    └── users.module.ts
```

File naming follows `name.type.ts`, e.g. `trim-strings.pipe.ts` or `timing.interceptor.ts`.
