# NestJS: modules, imports, dependency injection and `Reflect`

Study notes on how NestJS builds an application from decorated classes: decorators write metadata, `reflect-metadata` stores it, and Nest's container reads it at startup to create and wire every instance.

---

## 1. The big picture (Inversion of Control)

You don't call `new` on your services, controllers or pipes. You only:

1. **Write classes.**
2. **Describe them with decorators** (`@Module`, `@Injectable`, `@Controller`, `@Get`, `@Inject`…).

Decorators don't *do* the work: they only **record metadata** on the classes. At startup, Nest reads that metadata, builds a graph of modules, creates every instance in dependency order, and wires controllers into the HTTP server.

> Decorators (plus TypeScript's `design:paramtypes`) describe each class, using `reflect-metadata` as storage. Nest reads those descriptions to build the module graph, instantiate everything in a container, and register routes with their guards, pipes and interceptors.

Note: NestJS is *inspired by* Angular's DI style, but it does not depend on Angular.

---

## 2. Decorators in Nest

Nest uses TypeScript's **legacy decorators** (`experimentalDecorators: true`), not the newer TC39 standard ones (which don't support parameter decorators).

### Kinds of decorators and what they receive

| Placement | Example | `target` | `key` | `index` |
|---|---|---|---|---|
| Class | `@Injectable() class A {}` | the class (constructor) | — | — |
| Method | `@Get() findAll() {}` | the prototype | `'findAll'` | — (+ descriptor) |
| Property | `@Inject('X') private foo` | the **prototype** | `'foo'` | `undefined` |
| Constructor parameter | `constructor(@Inject('X') foo)` | the **class** | `undefined` | `0`, `1`, … |

A decorator on a class field is a **property decorator**, not a parameter decorator.

### Decorator factories

`@Inject(token)` is a **decorator factory**: a function that is *called* with your arguments and *returns* the real decorator. The closure keeps your argument available.

```ts
Inject('HTTP_OPTIONS')                 // factory → returns a function
(target, key, index) => { ... }        // the decorator TypeScript actually calls
```

- That's why you write `@Inject(...)` / `@Injectable()` with parentheses. Without them, TS would call the factory itself as the decorator and nothing would be registered.
- TS always calls a decorator with fixed arguments (`target`, `key`, `index`), so a factory is the only way to pass your own values (a token, a path, options).
- Almost all Nest decorators are factories: `@Injectable()`, `@Controller('users')`, `@Get(':id')`, `@Module({...})`, `@Inject(TOKEN)`.
- A non-factory decorator is used without parentheses: `@Logged foo;`.

### When decorators run

**Once, when the class is defined** (when its file is first evaluated) — not per instance.

---

## 3. `Reflect` and `reflect-metadata`

### 3.1 JavaScript already has `Reflect`

`Reflect` is a built-in global object (ES2015) with static methods that perform basic object operations — the same operations the language does internally (they also mirror `Proxy` traps):

```ts
class User { name = "John"; }
const user = new User();

Reflect.get(user, "name");                 // "John"   same as user.name
Reflect.set(user, "age", 30);              // same as user.age = 30
Reflect.has(user, "name");                 // same as 'name' in user
Reflect.deleteProperty(user, "age");       // same as delete user.age
Reflect.ownKeys(user);                     // ['name']
Reflect.construct(Date, [2026, 0, 1]);     // same as new Date(2026, 0, 1)
```

JavaScript does **not** natively provide:

```ts
Reflect.getMetadata()     // ❌ not built-in
Reflect.defineMetadata()  // ❌ not built-in
```

### 3.2 The `reflect-metadata` library extends `Reflect`

```bash
npm install reflect-metadata
```

```ts
import "reflect-metadata";   // Nest's packages already do this for you
```

It adds methods (`defineMetadata`, `getMetadata`, `hasMetadata`, `getOwnMetadata`, …) to the **same** global `Reflect` object:

```ts
class User {}

Reflect.defineMetadata("role", "admin", User);          // on the class
Reflect.defineMetadata("role", "id-field", User, "id"); // on property 'id'

Reflect.getMetadata("role", User);        // "admin"
Reflect.getMetadata("role", User, "id");  // "id-field"
```

