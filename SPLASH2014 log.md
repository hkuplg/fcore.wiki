# SPLASH Log #
[http://2014.splashcon.org](http://2014.splashcon.org)
[http://eventifier.com/event/splshcn14](http://eventifier.com/event/splshcn14)

## Day 0 ##
arrived safely in the US; the time difference is a bit tiring and confusing (I departed HK in the morning and arrived in the US in the morning on the same day), so hopefully will recover from it. Apart from that, everything has gone smoothly.

## Day 1 ##
this has been a pretty exciting day filled with the Doctoral Symposium - most talks were about software engineering issues and by students in later years (closer to their thesis defense), so more well defined and structured than mine in a way. It was still a great experience and heard a lot of good feedback. I had a chance to speak with people from Oracle and the University of Linz - great guys, I'm very excited about their future work and they are happy to help us if any of us decides to work with their new JVM research infrastructure.

Here is a bit of the summary of the talks (including mine):

### (2 minute) Lighting talks ###
went quite well - some talks were a bit fuzzy, others were very good overview of the research topic in such a short time

### Doug Lea's introduction talk ###
Quite fun talk about how one can approach Thesis in the software engineering ways: analytic (quality / all we know and do not know about X / type theoretic), programmatic (productivity - basis for the future / all negative results / post-doc), exploratory (innovation, never been done before / flaws are everywhere, sometimes the path to results is interesting, sometimes not)

take away: every thesis should tell a story; mistakes are good; things not shown in the paper; artifacts are important

### An Approach to Safely Evolve Program Families in C ###
Work about diagnosing problems arising from pre-processor macros in C language - used for variability across platforms; they had a linear time sampling technique (activate all, deactivate all, active / deactivate one flag at a time) + stubs for external dependencies + CppCheck... they found 121 distinct bugs in 40 different language families (examples: declaring variables inside macros, no memory freeing, ...) + based on the found bugs help to improve the code quality based on the detected erroneous patterns (detecting bad smells) + user study asking developers

Q: how many generated configurations are valid?

hard to tell - only some projects specified which macro configurations are valid ones

Q: how to create stubs?

modified Eclipse CDT technique

Q (or rather a comment): not to make strong claims about bug detection, since it's sampled;
correlate pre-processor bugs with absolute bug rates + extensions beyond C (other macros or web service configurations, ...)

### Diagnosing Degenerate Forms in Software ###
Work about providing some new metrics for discovering "where something may get wrong" in software; well motivated talk (a lot of projects got rewritten from scratch because of snowball effect of some "degenerate forms") - different interesting metrics (I got one interesting metric for discovering / predicting modules which may be useful in my evaluation)

Q: No actual metrics in the talk.

he went through one example metric (attribution) - it was a bit involved (I can understand why he didn't include it in the short talk)

Q: Some metrics may involve a complicated analysis / have a hidden NP Complete problem inside them

do it on a limited scope - try to provide at least some useful info to developers, not necessarily all

Q: Getting data from dynamic analysis?

Static analysis is a good start, may be potentially combined

Q: Deriving how bad code came about? Compiler flags for detecting errors? (and other things...)

Something after PhD (not in the scope)

### High-Performance Language Interoperability in Multi-Language Runtimes ###
Probably the best talk in my opinion - well motivated, all related work, concrete research questions linked with evaluation.

The talk was about language interoperability in Truffle - the new interpreter framework for implementing languages on top of JVM. Goals: 1) be able to use foreign language objects, 2) preserve semantics, 3) have good performance.

for 1) they get mapped to TruffleObjects which have 4 types of messages: read, write, execute, and unbox.

2) Host language semantics is enforced (by selecting proper messages)

3) Done by Truffle - speculative rewriting. No barrier between languages - no need for marshaling data, unboxing/boxing; cross-language inlining is possible etc.

evaluation: replacing parts of benchmark code with code in different languages (to evaluate performance penalty introduced by language checks) + case studies (implanting TypedArrays for JS and C-Extensions in Ruby

Q: how to ensure host language invariants? (e.g. immutability)

Restrict messages

Q: multi-threading and other things - what to do cross-language?

Restrict what one can do with passed objects

Q: Microsoft's CLR failed in a way, how is this better?

(Truffle's) AST is extensible, whereas CLR was fixed.

Q: How to implement stack on Truffle?

frame abstraction for storing and accessing values - used in all language implementations, except Truffle/C which has some specialties for pointer arithmetic etc.

Q: How can existing foreign function interfaces be implemented?

Using messages

Q: TypedArrays (had a much better performance in Truffle) - is it unsafe?

Comparison was unfair in a way, that they removed safe checks and relied on code not behaving badly.

Q: How does GC work in manually managed languages?

wrapped around in objects - some of the manually managed things are ignored by GC when escaped to it.

Q: What do you think of how Racket does it?

not sure about Racket's approach - so no answer.

### My talk ###
I gave the revised talk from our seminar. The reaction was surprisingly good. Here are some questions I got:

Q: I often work when large systems where I want to use multiple versions of the same library in different, but cannot - under your framework it's possible, right?

Yes

Q: This opens a lot of things (... then he talk about multiple inheritance and other stuff...) Aren't you scared when trying to formalize this? Also, what would an "identifier" mean?

1) No, I would try to formalize basic things first which wouldn't include things like multiple inheritance. 2) That is an interesting question whether identifiers still should exist; and if so, whether they are tags themselves.

Q: I was just wondering how the statically typed language would look like. Do you have any thoughts about that?

I talked about the idea George suggested at the seminar that it could look like a little bit like CSS Selectors: post-fixing types with tags (so that one can disambiguate input and return types in signatures). Again, this opens up a question whether types are tags :)

Q (or more like a comment / discussion): How would this work in large systems? Then there was a discussion that in large systems, people can't mentally hold the hierarchy in their heads anyway, so all of us end up organizing pieces of large systems by searching keywords -- so, starting with a language with a native/better support for such organization seems like a viable idea.

