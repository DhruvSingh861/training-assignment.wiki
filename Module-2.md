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






## Creating Wrapper Objects.
## Autoboxing
## Wrapper Objects Conversion

# Garbage Collection
Java Memory Management Overview
Collections and Generics
HashCode and Equals methods.
Collections classes.
Comparator and Comparable interfaces.
Collections Sorting
Generics

# File IO
Understanding of various File related classes
Read/Write Files
Various IO Stream Classes and their usages.
Class Hierarchy of various File IO classes.

# Java Stream API
Lambda Expressions
Functional Interfaces
SupplierConsumer and BiConsumer
Predicate and BiPredicate
Function and BiFunction
UnaryOperator and BinaryOperator
Using Java Streams with Collections.

# Serialization
ObjectOutputStream and ObjectInputStream.
Object Graphs.
Using writeObject and readObject.

# Inner Classes
Regular Inner Classes
Method-Local Inner Class
Anonymous Inner Class
Static Inner Class

# Threads
Creating Threads and starting.
Thread States.
Sleep, notify, notifyAll, yield, join methods.
Synchronization.
Locks.
Thread Interaction.Primitive Type	Wrapper class
boolean	[Boolean](https://www.javatpoint.com/java-boolean)
char	[Character](https://www.javatpoint.com/post/java-character)
byte	[Byte](https://www.javatpoint.com/java-byte)
short	[Short](https://www.javatpoint.com/java-short)
int	[Integer](https://www.javatpoint.com/java-integer)
long	[Long](https://www.javatpoint.com/java-long)
float	[Float](https://www.javatpoint.com/java-float)
double	[Double](https://www.javatpoint.com/java-double)