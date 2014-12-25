### In your example, `Path::toRealPath` throws an `IOException`, not a `Throwable`; why does this work, then?

Because when you override a method (whether by implementing an interface or overriding a method from a class you extend), if this method is declared to throw any `Throwable`, you can decide that your override will throw any `Throwable` which is that of the method itself _or any subclass_.

There is a prime example in the JDK: [`AutoCloseable`](http://docs.oracle.com/javase/8/docs/api/java/lang/AutoCloseable.html) and [`Closeable`](http://docs.oracle.com/javase/8/docs/api/java/io/Closeable.html). `AutoCloseable` is defined to throw a "bare" `Exception`; `Closeable` extends `AutoCloseable` and decides that it throws an `IOException` instead, and `IOException` is a subclass of `Exception`.

### Why `Throwable`? Why not just `Exception`?

Because some great candidates for lambdas throw that. One example is all the invocation methods of
[`MethodHandle`](http://docs.oracle.com/javase/8/docs/api/java/lang/invoke/MethodHandle.html)s.

### I have written my own `@FunctionalInterface`, can I make it work with this library?

Maybe!

A quick reminder: all that matters when it comes to lambdas is that the signature of either your lambda or the method reference matches the one expected by the functional interface as an argument.

For instance, let's take [`PreparedStatement`'s `.execute()`](http://docs.oracle.com/javase/8/docs/api/java/sql/PreparedStatement.html#execute--); its signature is:

```java
boolean execute()
    throws SQLException;
```

Now, forget about the name; the signature tells us that:

* the return value is a `boolean`;
* its argument is the `PreparedStatement` itself (see [here](http://stackoverflow.com/questions/27632564/lambda-matches-signature-of-a-functionalinterface-yet-does-not-how-do-you-ex) as to why this is the case);
* it throws an `SQLException`.

Except for the throws part, then, it matches a `Predicate<PreparedStatement>`... But with the throws clause, it happens to match a `ThrowingPredicate<PreparedStatement>`!

Therefore you _can_ use it in a `Stream<PreparedStatement>`:

```java
final Stream<PreparedStatement> stream = ...;
stream.findFirst(Predicates.rethrow(PreparedStatement::execute)).get();
```

### I miss [this or that interface] which is implemented in the JDK; won't you implement it?

The primary objective of this package was to implement all [functional interfaces](http://docs.oracle.com/javase/8/docs/api/java/lang/FunctionalInterface.html) used in streams; either regular streams, but also their specialized primitive versions (`IntStream`, `LongStream` and `DoubleStream`).

This objective is now achieved; that said, nothing prevents other interfaces from being implemented but this is not the priority! And it also happens that a large part of these interfaces are also used elsewhere in the JDK, but that's a bonus, really.

You are nevertheless welcome to open issues or, even better, generate pull requests for this or that interface. An example of an interface which is not implemented is [`ToIntBiFunction`](http://docs.oracle.com/javase/8/docs/api/java/util/function/ToIntBiFunction.html). That is a pretty specialized one since it is only used in `ConcurrentHashMap` (yes, not even in `ConcurrentMap`...).

### Why don't these interfaces implement `Serializable`?

"Serialization is, unquestionably, the worst language feature ever added to any language that made
it out of the nursery [...] And it's the gift that keeps on giving".

This is not me saying it, it's [Brian Goetz](https://www.youtube.com/watch?v=C_QbkGU_lqY#t=45m35s).
You know the name, right?

Long story short: a serializable `@FunctionalInterface` ruins linkage performance and most
optimizations which make up the strength of lambdas are they are implemented by the JVM. You _did_
notice that none of the new interfaces implemented it, right? Well, that's the reason why.

Therefore, any request to make them `Serializable` will be rejected with a flat out "NO", and the
link to the video above will be added to any and all such requests.

Don't even ask. That won't happen.
