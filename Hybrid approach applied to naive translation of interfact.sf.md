Inter-procedural tail call optimization:


```
#!java

abstract class Closure
{
  Object x;
  Object out;
  abstract void apply ()
  ;
  public abstract Closure clone ()
  ;
}

class Next {
	static Closure next = null;
}

public class interfact
{
  static int apply ()
  {
    class Fun3 extends Closure
    {
      Closure x4 = this;
      void apply ()
      {
        Closure x5 = new Closure()
                     {
                       Closure x2 = this;
                       void apply ()
                       {
                         Integer temp7 = (Integer) x4.x;
                         Object ifres6;
                         if (temp7 == 0)
                         {
                            ifres6 = 1;
                            Next.next = null;
                            out = ifres6;
                         }
                         else
                         {
                           Integer temp9 = (Integer) x2.x;
                           Object ifres8 = null;
                           if (temp9 == 0)
                           {
                             //Closure x11 = ((Closure) x2).clone();
                             x4.x = temp7;
                             x4.apply();
                             Closure temp12 = (Closure) x4.out;
                             Closure x10 = temp12;
                             x10.x = 500;
                             //x10.apply();
                             //Integer temp13 = (Integer) x10.out;
                             //ifres8 = x10.out;
                             Next.next = x10;
                           }
                           else
                           {
                             //Closure x15 = ((Closure) x2).clone();
                             x4.x = temp7 - 1;
                             x4.apply();
                             Closure temp16 = (Closure) x4.out;
                             Closure x14 = temp16;
                             x14.x = temp9 - 1;
                             //x14.apply();
                             Closure c;
                             Next.next = x14;
                             while ((c = Next.next) != null) {
                             	c.apply();
                             	out = (Integer) c.out;
                             }
                             
                             Integer temp17 = (Integer) out;
                              ifres8 = temp7 * temp17;
                             out = ifres8;
                           }
                            ifres6 = ifres8;
                         }
                         //out = ifres6;
                       }
                       public Closure clone ()
                       {
                         Closure c = x2.clone();
                         c.x = x2.x;
                         c.apply();
                         return (Closure) c.out;
                       }
                     };
        out = x5;
      }
      public Closure clone ()
      {
        return new Fun3();
      }
    }
    Closure x3 = new Fun3();
    Closure x1 = ((Closure) x3).clone();
    x1.x = 10;
    x1.apply();
    Closure temp18 = (Closure) x1.out;
    Closure x0 = temp18;
    x0.x = 500;
    
    //x0.apply();
    //Integer temp19 = (Integer) x0.out;
    Integer temp19 = null;
    Closure c;
    Next.next = x0;
    while ((c = Next.next) != null) {
    	c.apply();
    	temp19 = (Integer) c.out;
    }
    
    return temp19;
  }
  public static void main (String[] args)
  {
    System.out.println(apply());
  }
}
```