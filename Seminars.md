# Notes / slides etc. from group meetings #

## 2014-18-9, Thurday 2-4pm ##

### Bruno ###

Create mailing lists (private + public about compiler)

Create webpages for group and compiler

### Tomas ###

branch management

branch manager: Tomas

default branch: compiles and correct, releases

develop branch: compiles (and may not be correct), most up to date, default for contributors

feature branches: everyone's individual development

pull requests from feature to develop

### George ###

enable rebase feature

George will send/document instructions how to do it on a local repo

### Tomas ###

Additional help with language semantics: Chapters 1-5, http://www.inf.ed.ac.uk/teaching/courses/lsi/sempl.pdf

[Overview of backend](https://bitbucket.org/brunosoliveira/systemfcompiler/wiki/Backend%20overview), how the formalization corresponds to the Haskell code and some simple examples

### Bruno ###

seminars every week (Thursday, 2-4pm): presented in a conference style (less technical than our previous two seminars)

next: George?

issue management: Tomas

room booking / speaker / abstract management: Jeremy

mailing list management: Weixin

webpages: Emma and George

TravisCI? (to be discussed next time)

## 2014-25-9, Thursday 2-4pm ##

### George's talk ###

> Prototype-based programming is one of the two major styles of
> object-oriented programming, the other being class-based programming
> which is featured in languages such as Java and C#. It has gained
> increasing popularity recently with the prominence of JavaScript in
> web applications. Prototype-based programming supports highly dynamic
> behaviors at run time that are not possible with traditional
> class-based programming. However, despite its flexibility,
> prototype-based programming is often criticized over concerns of
> correctness and safety. Furthermore, almost all prototype-based
> systems rely on the fact that the language is dynamically typed and
> interpreted.
>
> We propose a novel system that combines prototype-based programming
> with static typing. Therefore, it enjoys both the flexibility of
> prototype-based programming and the safety of statically typed
> languages. The new system is built on top of a superset of System
> F. We will see how various features in object-oriented programming,
> such as inheritance, subtyping, delegation, and dynamic dispatch, can
> be encoded in the core language.
>
> In this talk, we will also see this new system can address the
> following two problems: (1) inspecting into a complex or deeply nested
> data structure, which motivates the lens library in Haskell; (2) the
> "loss of information" problem, which motivates row polymorphism in
> OCaml.

See [delegation](https://bitbucket.org/brunosoliveira/systemfcompiler/downloads/delegation.zip ) for the related files.

## 2014-9-10, Thursday 2-4pm ##

### Haoyuan's Talk ###

> A nice solution to the "Expression Problem" can meet the requirements
> in programming languages, including the extensibility in both adding
> new data types and new operations without modifying the existing code,
> holding type safety and so on. A novel solution, based on object
> algebras, was proposed in Bruno's paper (ECOOP 2012) showing its
> advantages as well as the implementation in various programming
> languages. Although existing languages are not sufficient to deal with
> object algebras specifically, it could be easily implemented in
> functional languages like Haskell with its type classes. Whereas in
> Java, a lot of interfaces and inheritance are required.
>
> Our research recently focuses on the implementation of object algebras
> in Java in a specific way. It allows to generate the "ugly" code for
> interfaces automatically by annotations in Java reflection. Currently
> we have queries and transformations based on the traversal by monoids
> and the visitor pattern. We will see how it works to deal with the
> algebras as well as the combinations, and how it saves a lot of work
> from the users.


## 2014-16-10, Thursday 2-4pm ##

### Tomas's talk ###

> Tomas is going to a conference soon, so the order was a bit
> shuffled. This seminar will have three parts: 1) General information
> about the conference, the most famous speakers, top 5 papers (we may
> discuss some of them at later seminars), and other highlights. 2)
> Practice Talk 1: A two-minute overview stating the most critical
> issues of the research (the “elevator talk”) + your feedback, 3)
> Practice Talk 2: A separate (strictly-timed) 40-minute description of
> the proposer’s research. This will be broken down into at most 25
> minutes of presentation and 15 minutes of questions + your feedback.
>
> This is the abstract for the practice talks: Traditional programming
> language namespaces evolved from filesystem structures. We describe
> different scenarios where this rigid code organization becomes a
> limiting factor. After that, we propose a more flexible code
> organization using tags. We then illustrate it on Python, including
> how we can convert existing code structures to the new tag-based
> one. Finally, we discuss our plans how to extend this work to
> statically typed languages in the future.

See [SPLASH_2014](https://bitbucket.org/brunosoliveira/systemfcompiler/downloads/SPLASH_2014.zip) for the related files.

## 2014-23-10, Thursday 2-4pm ##

### Jeremy's talk ###

> Jeremy is always fascinated with λ calculus, but never had a chance to
> wrap his head around it. In this talk, he wants to build a fully
> fledged programming language based on the pure untyped λ calculus from
> scratch, by which he means:
>
> 1. It should have numbers, booleans.
> 2. It should support basic arithmetic operations, including addition,
>     subtraction and multiplication.
> 3. It should have if-then-else construct (it actually comes for free
>     from church encoding booleans)
> 4. It should have some non-trivial data structures like pairs, lists.
> 5. It should support recursion!
>
> Jeremy will use one of his favorite language Racket (the other being
> Haskell of course) for implementation.
>
> In the second half, Jeremy also wants to mention how λ calculus
> relates to Turing Machine, or put it in another way, how they are
> equivalent in power by showing a proof of the halting problem using
> function application.
>
> (This talk are solely based on Jeremy's notes of studying TAPL and
> other interesting blogs)

See [slides](https://bitbucket.org/brunosoliveira/systemfcompiler/downloads/lambda_calculus.html).
