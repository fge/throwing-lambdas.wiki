## The basics

### Short recall: a lambda can be...

Several things:

* a hand written lambda: `(list, of, arguments) -> { /* code of the lambda here }`;
* a method reference (and there are a lot of possibilities; see [here](http://stackoverflow.com/a/22663410/1093528));
* an instance of a class implementing the expected functional interface;
* etc etc.

### The interfaces

When you declare a `ThrowingFoo` version of an interface `Foo` as in:

```java
final ThrowingFunction<Input, Output> function = someLambdaHere;
```

this variable is directly usable as a `Foo`, since all `ThrowingFoo` interfaces extend their `Foo` counterparts.

The default behavior, which you can alter, is that if a _checked_ exception is thrown, it is wrapped into a [`ThrownByLambdaException`](http://fge.github.io/throwing-lambdas/com/github/fge/lambdas/ThrownByLambdaException.html).

You can, if you wish to, capture that exception and see the cause of the failure (using `.getCause()`).

 **All unchecked exceptions (ie, `RuntimeException`s) and `Error`s are thrown as is.**


### The wrappers

For each major functional interface "category", there is a matching utility class containing wrapping methods:

* [`Functions`](http://fge.github.io/throwing-lambdas/com/github/fge/lambdas/functions/Functions.html) for functions, either 1-ary (`Function`, `IntFunction`, `IntToDoubleFunction`...) or 2-ary (`BiFunction`);
* [`Operators`](http://fge.github.io/throwing-lambdas/com/github/fge/lambdas/functions/operators/Operators.html) for operators, either 1-ary (`UnaryOperator`, `IntUnaryOperator`...) or 2-ary (`BinaryOperator`, `IntBinaryOperator`...);
* [`Consumers`](http://fge.github.io/throwing-lambdas/com/github/fge/lambdas/consumers/Consumers.html) for consumers, either 1-ary (`Consumer`, `IntConsumer`...) or 2-ary (`BiConsumer`, `ObjIntConsumer`...);
* [`Comparators`](http://fge.github.io/throwing-lambdas/com/github/fge/lambdas/comparators/Comparators.html) for the single `Comparator`;
* [`Predicates`](http://fge.github.io/throwing-lambdas/com/github/fge/lambdas/predicates/Predicates.html) for predicates (`Predicate`, `IntPredicate`...);
* [`Suppliers`](http://fge.github.io/throwing-lambdas/com/github/fge/lambdas/suppliers/Suppliers.html) for suppliers (`Supplier`, `IntSupplier`...).

Those utility classes contain three wrappers for each supported interface; all three do the same thing, they simply have different names for a more natural reading depending on what you do. Those wrappers are:

* `wrap()`,
* `tryWith()`,
* `rethrow()`.

In fact, they do nothing but return their arguments, but this makes the interfaces more directly usable in streams:

```java
// You can also use Functions here; but Path's .toRealPath() is "both" and UnaryOperator<T>
// extends Function<T, T>
Files.list(somedir).map(Operators.wrap(Path::toRealPath));
```

## Customizing the behavior

### Customization common to all interfaces

You can customize the behavior of an interface in three ways, all of them provided by [`ThrowingFunctionalInterface`](http://fge.github.io/throwing-lambdas/com/github/fge/lambdas/ThrowingFunctionalInterface.html), which all interfaces implement:

* throw a different exception than the default: [`.orThrow()`](http://fge.github.io/throwing-lambdas/com/github/fge/lambdas/ThrowingFunctionalInterface.html#orThrow-java.lang.Class-) (alias: [`.as()`](http://fge.github.io/throwing-lambdas/com/github/fge/lambdas/ThrowingFunctionalInterface.html#as-java.lang.Class-));
* try with a different, throwable lambda: [`.orTryWith()`](http://fge.github.io/throwing-lambdas/com/github/fge/lambdas/ThrowingFunctionalInterface.html#orTryWith-T-);
* fallback to a non throwable lambda of the same version: [`.fallbackTo()`](http://fge.github.io/throwing-lambdas/com/github/fge/lambdas/ThrowingFunctionalInterface.html#fallbackTo-N-).

Apart from `.orTryWith()`, all these methods will "transform" a `ThrowingFoo` into a `Foo`. Using static imports for the wrappers above, this allows you to write, for instance:

```java
rethrow(my::method).as(MyException.class);
wrap(my -> { lambda(); here(); }).fallbackTo(nonThrowing -> { lambda(); here(); });
tryWith(first::lambda).orTrywith(other::lambda).fallbackTo(last::resort);
tryWith(first::lambda).orTryWith(other::lambda).orThrow(MyException.class);
```

### Specific customizations

Depending on the type of throwing interface you have, you also have specific customizations available:

* all interfaces and their primitive versions _except_ for `Consumer`s: `.orReturn(someValue)`;
* `Consumer`s: `.orDoNothing()`;
* `UnaryOperator`s: `.orReturnSelf()`;
* `BinaryOperator`s: `.orReturnLeft()`, `.orReturnRight()`.
 
Taking the example of `Path::toRealPath` again, here is how you would tell, in a stream, to return the argument itself if the method fails with an exception:

```java
// It is important to use Operators and not Functions here!
Files.list(someDir).map(Operators.tryWith(Path::toRealPath).orReturnSelf())
```
