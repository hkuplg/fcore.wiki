#Notes

###0) Install Frege, XTend and Google's caliper and document the process. 

####Frege:
update site: http://www.frege-lang.org/fregide/
https://github.com/Frege/eclipse-plugin

####XTend: http://www.eclipse.org/xtend/

1. install eclipse
2. install Xtend SDK
	1. paste http://download.eclipse.org/modeling/tmf/xtext/updates/composite/releases/ in 
	eclipse->help->Install New Software -> Work with
	2. filter with "Xtend SDK", 
	3. choose Xtend 2.6.2
3.  Installation

	Maven Eclipse plugin installation step by step:
    Open Eclipse IDE
    Click Help -> Install New Software...
    Fill in Work with: http://download.eclipse.org/releases/juno
    Filter with Maven
    Install

4. Getting Started
In the menu choose File -> New -> Java Project.
Right click in the project and New a Xtend Class
Change Project Setting of the Project: Properties -> Java Build Path -> Libraries -> Add Library -> Xtend Library(Eclipse can do this for us)
Xtend runtime 2.6.2

5. test it

def static void main(String[] args) {
	println('hello, world!')
}


####Maven
http://download.eclipse.org/technology/m2e/releases


> //####Caliper: https://code.google.com/p/caliper/

> //Download the jar file and add to library

####Perfidix
update site: http://disy.github.com/perclipse/

maven dependency:


	<dependency>
		<groupId>org.perfidix</groupId>
		<artifactId>perfidix</artifactId>
		<version>3.6.9</version>
	</dependency>

Provide TimeMeter and MemoryMeter


####Scala
using update sites:

http://download.scala-ide.org/sdk/helium/e38/scala211/stable/site

Scala IDE for Eclipse v3.0

###1) Study and understand tail calls, tail recursion. 

+ wiki of TailRec:
	+ achieve tail call elimination on language level rather than impl level?

+ Rich Dougherty's blog
	+ Scala optimization achieved in language level

+ CPS wiki
	+ A function written in continuation-passing style takes an extra argument: an explicit "continuation"
	
+ System F wiki
	+ Polymorphic lambda calculus

###2) Implement benchmarks in Scala, Java 8, Java 7, Frege and XTend:

+ fact
+ fact_tail
+ gcd
+ interfact(modified a little)
+ odd-even
+ fsm
+ fibo


####Testing Process
1. Create a Maven Project
2. Add Impls in main package
3. Add Tests in test package including Config
4. Run as PerfidixBench


####Scala
<span style="color:green;">`DONE`</span>

sbt-assembly

since the code is compiled to bytecode, the benchmark code is written in scala
However, there is no output...

since perfidix is based on JUnit, which is not supported in Scala

One Sol:

Extract the Scala bytecode(jar) and call with Benchmark

Process:
use sbt-assembly:
1. create an sbt project: http://www.scala-sbt.org/0.13/tutorial/Hello.html
2. sbt-assembly setup, use the .sbt one https://github.com/sbt/sbt-assembly/tree/0.9.2
3. sbt, compile, assembly
4. add the generated jar file in the build path of a maven project
5. benchmark like other languages

+ implement all the tail recursive functions and mutual recursive functions using trampoline

####Java 8
<span style="color:green;">`DONE`</span>

[http://stackoverflow.com/questions/19429667/implement-recursive-lambda-function-using-java-8]("Usingthis")

Java8BM

####Java 7
<span style="color:green">`DONE`</span>

Java7BM

####Frege
<span style="color:green">`DONE`</span>


eclipse-ide

it can run the frege code and also generate java code, but it seems that the generated code is not usable without the help of frege.jar, I don't know how to configure the parameters to involve maven and perfidix for benchmark.

Sol:
Get the generated java code and put frege.jar in build path.

FregBMJ

####Xtend
<span style="color:green;">`DONE`</span>

put benchmark code with generated java code.

XtendBM

####Wrap up
<span style="color:red;">`TODO`</span>

1. Discuss about each test cases
2. Discuss about benchmark parameters
3. Run all the test in Java 8
4. Plot the result


Current Parameters:

+ RUNS = 100
+ Meters = Time Memory
+ Output =  Tabular Summary
+ KindOfArrangement = Shuffle
+ sGC = 1.0

Current Test Cases:

+ fact(100)
+ fact_tail(100)
+ gcd(624129, 2061517)//18913
+ interfact(3000, 5000)
+ even(4321)
+ state_accept(2147483647);//divide by 2 each time, so I use the largest integer
+ fibo(20);

Java7 Result for reference:

+ fact 			00.18 ms
+ fact_tail 	00.16 ms
+ gcd 			00.16 ms
+ interfact		00.25 ms
+ even 			00.21 ms
+ state_accept  00.16 ms
+ fibo 			00.40 ms



###3) Investigate best way to plot results from Benchmarking
<span style="color:red;">`TODO`</span>

Does caliper provide good support for this?
If not try using some other tools...

Switched to perfidix now, I guess we need to plot the result using matlab or something else.

###4) Implement the benchmarks using f2j.
<span style="color:red;">`TODO`</span>

Investigate whether we need to change code generation for using caliper.
If need to change code generation, do this change.

Since the benchmark is running on java code, all we need to do is just add the generated java code to a maven project and do the same thing as other languages.


###5) Benchmarking for space:
<span style="color:red;">`TODO`</span>

Investigate tools for doing space benchmarking
Create benchmarks for space (programs that run for a while to test GC for example).

Perfidix has the support for memory benchmarking, and a parameter to controll whether force GC
1 --> GC called after each run
0 --> not called after each run

###6) Testing infrastructure:
<span style="color:blue;">`PENDING`</span>

Use Criterion? 

http://hackage.haskell.org/package/criterion-0.5.0.0/docs/Criterion-Main.html



###7) Advanced stuff:
<span style="color:blue;">`PENDING`</span>

CPS translation - test programs using CPS and tail calls

See papers above about applications of tail calls



#Logs
July 15: Arrival

July 21: 0) - 5) basic parts completed, details left to be discussed




