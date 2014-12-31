### Implement the rest of functional interfaces defined by the JDK

`ToIntBiFunction`, for instance; there are also a few others.

### Reimplement so that `ThrowingFoo` does not `extends Foo` anymore

This project really abuses default methods in a way they were not meant to be.

### Factorize test code

A lot of it is common to all interfaces, try and find a way to factorize it all.

### `ThrowingStream`?

Use case: `.map()` with a throwing lambda; discard all values for which the `ThrowingFunction` fails.

### Move logic out of the interfaces?

There are a lot of default methods on the interfaces; maybe too many of them.

Try and move some logic out of them into classes? But then you wouldn't be able to chain from the interfaces themselves anymore; right now you can.
