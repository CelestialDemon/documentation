# Prisma 7 + PostgreSQL (Neon) con pnpm y TypeScript — Resumen del proyecto

Proyecto de prueba (`prisma-pnpm`), independiente, para aprender Prisma 7 antes de integrarlo en un proyecto NestJS.

**Stack:** pnpm · TypeScript · tsx · Prisma ORM 7 (7.10.1) · PostgreSQL alojado en Neon (proyecto `prisma-first-test`, plan gratuito)

---

## Parte 1 — Configuración

### 1.1 Decisiones previas

- **Prisma 7 en lugar de Prisma 8.** Prisma 8 todavía es una *release candidate*, cambia mucho (Node ≥ 22.18, TS ≥ 5.9, el CLI ya no lee `schema.prisma` y aún le faltan funciones). Por eso se usa la versión estable 7 con la versión fijada.
- **Primero un sandbox, luego NestJS.** Prisma 7 introdujo cambios importantes (cliente generado en una carpeta propia, *driver adapters*, `prisma.config.ts`). Además, NestJS usa CommonJS por defecto y Prisma 7 tiende a ESM. Aprenderlo aparte ayuda a separar errores de Prisma de errores de formato de módulos.
- **Base de datos en Neon.** Al crear el proyecto se ofreció **Better Auth** (Neon Auth). Da login gestionado: email/contraseña, OAuth, magic links y OTP. Los usuarios se guardan en el esquema `neon_auth` de tu propia BD y es gratis hasta 60.000 MAU. Se puede activar más tarde desde la consola (Project → Branch → Auth).

### 1.2 Crear el proyecto

```bash
mkdir prisma-pnpm && cd prisma-pnpm
pnpm init                # crea package.json (sin preguntas)
```

> Ojo: es `pnpm init`, no `pnpm --init`.

`pnpm init` solo crea `package.json`, que es el manifiesto del proyecto (metadatos, dependencias y scripts). No instala nada.

### 1.3 Añadir TypeScript

```bash
pnpm add -D typescript tsx @types/node
pnpm tsc --init
```

| Paquete | Para qué |
|---|---|
| `typescript` | El compilador `tsc` (comprueba tipos y compila) |
| `tsx` | Ejecuta `.ts` directamente durante el desarrollo |
| `@types/node` | Tipos de los módulos de Node (`fs`, `process`, …) |

En el proyecto: `tsx` para desarrollo, `tsc` para comprobar tipos y compilar y, opcionalmente, Vitest para tests. Vite solo entra si más adelante hay frontend.

`tsconfig.json`:

```json
{
  "compilerOptions": {
    "target": "ES2023",
    "module": "ESNext",
    "moduleResolution": "bundler",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "outDir": "dist"
  },
  "include": ["src", "generated"]
}
```

En `package.json` se añade `"type": "module"`, que permite `import`/`export` y `await` de nivel superior.

### 1.4 Instalar Prisma

```bash
pnpm add -D prisma@7.10.1
pnpm add @prisma/client @prisma/adapter-pg dotenv
pnpm approve-builds      # seleccionar prisma, @prisma/engines y esbuild
pnpm prisma --version    # comprobar que prisma y @prisma/client son 7.10.1
```

| Paquete | Tipo | Por qué |
|---|---|---|
| `prisma` | dev | Es el CLI (`init`, `migrate`, `generate`, `studio`). La app en ejecución nunca lo importa |
| `@prisma/client` | prod | La librería que tu código usa para consultar |
| `@prisma/adapter-pg` | prod | El *driver adapter* de PostgreSQL. En Prisma 7 el cliente ya no trae su propio driver |
| `dotenv` | prod | Carga `.env` en `process.env`. Prisma 7 ya no lee `.env` automáticamente |

**Problema encontrado:** el comando `prisma` no existía porque el paquete `prisma` faltaba en `devDependencies`. Solo estaban `@prisma/client` y el adapter. La solución fue `pnpm add -D prisma@7.10.1`. `prisma` y `@prisma/client` deben ir **siempre en la misma versión**.

**`pnpm approve-builds`:** pnpm bloquea por defecto los scripts de instalación. Tu elección se guarda en `pnpm-workspace.yaml`, que conviene subir a git:

```yaml
onlyBuiltDependencies:
  - "@prisma/engines"
  - esbuild
  - prisma
```

