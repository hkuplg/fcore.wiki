# Comparisons #

There are two main goals in designing a Benchmark:

* To test the new representation of closures;
* To test the new approach to compilation of tail calls.

We need to compare ourselves to a number of existing approaches to closures and recursion.

* Traditional (Java 7) 
* Lambdas (Java 8) 
* Trampolines (Scala) 
* Other languages: XTend and Frege (compare generated code)
* Our approach (no TCO) 
* Our approach (with TCO)

Furthermore there are a few variations on the theme: Languages like Scala use both methods and functions. We should write variants of tests in Scala using both methods and functions. Variants with functions will be good to test the performance of Scala's representation of closures. I suspect that Scala's representation of closures will perform similarly to our naive approach. Thus we should make the following comparisons:

* Our approach (fully naive)
* Our approach (applyopt; closure grouping (eliminating chain of apply methods)) 
* Our approach (applyopt + tail call optimization)

##Benchmark Programs##

* factorial (naive)
* factorial (tail recursive)
* gcd
* inter-method tail calls (important for composing functions): 

def foo(v: Int): Int = if (p(v)) b(v) else c(v) + 1 

See: https://www.youtube.com/watch?v=hzf3hTUKk8U -- in one of the branches you have a tail call, in other you don't

See also: Interfact.sf

**Non-recursive TC**

* CPS - show it's possible
http://zbray.com/2011/11/02/solving-the-0-1-knapsack-problem-using-continuation-passing-style-with-memoization-in-f/

**Mutually recursive TC**

show it's possible + better than trampolines

* even-odd
* FSM - accept numbers that contain 0; trap state if it contains 1
* parsing regular expressions
* Hofstadter Female and Male sequences?
* Sierpinski curve?

**General recursion**

show that it does not affect the cost of general calls:

* Fibonacci
* Ackermann?

**Anything else**

Any other situation we would like to show? Polymorphic recursion?

Here are some general benchmarks:
http://dada.perl.it/shootout/java_allsrc.html
http://benchmarksgame.alioth.debian.org

But they mostly focus on different language aspects - exception handling costs, I/O...
"Methcall" benchmark might be relevant to ours - but to me, it seems it would show more or less the same thing as even-odd

Something from GHC nofib?

ML standard benchmarks: https://github.com/MLton/mlton/tree/master/benchmark/tests

checksum, even-odd, (fft), fib, flat-array, imp-for, (life), mandelbrot, matrix-multiply, merge, (mpuz), output1, peek, (psdes-random), tailfib, tak, vector-concat, vector-rev, vliw, wc-input1, wc-scanStream

https://github.com/kragen/shootout/tree/master/bench

In Odersky: play an othello game; build a 100 000 elements algebraic expression, derive it, evaluate it; compute fib(37) using naive algorithm; solve 8 queens problem 20 times; build 500 lists of 250 random elements, merge sort them

http://caml.inria.fr/pub/old_caml_site/Examples/oc/basics/queens_tail.ml

## Something I saw on a mailing list for potential applications of tail calls - maybe a followup ##

Are there any news on support for tail calls? I'm asking not just for support to Scala and functional languages, but to implement stranger stuff on top of it.

I've found your work on lazy continuations [1] and coroutines [2], and tail calls are mentioned in "One VM to Rule Them All"... but do you have a working implementation in Graal by now?

What's stranger to me is that the first two papers [1, 2] don't even appear to mention tail calls — but I remember tail calls (which seem relatively easy) and continuations, together, allow implementing coroutines in a library (and Wikipedia agrees [3]). It appears possible that you'd support continuations but not continuation-passing style (because of the lack of tail calls) — and that sounds like an odd choice from the point of view of a functional programmer (though maybe, to be efficient, a library implementation of coroutines requires different costs of operations on continuations; still, I'd like if that were discussed in related work).

[1] http://dl.acm.org/citation.cfm?id=1596679
[2] http://dl.acm.org/citation.cfm?id=1852765
[3] http://en.wikipedia.org/wiki/Coroutine#Implementations_for_Scheme

#Milestones#

0) Install Frege, XTend and Google's caliper and document the process. 

See https://github.com/Frege/frege/wiki/Getting-Started for Frege.

See http://www.eclipse.org/xtend/ for XTend.

See https://code.google.com/p/caliper/ for Caliper.

Or this instead of Caliper: http://disy.github.io/perfidix/

** Benchmarking tools **
http://stackoverflow.com/questions/7146207/what-is-the-best-macro-benchmarking-tool-framework-to-measure-a-single-threade

http://arxiv.org/pdf/1406.6631v2.pdf (this paper uses JMH)

Tutorial for JMH: http://nitschinger.at/Using-JMH-for-Java-Microbenchmarking

Paper about benchmarking: https://www.itu.dk/people/sestoft/papers/benchmarking.pdf (source code from that paper: http://www.itu.dk/people/sestoft/javaprecisely/benchmarks-java.zip )


1) Study and understand tail calls, tail recursion. 

* http://en.wikipedia.org/wiki/Tail_call - General info on tail calls
* http://lampwww.epfl.ch/~odersky/papers/babel01.html - Approaches to tail calls in the JVM
* https://medium.com/binary-dreams/from-java-to-scala-tail-recursion-a6acdd71a94d - Tail recursion in Scala

2) Implement benchmarks in Scala, Java 8, Java 7, Frege and XTend:

  * fact and tail fact

  * gcd

  * inter-method tail calls (Interfact.sf)

  * mutual tail recursive calls (see above)

  * general recursion
  
  * try to use caliper to benchmark result

3) Investigate best way to plot results from Benchmarking

  * Does caliper provide good support for this? 
  * If not try using some other tools...

4) Implement the benchmarks using f2j. 

  * Investigate whether we need to change code generation for using caliper. 
  * If need to change code generation, do this change. 

5) Benchmarking for space: 

  * Benchmarks that run for longer time (1 minute+)
  * Investigate tools for doing space benchmarking
  * Create benchmarks for space (programs that run for a while to test GC for example).
  * GC Time, GC Events (other memory-related statistics?), Stack depths, ...?

Some resources:

http://stackoverflow.com/questions/1058991/how-to-monitor-java-memory-usage

http://visualvm.java.net/ https://coderwall.com/p/5euaaa

http://docs.oracle.com/javase/7/docs/technotes/tools/share/jstat.html

http://www.cs.tufts.edu/research/redline/elephantTracks/

http://jikesrvm.org/Experimental+Guidelines

https://code.google.com/p/jp2/

http://www.dcs.gla.ac.uk/%7Ewingli/jvm_language_study/jvmlanguages.pdf (Stack depths + various statistics from Elephant Tracks + references to other papers)


6) Testing infrastructure:

  * Use Criterion? http://hackage.haskell.org/package/criterion-0.5.0.0/docs/Criterion-Main.html
  
7) Advanced stuff:

  * CPS translation - test programs using CPS and tail calls
  * See papers above about applications of tail calls