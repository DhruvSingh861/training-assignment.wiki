# Functional Programing (Programing Paradigm)
* Functions are fundamental to code organization; they exist in all higher order programming languages. Generally, functional programming means using functions to the best effect for creating clean and maintainable software. More specifically, functional programming is a set of approaches to coding, usually described as a programming paradigm.
* using functional programing you can write software with less bugs in less time.
* in javascript, and all other functional programing languages, functions are values and you can exploit this by dividing your code into small simple functions and composing them together using **Higher Order Functions**  

   ![Capture](https://user-images.githubusercontent.com/79684954/220830165-d70d090a-63ba-40dd-b98d-eeb60bc000fb.JPG)  



## Types of Programing Paradigm
![types of programing paradigm](https://user-images.githubusercontent.com/79684954/221484887-72d2ff7b-10bd-4c2e-81ef-34312e82d52c.JPG)

## Why Functional Programming Matters ?
* While FP has generally been less popular than object-oriented programming, it has grown in popularity in recent years due to the rise of machine learning and big data. Functional programming is notable for its ability to efficiently parallelize pure functions. Code for data analysis workflows and tasks is easier to analyze, test, and maintain using the functional programming paradigm.

* Due to its pure nature, FP is ideally suited for analyzing extensive data sets and machine learning. Pure functions will always generate the same results, with no outside values to influence the final results. 

* Algorithms created using FP can also quickly identify and correct errors. Many programmers and software developers would rather work with a programming paradigm that is easy to debug because of its pure functions. 
* “Functional programming languages provide two new kinds of glue — higher-order functions and lazy evaluation. Using these glues, one can modularize programs in new and useful ways,” Hughes notes in his paper.

## Advantages of Functional Programming
* Modularity – As previously mentioned, functional programming is highly modular. This makes the resulting code shorter and easier to read. Anyone who has tried to decipher monolithic code would appreciate the simplicity. 
* You can implement lambda calculus in the program – You can use this to solve complex problems. 
* Contains many functional constructs – These include lazy map, lazy evaluation, and lists.
* Some programming languages support nested functions – This significantly improves the maintainability of the code.
* Problems are easier to pinpoint and solve – FP’s reliance on pure functions makes debugging and unit testing easier. Pure functions also prevent confusing issues and errors from developing in the code.
* Keeps concurrency safe – Code is thread-safe when no two concurrent processes try to access the same data simultaneously. This bug is a race condition. Since pure functions never share a state with other sections of the program, race conditions can’t occur. 



## Difference between functional programing and Object Oriented programing.
<html>
<body>
<!--StartFragment--><figure class="table" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 17px; vertical-align: baseline; display: block; text-align: justify; color: rgb(39, 50, 57); font-family: urw-din, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: 0.162px; orphans: 2; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">

Functional Programming | Object Oriented Programming
-- | --
This programming paradigm emphasizes on the use of functions where each function performs a specific task. | This programming paradigm is based on object oriented concept. Classes are used where instance of objects are created
Fundamental elements used are variables and functions.The data in the functions are immutable(cannot be changed after creation). | Fundamental elements used are objects and methods and the data used here are mutable data.
Importance is not given to data but to functions. | Importance is given to data rather than procedures.
It follows declarative programming model. | It follows imperative programming model.
It uses recursion for iteration. | It uses loops for iteration.
It is parallel programming supported. | It does not support parallel programming.
The statements in this programming paradigm does not need to follow a particular order while execution. | The statements in this programming paradigm need to follow an order i.e., bottom up approach while execution.
Does not have any access specifier. | Has three access specifiers namely, Public, Private and Protected.
To add new data and functions is not so easy. | Provides an easy way to add new data and functions.
No data hiding is possible. Hence, Security is not possible. | Provides data hiding. Hence, secured programs are possible.

</figure><div class="textBasedMannualAds_2" style="box-sizing: border-box; margin: 0px 0px 8px; padding: 5px; border: 0px; font-size: 12pt; vertical-align: baseline; background-color: var(--gfg-body-color); border-radius: 4px; min-height: 90px; color: rgb(39, 50, 57); font-family: urw-din, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: 0.162px; orphans: 2; text-align: left; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><br class="Apple-interchange-newline"><!--EndFragment-->
</body>
</html>


## Pure Functions
* Pure functions are functions that, given a specific input, will always return the same output. Pure functions are designed to not cause any side effects—for example, writing to the console, modifying an object, reassigning a variable, etc.
* The same input always gives the same output (idempotence), and has no side effects.
```
const myName = (name) => `Hello ${name}`;
myName("Leonardo") // Should always return "Hello Leonardo"
```



## Impure Functions
Some functions rely on data other than the arguments that you pass. These are the impure functions—functions that mutate or change any sort of data, variable, state outside. Impure functions are also known for returning different values.
```
let count = 0;
const increaseCount = (value) => count += value;
```



## Idempotent functions
An idempotent function, is one that, when you reapply the results to that function again, doesn't produce a different result.
```
/// Example of some Math.abs uses
Math.abs('-1');     // 1
Math.abs(-1);       // 1
Math.abs(null);     // 0

Math.abs(Math.abs(Math.abs('-1')));           // Still returns 1
Math.abs(Math.abs(Math.abs(Math.abs('-1')))); // Still returns 1
```


## Higher Order functions
A high-order function is a function that receives another function as a parameter or returns a function as a return value.
* Just like strings and numbers functions can be assigned to variables or passes into other functions. those functions are called higher order funtions.
* We can work with functions in JavaScript in a lot of different ways. For example:
  1. We can assign them in a variable as a value.
  2. We can pass them as arguments to other functions.
  3. We can return them as a return value of another function.
  4. We can include them in different data structures.  

* It’s very easy to identify if a function is in fact a higher-order function: If this function is receiving another function as a parameter (another term for this is “callback”), it is a higher-order function.
* functions that are passes into another functions are called **callback functions** beacause the host function will call back to them.  

   ![IMG20221026122234-ImResizer](https://user-images.githubusercontent.com/79684954/220830778-10264490-c7f8-4e0f-bbce-64b32a20dc92.jpg)  
   here we are writing only one line of logic.  
   filter() will loop through each item in the array and for each item it will going to pass that item into the callback function and expect the callback funtion to return either true or false to tell filter() weither or not this item should be in the new array.
* Example of higher order function:-  
   ![Capture2](https://user-images.githubusercontent.com/79684954/220831426-70d6cb57-bf64-4605-a594-fd3aa46664f7.JPG)  
   here filter() is a higher order function.




## Map
map() function expect callback function to return a transformed object.  
example :- we want to show only names of all animals.  

![Capture3](https://user-images.githubusercontent.com/79684954/220834072-04e10c0b-7127-4365-b630-abf088bd3ced.JPG)  

* Arrow functions is a new better and shorter syntax for functions in ECMAScript 6.  

![Capture4](https://user-images.githubusercontent.com/79684954/220834818-f55f191b-8463-4707-ac3e-664c998a1aef.JPG)  



## Reduce
* map(), filter(), reject() and find() are all list transformations, they turn your list into something else but they are preety specific.
* reduce() is a multi tool on list transformation. It can be used to perform any list transformations. we can use reduce() to implement functions like map(), reject() and find().
* example :- our mission is to summarize the sum.  

![Capture5](https://user-images.githubusercontent.com/79684954/220841570-966384dc-e2ef-4341-8b21-1cce71ecfffe.JPG)  

if we write ```console.log("hello",sum,order)``` inside the callback function then it will output :-  
![Capture6](https://user-images.githubusercontent.com/79684954/220842292-8cdc3b6f-6419-47a3-a110-63bd1c102bfc.JPG)



## Composition
it’s a process of combining multiple functions in a hierarchy to produce a new function or perform a computation.  
Composition is all about passing inputs from right to left, returning the output of one function as an input to another function.
```
const splitName = (name) => name.split('_').join(' ');
const returnNameCapitalized = (name) => name.toUpperCase();
console.log(returnNameCapitalized(splitName('leonardo_maldonado')));
```



## Closure
a closure gives you access to an outer function's scope from an inner function. In JavaScript, closures are created every time a function is created, at function creation time.
```
function makeFunc() {
  const name = "Mozilla";
  function displayName() {
    console.log(name);
  }
  return displayName;
}

const myFunc = makeFunc();
myFunc();
```



## Avoiding Shared state.
Shared state is any variable, object, or memory space that exists in a shared scope, or as the property of an object being passed between scopes. A shared scope can include global scope or closure scopes. Often, in object oriented programming, objects are shared between scopes by adding properties to other objects.
* The problem with shared state is that in order to understand the effects of a function, you have to know the entire history of every shared variable that the function uses or affects.
* The problem with shared state is that in order to understand the effects of a function, you have to know the entire history of every shared variable that the function uses or affects.
```
// With shared state, the order in which function calls are made
// changes the result of the function calls.
const x = {
  val: 2
};

const x1 = () => x.val += 1;

const x2 = () => x.val *= 2;

x1();
x2();

console.log(x.val); // 6

// This example is exactly equivalent to the above, except...
const y = {
  val: 2
};

const y1 = () => y.val += 1;

const y2 = () => y.val *= 2;

// ...the order of the function calls is reversed...
y2();
y1();

// ... which changes the resulting value:
console.log(y.val); // 5
```

* When you avoid shared state, the timing and order of function calls don’t change the result of calling the function. With pure functions, given the same input, you’ll always get the same output. This makes function calls completely independent of other function calls, which can radically simplify changes and refactoring. A change in one function, or the timing of a function call won’t ripple out and break other parts of the program.
```
const x = {
  val: 2
};

const x1 = x => Object.assign({}, x, { val: x.val + 1});

const x2 = x => Object.assign({}, x, { val: x.val * 2});

console.log(x1(x2(x)).val); // 5


const y = {
  val: 2
};

// Since there are no dependencies on outside variables,
// we don't need different functions to operate on different
// variables.

// this space intentionally left blank


// Because the functions don't mutate, you can call these
// functions as many times as you want, in any order, 
// without changing the result of other function calls.
x2(y);
x1(y);

console.log(x1(x2(y)).val); // 5
```


## Immutability
* Immutability is a powerful concept that helps you to prevent the creation of unexpected side effects in your codebase. It makes it easier for you to read and compose your code.

* Since JavaScript is a multi-paradigm language, it does not come with the guarantees that we have in functional programming languages where we can work correctly with the concept of immutability.

* To have immutable data in your application, you need to abandon a few methods, especially array methods such as fill, pop, sort, splice, unshift, reverse, push, etc.

* We have a few libraries that can help us with that—for example, Immutable.js. But sometimes we don’t want to use a third-party library, and that’s the moment that we should rely on vanilla JavaScript for it.

* Object.assign is the perfect method to work with immutable data. Let’s take as an example an object, and we want to create a new object from this object and modify only one property.
```
const car = {
  model: 'Tesla',
  year: 2020
  };

const newCar = car;
  newCar.model = 'Honda';
```
We are not using the [Object.assign](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/assign) method. When we change the newCar object we are also changing the old car object.

* Object.assign is an ES6 feature that copies one or more properties from one or more objects to a target object and returns it.
```
const car = {
  model: 'Tesla',
  year: 2020
  }
const newcar = Object.assign({}, car, {
  model: 'Honda'
  })
```



## Recursion in Functional Programming
We know JavaScript will let us write functions that take functions as arguments. So what if we want to use the actual function we’re writing and execute it in the context of running it.  

Is that even possible? You bet it is! For example, take the case of a simple while loop like this:
```
var counter = 10;
while(counter > 0) {
    console.log(counter--);
}
```
A recursive version of the same loop might look more like this:
```
var countdown = function(value) {
    if (value > 0) {
        console.log(value);
        return countdown(value - 1);
    } else {
        return value;
    }
};
countdown(10);
```
Our function has also avoided modifying the state of any variables, but has still taken advantage of a passed in value to control the recursion.



## Currying in Functional Programming
* Currying is another tool used heavily in functional code.
* **The arity of a function refers to how many arguments it receives.**
```
// Let's talk arity
function arity2(arg1, arg2){}             // Function has an arity of 2
function arity0(){}                       // Function has an arity of 0
function arity2(arg1, arg2, arg3, arg4){} // Function has an arity of 4
```

* Currying a function turns a function that has an arity of more than 1, to 1. It does this by returning an inner function to take the next argument. Here's an example:
```
function add(firstNum, secondNum){
	return firstNum + secondNum;
}

// Lets curry this function

function curryAdd(firstNum){
	return function(secondNum){
            return firstNum + secondNum;
    }
}
```
Essentially, it restructures a function so it takes one argument, but it then returns another function to take the next argument, as many times as it needs to.
### Why use currying?
The big benefit of currying is when you need to re-use the same function multiple times but only change one (or fewer) of the parameters. So you can save the first function call, something like this:
```
function curryAdd(firstNum){
	return function(secondNum){
            return firstNum + secondNum;
    }
}

let add10 = curryAdd(10);
add10(2); // Returns 12

let add20 = curryAdd(20);
add20(2); // Returns 22
```
Currying can also make your code easier to refactor. You don't have to change multiple places where you are passing in the wrong function arguments – just the one place, where you bound the first function call to the wrong argument.

## Functors
* A Functor is a container which can be mapped upon by a Unary function.
* When I say mapped upon, I mean that this container can be treated with a special function(say fmap or map) which applies any unary function to every content of this container and returns a container with the resulting values as its contents.
* Arrays in javascript is a perfect example of functors with special funtion called map.
```
[1,2,3,4].map(multiplyBy2)//=> [2,4,6,8]
```
* A map will not change the type of the container but it can change the type of its contents.
* a function, when called, returns a value. So in a way, it is containing our value, the only difference is that the value is dynamically computed.




