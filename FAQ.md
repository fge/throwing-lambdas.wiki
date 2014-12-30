### Why are the interfaces defined to throw `Throwable`? Why not just `Exception`?

Because some great candidates for lambdas throw that. One example is all the invocation methods of
[`MethodHandle`](http://docs.oracle.com/javase/8/docs/api/java/lang/invoke/MethodHandle.html)s.

### Why are you letting `RuntimeException`s slip through unchanged? Why not catch them?

It's a design choice which at a first glance seems right; after all, unchecked exceptions are meant to signal a severe problem (either programming error or unrecoverable situation).

This _may_ change in the future; it is a fact that unfortunately a number of APIs throw unchecked exceptions where a checked exception would have been (in yours truly's opinion, that is) more appropriate.

### Will I be able to use it with my own methods/interfaces which throw exceptions?

If the _signature_ of your method or interface is compatible with one of the `Throwing*` interfaces defined by this package, then yes. By signature, you should understand:

* the return type (if any; this can be `void`);
* the number of arguments, and their type.

As mentioned in the README, those are all interfaces used in `Stream`s. Which means you have a large choice already.

### Why don't these interfaces implement `Serializable`?

"Serialization is, unquestionably, the worst language feature ever added to any language that made
it out of the nursery [...] And it's the gift that keeps on giving".

This is not me saying it, it's [Brian Goetz](https://www.youtube.com/watch?v=C_QbkGU_lqY#t=45m35s).

Long story short: a serializable `@FunctionalInterface` ruins linkage performance and most
optimizations which make up the strength of lambdas. As a proof, _none_ of the new interfaces which appeared in Java 8 are `Serializable`. None of them.

Therefore, any request to make them `Serializable` will be rejected with a flat out "NO", and the
link to the video above will be added to any and all such requests. And you should really watch the whole video anyway, not only Mr Goetz' rant ;)
