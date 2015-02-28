(Partially) Documented in the formalization document

# ClosureF

A small intermediate step (Fig. 2-3 in formalization) for the convenience of translations - almost identical to SystemF. The difference lies in less types (adjusting functions into foralls with scopes) and corresponding "grouped" lambdas. In ClosureF, it is easier to detect the scope of lambdas and have them all grouped in one place while knowing which abstraction part you are dealing with (type variable binding, variable binding or the body).

# Translations

We have different translation settings that we can compose together. The composition kind of emulates OO-inheritance in Haskell; it is based on ideas from [this paper (MRI)](http://i.cs.hku.hk/~bruno/papers/MRI.pdf)

Relationships between these and compilation functions are specified in Translations.

## Base Translation

This is the main "naive" translation (Fig. 4) on top of which we base other translations that may augment some of its parts for different optimizations. The translation is done to Java using Java's AST from language-java. There are a plenty of helper functions for constructing these AST expressions (maybe this will later be moved to a separate module).

The defining structure is this:
```haskell
data Translate m = T {
  translateM ::
     Expr Int (Var, Type Int) ->
     m ([J.BlockStmt], J.Exp, Type Int),
  translateScopeM ::
    Scope (Expr Int (Var, Type Int)) Int (Var, Type Int) ->
    Maybe (Int,Type Int) ->
    m ([J.BlockStmt], J.Exp, TScope Int),
  translateApply ::  m TransType ->  m TransType ->  m TransType,
  translateIf ::  m TransType -> m TransType ->  m TransType ->  m TransType,
  translateScopeTyp :: Int -> Int -> [J.BlockStmt] -> Scope (Expr Int (Var, Type Int)) Int (Var, Type Int) -> m ([J.BlockStmt], J.Exp, TScope Int) -> m ([J.BlockStmt], TScope Int),
  genApply :: J.Ident -> TScope Int -> J.Exp -> J.Type -> m [J.BlockStmt],
  genRes :: TScope Int -> [J.BlockStmt] -> m [J.BlockStmt],
  genClone :: m Bool,
  getCvarAss :: TScope Int -> J.Ident -> J.Exp -> J.Exp -> m [J.BlockStmt],
  -- getS3 :: TScope Int -> J.Exp -> (J.Exp -> J.Type -> [J.BlockStmt]) -> ([J.BlockStmt] -> [J.BlockStmt]) -> [J.BlockStmt] -> m ([J.BlockStmt], J.Exp)
  createWrap :: String -> Expr Int (Var, Type Int) -> m (J.CompilationUnit, Type Int)
  }
```

This record contains all the "methods" that may be overridden / augmented in other extending translations. 

The main ones that correspond to the formalization are translateM and translateScopeM.

All these methods are defined in

```trans :: (MonadState Int m, selfType :< Translate m) => Base selfType (Translate m)```

The State Monad is used for generating fresh variables.

### Examples ###
3
```java
static int apply ()
{
  return 3;
}
public static void main (String[] args)
{
  System.out.println(apply());
}
```

id
```
/\A. \(x:A). x
```

```java
class Fun1 extends Closure
{
  Closure x2 = this;
  public void apply ()
  {
    final Object x3 = x2.x;
    out = x3;
  }
}
```

## Eliminating apply calls and pulling up closures

In ApplyTransCFJava, a simple optimization is done: 1) when there is a partial application of a curried function, apply() call is eliminated, 2) if there is a "chain" of closures that only return closures, the returned closures are pulled up and directly assigned to output.

### Examples ###
const

```
/\A. \(x : A). \(y : A). x 
```

In Naive/Base:

```java
class Fun1 extends Closure
{
  Closure x2 = this;
  public void apply ()
  {
    final Object x3 = x2.x;
    class Fun4 extends Closure
    {
      Closure x5 = this;
      public void apply ()
      {
        final Object x6 = x5.x;
        out = x3;
      }
    }
    Closure x4 = new Fun4();
    out = x4;
  }
}
Closure x1 = new Fun1();
```

In ApplyOpt

```java
class Fun1 extends Closure
{
  Closure x2 = this;
  {
    class Fun4 extends Closure
    {
      Closure x5 = this;
      public void apply ()
      {
        final Object x6 = x5.x;
        final Object x3 = x2.x;
        out = x3;
      }
      public Closure clone ()
      {
        Closure c = new Fun4();
        c.x = this.x;
        c.apply();
        return (Closure) c;
      }
    }
    Closure x4 = new Fun4();
    out = x4;
  }
  public void apply ()
  {
  }
  public Closure clone ()
  {
    Closure c = new Fun1();
    c.x = this.x;
    c.apply();
    return (Closure) c;
  }
}
Closure x1 = new Fun1();
```


## Stack Translation

