# Goal of the project #

Allow Java types, objects and methods to be used in our code. 

## Description ##

The compiler that we have been developing generates Java code. In the 
future we want to be able to allow users to invoke java methods and create 
java objects in the compiler. 

This project is about creating some basic infrastructure for allowing this. 
The main challenge is to provide the compiler with the information about the 
Java types for type-checking purposes. Since our compiler is developed in Haskell, 
this information is not easily available. 

Our idea is to create a simple client/server infrastructure where our compiler 
communicates with a JVM program that provides information about JVM types. 

## Changes in our language ##

Allow JVM object creation and method invocations:

We need a few new types of expressions that allows for JVM method calls and object creation: 

e ::= ... | e.m(args) | new J(args)

Here the first type of expressions "e.m(args)" allows for method invocations. The second type of expressions allows for object creation. "J" stands for a JVM type.

## Concrete Examples ##

The idea is to allow programs such as the following:

1) \\(x : java.lang.String) . x.toString()

2) (\\(x : java.lang.String) . x.toString()) (new String())

In 1) "x" is a java String object and we should be able to invoke methods 
(such as toString()) on that object. 

In 2) we apply the first program to a freshly created String. 

## Typing 

Conceptually there should be an environment S tracking Java types
(as well as the usual type (gamma) environment G). 
With such environment, we could then type check the expressions 
as follows:

G, S |- e : T       

G, S |- ei : Ti    (for i = 1 to n)

S |= (T,m,T1,...,Tn)

----------------------------------------------------------- (T-Method)

G; S |- e.m(e1, ..., en)


In T-Method we check the type of e and, for each argument, we also 
check their corresponding type. Then using the S environment we 
check whether calling method m on the (Java) type T with arguments 
of type T1 ... Tn is valid. 
    

G, S |- ei : Ti    (for i = 1 to n)

S |= (J,m,T1,...,Tn)    

--------------------------------------------------------------- (T-New)

G; S, J  |- new J(e1, ..., en)



In T-New we check that J is a valid type in S. For each argument of new, 
we also check their corresponding type. Then using the S environment we 
check whether calling method m on the (Java) type T with arguments 
of type T1 ... Tn is valid. 

## Challenges/Implementation ##

### How to check whether JVM types, methods and method calls are type-safe? ###

We need to have information about JVM types for this. In other words 
we do not have the environment S. One option would 
be create S manually. However this would be quite inflexible. 

Another option would be to have a running JVM while compiling. The idea 
would be that if the compiler would need to query information about JVM 
types, then it could communicate with the JVM to discover type 
information. In effect the running JVM would act as the environment S. 

In terms of implementation a challenge would be to find a portable way to write 
client/server code and which does not require special permissions (for opening 
a port for example). 

## Methodology/Plan ##

1) Learn about the (Java) Reflection API and how it allows users to query 
information about JVM types and methods. 

http://docs.oracle.com/javase/tutorial/reflect/

2) Create a simple Java program that allows for the following queries:

* Check whether a type T is a valid Java type. Example:

> queryType("java.lang.String")

True

> queryType("ATypeThatDoesNotExistOnTheJVM")

False

* Check whether a type T has a constructor with valid type arguments

> queryNew("java.lang.String") // does String support a "new String()"?

True

> queryNew("java.lang.String","java.lang.Integer") // does String support "new String(Integer)" ?  

True

> queryNew("java.lang.String","Person") // does String support "new String(Person)" ?

False  

* Check whether a method call m on a object of type T with arguments of types T1 ... Tn is valid:

> queryMethod("java.lang.String", "toString") // is o.toString() valid (if o of type String) ?

True
 
> queryMethod("java.lang.String", "toString", "Person") // is o.toString(p) (if o of type String and p of type Person) a valid method call?

False

3) Figure out what is a portable and easy way to develop a client/server style program between a Haskell program and a Java program. Possibilities include Sockets and using a file for communication. 

4) Once step 2) and 3) are done. Write a simple Haskell program and adapt the Java program written in 2) to achieve the following:

* Let the Haskell program create some queries for JVM types (like the queries shown in step 2)) and send that to the Java program. The Haskell program should then print the correct result on the Haskell side. 

5) Together with George do the language modifications described above to allow the two new types of expressions (allowing JVM method calls and allowing new object creation).

6) Together with the other project members (Tomas, George and me) figure out how to modify our type-checker so that we generate queries in the type-checker and then use a program similar to the one developed in 4) to communicate with the JVM.

7) Write a few programs illustrating the Interoperability capabilities. I suggest looking at fractal algorithms (which are also tail recursive):

[Tail Recursive Fractal Algorithms in Haskell](http://gregheartsfield.com/fractal-hs/)

## Run TypeServer on Dalvik VM ##

1) Compile Java source code to .class bytecode

