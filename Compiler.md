# Notes from compiler dev meetings #

## 2015-1-22, Thurday 3:30-5pm ##

Milestone for bootstrapping is **August 15?** (Bruno):
...

Milestone for moving to Github is **March 31** (Tomas):

* stable version of everyone's work
* improved partial evaluator
* basic module system
* documentation of syntax and everything
* generating names
* well-split project
* finished unboxing
* finished frontend changes
* migrated test suite
* (nix package derivation build)

## 2014-8-10, Thurday 3:30-5pm ##

Fridays - weekly email report time

**Ideas for the future**

Finish off basic things first -> then module system, repl etc.

Start thinking bootstrapping compiler by June?

Robust Java Interoperability (not necessarily easy) - more in source language; need to check what we need

Pure vs impure

A theory of gradual effect systems: http://dl.acm.org/citation.cfm?id=2628149&CFID=577088586&CFTOKEN=69612239

Recursive types? Maybe - depends what can be done with object algebras


### Tomas ###

**Deadlines**

~~Unboxing: October 24 (cleaned, tested with all other optimizations, working basic version with Ints + benchmarking)~~

Pretty printers: October 20 (Closure F pretty printer)?

~~Partial evaluation + inlining: October 10 (basic + tested)~~

~~Benchmarks in Clojure: October 26~~

Memory benchmarks + paper writing: October 31

Extra benchmarks (Huang's tasks): October 26

ApplyOpt failing test cases: November 14

matplot printing improvement + ~~removal of Xtend and Java~~: October 15?

DFA benchmarks rewriting: October 26

[Guidelines for Issue Management](https://bitbucket.org/brunosoliveira/systemfcompiler/wiki/IssueManagement)

**Current issue list overview**

![tasks1.png](https://bitbucket.org/repo/oRr9Ka/images/150279576-tasks1.png)
![tasks2.png](https://bitbucket.org/repo/oRr9Ka/images/3392352073-tasks2.png)