Q: Programmers would be lazy to document their code properly, so if the compiler would complain that they should add more tags, they would just add nonsense tags like "#1" and so on - what to do in such a situation?

This is rather a question of a "naming convention" or a social norm. This can still happen even in hierarchical namespaces - if I name my package "java.lang..." and the compiler would complain, I can rename it to "java.lang.1" or something like that. So, in such cases, it is then up to "code reviewers" to spot if someone submitted a code like that and reject it in pull requests, because it violates naming conventions of a particular project or organization.

Q: Is it possible that when someone changes something that it'd change how my code behaves? How would searching work -- currently, I may get some idea from the hierarchy whether it was what I was searching for?

1) In the dynamically typed version, it's possible. In the statically typed version, there should be more guarantees -- such as it would change only if it compiles, passes all unit tests and was confirmed in case it changes some interactions when it fixes some bugs. 2) Search by keywords which would already return some results and look at the retrieved full comment / code for found pieces. The search results can be stored in individual buffers as your temporary workspaces - so that everyone can organize the code according to his or her personal preferences or needs.

### Structured Editing for HCI Metacomputing Universal Syntax and Deconstructible User Interfaces ###
Quite ambitious talk about having a universal binary format and data editor for applications. This addresses the Unix legacy of textual files. The idea is to keep everything parsed (in an AST tree, with non-textual IO, not intrinsically human readable - but have renderers that can display it), self-described binary with encoded metadata (quantities instead of lexical delimiters). He talks about different node types, concepts (e.g. "transclusion") and one example application with a sort of "reflection UI" (as in Java reflections)

Q / comment: This goes to very basics of computing, did you read any of the history? - not much, but some

Q: how are interfaces presented? where do you stop?

UI are interfaces are same, unless you "open the hood". Efficiency: transclusion is important.

Q: plan for adaption?

data flow programming; coupled and decoupled at the same time; abstracting logistics of data

Q: how about education?

there is complexity, but curiosity-based exploration (main goal of his work is to have a more "linear" increase of utility when learning the tools rather than the current "sudden" jump of utility)

Q/comment discussion about NXT Mindstorms how the GUI programming failed there

### Structured Source Retrieval for Improving Software Search during Program Comprehension Tasks ###
Using Information Retrieval techniques for software searching - to help read source and conceptualize. Produced a new model using weights obtained from code summaries; addition to current IR models: structured queries:

```
[signature]([.\method_name])(area)
```

Q: How do existing IDEs help?

did a user study for feature requests - search tools didn't work

Q: Can this be used for reducing duplicate code?

Yes

Q: Only two use cases?

many use cases - mainly feature location and impact analysis

Complementary with other models

Q: How would this help to link bug reports to code? Bug reports used in/as evaluation?

Not in isolation - combined with other techniques. Yes.

Q: Would Precision / Recall be used?

They are not relevant here. Only used when comparing with other methods if these methods report them.

### Poster session ###
There was a small poster session today (the main one is on Wednesday). It was still interesting.
I spoke with many people - to select something, I quite liked this work: http://web.cecs.pdx.edu/~apt/onward14.pdf
It's a bit like JetBrains MPS, but allows a more advanced type system specification and it'd give back a verification, an interpreter and Coq specs

Vlad with LDL: http://infoscience.epfl.ch/record/200963/files/ldl-oopsla14_1.pdf

And finally, with Tillmann Rendel and others about their two works at SPLASH...

## Day 2 ##
### DLS Stefan's keynote ###
why do we know so little about PL? what would have happened if we had known more?

PL research: express better (anecdotes) and run faster (formal models, benchmarking,...)

express better: problematic; non-verified claims ("object orientation is close to the natural perception of the real world", "types are useful when reading programs", ...) we may or may not agree with - refer to human behaviour, essential, but not tested and do not refer to other work that gives evidence for validity of statements.

not a singular phenomena (from statistics: only 1.1% papers had evidence in WWC categories I or II)

based on personal impressions

some PL tools never ever showed the expected influence on developers (=> some statements are wrong, some tools are useless or harmful)

techniques exist, why this happens? education: mathematical, simulation, but emperical approaches are not really taught (or even said that we do not need them).

human methods are not taught => they are not applied, no data available about PL usage in general, no knowledge about PL usage and usability

a few people apply human-centered methods and a few books exist

Example: Experiment series on type systems (whether static type systems help when using an undocumented API, "dynamic type syatems are great... almost", "do type casts matter?", "are dynamic TS as quick for fixing type errors as static TS?", are statically typed APIs faster to use?, is the previous finding only a matter of syntax?, does documentation compensate the positive effect of static types?, do generics really help?, do current IDEs compensate the previous measured positive effect of static types?, can code completion in dynamically typed languages compnsate the benefit of statically types PLs?) -- all of his work is 80% of all existing controlled trials on type systems (but still very few experiments, and we know very little)

believe empirical researchers: the more experiments, the more knowledge; the better decision; the better software

if we knew more? (1) if we knew all things, would this have changed Lisp, Smalltalk, Basic? Not, but maybe StrongTalk would have appeared earlier
(2) PL adoption? (Meyerovich OOPSLA'13: development speed and simplicity are not as important as open source projects or other factors)
If we knew X requires 10x more development time, would we adopt it? Yes, dev speed is not that important.
If we knew X requires 10x less development time, would we stop using other languages? No, dev speed is not that important.
What's wrong with us? we don't have any explicit teachings - these numbers wouldn't mean much to us

what's needed? teaching empirical methods, cultural shift in the PL community, develop common lines of reasoning, standard of knowledge

Q / comment: 1) a lot of interesting work is not done in this community. 2) most researchers don't believe in it - what would need to be changed?

True, but it'd take too long to answer this question.

Q: Do you have any faith in other methods, such as observations?

Do I believe in non-quantatitve studies? Yes, I believe in the ability, but we're very far from applying it.

Q: How can I collect data about DSL? (he did DSL in Haskell that compiles to stencils)

