```
[12/3/14 4:22:26 pm] Bruno Oliveira: So, some conclusions:
[12/3/14 4:22:49 pm] Bruno Oliveira: 1) Our closure representation definitly seems a gain over scala-style closures
[12/3/14 4:23:58 pm] Tomas T.: is there a scenario when one would prefer them?
[12/3/14 4:24:38 pm] Bruno Oliveira: 2) when combining our own version of trampolines with closures we actually can get performance benifits
[12/3/14 4:24:53 pm] Bruno Oliveira: (normally trampolines incur on performance penalties)
[12/3/14 4:25:10 pm] Bruno Oliveira: is there a scenario when one would prefer them?
[12/3/14 4:25:18 pm] Bruno Oliveira: nothing I can think of
[12/3/14 4:25:41 pm] Bruno Oliveira: but we are still slower than regular java methods
[12/3/14 4:27:00 pm] Bruno Oliveira: (but java methods do not support partial application)
[12/3/14 4:27:55 pm] Bruno Oliveira: also
[12/3/14 4:28:14 pm] Bruno Oliveira: java methods + trampolines are slower than us
[12/3/14 4:30:25 pm] Tomas T.: so you are saying people should ideally abandon old trampolines and use this instead
[12/3/14 4:30:51 pm] Bruno Oliveira: you can only use this approach if you also use our representation of closures
[12/3/14 4:31:43 pm] Tomas T.: well, but for trampolines, one has to rewrite the code to some extent as well in order to use them
[12/3/14 4:32:00 pm] Bruno Oliveira: yes, but the rewriting is easier
[12/3/14 4:32:07 pm] Bruno Oliveira: It can still be done by hand
[12/3/14 4:32:21 pm] Bruno Oliveira: I think our approach can only be realistically used by a compiler
[12/3/14 4:32:45 pm] Tomas T.: "easier" - depends... it's easier than the new representation, but it's still quite tedious
[12/3/14 4:33:06 pm] Bruno Oliveira: yes, still quite tedious
[12/3/14 4:34:00 pm] Tomas T.: Scala has the nice thing when one imports TailCall that more or less does it for you - but I guess a similar thing could eventually be done here, that one would import or flag and the compiler would rewrite relevant parts to a new representation
[12/3/14 4:34:46 pm] Tomas T.: one thing might be debugging, but I think debugging trampolines may not be the most obvious thing either
[12/3/14 4:36:11 pm] Bruno Oliveira: yes, I think once we start doing such transformations debugging becomes harder
[12/3/14 4:36:21 pm] Bruno Oliveira: but that's a different question
[12/3/14 4:37:19 pm] Bruno Oliveira: I wonder if there is something that can be done to bring the 40% gap further down
[12/3/14 4:37:32 pm] Bruno Oliveira: between csum and sum
[12/3/14 4:37:40 pm] Bruno Oliveira: it seems hard :)
[12/3/14 4:37:42 pm] Tomas T.: also, how better / different this is from recur?
[12/3/14 4:37:55 pm] Bruno Oliveira: well recur corresponds to csum3
[12/3/14 4:38:05 pm] Bruno Oliveira: which is a different topic :)
[12/3/14 4:38:23 pm] Bruno Oliveira: tail recursion optimization != tail call elimination
[12/3/14 4:38:29 pm] Bruno Oliveira: csum3 beats everything
[12/3/14 4:38:34 pm] Bruno Oliveira: by a large margin
[12/3/14 4:39:35 pm] Tomas T.: well, if you were to sell it to someone who likes normal method calls and recur, what would you say?
[12/3/14 4:40:16 pm] Bruno Oliveira: how does clojure represents closures actually
[12/3/14 4:40:34 pm] Bruno Oliveira: well, here we have not made the closure representation shine
[12/3/14 4:40:45 pm] Bruno Oliveira: there are no partial applications involved
[12/3/14 4:41:24 pm] Bruno Oliveira: how does closure compiles definitions?
[12/3/14 4:41:43 pm] Bruno Oliveira: does it use methods or something like Scala closures?
[12/3/14 4:42:30 pm] Tomas T.: I don't know
[12/3/14 4:43:46 pm] Tomas T.: but it works well, so I assume it's just using methods
[12/3/14 4:44:04 pm] Bruno Oliveira: you mean it performs well?
[12/3/14 4:44:15 pm] Tomas T.: yes
[12/3/14 4:44:59 pm] Bruno Oliveira: is there any place that reports clojure benchmarks
[12/3/14 4:45:09 pm] Bruno Oliveira: I'd be curious to have a look
[12/3/14 4:47:32 pm] Tomas T.: http://benchmarksgame.alioth.debian.org/u64q/clojure.php
[12/3/14 4:47:52 pm] Tomas T.: http://benchmarksgame.alioth.debian.org/u64q/benchmark.php?test=all&lang=clojure&lang2=scala&data=u64q
[12/3/14 4:48:43 pm] Tomas T.: it's comparable
[12/3/14 4:52:10 pm] Bruno Oliveira: Ok, I'll have a look
[12/3/14 4:52:26 pm] Bruno Oliveira: the code seems to be quite optimized
[12/3/14 4:52:55 pm] Bruno Oliveira: and I guess quite imperative in style too
[12/3/14 4:55:00 pm] Tomas T.: https://github.com/clojure/clojure/blob/master/src/jvm/clojure/lang/IFn.java
[12/3/14 4:55:31 pm] Bruno Oliveira: aha
[12/3/14 4:55:40 pm] Bruno Oliveira: is this a clojure closure?
[12/3/14 4:56:41 pm] Tomas T.: it's a function interface that you can call from java
[12/3/14 4:57:07 pm] Bruno Oliveira: ok, but that can just be a wrapper on the outside
[12/3/14 5:04:08 pm] Tomas T.: this seems to be one static clojure function not written in clojure:
[12/3/14 5:04:08 pm] Tomas T.: final static IFn inNamespace = new AFn(){
	public Object invoke(Object arg1) {
		Symbol nsname = (Symbol) arg1;
		Namespace ns = Namespace.findOrCreate(nsname);
		CURRENT_NS.set(ns);
		return ns;
	}
};
[12/3/14 5:04:22 pm] Tomas T.: https://github.com/clojure/clojure/blob/master/src/jvm/clojure/lang/AFn.java
[12/3/14 5:04:49 pm] Tomas T.: so, it's like Scala without the generics/typed stuff
[12/3/14 5:04:52 pm] Tomas T.: i think
[12/3/14 5:05:28 pm] Bruno Oliveira: ok
[12/3/14 5:05:46 pm] Bruno Oliveira: In other words they don't compile to methods, right?
[12/3/14 5:05:55 pm] Bruno Oliveira: Do you have clojure installed?
[12/3/14 5:06:29 pm] Tomas T.: on my office computer, i'll turn it on and try to look what it compiles to
[12/3/14 5:06:48 pm] Bruno Oliveira: can you try to port this to clojure
[12/3/14 5:07:00 pm] Bruno Oliveira: // direct recursion
	public int sum(final int x, final int a) {
		if (x == 0)
			return a;
		else {
			return sum(x-1,a + x);
		}
	}
	
	public int sum(final int x) {
		return sum(x,0);
	}
[12/3/14 5:07:07 pm] Bruno Oliveira: *don't* use recur
[12/3/14 5:07:29 pm] Bruno Oliveira: init = System.currentTimeMillis();
			int r = 0;
			for (int i = 10000; i > 0; i--) { 
				r += t.sum(s);
			}
			System.out.println(r);
			end = System.currentTimeMillis();
			System.out.println("sum time: " + (end - init));
[12/3/14 5:08:01 pm] Bruno Oliveira: I'd be curious how does it compare to java
[12/3/14 5:09:22 pm] Bruno Oliveira: I will write a port to scala using Function
[12/3/14 5:29:27 pm] Bruno Oliveira: ======= Run 0 ========
-1584378624
sum time: 15
-1584378624
sum time: 229
======= Run 1 ========
-1584378624
sum time: 12
-1584378624
sum time: 198
======= Run 2 ========
-1584378624
sum time: 11
-1584378624
sum time: 196
======= Run 3 ========
-1584378624
sum time: 12
-1584378624
sum time: 201
[12/3/14 5:29:34 pm] Bruno Oliveira: results of Scala
[12/3/14 5:29:48 pm] Bruno Oliveira: the 2nd result is for:
[12/3/14 5:29:49 pm] Bruno Oliveira: val fsum : Int => Int => Int = x => a => 
    if (x == 0)
      a
    else
      fsum (x-1) (a+x)
      
   def fsumCall(x : Int) = fsum(x)(0)
[12/3/14 5:30:04 pm] Bruno Oliveira:  def fsumCall(x : Int) = fsum(x)( 0 )
[12/3/14 5:31:47 pm] Tomas T.: https://docs.google.com/document/d/1FKGi8ElMZ6hlxSlfbNamsPnoy5AAU473kub7x3_l0So/edit?usp=sharing
[12/3/14 5:32:08 pm] Bruno Oliveira: so, it runs faster than the Java-encoding of closures, but still considrably slower than our closure representation
[12/3/14 5:33:00 pm] Bruno Oliveira: public final class sum.core$sum extends clojure.lang.AFunction {
[12/3/14 5:33:41 pm] Bruno Oliveira: public java.lang.Object invoke(java.lang.Object, java.lang.Object);
[12/3/14 5:34:08 pm] Tomas T.: let me try to time it, but my guess is that it's gonna be slow
[12/3/14 5:34:48 pm] Bruno Oliveira: it seems that clojure compilation model also uses a representation of closures instead of directly encoding things as methods
[12/3/14 5:35:07 pm] Bruno Oliveira: I think this makes sense for a scheme-like language
[12/3/14 5:57:52 pm] Tomas T.: https://docs.google.com/document/d/1FKGi8ElMZ6hlxSlfbNamsPnoy5AAU473kub7x3_l0So/edit?usp=sharing
[12/3/14 5:58:03 pm] Tomas T.: lein run
"Elapsed time: 0.264398 msecs"
lein run
"Elapsed time: 0.271106 msecs"
lein run
"Elapsed time: 0.268598 msecs"
[12/3/14 5:58:33 pm] Bruno Oliveira: how does that compare to the java programs in your machine?
[12/3/14 5:58:53 pm] Bruno Oliveira: how much does the naive sum program take in your machine?
[12/3/14 5:59:53 pm] Tomas T.: let me try
[12/3/14 6:01:23 pm] Tomas T.: ======= Run 0 ========
-1584378624
sum time: 84
-1584378624
tsum time: 281
-1584378624
fsum time: 508
-1584378624
tfsum time: 717
-1584378624
csum time: 82
-1584378624
csum2 time: 160
-1584378624
csum3 time: 15
======= Run 1 ========
-1584378624
sum time: 81
-1584378624
tsum time: 231
-1584378624
fsum time: 461
-1584378624
tfsum time: 718
-1584378624
csum time: 75
-1584378624
csum2 time: 114
-1584378624
csum3 time: 11
======= Run 2 ========
-1584378624
sum time: 80
-1584378624
tsum time: 233
-1584378624
fsum time: 469
-1584378624
tfsum time: 716
-1584378624
csum time: 75
-1584378624
csum2 time: 114
-1584378624
csum3 time: 11
[12/3/14 6:01:43 pm] Bruno Oliveira: ok
[12/3/14 6:01:51 pm] Tomas T.: so similar to tsum
[12/3/14 6:02:03 pm] Tomas T.: in times
[12/3/14 6:02:09 pm] Bruno Oliveira: yes, I think it makes sense
[12/3/14 6:02:20 pm] Bruno Oliveira: the result is roughly as expected
[12/3/14 6:02:45 pm] Bruno Oliveira: clojure's representation is less naive than the java-encoding of scala closures
[12/3/14 6:02:53 pm] Bruno Oliveira: so it's a bit faster than that
[12/3/14 6:03:06 pm] Bruno Oliveira: but still slower than csum or csum2
[12/3/14 6:03:30 pm] Bruno Oliveira: I think the clojure time is also comparable to what I had in scala
[12/3/14 6:03:41 pm] Bruno Oliveira: which was also around tsum time
[12/3/14 6:04:30 pm] Tomas T.: on the other hand, if one used recur, it'd be around csum3 i suppose
[12/3/14 6:04:36 pm] Bruno Oliveira: yes
[12/3/14 6:05:09 pm] Bruno Oliveira: if you use recur, the representation of closures will have little impact on the program
[12/3/14 6:05:30 pm] Bruno Oliveira: so, I expect it to be like csum3
[12/3/14 6:06:26 pm] Bruno Oliveira: but the key point is that there seems to be a performance benefit in our representation of closures
[12/3/14 6:09:25 pm] Tomas T.: sure, but I assume the argument from a Clojure person would be that semantically, it's how they want it - normal function representation is as expected and performs reasonable well... if they want a better performance, they annotate it as recur which then, internally, behaves differently
[12/3/14 6:09:46 pm] Bruno Oliveira: forget about recur
[12/3/14 6:09:52 pm] Bruno Oliveira: that is not the point here
[12/3/14 6:10:02 pm] Tomas T.: but that might be more of a religious argument
[12/3/14 6:11:05 pm] Bruno Oliveira: the point is on how to represent closures from a compiler writer perspective
[12/3/14 6:12:08 pm] Bruno Oliveira: it so happens that the example I've used could be optimized with recur; but that's by coincidence, not by design
[12/3/14 6:15:24 pm] Tomas T.: ok - another argument... how would the new representation work with a parallel map, for example?
[12/3/14 6:16:47 pm] Bruno Oliveira: well; I haven't thought about that.
[12/3/14 6:17:21 pm] Tomas T.: in the standard representation, one can easily use the same call for all elements, or make copies of the closure for each "working set"
[12/3/14 6:18:07 pm] Bruno Oliveira: I guess when you use pmap
[12/3/14 6:18:54 pm] Bruno Oliveira: you create different instances of the closure
[12/3/14 6:19:19 pm] Bruno Oliveira: which is passed as argument
[12/3/14 6:19:35 pm] Tomas T.: yes, but you don't need to, since there is no state and it's captured locally in arguments
[12/3/14 6:20:09 pm] Tomas T.: or you can just create instances per "working set" - e.g. subdivide the vector/array on cores and have each subpart associated with its closure instance copy
[12/3/14 6:20:50 pm] Bruno Oliveira: sure
[12/3/14 6:21:07 pm] Tomas T.: i.e. the number of instances of the closure is independent of the parallelism
[12/3/14 6:21:40 pm] Bruno Oliveira: yes, but you still need to have different sets of data
[12/3/14 6:21:58 pm] Bruno Oliveira: which amounts to different stacks on the different threads
[12/3/14 6:22:21 pm] Bruno Oliveira: creating a different instance is the way to get different sets of data
[12/3/14 6:22:29 pm] Bruno Oliveira: since you are not using the stacks
[12/3/14 6:25:03 pm] Tomas T.: sure, but each set is then local to a thread
[12/3/14 6:25:22 pm] Tomas T.: and the sizes are flexible
[12/3/14 6:25:33 pm] Tomas T.: and dynamic
[12/3/14 6:26:44 pm] Bruno Oliveira: Well, certainly how to use this representation in a parallel setting deserve further investigation, but that's not very important now
[12/3/14 6:27:27 pm] Bruno Oliveira: we first need to see whether it is a useful alternative to the existing representation of closures
[12/3/14 6:27:51 pm] Bruno Oliveira: then we can think about what else can we do with it
[12/3/14 6:28:31 pm] Tomas T.: in the micro benchmark setting, it seems useful
[12/3/14 6:29:46 pm] Tomas T.: and that 40% "gap" is fine... it's a huge improvement from ~900%
[12/3/14 6:30:22 pm] Bruno Oliveira: yes, I think so
[12/3/14 6:30:32 pm] Bruno Oliveira: certaiun languages (such as closure)
[12/3/14 6:31:03 pm] Bruno Oliveira: opt entirely by modelling functions with closures even though a standard method call would be faster
[12/3/14 6:31:26 pm] Bruno Oliveira: I guess this is because of uniformity as well as, ofcourse, the need for first-class functions
[12/3/14 6:31:32 pm] Bruno Oliveira: and partial application
[12/3/14 6:31:45 pm] Bruno Oliveira: Scala is more pragmatic
[12/3/14 6:31:53 pm] Bruno Oliveira: and it offers you 2 choices
[12/3/14 6:32:12 pm] Bruno Oliveira: at the cost of making the language less uniform
[12/3/14 6:33:15 pm] Bruno Oliveira: there are then costs to be considered when you need to combine methods with closures
```