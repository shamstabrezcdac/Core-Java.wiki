Various ways to create Object in Java
there are only 4 ways to create object in Java, those are;
* Using new operator or keyword
* Using clone method of Object class
* Using Object De-serialization
* Using Reflection API

But using reflection way, we can derive multiple ways to create objects in Java

Way 1: Using new operator or keyword

This is very common way to create or instantiate new objects, as shown in the below demo example

((*((*((*((*UsingNewOperatorOrKeyword.java*))*))*))*))
package in.bench.resources.various.ways.to.create.objects;
 
public class UsingNewOperatorOrKeyword {
 
    public static void main(String[] args) {
 
        // Way 1: using new operator or keyword
        UsingNewOperatorOrKeyword object1 = new UsingNewOperatorOrKeyword();
    }
}

**********Way 2: Using clone() method of Object class**********
clone() method of Object class, creates another copy of the same Object with all its details

Method signature 👍 
protected native Object clone() throws CloneNotSupportedException;

UsingCloneMethodOfObjectClass.java
 
For More detail refer
http://www.benchresources.net/various-ways-to-create-object-in-java-4-ways/


 