**`pnpm prisma` vs `pnpm exec prisma`:** hacen lo mismo. pnpm busca primero entre sus comandos propios, luego entre los scripts de `package.json` y por último en los binarios de `node_modules/.bin`.

### 1.5 Inicializar Prisma

```bash
pnpm prisma init --datasource-provider postgresql --output ../generated/prisma
```

- `--datasource-provider postgresql` escribe `provider = "postgresql"` en el schema.
- `--output ../generated/prisma` indica dónde `generate` escribirá el cliente tipado. La ruta es **relativa al schema**, por eso empieza con `../`.
- No se usa `--url`, para que la contraseña no quede en el historial del terminal.

Archivos que crea:

```
prisma-pnpm/
├─ prisma/
│  └─ schema.prisma     ← modelos
├─ prisma.config.ts      ← configuración del CLI
├─ .env                  ← variables de entorno
└─ .gitignore
```

`init` no conecta con la BD, no crea tablas y no genera el cliente.

### 1.6 Variables de entorno y Neon

Una **variable de entorno** es un par nombre/valor que el sistema operativo pasa a cada programa al arrancarlo. Node las expone en `process.env`, siempre como strings. Si una no existe, su valor es `undefined`.

`.env` que da Neon (contraseña oculta):

```env
DATABASE_URL="postgresql://neondb_owner:****@ep-....eu-west-2.aws.neon.tech/neondb?sslmode=require&channel_binding=require"
DATABASE_URL_POOLED="postgresql://neondb_owner:****@ep-...-pooler.c-2.eu-west-2.aws.neon.tech/neondb?sslmode=require&channel_binding=require"
NEON_AUTH_BASE_URL="https://ep-....neonauth.c-2.eu-west-2.aws.neon.tech/neondb/auth"
```

| Variable | Uso |
|---|---|
| `DATABASE_URL` | Conexión **directa**. La usa el CLI (`migrate`, `db pull`, `studio`) |
| `DATABASE_URL_POOLED` | Conexión a través del **pooler** de Neon. La usa la app en ejecución |
| `NEON_AUTH_BASE_URL` | Dirección del servicio Better Auth (no es secreta) |

Notas:
- ⚠️ La contraseña se llegó a pegar en un chat. **Hay que resetearla** en Neon (Roles → `neondb_owner` → Reset password). En adelante, sustitúyela por `xxxx` antes de pegar una URL.
- Si falla la autenticación, quita `&channel_binding=require` de las URLs y deja `?sslmode=require`.
- Si las migraciones se cuelgan, probablemente el CLI está usando la URL `-pooler`.
- Para serverless o edge existe `@prisma/adapter-neon` (`PrismaNeon`).

### 1.7 `prisma.config.ts`

```ts
import "dotenv/config";
import { defineConfig, env } from "prisma/config";

export default defineConfig({
  schema: "prisma/schema.prisma",
  migrations: { path: "prisma/migrations" },
  datasource: { url: env("DATABASE_URL") },   // URL directa de Neon
});
```

En Prisma 7, la URL va aquí y no dentro de `datasource` en el schema.

### 1.8 `.gitignore`

```
node_modules
.env
dist
generated
```

### 1.9 Probar la conexión

```bash
pnpm prisma db pull
```

Con la BD vacía da *"The introspected database was empty"*, y eso **confirma que la conexión funciona**. Un error `P1001` o de autenticación indica que la URL está mal.

---

## Parte 2 — Schema y creación del cliente

### 2.1 La sintaxis del schema

`schema.prisma` está escrito en **Prisma Schema Language (PSL)**, no en TypeScript. Las `@` son **atributos**, no decoradores: son etiquetas que el CLI lee para crear las tablas y generar el cliente, y nada se ejecuta.

- `@` → atributo de campo (`@id`, `@unique`, `@default(...)`, `@db.VarChar(100)`)
- `@@` → atributo de modelo, en su propia línea y normalmente al final (`@@unique([a, b])`)

Ejemplo inicial:

```prisma
model User {
  user_id Int     @id @default(autoincrement())
  name    String?
  email   String  @unique
  isAdmin Boolean @default(false)
}
```

### 2.2 Campos de relación

En `author User @relation(fields: [authorId], references: [id])`:
- `author` **no es una columna**. Es un campo de relación que existe solo en Prisma.
- `authorId` **sí es una columna real** (la clave foránea).
- Basta con escribir un lado de la relación: `pnpm prisma format` añade automáticamente el lado inverso.

