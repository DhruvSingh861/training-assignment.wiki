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

# Operators
Instanceof
Conditional
Logical
Arithmetic

# Control Flow Statements
For Loop
Enhanced For Loop
While Loop
Switch
Do Loop
Continue/Break
Labelled/Unlabelled Statements

# Exceptions
Using Try-Catch and Try-with-Resource
Finally
Exception Hierarchy
Creating a custom Exception

# Strings
String, StringBuilder and StringBuffer.
String manipulation and various methods on String class.
String and Memory

# Dates
Working with Dates, TimeZone
Date Parsing, Conversion

# Wrapper Classes
Using Wrapper Classes.
Creating Wrapper Objects.
Autoboxing
Wrapper Objects Conversion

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
Thread Interaction.