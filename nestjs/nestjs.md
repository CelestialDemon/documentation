# NestJS Reference: Structures and CLI

A reference for the main building blocks of NestJS and the Nest CLI commands used to create and run them.

---

## 1. Core Idea

NestJS is a framework for building server-side applications in TypeScript (or JavaScript). It is built on top of an HTTP server adapter (Express by default, Fastify optionally) and organizes code around:

- **Modules**: group related features together.
- **Controllers**: handle incoming requests and return responses.
- **Providers**: classes (services, repositories, factories, etc.) that hold logic and can be injected wherever they are needed.
- **Dependency Injection (DI)**: Nest creates and wires up instances for you, so classes receive their dependencies through their constructors.

Almost every Nest building block is a plain class decorated with a decorator from `@nestjs/common`.

---

## 2. Project Structure

A typical project created with the CLI looks like this:

```
src/
├── main.ts                  # Entry point: creates the app and starts listening
├── app.module.ts            # Root module
├── app.controller.ts        # Root controller (optional)
├── app.service.ts           # Root service (optional)
└── items/                   # A feature folder
    ├── items.module.ts
    ├── items.controller.ts
    ├── items.service.ts
    ├── item.entity.ts
    └── dto/
        ├── create-item.dto.ts
        └── update-item.dto.ts
```

Feature-based folders (one folder per feature containing its module, controller, service, DTOs and entities) are the recommended layout.

---

## 3. Entry Point: `main.ts`

The bootstrap file creates the Nest application from the root module and starts the HTTP server.

```ts
import { NestFactory } from '@nestjs/core';
import { AppModule } from './app.module';

async function bootstrap() {
  const app = await NestFactory.create(AppModule);
  await app.listen(3000);
}
bootstrap();
```

Common `NestFactory` methods:

| Method | Purpose |
|---|---|
| `NestFactory.create(AppModule)` | Creates a full HTTP application |
| `NestFactory.createApplicationContext(AppModule)` | Creates a context without an HTTP server (useful for CLI scripts, cron jobs, workers) |
| `NestFactory.createMicroservice(AppModule, options)` | Creates a microservice (TCP, Redis, gRPC, etc.) |

Useful app-level methods: `app.listen(port)`, `app.setGlobalPrefix('api')`, `app.useGlobalPipes(...)`, `app.useGlobalGuards(...)`, `app.useGlobalFilters(...)`, `app.useGlobalInterceptors(...)`, `app.enableCors()`, `app.enableShutdownHooks()`.

---

## 4. Modules

A module is a class decorated with `@Module()`. It is the unit of organization in Nest.

```ts
import { Module } from '@nestjs/common';
import { ItemsController } from './items.controller';
import { ItemsService } from './items.service';

@Module({
  imports: [],            // other modules whose exported providers this module needs
  controllers: [ItemsController], // controllers to register (create routes)
  providers: [ItemsService],      // providers available for injection inside this module
  exports: [ItemsService],        // providers this module shares with modules that import it
})
export class ItemsModule {}
```

| Property | Meaning |
|---|---|
| `imports` | Modules this module depends on. Gives access to their **exported** providers. |
| `controllers` | Controllers that belong to this module. |
| `providers` | Injectable classes/values scoped to this module. |
| `exports` | Subset of providers (or imported modules) made available to importers. |

Key rules:

- The **root module** (`AppModule`) is the starting point; it imports the feature modules.
- Providers are **private** to their module unless exported.
- Modules are **singletons** by default: importing the same module in several places gives the same instance.

### Global modules

A module decorated with `@Global()` is registered once and its exports are available everywhere without importing it.

```ts
import { Global, Module } from '@nestjs/common';

@Global()
@Module({
  providers: [ConfigService],
  exports: [ConfigService],
})
export class ConfigModule {}
```

Use sparingly: global modules hide dependencies.

### Dynamic modules

A dynamic module is configured when imported, usually through a static method such as `forRoot()` or `forFeature()`.

```ts
@Module({})
export class DatabaseModule {
  static forRoot(options: { url: string }): DynamicModule {
    return {
      module: DatabaseModule,
      providers: [{ provide: 'DB_OPTIONS', useValue: options }],
      exports: ['DB_OPTIONS'],
    };
  }
}

// usage
@Module({ imports: [DatabaseModule.forRoot({ url: 'postgres://...' })] })
export class AppModule {}
```

---

## 5. Controllers

A controller is a class decorated with `@Controller()` that declares routes and handles requests.

