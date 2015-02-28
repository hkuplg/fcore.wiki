This is the (manually created) code for the Hybrid tail-call optimization of tailfact.sf.

Here we are first doing a simplified version where apply calls are translated only in 2 ways: 
  1) Next.next = closure; or
  2) Loop going through the closure stack

```
#!java

package tailfact;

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

public class TailFact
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
                            ifres6 = x2.x;
                            out = ifres6;
                            //Next.next = null;
                         }
                         else
                         {
                           x4.x = temp7 - 1;
                           //x4.apply();
                           //Closure temp10 = (Closure) x4.out;
                           
                           Closure c;
                           Closure temp10 = null;
                           Next.next = x4;
                           while ((c = Next.next) != null) {
                           	Next.next = null;
                            c.apply();
                            temp10 = (Closure) c.out;
                           }
                           
                           Integer temp11 = (Integer) x2.x;
                           Closure x8 = temp10;
                           x8.x = temp11 * temp7;
                           //x8.apply();
                           //Integer temp12 = (Integer) x8.out;
                           //ifres6 = x8.out;
                           Next.next = x8;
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
    Closure temp13 = (Closure) x1.out;
    Closure x0 = temp13;
    x0.x = 1;

    //x0.apply();
    Closure c;
    Integer temp14 = null;
    Next.next = x0;
    while ((c = Next.next) != null) {
    	Next.next = null;
        c.apply();
        temp14 = (Integer) c.out;
    }

    //Integer temp14 = (Integer) c.out;
    return temp14;
  }
  public static void main (String[] args)
  {
    System.out.println(apply());
  }
}
```