Las relaciones **no se cargan por defecto**. Hay que pedirlas con `include` o `select`, y el tipo de TypeScript sigue a lo que pides:

```ts
await prisma.post.findUnique({ where: { id: 1 } });
// { id, title, authorId }   ← sin author

await prisma.post.findUnique({ where: { id: 1 }, include: { author: true } });
await prisma.post.findUnique({ where: { id: 1 }, select: { title: true, author: { select: { email: true } } } });
```

`relationLoadStrategy` decide cómo se ejecuta la consulta:
- `"join"`: una sola consulta SQL (en Postgres, un `LATERAL` join con JSON). Suele ser más rápido con una BD remota como Neon.
- `"query"`: varias consultas, que Prisma combina en la app.

Para ver el SQL que se envía: `new PrismaClient({ adapter, log: ["query"] })`.

### 2.3 El schema del proyecto (universidad)

```prisma
generator client {
  provider = "prisma-client"
  output   = "../generated/prisma"
}

datasource db {
  provider = "postgresql"
}

model departments {
  department_id   Int         @id @default(autoincrement())
  department_name String      @db.VarChar(100)
  building        String      @db.VarChar(50)
  employees       employees[]
  students        students[]
}

model positions {
  position_id   Int         @id @default(autoincrement())
  position_name String      @db.VarChar(100)
  salary        Decimal     @db.Decimal(10, 2)
  employees     employees[]
}

model employees {
  employee_id   Int         @id @default(autoincrement())
  first_name    String      @db.VarChar(50)
  last_name     String      @db.VarChar(50)
  age           Int
  email         String      @db.VarChar(100)
  hire_date     DateTime    @db.Date
  department    departments @relation(fields: [department_id], references: [department_id])
  department_id Int
  position      positions   @relation(fields: [position_id], references: [position_id])
  position_id   Int

  classes classes[]
}

model students {
  student_id      Int         @id @default(autoincrement())
  first_name      String      @db.VarChar(50)
  last_name       String      @db.VarChar(50)
  age             Int
  email           String      @db.VarChar(100)
  enrollment_date DateTime    @db.Date
  department      departments @relation(fields: [department_id], references: [department_id])
  department_id   Int

  enrollments enrollments[]
}

model classes {
  class_id    Int       @id @default(autoincrement())
  class_name  String    @db.VarChar(100)
  room_number String    @db.VarChar(20)
  credits     Int
  employee    employees @relation(fields: [employee_id], references: [employee_id])
  employee_id Int

  enrollments enrollments[]
}

model enrollments {
  enrollment_id Int      @id @default(autoincrement())
  student       students @relation(fields: [student_id], references: [student_id])
  student_id    Int
  class         classes  @relation(fields: [class_id], references: [class_id])
  class_id      Int
  grade         Decimal  @db.Decimal(5, 2)

  @@unique([student_id, class_id])
}
```

Relaciones: un departamento tiene empleados y estudiantes. Un puesto tiene empleados. Un empleado imparte clases. `enrollments` es la tabla intermedia entre estudiantes y clases, con la nota.

Mejoras propuestas antes de migrar:
- `@@unique([student_id, class_id])` en `enrollments`, para que un estudiante no se matricule dos veces en la misma clase.
- `@unique` en los `email` de `employees` y `students` (opcional): `email String @unique @db.VarChar(100)`.
- `grade Decimal?` si la nota se pone después de matricularse (opcional).

### 2.4 Formatear, validar, migrar y generar

```bash
pnpm prisma format                     # ordena el archivo y añade relaciones inversas
pnpm prisma validate                   # comprueba errores sin tocar la BD
pnpm prisma migrate dev --name init    # crea y aplica la migración
pnpm prisma generate                   # genera el cliente tipado
```

`migrate dev`:
1. Compara el schema con la BD de Neon.
2. Escribe el SQL en `prisma/migrations/<timestamp>_init/migration.sql` (los `CREATE TABLE` y las claves foráneas).
3. Ejecuta ese SQL y crea las seis tablas.

Sube `prisma/migrations` a git: es el historial de la estructura de la BD.

> **Prisma 7:** `migrate dev` ya **no** ejecuta `generate`. Hay que lanzarlo después de cada cambio en el schema.

Cada vez que cambies el schema:

```bash
pnpm prisma migrate dev --name describe_el_cambio
pnpm prisma generate
```

