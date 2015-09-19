Q.1 what is object?

 Ans:

An entity that has state and behavior is known as an object e.g. chair, bike, marker, pen, table, car etc. It can be physical or logical (tengible and intengible). The example of integible object is banking system.

An object has three characteristics:

state: represents data (value) of an object.
behavior: represents the behavior (functionality) of an object such as deposit, withdraw etc.
identity: Object identity is typically implemented via a unique ID. The value of the ID is not visible to the external user. But,it is used internally by the JVM to identify each object uniquely.
For Example: Pen is an object. Its name is Reynolds, color is white etc. known as its state. It is used to write, so writing is its behavior.

Q.2 what is class?
 
Ans:

A class is a blue print from which individual objects are created.

A sample of a class is given below:

public class Dog{
   String breed;
   int ageC
   String color;

   void barking(){
   }
   
   void hungry(){
   }
   
   void sleeping(){
   }
}
A class can contain any of the following variable types
Local variables: Variables defined inside methods, constructors or blocks are called local variables. The variable will be declared and initialized within the method and the variable will be destroyed when the method has completed.

Instance variables: Instance variables are variables within a class but outside any method. These variables are initialized when the class is instantiated. Instance variables can be accessed from inside any method, constructor or blocks of that particular class.

Class variables: Class variables are variables declared with in a class, outside any method, with the static keyword.

A class can have any number of methods to access the value of various kinds of methods. In the above example, barking(), hungry() and sleeping() are methods.

Below mentioned are some of the important topics that need to be discussed when looking into classes of the Java Language.

Q.3 difference between object and class?

 Ans:

*Class is a blueprint or template from which objects are created.

     *Class is a group of similar objects.

     *Class is a logical entity     

     *Class is declared using class keyword e.g.
    class Student{} 

     * Class is declared once.

    *Class doesn't allocated memory when it is created.

   *There is only one way to define class in java using class keyword.
Object:

   *Object is an instance of a class.

  *Object is a real world entity such as pen, laptop, mobile, bed, keyboard
 , mouse, chair etc.

 *Object is a physical entity.  

 *Object is created through new keyword mainly e.g.
 Student s1=new Student();
 *Object is created many times as per requirement.

 *Object allocates memory when it is created.
*There are many ways to create object in java such as new keyword, 
 newInstance() method,clone() method,factory method and 
 deserialization.

Q.4 difference between primitive and non primitive data types in java?

 Ans:

Primitive datatype: Any data type built-into a programming language is called ‘primitive’ data type. Built-in data types are the basic building blocks of a programming language. It is often possible to combine them to create composite data types.
***There are 8 primitive datatypes in Java:-

 Data Type                         Size                
    int                           32-bit              
    short                         16-bit       
    long                          64-bit                        
    byte                          8-bit                            
    float                         32-bit                          
    double                    64-bit                           
    char                          16-bit                             
    boolean                   1-bit      
*Non primitive datatypes:

             Non-primitive data types are not defined by the programming 
             language.They are sometimes called "reference variables," or 
             "object references,"  
             since they reference a memory location, which stores the data.
             In the Java programming language, non-primitive data types are 
             simply called "objects"because they are created, rather than 
             predefined. While an object may contain any type of data, the 
            information referenced by the object may still be stored as a
             primitive data type.
Example: char[] arr = { 'a', 'b', 'c', 'd' };