There is example about R on Friday's tutorial.

Q: A lot of variables in the studies: how to characterize subjects, languages, ... What is needed is not "X is better than Y", but a better characterization of the input space - how do you feel about that?

That is a desire everyone has in experiments.

Q: A lot of the studies are not formal, just heurestics - has anyone attempted to provide better models?

Everyone who did these experiments wants to do these until he does his first two experiments. And we are aware of it.

Q: How do you envision the cultural shift?

Not completely sure. Important to remind people when you find non-verified arguments about a human behaviour in a paper. As a next step, teach people how to run these experiments and how to understand their results.

### Scriptable OS with Lua ###
NetBSD dev's talk

flexible, easy, prototyping things in OS kernel; two ways: extending (kernel as a library) or embedding (kernel as a framework)

example with CPUfreq

didn't develop a full OS, but just a kernel scripting frameworks (bindings); evaluation: developed the same CPUfreq as in linux (but it only has 8% LOC of the original C version), NetBSD Packet Filter (throughput 96 Mbps)

now official part of NetBSD

Q: Kernel programming has special requirements - e.g. Lua needs GC. Does it interfere with interrupts?

We define a limit of executed instructions for a script and interrupt the script after it. We don't run in the pure HW-interrupted context.

Q: What was the NPF doing?

We were using pattern matching to extract SSH protocol packets.

Q: What was the C doing (the binding)?

Delivers the API from the kernel and calls Lua from the kernel.

Q: Will your scripts share the same heap? Will misbehaving script affect others?

We have isolated execution states. We don't share heaps.

### Dependent Programming with CnC ###
allocate and balance resource in daily life

Why is parallel programming hard? Serial legacy where we define a total ordering. And we need to deduce dependencies for parallel version.

CnC inverses the problem - writing the depedencies first

Two relations:

Producer-(data collection)-Consumer

Controller-(control tags)-Controllee

In CnC, this is expressed in API: getting data is different from MPI (just saying what is needed, not caring about where it comes from) or OpenMP
tuning: inlining get/put calls (and doing other things) to get optimil MPI or OpenMP

Q: Can there be more parallelism on a different granularity?
There can be.

Graph-like Reductions: put element and put index. do reduction, get value
2D reductions: need barriers in MPI; in CnC using two graphs (reduce by row and reduce by column)

Q: Can optimize over fine-grained parallelism (+batch network submission)?

It's an on-going research.

Q: Any user studies?

No, not yet.

Q: Have you seen a bug with two producers and one consumer?

It's race-free.

Q: Can you implement a program with two algorithms doing the same where you don't know which one is faster and just consume from whichever is faster?

Yes, there are some mechanisms for it.