**Metadata** = information *about* something, attached to it without becoming a normal property.

### 3.3 One `Reflect`, extended

There aren't two `Reflect` objects. There is one global object; the library puts extra tools in the same toolbox.

| Method | Origin |
|---|---|
| `get()`, `set()`, `has()`, `deleteProperty()`, `construct()` | Native JavaScript |
| `defineMetadata()`, `getMetadata()`, `hasMetadata()`, `getOwnMetadata()` | Added by `reflect-metadata` |

### 3.4 Metadata vs a normal property

```js
// Normal (static) property — becomes visible on the class
class User {}
User.role = "admin";            // plain JS (in TS you'd declare `static role`)
console.log(User.role);         // "admin"

// Metadata — stored separately
class Admin {}
Reflect.defineMetadata("role", "admin", Admin);
console.log(Admin.role);                          // undefined
console.log(Reflect.getMetadata("role", Admin));  // "admin"
Object.keys(Admin);                               // []
```

Internally, `reflect-metadata` is roughly a `WeakMap`:

```
target object  →  propertyKey (or undefined)  →  metadataKey  →  value
   User                 undefined                  'role'        'admin'
   User                 'id'                       'role'        'id-field'
```

### 3.5 Prototype-chain lookup

- `getMetadata` walks the **prototype chain** of the target if the key isn't found on it.
- `getOwnMetadata` checks only the object itself.

Since `Object.getPrototypeOf(Child) === Parent` for classes, a subclass "sees" its parent's metadata — this is how inherited injections work (see §5).

### 3.6 Why this matters in NestJS

When Nest sees `@Get()`, the decorator stores route metadata. Conceptually:

```ts
@Controller('users')
class UsersController {
  @Get()
  findAll() { return ['John', 'Alice']; }
}

// conceptually, what @Get() does:
Reflect.defineMetadata("path", "/", UsersController.prototype.findAll);

// later, Nest reads it back:
Reflect.getMetadata("path", UsersController.prototype.findAll);
```

(The real implementation uses its own keys and extra routing info, but the idea is the same.) That's how Nest discovers which methods handle which HTTP requests.

### 3.7 TypeScript also writes metadata: `design:paramtypes`

With `emitDecoratorMetadata: true` in `tsconfig`, the compiler records constructor parameter types — **only for classes that have at least one decorator**:

```ts
@Injectable()
export class UsersService {
  constructor(private repo: UsersRepository, private config: ConfigService) {}
}
```

compiles to roughly:

```js
UsersService = __decorate([
  Injectable(),
  __metadata('design:paramtypes', [UsersRepository, ConfigService]),
], UsersService);
```

That array is how Nest knows what to pass to `new UsersService(...)`. **This is the real reason a service needs `@Injectable()`**: without any decorator, TS emits no type metadata.

Interfaces and generics (`T`) are erased at runtime → nothing usable is emitted → you need `@Inject(TOKEN)`.

### Key takeaways

- `Reflect` → built into JavaScript.
- `reflect-metadata` → external library that adds metadata capabilities to that same `Reflect`.
- `Reflect.defineMetadata()` → stores information about a class, method or property.
- `Reflect.getMetadata()` → reads it (walking the prototype chain).
- TypeScript's `emitDecoratorMetadata` writes `design:paramtypes` into the same storage.
- NestJS → uses this to make decorators, DI, controllers and routes work.

---

## 4. Metadata each decorator stores

| Decorator | Stored on | Key(s) → value |
|---|---|---|
| `@Module({...})` | class | `'imports'`, `'providers'`, `'controllers'`, `'exports'` → arrays |
| `@Global()` | class | `'__module:global__'` → true |
| `@Injectable()` | class | `'__injectable__'` → true, `'scope:options'` |
| `@Controller('users')` | class | `'__controller__'` → true, `'path'` → `'users'` |
| `@Get(':id')` | method | `'path'` → `':id'`, `'method'` → GET |
| `@Body()`, `@Param('id')` | class + method name | `'__routeArguments__'` |
| `@UseGuards()` / `@UsePipes()` | class or method | `'__guards__'` / `'__pipes__'` |
| `@Inject(TOKEN)` (param) | class | `'self:paramtypes'` → `[{ index, param: token }]` |
| `@Inject(TOKEN)` (property) | class | `'self:properties_metadata'` → `[{ key, type: token }]` |
| *(TS compiler)* | class | `'design:paramtypes'` → constructor types |

