# Object-oriented TypeScript

This folder covers object contracts, classes, inheritance, and access control. See [interfaces.ts](./interfaces.ts) and [accessModifiers.ts](./accessModifiers.ts).

## Interfaces describe a contract

An interface describes the properties and methods a value must provide. It does not create an object or supply method implementations, and it is erased when TypeScript compiles to JavaScript.

```ts
interface PersonDetails {
    firstName: string;
    surname: string;
    age: number;
    billable?: boolean;
}

const person: PersonDetails = {
    firstName: "John",
    surname: "Doe",
    age: 30,
};
```

The optional `billable` property can be omitted. With strict null checking, reading it gives `boolean | undefined`.

## Classes implement interfaces

`implements` checks whether a class's instances satisfy an interface. The class must supply the required members itself or inherit them from a base class.

```ts
interface Named {
    name: string;
    greet(): string;
}

class Person implements Named {
    constructor(public name: string) {}

    greet(): string {
        return `Hello, ${this.name}`;
    }
}

const person = new Person("Alice");
person.greet(); // "Hello, Alice"
```

`public name: string` in a constructor is a parameter property: it declares an instance field and assigns the argument to it. An ordinary constructor parameter without a modifier does not automatically become a field.

The source uses `Person` as both an interface and class name. TypeScript allows this through declaration merging, but separate names make the contract and implementation easier to distinguish while learning.

## Extending interfaces versus extending classes

An interface extending another interface combines their requirements. A class extending another class inherits actual behavior and fields.

```ts
interface Animal {
    name: string;
    age: number;
    species: string;
}

interface Dog extends Animal {
    breed: string;
}

class BaseAnimal implements Animal {
    constructor(
        public name: string,
        public age: number,
        public species: string,
    ) {}
}

class PetDog extends BaseAnimal implements Dog {
    constructor(name: string, age: number, public breed: string) {
        super(name, age, "dog");
    }
}

const dog = new PetDog("Luna", 3, "Labrador");
dog.name; // "Luna", inherited from BaseAnimal.
```

All fields required by `Dog` must be available, but they do not need to be declared directly in `PetDog`: inherited public fields count. `super(...)` calls the base constructor and must run before using `this` in a derived constructor.

## Access modifiers

| Modifier | Within the declaring class | Within subclasses | From outside |
| --- | --- | --- | --- |
| `public` (default) | Yes | Yes | Yes |
| `protected` | Yes | Yes | No |
| `private` | Yes | No | No |

```ts
class Person {
    constructor(
        public firstName: string,
        public lastName: string,
        private age: number,
        protected gender: string,
    ) {}

    getFullName(): string {
        return `${this.firstName} ${this.lastName}`;
    }

    getAge(): number {
        return this.age;
    }
}

class Human extends Person {
    getGender(): string {
        return this.gender;
    }
}

const me = new Human("John", "Doe", 30, "male");
me.getFullName(); // "John Doe"
me.getAge();      // 30
me.getGender();   // "male"
// me.age;       // Type error: private.
// me.gender;    // Type error: protected.
```

TypeScript's `private` and `protected` enforce access during type checking. JavaScript `#privateField` syntax provides runtime privacy when that is required.

## Objects that reference each other

In the source, an account points to its owner and the owner points back to the account. The temporary `null as any` bypasses checking. One explicit model for the initialization phase allows an account to have no owner yet:

```ts
interface Account {
    accountNumber: string;
    balance: number;
    owner: AccountOwner | null;
}

interface AccountOwner {
    name: string;
    account: Account;
}

const account: Account = {
    accountNumber: "123456789",
    balance: 1000,
    owner: null,
};
const owner: AccountOwner = { name: "John", account };
account.owner = owner;

console.log(account.owner?.name); // "John"
```

This model permits an absent owner, so code reading an arbitrary account must handle that case. Choose it only if that state is valid for your application. Once linked, these objects form a cycle, so directly serializing them with `JSON.stringify` will fail.

## Generic interfaces and classes

Type parameters let the same contract and implementation support different value types:

```ts
interface Box<T, U> {
    value: T;
    extra: U;
}

class MyBox<T, U> implements Box<T, U> {
    constructor(public value: T, public extra: U) {}
}

const box = new MyBox<number, string>(42, "extra value");
box.value.toFixed(2); // "42.00"
box.extra.toUpperCase(); // "EXTRA VALUE"
```

See the [generics summary](../generics/summary.md) for inference, constraints, and generic functions.

## Class internals

The [internals example](./internals.ts) uses private backing fields to control access to a rectangle's dimensions. Getters expose the dimensions and calculate `area`; setters validate updates before storing them. A static method belongs to the class itself, so call it as `rectangle.message()`, not through an instance or `rectangle.prototype`.
