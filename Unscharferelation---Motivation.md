## Unscharferelation

Unscharferlation is an `Optional` package for TS that can deal with Promise.

### What is `Optional`?

Many languages have `null`(`nil`) to describe that has no reference. Besides, JavaScript has `undefined` as well. These
2 types mean that they do not have values.

### `null, undefined` do not have wrapper classes

Primitive types in JavaScript are they.

* `undefined`
* `null`
* `boolean`
* `number`
* `string`
* `symbol`
* `bigint`

`boolean, number, string, symbol, bigint` have wrappers.

As usual, everyone might not consider that the primitive types only focus on the values themselves, and do not have
methods. But then, why can we get the length of the text by doing `str.length`? It is because JavaScript implicitly
converts them to their wrappers. this conversion is called `autoboxing`, but I would not talk about it anymore because
this feature does not have any relationship to the next section.

### The code may abort when `null, undefined` given

Because of `null, undefined` do not have wrappers. That means, they do not have properties nor methods. It makes an
abort to make accesses to their properties or methods.  
(JavaScript will throw `TypeError`)

```typescript
null.length;
// TypeError: Cannot read property 'length' of null

undefined.length;
// TypeError: Cannot read property 'length' of undefined

null();
// TypeError: null is not a function

undefined();
// TypeError: undefined is not a function
```

## Otherwise, in Java

In Java, we can not only put its instance but also `null` when the type is not primitive types but reference types. This feature remains vast of catastrophes when one makes applications, one has to always pay attention to whether `null`
given or not, and also has to consider where `null` would not be given.  
(Nowadays, some annotations guarantee those values are not `nullable`)

In Java, engineers that are not good at error handing can easily return `null`. This is quite problematic but actually
allowed, and this `null` function enables such an arrogant way.


### In TypeScript

TypeScript can be null safety (this is configurable by changing the settings in `tsconfig.json`, but I strongly
recommend turning it on). `null, undefined` cannot be put even if the variable is not allowed `null, undefined`.

```typescript
const girl: Mankind = null;
// Type 'null' is not assignable to type 'Mankind'

const boy: Mankind = undefined;
// Type 'undefined' is not assignable to type 'Mankind'
```

If you want to be tolerant, you can use `Union types`.

```typescript
const girl: Mankind | null = null;
const boy: Mankind | undefined = undefined;
```

You can do below as well, of course.

```typescript
const girl: null = null;
const boy: undefined = undefined;
const baby: void = undefined;
```

`Union types` are really useful but `Union types` will delegate the type check for the caller.

### `Optional`

`Optional` enables to avoid this problem. `Optional` describes that may have, or may not have.

In general, `Optional` is an abstract class, and it has 2 concrete classes, one is `Some` that describes that has a
value, another is `None` that describes that has no values. `Optional` can force users to consider whether the instance
has a value or no.

### `Optional` in TypeScript

To build `Optional`, you can easily achieve by using `Union types`, and `Discriminated unions`.

```typescript
type Some<T> = Readonly<{
  present: true;
  value: T;
}>;

type None = Readonly<{
  present: false;
}>;

type Optional<T> = Some<T> | None;
```

We can immediately find that is `Some<T>, None` only if we check `optional.present`.

```typescript
const optional: Optional<User> = findUserByID(1999);

if (optional.present) {
  // This optional is Some<User>
}
else {
  // This optional is None
}
```

## Helpers

### Heisenberg<P>

This is an interface, this retains the result and also describes the status for `Unshcarferelation`.

4 classes implement `Heisenberg` and each of them means

* `Present<P>`
  * This means fulfilled, and retains the very instance as expected
* `Absent<P>`
  * This means **recoverable** rejected, and retains no values
* `Lost<P>`
  * This means rejected, and retains `unknown` value
    * This is equivalent to `rejected Promise` but this is not **recoverable**
* `Uncertain<P>`
  * This means pending, the result is not ready

`Present, Absent, Lost` are called SETTLED, that means, when it would be once, would never change to others.

### Epoque<M>

This is an interface that is alternative for `resolve, reject` in `new Promise()`. This
can `accept(), decline(), and throw()`.

When accepted one, the result would be `Present`, declined once, the result would be `Absent`, thrown once, the result
would be `Lost`.`