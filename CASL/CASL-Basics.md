# CASL Basics

A top-to-bottom summary of the `@casl/ability` v7 basics. Every snippet here is
taken from a runnable module in [src/basics/](src/basics/), so if something
looks surprising, run that module and watch it happen.

```sh
pnpm install
pnpm basics                              # run every module, with assertions
pnpm tsx src/basics/06-conditions-in-depth.ts   # run one
```

---

## 1. What CASL is

An authorization library: it answers *"may this user do this to this thing?"*.
It is isomorphic — the same rules run on the server, in the browser, and (turned
into a query) in the database. It has no notion of roles; roles are just a reason
your code declares one set of rules instead of another.

```sh
pnpm add @casl/ability
```

---

## 2. The shape of a rule

```js
can(action, subject, fields, conditions)
//   │       │        │       └── a MongoDB-style query the record must match
//   │       │        └── which fields of the subject the rule covers
//   │       └── what is acted upon: 'Article', a class, or 'all'
//   └── what is being done: 'read', 'update', 'manage', or anything you invent
```

Only `action` is required. Two names are reserved:

| Keyword  | Meaning          |
| -------- | ---------------- |
| `manage` | any action       |
| `all`    | any subject type |

Everything is denied unless a rule allows it.

### The shape of the ability that holds them

A rule is a value; the ability is the typed container. In v7 it takes **three**
type parameters:

```ts
class Ability<
  A extends Abilities = AbilityTuple,         // [Action, Subject]
  Conditions = unknown,                        // MongoQuery | PrismaQuery
  R extends SubjectResolver = DefaultSubject   // how a subject's type is found
>
```

| Slot         | Holds                                  | Notes                                               |
| ------------ | -------------------------------------- | --------------------------------------------------- |
| `A`          | `[Action, Subject]`                    | action first; a bare `string` gives action-only abilities |
| `Conditions` | the condition language                 | `unknown` on the matcher-free base class             |
| `R`          | the subject resolver                   | `DefaultSubject`, `ClassSubject`, `TaggedSubject`, `FactorySubject` |

So an application type reads:

```ts
type AppAbility = MongoAbility<[Action, 'Article' | Article | 'all'], MongoQuery>;
```

Three things this makes clearer:

- The **subject slot carries both** the type name and the instance type. Names
  alone type conditions as `MongoQuery<never>`, which rejects every value.
- `Conditions` is the slot an integration swaps. `createMongoAbility` narrows it
  to `MongoQuery`; `@casl/prisma` puts `PrismaQuery` there instead, which is why
  rules written for Prisma use `{ title: { startsWith: 'x' } }` rather than
  `$regex` — the operator list below stops applying.
- `fields` is **not** a generic. It is always `string[]`, so it lives on the
  rule (`{ action, subject, fields?, conditions?, inverted?, reason? }`) and
  needs no type parameter.

---

## 3. Three ways to define rules

| Way                       | Import                              | Use it for                                     |
| ------------------------- | ----------------------------------- | ---------------------------------------------- |
| `defineAbility(cb)`       | `@casl/ability`                     | tests, examples, prototypes                    |
| `new AbilityBuilder(...)` | `@casl/ability`                     | applications — **the default choice**          |
| plain JSON rules          | `createMongoAbility(rules)`         | permissions from a database, an admin UI, a API |

**defineAbility** — shortest, always returns a `MongoAbility`:

```ts
import { defineAbility } from '@casl/ability';

const ability = defineAbility((can, cannot) => {
  can('manage', 'all');
  cannot('delete', 'User');
});
```

**AbilityBuilder** — you pick the factory and when to build:

```ts
import { AbilityBuilder, createMongoAbility } from '@casl/ability';

function defineAbilityFor(user) {
  const { can, cannot, build } = new AbilityBuilder(createMongoAbility);

  can('read', 'Article', { published: true });
  if (user.isLoggedIn) {
    can('update', 'Article', ['title', 'body'], { authorId: user.id });
  }
  if (user.isModerator) {
    can('update', 'Article', ['published']);
    cannot('delete', 'Article').because('Moderators unpublish instead');
  }

  return build();
}
```

**JSON** — what an ability actually stores, so it survives `JSON.stringify`:

```ts
import { createMongoAbility } from '@casl/ability';

const ability = createMongoAbility([
  { action: 'read', subject: 'Article', conditions: { published: true } },
  { action: ['update', 'delete'], subject: 'Article', conditions: { authorId: 1 } },
  { action: 'read', subject: 'Article', inverted: true, conditions: { isPrivate: true },
    reason: 'Private articles are hidden' },
]);
```

