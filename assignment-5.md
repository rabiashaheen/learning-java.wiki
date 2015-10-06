string class in java:-

                      String is nothing but a sequence of characters, for e.g. “Hello” is a string of 5 characters. In java, string is an immutable object which means it is constant and can cannot be changed once it has been created.

create a string:-

                    string is created in two ways:

1. String literal
2. Using new keyword

1. string literal:-
                   
              In java, Strings can be created like this: Assigning a String literal to a String instance:
    string a="welcome";
    string a="welcome";

2.Using new keyword:-
   
                   As we saw above that when we tried to assign the same string object to two different literals, compiler only created one object and made both of the literals to point the same object. To overcome that approach we can create strings like this:

String a= new String("Welcome");
String b= new String("Welcome");

In this case compiler would create two different object in memory having the same text.
 
 Example:-

 public class string{

 public static void main(string args[]){

       string s =new string "hello";

       system.out.print(s);

}

}

String Methods:-

 *
       

                 
 
    