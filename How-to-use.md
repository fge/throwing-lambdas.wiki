### General structure

For each major functional interface "category", there is a matching utility class containing `rethrow` methods covering all interfaces of this category:

* `Functions` for functions, either 1-ary (`Function`, `IntFunction`, `IntToDoubleFunction`...) or 2-ary (`BiFunction`);
* `Operators` for operators, either 1-ary (`UnaryOperator`, `IntUnaryOperator`...) or 2-ary (`BinaryOperator`, `IntBinaryOperator`...);
* `Consumers` for consumers, either 1-ary (`Consumer`, `IntConsumer`...) or 2-ary (`BiConsumer`, `ObjIntConsumer`...);
* `Comparators` for the single `Comparator`;
* `Predicates` for predicates (`Predicate`, `IntPredicate`...);
* `Suppliers` for suppliers (`Supplier`, `IntSupplier`...).

### Using...

You can either use it directly into a `Stream` like, for instance:

```java
someStream.map(Functions.rethrow(some::methodref)).filter(Predicates.rethrow(somePredicate))
// etc
```

or affect the result to a variable:

```java
final Function<Foo, Bar> f = Functions.rethrow(some::methodref);
```

### The effect

When a `Throwable` is thrown by your lambda, its treatment depends on what kind of `Throwable` this is:

* if it is an `Error` or a `RuntimeException`, it is thrown as is, with no modification;
* otherwise, it is wrapped into a `ThrownByLambdaException`; you can get the original exception by catching this exception (it is unchecked, therefore you have to catch it explicitly) and querying its `.getCause()`.