There is **no** `@Pipe()` or `@Guard()` decorator: pipes, guards, interceptors and filters are `@Injectable()` classes implementing an interface (`PipeTransform`, `CanActivate`…), attached with `@UsePipes`, `@UseGuards`, etc.

---

## 5. `@Inject()` in depth

### The code (simplified)

```ts
export function Inject(token?) {
  return (target: object, key: string | symbol, index?: number) => {
    if (typeof index === 'number') {
      // constructor parameter → store { index, param: token } under SELF_DECLARED_DEPS_METADATA
      return;
    }
    // property decorator
    const props = Reflect.getMetadata(PROPERTY_DEPS_METADATA, target.constructor) || [];
    Reflect.defineMetadata(
      PROPERTY_DEPS_METADATA,
      [...props, { key, type: token }],   // { key: 'httpClient', type: 'HTTP_OPTIONS' }
      target.constructor,
    );
  };
}
```

Step by step:

1. **Factory**: `Inject(token)` returns the decorator; `token` lives in the closure.
2. **`typeof index === 'number'`** distinguishes constructor-parameter use from property use.
3. **`target.constructor`**: for a property, `target` is the prototype; `prototype.constructor` is the class. Metadata goes on the class because the injector works with classes.
4. **`|| []`**: one entry per decorated property; the first decorator finds nothing.
5. **`[...props, …]` instead of `push`**: `getMetadata` walks the prototype chain, so in `class Child extends Base`, it may return **Base's** array. Spreading creates a new array stored on `Child`, so `Child` gets `[a, b]` while `Base` keeps `[a]`.

### Property injection does NOT touch the prototype

```ts
@Injectable()
export class HttpService<T> {
  @Inject('HTTP_OPTIONS')
  private readonly httpClient: T;
}
```

The decorator never writes `prototype.httpClient`. It only records "property `httpClient` wants `'HTTP_OPTIONS'`". The injector later does:

```ts
const instance = new HttpService(...ctorDeps);   // 1. construct
instance.httpClient = resolved('HTTP_OPTIONS');  // 2. assign ON THE INSTANCE
```

Consequences:

- Nothing on the prototype → nothing to be shadowed by class fields (`useDefineForClassFields` defines an own `undefined` field per instance, but Nest assigns after that).
- **Not available inside the constructor** (assigned after `new`) — use constructor injection or `onModuleInit()`.
- `readonly` is TS-only; the injector writes at runtime anyway.
- The string token is needed because `T` is erased.
- Nest recommends constructor injection; property injection is mainly for base classes.

---

## 6. `@Module({...})` options

Exactly four keys, all optional:

```ts
@Module({
  imports: [],      // modules whose EXPORTED providers this module uses
  controllers: [],  // route-handling classes
  providers: [],    // what the injector can create in this module
  exports: [],      // what other modules may use from this one
})
```

### `providers` — forms

```ts
providers: [
  UsersService,                                              // = { provide: UsersService, useClass: UsersService }
  { provide: ConfigService, useClass: MockConfig },          // different implementation
  { provide: 'HTTP_OPTIONS', useValue: { timeout: 5000 } },  // ready-made value
  {                                                          // built by a function (can be async)
    provide: 'DB_CONNECTION',
    useFactory: async (config: ConfigService) => connect(config.get('DB_URL')),
    inject: [ConfigService],
  },
  { provide: 'AliasedLogger', useExisting: LoggerService },  // alias
]
```

Extra options: `scope: Scope.REQUEST | Scope.TRANSIENT` (default is singleton), `durable`. Tokens can be classes, strings or symbols.

### `controllers`