### Sweeten Your JavaScript: Hygienic Macros for ES5 ###
I came towards the end - anyway, this is what it was apparently about: [http://sweetjs.org](http://sweetjs.org)

### Design and Evaluation of Gradual Typing for Python ###
reticulated python: typechecker and source-to-source translator

mixing static and dynamic typing

focus on how runtime checks work

case studies: CherryPy, stats.py, SlowSHA, unmodified Python standard library

found a bug in Python standard library

Semantics for casts: asserts on basic values; for functions or objects: traditional approach is to put wrappers around it (bad because it doesn't preserve object/pointer identity in Python) - guarded; 

alternatives: transient (casts only have temporary guarantees, recover soundness with extra checks); problem: many checks inserted, more permissive, weaker invariants

monotonic: ensures statically typed RW don't go through casts; problem: pernament, casts cause action-at-a-distance

erasure semantics: no runtime checks, in TypeScript

Q: Have you tried changing semantics of Python? ('is' keyword)

no modification of Python runtime, it's a layer on top of, but may do some extra in the source-to-source translator to do something about that

Q: ?? (haven't heard exactly)

we add checks when it's more complicated than base types. If we did more complicated analysis, we could remove some of the checks.

Q: Do you see any interplay between the approaches?

We haven't thought about that. That's a good question.

Q: If casts weren't side-effecting and rather pure functions?

Guarded semantics does return a new thing, it's not side-effecting. Casts don't show up in the source code.

Q: erasure semantics in Python?

There's MyPy, but it has problems with typechecking things with object identities etc.

Q: different behaviours of specific and non-specific functions?

Possibilities how to deal with it: scoped-monotonic, reference counting

Q: why not to modify core?

Easier for experimentations

### Rapidly Prototyping Apps for Mobile Cloud-Connected Devices ###
touch programming + migrating state across many devices

touchdevelop for Windows Phone -> web app for iPhone, iPad, Android (+ desktop): https://www.touchdevelop.com/

Quite similar to Panda, but nicer IDE / UI and DB components, worse language

Q: source code written - is it encrypted or not? legal ramification on usage?

you can work privately securely, all details in terms and conditions
+ all public data is public accessible via REST

Q: resolution options?

not many

Q: technical details?

written in TypeScript + native apps for iPhone and Android; can be cached and most things work (apart from cloud services), i.e. can be used offline and synchronized later

Q: non-imperative language?

Not planned

Q: refactoring?

Standard functions, keeping history, ...

### Contextion: A Framework for Developing Context-Aware Mobile Applications ###
context: any data coming from the user surrounding

context-modeling: object-role based, spatial, ontology-based

drawbacks: user's intention is not discovered, characteristics of users is not available, need initial set of user activities for training, end users do not use current frameworks, cannot define operations on unknown contexts

Developers extends an ActivityAdapter and does not need to poll all the data manually. Related Work: Google Now, Aviate

Q: debugging?

No debugging in place, design is rather conceptual.

Q: battery life?

Not good + it's not multi-threaded, so blocks the app...

Q: privacy?

raising the level of abstraction + data currently only stored on the device

### TouchGuru - Integrating Static Analysis with a Mobile Development Environment ###

reasons for static analaysis: event-based execution, volatile environment, diverse platforms

plugin for touchdevelop that does static analysis of the code

apart from division by zero, the example bugs he showed would be captured by a typechecker in almost any statically typed language

Q: where does extra semantics come from?

Getting it from Touchdevelop.

Q (from the Touchdevelop author): Stack traces are persisted in Touchdevelop...

It'd be interesting to combine these approaches

Q: In Android, there are link checks - what are differences?

They do static checks, here it's a semantic analysis.

### Wyvern: Impacting Software Security via Programming Language Design ###

safe language to prevent command injection attacks (SQL injection, XSS,...)

why these attacks exist? it's easier to chain commands together rather than to use a safe library => embed SQL natively and safely in the host language

Q: wouldn't an easier version just to be sanitized the input?

There are so many ways it can be escaped, so it's not reliable. Plus, people forget to sanitize.

Q (the person asks this question at all talks :)): debugging experience?

No debugging system yet.

Q: different safe with %d / %s that sanitization

Not more usable.

Q: do we have any data on what of all attacks are SQL injections, ...?

We don't have the data and it's hard to evaluate.

### Considering Productivity Effects of Explicit Type Declarations ###
Focus on type inference

hypothesis: type inference more beneficial for narrow scope than for wide scope; non-local type inference is problematic; functions should declare type to maximize developer productivity; type inference is used more with complex types than simple types; more harmful in languages with more expressive type systems

evaluate using user and corpus studies

Q: effect of IDEs

Useful features - we could even display it in situations without mouseover / :t when useful.

Q/comment: Different ways of displaying the information rather than the ASCII/teletype way

Q/comment: you want to check usage, because people can be wrong - testing deeply nested polymorphic types may interesting

Q/comment: we underestimated wildcard types

Q: mantainibility: historic/future types before/after refactoring - what is the right type to use?

Program types should express programmer's intention - hard to know.

### Dynamic Detection of Object Capability Violations Through Model Checking ###

example where this happens: webapps (capabilities) and ads (untrusted code)

insert a daemon that tries to gather capabilities transitively reachable from one passed capability (implemented using Proxy in JS) + make use them

model checking limitations: looping on a daemon, function call order, depth of branch statements

automated highlighting of leaked references

Q: Since you're not sound, what is the primary use case of this tool?

You need to give some things to the untrusted, so it is to highlight what else may leak; limitations only appear on strange user code.

Q: When you simulate an attacker, do you do any analysis on the code itself or use constant heurestics?

It is handled by a combination of macros and proxy objects.

### On the Use of Type Predicates in Object-Oriented Software: The Case of Smalltalk ###
It can be done using polymorphism. => some programmers are avoiding the theoretical principles.

research questions: how prevalent it is, what are the different forms/uses, are they used with logical combinators, are they constant?

setup: 1K Smalltalk projects, 4M+ LOC; more possibilities in Smalltalk (e.g. checking available methods)

flow-sensitive typing is useful (programmers do type-based dispatch), non-null types as a good (suboptimal) solution, a full flow-sensitive type system should account for logical combinations of predicates, a typestate approach can be useful

Q: is smalltalk representative for general programming?

No, we only used open source projects.

Q: Are you trying to say smalltalk has limitation to express type predicates, ... ?

I don't see a limitation with a limitation - it was about to get an idea about design for flow-sensitive typing.

Q: How do you distinguish type predicates from normal ones?

Static analyzer traced them.

Q/comment: People won't stop using them.

Q: How non-null would help with the case of nil?

We case for all combinations of nil usage predicates (even though some are polymorphic rather than predicates)

Q: Notion of type predicates?

isXxx pattern

Q/comment: when doing gradual typing, not to do complicated typing

## Day 3 ##
### Gary McGraw's keynote ###
a lot of funny remarks about funding, analysts or C/C++ languages :) security consultant since Java came out.

where do security technologies come from, how can we traverse the research "valley of death", what does it really take to transfer technology? ideation,research (acadamia or corporate) -> startup -> big business

Pasteur's Quadrant (classes of research)

industry success rate with innovation is under 4% (from 8 practices for innovation)

problem: more code, more bugs; even though defect ratio is getting better

ITS4 - first security static analysis tool
valley of death: gap between academic and commercial/business prototype

Mjolner (first step from ITS4), Sourcescope (internal tool for analysts), then deal with KPCB's Fortify Software to develop a product from Sourcescope (took 80 million dollars, 10 years) bought by HP

people are more important than bits ("don't be an asshole" :)), academic prototypes are too complex and need to be dumped down; a balanced team with business and technical acuity (different teams for "tools" and "consulting" companies)

take away: technology transfer is complicated, aligning technology with business (identifying right business people), passionate and competent individuals can do more to drive successful tech transfer than anything else

some resources: 
```
bit.ly/njl8Tv
searchsecurity.com
cigital.com/~gem/writing
cigital.com/justiceleague
cgidital.com/silverbullet
computer.org/security/bsisub/
www.swsec.com
bsimm.com
```


Q: examples of companies with great innovations?

Most businesses do research by acquiring companies

Q: technology transfer threatens tenure?

No good answer for that, academia takes thousands of years to change.

Two IPs: Pricenton (everything owned by the university), Stanford (let smart people do their thing, hopefully they will remember their college)

Q: Why is it we are still teaching C++? How to break the stupid cycle where the university follows the way rather than leading it?

No good answer, but some universities are brave enough.

Comment: open-source is not secure by default; openSSL heartbleed was mostly due to the support of 70 architectures that obfuscated static analysis

Q: do you have an example of design flaw? 

forget to authentificate user, misuse of cryptographic applications

Q: tool analyzes many languages? (C, C++, Java, PHP) do you have any data on how language influences security?

We have data, but haven't analyzed it in this way. 

### Programming with Managed Time ###
programmers coordinate reads and write - side-effects are complicated

how to tame time? we tamed memory using GC - some instances where we tame time: transcations, timewarp, FRP, Bloom, Coherent Reaction, Concurrent Revisions

important in live programming

glitch model: replay, rollback, commutativity, versioning

