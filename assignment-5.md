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

 1. charAt():-
      
           This function return character  located at the specified index.

 String str = "studytonight";
 
System.out.println(str.charAt(2));

2. equalsIgnoreCase():-

equalsIgnoreCase() determines the equality of two Strings, ignoring thier case (upper or lower case doesn't matters with this fuction ).

String str = "java";

System.out.println(str.equalsIgnoreCase("JAVA"));

3.length():-

length() function returns the number of characters in a String.

String str = "Count me";

System.out.println(str.length());

4.replace():-

replace() method replaces occurances of character with a specified new character.

String str = "Change me";

System.out.println(str.replace('m','M'));

5.toLowerCase():-

toLowerCase() method returns string with all uppercase characters converted to lowercase.

String str = "ABCDEF";

System.out.println(str.toLowerCase());

6.UpperCase():-

This method returns string with all lowercase character changed to uppercase.

String str = "abcdef";

System.out.println(str.toLowerCase());

7.valueOf():-

Overloaded version of valueOf() method is present in String class for all primitive data types and for type Object.

NOTE : valueOf() function is used to convert primitive data types into Strings.

But for objects, valueOf() method calls toString() function.

8.trim():-

This method returns a string from which any leading and trailing whitespaces has been removed.

String str = "   hello  ";

System.out.println(str.trim());

9.endsWith():-

              this function tests if this string ends with the specified suffix.

string str="hello world!';

boolean b;
 
b=str.endswith("rld");
system.out.print(b);








      



       

                 
 
    