## Introduction

These are more things which this package may do in the future; the names are not decided yet, however.

## Rethrow your own exceptions

For instance:

```java
someStream.map(rethrow(myThrowingLambda).as(SomeException.class))
```

The constraint would be that `SomeException`:

* has to extend `RuntimeException`;
* must have a constructor taking a `Throwable` as an argument.

## Default value if the lambda throws

For instance:

```java
someStream.map(tryAnd(myThrowingLambda).orReturn(someDefaultValue))
```

## Or a unification of both of the above?

For instance:

```java
// default return
someStream.map(tryAnd(myThrowingLambda).orReturn(someDefaultValue));
// meh, too bad for you
someStream.map(tryAnd(myThrowingLambda).orThrow(SomeException.class));
```

Of course, the constraint on `SomeException` would be the same as the above.
