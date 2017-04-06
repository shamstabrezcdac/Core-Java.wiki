let us try to understand the what all a class contains in OOPS or in specific Java;  


A class consists of member variables (fields) and behavior (methods or functions)

Student.java  

package in.bench.resources.key.terms.in.java;
 
public class Student {
 
    // member variables or fields
    int studentRollNo;
    String studentName;
    int studentAge;
 
    // instance method of a class
    public void getStudentResult() {
        // method definition goes here
    }
}

Declaration:

* So when a member variables is declared without any value associated with it OR
* When method is just declared (method prototype with no body & ending with semi-colon(;))
* Then, it is simply referred as declaration
* Example: interface and abstract methods inside abstract class
Note: all methods inside interface are abstract till Java 7 version