### 2.5 Seed (`pnpm prisma db seed`)

> ⚠️ El seed no aparece en las conversaciones del proyecto que he podido consultar. Esto es la configuración estándar de Prisma 7; revisa que coincida con lo que hiciste.

En Prisma 7, el comando del seed se declara en `prisma.config.ts`:

```ts
migrations: {
  path: "prisma/migrations",
  seed: "tsx prisma/seed.ts",
},
```

```bash
pnpm prisma db seed          # ejecuta prisma/seed.ts
pnpm prisma migrate reset    # borra la BD, reaplica las migraciones y ejecuta el seed
```

### 2.6 Instanciar el cliente

`src/index.ts`:

```ts
import "dotenv/config";
import { PrismaClient } from "../generated/prisma/client";
import { PrismaPg } from "@prisma/adapter-pg";

const adapter = new PrismaPg({ connectionString: process.env.DATABASE_URL_POOLED! });
const prisma = new PrismaClient({ adapter });
```

- Se importa desde `../generated/prisma/client`, **no** desde `@prisma/client` (eso es Prisma 6, con `provider = "prisma-client-js"`).
- La app usa la URL **pooled**.
- Los modelos con nombres en minúscula y plural se usan tal cual: `prisma.departments`, `prisma.students`…
- Los campos `Decimal` (`salary`, `grade`) devuelven objetos `Decimal`. Usa `.toNumber()` o `.toString()` para obtener un valor normal.

Scripts de `package.json`:

```json
"scripts": {
  "dev": "tsx watch src/index.ts",
  "start": "tsx src/index.ts",
  "typecheck": "tsc --noEmit",
  "db:migrate": "prisma migrate dev",
  "db:generate": "prisma generate",
  "db:studio": "prisma studio"
}
```

Usa `pnpm start` y no `pnpm dev` para scripts que insertan datos, porque `dev` los volvería a ejecutar en cada guardado.

Ver los datos: `pnpm db:studio` (Prisma Studio) o **Tables** en la consola de Neon.

---

## Parte 3 — Ejercicios

### 3.1 Primer ejercicio: crear y leer con relaciones

```ts
const dept = await prisma.departments.create({
  data: { department_name: "Computer Science", building: "A" },
});

const student = await prisma.students.create({
  data: {
    first_name: "Ana",
    last_name: "García",
    age: 20,
    email: "ana@uni.es",
    enrollment_date: new Date("2026-09-15"),
    department: { connect: { department_id: dept.department_id } },
  },
});

const result = await prisma.students.findMany({
  include: { department: true, enrollments: { include: { class: true } } },
});
console.dir(result, { depth: null });

await prisma.$disconnect();
```

Conceptos: `create`, relación con `connect`, `include` anidado y `console.dir` con `depth: null` para ver los objetos anidados completos.

### 3.2 Referencia de consultas practicadas

**Lectura**
```ts
await prisma.students.findUnique({ where: { student_id: 1 } });
await prisma.students.findUniqueOrThrow({ where: { student_id: 1 } });
await prisma.students.findFirst({ where: { first_name: "Ana" } });
await prisma.students.findMany();
```

**Filtros** (`equals`, `not`, `in`, `notIn`, `lt`, `lte`, `gt`, `gte`, `contains`, `startsWith`, `endsWith`, `OR`, `NOT`)
```ts
await prisma.employees.findMany({
  where: {
    email: { endsWith: "@uni.es" },
    last_name: { contains: "gar", mode: "insensitive" },
    hire_date: { gte: new Date("2020-01-01") },
    OR: [{ age: { lt: 30 } }, { age: { gt: 60 } }],
  },
});

// Filtrar por relación: some / every / none / is
await prisma.students.findMany({ where: { enrollments: { some: { grade: { gte: 9 } } } } });
```

**Select, include y omit** (no se pueden usar `select` e `include` en el mismo nivel)
```ts
await prisma.employees.findMany({
  select: { first_name: true, position: { select: { position_name: true } } },
});
await prisma.departments.findMany({ include: { _count: { select: { students: true } } } });
await prisma.students.findMany({ omit: { email: true } });
```

**Ordenación y paginación**
```ts
await prisma.employees.findMany({ orderBy: [{ last_name: "asc" }, { hire_date: "desc" }] });
await prisma.students.findMany({ orderBy: { department: { department_name: "asc" } } });
await prisma.students.findMany({ skip: 20, take: 10 });
await prisma.students.findMany({ take: 10, skip: 1, cursor: { student_id: lastId } });
await prisma.employees.findMany({ distinct: ["department_id"] });
```

