# Java Fundamentals
## Declarations and Access Controls :-
* Java’s access specifiers are public, private, and protected.
* When a member of a class is modified by the public specifier, then that member can be accessed by any other code.
* When a member of a class is specified as private, then that member can only be accessed by other members of its class.
* That's why main() has always been preceded by the public specifier. It is called by code that is outside the program—that is, by the Java run-time system.
* When no access specifier is used, then by default the member of a class is public within its own package, but cannot be accessed outside of its package.
### static
When a member is declared static, it can be accessed before any objects of its class are created, and without reference to any object. You can declare
both methods and variables to be static. The most common example of a static member is main(). main() is declared as static because it must be called before any objects exist.
Instance variables declared as static are, essentially, global variables. When objects of its class are declared, no copy of a static variable is made. Instead, all instances of the class share the same static variable.  

Methods declared as static have several restrictions:
* They can only call other static methods.
* They must only access static data.
* They cannot refer to this or super in any way.  

If you need to do computation in order to initialize your static variables, you can declare a
static block that gets executed exactly once, when the class is first loaded.

### final
Introducing final
A variable can be declared as final. Doing so prevents its contents from being modified.
This means that you must initialize a final variable when it is declared. For example:  

final int FILE_NEW = 1;
final int FILE_OPEN = 2;
final int FILE_SAVE = 3;
final int FILE_SAVEAS = 4;
final int FILE_QUIT = 5;  

Subsequent parts of your program can now use FILE_OPEN, etc., as if they were constants, without fear that a value has been changed. It is a common coding convention to choose all uppercase identifiers for final variables. Variables declared as final do not occupy memory on a per-instance basis. Thus, a final variable is essentially a constant. The keyword final can also be applied to methods, but its meaning is substantially different than when it is applied to variables.

## Declare Classes 

## Nested and Inner Classes
It is possible to define a class within another class; such classes are known as nested classes. The scope of a nested class is bounded by the scope of its enclosing class. Thus, if class B is defined within class A, then B does not exist independently of A. A nested class has access to the members, including private members, of the class in which it is nested. However, the enclosing class does not have access to the members of the nested class. A nested class that is declared directly within its enclosing class scope is a member of its enclosing class. It is also possible to declare a nested class that is local to a block.

### types
* A static nested class is one that has the static modifier applied. Because it is static, it must access the members of its enclosing class through an object. That is, it cannot refer to members of its enclosing class directly. Because of this restriction, static nested classes are seldom used.
* The most important type of nested class is the inner class. An inner class is a non-static nested class. It has access to all of the variables and methods of its outer class and may refer to them directly in the same way that other non-static members of the outer class do.

