# Project Tasks with Make

* Make sure you are at the project root (systemfcompiler/).

~~~~
make
~~~~
* builds the project, and
* give you a command-line tool called f2j (mnemonic: System F to Java).

~~~~
make test
~~~~
* runs the testsuite with some fancy output:

~~~~
  ApplyTransCF
    - should compile and run factorial 10 and get "3628800"
    - should compile and run fibonacci 10 and get "55"
    - should compile and run idF Int 10 and get "10"
    - should compile and run const Int 10 20 and get "10"
    - should compile and run EvenOdd and get "true"
    - should compile and run type_application and get "10" FAILED [1]
~~~~

# Usage of f2j

After running make, you should have f2j.

~~~~
systemfcompiler % f2j
SystemF to Java compiler

f2j [OPTIONS] [SOURCE FILES]

Common flags:
  -c --compile                 Compile Java source
  -r --run                     Compile & run Java source
  -d --dump                    Dump intermediate representations
  -m --method=METHOD           Translations method. Can be either 'naive',
                               'applyopt', or 'stack'(use without quotes). The
                               default is 'applyopt'.
~~~~
* Can be invoked anywhere in the shell

# Give It A Try

Source file:

~~~~ {.ocaml}
-- testsuite/tests/pipeline/EvenOdd.sf
let rec
  even (n : Int) : Bool = if n == 0 then True  else odd  (n - 1)
and
  odd  (n : Int) : Bool = if n == 0 then False else even (n - 1)
in
even 42
~~~~

Compile & run:

~~~~ {.haskell}
% f2j EvenOdd.sf -r
EvenOdd using ApplyOpt
  Compiling to Java source code ( ./EvenOdd.java )
  Compiling to Java bytecode
  Running Java
  Output: true
~~~~

* -r: compile and run the generated Java source

# Pipeline

~~~~
Source file
  |
  |  Lexer.x, Parser.y
  |
Source language (just parsed)  -- `Src.Expr Name` (Defined in Src.hs)
  |
  |  TypeCheck.hs
  |
Source language (typechecked)  -- `Src.Expr (Name, Src.Type)`
  |                            -- Same AST, with type variable instantiated differently
  |  Desugar.hs
  |
System FI                      -- `Core.Expr t e` (Defined in Core.hs)
  |
  |  Simplify.hs
  |
System F                       -- `Core Expr t e`
  |                            -- Same AST again!
  |  ClosureF.hs
  |
Closure F
  |
  |  Translations.hs
  |
Java
~~~~

We could have used different abstract syntax trees for every phase in the pipeline. But that would add a lot maintenance chores.

# Source Tree Roadmap
~~~~
compiler/                # Source directory
testsuite/               # Test directory
  Spec.hs
  ...                    # Test drivers
  tests/                 # Test cases
    typecheck/           # Test cases specific to the typechecker
    pipeline/            # Test cases for testing the entire pipeline
formalization/
~~~~

# Frontend

* _Frontend: Src -> SystemFI -> System F_

  Lexer, Parser, TypeCheck, Desugar, Simplify

* What's the idea of the frontend?
* Will try to give you a working knowledge

# Source Language

* Functional language with some syntatic sugar on top of System F
* ML/OCaml-like syntax
* But types and type variables are capitalized

~~~ {.ocaml}
let rec
  even (n : Int) : Bool = if n == 0 then True  else odd  (n - 1) and
  odd  (n : Int) : Bool = if n == 0 then False else even (n - 1)
in
even 42
~~~

* "Int" is just a synomym for "java.lang.Integer"

# Lexer

~~~~ {.haskell}
lexer :: String -> [Token]
~~~~

* Use a lexer generator called alex, similar to flex
* How identifiers are tokenized:

