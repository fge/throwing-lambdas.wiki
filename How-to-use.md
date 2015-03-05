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

For each functional interface covered by this package, there is an equivalent method in the `Throwing` class which will return an instance of a `Chainer`. For instance:

* `Throwing.function(...)`;
* `Throwing.intConsumer(...)`;
* `Throwing.longBinaryOperator(...)`;
* etc etc.

## Customizing the behavior

### Customization common to all interfaces

You can customize the behavior of an interface in three ways:

* throw a different exception than the default: `.orThrow()`;
* try with a different, throwable lambda: `.orTryWith()`;
* fallback to a non throwable lambda of the same version: `.fallbackTo()`.

Note: `.orTryWith()` is chainable, which means you can try with other throwing lambdas etc etc.

Examples:

```java
Throwing.biFunction(my::method).orThrow(MyException.class);
Throwing.consumer(my -> { lambda(); here(); }).fallbackTo(nonThrowing -> { lambda(); here(); });
Throwing.intSupplier(first::lambda).orTrywith(other::lambda).fallbackTo(last::resort);
Throwing.doubleBinaryOperator(first::lambda).orTryWith(other::lambda).orThrow(MyException.class);
```

### Specific customizations

Depending on the type of throwing interface you have, you also have specific customizations available:

* all interfaces and their primitive versions _except_ for `Consumer`s: `.orReturn(someValue)`;
* `Consumer`s: `.orDoNothing()`;
* `UnaryOperator`s: `.orReturnSelf()`;
* `BinaryOperator`s: `.orReturnLeft()`, `.orReturnRight()`.
 
Taking the example of `Path::toRealPath`, here is how you would tell, in a stream, to return the argument itself if the method fails with an exception:

```java
// Due to a limit in type inference, you have to declare this:
final FunctionChainer<Path, Path> chainer = Throwing.unaryOperator(Path::toRealPath);
// It is important to use Operators and not Functions here!
Files.list(someDir).map(chainer.orReturnSelf())
```