`javac Hello.java`

2) Use `dx.bat` in SDK to convert it to .dex bytecode

`dx --dex --output=Hello.dex Hello.class`

3) Copy .dex file to the VM

`adb push Hello.dex /sdcard/Hello.dex`

4) Run

`dalvikvm -cp Hello.dex Hello`

## Fractals example in our source language ##


The source code

```
let rec maxIter : Int = 127
and mandelbrot (c : hk.hku.cs.f2j.Complex) (z : hk.hku.cs.f2j.Complex) (i : Int) : Int =
        if i > maxIter then 0
        else {
            let zz = z.sqr().add(c) in
            if zz.magnitude() > java.lang.Double.valueOf("2") then i
            else mandelbrot c zz (i + 1)
        }
and ship (c : hk.hku.cs.f2j.Complex) (z : hk.hku.cs.f2j.Complex) (i : Int) : Int =
        if i > maxIter then 0
        else {
            let zz = z.abs().sqr().add(c) in
            if zz.magnitude() > java.lang.Double.valueOf("2") then i
            else ship c zz (i + 1)
        }
and colorOf (func : hk.hku.cs.f2j.Complex -> hk.hku.cs.f2j.Complex -> Int -> Int) (x : Int) (y : Int) : java.awt.Color =
        let t = func hk.hku.cs.f2j.PlotWindow.toComplex(x, y) hk.hku.cs.f2j.Complex.ZERO 0 in
        if t > maxIter then new java.awt.Color(255, 255, 255)
        else new java.awt.Color(t * 2, t, t)
and setColor (x : Int) (y : Int) (c : java.awt.Color) : Int =
         hk.hku.cs.f2j.PlotWindow.setRGBColor(x, y, c)
and draw (func : hk.hku.cs.f2j.Complex -> hk.hku.cs.f2j.Complex -> Int -> Int) (x : Int) (y : Int) (dummy : Int) : Int =
        if x == 600 then 0
        else if y == 600 then draw func (x + 1) 0 0
        else draw func x (y + 1) (setColor x y (colorOf func x y))
in {
    hk.hku.cs.f2j.PlotWindow.create(-190, 130, 70, -130);
    draw mandelbrot 0 0 0;
    --hk.hku.cs.f2j.PlotWindow.create(-180, 2, -170, -8);
    --draw ship 0 0 0;
    true
}
```


It needs support of these two Java classes


```
package hk.hku.cs.f2j;

public class Complex {
    public static Complex ZERO = new Complex(0, 0);

    private double x, y;

    public Complex(double x, double y) {
        this.x = x;
        this.y = y;
    }

    public Complex add(Complex a) {
        return new Complex(x + a.x, y + a.y);
    }

    public Complex multiply(Complex a) {
        return new Complex(x * a.x - y * a.y, y * a.x + x * a.y);
    }

    public Complex sqr() {
        return multiply(this);
    }

    public double magnitude() {
        return Math.sqrt(x * x + y * y);
    }

    public Complex abs() {
        return new Complex(Math.abs(x), Math.abs(y));
    }
}
```


```
package hk.hku.cs.f2j;

import javax.swing.JFrame;

import java.awt.Graphics;
import java.awt.Color;
import java.awt.image.BufferedImage;

public class PlotWindow extends JFrame
{
    static final int SIZE = 600;
    BufferedImage bufferedImage = new BufferedImage(SIZE, SIZE, BufferedImage.TYPE_INT_RGB);
    static PlotWindow plotWindow;
    static double lx, rx, ty, by;

    private PlotWindow(int lx, int ty, int rx, int by)
    {
        PlotWindow.lx = (double)lx / 100;
        PlotWindow.ty = (double)ty / 100;
        PlotWindow.rx = (double)rx / 100;
        PlotWindow.by = (double)by / 100;
        setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        setSize(SIZE, SIZE);
        setVisible(true);
    }

    public void paint(Graphics g)
    {
        super.paint(g);
        g.drawImage(bufferedImage, 0, 0, null);
    }

    public static void create(int lx, int ty, int rx, int by)
    {
        plotWindow = new PlotWindow(lx, ty, rx, by);
    }

    public static int setRGBColor(int x, int y, Color c)
    {
        plotWindow.setRGBColor(x, y, c.getRGB());
        return 0;
    }

    void setRGBColor(int x, int y, int c)
    {
        bufferedImage.setRGB(x, y, c);
        if (x == SIZE - 1 && y == SIZE - 1)
            repaint();
    }

    public static Complex toComplex(int x, int y) 
    {
        double xscale = (double)x / SIZE, yscale = (double)y / SIZE;
        return new Complex(xscale * (rx-lx) + lx, yscale * (ty-by) + by);
    }
}
```