~~~~ {.haskell}
$alpha = [A-Za-z]
$digit = [0-9]
$vchar = [$alpha $digit \_ \'] -- Character sets

[a-z] [$vchar]*  { \_ s -> Tlowerid s } -- Rules

data Token = ... | Tlowerid String -- Token type
~~~~

Note that each rule (inside the curly braces) has type:

~~~~ {.haskell}
Int -> String -> Token
~~~~

Docs: [http://www.haskell.org/alex/](http://www.haskell.org/alex/)

# Parser

~~~~ {.haskell}
data P a = POk a | PError String
parser :: [Token] -> P (Expr String)
~~~~

* Use a parser generator called happy, similar to yacc/bison
* The identifier again:

~~~~ {.haskell}
LOWERID  { Tlowerid $$ } -- Pattern match to extract the content
                         -- And give you back a terminal

id :: { String }
   : ...
   | LOWERID  { $1 }
~~~~

Docs: [http://www.haskell.org/happy/](http://www.haskell.org/happy/)

# TypeCheck

The type checker adds type information to the syntax tree through three ways:

* Instantiating the type variable with a different concrete type:

~~~~ {.haskell}
Expr Name -- Before
Expr TcId -- After   TcId is just (Name, Type)
~~~~

* Filling the "undefined" holes:

~~~~ {.haskell}
data Expr id
  = ...
  | JMethod (Either ClassName (Expr id)) MethodName [Expr id]
            ClassName -- Return type, which is undefined before typechecking.
  | ...
~~~~

* Moving from one constructor to another:

~~~~ {.haskell}
data Expr id
  = ...
  | Let RecFlag [Bind id] (Expr id)     -- Let (rec) ... (and) ... in ...
  | LetOut RecFlag [(Name, Type, Expr TcId)] (Expr TcId) -- Post typecheck only
  | ...
~~~~

The last two tricks are not expressed in the type system. So one has to be careful.

# TypeCheck

The exported function:

~~~~ {.haskell}
typeCheck :: Expr Name -> IO (Either TypeError (Expr TcId, Type))
-- type TcId = (Name, Type)
~~~~

Intuitively, it either gives you a type-checked expression along with its type, or a type error.

Most functions in this module have signatures like this:

~~~~ {.haskell}
tcExpr :: Expr Name -> TcM (Expr TcId, Type)
tcBind :: Bind Name -> TcM (Name, Type, Expr TcId)
checkBindLHS :: Bind Name -> TcM ()
checkType :: Type -> TcM ()
~~~~

* "tc" means typecheck.
* The convention is to prefix functions that return () with "check".

TcM is a quite involved type, which will be covered in the next slide.

# Type-checking Monad (TcM)

_Motivation:_ We want all the 3 things during type-checking: IO, state, error-handling.

TcM is built on top of the custom IOEnv Monad, basically the IO monad with an "mutable" environment:

~~~~ {.haskell}
newtype IOEnv env a = IOEnv { unIOEnv :: StateT env IO a }
  -- Recall:
  -- newtype StateT s m a = StateT { runStateT :: s -> m (a,s) }
~~~~

TcM instantiates env with TcEnv and adds error handling to it:

~~~~ {.haskell}
type TcM a = ErrorT TypeError (IOEnv TcEnv) a
~~~~

Type-checking environment (TcEnv):

~~~~ {.haskell}
data TcEnv
  = TcEnv
  { tceTypeCtxt   :: TypeContext      -- Set of type variables
  , tceValueCtxt  :: ValueContext     -- Mapping from variables to their types
  , tceTypeserver :: (Handle, Handle) -- Connection to the typeserver
  , ...
  }
~~~~

# Type Server

_Motivation:_ Check Java constructs in a Haskell program

* The Java process: TypeServer.java

Use the java.lang.reflect package to check types at runtime

* Client library in Haskell: JvmTypeQuery.hs

~~~~ {.haskell}
isJvmType :: (Handle, Handle) -> ClassName -> IO Bool
hasConstructor :: (Handle, Handle) -> ClassName -> [ClassName] -> IO Bool
methodTypeOf
  :: (Handle, Handle)
  -> ClassName
  -> (MethodName, Bool)   -- True <=> static method
  -> [ClassName]          -- Class of the arguments
  -> IO (Maybe ClassName)
fieldTypeOf
  :: (Handle, Handle)
  -> ClassName
  -> (FieldName, Bool)    -- True <=> static field
  -> IO (Maybe ClassName)
~~~~

# Desugar

Task 1: Convert the source language to System F (with intersection types).

Source language:

~~~~ {.ocaml}
let rec fact (acc : Int) (n : Int) : Int =
    if n == 0 then acc
    else fact (acc * n) (n - 1)
in
fact 1 10
~~~~

System F (with intersection types):

~~~~ {.haskell}
(\(a : Int -> Int -> Int). a 1 10)
  (fix a (b : Int) : (Int -> Int).
    (\(c : Int).
      if (c == 0)
         then b
         else a (b * c) (c - 1)))
~~~~

# Desugar

Task 2: Convert first-order abstract syntax tree to higher-order one.

First-order AST:

~~~~ {.haskell}
-- Src.hs
data Expr id
  = Var id
  | Lam (Name, Type) (Expr id)
  | ...

id :: Expr id
id = Lam ("x", Int) (Var "x")
~~~~

Higher-order AST:

~~~~ {.haskell}
-- Core.hs
data Expr t e
  = Var e
  | Lam (Type t) (e -> Expr t e)
  | ..

id :: Expr t e
id = Lam Int (\x -> Var x)
~~~~

# Benefits of Higher-order Representation

* It's now _impossible_ to express terms such as:

~~~~ {.haskell}
id :: Expr t e
id = Lam Int (\x -> Var y)
~~~~

because the Haskell typechecker will reject it!

* But it would be possible if we were using a first-order representation:

~~~~ {.haskell}
id :: Expr id
id = Lam ("x", Int) (Var "y") -- Unbound variable: y!
~~~~

* You may instantitiate the type variables t and e to whatever you want.

~~~~ {.haskell}
tcheck :: Expr t (Type t) -> Type t
tcheck (Var x)   = x            -- The name of the variable is exactly its type!
tcheck (Lam t f) = tcheck (f t)
~~~~

# Simplify

Removes the intersection type constructs while preserving the program meaning.

~~~~ {.haskell}
data Type t
  = ...
  | And (Type t) (Type t)

data Expr t e
  = ...
  | Merge (Expr t e) (Expr t e)
~~~~

System F (with intersection types):

~~~~ {.haskell}
(\(x: Int). x + 1) ((\(x : Int). 0) ,, 1)
~~~~

Vanilla System F:

~~~~ {.haskell}
(\(a : Int). a + 1)
  ((\(a : Int -> Int, Int). a._2)
     (\(a : Int). 0, 1))
~~~~