**Creación**
```ts
await prisma.positions.createMany({
  data: [{ position_name: "Professor", salary: 3500 }, { position_name: "Assistant", salary: 2200 }],
  skipDuplicates: true,
});
// createManyAndReturn() devuelve también las filas creadas
```

**Actualización**
```ts
await prisma.positions.update({ where: { position_id: 1 }, data: { salary: { increment: 100 } } });
await prisma.employees.updateMany({ where: { department_id: 1 }, data: { age: { increment: 1 } } });
await prisma.enrollments.upsert({
  where: { student_id_class_id: { student_id: 1, class_id: 1 } },
  update: { grade: 8.5 },
  create: { student_id: 1, class_id: 1, grade: 8.5 },
});
```

**Borrado**
```ts
await prisma.enrollments.delete({ where: { enrollment_id: 1 } });
await prisma.enrollments.deleteMany({ where: { grade: { lt: 5 } } });
// Para borrar en cascada: onDelete: Cascade en el @relation
```

**Agregación y agrupación**
```ts
await prisma.students.count();
await prisma.positions.aggregate({ _avg: { salary: true }, _max: { salary: true } });
await prisma.enrollments.groupBy({
  by: ["class_id"],
  _avg: { grade: true },
  having: { grade: { _avg: { gt: 7 } } },
  orderBy: { _avg: { grade: "desc" } },
});
```

**Transacciones y SQL crudo**
```ts
await prisma.$transaction([
  prisma.enrollments.deleteMany({ where: { student_id: 1 } }),
  prisma.students.delete({ where: { student_id: 1 } }),
]);

await prisma.$transaction(async (tx) => {
  const s = await tx.students.findUniqueOrThrow({ where: { student_id: 1 } });
  await tx.enrollments.create({ data: { student_id: s.student_id, class_id: 2, grade: 7 } });
});

await prisma.$queryRaw`SELECT * FROM students WHERE student_id = ${id}`;
```

### 3.3 Ejercicios realizados en VS Code

> 📌 **PENDIENTE:** aquí va el fragmento de código de tus ejercicios en VS Code. No llegó adjunto en el mensaje. Pégalo en el chat y lo integro en esta sección con su explicación.

---

## Chuleta de comandos

| Comando | Qué hace |
|---|---|
| `pnpm init` | Crea `package.json` |
| `pnpm add -D prisma@7.10.1` | Instala el CLI |
| `pnpm add @prisma/client @prisma/adapter-pg dotenv` | Instala el runtime, el adapter y dotenv |
| `pnpm approve-builds` | Aprueba los scripts de instalación |
| `pnpm prisma --version` | Comprueba versiones |
| `pnpm prisma init --datasource-provider postgresql --output ../generated/prisma` | Crea el schema, la config y `.env` |
| `pnpm prisma db pull` | Introspecciona la BD (también sirve para probar la conexión) |
| `pnpm prisma format` | Formatea el schema y añade relaciones inversas |
| `pnpm prisma validate` | Valida el schema |
| `pnpm prisma migrate dev --name X` | Crea y aplica una migración (desarrollo) |
| `pnpm prisma migrate deploy` | Aplica migraciones pendientes (producción/CI) |
| `pnpm prisma migrate reset` | Borra la BD, reaplica las migraciones y ejecuta el seed |
| `pnpm prisma db push` | Sincroniza el schema sin migración (prototipos) |
| `pnpm prisma generate` | Genera el cliente tipado |
| `pnpm prisma db seed` | Ejecuta el seed |
| `pnpm prisma studio` | Interfaz web para ver y editar datos |

## Próximo paso: integrar en NestJS

1. Instalar y configurar igual que en el sandbox, en una rama de git.
2. En el `generator`, añadir `moduleFormat = "cjs"`.
3. Crear un `PrismaService` que extienda `PrismaClient`, pasándole el adapter en el constructor y usando `onModuleInit` (`$connect`) y `onModuleDestroy` (`$disconnect`).
4. Exportarlo desde un `PrismaModule` marcado `@Global()` e inyectarlo con `constructor(private prisma: PrismaService) {}`.
5. Si el proyecto ya usa otro ORM, migrar módulo a módulo y dejar que una sola herramienta gestione las migraciones.