# File vs. Module

A module is an programming language construct (just like `let`, `let rec`, etc.), while files are where modules physically reside. The two things are not necessarily related. If we decide that a file naturally forms a module, 

1. we lose the flexibility of putting multiple small modules in one file;
2. our software probably very likely won't work anymore if our files are concatenated into a large one. (For example, JavaScript is usually served concatenated on the web to reduce the number of HTTP requests a client makes to the server. This is considered a good practice.)

You load a file with the `require` directive, which basically "include" the required file into the current file, plus some extra checks: it won't include the file that has already been included and prevents circular dependency. As side note, `require` is relative to the location of the file, instead of your current working directory, which usually is not the same as the former.

# What is a module?

A module is collection of bindings. Bindings in a module are mutually recursive. For example, `f2` is bound in `e1`; and of course, `f1` is bound in `en`.

```ruby
module M
  f1 = e1
  f2 = e2
  ...
  fn = en
end
```

# Namespacing

Say you have a program:

```ruby
module M
  f1 = e1
  f2 = e2
end
```

After the module is defined, the namespace of `M` is not automatically opened for you. Instead you have to explicitly say `open M` to "open" its namespace.


# Implementation

## Parsing

An algorithm:

Step 1. Parse the current file and look for the `require` directives. If there isn't any, quit.

Step 2. For each of the required files, replace the `require` directive in the current file with the actual content of the target file. During the process, construct a dependency graph. Report circular dependency and halt, if there is a loop in the graph. Ignore a file if it has already been included. Goto step 1.

## Remove module definitions

```ruby
module M
  f1 = e1
  f2 = e2
  ...
  fn = en
end
```

is desugared into:

```ocaml
let M =
  let rec
    f1 = e1
    f2 = e2
    ...
    fn = en
  in
  { f1 = f1, f2 = f2, ..., fn = fn }
in
...
```

`{ ... }` is the F2J (structural) record syntax. For each `f_i = f_i` in the record, the first is the field name, and the second the definition, which refers to the `f_i` in the `let rec` expression above.

## Comments from Bruno on the proposal.

The problem of translating modules using let is that the translation is not modular. That is, you need to fill in the ... after the in. If you want to do whole-program compilation, then you could ``concatenate'' the files/modules with the main program to have the complete let. Unfortunately this is not good enough for our purposes. For example, in the interpreter, we want to be able to load modules independently. We need to investigate modular alternatives to elaborating modules. 

I think a move towards modular modules would be to refactor the current let-rec construct into more primitive constructs, with the goal of having a construct that allows for separate compilation. My idea would be to support recursive products in the core language. We can leave products unchanged, and add a fixpoint construct for products:

e ::= fix (this : (t1 -> t2, ..., tn -> tm)) . (e1, ..., en) | ...

What would this get us? Well, lets look at the example again:

```ruby
module M
  f1 = e1
  f2 = e2
  ...
  fn = en
end
```

is desugared into:

```ocaml
fix (this : {f1 : T1 -> T2, ..., fn : Tn -> Tm}) . {f1 = e1, ..., fn = en}
```

Here we assume that there is also a fixpoint construct in System FI that is able to account for record types. Note that, unlike the version with let, we can compile this code independently.

### How to recover let-rec

If we have fixpoints of products as a primitive, then we should be able to recover letrec as follows:

```ocaml
  let rec
    f1 : T1 -> T2 = e1
    ...
    fn : Tn -> Tm = en
  in e
...
``` 

is desugared into:

```ocaml
  fix (this : (T1 -> T2, ..., Tn -> Tm)). (let f1 = this._1 in ... in let fn = this._n in e1, ..., let f1 = this._1 in ... in let fn = this._n in en)
``` 

or (if we can relax the syntax a little bit):


```ocaml
  fix (this : (T1 -> T2, ..., Tn -> Tm)). let f1 = this._1 in ... in let fn = this._n in (e1, ..., en)
``` 

In other words: fixpoints of products should be able to give us both modular modules and let-rec. 

## Renaming: Part I

Convert unqualified name into qualified names so as to deal with `open` directives. For example,

```ruby
module M
  f1 = e1
end
open M

# At this point, M.f1 and f1 should be considered as the same thing.
```

## Renaming: Part II

Convert qualified names into unqualified ones as PHOAS has so such notion.