live demo - more details in the paper

Q: two things you can't do yet 

many things, e.g. not multi-threaded

Q: physical world is a irreversible in many ways.

if you don't change, everything is consistent.

Q: most demos are visual; what if they are abstract?

cannot write compiler in the original prototype; later an interactive compiler

Q: from physical point of view, you can't go back in time and space indefinitely.

you can't go back in time unlimitely, but we have a scope

### Call by Meaning ###
mismatch in interfaces - need glue code (we develop software by glueing software together, internet has lots of stuff, finding understanding using composing maintaining, it's very manual, a lot of reverse engineering)

agreement on name doesn't scale

alternatives: type system, contracts

but symbols aren't grounded in the real world

semantic ontology in the PL environment grounded to the "real world" + a theorem prover

components explain themselves using a spec function

component discover from the knowledge base

problem: computer don't understand / speak the human language => some effort: semantic web
Related Work: Zones Project, Wolfram Language, Type PRoviders, API discovery

Q: what is the truth? you are assuming there is a common language - even example of date, string format has different meanings

That is a good question, but don't have a good answer: vision is that we will accept some lingua franca

Q: this relies on a global common ontology. what did you gain?

The difference - if I come out with some symbol, it's different from coming up with a concept.
### Versionable, Branchable, and Mergeable Application State ###
old way: SQL (traditional way to store persistent application state), new way: NoSQL
version control

VC for application state: example with hotel booking service (Room x Date -> {vacant.booked}), two users attempt to book the last available room

partial state due to CAP theorem (no - safe, but wrong answer; yes: always available, but possible inconsistencies)
problems: FP or FN choice, non-determinism, fragile design ... analogy to quantum state (uncertainty principle) - restoring determinism: string theory (adding 6-7 dimensions) -> here we need one more dimension: replica dimension

today: databases hide replicas - here it is exposed via VC: file path, time, and branch (virtual replicas)
merging is explicit and atomic (different merge pattern result in different consistency models)

single branch: ACID, eventual consistency: hierarchy

examples: flight and a hotel or none, or request immediate confirmation

state consists of general objects, not just text files: objects can accept patches (reversible and commutative) and build state as a persistent tree

NoSQL on the backend + optimizations... more information in the paper (VerCast + pseudo-code)

Q: why do you care about version control when you can use a transaction?

answer not exactly given (will be after the talk in private)

Q:Operational transformations?

Related work mentions it - the problem is orthogonal to this problem

Q: Manual merging in VC?

Merge conflicts: keep your objects in the way that cannot conflict, e.g. counters; for the ones that can conflict you enforce one version over the other
or it is resolved by the application user
### The Semantics of Version Control ###
problems: long-delayed merge
VC are like compilers for 'ancient' languages: solve a hard problem, hard to predict their behaviour, design can be ad-hoc, and no formal semantics

they manage access to mutable state - there are logics for reasoning about this
data exists on two levels: 1) raw data, 2) internal model managed by VCS

VCS model: heap + patches

a trivial VCS: tracking a single binary file - it has two states, empty or has a file with bits.

predicates: similar to heap predicates in hoare logic

three operations: create empty file, replace file, remove file
=> for free: sequential composition of patches + definition of conflict 

what about multiple files? separation logic (for separating conjuction + the frame rule)

definition of independent patches - lemma: independent patches commute

what else? text files as linked lists of lines, nested directories, or structured data, like CVS + using control flow, like conditionals, mimic branching and merging

future work? scalability, other structures (permission control) on top of it, algebraic semantics,...

Q: anything you'd change in existing VCs?

It confirms the intuition how people use them. More about defining a common well-grounded language.

After refining semantics of branching and merging, we may model the existing VCs better.

Q: Semantics of version?

Repository does not have only an internal model, but also a history of changes.

Q: Version control is about text - reason why people are unhappy. How do you deal with that?

Submitted a grant proposal to get a PhD student to work on that.
Guess: internal model of the heap can be extended (e.g. to XML which would allow versioning of Word)

Q: renaming and moving a function somewhere else?

two choices in the model - design choice

### Towards Language Composition ###
We can't have a perfect programming language - bigger language isn't better

why not to compose languages?

1) compose syntax, 2) compose runtime

language boxe + composed meta-tracing VMs

generalized parsing: ambiguous composition

PEG parsing: "shadows" problem (some strings may be parseable by each language, but not by the composition)

SDE's power + a text editor feel? (example editors: Intentional + JetBrains MPS)

reused incremental parsing

Q: any restrictions on incremental parsers? -we use LR, but there are generalized versions

insert a language box inside the editor (inserts a token in the parse tree)

problems with bracketing: enclosing language may use them for some syntax

final composed semantics: export a file (e.g. Python as usual, HTML as print statements, and SQL as gen_exec which references the variable in Python)

saving the whole tree structure

rendering non-textual data

nesting of boxes

graphiz for rendering parsed trees

image boxes

Q: multiple connections to DB? -decided by exporter, choses the first one

Q: whitespaces? -currently keeps them, may remove in later versions

Q: version controls? -UML people have a solution?

Q: scoping rules? -chosen by the composition + name binding rules for analysis

Runtime composition: getting different interpreters (slow or too much engineering)
semantic mismatch when composing on virtual machines (JVM/CLR)

alternative: meta-tracing or Truffle

RPython translates your interpreter to optimized interpreter and JIT

observation: interpreters are big loops

examples: Python + Prolog, Python + PHP

Q: could you use it for refactoring from one codebase to another? -yes

datatype conversion: PHPRoot->PHPObject|PHPInt|PHPFunct, PyRoot->...

matching between PHPInt<->PyInt in glue code

for objects, extend PyPHPAdapter forwarding to the original object

immutable field in PyPHPAdapters

used for converting arrays, etc. thrown exception when the underlying type changes

Uses: first-class languages, language migration

