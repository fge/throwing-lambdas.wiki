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
