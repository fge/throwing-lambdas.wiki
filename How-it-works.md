
### New interfaces...

_Credits where they are due: thanks to [Vincentyfication](https://github.com/Vincentyification) for
the design idea_

For each functional interface `Foo` usable in `Stream`s, this package defines an interface
`ThrowingFoo`. For instance, here is the interface `ThrowingFunction`:

```java
public interface ThrowingFunction<T, R>
    extends Function<T, R>
{
    R doApply(T t)
        throws Throwable;

    @Override
    default R apply(T t)
    {
        try {
            return doApply(t);
        } catch (Error | RuntimeException e) {
            throw e;
        } catch (Throwable tooBad) {
            throw new ThrownByLambdaException(tooBad);
        }
    }
}
```

As you can see, all `RuntimeException`s and `Error`s are left _untouched_. Any other `Throwable` is
wrapped into an unchecked `ThrownByLambdaException`, and the cause is set as this `Throwable`.

### The wrapper

The wrapper method is defined in a utility class and simply wraps a `ThrowingFoo` into a `Foo`.  For
`Function`, this is defined in class `Functions`:

```java
public static <T, R> Function<T, R> rethrow(final ThrowingFunction<T, R> f)
{
    return f;
}
```