```ts
import { Controller, Get, Post, Put, Patch, Delete, Param, Body, Query, Headers, HttpCode, HttpStatus } from '@nestjs/common';
import { ItemsService } from './items.service';
import { CreateItemDto } from './dto/create-item.dto';

@Controller('items')                       // base path: /items
export class ItemsController {
  constructor(private readonly itemsService: ItemsService) {}

  @Get()                                   // GET /items
  findAll(@Query('limit') limit?: number) {
    return this.itemsService.findAll(limit);
  }

  @Get(':id')                              // GET /items/:id
  findOne(@Param('id') id: string) {
    return this.itemsService.findOne(id);
  }

  @Post()                                  // POST /items
  @HttpCode(HttpStatus.CREATED)            // override default status code (201 for POST)
  create(@Body() dto: CreateItemDto) {
    return this.itemsService.create(dto);
  }

  @Patch(':id')
  update(@Param('id') id: string, @Body() dto: UpdateItemDto) {
    return this.itemsService.update(id, dto);
  }

  @Delete(':id')
  remove(@Param('id') id: string) {
    return this.itemsService.remove(id);
  }
}
```

### Route decorators

`@Get()`, `@Post()`, `@Put()`, `@Patch()`, `@Delete()`, `@Options()`, `@Head()`, `@All()`.

### Parameter decorators