[http://soft-dev.org](http://soft-dev.org)

### Awards Lecture ###
forgot to take notes - but it was about OOP Mirrors (to the new ideas in Korz)

### Poster Session ###
A lot of interesting and diverse work.

Head a different feedback: some very enthusiastic and positive, some normal or uninterested, or even one case of "angry" feedback :)

Should check out some of [Marco Servetto's work](http://www.informatik.uni-trier.de/~ley/pers/hd/s/Servetto:Marco) who may be solving some of the issues using a formalized flexible object composition.

## Day 4 ##
### Peter Norvig's keynote ###
programming vs ML (implementing vs inducing a function)

can we learn parts of programs? yes, it is the "ultimate agile programming"

can we learn entire programs? program induction: from 1980s (GP, inductive logic programming), 2000s (probabilistic search), 2010s (deep learning, LSTM: intermediate representations)

TOOWTDI languages (only one way), stronger type systems, total functional programming (recursion provably terminates), DSLs (e.g. regex)

Yes, for short programs; no for complex ones.

New paper: Neural Turing Machines - can we learn nontraditional complex programs? not yet

Optimization? superoptimization (Massalin 1987, Aiken 2006) - yes, we can optimize short parts

can we learn to efficiently execute declarative programs? a few lines of math == tens of thousands of C++

Eisner's DYNA language (declarative language for AI/ML applications); probabilistic / relational languages: any variable can be input or output

Maybe: so far not done via learning, need help with languages.

can we learn an interpreter? (partly, but that's not the point) Zaremba and Sustskever: "Learning to Execute" 

can we learn a user's language? Wolfram Alpha (interesting idea, but so far done by hand)

can we learn tutoring feedback from examples? yes, works better

compilers with a corpus of beginner errors for better syntax / runtime error suggestions

group together similar errors; give advice for all in class

Q: when ML does not work?

semantics - good at the level of words, such as syntax (translation), speech recognition, ... but not at the level of semantics

Q: JITC is a kind of a learning process. Don't you see that as learning?

I agree. (ambiguity in the definition of learning)
Interesting example where JITC could possibly do better: representation of datatypes

Q: Is that true only in a corpus of generated examples (reference to previous paper: learned models from execution)?

I don't have insight into what they did - would be interesting to see what generator they used.
It might be an overstatement to call it "Python", it might be just a template, a subset of Python.

Q: Compiler Flags optimization in Edinburgh. As programming language designers, we should make decisions from the data on the web; how to put science into programming language design?

You can see what constructs they use, you can't see what they like.
What mistakes people make: to correlate it with productivity; there are some corpuses on the web (e.g. BlueJ) where one can run experiments on it

Q: Finding principles about software defects from learning?

Some ML output is easy to understand and interpret, but some are harder to understand.
Data visualization, comparing with some pre-selected corpuses... would be great if there was more of a formal analysis...

Q: SoftEng is traditionally deductive. ML complements it. How do they go hand in hand in the future, and how do we teach it?

Being able specify properties and desirabilities about the programs rather than focus on the implementation.
Teach about probability etc.

Q: What can we do in extending online courses to get people use ML?

Expert programming with no ML background: tell me what your data is, and I'll run 10 different algorithms and choose one (easier than to teach which approach to use)
No expertise in programming: can we get these techniques in speadsheets?

Q: Emperical data on programming languages: getting data from educating students?

Yes, that is a great idea.

Q: What are qualities of PL that can get engaged with ML?

Composable, declarative, bidirectional, probabilistic (rather than logical), differentiable (whole field of convex optimizations - subset of programming languages that are convex), scalable (hiding the hardware details)

Q: Specification is often undefined?

Sometimes programming is about not specification, but about understanding the domain / exploration.

Q: More interactive languages - more interactive ML?

A part of it is around what advice you can give and where does it show up: e.g. gameplay AI where it relies on good programmers as well as good chess players that can describe some additional hints

Q: Programming of expertise: instead of adding data, adding another dimension.

Learning algorithms can be only as good as data.
There is a tradeoff: data that is easy to collect and is massive, versus controlled experiments.
One needs to figure out how to combine them.

### One VM to Rule Them All ###
SubstrateVM: low footprint VM to package with the application; low JVM start-up/class loading overhead; mostly suited for desktops / servers (not battery life or memory optimization)

intro to Truffle: tree rewriting (specialization and despecialization)

Truffle/JS competitive with V8 and SpiderMonkey, Truffle/Ruby similar performance to Ruby with C extensions, Truffle/Python (ZipPy) competitive with PyPy

Language Workbench (Spoofax): generates a parser and Truffle nodes

Specialization on overflows: int->long->BigInteger

DSL doesn't do optimization of not-falling back to BigInt when it's not necessary, but can be done manually

String optimization: may do manual, but HotSpot has some of the optimization

More or less these slides: [http://lafo.ssw.uni-linz.ac.at/papers/2014_CGO_OneVMToRuleThemAll.pdf](http://lafo.ssw.uni-linz.ac.at/papers/2014_CGO_OneVMToRuleThemAll.pdf)

Memory optimization: annotation for "value class" (no object identity gives hints for escape analysis, but not a full value type) + standard Java stuff like weak references

new features: stack walking and frame introspection

language interoperability: Matthias' work (communication via messages)

Q: what if types don't match? -need to provide conversion

Java interoperability by default, since AST interpreter is written in Java

SubstrateVM: AOT compiled on Mac and Linux; same start-up performance as interpreters written in C

image size: 60-70 MB for JS Interpreter (a few MB for Simple demo language), but they plan to optimize it

not possible inject new Java classes

"Debugging at Full Speed" (inserting breakpoint nodes on Truffle AST - evaluation hooks for easily implementing a debugger)

SubstrateVM: doesn't have reflection, dynamic loading

optimizations are very aggressive: Graal does partial escape analysis, vectorization, GPU compilation

guest language optimization: Python generators

No ARM Graal backend yet

tail calls possible (as AST node - we're compiling (with) the whole compiler), continuations are not

### Distributed REScala: An Update Algorithm for Distributed Reactive Programming ###
Source identifier sets for derived nodes - intersections of these set guarantee a glitch-freedom

topological sorting: too many remote messages + global priority queue, not scalable

flooding: grey nodes that require global nodes for glitch freedom (again a lot of messages)

topology changes possible, proofs for termination, completeness, and glitch-freedom; and comlexity comparison

Q: Is there a relationship with vector clocks?

I'd say no, but someone suggested

Q: You proved termination: describes a scenario (looks like dining philosophers). Does it work?

There is a barrier.

Comment: One update in progress in time. In Elm, we have flooding for several updates at a time. In a distributed setting, it seems more important. Does minimizing messages help? Suggest cone-process networks.

Comment: problem? One target and sends two updates at it. Suggests vector clocks.

### From Object Algebras to Attribute Grammars ###

tree traversals - how to structure programs that contain multiple traversals for complex trees? Folds / traversal schemes, Church Encondings (Object Algebras), Visitor Pattern, Attribute Grammars (most compared apart from until now Object Algebras <-> Attribute Grammars)

Signature and Algebra correspondence to Grammars and Equations for synthesized attributes

formalization: LHS non-terminal symbols (equation for each, signature + fill in algebras based on equations)

inherited attributes: equations left boolean - RHS non-terminals for each equation
one method in signature per each non-terminal and copying equations to algebra

composition: bottom-up, top-down, and then these two together

Used a Scala macro: def mix[A,B]: (A,B) => A with B

dependency tracking using type parameters (children, context, current)

one-pass compiler originally from monolthic subset C compiler in Java: twice as long code in Scala, but more files, more modular, scalable, compositional

future work: more AG features, AG compiler to object algebras

Q: multi-pass compiler?
We imagine you can still use the same component, but the composition makes a difference - it'd be a different combinator
### Late Data Layout: Unifying Data Representation Transformations ###
representation transformations: unboxing primitive types, value classes (struct by-val or object by-ref), miniboxing (long integer or T erased), staging (direct value or lifted expression)
syntax based transformation: patch program parts with coercions - optimize unnecessary things using peephole optimization (does not scale)

coercions are fixed in the tree and hard to move them around - we need a more fluid abstraction: 
1) Inject phase: propagates annotation

2) coerce phase: expected type with annotation from local type inference

3) commit phase: convert annotations to final types

properties: selectivity (pick the representation for each value: bridge methods, ...), consistency (representation become part of types), optimality

Q: enconding/extending type system?
Possibly, but not all

Q: Abstract data types?
One could try lazify or streamify data types.
In principle yes, one needs an effects analysis.

Q: XML as string or DOM?
A potential use case.

Q: List as array or single/double linked
More difficult - normally you have one that more preferrable, and one that is not.
### i3QL: Language-Integrated Live Data Views ###
example: "How many flights are there to Portland in 2014?" - live updates
example: FindBugs in Eclipse - changing code

Scala DSL based on relational algebra; integrated in-memory incremental (3i)
compose the selection query with updates to filter out relevant updates + optimizations
standard SQL operators + recursion, but new operators are possible

evaluation: version control for Vespucci + FindBugs

Q: recursion performance?
non-tested

Q: findbugs local vs global?
most of them are global

Q: multiple changes on the same table coming faster then propagation? any optimization for that?
no support

### CheckCell: Data Debugging for Spreadsheets ###
when the program is incorrect

when the input is incorrent (garbage in, garbage out): focus of this work
=> no just about the formulas, but about the data

manual auditing doesn't scale

tool: which values may cause us problems? no specifications, can't assume a distribution (we also have function producing min/max, strings,...), can't use outlier analysis

Excel plugin: specify percentage of the spreadsheet to look at and click, correct found values, identifies values that have the strongest impact on output: important or wrong

cells are replaceable: basic bootstrap (generate new input samples, exclude some value and some statistical restriction (e.g. p < 0.05)

from functions, get ones that may be most affected (depending on user's chosen percentage)

string typos: created a dataset using Amazon Mechanical Turk

comparison with outliers analysis (plus some made up for strings)

case study: Reinhart-Rogoff Spreadsheet

Q: have you thought about for test cases of programs?
Yes, we'd like to branch out to different use cases.

Q: What happens when number of errors grows up?
Sometimes errors cancel out - that said, we ran many experiments.

Q: What percentage did you use for benchmarks?
10%

Q: False Positives - were they a problem?
No, all of the top 10 were correctly identified.
But some FPs may not have been FPs, we have been very conservative.

### Automated Migration of Build Scripts using Dynamic Analysis and Search-Based Refactoring ###
requirements: for any build system, scripts of any siz, dependencies explicit or implicit, maintainable
approaches

manually: (e.g. KDE or Linux Kernel), but takes a lot of time (KDE - 1 year)

static analysis: abstracting process, mismatches of build script semantics, ...

this approach: dynamic: execute original script, obtain a CloudMake script and make it maintainable

input: build script and build commands

output: flat CloudMake build script

independent of the original build, we execute and monitor it

17 refactorings for CloudMake based on abstractions used by developers

fitness function: number of characters in the resulting build script file

optimizations: commutative refactorings + parallelization

evaluation:

does it work with different build tools and invoked tools (MSBuild, NMake, MSbuild + tens of tools)

how much do the optimization help (took the largest project from the previous ones and 2 hour exploration)

is it maintainable? (interviewed one developer who ported one of the systems + survey with 8 Microsoft developers about the build scripts)

Q: Do you have emperical data on build systems outside MS (e.g. Maven)?

I only evaluated only a limited number of projects, such as Ant.

Q: Was there anything specific to CloudMake?

The first part is independent of the build system.

The refactorings are specific to CloudMake.

Exploration can take any refactorings, so can work with any.

Q: Would you think it'd be valuable for checking for depedencies?

CloudMake has an option for verifying dependencies.

### Compiling MATLAB to X10 for High Performance ###
MATLAB: no formal language specs, dynamically typed, unconvential semantics, flexible syntex, huge builtin library

1) everything is a matrix, values are 1x1 matrices, 1-indexed column major, may change during runtime

X10 arrays: fixed size, long type; two abstractions: simple arrays (dense rectangular), region arrays (elements mapped to the same region - collection of points of the same rank; rank: e.g. dimensions)

depending on original Matlab matrices, they are compiled into one of these (details in the paper)

2) typecasts (double to long): "IntegerOk analysis" for indices

quite good performance over standard Matlab->C compiler

3) Matlab parfor to X10 concurrency control

