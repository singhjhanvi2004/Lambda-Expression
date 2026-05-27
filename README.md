
# Lambda Expression
Lets see what is *Lambda Expression*.

Lambda Expression is an anonymous function.

Introduced in Java 8.

Used to write a concise code for a cleaner and readable program.

Lets See its syntax.

**Syntax**
```
(parameters)->{// multiple statement}
```
It consist of :-

**Parameter List**:-Parameter

**Arrow Token**:- Separate parameters and body

**Body**:-Contain logic to be excecuted.


## Conversion of Function to Lambda Expression
Followings steps sould be followed to convert a Function Lambda Expression:-

- Remove Modifier
- Remove Return type
- Remove Method name
- Place arrow

Example:-
```Java
private void addNumbers(int a, int b)
{
    System.out.println(a+b);
}
```
Converted to:-
```Java
(int a, int b)->{System.out.println(a+b);}
```
This can be further minimized :-

- Removing Datatype
- Removing return keyword
- Removing small brackets if only one parameter is there.

```Java
private void myName(String name)
{
    System.out.println("Hii! My name is Jhanvi.");
}
```
Converted to:-
```Java
(String name)->{System.out.println("Hii! My name is Jhanvi.");}
```
Further Converted to:-
```Java
name -> System.out.println("Hii! My name is Jhanvi.");
```
## Type Of Lambda Expression

Lambda Expression are categorized on the basis of Parameters and Body Structure.

**Basis of Parameters:**

- **Zero Parameter Lambda Expression**:-It consist of Lambda Expression without any Input.

Syntax:-
```Java
()->System.out.println("This is a zero Parameter Lambda Expression.");
```
- **Single Parameter Lambda Expression**:-It take one input.

Syntax:-
```Java
(p)->System.out.println("Parameter one = " + p);
```
- **Multiple Parameter Lambda Expression**:-It take more than one input.

Syntax:-
```Java
(a,b)->System.out.println("Multiple parameters "+ a + b);
```
**Basis of Body Structure:**

- **Expression Body**:- The body contain only Single line code for implementation.The use of curly brackets are optional.

Syntax:-
```Java
a,b -> a+b;
```
**Block Body**:- The body contain Multiple line of implementation. It uses curly brackets and a semicolon after every line.

Syntax:-
```Java
x->{
    int a =5;
    int b =6;
    x = a+b;
    return(x);
}
```


## Functional Interface
It is an Interface that contain only one abstract method.

*Abstract Method*:-An abstract method is a method that do not contain any body.

Functional Interface is a foundation  for using lambda expression and method reference.

**FunctionalInterface Annotation**

It ensure that the Interface contain only one abstract method if multiple method are present then it will throw *"Unexpected @FunctionalInterface Annotation Error"*.

**Types of Functional Interface**

- **Consumer**:- It take only one argument and perform actions like printing.
- **Predicate**:-It take one argument and return boolean.
- **Function**:-It take only one input and return a result, used for transforming data.
- **Supplier**:- It do not take any input and yet return a result.

**Example**:-
```Java
@FunctionalInterface
interface operation{
    int operand(int a, int b);
}

class Main {
    public static void main(String[] args) {
        
       operation add =(a,b)->a+b;
       System.out.println("Sum " + add.operand(10,15));
    }
}
```
## Method Reference
It is used in place of Lambda Expression.

It was introduced in Java 8 and is used to refer to a method without invoking it. It improve the readability of the code and make it more cleaner.

**Example:-**

```Java
import java.util.Arrays;
import java.util.List;
 public class Test{
     
     public static void print(String s)
     {
         System.out.println(s);
     }
     public static void main(String[] args)
     {
         List<String> fruits = Arrays.asList("Apple","Banana","Grapes");
         fruits.forEach(x->print(x));
     }
 }
 ```
 **Using Method Reference:-**
 ```Java
 import java.util.Arrays;
import java.util.List;
 public class Test{
     
     public static void print(String s)
     {
         System.out.println(s);
     }
     public static void main(String[] args)
     {
         List<String> fruits = Arrays.asList("Apple","Banana","Grapes");
         fruits.forEach(Test::print);
     }
 }
 ```
 **Types of Method Reference**

 - **Reference to a Static Method**:-It is used to refer to static method. The above given example is an example of static method reference.
 - **Reference to an Instance Method of a particular object**:- It refers to an instance method of an object.
 ```Java
 import java.util.Arrays;
import java.util.List;
 public class Test{
     
     void print(int n)
     {
         System.out.println(n);
     }
     public static void main(String[] args)
     {
         Test test = new Test();
         List<Integer> numbers = Arrays.asList(1,2,3,4,5,6);
         numbers.forEach(test::print);
     }
 }
 ```
 - **Reference to an Instance Method of an Arbitrary Object**:- It refers to an instance method of any partciular object. Mostly used with stream APIs.
 ```Java
 import java.util.Arrays;
import java.util.List;
 public class Test{
     public static void main(String[] args)
     {
         List<String> name = Arrays.asList("alice","bob","marry");
         name.stream().map(String::toUpperCase).forEach(System.out::println);
     }
 }
 ```
 - **Reference to Constructor**:-It uses constructor reference to create a new object.
## Advantage and disadvantage
| Advantage of Lambda Expression |Disadvantage of Lambda Expression|
| :-------- | :--------|
| - More Concise|Limited Code Readability|
| - Easier to manage|Performance and Memory overhead|
| - Readable|Reduced Readability and Complexity|