| Decorator | Gets |
|---|---|
| `@Param('id')` / `@Param()` | Route parameter(s) |
| `@Query('name')` / `@Query()` | Query string value(s) |
| `@Body()` / `@Body('field')` | Request body (or one field) |
| `@Headers('name')` | Request header(s) |
| `@Req()` / `@Request()` | Raw request object (avoid unless needed; it disables some automatic response handling) |
| `@Res()` / `@Response()` | Raw response object (same caveat; use `passthrough: true` to keep Nest's response handling) |
| `@Ip()`, `@Session()`, `@HostParam()` | Client IP, session, host |

### Response handling

- Returning a value (object, array, string) sends it as the response; objects and arrays are serialized to JSON.
- Returning a Promise or Observable is supported; Nest waits for it.
- `@HttpCode(...)` sets the status code.
- `@Header('Name', 'Value')` sets a response header.
- `@Redirect(url, statusCode)` redirects.

---

## 6. Providers and Services

A provider is any class (or value) that can be injected. Services are the most common kind. They are marked with `@Injectable()`.

```ts
import { Injectable, NotFoundException } from '@nestjs/common';

@Injectable()
export class ItemsService {
  private items: Item[] = [];

  findAll(limit?: number) {
    return limit ? this.items.slice(0, limit) : this.items;
  }

  findOne(id: string) {
    const item = this.items.find((i) => i.id === id);
    if (!item) throw new NotFoundException(`Item ${id} not found`);
    return item;
  }

  create(dto: CreateItemDto) {
    const item = { id: crypto.randomUUID(), ...dto };
    this.items.push(item);
    return item;
  }
}
```

### Dependency Injection

Nest reads the constructor parameter types (via `reflect-metadata` and TypeScript's `emitDecoratorMetadata`) and injects matching providers.

```ts
constructor(private readonly itemsService: ItemsService) {}
```

The class must be listed in the `providers` of a module that is visible to the consumer (its own module, or an imported module that exports it).

### Custom providers

| Syntax | Use case |
|---|---|
| `providers: [ItemsService]` | Shorthand for `{ provide: ItemsService, useClass: ItemsService }` |
| `{ provide: 'API_KEY', useValue: 'abc' }` | Inject a constant |
| `{ provide: Logger, useClass: MockLogger }` | Swap implementations (e.g. in tests) |
| `{ provide: 'CONNECTION', useFactory: async () => connect(), inject: [ConfigService] }` | Create a value asynchronously, with dependencies |
| `{ provide: 'ALIAS', useExisting: ItemsService }` | Alias another provider under a different token |

Inject a custom token with `@Inject('API_KEY')`.

### Provider scopes

- **DEFAULT** (singleton): one instance for the whole app. The default and the most efficient.
- **REQUEST**: a new instance per incoming request (`@Injectable({ scope: Scope.REQUEST })`). Has a performance cost.
- **TRANSIENT**: a new instance for each consumer.

### Lifecycle hooks

Providers and controllers can implement hooks: `onModuleInit()`, `onApplicationBootstrap()`, `onModuleDestroy()`, `beforeApplicationShutdown()`, `onApplicationShutdown()`. Call `app.enableShutdownHooks()` in `main.ts` to react to OS signals.

---

## 7. Middleware

Middleware runs before the route handler and has access to the request, response and `next()`. It is a class implementing `NestMiddleware`, or a plain function.

```ts
import { Injectable, NestMiddleware } from '@nestjs/common';
import { Request, Response, NextFunction } from 'express';

@Injectable()
export class LoggerMiddleware implements NestMiddleware {
  use(req: Request, res: Response, next: NextFunction) {
    console.log(`${req.method} ${req.originalUrl}`);
    next();
  }
}
```

Register it in a module by implementing `NestModule`:

```ts
import { MiddlewareConsumer, Module, NestModule, RequestMethod } from '@nestjs/common';

@Module({ controllers: [ItemsController] })
export class ItemsModule implements NestModule {
  configure(consumer: MiddlewareConsumer) {
    consumer
      .apply(LoggerMiddleware)
      .forRoutes({ path: 'items', method: RequestMethod.GET }); // or .forRoutes(ItemsController)
  }
}
```

Use `.exclude(...)` to skip routes. Middleware is Express-level; for Nest-level logic that needs the execution context, prefer guards or interceptors.

---

## 8. Guards

A guard decides whether a request may continue to the handler. Typically used for authentication and authorization. It implements `CanActivate` and returns `true`, `false`, or throws an exception.

```ts
import { CanActivate, ExecutionContext, Injectable, UnauthorizedException } from '@nestjs/common';

@Injectable()
export class AuthGuard implements CanActivate {
  canActivate(context: ExecutionContext): boolean {
    const request = context.switchToHttp().getRequest();
    const token = request.headers.authorization;
    if (!token) throw new UnauthorizedException();
    return true;
  }
}
```

Apply it:

```ts
@UseGuards(AuthGuard)          // on a route or controller
@Get()
findAll() { ... }
```

Scopes: method, controller, or globally with `app.useGlobalGuards(new AuthGuard())` (or `APP_GUARD` provider token inside a module, which keeps DI working).

Guards commonly read metadata set by custom decorators such as `@Roles('admin')` via `Reflector`.

---

## 9. Interceptors

Interceptors wrap the handler. They can run logic before and after it, transform the result, transform exceptions, or override the handler completely (caching, timeouts, response mapping). Implement `NestInterceptor` and use RxJS operators.

```ts
import { CallHandler, ExecutionContext, Injectable, NestInterceptor } from '@nestjs/common';
import { Observable, map } from 'rxjs';

@Injectable()
export class TransformInterceptor implements NestInterceptor {
  intercept(context: ExecutionContext, next: CallHandler): Observable<unknown> {
    return next.handle().pipe(map((data) => ({ data, timestamp: Date.now() })));
  }
}
```

Apply with `@UseInterceptors(TransformInterceptor)`, on a controller, or globally with `app.useGlobalInterceptors(...)`.

---

## 10. Pipes

Pipes transform or validate handler arguments. They run after guards and before the handler.

- **Transformation**: convert input to the expected type, e.g. `ParseIntPipe`, `ParseUUIDPipe`, `ParseBoolPipe`, `DefaultValuePipe`.
- **Validation**: check the input and throw if invalid. Typically `ValidationPipe`.

```ts
@Get(':id')
findOne(@Param('id', ParseIntPipe) id: number) { ... }
```

Global validation with `class-validator` and `class-transformer`:

```ts
// main.ts
app.useGlobalPipes(new ValidationPipe({ whitelist: true, transform: true }));
```

Custom pipe:

```ts
import { PipeTransform, Injectable, ArgumentMetadata, BadRequestException } from '@nestjs/common';

@Injectable()
export class PositiveIntPipe implements PipeTransform<string, number> {
  transform(value: string) {
    const n = parseInt(value, 10);
    if (isNaN(n) || n <= 0) throw new BadRequestException('Must be a positive integer');
    return n;
  }
}
```

---

## 11. DTOs (Data Transfer Objects)

DTOs are classes that describe the shape of incoming data. Combined with `ValidationPipe`, they validate input through decorators from `class-validator`.

```ts
// dto/create-item.dto.ts
import { IsString, IsNotEmpty, IsNumber, Min, IsOptional } from 'class-validator';

export class CreateItemDto {
  @IsString()
  @IsNotEmpty()
  name: string;

  @IsNumber()
  @Min(0)
  price: number;

  @IsOptional()
  @IsString()
  description?: string;
}
```

Update DTOs are often derived with `PartialType` from `@nestjs/mapped-types` (or `@nestjs/swagger` if using Swagger):

```ts
import { PartialType } from '@nestjs/mapped-types';
export class UpdateItemDto extends PartialType(CreateItemDto) {}
```

Other helpers: `PickType`, `OmitType`, `IntersectionType`.

---

## 12. Exception Filters

Exception filters catch exceptions thrown anywhere in the request pipeline and turn them into responses. Nest ships with a built-in filter that handles `HttpException` subclasses.

Built-in HTTP exceptions: `BadRequestException`, `UnauthorizedException`, `ForbiddenException`, `NotFoundException`, `ConflictException`, `InternalServerErrorException`, and more.

```ts
throw new NotFoundException('Item not found');
```

Custom filter:

```ts
import { ArgumentsHost, Catch, ExceptionFilter, HttpException } from '@nestjs/common';

@Catch(HttpException)
export class HttpExceptionFilter implements ExceptionFilter {
  catch(exception: HttpException, host: ArgumentsHost) {
    const ctx = host.switchToHttp();
    const response = ctx.getResponse();
    const status = exception.getStatus();
    response.status(status).json({
      statusCode: status,
      message: exception.message,
      timestamp: new Date().toISOString(),
    });
  }
}
```

Apply with `@UseFilters(HttpExceptionFilter)` or `app.useGlobalFilters(new HttpExceptionFilter())`. Omit `@Catch(...)` arguments to catch everything.

---

## 13. Custom Decorators

Custom decorators bundle metadata or extract values from the request.

Parameter decorator with `createParamDecorator`:

```ts
import { createParamDecorator, ExecutionContext } from '@nestjs/common';

export const CurrentUser = createParamDecorator((data: unknown, ctx: ExecutionContext) => {
  const request = ctx.switchToHttp().getRequest();
  return request.user;
});

// usage
@Get('me')
me(@CurrentUser() user: User) { return user; }
```

Metadata decorator with `SetMetadata`:

```ts
import { SetMetadata } from '@nestjs/common';
export const Roles = (...roles: string[]) => SetMetadata('roles', roles);

// usage with a guard that reads it via Reflector
@Roles('admin')
@Delete(':id')
remove(@Param('id') id: string) { ... }
```

---

## 14. Request Lifecycle

For each incoming request, Nest runs (in order):

1. **Middleware**
2. **Guards** (global → controller → route)
3. **Interceptors**, "before" part (global → controller → route)
4. **Pipes** (global → controller → route, applied to each parameter)
5. **Controller method** (the route handler)
6. **Interceptors**, "after" part (route → controller → global)
7. **Exception filters**, only if something threw at any step (route → controller → global)

---

## 15. Configuration

Use `@nestjs/config` to load environment variables.

```bash
pnpm add @nestjs/config
```

```ts
import { ConfigModule, ConfigService } from '@nestjs/config';

@Module({
  imports: [ConfigModule.forRoot({ isGlobal: true })], // reads .env
})
export class AppModule {}

// inject it
constructor(private config: ConfigService) {}
const port = this.config.get<number>('PORT');
```

---

## 16. Testing

Nest works well with Jest or Vitest. Use `Test.createTestingModule` to build a module with mocked providers.

```ts
import { Test } from '@nestjs/testing';
import { ItemsService } from './items.service';

const module = await Test.createTestingModule({
  providers: [ItemsService],
}).compile();

const service = module.get(ItemsService);
```

Use `.overrideProvider(X).useValue(mock)` to replace dependencies. For HTTP tests, combine with `supertest` and `app.getHttpServer()`.

---

## 17. Nest CLI

The CLI scaffolds, builds and runs Nest projects. Install it globally or use it through `npx` / `pnpm dlx`.

```bash
npm i -g @nestjs/cli
# or
pnpm dlx @nestjs/cli new my-app
```

### Create a project

```bash
nest new my-app                 # prompts for a package manager
nest new my-app -p pnpm         # choose pnpm (npm, yarn, pnpm)
nest new my-app --skip-git      # don't initialize a git repo
nest new my-app --strict        # enable stricter TypeScript settings
```

### Generate code (schematics)

Syntax: `nest generate <schematic> <name>`, or the shorthand `nest g <schematic> <name>`.

| Schematic | Shorthand | Creates |
|---|---|---|
| `module` | `nest g mo` | A module class |
| `controller` | `nest g co` | A controller class (and its spec) |
| `service` | `nest g s` | An injectable service |
| `provider` | `nest g pr` | An injectable provider |
| `class` | `nest g cl` | A plain class |
| `interface` | `nest g itf` | An interface |
| `guard` | `nest g gu` | A guard |
| `interceptor` | `nest g itc` | An interceptor |
| `pipe` | `nest g pi` | A pipe |
| `filter` | `nest g f` | An exception filter |
| `middleware` | `nest g mi` | A middleware |
| `decorator` | `nest g d` | A custom decorator |
| `resource` | `nest g res` | A full CRUD set: module, controller, service and DTOs (asks for transport layer and whether to generate CRUD entry points) |
| `gateway` | `nest g ga` | A WebSocket gateway |
| `library` | `nest g lib` | A library inside a monorepo |
| `application` | `nest g app` | A sub-application inside a monorepo |
| `configuration` | `nest g conf` | A configuration file (`registerAs`) |
| `enhancer` | `nest g e` | A combined guard/interceptor/pipe/filter (scaffolded together) |

Examples:

```bash
nest g resource items           # full CRUD for "items" (most common starting point)
nest g module users
nest g controller users --no-spec   # skip the .spec.ts test file
nest g service users/users          # place it in a subfolder
nest g guard auth --flat            # no extra folder created for the file
nest g class items/dto/create-item.dto --no-spec
nest g resource items --dry-run     # show what would be created, write nothing (-d)
nest g module users --project my-lib  # target a monorepo project
```

Useful generate flags:

| Flag | Effect |
|---|---|
| `--flat` | Do not create a containing folder |
| `--no-spec` | Do not generate a `.spec.ts` file |
| `--dry-run` / `-d` | Preview changes without writing files |
| `--project <name>` | Target a project in a monorepo |
| `--no-select` / `-s` | Skip prompts (e.g. transport layer) |

### Build and run

```bash
nest build                      # compile TypeScript to dist/
nest build --watch             # rebuild on change
nest start                      # build and run dist/main.js
nest start --watch              # restart on file changes (development)
nest start --debug --watch      # start with Node inspector enabled
nest start --exec "node --inspect"  # run with a custom command
```

Note: `nest start --watch` is the usual development command. Equivalent scripts are often defined in `package.json` as `"start:dev": "nest start --watch"`.

### Project information and maintenance

```bash
nest info                       # Nest, Node, package versions and environment
nest add @nestjs/swagger        # install a Nest package and run its setup schematic
nest update                     # update @nestjs/* packages to compatible versions
nest --version                  # CLI version
nest --help                     # all commands
nest g --help                   # options for generate
```

`nest add` runs the package's own install schematic, which typically registers it in `main.ts` or `app.module.ts` for you.

---

## 18. Quick Reference: Which Structure for What?

| I want to... | Use |
|---|---|
| Group a feature | Module (`@Module`) |
| Define URLs and HTTP methods | Controller (`@Controller`, `@Get`, ...) |
| Hold business logic or talk to a DB | Provider / service (`@Injectable`) |
| Run code on every request before routing | Middleware |
| Allow or deny access | Guard (`CanActivate`) |
| Wrap or transform the handler, or the response | Interceptor (`NestInterceptor`) |
| Validate or convert arguments | Pipe (`PipeTransform`) |
| Customize error responses | Exception filter (`@Catch`) |
| Validate request bodies | DTO + `ValidationPipe` |
| Reuse a parameter or metadata shortcut | Custom decorator |
| Configure a module at import time | Dynamic module (`forRoot` / `forFeature`) |
| Share a service everywhere without importing | Global module (`@Global`) |
| Scaffold any of the above | `nest g <schematic> <name>` |

---

## 19. Conclusion: Microservices Structure

Should a microservices setup be multiple Nest apps exposed on different ports inside Docker?

Not necessarily. Each service should be its own Nest app, but the services do not need separate ports to talk to each other.

- **Separate apps**: each microservice is its own Nest application, with its own module tree and entry point.
- **Transport, not ports**: Nest microservices communicate over a transport (TCP, Redis, NATS, RabbitMQ, Kafka, or gRPC) using message patterns (`@MessagePattern`, `@EventPattern`), not HTTP ports.
- **Only the gateway is public**: a single API gateway app exposes an HTTP port (for example 3000) and forwards requests to the internal services.
- **Docker for deployment**: each service runs in its own container. `docker-compose` puts them on a shared network so they can reach each other by service name.