Classes decorated with `@Controller()`. Nest instantiates them (with DI) and registers their routes. Controllers can't be injected.

### `imports`

```ts
imports: [
  DatabaseModule,                             // module class
  ConfigModule.forRoot({ isGlobal: true }),   // dynamic module
  forwardRef(() => OrdersModule),             // circular module imports
]
```

**Only modules** go here. A service in `imports` throws at startup.

### `exports`

```ts
exports: [UsersService, 'HTTP_OPTIONS', DatabaseModule]   // re-exporting a module is allowed
```

You can only export what the module **provides** or **imports**.

### Related

- `@Global()`: exports available everywhere without importing (module must still be imported once, e.g. in `AppModule`).
- **Dynamic modules** (`forRoot()`, `register()`): return `{ module, providers, exports, imports, controllers, global? }`.

```ts
@Module({})
export class HttpModule {
  static register(options: HttpOptions): DynamicModule {
    return {
      module: HttpModule,
      providers: [{ provide: 'HTTP_OPTIONS', useValue: options }, HttpService],
      exports: [HttpService],
    };
  }
}
// imports: [HttpModule.register({ timeout: 5000 })]
```

### The three rules

- **`providers`**: what this module creates (usable inside it).
- **`exports`**: which of those (or which imported modules) others may use.
- **`imports`**: which modules' exports this module wants.

---

## 7. Why modules if the service already `import`s the class?

The file `import` and the module config do different jobs.

| File `import` (ES modules) | `@Module` config (Nest) |
|---|---|
| Gives a **reference to the class** (and its type) | Tells Nest the class **exists** and how to **provide** it |
| No instance, no lifecycle | Who creates it, how (`useFactory`, `useValue`…), which implementation |
| Any file can import any exported class | **Encapsulation**: only exported providers can be injected elsewhere |

- Nest **never scans your files**. It only knows what's reachable from `AppModule` through module metadata.
- Many dependencies (DB connections, config objects) can't be expressed as an `import` + `new`.
- **Substitution**: the consumer names a token; the module decides the implementation (tests: `overrideProvider`).
- **Lifecycle**: singleton / request / transient is decided in config, not in every consumer.
- It's a design choice: Angular has `providedIn: 'root'`, some libraries auto-register. Nest chose explicit registration.

> The file `import` says *what the class is*; the module says *how this app provides it and who's allowed to use it*.

---

## 8. Sharing a service between modules

```ts
// users.module.ts
@Module({
  controllers: [UsersController],
  providers: [UsersService],
  exports: [UsersService],          // 1. export
})
export class UsersModule {}

// orders.module.ts
@Module({
  imports: [UsersModule],           // 2. import the MODULE
  providers: [OrdersService],       //    do NOT list UsersService here
})
export class OrdersModule {}

// orders.service.ts
import { UsersService } from '../users/users.service';   // still needed: type + token
@Injectable()
export class OrdersService {
  constructor(private readonly usersService: UsersService) {}   // 3. inject
}
```

| What you write | Result |
|---|---|
| `imports: [UsersModule]` + `UsersModule` exports `UsersService` | ✅ Shared singleton; `UsersModule` handles its deps |
| `providers: [UsersService]` in `OrdersModule` | ⚠️ Second, separate instance; you must provide all its deps too |
| `imports: [UsersService]` | ❌ Error: only modules go in `imports` |
| Forgot `exports` | ❌ "Nest can't resolve dependencies of OrdersService (?)… is available in the OrdersModule context" |

---

## 9. How the code does it (Nest internals, simplified)

### Data structures

```ts
class Module {
  providers = new Map<Token, InstanceWrapper>(); // what this module creates
  imports   = new Set<Module>();                 // links to other Module objects
  exports   = new Set<Token>();                  // tokens others may see
}
class InstanceWrapper { metatype: Type; instance?: any; }
class NestContainer   { modules = new Map<Token, Module>(); globalModules = new Set<Module>(); }
```

- "Second instance" = a second `InstanceWrapper` in another module's `providers` map.
- "Importing" = adding a link to the `imports` set. "Exporting" = adding a token to `exports`.

