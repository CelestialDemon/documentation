# CASL with Prisma

How to put `@casl/prisma` v2 in front of a Prisma 7 database. Everything here is
taken from [src/casl-prisma/11-prisma.ts](src/casl-prisma/11-prisma.ts), which
asserts each claim against the seeded blog schema, so if something looks
surprising, run it and watch it happen.

```sh
pnpm add @casl/prisma           # @casl/ability and @prisma/client are peers
pnpm prisma generate            # required: the types are built from the client
pnpm casl-prisma                # run the module, with assertions
```

Assumes [CASL-Basics.md](CASL-Basics.md). Rules, priority, `cannot`, fields,
aliases and `ForbiddenError` all work exactly as they do there — **only the
condition language changes.**

---

## 1. The one substitution

Conditions stop being MongoDB queries and become Prisma's `WhereInput`:

```ts
// basics, createMongoAbility
can('read', 'articles', { views: { $gt: 300 } });

// here, createPrismaAbility
can('read', 'articles', { views: { gt: 300 } });
```

Three pieces, and nothing else is new:

| Export                   | Does                                                  |
| ------------------------ | ----------------------------------------------------- |
| `createPrismaAbility`    | the `Ability` whose conditions are `WhereInput`        |
| `accessibleBy`           | those rules, compiled into a `where` clause            |
| `createCaslExtension`    | the client extension that makes "deny all" deny (§5)  |

Also exported: `prismaQuery` (the raw conditions matcher) and
`ParsingQueryError` (§8).

`createPrismaAbility(rules?, options?)` is `createMongoAbility`'s counterpart.
It installs two matchers on the ability: the `WhereInput` interpreter as
`conditionsMatcher`, and `fieldPatternMatcher` as `fieldMatcher` — so the field
patterns from basics §7 keep working.

---

## 2. Import from `@casl/prisma/runtime` on Prisma 7

The main entrypoint declares its types against a `Prisma.TypeMap` it imports
from `@prisma/client`. That worked while `prisma-client-js` wrote the client
*into* `@prisma/client`. Prisma 7's `prisma-client` generator writes it wherever
`output` points, so `@prisma/client` no longer knows your schema and those
helpers resolve against an empty model list.

`@casl/prisma/runtime` is the schema-agnostic half: same functions, but the
types take the TypeMap as a parameter. The documented fix is one project-local
wrapper module, imported everywhere else:

```ts
// src/casl-prisma.ts
export {
  accessibleBy,
  createCaslExtension,
  createPrismaAbility,
  ParsingQueryError,
  prismaQuery,
} from '@casl/prisma/runtime';

import type { PrismaModel, PrismaQueryOf, WhereInputOf } from '@casl/prisma/runtime';
import type { Prisma } from '../generated/prisma/client.js';

export type PrismaQuery<T extends PrismaModel = PrismaModel> = PrismaQueryOf<Prisma.TypeMap, T>;
export type WhereInput<N extends Prisma.ModelName> = WhereInputOf<Prisma.TypeMap, N>;
```

Staying on `prisma-client-js` (Prisma 4.16–6)? Then plain `@casl/prisma` works
as written in the docs and this section does not apply.

---

## 3. Typing the ability

Prisma returns **plain objects** — no classes, so no `constructor.name` for the
default `detectSubjectType` to read. Every subject has to be *tagged*, and the
type side of that tag is `ForcedSubject<'name'>`. The names are the model names
from `schema.prisma` (in this project lowercase and plural):

```ts
import { Ability } from '@casl/ability';
import type { ForcedSubject, TaggedSubject } from '@casl/ability';
import type { articlesModel, authorsModel, commentsModel }
  from '../generated/prisma/models.ts';

type AppSubjects =
  | (authorsModel  & ForcedSubject<'authors'>)
  | (articlesModel & ForcedSubject<'articles'>)
  | (commentsModel & ForcedSubject<'comments'>);

type AppAction = 'create' | 'read' | 'update' | 'delete' | 'manage';

type AppAbility = Ability<[AppAction, AppSubjects], PrismaQuery, TaggedSubject>;
```

`TaggedSubject` as the third parameter is what lets `can('read', 'articles')`
pass a bare **string** even though the union lists only tagged objects. With the
default `DefaultSubject` you would have to spell every name into the union by
hand, as in basics §6.

`PrismaQuery` is higher-order: `{ gt: 300 }` under `views` is type-checked
against `articlesWhereInput['views']`, so a misspelled field or a non-existent
operator is a compile error rather than a 500.

### Defining rules