This translation tries to do automatic tail recursion optimization. This is done via translating apply() calls in two ways and having a class with a static field Next.next (to know which closure's apply to call next).

If the apply call is the "last" one, it is simply translated as

```
Next.next = (variable referencing the closure to call);
```

If it is not the last one, a do-while loop is generated:

```
Closure c; //iterator
(Type) temp = null; //result
do
{
  c = Next.next;
  Next.next = null;
  c.apply();
} while ( Next.next != null)
temp = (Type) c.out;
```

### Example ###

```
let rec fact (n : Int) (count : Int) : Int =
    if n == 0 then count
    else fact (n - 1) (count * n)
in
fact 10 1
```

```java
    class Fun1 extends Closure
    {
      Closure x2 = this;
      public void apply ()
      {
        final Closure x3 = (Closure) x2.x;
        out = x3;
      }
    }
    Closure x1 = new Fun1();
    class Fun5 extends Closure
    {
      Closure x4 = this;
      public void apply ()
      {
        final java.lang.Integer x6 = (java.lang.Integer) x4.x;
        class Fun7 extends Closure
        {
          Closure x8 = this;
          public void apply ()
          {
            final java.lang.Integer x9 = (java.lang.Integer) x8.x;
            java.lang.Boolean x11 = x6 == 0;
            java.lang.Integer ifres10;
            if (x11)
            {
              ifres10 = x9;
            }
            else
            {
              java.lang.Integer x14 = x6 - 1;
              Closure x13 = x4;
              x13.x = x14;
              hk.hku.cs.f2j.Next.next = x13;
              Closure c16;
              Closure temp15 = null;
              do
              {
                c16 = hk.hku.cs.f2j.Next.next;
                hk.hku.cs.f2j.Next.next = null;
                c16.apply();
              } while (hk.hku.cs.f2j.Next.next != null);
              temp15 = (Closure) ((Closure) c16).out;
              java.lang.Integer x17 = x9 * x6;
              Closure x12 = temp15;
              x12.x = x17;
              hk.hku.cs.f2j.Next.next = x12;
              java.lang.Integer temp18 = null;
              ifres10 = temp18;
            }
            out = ifres10;
          }
        }
        Closure x7 = new Fun7();
        out = x7;
      }
    }
    Closure x5 = new Fun5();
    Closure x0 = x1;
    x0.x = x5;
    hk.hku.cs.f2j.Next.next = x0;
    Closure temp20 = null;
  
```

## Auto-Unboxing Translation ##

This translation tries to automatically converts boxed `Integer`
object to an primitive `int`, thus reducing the overhead incurred by
Java's autoboxing and auto-unboxing mechanism.

To achieve this, we have another 4 classes, namely `ClosureBoxBox`,
`ClosureBoxInt`, `ClosureIntBox` and `ClosureIntInt` for converting
between `Integer` and `int`, all of which implementing the same
`Closure` interface. The whole unboxing process is fairly easy because
the input and output types of a closure is statically known at
compilation time. For example, when translating closures, if we find
that the input type is `CFInt`, we can safely use primitive operations
to that input.

### Example ###

Factorial function:

```
let rec fact (n : Int) (count : Int) : Int =
    if n == 0 then count
    else fact (n - 1) (count * n)
in
fact
```

Before use unboxing:

```java
public void apply ()
{
  final java.lang.Integer x6 = (java.lang.Integer) x4.x;
  class Fun7 extends Closure
  {
    Closure x8 = this;
    public void apply ()
    {
      final java.lang.Integer x9 = (java.lang.Integer) x8.x;
      java.lang.Boolean x11 = x6 == 0;
      java.lang.Integer ifres10;
      if (x11)
      {
        ifres10 = x9;
      }
      else
      {
        java.lang.Integer x14 = x6 - 1;
        Closure x13 = x4;
        x13.x = x14;
        x13.apply();
        final Closure temp15 = (Closure) x13.out;
        java.lang.Integer x16 = x9 * x6;
        Closure x12 = temp15;
        x12.x = x16;
        x12.apply();
        final java.lang.Integer temp17 = (java.lang.Integer) x12.out;
        ifres10 = temp17;
      }
      out = ifres10;
    }
  }
  Closure x7 = new Fun7();
  out = x7;
}
```

We can see that it uses a lot of `Integers` objects to do primitive
operations, resulting in large performance penalty.

After unboxing:

```java
class ClosureIntBox
{
  ClosureIntBox x4 = this;
  public void apply ()
  {
    final int x6 = (int) x4.x;
    class Fun26 extends ClosureIntInt
    {
      ClosureIntInt x27 = this;
      public void apply ()
      {
        final int x28 = (int) x27.x;
        java.lang.Boolean x38 = x6 == 0;
        int ifres37;
        if (x38)
        {
          ifres37 = x28;
        }
        else
        {
          int x41 = x6 - 1;
          ClosureIntBox x40 = x4;
          x40.x = x41;
          x40.apply();
          final ClosureIntInt temp42 = (ClosureIntInt) x40.out;
          int x43 = x28 * x6;
          ClosureIntInt x39 = temp42;
          x39.x = x43;
          x39.apply();
          final int temp44 = (int) x39.out;
          ifres37 = temp44;
        }
        out = ifres37;
      }
    }
    ClosureIntInt x26 = new Fun26();
    out = x26;
  }
}
```