### Phase 1 — Scan (`DependenciesScanner`)

```ts
function scan(container, metatype): Module {
  if (container.modules.has(metatype)) return container.modules.get(metatype); // one Module per class
  const mod = new Module(metatype);
  container.modules.set(metatype, mod);
  if (isGlobal(metatype)) container.globalModules.add(mod);

  for (const imp of Reflect.getMetadata('imports', metatype) ?? []) {
    if (!isModule(imp)) throw new Error(`${imp.name} in imports is not a module`);
    mod.imports.add(scan(container, imp));                       // recursive
  }
  for (const p of Reflect.getMetadata('providers', metatype) ?? []) {
    mod.providers.set(p, new InstanceWrapper(p));
  }
  for (const e of Reflect.getMetadata('exports', metatype) ?? []) {
    if (!mod.providers.has(e) && ![...mod.imports].some(m => m.metatype === e))
      throw new Error(`cannot export ${e.name}`);
    mod.exports.add(e);
  }
  return mod;
}
```

(Dynamic modules get a token computed from class + options, so `register({a})` and `register({b})` are different modules.)

### Phase 2 — Bind global modules (`bindGlobalScope`)

```ts
container.modules.forEach(mod =>
  container.globalModules.forEach(g => { if (mod !== g) mod.addImport(g); })
);
```

Global modules (marked by `@Global()` or `global: true`, e.g. `ConfigModule.forRoot({ isGlobal: true })`) are added to **every module's `imports` set**. The injector has no special "global" logic. Exports still apply, there's still one instance, and the module must be reachable from `AppModule` to be scanned. Nest's internal core module (`Reflector`, `ModuleRef`, `HttpAdapterHost`) is global the same way.

### Phase 3 — Lookup (`Injector.lookupComponent`)

```ts
function lookup(mod, token) {
  if (mod.providers.has(token)) return { host: mod, wrapper: mod.providers.get(token) }; // own first
  for (const imported of mod.imports) {
    if (imported.exports.has(token) && imported.providers.has(token))                   // encapsulation rule
      return { host: imported, wrapper: imported.providers.get(token) };
    // …plus recursion through re-exported modules
  }
  return null;
}
```

### Phase 4 — Instantiate (`Injector.loadProvider`)

