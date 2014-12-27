## Chaining with other `Throwing*` instances

Several interfaces have utility methods to chain themselves; for instance, `Function` has `.compose()` etc.

While these methods _are_ usable with all `Throwing*` interfaces, some of them may be overriden; or even some of them added.

## ... Or non throwing instances, for that matter

For instance, `Functions.wrap(Path::toRealPath).or(Path::toAbsolutePath)`.

## Others...

You are welcome to submit ideas by [opening an issue](https://github.com/fge/throwing-lambdas/issues)!