A raw rule is `{ action, subject?, fields?, conditions?, inverted?, reason? }`.
`inverted: true` is what `cannot` sets; `reason` is what `.because()` sets.
`ability.rules` always returns this form, whichever DSL produced it, and
`packRules`/`unpackRules` from `@casl/ability/extra` shrink it for the wire.

---

## 4. Asking questions

```ts
ability.can('update', article);           // an instance → conditions are checked
ability.can('update', 'Article');         // a type      → conditions are ignored
ability.can('update', article, 'title');  // one field
ability.cannot('update', article);        // just the negation
```

The distinction matters:

- **Type check** = "could I update *some* article?" → use it to show or hide a button.
- **Instance check** = "may I update *this* one?" → use it to authorise the write.

Never let a type check stand in for the instance check before a write.

---

## 5. Conditions

Conditions are MongoDB queries, compiled by [ucast](https://github.com/stalniy/ucast)
into a plain predicate. The supported field operators:

| Operator                   | Notes                                           |
| -------------------------- | ----------------------------------------------- |
| `$eq`, `$ne`               | `$eq` is implied by a bare value                |
| `$lt`, `$lte`, `$gt`, `$gte` | numbers, strings, `Date`s                     |
| `$in`, `$nin`              | on an array field, tests intersection           |
| `$all`, `$size`            | arrays only                                     |
| `$regex`                   | strings only                                    |
| `$exists`                  | presence of the key                             |
| `$elemMatch`               | one array element matching **all** the criteria  |

There is deliberately **no `$and` / `$or` / `$not` / `$nor`**:

```ts
can('read', 'Article', { published: true, authorId: 1 }); // keys are ANDed

can('read', 'Article', { published: true });              // separate rules
can('read', 'Article', { authorId: 1 });                  // ...are ORed

cannot('read', 'Article', { isPrivate: true });           // negation
```

Other things to know:

- Several operators on one field must all match: `{ views: { $gte: 150, $lte: 200 } }`.
- Equality against an array field means "contains": `{ categories: 'casl' }`.
- Nested keys use dot notation: `{ 'address.country.isoCode': 'UA' }`.

### Priority: the last matching rule wins

CASL evaluates rules bottom-up, so a later rule outranks an earlier one. Declare
general rules first and restrictions last:

```ts
// ✘ leaks: the `can` outranks the `cannot`
cannot('read', 'all', { isPrivate: true });
can('read', 'all', { authorId: user.id });
ability.can('read', { authorId: user.id, isPrivate: true }); // true!

// ✔ correct order
can('read', 'all', { authorId: user.id });
cannot('read', 'all', { isPrivate: true });
```

Rule of thumb: **grant permissions, don't take them away.** Reach for `cannot`
mainly to attach a reason to a denial.

---

## 6. Subject type detection

Rules are indexed by subject *type*, so CASL first works out what you passed:

| You pass                       | Type is                                          |
| ------------------------------ | ------------------------------------------------ |
| a string, class or function    | itself — detection is skipped                    |
| a class instance               | inherited `constructor.modelName`, else `constructor.name` |
| a plain object                 | `'Object'` — which usually has no rules          |
| `subject('Article', data)`     | `'Article'`                                      |

```ts
import { subject } from '@casl/ability';

ability.can('update', requestBody);                      // false: type is 'Object'
ability.can('update', subject('Article', requestBody));  // checks the Article rules
```

An object's **own** `constructor` property is ignored on purpose, so a JSON body
cannot nominate which rules apply to it. The type must come from your code.

Two refinements worth adopting:

```ts
class Article {
  static get modelName() { return 'Article'; }  // survives minification
}

createMongoAbility(rules, {
  detectSubjectType: (object) => object.__typename,  // e.g. a GraphQL payload
});
```

A custom `detectSubjectType` replaces the built-in safeguards, so whatever it
returns must come from a source you trust.

---

## 7. Restricting fields

```ts
can('update', 'Article', ['title', 'body'], { authorId: user.id });
can('update', 'Article', ['published']);        // moderators only

ability.can('update', article, 'title');        // true for the author
ability.can('update', article, 'published');    // false for the author
ability.can('update', article);                 // true — "any field at all?"
```

A rule with no field list covers every field. Patterns are allowed:

| Pattern         | Matches                                   |
| --------------- | ----------------------------------------- |
| `address.*`     | `address.city`, not `address.city.name`   |
| `address.**`    | any depth below `address`                 |
| `street*`       | `street`, `street1`, `street2`            |
| `**.name`       | `name` at any depth                       |

To turn rules into a field list, give `permittedFieldsOf` a way to enumerate the
model (CASL has no schema of its own):

```ts
import { permittedFieldsOf } from '@casl/ability/extra';

const fields = permittedFieldsOf(ability, 'update', article, {
  fieldsFrom: (rule) => rule.fields || ARTICLE_FIELDS,
});
// → ['title', 'body']   then pick() the request body down to these
```

---

## 8. Action aliases

```ts
import { createAliasResolver, defineAbility } from '@casl/ability';

const resolveAction = createAliasResolver({
  modify: ['update', 'delete'],
  access: ['read', 'modify'],   // aliases may nest
});

const ability = defineAbility((can) => can('modify', 'Article'), { resolveAction });

ability.can('update', 'Article');  // true
ability.can('modify', 'Article');  // ...but false if the rule granted update/delete
```

Aliases are expanded once, when the ability is built or updated, so they cost
nothing per check. They resolve in one direction only. You may not alias
`manage` or alias an action to itself — both throw outside production.

---

## 9. Explaining a denial

```ts
import { ForbiddenError } from '@casl/ability';

cannot('read', 'all', { isPrivate: true }).because('Private information');

ForbiddenError.from(ability).throwUnlessCan('read', record);
// error.message / .action / .subjectType / .field
```

`ForbiddenError.setDefaultMessage(...)` changes the fallback wording.

---

## 10. Turning rules into a database query

Because conditions *are* queries, the rules that answer one check can also
fetch exactly the rows a user may see:

```ts
import { rulesToCondition } from '@casl/ability/extra';

const query = rulesToCondition(
  ability.rulesFor('read', 'Article'),
  (rule) => (rule.inverted ? { $nor: [rule.conditions] } : rule.conditions ?? {}),
  {
    and: (c) => (c.length === 1 ? c[0] : { $and: c }),
    or: (c) => (c.length === 1 ? c[0] : { $or: c }),
    empty: () => ({}),
  },
);
// { $or: [ { $and: [ { authorId: 1 }, { $nor: [{ status: 'archived' }] } ] }, … ] }
```

`null` means nothing is readable; `{}` means no restriction. In a real project
use an integration instead: `@casl/mongoose` (`accessibleBy`), `@casl/prisma`,
`@casl/sequelize`. Related helpers: `rulesToAST` (the portable ucast AST) and
`rulesToFields` (equality conditions as default values for a new record).

### With Prisma (`@casl/prisma`)

Runnable version: `src/casl-prisma/11-prisma.ts`, against the seeded database.

**`createPrismaAbility` is a factory with the same shape as `createMongoAbility`**
— `(rules?, options?)` — so it plugs into `AbilityBuilder`, or takes plain JSON
rules directly:

```ts
import { AbilityBuilder } from '@casl/ability';
import { createPrismaAbility } from '@casl/prisma';

const { can, cannot, build } = new AbilityBuilder<AppAbility>(createPrismaAbility);
can('read', 'articles', { published: true });
cannot('read', 'articles', { status: 'archived' });

// or, from stored rules:
createPrismaAbility<AppAbility>([
  { action: 'read', subject: 'articles', conditions: { published: true } },
]);
```

It installs two matchers: a `conditionsMatcher` that interprets Prisma `where`
syntax, and the `fieldMatcher` that makes `fields: ['address.*']` work. A rule is
still the same plain `{ action, subject, conditions, inverted }` object; only
what `conditions` *means* changes. So:

- Conditions use Prisma's vocabulary (`startsWith`, `contains`, `gte`, `some`…),
  not the Mongo operator list in §5.
- Subject names are the **model delegate names** (`'articles'`, `'comments'` in
  this schema), not `'Article'`.
- Prisma returns plain objects, so a per-row check needs
  `subject('articles', row)` (§6).

**`accessibleBy` turns the rules into a `where`:**

```ts
import { accessibleBy } from '@casl/prisma';

prisma.articles.findMany({ where: accessibleBy(ability).ofType('articles') });
prisma.articles.findMany({ where: accessibleBy(ability, 'update').ofType('articles') });
```

`accessibleBy(ability, action = 'read')` compiles the `can` rules into an `OR`
and the `cannot` rules into negated `AND`s. Nothing special happens at query
time: the result is an ordinary `where`, and Postgres does the filtering. Three
limits follow from that:

- It filters only the model you query. Rows pulled in by `include` are **not**
  filtered unless you pass a `where` there too.
- It knows nothing about fields; field rules narrow a `select` or `data` you
  build yourself.
- `ofType('articles')` is a string, and nothing ties it to the delegate you call.
  Rules for `'comments'` fed to `prisma.articles` are not rejected, and when the
  two models share a column name (`authorId`) the wrong policy applies silently.

**Combine with your own filters by `AND`ing, never by spreading** — a spread
lets a business filter on the same key replace a permission on it:

```ts
where: { AND: [accessibleBy(ability).ofType('articles'), { views: { gt: 300 } }] }
```

**Deny-all, and why `createCaslExtension()` is not optional.** When no rule
permits anything, the clause is `{ OR: [] }` (never `{}`, which would mean "no
restriction"). An empty `OR` is logically false, and Prisma handles it correctly
when it is the whole `where`. It **drops** it when it is nested inside another
condition (prisma/prisma#17367), which turns "match nothing" into "no
restriction":

| `where`                                           | plain client       | extended client |
| ------------------------------------------------- | ------------------ | --------------- |
| `accessibleBy(…)` alone, deny-all                 | 0 rows             | 0 rows          |
| `{ AND: [accessibleBy(…), { views: { gt: 0 } }] }` | **every row leaks** | 0 rows          |

The second row is the normal case, because combining is how you use it. So the
`AND` is where the leak happens, not what protects you. Extend the client once:

```ts
import { createCaslExtension } from '@casl/prisma';

const prisma = createCaslExtension()(new PrismaClient({ adapter }));
```

The extension finds a nested empty `OR` and lifts it to the top level of
`where`. The returned client keeps its exact type. Single-record operations
(`findFirstOrThrow`, `findUniqueOrThrow`, `update`, `delete`) fail closed with
`P2025` ("No record was found") on a deny-all clause.

---

## 11. Gotchas

- A type check ignores conditions. Re-check the instance before writing.
- Rule order decides outcomes: general first, `cannot` last.
- Plain objects are type `'Object'`; wrap them with `subject()`.
- `cannot('delete', 'all')` placed before a `can` does nothing useful.
- Aliases are one-way, and `manage` cannot be aliased.
- No `$or` in conditions — write another `can` rule.
- In v7, `Ability` is the matcher-free base class (v6 called it `PureAbility`);
  `createMongoAbility` is the one that understands MongoDB conditions.
- Typing an ability needs both the type names and the instance types in the
  subject union: `'Article' | 'Comment' | Article | Comment | 'all'` — see
  [the shape of the ability](#the-shape-of-the-ability-that-holds-them).
- The third type parameter is the subject *resolver*, not a target. Class-based
  subjects type-check only with `ClassSubject`.
- Prisma: always build the client with `createCaslExtension()`. A deny-all
  `OR: []` nested in an `AND` leaks the whole table on a plain client
  ([details](#with-prisma-caslprisma)).
- Prisma: rules written for `createPrismaAbility` use Prisma `where` syntax and
  delegate names (`'articles'`); `$regex`-style Mongo rules do not carry over.

---

## 12. Where each topic lives

| Module                                      | Topic                                   |
| ------------------------------------------- | --------------------------------------- |
| `01-intro.ts`                               | rule anatomy, checks, priority, events  |
| `02-rules-define-ability.ts`                | `defineAbility`                         |
| `03-rules-ability-builder.ts`               | `AbilityBuilder`, typing `AppAbility`   |
| `04-rules-json.ts`                          | raw rules, JSON transport, `packRules`  |
| `05-conditions-on-class-attributes.ts`      | conditions on models, `subject()`       |
| `06-conditions-in-depth.ts`                 | every supported operator                |
| `07-query-filtering.ts`                     | rules → MongoDB query                   |
| `08-restricting-fields.ts`                  | field rules, patterns, `permittedFieldsOf` |
| `09-subject-type-detection.ts`              | `modelName`, `detectSubjectType`, classes |
| `10-action-aliases.ts`                      | `createAliasResolver`                   |
| `../casl-prisma/11-prisma.ts`               | `createPrismaAbility`, `accessibleBy`, `createCaslExtension` |

Official docs: <https://casl.js.org/v7/en/guide/intro>
