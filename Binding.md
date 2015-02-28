## Description/Goal ##

The current compiler generates relatively readable code. However, 
a problem that we still have is that all names in the source language 
are lost in the generated code. For example

\\(age : Int) . age

will generate some java code where “age" will be replaced with a variable 
called “x{n}” (for some number n). 

For various reasons (including debugging) it would be a lot better if the 
names in the source would be preserved. 

The goal of this project is to track the original names of the variables 
throughout the compilation process so that our generated source code
preserves the original names.

## Background ##

* Look at PTS implementation by Dan Doel

darcs get http://hub.darcs.net/dolio/pts

In his implementation he tracks the names of variables. 
We want to do something similar in our code.

## Milestones ##

1) Study some papers on Higher-order representations:
  References?

2) Track line/column numbers.

3) Modify the abstract syntax to track variable names; 
   modify the parser;
   change the pretty printer for System F. 

4) Try to apply the same idea to the compiler. 
   * Name fixpoints
   * name closure arguments 

5) Try to keep track of variable names like:

   Closure fact1 = ((Closure) fact).clone(); // fact1

6) Improve error message support.

7) Unbound type variables issue; how to report unbound type variables?
    