```ts
function instantiate(mod, wrapper) {
  if (wrapper.instance) return wrapper.instance;                  // singleton
  const deps = Reflect.getMetadata('design:paramtypes', wrapper.metatype) ?? [];
  const args = deps.map((dep, i) => {
    const found = lookup(mod, dep);
    if (!found) throw new Error(`Nest can't resolve dependencies of ${wrapper.metatype.name} … index [${i}]`);
    return instantiate(found.host, found.wrapper);                // built from its OWN module
  });
  wrapper.instance = new wrapper.metatype(...args);
  // then property injections: instance[key] = resolved(token)
  return wrapper.instance;
}
```

Key detail: dependencies are built **from their host module**, so `UsersRepository` is resolved inside `UsersModule` and `OrdersModule` never needs to know about it. A copy of `UsersService` registered in `OrdersModule` looks from `OrdersModule` and fails to find `UsersRepository`.

A runnable mini-container reproducing this gave:

```
same UsersService instance: true
Nest can't resolve dependencies of OrdersService: UsersService at index [0] is not available in OM2
Nest can't resolve dependencies of UsersService: UsersRepository at index [0] is not available in OM3
UsersService in imports is not a module
```

(Real Nest adds async factories, scopes, `forwardRef` and property injection on top.)

---

## 10. Constructor injection: TypeScript vs Nest

### Parameter properties are a **TypeScript** feature

```ts
constructor(private readonly prisma: PrismaService) {}
```

is shorthand for:

```ts
private readonly prisma: PrismaService;
constructor(prisma: PrismaService) { this.prisma = prisma; }
```

Any modifier (`private`, `protected`, `public`, `readonly`) triggers it; without one, it's just a local parameter. Compiled output:

```js
let DepartmentsService = class DepartmentsService {
    prisma;
    constructor(prisma) { this.prisma = prisma; }        // generated by TS
};
DepartmentsService = __decorate([
    Injectable(),
    __metadata("design:paramtypes", [PrismaService])     // read by Nest
], DepartmentsService);
```

- **TypeScript (compile time)**: creates the field + assignment, and emits `design:paramtypes`.
- **Nest (runtime)**: reads `design:paramtypes`, resolves instances, calls `new DepartmentsService(prismaInstance)`.

The same `this.prisma = prisma` runs if you call `new DepartmentsService(fakePrisma)` yourself in a unit test.

Caveat: parameter properties generate code, so they don't work with Node's type stripping or `erasableSyntaxOnly: true`. Fine with `tsc`/SWC builds.

Use the long form when you need to transform the value before storing it.

### Dependencies are passed **by position**

```ts
constructor(
  private readonly prisma: PrismaService,                 // index 0
  @Inject('HTTP_OPTIONS') private readonly opts: any,    // index 1 → token overrides type
) {}
// new DepartmentsService(prismaInstance, httpOptions)
```

- Parameter **names don't matter**, only types/tokens and positions.
- `@Inject()` replaces the type at its index (that's why `Inject` checks `typeof index === 'number'`).
- All dependencies are resolved **before** the constructor runs.
- `@Optional()` → `undefined` instead of an error.
- Errors report positions: `(PrismaService, ?)` = index 1 failed.

---

## 11. Startup: from `nest start --watch` to a running server

### The CLI

1. Reads `nest-cli.json` / `tsconfig.json`.
2. Compiles `src/**/*.ts` → `dist/` (`tsc` by default, or SWC/webpack), emitting `design:paramtypes`.
3. Spawns `node dist/main.js`.
4. With `--watch`: on save → recompile → **kill** → spawn again. Everything (metadata, modules, singletons, DB connections) is rebuilt from scratch. It's a restart, not hot reload.

### `main.ts` — the entry point

```ts
import { NestFactory } from '@nestjs/core';
import { AppModule } from './app.module.js';   // ← importing this runs ALL decorators

