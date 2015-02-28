# A List of Quick and Dirty Fixes #

This is a list of all the quick and dirty fixes we are doing at the
moment, that need to be done properly later.

## Front-end ##

### JVM type  ###

Before, We assumed all the JVM types are boxed types. Now we want to
distinguish between primitive types and boxed types when doing Java
interpolations.

If the type of some return value of some Java method is `char`, Our
type server will faithfully return `char`, instead of wrapping it into
`Character`. This is only done for `char` now.

One implication is that, because our type-checker assumes that all
literals are Java boxed type, and all Java methods accepts boxed
types, we need to modify the type-checker accordingly to cover those
cases where we feed values of primitive Java types.


### Inlining ###

~~Currently, there is a ugly hack to integrate the number of inlinings
we want to do. In the future, when we improve the inliner, there is no
need to explicitly specify the number any more.~~

Yanlin has done some work on calling `inliner` intelligently. Need to review the code and merge.


## Back-end ##


### Unboxing Other Types ###


~~Currently, for benchmark purposes, we haven't done proper unboxing for
characters and booleans.~~

Tomas is investigating/working on a new approach of unboxing currently.

### New Apply ###

~~Add new Apply translation that based on a boolean flag in the `Closure` Class. This approach adds some penalty on performance, we may need to come up with new way to do that.~~ (done)

### Field-Overriding in Apply-opt ###

The approach we employ now is:

1. Generate arguments first, then the caller (resolve `f 2 (f 2 3)`)
2. `f a b`: if `f` is a variable, and this is a partial application, call `clone` on `f` once.