## Declare Interfaces
Using the keyword interface, you can fully abstract a class’ interface from its implementation.
That is, using interface, you can specify what a class must do, but not how it does it. Interfaces
are syntactically similar to classes, but they lack instance variables, and their methods are
declared without any body. In practice, this means that you can define interfaces that don’t
make assumptions about how they are implemented. Once it is defined, any number of
classes can implement an interface.
* When you implement an interface method, it must be declared as public.
* If a class includes an interface but does not fully implement the methods defined by that
interface, then that class must be declared as abstract. For example:
abstract class Incomplete implements Callback {
```
int a, b;
void show() {
System.out.println(a + " " + b);
}
// ...
}
```
* An interface can be declared a member of a class or another interface. Such an interface is
called a member interface or a nested interface. A nested interface can be declared as public,
private, or protected. This differs from a top-level interface, which must either be declared
as public or use the default access level, as previously described. When a nested interface is
used outside of its enclosing scope, it must be qualified by the name of the class or interface
of which it is a member. Thus, outside of the class or interface in which a nested interface is
declared, its name must be fully qualified.

* You can use interfaces to import shared constants into multiple classes by simply declaring
an interface that contains variables that are initialized to the desired values. When you
include that interface in a class (that is, when you “implement” the interface), all of those
variable names will be in scope as constants. (This is similar to using a header file in C/C++
to create a large number of #defined constants or const declarations.)
* One interface can inherit another by use of the keyword extends. The syntax is the same as for inheriting classes.
* Interface inside Interface 👍  (Remember inner Interface inside outer Interface can only be public, if not it will give COMPILE TIME ERROR)
```
import java.util.*;
interface Test {
    interface Yes {
        void show();
    }
}
 
class Testing implements Test.Yes {
    public void show()
    {
        System.out.println("show method of interface");
    }
}
 
class A {
    public static void main(String[] args)
    {
        Test.Yes obj;
        Testing t = new Testing();
        obj = t;
        obj.show();
    }
}
```
* Interface inside Class :
```
import java.util.*;
 
class Test {
    protected interface Yes {
        void show();
    }
}
 
class Testing implements Test.Yes {
    public void show()
    {
        System.out.println("show method of interface");
    }
}
 
// Driver Class
class A {
    // main function
    public static void main(String[] args)
    {
        Test.Yes obj;
        Testing t = new Testing();
        obj = t;
        obj.show();
    }
}
```




## Declare Class Members
## Constructors, Deconstructors
* A constructor initializes an object immediately upon creation. It has the same name as the
class in which it resides and is syntactically similar to a method. Once defined, the constructor
is automatically called immediately after the object is created, before the new operator completes.
* The destructor is the opposite of the constructor. The constructor is used to initialize objects while the destructor is used to delete or destroy the object that releases the resource occupied by the object.
* there is no concept of destructor in Java. In place of the destructor, Java provides the garbage collector that works the same as the destructor. The garbage collector is a program (thread) that runs on the JVM. It automatically deletes the unused objects (objects that are no longer used) and free-up the memory.
* It is noted that when the garbage collector destroys the object, the JRE calls the finalize() method to close the connections such as database and network connection.
* the main issue is that sometimes the developer needs immediate access to memory management.
* The Java Object class provides the finalize() method that works the same as the destructor. The syntax of the finalize() method is as follows:
```
protected void finalize throws Throwable()  
{  
//resources to be close  
}
```
* It is not a destructor but it provides extra security. It ensures the use of external resources like closing the file, etc. before shutting down the program. We can call it by using the method itself or invoking the method System.runFinalizersOnExit(true).
* It is a protected method of the Object class that is defined in the java.lang package.
* It can be called only once.
* We need to call the finalize() method explicitly if we want to override the method.
* The gc() is a method of JVM executed by the Garbage Collector. It invokes when the heap memory is full and requires more memory for new arriving objects.
* Except for the unchecked exceptions, the JVM ignores all the exceptions that occur by the finalize() method.

## Initialization Blocks
the initializer block is used to declare/initialize the common part of various constructors of a class. The initializer block contains the code that is always executed whenever an instance is created and it runs each time when an object of the class is created.
here are 3 areas where we can use the initializer blocks:
* Constructors
* Methods
* Blocks
If we want to execute some code once for all objects of a class then we will be using [Static Block in Java]

## Arrays, Enums
* an important point can be made about arrays: they are implemented as
objects. Because of this, there is a special array attribute that you will want to take advantage
of. Specifically, the size of an array—that is, the number of elements that an array can hold—is
found in its length instance variable. All arrays have this variable, and it will always hold the
size of the array.
* An enum is a special "class" that represents a group of constants (unchangeable variables, like final variables). To create an enum, use the enum keyword (instead of class or interface), and separate the constants with a comma. Note that they should be in uppercase letters
```
enum Level {
  LOW,
  MEDIUM,
  HIGH
}
```
You can access enum constants with the dot syntax:
```
Level myVar = Level.MEDIUM;
```


## Naming Conventions
<html>
<body>
<!--StartFragment--><p style="color: rgb(51, 51, 51); font-family: inter-regular, system-ui, -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, &quot;Helvetica Neue&quot;, Helvetica, Arial, sans-serif; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: justify; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">The following table shows the popular conventions used for the different identifiers.</p>

Identifiers Type | Naming Rules | Examples
-- | -- | --
Class | It should start with the uppercase letter.It should be a noun such as Color, Button, System, Thread, etc.Use appropriate words, instead of acronyms. | public class Employee{//code snippet}
Interface | It should start with the uppercase letter.It should be an adjective such as Runnable, Remote, ActionListener.Use appropriate words, instead of acronyms. | interface Printable{//code snippet}
Method | It should start with lowercase letter.It should be a verb such as main(), print(), println().If the name contains multiple words, start it with a lowercase letter followed by an uppercase letter such as actionPerformed(). | class Employee{// methodvoid draw(){//code snippet}}
Variable | It should start with a lowercase letter such as id, name.It should not start with the special characters like & (ampersand), $ (dollar), _ (underscore).If the name contains multiple words, start it with the lowercase letter followed by an uppercase letter such as firstName, lastName.Avoid using one-character variables such as x, y, z. | class Employee{// variableint id;//code snippet}
Package | It should be a lowercase letter such as java, lang.If the name contains multiple words, it should be separated by dots (.) such as java.util, java.lang. | //packagepackage com.javatpoint;class Employee{//code snippet}
Constant | It should be in uppercase letters such as RED, YELLOW.If the name contains multiple words, it should be separated by an underscore(_) such as MAX_PRIORITY.It may contain digits but not as the first letter. | class Employee{//constantstatic final int MIN_AGE = 18;//code snippet}

<h2 class="h2" style="line-height: 1.3em; font-family: erdana, helvetica, arial, sans-serif; color: rgb(97, 11, 56); font-weight: 400; font-size: 25px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: justify; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">CamelCase in Java naming conventions</h2><p style="color: rgb(51, 51, 51); font-family: inter-regular, system-ui, -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, &quot;Helvetica Neue&quot;, Helvetica, Arial, sans-serif; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: justify; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Java follows camel-case syntax for naming the class, interface, method, and variable.</p><p style="color: rgb(51, 51, 51); font-family: inter-regular, system-ui, -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, &quot;Helvetica Neue&quot;, Helvetica, Arial, sans-serif; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: justify; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">If the name is combined with two words, the second word will start with uppercase letter always such as actionPerformed(), firstName, ActionEvent, ActionListener, etc.</p><!--EndFragment-->
</body>
</html>



# OOPs
## Encapsulation
Encapsulation in Java is a process of wrapping code and data together into a single unit, for example, a capsule which is mixed of several medicines.
encapsulation in java
We can create a fully encapsulated class in Java by making all the data members of the class private. Now we can use setter and getter methods to set and get the data in it.
It provides you the control over the data. Suppose you want to set the value of id which should be greater than 100 only, you can write the logic inside the setter method. You can write the logic not to store the negative numbers in the setter methods.
It is a way to achieve data hiding in Java because other class will not be able to access the data through the private data members.
The Java Bean class is the example of a fully encapsulated class.

## Inheritance
* Although a subclass includes all of the members of its superclass, it cannot access those members of the superclass that have been declared as private.
* A reference variable of a superclass can be assigned a reference to any subclass derived from that superclass.
* A subclass can call a constructor defined by its superclass by use of the following form of super:  
super(arg-list);  
Here, arg-list specifies any arguments needed by the constructor in the superclass. super()must always be the first statement executed inside a subclass’ constructor.
* When a subclass calls super(), it is calling the constructor of its immediate superclass. Thus, super( ) always refers to the superclass immediately above the calling class. This is true even in a multileveled hierarchy. Also, super() must always be the first statement executed inside a subclass constructor.
* The second form of super acts somewhat like this, except that it always refers to the superclass of the subclass in which it is used. This usage has the following general form:  
super.member  
Here, member can be either a method or an instance variable. This second form of super is most applicable to situations in which member names of a subclass hide members by the same name in the superclass.
* When a class hierarchy is created, in what order are the constructors for the classes that make up the hierarchy called? For example, given a subclass called B and a superclass called A, is A’s constructor called before B’s, or vice versa? The answer is that in a class hierarchy, constructors are called in order of derivation, from superclass to subclass. Further, since super( ) must be the first statement executed in a subclass’ constructor, this order is the same whether or not super() is used. If super() is not used, then the default or parameterless constructor of each superclass will be executed.
* In a class hierarchy, when a method in a subclass has the same name and type signature as a method in its superclass, then the method in the subclass is said to override the method in the superclass. When an overridden method is called from within a subclass, it will always refer to the version of that method defined by the subclass. The version of the method defined
by the superclass will be hidden.
* There are situations in which you will want to define a superclass that declares the structure
of a given abstraction without providing a complete implementation of every method. That
is, sometimes you will want to create a superclass that only defines a generalized form that
will be shared by all of its subclasses, leaving it to each subclass to fill in the details. Such a
class determines the nature of the methods that the subclasses must implement. One way
this situation can occur is when a superclass is unable to create a meaningful implementation
for a method.
* The keyword final has three uses. First, it can be used to create the equivalent of a named
constant. This use was described in the preceding chapter. The other two uses of final apply
to inheritance.
1. Using final to Prevent Overriding
2. Using final to Prevent Inheritance



## Polymorphism
* Method overriding forms the basis for one of Java’s most powerful concepts: dynamic method dispatch. Dynamic method dispatch is the mechanism by which a call to an overridden method is resolved at run time, rather than compile time. Dynamic method dispatch is important because this is how Java implements run-time polymorphism.



## Overriding/Overloading
### Overriding
* when a method in a subclass has the same name and type signature as
a method in its superclass, then the method in the subclass is said to override the method in
the superclass.
* When an overridden method is called from within a subclass, it will always
refer to the version of that method defined by the subclass. The version of the method defined
by the superclass will be hidden.
* If you wish to access the superclass version of an overridden method, you can do so by
using super.
```
class B extends A {
int k;
B(int a, int b, int c) {
super(a, b);
k = c;
}
void show() {
**super.show();** // this calls A's show()
System.out.println("k: " + k);
}
}
```
## Overloading
* Method overriding occurs only when the names and the type signatures of the two
methods are identical. If they are not, then the two methods are simply overloaded.
```
class A {
int i, j;
A(int a, int b) {
i = a;
j = b;
}
// display i and j
void show() {
System.out.println("i and j: " + i + " " + j);
}
}
// Create a subclass by extending class A.
class B extends A {
int k;
B(int a, int b, int c) {
super(a, b);
k = c;
}
// overload show()
void show(String msg) {
System.out.println(msg + k);
}
}
class Override {
public static void main(String args[]) {
B subOb = new B(1, 2, 3);
**subOb.show("This is k: ");** // this calls show() in B
**subOb.show();** // this calls show() in A
}
}
```
### Dynamic method dispatch
Method overriding forms the basis for one of Java’s most
powerful concepts: dynamic method dispatch. Dynamic method dispatch is the mechanism
by which a call to an overridden method is resolved at run time, rather than compile time.
Dynamic method dispatch is important because this is how Java implements run-time
polymorphism.

# Operators
## Instanceof
* The java instanceof operator is used to test whether the object is an instance of the specified type (class or subclass or interface).
* The instanceof in java is also known as type comparison operator because it compares the instance with type. It returns either true or false. If we apply the instanceof operator with any variable that has null value, it returns false.  

## Logical and Conditional
* And (&&) :- only return true when both values are true.
* Or (||) :- only return false when both value are false.
* ternary :- The meaning of ternary is composed of three parts. The ternary operator (? :) consists of three operands. It is used to evaluate Boolean expressions. The operator decides which value will be assigned to the variable. It is the only conditional operator that accepts three operands. It can be used instead of the if-else statement.
```
variable = (condition) ? expression1 : expression2
```

## Arithmetic
these include +,-,*,/,%

## Operator Precedence Table
<html>
<body>
<!--StartFragment-->

Precedence | Operator | Type | Associativity
-- | -- | -- | --
15 | ()[]· | ParenthesesArray subscriptMember selection | Left to Right
14 | ++-- | Unary post-incrementUnary post-decrement | Left to Right
13 | ++--+-!~( type ) | Unary pre-incrementUnary pre-decrementUnary plusUnary minusUnary logical negationUnary bitwise complementUnary type cast | Right to left
12 | */% | MultiplicationDivisionModulus | Left to right
11 | +- | AdditionSubtraction | Left to right
10 | <<>>>>> | Bitwise left shiftBitwise right shift with sign extensionBitwise right shift with zero extension | Left to right
9 | <<=>>=instanceof | Relational less thanRelational less than or equalRelational greater thanRelational greater than or equalType comparison (objects only) | Left to right
8 | ==!= | Relational is equal toRelational is not equal to | Left to right
7 | & | Bitwise AND | Left to right
6 | ^ | Bitwise exclusive OR | Left to right
5 | \| | Bitwise inclusive OR | Left to right
4 | && | Logical AND | Left to right
3 | \|\| | Logical OR | Left to right
2 | ? : | Ternary conditional | Right to left
1 | =+=-=*=/=%= | AssignmentAddition assignmentSubtraction assignmentMultiplication assignmentDivision assignmentModulus assignment | Right to left

<p style="color: rgb(0, 0, 0); font-family: &quot;Times New Roman&quot;; font-size: medium; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><i>Larger number means higher precedence</i>.</p><!--EndFragment-->
</body>
</html>


# Control Flow Statements
## For Loop
```
for(initialization, condition, increment/decrement) {    
//block of statements    
}    
```
## Enhanced For Loop
for each loop
```
for(data_type var : array_name/collection_name){    
//statements    
}
```
## While Loop
```
while(condition){    
//looping statements    
}
```
## Switch
```
switch (expression){  
    case value1:  
     statement1;  
     break;  
    .  
    .  
    .  
    case valueN:  
     statementN;  
     break;  
    default:  
     default statement;  
}  
```
## Do Loop
```
do     
{    
//statements    
} while (condition); 
```

## Continue/Break
### break
The break statement in java is used to terminate from the loop immediately. When a break statement is encountered inside a loop, the loop iteration stops there, and control returns from the loop immediately to the first statement after the loop. Basically, break statements are used in situations when we are not sure about the actual number of iteration for the loop, or we want to terminate the loop based on some condition.
Labelled/Unlabelled Statements.
### continue
The continue statement in Java is used to skip the current iteration of a loop. We can use continue statement inside any types of loops such as for, while, and do-while loop. Basically continue statements are used in the situations when we want to continue the loop but do not want the remaining statement after the continue statement.


# Exceptions
Although the default exception handler provided by the Java run-time system is useful for
debugging, you will usually want to handle an exception yourself. Doing so provides two
benefits. First, it allows you to fix the error. Second, it prevents the program from automatically
terminating. Most users would be confused (to say the least) if your program stopped running and printed a stack trace whenever an error occurred! Fortunately, it is quite easy
to prevent this.

## Using Try-Catch and Try-with-Resource
To guard against and handle a run-time error, simply enclose the code that you want
to monitor inside a try block. Immediately following the try block, include a catch clause
that specifies the exception type that you wish to catch.
```
class Exc2 {
public static void main(String args[]) {
int d, a;
try { // monitor a block of code.
d = 0;
a = 42 / d;
System.out.println("This will not be printed.");
} catch (ArithmeticException e) { // catch divide-by-zero error
System.out.println("Division by zero.");
}
System.out.println("After catch statement.");
}
}
```
```
This program generates the following output:
Division by zero.
After catch statement.
```
* The goal of most well-constructed catch clauses should be to resolve the exceptional
condition and then continue on as if the error had never happened.
* Throwable overrides the toString() method (defined by Object) so that it returns a string
containing a description of the exception. You can display this description in a println( )
statement by simply passing the exception as an argument. For example, the catch block
in the preceding program can be rewritten like this:
```
catch (ArithmeticException e) {
System.out.println("Exception: " + e);
a = 0; // set a to zero and continue
}
```
output :
```
Exception: java.lang.ArithmeticException: / by zero
```
* In some cases, more than one exception could be raised by a single piece of code. To handle
this type of situation, you can specify two or more catch clauses, each catching a different
type of exception.
## throw
it is possible for your program to throw an exception explicitly, using the throw
statement. The general form of throw is shown here:
```
throw ThrowableInstance;
```
Here, ThrowableInstance must be an object of type Throwable or a subclass of Throwable.
Primitive types, such as int or char, as well as non-Throwable classes, such as String and
Object, cannot be used as exceptions.
* There are two ways you can obtain a Throwable object:
1. using a parameter in a catch clause.
2. or creating one with the new operator.
* The flow of execution stops immediately after the throw statement; any subsequent
statements are not executed. The nearest enclosing try block is inspected to see if it has a
catch statement that matches the type of exception. If it does find a match, control is
transferred to that statement. If not, then the next enclosing try statement is inspected, and
so on. If no matching catch is found, then the default exception handler halts the program
and prints the stack trace.
```
// Demonstrate throw.
class ThrowDemo {
static void demoproc() {
try {
throw new NullPointerException("demo");
} catch(NullPointerException e) {
System.out.println("Caught inside demoproc.");
throw e; // rethrow the exception
}
}
public static void main(String args[]) {
try {
demoproc();
} catch(NullPointerException e) {
System.out.println("Recaught: " + e);
}
}
}
```
output:
```
Caught inside demoproc.
Recaught: java.lang.NullPointerException: demo
```
The program also illustrates how to create one of Java’s standard exception objects. Pay
close attention to this line:
```
throw new NullPointerException("demo");
```
## throws
* If a method is capable of causing an exception that it does not handle, it must specify this
behavior so that callers of the method can guard themselves against that exception. You do
this by including a throws clause in the method’s declaration.
* Athrows clause lists the types
of exceptions that a method might throw. This is necessary for all exceptions, except those of type Error or RuntimeException, or any of their subclasses. All other exceptions that a method
can throw must be declared in the throws clause. If they are not, a compile-time error will result.
This is the general form of a method declaration that includes a throws clause:
```
type method-name(parameter-list) throws exception-list
{
// body of method
}
```

## Finally
When exceptions are thrown, execution in a method takes a rather abrupt, nonlinear path
that alters the normal flow through the method. Depending upon how the method is coded,
it is even possible for an exception to cause the method to return prematurely. This could
be a problem in some methods. For example, if a method opens a file upon entry and
closes it upon exit, then you will not want the code that closes the file to be bypassed
by the exception-handling mechanism. The finally keyword is designed to address this
contingency.
* finally creates a block of code that will be executed after a try/catch block has
completed and before the code following the try/catch block. The finally block will
execute whether or not an exception is thrown. If an exception is thrown, the finally
block will execute even if no catch statement matches the exception.
* This can be useful for closing file handles and freeing up any other resources that
might have been allocated at the beginning of a method with the intent of disposing of them
before returning.
* The finally clause is optional. However, each try statement requires at
least one catch or a finally clause.
* If the try statement executes normally, without error. then also the finally block is executed.

## Exception Hierarchy
![download](https://user-images.githubusercontent.com/79684954/215726501-050f1ce2-7bea-4ef0-aa86-88e692dd4e31.png)

## Creating a custom Exception
Exception defines four constructors.
1. Exception()
2. Exception(String msg)
The first form creates an exception that has no description. The second form lets you specify
a description of the exception.
* Although specifying a description when an exception is created is often useful, sometimes
it is better to override toString( ). Here’s why: The version of toString( ) defined by Throwable
(and inherited by Exception) first displays the name of the exception followed by a colon, which
is then followed by your description.
* The following example declares a new subclass of Exception and then uses that subclass
to signal an error condition in a method. It overrides the toString( ) method, allowing a
carefully tailored description of the exception to be displayed.
```
// This program creates a custom exception type.
class MyException extends Exception {
private int detail;
MyException(int a) {
detail = a;
}
public String toString() {
return "MyException[" + detail + "]";
}
}
class ExceptionDemo {
static void compute(int a) throws MyException {
System.out.println("Called compute(" + a + ")");
if(a > 10)
throw new MyException(a);
System.out.println("Normal exit");
}
public static void main(String args[]) {
try {
compute(1);
compute(20);
} catch (MyException e) {
System.out.println("Caught " + e);
}
}
}
```
Output :
```
Called compute(1)
Normal exit
Called compute(20)
Caught MyException[20]
```
## Chained Exceptions:
The chained exception feature allows you to associate another exception
with an exception. This second exception describes the cause of the first exception. For example,
imagine a situation in which a method throws an ArithmeticException because of an attempt
to divide by zero. However, the actual cause of the problem was that an I/O error occurred,
which caused the divisor to be set improperly.
* To allow chained exceptions, two constructors and two methods were added to Throwable.
The constructors are shown here:  
Throwable(Throwable causeExc)  
Throwable(String msg, Throwable causeExc)  
The chained exception methods added to Throwable are getCause( ) and initCause( ).
* These methods are shown in Table 10-3 and are repeated here for the sake of discussion.  
Throwable getCause( )
Throwable initCause(Throwable causeExc)  
* The getCause( ) method returns the exception that underlies the current exception. If there
is no underlying exception, null is returned. The initCause( ) method associates causeExc with
the invoking exception and returns a reference to the exception.


# Strings
## String Constructors, StringBuilder and StringBuffer.
* To create a String initialized by an array
of characters, use the constructor shown here:
String(char chars[ ])
* The contents of the array are copied whenever you create a String object from an array. If you
modify the contents of the array after you have created the string, the String will be unchanged.
* 
## Special String Operations
These operations
include the automatic creation of new String instances from string literals, concatenation of
multiple String objects by use of the + operator, and the conversion of other data types to a
string representation. There are explicit methods available to perform all of these functions,
but Java does them automatically as a convenience for the programmer and to add clarity.
* String Concatenation: In general, Java does not allow operators to be applied to String objects. The one exception
to this rule is the + operator, which concatenates two strings, producing a String object as the result.
* When Java converts data into its string representation during concatenation, it does so by
calling one of the overloaded versions of the string conversion method valueOf( ) defined
by String. valueOf() is overloaded for all the simple types and for type Object. For the simple
types, valueOf() returns a string that contains the human-readable equivalent of the value
with which it is called.
## Character Extraction
* charAt() : To extract a single character from a String, you can refer directly to an individual character
via the charAt() method. It has this general form: ```char charAt(int where)```
* getChars() : If you need to extract more than one character at a time, you can use the getChars( ) method. It has this general form:
```
void getChars(int sourceStart, int sourceEnd, char target[ ], int targetStart)
```
* toCharArray( ) : If you want to convert all the characters in a String object into a character array, the easiest way is to call toCharArray( ). It returns an array of characters for the entire string. It has this
general form:
```
char[ ] toCharArray( )
```
## String Comparison
* To compare two strings for equality, use equals( ). It has this general form: ```boolean equals(Object str)```
* To perform a comparison that ignores case differences, call equalsIgnoreCase( ). When it compares two strings, it considers A-Z to be the same as a-z. It has this general form: 
```
boolean equalsIgnoreCase(String str)
```
* The regionMatches( ) method compares a specific region inside a string with another specific
region in another string. There is an overloaded form that allows you to ignore case in such
comparisons. Here are the general forms for these two methods:
```
boolean regionMatches(int startIndex, String str2, int str2StartIndex, int numChars)
boolean regionMatches(boolean ignoreCase, int startIndex, String str2, int str2StartIndex, int numChars)
```
For both versions, startIndex specifies the index at which the region begins within the
invoking String object. The String being compared is specified by str2. The index at which
the comparison will start within str2 is specified by str2StartIndex. The length of the substring
being compared is passed in numChars. In the second version, if ignoreCase is true, the case
of the characters is ignored. Otherwise, case is significant.
* The startsWith() method determines whether a given String begins with a specified string.
Conversely, endsWith() determines whether the String in question ends with a specified
string. They have the following general forms:
```
boolean startsWith(String str)
boolean endsWith(String str)
```
* int compareTo(String str) :- returns -
Less than zero if the invoking string is less than str.  
Greater than zero if the invoking string is greater than str.  
Zero if the two strings are equal. 
* indexOf() Searches for the first occurrence of a character or substring.
* lastIndexOf() Searches for the last occurrence of a character or substring.
* substring() :- You can extract a substring using substring( ). It has two forms.
```
String substring(int startIndex)
String substring(int startIndex, int endIndex)
```
* replace( )
The replace( ) method has two forms. The first replaces all occurrences of one character in
the invoking string with another character
```
String replace(char original, char replacement)
```
The second form of replace( ) replaces one character sequence with another. It has this
general form:
```
String replace(CharSequence original, CharSequence replacement)
```
* trim() : The trim( ) method returns a copy of the invoking string from which any leading and trailing
whitespace has been removed.
* To change char cases use ```String toLowerCase()``` and ```String toUpperCase()```

## equals() Versus ==
It is important to understand that the equals() method and the == operator perform two
different operations. As just explained, the equals() method compares the characters inside
a String object. The == operator compares two object references to see whether they refer
to the same instance.

## StringBuffer
StringBuffer is a peer class of String that provides much of the functionality of strings.
As you know, String represents fixed-length, immutable character sequences. In contrast,
StringBuffer represents growable and writeable character sequences. StringBuffer may have
characters and substrings inserted in the middle or appended to the end. StringBuffer will
automatically grow to make room for such additions and often has more characters preallocated
than are actually needed, to allow room for growth. Java uses both classes heavily, but many
programmers deal only with String and let Java manipulate StringBuffers behind the scenes
by using the overloaded + operator.  
StringBuffer defines these four constructors:
1. StringBuffer( )
2. StringBuffer(int size)
3. StringBuffer(String str)
4. StringBuffer(CharSequence chars)

* length() vs capacity()
```
//StringBuffer length vs. capacity.
class StringBufferDemo {
public static void main(String args[]) {
StringBuffer sb = new StringBuffer("Hello");
System.out.println("buffer = " + sb);
System.out.println("length = " + sb.length());
System.out.println("capacity = " + sb.capacity());
}
}
```
Here is the output of this program, which shows how StringBuffer reserves extra space
for additional manipulations:
```
buffer = Hello
length = 5
capacity = 21
```
Since sb is initialized with the string “Hello” when it is created, its length is 5. Its capacity is 21
because **room for 16 additional characters is automatically added.**
* To set the length of the buffer within a StringBuffer object, use setLength( ). Its general form is ```void setLength(int len)```
* The value of a single character can be obtained from a StringBuffer via the charAt( ) method.
You can set the value of a character within a StringBuffer using setCharAt( ). Their general
forms are shown here:
```
char charAt(int where)
void setCharAt(int where, char ch)
```
* The append( ) method concatenates the string representation of any other type of data to the
end of the invoking StringBuffer object. It has several overloaded versions. Here are a few
of its forms:
```
StringBuffer append(String str)
StringBuffer append(int num)
StringBuffer append(Object obj)
```
Here, index specifies the index at which point the string will be inserted into the invoking
StringBuffer object.
```
The following sample program inserts “like” between “I” and “Java”:
// Demonstrate insert().
class insertDemo {
public static void main(String args[]) {
StringBuffer sb = new StringBuffer("I Java!");
sb.insert(2, "like ");
System.out.println(sb);
}
}
```
* reverse() : You can reverse the characters within a StringBuffer object using reverse( ), shown here:
StringBuffer reverse()


## StringBuilder
It is identical to StringBuffer except for one important
difference: it is not synchronized, which means that it is not thread-safe. The advantage of
StringBuilder is faster performance. However, in cases in which you are using multithreading,
you must use StringBuffer rather than StringBuilder.  
contructores :-
* StringBuilder(): Constructs a string builder with no characters in it and an initial capacity of 16 characters.
* StringBuilder(int capacity): Constructs a string builder with no characters in it and an initial capacity specified by the capacity argument.
* StringBuilder(CharSequence seq): Constructs a string builder that contains the same characters as the specified CharSequence.
* StringBuilder(String str): Constructs a string builder initialized to the contents of the specified string. 


# Dates
## Working with Dates
Java provides the Date class available in java.util package, this class encapsulates the current date and time.
The Date class supports two constructors as shown in the following table.
<html>
<body>
<!--StartFragment-->

Sr.No. | Constructor & Description
-- | --
1 | Date( )This constructor initializes the object with the current date and time.
2 | Date(long millisec)This constructor accepts an argument that equals the number of milliseconds that have elapsed since midnight, January 1, 1970.

<!--EndFragment-->
</body>
</html>
Following are the methods of the date class.
<html>
<body>
<!--StartFragment-->

Sr.No. | Method & Description
-- | --
1 | boolean after(Date date)Returns true if the invoking Date object contains a date that is later than the one specified by date, otherwise, it returns false.
2 | boolean before(Date date)Returns true if the invoking Date object contains a date that is earlier than the one specified by date, otherwise, it returns false.
3 | Object clone( )Duplicates the invoking Date object.
4 | int compareTo(Date date)Compares the value of the invoking object with that of date. Returns 0 if the values are equal. Returns a negative value if the invoking object is earlier than date. Returns a positive value if the invoking object is later than date.
5 | int compareTo(Object obj)Operates identically to compareTo(Date) if obj is of class Date. Otherwise, it throws a ClassCastException.
6 | boolean equals(Object date)Returns true if the invoking Date object contains the same time and date as the one specified by date, otherwise, it returns false.
7 | long getTime( )Returns the number of milliseconds that have elapsed since January 1, 1970.
8 | int hashCode( )Returns a hash code for the invoking object.
9 | void setTime(long time)Sets the time and date as specified by time, which represents an elapsed time in milliseconds from midnight, January 1, 1970.
10 | String toString( )Converts the invoking Date object into a string and returns the result.

<!--EndFragment-->
</body>
</html>

## Date Formatting Using SimpleDateFormat
SimpleDateFormat is a concrete class for formatting and parsing dates in a locale-sensitive manner. SimpleDateFormat allows you to start by choosing any user-defined patterns for date-time formatting.
```
public class DateDemo {

   public static void main(String args[]) {
      Date dNow = new Date( );
      **SimpleDateFormat ft = new SimpleDateFormat ("E yyyy.MM.dd 'at' hh:mm:ss a zzz");**
      System.out.println("Current Date: " + ****ft.format(dNow)****);
   }
}
```
```
Current Date: Sun 2004.07.18 at 04:14:09 PM PDT
```
<html>
<body>
<!--StartFragment-->

Character | Description | Example
-- | -- | --
G | Era designator | AD
y | Year in four digits | 2001
M | Month in year | July or 07
d | Day in month | 10
h | Hour in A.M./P.M. (1~12) | 12
H | Hour in day (0~23) | 22
m | Minute in hour | 30
s | Second in minute | 55
S | Millisecond | 234
E | Day in week | Tuesday
D | Day in year | 360
F | Day of week in month | 2 (second Wed. in July)
w | Week in year | 40
W | Week in month | 1
a | A.M./P.M. marker | PM
k | Hour in day (1~24) | 24
K | Hour in A.M./P.M. (0~11) | 10
z | Time zone | Eastern Standard Time
' | Escape for text | Delimiter
" | Single quote | `

<!--EndFragment-->
</body>
</html>



# Wrapper Classes
## Using Wrapper Classes.
* The wrapper class in Java provides the mechanism to convert primitive into object and object into primitive.
* Since J2SE 5.0, autoboxing and unboxing feature convert primitives into objects and objects into primitives automatically. The automatic conversion of primitive into an object is known as autoboxing and vice-versa unboxing.
* Java is an object-oriented programming language, so we need to deal with objects many times like in Collections, Serialization, Synchronization, etc. Let us see the different scenarios, where we need to use the wrapper classes.

1. Change the value in Method: Java supports only call by value. So, if we pass a primitive value, it will not change the original value. But, if we convert the primitive value in an object, it will change the original value.
2. Serialization: We need to convert the objects into streams to perform the serialization. If we have a primitive value, we can convert it in objects through the wrapper classes.
3. Synchronization: Java synchronization works with objects in Multithreading.
java.util package: The java.util package provides the utility classes to deal with objects.
4. Collection Framework: Java collection framework works with objects only. All classes of the collection framework (ArrayList, LinkedList, Vector, HashSet, LinkedHashSet, TreeSet, PriorityQueue, ArrayDeque, etc.) deal with objects only.
<html>
<body>
<!--StartFragment-->

Primitive Type | Wrapper class
-- | --
boolean | Boolean
char | Character
byte | Byte
short | Short
int | Integer
long | Long
float | Float
double | Double

<!--EndFragment-->
</body>
</html>

## Autoboxing
The automatic conversion of primitive data type into its corresponding wrapper class is known as autoboxing, for example, byte to Byte, char to Character, int to Integer, long to Long, float to Float, boolean to Boolean, double to Double, and short to Short.
* Since Java 5, we do not need to use the valueOf() method of wrapper classes to convert the primitive into objects.
```
int a=20;  
Integer i=Integer.valueOf(a);//converting int into Integer explicitly  
Integer j=a;//autoboxing, now compiler will write Integer.valueOf(a) internally 
```
## Unboxing
The automatic conversion of wrapper type into its corresponding primitive type is known as unboxing. It is the reverse process of autoboxing. Since Java 5, we do not need to use the intValue() method of wrapper classes to convert the wrapper type into primitives.
```
Integer a=new Integer(3);    
int i=a.intValue();//converting Integer to int explicitly  
int j=a;//unboxing, now compiler will write a.intValue() internally 
```



# Garbage Collection
* Garbage collection in Java is the process by which Java programs perform automatic memory management. Java programs compile to bytecode that can be run on a Java Virtual Machine, or JVM for short. When Java programs run on the JVM, objects are created on the heap, which is a portion of memory dedicated to the program. Eventually, some objects will no longer be needed. The garbage collector finds these unused objects and deletes them to free up memory.
* in-use object, or a referenced object, means that some part of your program still maintains a pointer to that object. An unused or unreferenced object is no longer referenced by any part of your program. So the memory used by an unreferenced object can be reclaimed.
* The programmer need not care for all those objects which are no longer in use. Garbage collector destroys these objects. The main objective of Garbage Collector is to free heap memory by destroying unreachable objects.
* Just before destroying an object, Garbage Collector calls finalize() method on the object to perform cleanup activities. Once finalize() method completes, Garbage Collector destroys that object.
finalize() method is present in Object class with the following prototype.
```
protected void finalize() throws Throwable
```
1. The finalize() method is called by Garbage Collector, not JVM. However, Garbage Collector is one of the modules of JVM.
2. Object class finalize() method has an empty implementation. Thus, it is recommended to override the finalize() method to dispose of system resources or perform other cleanups.

# Collections and Generics
## HashCode()
* When using a hash table,collections calculate the hash value for a given key using the hashCode() method. Then they use this value internally to store the data so that access operations are much more efficient.
* It returns an integer value which represents hashCode value for this Method.
Syntax:
```
public int hashCode()
```
* If two objects are equal according to the equals(Object) method, calling the hashCode() method on each of the two objects must produce the same value
* If two objects are unequal according to the equals(java.lang.Object) method, calling the hashCode method on each of the two objects doesn't need to produce distinct integer results. However, developers should be aware that producing distinct integer results for unequal objects improves the performance of hash tables.
* It is perfectly legal to have negative hash codes, and if you are looking for hash values as used in hash-based collections you can use Math.abs(hash). This can also give you negative numbers when hash is bigger than 2^31, and the best way would be to use a shift mask **(key.hashCode() & 0x7fffffff) % M**, where M is the table size.

## Collections Interfaces
* The Collection interface is the foundation upon which the Collections Framework is built
because it must be implemented by any class that defines a collection.
```
interface Collection<E>
```
* Objects are added to a collection by calling add( ). Notice that add( ) takes an argument
of type E, which means that objects added to a collection must be compatible with the type of
data expected by the collection. You can add the entire contents of one collection to another
by calling addAll( ).
* You can remove an object by using remove( ). To remove a group of objects, call
removeAll( ). You can remove all elements except those of a specified group by calling
retainAll( ). To empty a collection, call clear( ).
* The toArray( ) methods return an array that contains the elements stored in the invoking
collection. The first returns an array of Object. The second returns an array of elements that
have the same type as the array specified as a parameter.
* Collection extends the
Iterable interface. This means that all collections can be cycled through by use of the for-each
style for loop.
* Collection Enables you to work with groups of objects; it is at the top of the collections
hierarchy.
* The Collections Framework defines several interfaces ->  

* Deque : Extends Queue to handle a double-ended queue. (Added by Java SE 6.)
* List : Extends Collection to handle sequences (lists of objects).
* NavigableSet : Extends SortedSet to handle retrieval of elements based on closest-match
searches. (Added by Java SE 6.)
* Queue : Extends Collection to handle special types of lists in which elements are
removed only from the head.
* Set : Extends Collection to handle sets, which must contain unique elements.
* SortedSet : Extends Set to handle sorted sets.  

* A NullPointerException is thrown if an attempt is made to store a null object and null elements
are not allowed in the collection.
* The List interface extends Collection and declares the behavior of a collection that stores a sequence of elements. Elements can be inserted or accessed by their position in the list, using a zero-based index. A list may contain duplicate elements.
* The Set interface defines a set. It extends Collection and declares the behavior of a collection
that does not allow duplicate elements. Therefore, the add( ) method returns false if an attempt is made to add duplicate elements to a set. It does not define any additional methods of its
own.
* The SortedSet interface extends Set and declares the behavior of a set sorted in ascending
order.
* The NavigableSet interface was added by Java SE 6. It extends SortedSet and declares the
behavior of a collection that supports the retrieval of elements based on the closest match to
a given value or values.
* The Queue interface extends Collection and declares the behavior of a queue, which is often a
first-in, first-out list. However, there are types of queues in which the ordering is based upon
other criteria.
* The Deque interface was added by Java SE 6. It extends Queue and declares the behavior of
a double-ended queue. Double-ended queues can function as standard, first-in, first-out
queues or as last-in, first-out stacks.



## Collections classes
* Some of the classes provide full implementations that can be
used as-is. Others are abstract, providing skeletal implementations that are used as starting
points for creating concrete collections. None of the collection classes are synchronized, but it is possible to obtain synchronized versions.  

* AbstractCollection : Implements most of the Collection interface.
* AbstractList : Extends AbstractCollection and implements most of the List interface.
* AbstractQueue : Extends AbstractCollection and implements parts of the Queue interface.
* AbstractSequentialList : Extends AbstractList for use by a collection that uses sequential rather than random
access of its elements.
* LinkedList : Implements a linked list by extending AbstractSequentialList.
* ArrayList :  Implements a dynamic array by extending AbstractList.
* ArrayDeque : Implements a dynamic double-ended queue by extending AbstractCollection and
implementing the Deque interface. (Added by Java SE 6.)
* AbstractSet : Extends AbstractCollection and implements most of the Set interface.
* EnumSet : Extends AbstractSet for use with enum elements.
* HashSet : Extends AbstractSet for use with a hash table.
* LinkedHashSet : Extends HashSet to allow insertion-order iterations.
* PriorityQueue : Extends AbstractQueue to support a priority-based queue.
* TreeSet : Implements a set stored in a tree. Extends AbstractSet.

## Comparator interfaces.
* Both TreeSet and TreeMap store elements in sorted order. However, it is the comparator that
defines precisely what “sorted order” means. By default, these classes store their elements
by using what Java refers to as “natural ordering,” which is usually the ordering that you
would expect (A before B, 1 before 2, and so forth).
* If you want to order elements a different way, then specify a Comparator when you construct the set or map. Doing so gives you the
ability to govern precisely how elements are stored within sorted collections and maps.
Comparator is a generic interface that has this declaration:
```
interface Comparator<T>
```
Here, T specifies the type of objects being compared.
* The Comparator interface defines two methods: compare() and equals(). The compare( )
method, shown here, compares two elements for order:
```
int compare(T obj1, T obj2)
```
obj1 and obj2 are the objects to be compared. This method returns zero if the objects are equal.
It returns a positive value if obj1 is greater than obj2. Otherwise, a negative value is returned.
The method can throw a ClassCastException if the types of the objects are not compatible
for comparison. By overriding compare( ), you can alter the way that objects are ordered. For
example, to sort in reverse order, you can create a comparator that reverses the outcome of
a comparison.
* The equals( ) method, shown here, tests whether an object equals the invoking comparator:
```
boolean equals(Object obj)
```
Here, obj is the object to be tested for equality. The method returns true if obj and the invoking
object are both Comparator objects and use the same ordering.
```
// Use a comparator to sort accounts by last name.
import java.util.*;
// Compare last whole words in two strings.
class TComp implements Comparator<String> {
public int compare(String a, String b) {
int i, j, k;
String aStr, bStr;
aStr = a;
bStr = b;
// Find index of beginning of last name.
i = aStr.lastIndexOf(' ');
j = bStr.lastIndexOf(' ');
k = aStr.substring(i).compareTo(bStr.substring(j));
if(k==0) // last names match, check entire name
return aStr.compareTo(bStr);
else
return k;
}
// No need to override equals.
}
class TreeMapDemo2 {
public static void main(String args[]) {
// Create a tree map.
TreeMap<String, Double> tm = new TreeMap<String, Double>(new TComp());
// Put elements to the map.
tm.put("John Doe", new Double(3434.34));
tm.put("Tom Smith", new Double(123.22));
tm.put("Jane Baker", new Double(1378.00));
tm.put("Tod Hall", new Double(99.22));
tm.put("Ralph Smith", new Double(-19.08));
// Get a set of the entries.
Set<Map.Entry<String, Double>> set = tm.entrySet();
// Display the elements.
for(Map.Entry<String, Double> me : set) {
System.out.print(me.getKey() + ": ");
System.out.println(me.getValue());
}
System.out.println();
// Deposit 1000 into John Doe's account.
double balance = tm.get("John Doe");
tm.put("John Doe", balance + 1000);
System.out.println("John Doe's new balance: " +
tm.get("John Doe"));
}
}
```
Output :
```
Jane Baker: 1378.0
John Doe: 3434.34
Todd Hall: 99.22
Ralph Smith: -19.08
Tom Smith: 123.22
John Doe’s new balance: 4434.34
```
The comparator class TComp compares two strings that hold first and last names. It does
so by first comparing last names. To do this, it finds the index of the last space in each string
and then compares the substrings of each element that begin at that point. In cases where last
names are equivalent, the first names are then compared. This yields a tree map that is sorted
by last name, and within last name by first name.


## Comparable vs Comparator
<html>
<body>
<!--StartFragment-->

Comparable | Comparator
-- | --
1) Comparable provides a single sorting sequence. In other words, we can sort the collection on the basis of a single element such as id, name, and price. | The Comparator provides multiple sorting sequences. In other words, we can sort the collection on the basis of multiple elements such as id, name, and price etc.
2) Comparable affects the original class, i.e., the actual class is modified. | Comparator doesn't affect the original class, i.e., the actual class is not modified.
3) Comparable provides compareTo() method to sort elements. | Comparator provides compare() method to sort elements.
4) Comparable is present in java.lang package. | A Comparator is present in the java.util package.
5) We can sort the list elements of Comparable type by Collections.sort(List) method. | We can sort the list elements of Comparator type by Collections.sort(List, Comparator) method.

<!--EndFragment-->
</body>
</html>

## Generics
* the Collections Framework is arguably the single most important use of generics in the Java API.
* The reason for this is that generics add type safety to the Collections Framework.
* Prior to generics, all collections stored references of type Object. This allowed any type
of reference to be stored in the collection. The preceding program uses this feature to store
references to objects of type String in list, but any type of reference could have been stored.
Unfortunately, the fact that a pre-generics collection stored Object references could easily
lead to errors. First, it required that you, rather than the compiler, ensure that only objects of
the proper type be stored in a specific collection. For example, in the preceding example, list
is clearly intended to store Strings, but there is nothing that actually prevents another type
of reference from being added to the collection.
* Generics means parameterized types. The idea is to allow type (Integer, String, … etc., and user-defined types) to be a parameter to methods, classes, and interfaces. Using Generics, it is possible to create classes that work with different data types. An entity such as class, interface, or method that operates on a parameterized type is a generic entity.
```
// To create an instance of generic class 
BaseType <Type> obj = new BaseType <Type>()
```
**Note: In Parameter type we can not use primitives like ‘int’,’char’ or ‘double’.**





# File IO
## File :- Although most of the classes defined by java.io operate on streams, the File class does not.
* It deals directly with files and the file system. That is, the File class does not specify how
information is retrieved from or stored in files; it describes the properties of a file itself. A
File object is used to obtain or manipulate the information associated with a disk file, such
as the permissions, time, date, and directory path, and to navigate subdirectory hierarchies.

* A directory in Java is treated
simply as a File with one additional property—a list of filenames that can be examined by
the list( ) method.
* The following constructors can be used to create File objects:
1. File(String directoryPath)
2. File(String directoryPath, String filename)
3. File(File dirObj, String filename)
4. File(URI uriObj)

Here, directoryPath is the path name of the file, filename is the name of the file or subdirectory,
dirObj is a File object that specifies a directory, and uriObj is a URI object that describes
a file.
* The following example creates three files: f1, f2, and f3. The first File object is constructed
with a directory path as the only argument. The second includes two arguments—the path
and the filename. The third includes the file path assigned to f1 and a filename; f3 refers to the
same file as f2.
* File f1 = new File("/");
* File f2 = new File("/","autoexec.bat");
* File f3 = new File(f1,"autoexec.bat");
**NOTE :- Java does the right thing with path separators between UNIX and Windows conventions.**
**If you use a forward slash (/) on a Windows version of Java, the path will still resolve correctly.**
**Remember, if you are using the Windows convention of a backslash character (\), you will need**
**to use its escape sequence (\\) within a string.**

```
// Demonstrate File.
import java.io.File;
class FileDemo {
static void p(String s) {
System.out.println(s);
}
public static void main(String args[]) {
File f1 = new File("/java/COPYRIGHT");
p("File Name: " + f1.getName());
p("Path: " + f1.getPath());
p("Abs Path: " + f1.getAbsolutePath());
p("Parent: " + f1.getParent());
p(f1.exists() ? "exists" : "does not exist");
p(f1.canWrite() ? "is writeable" : "is not writeable");
p(f1.canRead() ? "is readable" : "is not readable");
p("is " + (f1.isDirectory() ? "" : "not" + " a directory"));
p(f1.isFile() ? "is normal file" : "might be a named pipe");
p(f1.isAbsolute() ? "is absolute" : "is not absolute");
p("File last modified: " + f1.lastModified());
p("File size: " + f1.length() + " Bytes");
}
}
```
Output: 
```
File Name: COPYRIGHT
Path: /java/COPYRIGHT
Abs Path: /java/COPYRIGHT
Parent: /java
exists
is writeable
is readable
is not a directory
is normal file
is absolute
File last modified: 812465204000
File size: 695 Bytes
```
Most of the File methods are self-explanatory. isFile( ) and isAbsolute( ) are not. isFile( )
returns true if called on a file and false if called on a directory. Also, isFile( ) returns false
for some special files, such as device drivers and named pipes, so this method can be used
to make sure the file will behave as a file. The isAbsolute( ) method returns true if the file
has an absolute path and false if its path is relative.


## The Closeable and Flushable Interfaces
Recently (with the release of JDK 5), two interfaces were added to java.io: Closeable and
Flushable. The interfaces are implemented by several of the I/O classes. Their inclusion
does not add new functionality to the stream classes. They simply offer a uniform way of
specifying that a stream can be closed or flushed.
* Objects of a class that implements Closeable can be closed. It defines the close( ) method,
shown here:
```
void close( ) throws IOException
```
This method closes the invoking stream, releasing any resources that it may hold. This
interface is implemented by all of the I/O classes that open a stream that can be closed.
* Objects of a class that implements Flushable can force buffered output to be written
to the stream to which the object is attached. It defines the flush( ) method, shown here:
```
void flush( ) throws IOException
```
Flushing a stream typically causes buffered output to be physically written to the underlying
device. This interface is implemented by all of the I/O classes that write to a stream.
## The Stream Classes
* Java’s stream-based I/O is built upon four abstract classes: InputStream, OutputStream,
Reader, and Writer.
* They are used to create several concrete stream subclasses. Although your programs perform their I/O
operations through concrete subclasses, the top-level classes define the basic functionality
common to all stream classes.
* InputStream and OutputStream are designed for byte streams.
* Reader and Writer are designed for character streams.
* The byte stream classes and the character stream classes form separate hierarchies. In general, you should use the character stream classes when
working with characters or strings, and use the byte stream classes when working with
bytes or other binary objects.
## Reading Console inputs
* using a byte stream to read console input is still
technically possible, but doing so is not recommended. The preferred method of reading
console input is to use a character-oriented stream, which makes your program easier to
internationalize and maintain.
* In Java, console input is accomplished by reading from System.in. To obtain a characterbased
stream that is attached to the console, wrap System.in in a BufferedReader object.
* Because System.in refers to an object of type InputStream, it can be used for inputStream.
Putting it all together, the following line of code creates a BufferedReader that is connected
to the keyboard:
```
BufferedReader br = new BufferedReader(new InputStreamReader(System.in));
```
* To read a character from a BufferedReader, use read( ).
```
// Use a BufferedReader to read characters from the console.
import java.io.*;
class BRRead {
public static void main(String args[])
throws IOException
{
char c;
BufferedReader br = new
BufferedReader(new InputStreamReader(System.in));
System.out.println("Enter characters, 'q' to quit.");
// read characters
do {
c = (char) br.read();
System.out.println(c);
} while(c != 'q');
}
}
```
output:
```
Enter characters, 'q' to quit.
123abcq
1
2
3
a
b
c
q
```
* To read a string from the keyboard, use the version of readLine( ) that is a member of the
BufferedReader class.
```
// Read a string from console using a BufferedReader.
import java.io.*;
class BRReadLines {
public static void main(String args[])
throws IOException
{
// create a BufferedReader using System.in
BufferedReader br = new BufferedReader(new
InputStreamReader(System.in));
String str;
System.out.println("Enter lines of text.");
System.out.println("Enter 'stop' to quit.");
do {
str = br.readLine();
System.out.println(str);
} while(!str.equals("stop"));
}
}
```
## Writing Console Output
* Console output is most easily accomplished with print( ) and println( ).
* These methods are defined by the class PrintStream (which is the type of object referenced by System.out). Even though
System.out is a byte stream, using it for simple program output is still acceptable. However,
a character-based alternative is there.
* PrintStream is an output stream derived from OutputStream, it also implements
the low-level method write( ). Thus, write( ) can be used to write to the console. The simplest
form of write( ) defined by PrintStream is shown here:
```
void write(int byteval)
```
```
// Demonstrate System.out.write().
class WriteDemo {
public static void main(String args[]) {
int b;
b = 'A';
System.out.write(b);
System.out.write('\n');
}
}
```
* Although using System.out to write to the console is acceptable, its use is recommended
mostly for debugging purposes or for sample programs, such as those found in this book.
For real-world programs, the recommended method of writing to the console when using
Java is through a PrintWriter stream.
* To write to the console by using a PrintWriter, specify System.out for the output stream
and flush the stream after each newline.
```
public class PrintWriterDemo {
public static void main(String args[]) {
PrintWriter pw = new PrintWriter(System.out, true);
pw.println("This is a string");
int i = -7;
pw.println(i);
double d = 4.5e-7;
pw.println(d);
}
}
```
output :
```
This is a string
-7
4.5E-7
```
Demo programs : 
```
/* Copy a text file.
To use this program, specify the name
of the source file and the destination file.
For example, to copy a file called FIRST.TXT
to a file called SECOND.TXT, use the following
command line.
java CopyFile FIRST.TXT SECOND.TXT
*/
import java.io.*;
class CopyFile {
public static void main(String args[])
throws IOException
{
int i;
FileInputStream fin;
FileOutputStream fout;
try {
// open input file
try {
fin = new FileInputStream(args[0]);
} catch(FileNotFoundException e) {
System.out.println("Input File Not Found");
return;
}
// open output file
try {
fout = new FileOutputStream(args[1]);
} catch(FileNotFoundException e) {
System.out.println("Error Opening Output File");
return;
}
} catch(ArrayIndexOutOfBoundsException e) {
System.out.println("Usage: CopyFile From To");
return;
}
// Copy File
try {
do {
i = fin.read();
if(i != -1) fout.write(i);
} while(i != -1);
} catch(IOException e) {
System.out.println("File Error");
}
fin.close();
fout.close();
}
}
```
* In Java, errors are passed to your program via exceptions, not by values returned by read( ).
Thus, when read( ) returns –1, it means only one thing: the end of the file has been
encountered.

## FileInputStream
The FileInputStream class creates an InputStream that you can use to read bytes from a file.  
Its two most common constructors are shown here:
```
FileInputStream(String filepath)
FileInputStream(File fileObj)
```
The following example creates two FileInputStreams that use the same disk file and each
of the two constructors:
```
FileInputStream f0 = new FileInputStream("/autoexec.bat")
File f = new File("/autoexec.bat");
FileInputStream f1 = new FileInputStream(f);
```

## FileOutputStream
FileOutputStream creates an OutputStream that you can use to write bytes to a file.  
Its most commonly used constructors are shown here:
```
FileOutputStream(String filePath)
FileOutputStream(File fileObj)
FileOutputStream(String filePath, boolean append)
FileOutputStream(File fileObj, boolean append
```
* Creation of a FileOutputStream is not dependent on the file already existing.
FileOutputStream will create the file before opening it for output when you create the
object. In the case where you attempt to open a read-only file, an IOException will be
thrown.

Demo program :-
```
// Demonstrate FileOutputStream.
import java.io.*;
class FileOutputStreamDemo {
public static void main(String args[]) throws IOException {
String source = "Now is the time for all good men\n"
+ " to come to the aid of their country\n"
+ " and pay their due taxes.";
byte buf[] = source.getBytes();
OutputStream f0 = new FileOutputStream("file1.txt");
for (int i=0; i < buf.length; i += 2) {
f0.write(buf[i]);
}
f0.close();
OutputStream f1 = new FileOutputStream("file2.txt");
f1.write(buf);
f1.close();
OutputStream f2 = new FileOutputStream("file3.txt");
f2.write(buf,buf.length-buf.length/4,buf.length/4);
f2.close();
}
}
```

Here are the contents of each file after running this program. First, file1.txt:
```
Nwi h iefralgo e
t oet h i ftercuty n a hi u ae.
```
Next, file2.txt:
```
Now is the time for all good men
to come to the aid of their country
and pay their due taxes.
```
Finally, file3.txt:
```
nd pay their due taxes.
```

## The Character Streams
While the byte stream classes provide sufficient functionality to handle any type of I/O
operation, they cannot work directly with Unicode characters. Since one of the main purposes
of Java is to support the “write once, run anywhere” philosophy, it was necessary to include
direct I/O support for characters.
### Reader
Reader is an abstract class that defines Java’s model of streaming character input. It
implements the Closeable and Readable interfaces. All of the methods in this class
(except for markSupported( )) will throw an IOException on error conditions.
### Writer
Writer is an abstract class that defines streaming character output. It implements the Closeable,
Flushable, and Appendable interfaces.
### FileReader
The FileReader class creates a Reader that you can use to read the contents of a file.
```
// Demonstrate FileReader.
import java.io.*;
class FileReaderDemo {
public static void main(String args[]) throws IOException {
FileReader fr = new FileReader("FileReaderDemo.java");
BufferedReader br = new BufferedReader(fr);
String s;
while((s = br.readLine()) != null) {
System.out.println(s);
}
fr.close();
}
}
```
### FileWriter
FileWriter creates a Writer that you can use to write to a file. Creation of a FileWriter is not dependent on the file already existing. FileWriter will
create the file before opening it for output when you create the object. In the case where you
attempt to open a read-only file, an IOException will be thrown.
```
// Demonstrate FileWriter.
import java.io.*;
class FileWriterDemo {
public static void main(String args[]) throws IOException {
String source = "Now is the time for all good men\n"
+ " to come to the aid of their country\n"
+ " and pay their due taxes.";
char buffer[] = new char[source.length()];
source.getChars(0, source.length(), buffer, 0);
FileWriter f0 = new FileWriter("file1.txt");
for (int i=0; i < buffer.length; i += 2) {
f0.write(buffer[i]);
}
f0.close();
FileWriter f1 = new FileWriter("file2.txt");
f1.write(buffer);
f1.close();
FileWriter f2 = new FileWriter("file3.txt");
f2.write(buffer,buffer.length-buffer.length/4,buffer.length/4);
f2.close();
}
}
```
### BufferedReader
BufferedReader improves performance by buffering input. It has two constructors:
```
BufferedReader(Reader inputStream)
BufferedReader(Reader inputStream, int bufSize)
```
The first form creates a buffered character stream using a default buffer size. In the second,
the size of the buffer is passed in bufSize.
### BufferedWriter
A BufferedWriter is a Writer that buffers ouput. Using a BufferedWriter can increase
performance by reducing the number of times data is actually physically written to the
output stream.
ABufferedWriter has these two constructors:
```
BufferedWriter(Writer outputStream)
BufferedWriter(Writer outputStream, int bufSize)
```
The first form creates a buffered stream using a buffer with a default size. In the second, the
size of the buffer is passed in bufSize.


Various IO Stream Classes and their usages.
## Class Hierarchy of various File IO classes.
![file_io](https://user-images.githubusercontent.com/79684954/216005450-d27ecc46-3a23-4faa-9a22-ac12a025a140.png)





# Java Stream API
* when you want to work with lot of data and want to use multiple threads, Its always better to have immutable data.
* in java 8, we got a concept called stream.
* we got stream() as well as parallelStream().
* When we got huge amount of data and you want to do the processing using multiple threads, you can use parallelStream() and the beauty is that you don't have to create parallel threads, java will handle that for you.
* stream() method will returan you a stream object.
* Once we consume the stream we can not use it again. (i.e. we can't use it again).
* You can use the map() method of Stream class to perform the operation on data. operation like double the value, Subtract the value etc.
* Example to double the value using Stream.
```
List<Integer> nums=Arrays.asList(54,6,35,24,3);
Stream<Integer> data=nums.stream().map(n -> 2*n);
data.forEach(n -> System.out.println(n));
```
* if you want to perform above operation to only odd number then use filter()->
```
Stream<Integer> data=nums.stream().filter(n -> n/2==1).map(n -> 2*n).forEach(n -> System.out.println(n));
```
* the filter in above line takes an object of pridicate (i.e. it return boolean value in filter).
* What if we don't want to use the lamda function in this filter() method then we can create an object of Predicate ->
```
Predicate<Integer> predi=new Predicate<Integer>(){
@Overide
public boolean test(Integer n){
return (n%2==1);
}
}
Stream<Integer> data=nums.stream().filter(predi).map(n -> 2*n).forEach(n -> System.out.println(n));
```
* if you want to sort it also, then ->
```
Stream<Integer> data=nums.stream().sorted().filter(n -> n/2==1).map(n -> 2*n).forEach(n -> System.out.println(n));
```
* Now instead of printing we want ot add all the values we can use reduce() method.
```
int sum=nums.stream().filter(predi).map(n -> 2*n).reduce(0, (c,e) -> c+e);
```
* Sometimes your values are dependent upon previous or earlier opertation in that case don't use parallelStream.



## Lambda Expressions:
* Java 8 introduced Lambda Expressions as a concise way of representing functional interfaces.
* A lambda expression is an anonymous function that can be treated as an object.
* They are used to pass behavior as a method argument.
```
// Define a functional interface
interface MathOperation {
  int operation(int a, int b);
}

// Define a lambda expression and assign it to a variable of the functional interface type
MathOperation add = (a, b) -> a + b;

// Use the lambda expression
int result = add.operation(3, 4);
System.out.println("Result: " + result); // Output: Result: 7

```


## Functional Interfaces:
* A functional interface is an interface that has only one abstract method.
* Java 8 comes with several functional interfaces, like Predicate, Function, Consumer, etc.
* A lambda expression can be used to provide the implementation of the abstract method of a functional interface.
```
// Define a functional interface
interface MyFunctionalInterface {
  void process();
}

// Use the functional interface
MyFunctionalInterface process = () -> System.out.println("Processing");
process.process(); // Output: Processing
```


## Supplier, Consumer and BiConsumer:
* Supplier is a functional interface that represents a function that returns a value without taking any argument.
```
// Use the Supplier functional interface
Supplier<String> supplier = () -> "Supplier result";
System.out.println(supplier.get()); // Output: Supplier result
```
* Consumer is a functional interface that represents a function that takes a single argument but doesn't return any value.
```
// Use the Consumer functional interface
Consumer<String> consumer = (s) -> System.out.println("Consuming: " + s);
consumer.accept("Consumer input"); // Output: Consuming: Consumer input
```
* BiConsumer is a functional interface that represents a function that takes two arguments but doesn't return any value.
```
// Use the BiConsumer functional interface
BiConsumer<String, String> biConsumer = (s1, s2) -> System.out.println("Consuming: " + s1 + " and " + s2);
biConsumer.accept("BiConsumer input 1", "BiConsumer input 2"); // Output: Consuming: BiConsumer input 1 and BiConsumer input 2
```




## Predicate and BiPredicate:
* Predicate is a functional interface that represents a function that takes one argument and returns a boolean value.
* It has a method called test() and this test returns true or false.
```
// Use the Predicate functional interface
Predicate<Integer> isEven = (i) -> i % 2 == 0;
System.out.println(isEven.test(4)); // Output: true
```

* BiPredicate is a functional interface that represents a function that takes two arguments and returns a boolean value.
```
// Use the BiPredicate functional interface
BiPredicate<Integer, Integer> isGreater = (i1, i2) -> i1 > i2;
System.out.println(isGreater.test(4, 2)); //
```

## Function and BiFunction:
* Function is a functional interface that represents a function that takes one argument and returns a value.
```
// Use the Function functional interface
Function<Integer, String> intToString = (i) -> Integer.toString(i);
System.out.println(intToString.apply(123)); // Output: 123
```

* BiFunction is a functional interface that represents a function that takes two arguments and returns a
```
// Use the BiFunction functional interface
BiFunction<Integer, Integer, String> sumToString = (i1, i2) -> Integer.toString(i1 + i2);
System.out.println(sumToString.apply(2, 3)); // Output: 5
```
## UnaryOperator and BinaryOperator
* BinaryOperator is a special type of functional interface that extends the `BiFunction` interface and operates on two values of the same type.
```
// Use the BinaryOperator functional interface
BinaryOperator<Integer> max = (i1, i2) -> Math.max(i1, i2);
System.out.println(max.apply(5, 3)); // Output: 5
```

## Using Java Streams with Collections:
* Java Streams provide a way to process data in a functional way, including processing collections.
```
// Create a list of integers
List<Integer> numbers = Arrays.asList(1, 2, 3, 4, 5);

// Use the stream API to filter and map the elements in the list
List<Integer> filteredAndSquared = numbers.stream()
.filter(n -> n % 2 == 0)
.map(n -> n * n)
.collect(Collectors.toList());

System.out.println(filteredAndSquared); // Output: [4, 16]
```



# Serialization
## ObjectOutputStream and ObjectInputStream.
### ObjectOutputStream
The ObjectOutputStream class extends the OutputStream class and implements the
ObjectOutput interface. It is responsible for writing objects to a stream. A constructor of
this class is
```
ObjectOutputStream(OutputStream outStream) throws IOException
```
The argument outStream is the output stream to which serialized objects will be written.



### ObjectInputStream
The ObjectInputStream class extends the InputStream class and implements the ObjectInput
interface. ObjectInputStream is responsible for reading objects from a stream. Aconstructor of
this class is
```
ObjectInputStream(InputStream inStream) throws IOException
```
The argument inStream is the input stream from which serialized objects should be read.

## writeObject() and readObject()
* A FileOutputStream is created that refers to a file named “serial,” and an
ObjectOutputStream is created for that file stream. The writeObject( ) method
of ObjectOutputStream is then used to serialize our object. The object output
stream is flushed and closed.
* A FileInputStream is then created that refers to the file named “serial,” and
an ObjectInputStream is created for that file stream. The readObject( ) method of
ObjectInputStream is then used to deserialize our object. The object input stream
is then closed.
* Note that MyClass is defined to implement the Serializable interface. If this is not
done, a NotSerializableException is thrown.
```
import java.io.*;
public class SerializationDemo {
public static void main(String args[]) {
// Object serialization
try {
MyClass object1 = new MyClass("Hello", -7, 2.7e10);
System.out.println("object1: " + object1);
FileOutputStream fos = new FileOutputStream("serial");
ObjectOutputStream oos = new ObjectOutputStream(fos);
oos.writeObject(object1);
oos.flush();
oos.close();
}
catch(IOException e) {
System.out.println("Exception during serialization: " + e);
System.exit(0);
}
// Object deserialization
try {
MyClass object2;
FileInputStream fis = new FileInputStream("serial");
ObjectInputStream ois = new ObjectInputStream(fis);
object2 = (MyClass)ois.readObject();
ois.close();
System.out.println("object2: " + object2);
}
catch(Exception e) {
System.out.println("Exception during deserialization: " + e);
System.exit(0);
}
}
}

class MyClass implements Serializable {
String s;
int i;
double d;
public MyClass(String s, int i, double d) {
this.s = s;
this.i = i;
this.d = d;
}
public String toString() {
return "s=" + s + "; i=" + i + "; d=" + d;
}
}
```


## Object Graphs.
An Object Graph is the set of objects which will be serialized automatically, if the object which contains reference to them is serialized.
In other words, we can say that when we serialize any object and if it contains any other object reference then JVM serializes the object and as well as its object references.
* Note: In object graph every object should be serializable. If at-least one object is not serializable then we will get runtime execution saying NonSerializableExecution.


# Threads
* The Java run-time system depends on threads for many things, and all the class libraries
are designed with multithreading in mind. In fact, Java uses threads to enable the entire
environment to be asynchronous. This helps reduce inefficiency by preventing the waste
of CPU cycles.
* The benefit of Java’s multithreading is that the main loop/polling mechanism is eliminated.
One thread can pause without stopping other parts of your program. For example, the idle
time created when a thread reads data from a network or waits for user input can be utilized
elsewhere. Multithreading allows animation loops to sleep for a second between each frame
without causing the whole system to pause. When a thread blocks in a Java program, only
the single thread that is blocked pauses. All other threads continue to run.
## Thread Priorities
Java assigns to each thread a priority that determines how that thread should be treated
with respect to the others. Thread priorities are integers that specify the relative priority
of one thread to another. As an absolute value, a priority is meaningless; a higher-priority
thread doesn’t run any faster than a lower-priority thread if it is the only thread running.
Instead, a thread’s priority is used to decide when to switch from one running thread to
the next. This is called a context switch. The rules that determine when a context switch
takes place are simple:
* A thread can voluntarily relinquish control. This is done by explicitly yielding, sleeping,
or blocking on pending I/O. In this scenario, all other threads are examined, and the
highest-priority thread that is ready to run is given the CPU.
* A thread can be preempted by a higher-priority thread. In this case, a lower-priority thread
that does not yield the processor is simply preempted—no matter what it is doing—
by a higher-priority thread. Basically, as soon as a higher-priority thread wants to
run, it does. This is called preemptive multitasking.
## The Thread Class and the Runnable Interface
* Java’s multithreading system is built upon the Thread class, its methods, and its companion
interface, Runnable. Thread encapsulates a thread of execution. Since you can’t directly refer
to the ethereal state of a running thread, you will deal with it through its proxy, the Thread
instance that spawned it. To create a new thread, your program will either extend Thread or
implement the Runnable interface.
* The Thread class defines several methods that help manage threads. The ones that will
be used in this chapter are shown here:
### Method Meaning
* getName : Obtain a thread’s name.
* getPriority : Obtain a thread’s priority.
* isAlive : Determine if a thread is still running.
* join : Wait for a thread to terminate.
* run : Entry point for the thread.
* sleep : Suspend a thread for a period of time.
* start : Start a thread by calling its run method.
## The Main Thread
* When a Java program starts up, one thread begins running immediately. This is usually
called the main thread of your program, because it is the one that is executed when your
program begins. The main thread is important for two reasons:
1. It is the thread from which other “child” threads will be spawned.
2. Often, it must be the last thread to finish execution because it performs various
shutdown actions.
* Although the main thread is created automatically when your program is started, it can
be controlled through a Thread object. To do so, you must obtain a reference to it by calling
the method currentThread( ), which is a public static member of Thread. Its general form is
shown here:
```
static Thread currentThread( )
```
This method returns a reference to the thread in which it is called. Once you have a reference
to the main thread, you can control it just like any other thread.

## Creating Threads and starting.
In the most general sense, you create a thread by instantiating an object of type Thread.
Java defines two ways in which this can be accomplished:
* You can implement the Runnable interface.
* You can extend the Thread class, itself.
### Implementing Runnable
* The easiest way to create a thread is to create a class that implements the Runnable interface.
Runnable abstracts a unit of executable code. You can construct a thread on any object that
implements Runnable. To implement Runnable, a class need only implement a single method
called run(), which is declared like this:
```
public void run( )
```
* Inside run(), you will define the code that constitutes the new thread. It is important to
understand that run() can call other methods, use other classes, and declare variables, just
like the main thread can. The only difference is that run( ) establishes the entry point for
another, concurrent thread of execution within your program. This thread will end when
run() returns.
* After you create a class that implements Runnable, you will instantiate an object of type
Thread from within that class. Thread defines several constructors. The one that we will use
is shown here:
```
Thread(Runnable threadOb, String threadName)
```
In this constructor, threadOb is an instance of a class that implements the Runnable interface.

### The second way to create a thread is to create a new class that extends Thread, and then to
create an instance of that class. The extending class must override the run( ) method, which
is the entry point for the new thread. It must also call start( ) to begin execution of the new
thread. Here is the preceding program rewritten to extend Thread:
```
// Create a second thread by extending Thread
class NewThread extends Thread {
NewThread() {
// Create a new, second thread
super("Demo Thread");
System.out.println("Child thread: " + this);
start(); // Start the thread
}
// This is the entry point for the second thread.
public void run() {
try {
for(int i = 5; i > 0; i--) {
System.out.println("Child Thread: " + i);
Thread.sleep(500);
}
} catch (InterruptedException e) {
System.out.println("Child interrupted.");
}
System.out.println("Exiting child thread.");
}
}
class ExtendThread {
public static void main(String args[]) {
new NewThread(); // create a new thread
try {
for(int i = 5; i > 0; i--) {
System.out.println("Main Thread: " + i);
Thread.sleep(1000);
}
} catch (InterruptedException e) {
System.out.println("Main thread interrupted.");
}
System.out.println("Main thread exiting.");
}
}
```
## Using isAlive( ) and join( )
often you will want the main thread to finish last. In the preceding examples,
this is accomplished by calling sleep( ) within main( ), with a long enough delay to ensure
that all child threads terminate prior to the main thread. However, this is hardly a satisfactory
solution, and it also raises a larger question: How can one thread know when another thread
has ended? Fortunately, Thread provides a means by which you can answer this question.

* Two ways exist to determine whether a thread has finished. First, you can call isAlive( )
on the thread. This method is defined by Thread, and its general form is shown here:
```
final boolean isAlive( )
```
* The isAlive( ) method returns true if the thread upon which it is called is still running. It returns
false otherwise.
* While isAlive( ) is occasionally useful, the method that you will more commonly use to
wait for a thread to finish is called join( ), shown here:
```
final void join( ) throws InterruptedException
```
* This method waits until the thread on which it is called terminates. Its name comes from the
concept of the calling thread waiting until the specified thread joins it. Additional forms of
join( ) allow you to specify a maximum amount of time that you want to wait for the specified
thread to terminate.


## Synchronization
* When two or more threads need access to a shared resource, they need some way to ensure
that the resource will be used by only one thread at a time. The process by which this is
achieved is called synchronization. As you will see, Java provides unique, language-level
support for it.
* Key to synchronization is the concept of the monitor (also called a semaphore). A monitor
is an object that is used as a mutually exclusive lock, or mutex. Only one thread can own a
monitor at a given time. When a thread acquires a lock, it is said to have entered the monitor.
All other threads attempting to enter the locked monitor will be suspended until the first
thread exits the monitor. These other threads are said to be waiting for the monitor. A thread
that owns a monitor can reenter the same monitor if it so desires.
* You can synchronize your code in either of two ways. Both involve the use of the
synchronized keyword

### Using Synchronized Methods
* Synchronization is easy in Java, because all objects have their own implicit monitor associated
with them. To enter an object’s monitor, just call a method that has been modified with the
synchronized keyword.
* you must serialize access to call( ). That is, you must restrict its
access to only one thread at a time. To do this, you simply need to precede call( )’s definition
with the keyword synchronized

### The synchronized Statement
While creating synchronized methods within classes that you create is an easy and effective
means of achieving synchronization, it will not work in all cases. To understand why, consider
the following. Imagine that you want to synchronize access to objects of a class that was not
designed for multithreaded access. That is, the class does not use synchronized methods.
Further, this class was not created by you, but by a third party, and you do not have access
to the source code. Thus, you can’t add synchronized to the appropriate methods within
the class. How can access to an object of this class be synchronized? Fortunately, the solution
to this problem is quite easy: You simply put calls to the methods defined by this class inside
a synchronized block.
* This is the general form of the synchronized statement:
```
synchronized(object) {
// statements to be synchronized
}
```
## Suspending, Resuming, and Stopping Threads
Sometimes, suspending execution of a thread is useful. For example, a separate thread can
be used to display the time of day. If the user doesn’t want a clock, then its thread can be
suspended. Whatever the case, suspending a thread is a simple matter. Once suspended,
restarting the thread is also a simple matter.
The mechanisms to suspend, stop, and resume threads differ between early versions of
Java, such as Java 1.0, and modern versions, beginning with Java 2. Although you should
use the modern approach for all new code, you still need to understand how these operations
were accomplished for earlier Java environments. For example, you may need to update or
maintain older, legacy code. You also need to understand why a change was made. For these
reasons, the next section describes the original way that the execution of a thread was controlled,
followed by a section that describes the modern approach.

## The Modern Way of Suspending, Resuming, and Stopping Threads
While the suspend( ), resume( ), and stop( ) methods defined by Thread seem to be a perfectly
reasonable and convenient approach to managing the execution of threads, they must not
be used for new Java programs. Here’s why. The suspend( ) method of the Thread class was
deprecated by Java 2 several years ago. This was done because suspend( ) can sometimes
cause serious system failures. Assume that a thread has obtained locks on critical data
structures. If that thread is suspended at that point, those locks are not relinquished. Other
threads that may be waiting for those resources can be deadlocked.
* The resume( ) method is also deprecated. It does not cause problems, but cannot be
used without the suspend( ) method as its counterpart.
* The stop( ) method of the Thread class, too, was deprecated by Java 2. This was done
because this method can sometimes cause serious system failures. Assume that a thread is
writing to a critically important data structure and has completed only part of its changes.
If that thread is stopped at that point, that data structure might be left in a corrupted state.
* Because you can’t now use the suspend( ), resume( ), or stop( ) methods to control a
thread, you might be thinking that no way exists to pause, restart, or terminate a thread.
But, fortunately, this is not true. Instead, a thread must be designed so that the run( ) method
periodically checks to determine whether that thread should suspend, resume, or stop its
own execution. Typically, this is accomplished by establishing a flag variable that indicates
the execution state of the thread. As long as this flag is set to “running,” the run( ) method
must continue to let the thread execute. If this variable is set to “suspend,” the thread must
pause. If it is set to “stop,” the thread must terminate. Of course, a variety of ways exist in
which to write such code, but the central theme will be the same for all programs.