```ts
import { AbilityBuilder } from '@casl/ability';

function defineAbilityFor(user: { id: number; isModerator: boolean }): AppAbility {
  const { can, cannot, build } = new AbilityBuilder<AppAbility>(createPrismaAbility);

  can('read', 'articles', { published: true });       // anyone
  can('read', 'articles', { authorId: user.id });     // plus my own
  cannot('read', 'articles', { status: 'archived' }); // never the archive
  can('update', 'articles', { authorId: user.id });
  can('read', 'comments', { flagged: false });

  if (user.isModerator) can('manage', 'comments');

  return build();
}
```

### Checking one row

```ts
import { subject } from '@casl/ability';

const row = await prisma.articles.findUniqueOrThrow({ where: { id: 1 } });

ability.can('read', row);                      // false — the type is 'Object'
ability.can('read', subject('articles', row)); // true
```

`subject(type, row)` stamps a read-only, non-enumerable `__caslSubjectType__`.
The documented alternative is a literal column on every model read by a custom
`detectSubjectType`; there is no automatic way around tagging.

---

## 4. `accessibleBy`: rules as a `where` clause

```ts
const where = accessibleBy(ability).ofType('articles');

const articles = await prisma.articles.findMany({ where });
```

`accessibleBy(ability, action = 'read')` returns an `AccessibleRecords`;
`.ofType(modelName)` compiles the rules for that pair. It is `rulesToCondition`
(basics §10) with a Prisma-shaped converter — each `can` contributes its
conditions, each `cannot` that outranks it is AND-ed in as `{ NOT: ... }`, and
the branches are OR-ed:

```jsonc
{ "OR": [
  { "AND": [{ "authorId": 1 },     { "NOT": { "status": "archived" } }] },
  { "AND": [{ "published": true }, { "NOT": { "status": "archived" } }] }
]}
```

Same answer as filtering in memory, except the rows that fail the check never
leave Postgres.

### Combining with the query you actually wanted

AND them. Never merge by spreading — a business filter on the same field would
silently replace the permission on it.

```ts
await prisma.articles.findMany({
  where: { AND: [accessibleBy(ability).ofType('articles'), { views: { gt: 300 } }] },
});
```

Put `accessibleBy(...)` **first** in the array: the emptiness check of §5 then
short-circuits sooner.

---

## 5. Deny-all, and why `createCaslExtension()` is mandatory

When nothing is permitted, `ofType` cannot return `{}` — that would mean "no
restriction". It returns the empty disjunction, which is logically false:

```ts
accessibleBy(createPrismaAbility()).ofType('articles'); // → { OR: [] }
```