async function bootstrap() {
  const app = await NestFactory.create(AppModule);
  await app.listen(process.env.PORT ?? 3000);
}
bootstrap();
```

### Phases and their log lines

| Phase | What happens | Log |
|---|---|---|
| Load files | `import AppModule` loads the file tree; decorators write metadata | — |
| `NestFactory.create` | creates `NestContainer` | `[NestFactory] Starting Nest application...` |
| Scan | `Module` objects from `@Module` metadata | — |
| Bind globals | global modules added to every module's imports | — |
| Instantiate | `design:paramtypes` → lookup → `new` → cache | `[InstanceLoader] XModule dependencies initialized` |
| Routes | controller metadata → handlers on Express/Fastify | `[RoutesResolver] …` / `[RouterExplorer] Mapped {/departments, GET} route` |
| Hooks | `onModuleInit()`, `onApplicationBootstrap()` | — |
| Listen | server opens the port | `[NestApplication] Nest application successfully started` |

Everything starts at `AppModule`: a module not reachable from it through `imports` doesn't exist for Nest, even if its file is imported somewhere.

### Routing (`RouterExplorer`)

Location: `node_modules/@nestjs/core/router/` (source: `packages/core/router/` in the `nestjs/nest` repo).

| File | Role |
|---|---|
| `routes-resolver.ts` | loops modules/controllers, calls `RouterExplorer` |
| `router-explorer.ts` | reads path/method metadata, registers handlers on the adapter |
| `paths-explorer.ts` | finds methods with `@Get`/`@Post`… metadata |
| `router-execution-context.ts` | builds the per-request pipeline: guards → interceptors → pipes → handler |
| `route-params-factory.ts` | extracts `@Body()`, `@Param()`, `@Query()` values |

Call chain: `NestApplication.init()` → `registerRouter()` → `RoutesResolver.resolve()` → `RouterExplorer.explore()` → `httpAdapter.get('/departments/:id', handler)`.

---

## 12. Example: this project's `AppModule`

```ts
@Module({
  imports: [ConfigModule.forRoot({ isGlobal: true }), PrismaModule, DepartmentsModule],
  controllers: [AppController],
  providers: [
    AppService,
    { provide: APP_PIPE, useClass: ZodValidationPipe },
  ],
})
export class AppModule {}
```

- **File imports** (`import … from './x.js'`) make the classes exist; **`imports: []`** puts modules in the graph. `.js` extensions → ESM (`"module": "nodenext"`).
- **`ConfigModule.forRoot({ isGlobal: true })`**: dynamic + global; `ConfigService` injectable everywhere; loads `.env`.
- **`PrismaModule`**: exports `PrismaService` (needs `@Global()` or explicit imports in feature modules).
- **`DepartmentsModule`**: listing it is what makes `/departments` routes exist.
- **`AppController` / `AppService`**: the CLI's "Hello World" sample. `AppService` does **not** do routing; routing comes from controller metadata read by Nest's core. Safe to delete if unused.
- **`APP_PIPE`**: special token; Nest collects these providers and applies them as global pipes. Better than `app.useGlobalPipes(new …)` because the container creates it, so it can inject dependencies. Same pattern: `APP_GUARD`, `APP_INTERCEPTOR`, `APP_FILTER`.

Resulting graph:

```
AppModule (root)
 ├─ ConfigModule        (global → linked into every module)
 ├─ PrismaModule        → exports PrismaService
 ├─ DepartmentsModule   → DepartmentsController → DepartmentsService → PrismaService
 ├─ AppController → AppService
 └─ APP_PIPE → ZodValidationPipe (applied to every route)
 (+ Nest's hidden global core module: Reflector, ModuleRef, HttpAdapterHost)
```

Instances are created in dependency order, once each:
`ConfigService`, `PrismaService` → `DepartmentsService(prisma)` → `DepartmentsController(service)`, `AppService` → `AppController(appService)`, `ZodValidationPipe`.

---

## 13. Setting up `PrismaModule`

```ts
// prisma/prisma.service.ts
@Injectable()
export class PrismaService extends PrismaClient implements OnModuleInit, OnModuleDestroy {
  async onModuleInit()    { await this.$connect(); }     // fail fast on bad DATABASE_URL
  async onModuleDestroy() { await this.$disconnect(); }  // close the pool
}
```

With Prisma 7's `prisma-client` generator, import from your generated folder and pass a driver adapter:

```ts
import { PrismaClient } from '../generated/prisma/client.js';
import { PrismaPg } from '@prisma/adapter-pg';

constructor() {
  super({ adapter: new PrismaPg({ connectionString: process.env.DATABASE_URL }) });
}
```

```ts
// prisma/prisma.module.ts — Option A: global (common for Prisma)
@Global()
@Module({ providers: [PrismaService], exports: [PrismaService] })
export class PrismaModule {}

// Option B: explicit — drop @Global() and add imports: [PrismaModule] in each feature module
```

Usage:

```ts
@Injectable()
export class DepartmentsService {
  constructor(private readonly prisma: PrismaService) {}
  findAll() { return this.prisma.department.findMany(); }
}
```

⚠️ Never add `PrismaService` to a feature module's `providers`: each copy is a separate `PrismaClient` with its **own connection pool**, which can exhaust the database's connection limit.

---

## 14. Cheat sheet

- Decorators **describe**; Nest **builds**. You write classes, Nest calls `new`.
- `Reflect` is native; `reflect-metadata` adds `defineMetadata`/`getMetadata` to it.
- `@Injectable()` mainly exists so TS emits `design:paramtypes`.
- Constructor deps are resolved **by position**; `@Inject(token)` overrides one position.
- `this.prisma` comes from **TypeScript parameter properties**, not from Nest.
- Property injection (`@Inject` on a field) is assigned **after** the constructor.
- `imports` = modules only. `exports` = your providers or imported modules. `providers` = what you create.
- Import the **module**, don't re-provide the **service** (or you get a second instance).
- Global modules are just auto-added to every module's `imports`.
- Startup order: load files → scan → bind globals → instantiate → routes → hooks → listen.
- `nest start --watch` recompiles and **restarts** the whole process on every save.
