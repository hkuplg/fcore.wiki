# Specialised id #
example1 :: (Int -> Int) -> Int -> Int

in code example1 = FLam (FFun (PFInt) (PFInt)) (\x -> FVar x)

translates to

```
class MyClosure extends Closure
{
  void apply ()
  {
    Closure x0 = new Closure()
                 {
                   Closure x1 = this;
                   void apply ()
                   {
                     out = x1.x;
                   }
                 };
    out = x0;
  }
}
```

should be

```
class MyClosure extends Closure
{
  void apply ()
  {
      ClosureIntInt x0 = new ClosureIntInt()
                   {
        ClosureIntInt x1 = this;
                     void apply ()
                     {
                       out = x1.x;
                     }
                   };
      out = x0;
  }
}
```

# Generic id #
app :: forall a b . (a -> b) -> a -> b

in code
app = FBLam (\b -> FBLam (\a -> FLam (FFun (FTVar a) (FTVar b)) (\x -> FVar x)))

f :: Int -> Int

in code (e.g.)
f = FTApp idF PFInt

example2 = app Int Int f

in code
FApp (FTApp (FTApp app PFInt) PFInt) f

translates to

```
class MyClosure extends Closure
{
  void apply ()
  {
    Closure x3 = new Closure()
                 {
                   Closure x4 = this;
                   void apply ()
                   {
                     out = x4.x;
                   }
                 };
    Closure x6 = new Closure()
                 {
                   Closure x7 = this;
                   void apply ()
                   {
                     out = x7.x;
                   }
                 };
    Closure x0 = (Closure) x3;
    x0.x = x6;
    x0.apply();
    out = x0.out;
  }
}
```

should be

```
class MyClosure extends Closure
{
  void apply ()
  {
        Closure x3 = new Closure()
            {
              Closure x4 = this;
              void apply ()
              {
                out = x4.x;
              }
            };
            
            final ClosureIntInt x2f = new ClosureIntInt()
            {
              ClosureIntInt x3 = this;
              void apply () {
                out = x3.x;
              }
            };
      Closure x2adapter = new Closure()
                  {
                    void apply ()
                    {
                    x2f.x = (Integer) x;
                    x2f.apply();
                      out = x2f.out;
                    }
                  };
      Closure x0 = (Closure) x3;
      x0.x = x2adapter;
      x0.apply();
      out = x0.out;
    }
  }
}
```

## With constant function ##
f = FLam (FFun PFInt PFInt) (\x -> FLit 2)

example2 = FApp (FTApp (FTApp app PFInt) PFInt) f

translates to

```
class MyClosure extends Closure
{
  void apply ()
  {
    Closure x3 = new Closure()
                 {
                   Closure x4 = this;
                   void apply ()
                   {
                     out = x4.x;
                   }
                 };
    Closure x5 = new Closure()
                 {
                   Closure x6 = this;
                   void apply ()
                   {
                     out = 2;
                   }
                 };
    Closure x0 = (Closure) x3;
    x0.x = x5;
    x0.apply();
    out = x0.out;
  }
}
```

should be

```
class MyClosure extends Closure
{
  void apply ()
  {
    Closure x3 = new Closure()
                 {
                   Closure x4 = this;
                   void apply ()
                   {
                     out = x4.x;
                   }
                 };
    ClosureIntInt x5f = new ClosureIntInt()
                 {
                   ClosureIntInt x6f = this;
                   void apply ()
                   {
                     out = 2;
                   }
                 };
      Closure x5adapter = new Closure()
                  {
                    void apply ()
                    {
                    x5f = (Integer) x;
                    x5f.apply();
                      out = x5f.out;
                    }
                  };

    Closure x0 = (Closure) x3;
    x0.x = x5adapter;
    x0.apply();
    out = x0.out;
  }
}
```