opensource MiX10 compiler

Q: the optimization - did you try to apply to structs and ...?

Not yet

Q: can elaborate how IntegerOk works with overflow?

in indices, Matlab has bound on the size 2^53 - it can be used safely.

Q: does the Matlab Coder support parfor?

No

### Staged Parser Combinators for Efficient Data Processing ###
composition of code generators for parsers - example with HTTP header parser

composable, customizable, context-sensitive, easy to write

drawback: they are slow

but composition is mostly static, so it can be removed

staging - inlining for free

non-easy cases: recursion (explicit recursion combinator), diamond control flow (code generation blowup)

general solution: generate staged functions

parsing JSON: 10x improvement over normal Scala, somewhat better than JQ

HTTP parsing: 2x Nginx Java port, but slower than original Nginx

works for bottom-up parsing (use cases in dynamic programming) - matrix multiplication using algebraic dynamic programming

Q: any experiments on regular expressions?

there was some prior work

Q: how much would it take to port it to a real world programming language?

techniques are general for any parser combinators

### Bret Victor's keynote: The Humane Representation of Thought ###
create programs in means of person-to-person communication

focus on the representation of dynamic behaviour in his previous

all prototypes were a part of something bigger - dynamic representations:

ascent of humanity thanks to representation - due to the space of capabilities