Prisma honours that at the top level of `where`. **Nested inside another
condition it drops it instead of evaluating it**
([prisma/prisma#17367](https://github.com/prisma/prisma/issues/17367)) — and
nesting is exactly what §4 does, so this is the ordinary case:

```ts
const where = { AND: [{ OR: [] }, { views: { gt: 0 } }] };

await rawPrisma.articles.findMany({ where });   // 10 rows — the whole table
await prisma.articles.findMany({ where });      // 0 rows
```

Ten of ten, for an ability with no rules at all. So extend the client once, at
construction, and never run a CASL clause through anything else:

```ts
const rawPrisma = new PrismaClient({ adapter: new PrismaPg({ connectionString }) });
const prisma = createCaslExtension()(rawPrisma);
```

`createCaslExtension()` returns `(client) => client`, so the extended client
keeps the exact type of the one it wraps. It hooks `$allOperations` on
`$allModels`, spots a nested empty `OR` and lifts it to the top level of `where`.

Single-record operations fail closed rather than returning `null`:
`findFirstOrThrow`, `findUniqueOrThrow`, `update` and `delete` reject with
`PrismaClientKnownRequestError`, code **P2025** ("No record was found") — which
is the 403/404 you wanted.

---

## 6. The operator set

Exactly 25 keys — Prisma's vocabulary, not the thirteen `$`-prefixed Mongo ones
from basics §5:

| Group      | Operators                                                  |
| ---------- | ---------------------------------------------------------- |
| comparison | `equals` (implied by a bare value), `not`, `in`, `notIn`, `lt`, `lte`, `gt`, `gte` |
| strings    | `contains`, `startsWith`, `endsWith`, `mode: 'insensitive' \| 'default'` |
| lists      | `has`, `hasSome`, `hasEvery`, `isEmpty`                    |
| relations  | `some`, `every`, `none`, `is`, `isNot`                     |
| logical    | `AND`, `OR`, `NOT`                                         |
| presence   | `isSet` — **MongoDB provider only**, rejected by Postgres  |

⚠️ **The interpreter is more permissive than your database.** Those 25 keys are
what `can()` accepts in memory. `accessibleBy` hands the result to Prisma, which
validates it against your *provider and schema* — so a rule can pass `can()` and
still throw when queried. On Postgres, verified against this schema:

| Condition                                     | `can()` | query |
| --------------------------------------------- | ------- | ----- |
| `{ articles: { some: { published: true } } }`  | ✔       | ✔ — a real relation |
| `{ categories: { isEmpty: false } }`           | ✔       | ✔ — a `String[]` column |
| `{ revisions: { some: { approved: true } } }`  | ✔       | ✘ — `Json[]` is not a relation |
| `{ address: { is: { … } } }`                   | ✔       | ✘ — `Json` is not a relation |
| `{ views: { isSet: true } }`                   | ✔       | ✘ — MongoDB only |

Test every rule through an actual query, not just a `can()` check.

Unlike basics §5, `AND` / `OR` / `NOT` **are** available inside a condition —
though separate `can` rules are still the clearer way to express an OR.

```ts
can('read', 'articles', { categories: { has: 'prisma' } });                    // String[]
can('read', 'articles', { title: { contains: 'casl', mode: 'insensitive' } }); // text
can('read', 'authors',  { articles: { some: { views: { gt: 1000 } } } });      // to-many
can('read', 'comments', { article: { is: { published: true } } });             // to-one
```

The same conditions run in memory, on a loaded object, unchanged — but a
relation condition checked in memory needs that relation `include`d. An absent
relation is **not** a match.

---

## 7. Porting a rule from the Mongo syntax

Mostly it is "drop the `$`". Every row below was run through both abilities
against the same object:

| Mongo (`createMongoAbility`) | Prisma (`createPrismaAbility`) |
| --- | --- |
| `{ views: 420 }` | `{ views: 420 }` — same, `equals` is implied |
| `{ views: { $gt: 300 } }` | `{ views: { gt: 300 } }` |
| `{ status: { $ne: 'x' } }` | `{ status: { not: 'x' } }` |
| `{ status: { $in: [...] } }` | `{ status: { in: [...] } }` |
| `{ status: { $nin: [...] } }` | `{ status: { notIn: [...] } }` |
| `{ categories: 'casl' }` | `{ categories: { has: 'casl' } }` |
| `{ categories: { $all: [...] } }` | `{ categories: { hasEvery: [...] } }` |
| `{ categories: { $in: [...] } }` | `{ categories: { hasSome: [...] } }` |
| `{ revisions: { $elemMatch: {...} } }` | `{ revisions: { some: {...} } }` ⚠️ |
| `{ 'address.country.isoCode': 'ES' }` | `{ address: { is: {...} } }` ⚠️ |

⚠️ The last two pass `can()` but **fail as queries** against this schema:
`revisions` and `address` are `Json` columns, not relations (§6). The honest
port is to model them as real columns or relations.

Four places where it is not just a rename:

**1. Equality on a list flips meaning.** `{ categories: 'casl' }` means
*contains* in Mongo. In Prisma it throws — you must write `has`. This is the one
most likely to bite when porting.

**2. Prisma has `AND` / `OR` / `NOT`; Mongo conditions do not** — and the Mongo
failure is silent, not an error:

```ts
mongo  { $or: [{ views: 1 }, { views: 420 }] }   // → false. No error.
prisma { OR:  [{ views: 1 }, { views: 420 }] }   // → true
```

Basics §5's "no `$or` — write another `can` rule" therefore does not apply here,
though separate `can` rules remain the clearer way to express an OR.

**3. No regex.** `$regex: /^What/i` becomes `startsWith: 'What'` plus
`mode: 'insensitive'`. Only `contains` / `startsWith` / `endsWith` exist, so
anything beyond a prefix, suffix or substring has no translation.

**4. Two Mongo operators have no real counterpart.** `$size: 2` is the clearest
gap — the nearest is `isEmpty`, which is boolean-only and cannot express
"exactly 2". `$exists` maps to `isSet`, which does not work on Postgres at all
(§6).

---

## 8. What the interpreter refuses

The interpreter throws `ParsingQueryError`, lazily: when a rule is first
interpreted, not when it is defined.

| Condition                                  | Result                                                        |
| ------------------------------------------ | ------------------------------------------------------------- |
| `{ categories: ['casl'] }`                 | throws — `"equals" does not supports comparison of arrays and objects` |
| `{ address: { country: { … } } }` (Json)   | throws — same reason: object equality                          |
| `{ categories: { hasSome: 'casl' } }`      | throws — `"hasSome" expects to receive an array`               |
| `{ article: { published: true } }`         | throws — a relation is an object too; it needs an operator     |

So:

- **List columns** (`String[]`, `Int[]`): use `has` / `hasSome` / `hasEvery`.
  Equality is unsupported, unlike Mongo conditions, where `{ categories: 'casl' }`
  meant "contains".
- **Relations**: always reach them through `some` / `every` / `none` / `is` /
  `isNot`. A bare nested object is just an object comparison, and fails the same
  way.
- **Json columns**: unreachable. Basics §5's dot path
  (`{ 'address.country.isoCode': 'ES' }`) is Mongo syntax with no `WhereInput`
  equivalent. If a rule must depend on the value, model it as a real column or a
  relation.

---

## 9. Fields, and what `accessibleBy` does not do

Field rules and `permittedFieldsOf` behave exactly as in basics §7 —
`createPrismaAbility` installs `fieldPatternMatcher` for you:

```ts
can('update', 'articles', ['title', 'body'], { authorId: user.id });

ability.can('update', subject('articles', row), 'title'); // true
ability.can('update', subject('articles', row), 'views'); // false
```

But `accessibleBy` only ever returns a **`where`**. Two consequences:

- Field rules narrow the `select` / `data` you build yourself. Nothing applies
  them for you.
- Rows pulled in by `include` are **not** filtered. Pass a `where` there too:

```ts
await prisma.authors.findMany({
  where:   accessibleBy(ability).ofType('authors'),
  include: { articles: { where: accessibleBy(ability).ofType('articles') } },
});
```

---

## 10. Guarding a write

`accessibleBy(ability, 'update')` is just a `where`, so it guards bulk writes
directly: the permission becomes part of the UPDATE's own WHERE, the returned
count says whether anything was permitted, and there is no read-then-write race
in between.

```ts
const updatable = accessibleBy(ability, 'update').ofType('articles');

const { count } = await prisma.articles.updateMany({
  where: { AND: [updatable, { id: articleId }] },
  data:  { title },
});
if (count === 0) throw new ForbiddenError('…');
```

For a single record, load it and check the instance:

```ts
const row = await prisma.articles.findUniqueOrThrow({ where: { id } });
ForbiddenError.from(ability).throwUnlessCan('update', subject('articles', row));
```

A `where` decides which rows you touch; `can()` on the instance is what
authorises the change. Keep doing both.

---

## 11. Gotchas

- **Extend the client.** Without `createCaslExtension()`, a nested deny-all
  clause returns the whole table (§5). This is the one that bites.
- Prisma rows are plain objects: untagged, they are type `'Object'` and match
  nothing. Wrap with `subject()`.
- Conditions are `WhereInput`, so no `$gt`, no `$in`, no `$elemMatch`, no dot
  paths — and no Json or array equality (§8). Porting table in §7.
- A relation condition needs `some`/`every`/`none`/`is`/`isNot`, and needs the
  relation `include`d to match in memory.
- `accessibleBy` returns a `where` only — never a `select`, and never a filter
  for `include`.
- On Prisma 7's `prisma-client` generator, import from `@casl/prisma/runtime`;
  the default entrypoint resolves against an empty model list (§2).
- `prisma generate` before `tsc`. Without a generated client there are no types
  to build on.
- Everything from basics still applies: priority (general first, `cannot` last),
  type checks ignoring conditions, `manage` and `all`.

---

## 12. Where each topic lives

| Section in `11-prisma.ts` | Topic                                              |
| ------------------------- | -------------------------------------------------- |
| §1                        | why `@casl/prisma/runtime` on Prisma 7             |
| §2                        | typing `AppAbility`, `ForcedSubject`, `TaggedSubject` |
| §3                        | the client plus `createCaslExtension()`            |
| §4                        | rules in Prisma's condition language               |
| §5                        | `subject()` on a Prisma row                        |
| §6                        | `accessibleBy().ofType()` and the clause it builds |
| §7                        | deny-all, the nested `OR: []` leak, P2025          |
| §8                        | combining permissions with business filters        |
| §9                        | all 25 operators, arrays and relations             |
| §10                       | `ParsingQueryError`: arrays, Json, bad arguments   |
| §11                       | field rules, and what `accessibleBy` omits         |
| §12                       | guarding a write                                   |

Official docs: <https://casl.js.org/v7/en/package/casl-prisma>
