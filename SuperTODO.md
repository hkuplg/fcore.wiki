* function outputs in temp variables without temp variables being inserted to a map [done](https://bitbucket.org/brunosoliveira/systemfcompiler/commits/c6bb13c558cafdafbc5f190cbfe9cccd17fd701b)

* StateMonad Set to use SystemF expressions instead of Java

* formalization

* H Finish off tail call code: (20th August)
* * eliminate potential performance hazards
* * experimentation

* H memory usage in tail-recursive calls (need to check we do not allocate unnecessary memory) (20th August)

* M tail recursion optimization: check whether we get significant performance benefit (seems so from Trampolines.java experimentation)

* M Interoperability (end of August)

* L type-correctness (optional)

* M real-world applications (parsing, regex, ...)

* LL full applyopt (making a fast curry) (optional)

* paper writing (can be done in parallel: S1 + S2 by end of August)

Concrete tasks:

* Boxing/Unboxing

* Use hprof to measure the number of objects; GOAL: show that tail-calls do not use memory (there is still a constant cost)

* proof scketch on the bound on memory (optional)

* more case studies (optional)

* Tell Jeremy/Weixin how to benchmark and have them benchmark inlining. 

* State monad example with lists from Runar's paper.

* Write paper sections:

  * * Related Work: Tail-call elimination/optimization (in general); tail-call elimination on the JVM (tail recursion in Scala & Closure; trampolines; other approaches; http://www.ccs.neu.edu/racket/pubs/cf-toplas04.pdf; http://www.haskell.org/pipermail/haskell-cafe/2009-June/063517.html; Master thesis on changing JVM); How to represent closures in the JVM; MS Research paper on F->Java; Intermediate languages on top of JVM; Functional Programming on the JVM: MLj (http://research-srv.microsoft.com/en-us/um/people/nick/icfp98.pdf ), Edinburgh system (http://homepages.inf.ed.ac.uk/stg/workshops/TFP/book/MacKenzie/Camelot-TFP/tfp.pdf ), ..., Frege,  http://openquark.org/Welcome.html)

http://www.reddit.com/comments/aas3c/guy_steele_why_objectoriented_languages_need_tail/

OOP language LOOM -> SIL -> SML's FLINT: http://www.cs.pomona.edu/~kim/ftp/JoeThesis.ps.gz

Lazy functional -> .NET: http://www.jucs.org/jucs_11_7/compiling_non_strict_functional/jucs_11_7_1255_1274_monteiro.pdf

Lazy functional -> Java: http://www.jaist.ac.jp/~khchoi/doc/flops2001.pdf
http://www.jaist.ac.jp/~khchoi/doc/flops2001slide.pdf

Intermediate language for AOP: http://design.cs.iastate.edu/papers/AOSD-2008/nu.pdf
Ocaml-Java: http://www.lexifi.com/ml2012/full9.pdf

LambdaJVM: http://contrapunctus.net/league/research/papers/lamjvm.pdf

* Maybe do some theorems? type-preservation of translation FCore->ClosureF

* Curry benchmarks for applyopt