atlas (playfaire?): different understanding of data tables and maps -> first data plot

invention of arabic numerals for calculations (cannot do them with roman numerals), algebraic formulas, calculus notation, periodic table, Bohr's model of the atom, Representation of magnetism, language of vector calculus

representation have to live in media: (song, theatre), print

powerful medium allows powerful representations

media may also cause a decline, not simply ascent

current knowledge work: sit at a desk and stare at a paper or a computer screen

this is <<inhumane>>, because it contrains our intellectual experience

modes understanding:

different sensory notions (music: played, notation, hand-played, danced, listend in a big theatre)

bruner - bike: enactive, iconic, symbolic

Howard Gardner multiple intellectual capabilities (visual, logical, ...)

Kieran Egan (somatic, mythic, ...)

our constraints are also <<wasteful>>: e.g. sequentially written representation vs parallel

dynamic medium: computational, responsive, connected => potential for being humane and empowering

dynamic conversing: creating dynamic models in seconds (rather than weeks what it takes now with programming)

using all capabalities of a human body

dynamic presenting: sketching working models (evidence-based models rather than anecdote-based: trusting an authority is dispowering) projected in front of audience, dynamic stage

dynamic reading: context-sensitive reading material which is a dynamic model / program (the reader may get more out of the material) + dynamic spatial media (different parts of the book projected onto the whole space)

browsing, discovering, connectiong: dynamic library (spatial representation of the entire human knowledge)

dynamic writing: engineering may keep using code, but authoring (getting an idea to different person) not
authors need to directly manipulate the message to the recepient (manipulating the result rather than the code)

creating new knowledge / thinking: dynamic objects-to-think-with, duality of inner/outer representations

how to represent mathematical symbolics in a physical space?

dynamic environments-to-think-in

Q: model of representation can be false? it can be used for propaganda.

if you can see the model they use for generating the argument, you can understand whether the model is accurate

Q: mastering many forms of communication vs mastering just words?

I don't have a good answer for that. May be a problem of teaching: we aren't teaching communication very much, rhetoric used to be a main subject.

Q: disagrees with statement about VR vs R.

VR is a touchy subject - it carries a burden of emulating as much physical as you need. fake empoverished environment.
physical world has been around for a long time, so we should make use of it.

Q: puddles and cage - dog analogy isn't exact; it's easy to recreate a dog world, but not to create the world you described.

I didn't talk about the world, but rather about the capabilities.

Q: a piece that is missing: intentionality - agenda behind a machine. when dynamic models become a dog. intetional dynamic models.

No good answer to that: "Let's not create this world."
comment: the beast has to eat it.

Q: as a software engineer, i feel constrained. if you think one year forward, what is the next step?

how do you improvise or sketch models? how to create working programs / dynamic models in seconds.

Q: if we create more powerful ways of thinking, these will amplify the distortions we have?

It's a human nature when interacting with authorities; but it's harder to distort yourself when interacting with a model.

Q: we rely on information from people who have a confirmation-bias.

the notion of trust and evidence is going to change with the dynamic models

Q: what new ethical issues may come up? e.g. hyper-targetted advertisment in dynamic reading

First thing is to start thinking about it now, so we have a more preparation - also, we have a lot of experience with past media
so we can draw from that experience. we can look at other fields - e.g. systems biology.
"The Ultimate Display" paper

### Design Principles of Federated Wiki ###
federated wiki: intersection of blog and wiki

people need to earn attention by being valuable

single page app: story consists of items + has a journal with actions - the only thing that matter is the title + links to duplicates of the page

following links is in one page

origin: the website to download the javascript loading of the wiki

but may move to pages from a different origin when navigating through

[http://splash.fed.wiki.org](http://splash.fed.wiki.org)

principles: emergent value in proliferation (counter the motto "don't repeat yourself"), high awareness in foraging, mutable linear form (investigative process + good writers of summaries + counter the web design mottos), authority from trail climbing, locality of voice and jargon, and expectation of service (emergent solutions)

### Batteries Included: Generative Programming with Scala and LMS ###
staging: turning interpreters to compilers (using a symbolic input)