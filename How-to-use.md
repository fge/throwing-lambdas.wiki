## General structure

### The wrappers
For each major functional interface "category", there is a matching utility class containing wrapping methods:

* `Functions` for functions, either 1-ary (`Function`, `IntFunction`, `IntToDoubleFunction`...) or 2-ary (`BiFunction`);
* `Operators` for operators, either 1-ary (`UnaryOperator`, `IntUnaryOperator`...) or 2-ary (`BinaryOperator`, `IntBinaryOperator`...);
* `Consumers` for consumers, either 1-ary (`Consumer`, `IntConsumer`...) or 2-ary (`BiConsumer`, `ObjIntConsumer`...);
* `Comparators` for the single `Comparator`;
* `Predicates` for predicates (`Predicate`, `IntPredicate`...);
* `Suppliers` for suppliers (`Supplier`, `IntSupplier`...).

### The interfaces

For each functional interface `Foo`, a `ThrowingFoo` interface is defined (which extends `Foo`). For instance, `ThrowingFunction` extends `Function`.

## Using

### As variables

Use the matching wrapper class to wrap your throwing lambda (method reference, local variable, etc etc). As `ThrowingFoo` extends `Foo`, you can use either as a return type:

```java
final ThrowingFunction<Type1, Type2> f = Functions.wrap(this::someMethod);
// or:
final Function<Type1, Type2> f = Functions.wrap(this::someMethod);
```

The default behavior of a `Throwing` interface is to catch all _checked_ exceptions (unchecked exceptions and `Error`s are thrown as is) and wrap them into a `ThrownByLambdaException`.

You can customize in two ways; the first way is to change the exception thrown (which must extend `RuntimeException`):

```java
// Note that `.orThrow()` returns a `Foo` and not a `ThrowingFoo`
final Function<Type1, Type2> f = Functions.wrap(something).orThrow(MyException.class);
```

The second way is to change the behavior when an exception is thrown; methods to alter the behavior change according to the type of interface you implement. For instance:

```java
// Note that all these methods return a `Foo` and not a `ThrowingFoo`
// Function
final Function<Type1, Type2> f = Functions.wrap(something).orReturn(someType2);
// Consumer
final IntConsumer c = Consumers.wrap(something).orDoNothing();
// UnaryOperator
final LongBinaryOperator o = Operators.wrap(something).orReturnLeft(); // or Right(), or default value
// etc
```

Of course, you are not limited to method references, you can use lambdas that you write yourself as well:

```java
final ThrowingPredicate<Foo> predicate = Predicates.wrap(someFoo -> {
    /* code returning a boolean here which may throw */
}).orReturn(true);
```

### In `Stream`s, or other similar scenarios

You can use the wrapper methods directly in `Stream`s without passing through variables:

```java
someStream.map(Functions.wrap(some::methodref).orThrow(MyException.class))
    .filter(Predicates.wrap(somePredicate).orReturn(false))
// etc
```

If you already have a `ThrowingFoo` defined as a variable you can use that as well:

```java
final ThrowingUnaryOperator<Path> realPath 
    = Operators.wrap(Path::toRealPath);

Files.list(someDir).map(realPath.orReturnSelf()).forEach(System.out::println);
```

### Other usages

You are of course not limited to streams; you can do things such as these for instance:

```java
final Function<Type1, Type2> f = Functions.wrap(some::methodref).orReturn(something);

// later on...
final Type2 result = f.apply(someValue);
```
