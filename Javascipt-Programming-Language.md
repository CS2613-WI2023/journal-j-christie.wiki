![jsLogo][jsLogo]
# Introduction

JavaScript is a high-level, dynamically typed, interpreted programming language that is commonly used for web development. Its syntax is influenced by the **C language**, but it has many unique features and capabilities that make it a versatile language for a wide range of applications. In this comprehensive guide, we will dive into the syntax and **semantics** of JavaScript, the **data structures, and libraries** available, the **supported programming paradigms**, and what lies **under the hood**.

For more information see these links:

[https://developer.mozilla.org/en-US/docs/Web/JavaScript](https://developer.mozilla.org/en-US/docs/Web/JavaScript)

[https://stackoverflow.com/questions/32476680/what-does-it-mean-that-javascript-is-dynamic](https://stackoverflow.com/questions/32476680/what-does-it-mean-that-javascript-is-dynamic)


# Data Structures and Libraries


## Synapsis:

JavaScript has several built-in data types, including **numbers**, **strings**, **booleans**, **promises**, and **null/undefined values**. It also supports **arrays**, **objects**, and **functions** as **first-class citizens**. In addition, there is a vast array of libraries and frameworks available for JavaScript, such as [**jQuery**](https://jquery.com/), [**React**](https://reactjs.org/), and [**Vue.js**](https://vuejs.org/).

To effectively use **JavaScript**, it is important to be familiar with the different data structures available and the standard and specialized libraries available. By combining the right data structures and libraries, you can build complex and dynamic applications with ease.

For more information please see these links:

[https://www.freecodecamp.org/news/data-structures-in-javascript-with-examples/](https://www.freecodecamp.org/news/data-structures-in-javascript-with-examples/)

[https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures)

[https://www.geeksforgeeks.org/what-is-first-class-citizen-in-javascript/](https://www.geeksforgeeks.org/what-is-first-class-citizen-in-javascript/)


## First-class Citizens:

A **"first-class citizen"** (also known as a **first-class object**) is an entity that can be manipulated and used like any other value in the language. This means that a first-class citizen can be:

**1.**	Assigned to a variable: A first-class citizen can be stored in a variable, just like a number, string, or boolean value.

**2.**	Passed as an argument to a function: A first-class citizen can be passed as an argument to a function, just like any other value.

**3.**	Returned from a function: A first-class citizen can be returned from a function as a result, just like any other value.

**4.**	Stored in an array: A first-class citizen can be stored in an array, just like any other value.


In JavaScript, functions are first-class citizens, which means they can be manipulated and used in the same ways as any other value. This allows for the creation of higher-order functions, which are functions that take other functions as arguments or return functions as results. This is a powerful feature of JavaScript that enables functional programming and makes the language highly expressive and flexible.

**In conclusion**, a first-class citizen in JavaScript is an entity that can be manipulated and used like any other value in the language, and functions are first-class citizens in JavaScript.

## Numbers:

A number is a data type that represents a numerical value. Numbers in JavaScript can be either integers (whole numbers) or floating-point numbers (numbers with a decimal point).
Numbers in JavaScript are represented using the IEEE 754 standard for floating-point arithmetic, which allows for the representation of a wide range of values. You can perform arithmetic operations, such as addition, subtraction, multiplication, and division, on numbers in JavaScript, and you can also compare numbers using comparison operators, such as `<`, `>`, `<=`, `>=`, `==`, and `!=`.
Numbers in JavaScript can be written using either **decimal** (base 10) or **hexadecimal** (base 16) notation. Decimal notation uses the familiar digits 0 through 9, and hexadecimal notation uses the digits 0 through 9 and the letters A through F. To write a number in hexadecimal notation, you prefix the number with 0x.

Here are some examples of numbers in JavaScript:
 ```javascript
42        // an integer
3.14      // a floating-point number
0xFF      // a hexadecimal number
1e6       // a number with exponential notation
```

**In conclusion**, a number in JavaScript is a data type that represents a numerical value and can be either an integer or a floating-point number.

## Strings:
A string is a data type that represents a sequence of characters. Strings are used to represent text, such as names, addresses, or messages.
Strings in JavaScript can be declared using either single quotes `'` or double quotes `"`. You can include special characters, such as newlines or quotes, within a string by escaping them with a backslash `\`. Here are some examples of strings in JavaScript:
 ```javascript
const name = "John Doe";
const address = '123 Main St.';
const message = "Hello,\nThis is a message.";
```
You can concatenate (combine) strings in JavaScript using the `+` operator. Here's an example:
 ```javascript
const fullName = firstName + " " + lastName;
```
You can also use template literals (introduced in ECMAScript 6) to concatenate strings in a more readable way. Template literals use backticks **(`)**  instead of quotes, and expressions within the template literal are evaluated and included in the result. Here's an example:
 ```javascript
const firstName = "John";
const lastName = "Doe";
const fullName = `${firstName} ${lastName}`;
console.log(fullName);  // outputs "John Doe"
```

Strings in JavaScript have a number of useful methods for working with text, such as `length` (to get the length of the string), `indexOf` (to find the position of a substring), `substring` (to extract a portion of the string), and `toLowerCase` and `toUpperCase` (to convert the string to lowercase or uppercase, respectively). Here's an example that demonstrates some of these methods:
 ```javascript
const message = "Hello, world!";
console.log(message.indexOf("world"));  // outputs 7
console.log(message.substring(7, 12));  // outputs "world"
```

**In conclusion**, Strings in JavaScript are a data type that represent a sequence of characters, and can be declared using either **single quotes or double quotes**. Strings have a number of useful methods for working with text, such as `length`,`indexOf`, `substring`, `toLowerCase`, and `toUpperCase`.


## Boolean:

A **boolean** is a data type that represents a logical value, either _**true**_ or _**false**_. Booleans are used to represent **binary decisions**, such as whether a condition is met or not.

Booleans in JavaScript can be declared using the keywords _**true**_ and _**false**_. You can perform operations on **booleans** using **logical operators**, such as `&&` (and), `||` (or), and `!` (not). 
Here are some examples of booleans in JavaScript:
 ```javascript
const isTrue = true;
const isFalse = false;

console.log(isTrue && isFalse);  // outputs false
console.log(isTrue || isFalse);  // outputs true
console.log(!isTrue);            // outputs false
```


Booleans are often used to control the flow of a program, such as in an if statement:
 ```javascript
const isTrue = true;

if (isTrue) {
  console.log("The condition is true.");
} else {
  console.log("The condition is false.");
}
```
In this example, the if statement checks the value of `isTrue`, and runs the code in the first block `console.log("The condition is true.");` if it's _**true**_, and the code in the second block `console.log("The condition is false.");` if it's _**false**_.

**In conclusion**, a **boolean **in JavaScript is a data type that represents a logical value, either _**true**_ or _**false**_, and can be used to perform operations using logical operators, such as `&&`, `||`, and `!`. Booleans are often used to control the flow of a program.


## Promises:

A **Promise** is an object representing the eventual completion or failure of an asynchronous operation. **Promises** are used to handle **asynchronous** code and provide a way to register **callbacks** to be called when the asynchronous operation completes or fails.

![promise flow chart ](https://miro.medium.com/max/1280/1*IL7o_eRE_9b8m4cUqQvagg.png)

**Promises** in JavaScript are created using the Promise constructor, which takes a function as an argument. The function is called with two arguments, resolve and reject, which are used to signal the completion or failure of the asynchronous operation. 
Here's an example of creating a Promise:
 ```javascript
const myPromise = new Promise((resolve, reject) => {
  setTimeout(() => {
    resolve("The operation was successful.");
  }, 1000);
});
```
**In this example**, a Promise is created that represents an asynchronous operation that takes one second to complete. The operation is simulated using `setTimeout`, which calls the `resolve` function after one second, signaling the completion of the operation.


To use a **Promise**, you call its `then` method, which takes two functions as arguments: the first function is called when the Promise resolves (i.e., the asynchronous operation completes successfully), and the second function is called when the Promise is rejected (i.e., the asynchronous operation fails). 
Here's an example of using a Promise:
 ```javascript
myPromise.then(
  result => console.log(result),
  error => console.error(error)
);
```
**In this example**, the then method is called on myPromise, and two functions are passed as arguments: the first function logs the result of the Promise to the console, and the second function logs any errors to the console.


**Promises can be chained together** using the then method, allowing you to perform multiple asynchronous operations in sequence. Here's an example of chaining Promises:
 ```javascript
myPromise
  .then(result => {
    console.log(result);
    return new Promise((resolve, reject) => {
      setTimeout(() => {
        resolve("Another operation was successful.");
      }, 1000);
    });
  })
  .then(result => console.log(result))
  .catch(error => console.error(error));
```
**In this example**, the first then method is called on `myPromise`, and returns a `new Promise` that represents another **asynchronous** operation. This new Promise is then passed to the next then method, which logs the result to the console. The `catch` method is used to catch any **errors** that occur during the asynchronous operations.

**In conclusion**, a Promise in JavaScript is an object representing the eventual completion or failure of an asynchronous operation, and is **used to handle asynchronous code** and provide a way to register callbacks to be called when the asynchronous operation completes or fails. Promises are created using the Promise constructor, and are used by calling their then and catch methods, and can be chained together using the then method.


## Null/Undefined:

**null and undefined** are special values that represent the absence of a value.

`undefined` is a value that is automatically assigned to a variable when it is declared, but no value is explicitly assigned to it. Here's an example:
 ```javascript
let x;
console.log(x);  // outputs "undefined"
```

`null` is a value that represents the intentional absence of any object value. It can be assigned to a variable to explicitly indicate that the variable has no value. 
Here's an example:
 ```javascript
let x = null;
console.log(x);  // outputs "null"
```

Both null and undefined are **falsy** values, meaning that they evaluate to **false** when used in a **boolean** context. 
Here's an example:
 ```javascript
if (!x) {
  console.log("x is falsy");
}
```
**In this example**, the if statement checks the value of `x`, and runs the code in the block `console.log("x is falsy");` if x is falsy (i.e., if it is null or undefined).

You can use the equality operator `==` or the identity operator `===` to compare values to null or undefined. The equality operator `==` performs type coercion, so it considers null equal to undefined. The identity operator `===` performs strict equality, so it only considers null equal to null and undefined. 
Here's an example:
 ```javascript
console.log(x == null);  // outputs "true"
console.log(x === null);  // outputs "true"
console.log(x == undefined);  // outputs "true"
console.log(x === undefined);  // outputs "true" equal to undefined. Here's an example:
```

**In conclusion**, `null` and `undefined` are special values in **JavaScript** that represent the absence of a value. undefined is automatically assigned to a variable when it is declared but no value is explicitly assigned to it, and null is a value that represents the intentional absence of any object value. Both null and undefined are **falsy** values and can be compared using the equality operator `==` or the identity operator `===`.


## Arrays:

An **array** is a data structure that represents a collection of elements, which can be of any type (**numbers**, **strings**, **objects**, etc.). Arrays are used to store multiple values in a single variable.

**Arrays** in **JavaScript** are created using square brackets `[]`, with each element separated by a comma. 
Here's an example of creating an array:
 ```javascript
const numbers = [1, 2, 3, 4, 5];
const names = ["John", "Jane", "Jim"];
const mixed = [1, "John", true];
```
**In this example**, three arrays are created: numbers is an array of numbers, names is an array of strings, and mixed is an array of a mixture of different types.

You can access individual elements in an array using square brackets and an index, which starts at 0. Here's an example of accessing elements in an array:
 ```javascript
console.log(numbers[0]);  // outputs "1"
console.log(names[1]);    // outputs "Jane"
console.log(mixed[2]);    // outputs "true"
```
**In this example**, the first **element** of `numbers` is accessed and logged to the console, the second element of names is accessed and logged to the console, and the third element of mixed is accessed and logged to the console.

**Arrays** in JavaScript have a number of useful methods for working with collections of data, such as `length` (to get the length of the array), `push` (to add elements to the end of the array), `pop` (to remove the last element from the array), `shift` (to remove the first element from the array), and `unshift` (to add elements to the beginning of the array). Here's an example that demonstrates some of these methods:
 ```javascript
console.log(numbers.length);  // outputs "5"
numbers.push(6);
console.log(numbers);  // outputs "[1, 2, 3, 4, 5, 6]"
numbers.pop();
console.log(numbers);  // outputs "[1, 2, 3, 4, 5]"
numbers.unshift(0);
console.log(numbers);  // outputs "[0, 1, 2, 3, 4, 5]"
numbers.shift();
console.log(numbers);  // outputs "[1, 2, 3, 4, 5]"
```
**In this example**, the length property of numbers is accessed and logged to the console, elements are added and removed from the end and beginning of numbers using `push`, `pop`, `unshift`, and `shift`, and the resulting array is logged to the console after each operation.

**In conclusion**, an array in JavaScript is a data structure that represents a collection of elements, which can be of any type. Arrays are created using square brackets, and individual elements can be accessed using square brackets and an index. Arrays have a number of useful methods for working with collections of data, such as length, push, pop, shift, and unshift.


## Objects:

An **object** is a data structure that represents a collection of **key-value pairs**. Objects are used to store and organize data, and are similar to arrays, but instead of using indexes to access elements, objects use properties **(keys)** to access values.

Objects in JavaScript are created using curly braces `{}`, with properties separated by **commas**. Properties are represented as key-value pairs, with the **key followed by a colon** and the value. 
Here's an example of creating an object:
 ```javascript
const person = {
  name: "John Doe",
  age: 30,
  isMarried: true
};
```
**In this example,** an object named person is created with three properties: `name`, `age`, and `isMarried`.

You can access the values of an object using dot notation `object.property` or bracket notation `object["property"]`. 
Here's an example of accessing the values of an object:
 ```javascript
console.log(person.name);  // outputs "John Doe"
console.log(person["age"]);  // outputs "30"
console.log(person.isMarried);  // outputs "true"
```
**In this example,** the values of the name, age, and `isMarried` properties of the person object are accessed and logged to the console.

You can add, modify, and delete properties of an object using assignment `object.property = value` or bracket notation `object["property"] = value`. Here's an example of modifying the properties of an object:
 ```javascript
person.name = "Jane Doe";
person.age = 31;
person.isMarried = false;
console.log(person);  // outputs "{ name: 'Jane Doe', age: 31, isMarried: false }"
delete person.isMarried;
console.log(person);  // outputs "{ name: 'Jane Doe', age: 31 }"
```
**In this example**, the values of the name and age properties of the person object are modified, and the `isMarried` property is deleted. The resulting object is logged to the console after each operation.

**In conclusion**, an object in JavaScript is a data structure that represents a collection of key-value pairs, and is used to store and organize data. **Objects** are created using curly braces, and values can be accessed using dot notation or bracket notation. Properties can be added, modified, and deleted using assignment or bracket notation, and the delete operator.


## Functions:

**A function** is a block of code that can be executed one or more times. **Functions** are used to encapsulate a piece of code that can be reused throughout your program, and to organize your code into smaller, more manageable units.

Functions in JavaScript are declared using the `function` **keyword**, followed by a **name** (which is optional), a list of **parameters** in parentheses (which is also optional), and a body of code in curly braces. 
Here's an example of declaring a function:
 ```javascript
function greet(name) {
  console.log("Hello, " + name + "!");
}
```
**In this example,** a function named greet is declared, which takes a single parameter named name. The function logs a greeting to the console, using the value of the name parameter.

To call a function, you simply write the name of the function, followed by its arguments in parentheses. 
Here's an example of calling a function:
 ```javascript
greet("John");  // outputs "Hello, John!"
```
**In this example,** the greet function is called with the argument "John", and the greeting is logged to the console.

Functions in JavaScript can return values using the return keyword. The return keyword is used to specify the value that should be returned by the function. Here's an example of a function that returns a value:
 ```javascript
function add(a, b) {
  return a + b;
}
```
**In this example**, a function named add is declared, which takes two parameters named a and b. The function returns the sum of a and b.

Functions can also be assigned to variables, and passed as arguments to other functions. This allows you to create reusable and composable code. 
Here's an example of a function that takes another function as an argument:
 ```javascript
function callFunction(fn, x) {
  return fn(x);
}

const square = x => x * x;
console.log(callFunction(square, 5));  // outputs "25"
```
**In this example,** a function named `callFunction` is declared, which takes two arguments: a function `fn`, and a value `x`. The function calls the `fn` function with the `x` value and returns the result. A second function named `square` is declared that takes a single argument `x` and returns its square. The `square` function is then passed as the first argument to `callFunction`, and the result is logged to the console.

**In conclusion**, a function in JavaScript is a block of code that can be executed one or more times, and is used to encapsulate a piece of code that can be reused throughout your program. Functions are declared using the function keyword, and can take parameters, return values, and be assigned to variables or passed as arguments to other functions.


# Syntax and Semantics



## Synapsis:

JavaScript is a loosely typed language, which means that variables do not need to be declared with a specific data type. This allows for greater flexibility in coding, but it can also lead to unexpected results if not used properly. To effectively use JavaScript, it is crucial to understand its basic syntax and structure, including the use of variables, data types, arrays, objects, and functions.
One of the handiest features of JavaScript is its ability to handle dynamic values, making it easy to manipulate data on the fly. However, this feature can also be easily abused if not used carefully. It is important to understand the scope of variables and how to properly handle errors to prevent unintended consequences.

for more information see these links:

[https://xiaoyunyang.medium.com/javascript-is-a-loosely-typed-language-meaning-you-dont-have-to-specify-what-type-of-information-137408d54fc7](https://xiaoyunyang.medium.com/javascript-is-a-loosely-typed-language-meaning-you-dont-have-to-specify-what-type-of-information-137408d54fc7)

[https://www.w3schools.com/js/js_syntax.asp](https://www.w3schools.com/js/js_syntax.asp)

[https://www.digitalocean.com/community/tutorials/understanding-syntax-and-code-structure-in-javascript](https://www.digitalocean.com/community/tutorials/understanding-syntax-and-code-structure-in-javascript)


## Semantics 

The semantics of JavaScript refer to the meaning and interpretation of the language's constructs and statements. Here are some of the key points to note about JavaScript's semantics:

### Loose Typing: 
JavaScript uses a loose typing system.

Loose typing in JavaScript allows for greater flexibility and ease of use in your code, as it allows variables to change type dynamically and automatically converts values between types as needed. This means that the type of a variable can change dynamically at runtime, and that type coercion can occur automatically when values of different types are used together in expressions.
Here's an example that demonstrates the usefulness of loose typing:
 ```javascript
let x = 42;
console.log(typeof x);  // outputs "number"

x = "Hello, world!";
console.log(typeof x);  // outputs "string"

x = true;
console.log(typeof x);  // outputs "boolean"
```
**In this example**, the variable `x` is first assigned the value `42`, which is a number. The `typeof` operator is used to determine the type of the variable, and it outputs "number". The variable `x` is then reassigned the value `"Hello, world!"`, which is a `string`, and the `typeof` operator outputs `"string"`. Finally, the variable `x` is reassigned the value `true`, which is a `boolean`, and the `typeof` operator outputs `"boolean"`.

Another example of the usefulness of loose typing is automatic type conversion:
 ```javascript
let x = "42";
let y = Number(x);
console.log(typeof x);  // outputs "string"
console.log(typeof y);  // outputs "number"
```
**In this example**, the variable `x` is assigned the value `"42"`, which is a string. The `Number` function is then used to convert the `string` to a number, and the result is stored in the variable `y`. The `typeof` operator is used to determine the type of each variable, and it outputs `"string"` for `x` and `"number"` for `y`.

### Dynamic Object Model: 
JavaScript has a dynamic object model 

The dynamic object model in JavaScript allows for greater flexibility and ease of use in your code, as it allows you to add, modify, and delete properties and methods of objects at runtime. 
Here's an example that demonstrates the usefulness of the dynamic object model:
 ```javascript
let person = {
  name: "John Doe",
  age: 30
};
console.log(person.name);  // outputs "John Doe"
console.log(person.age);  // outputs 30

person.email = "john.doe@example.com";
console.log(person.email);  // outputs "john.doe@example.com"

delete person.age;
console.log(person.age);  // outputs undefined
```
**In this example**, an object named person is created with two properties: name and age. The values of these properties are accessed using dot notation, and they are output to the console. A new property named email is then added to the person object, and its value is accessed and output to the console. Finally, the age property is deleted from the person object, and its value is accessed and output to the console.

Another example of the usefulness of the dynamic object model is inheritance:
 ```javascript
let person = {
  name: "John Doe",
  age: 30
};

let employee = Object.create(person);
employee.email = "john.doe@example.com";
console.log(employee.name);  // outputs "John Doe"
console.log(employee.age);  // outputs 30
console.log(employee.email);  // outputs "john.doe@example.com"
```
**In this example**, an object named person is created with two properties: name and age. An object named employee is then created using the Object.create method, and it inherits from the person object. A new property named email is then added to the employee object, and its value is accessed and output to the console, along with the values of the inherited properties name and age.

### Prototype-based Inheritance: 
JavaScript uses a prototype-based inheritance model.

Prototype-based inheritance in JavaScript allows you to create new objects that inherit properties and methods from other objects, without the need for classes. This allows for greater flexibility and ease of use in your code, as you can reuse and extend existing objects to create new objects. 
Here's an example that demonstrates the usefulness of prototype-based inheritance:
 ```javascript
let person = {
  name: "John Doe",
  age: 30,
  greet: function() {
    console.log("Hello, my name is " + this.name);
  }
};

let employee = Object.create(person);
employee.email = "john.doe@example.com";
employee.greet = function() {
  console.log("Hello, my name is " + this.name + " and my email is " + this.email);
};

person.greet();  // outputs "Hello, my name is John Doe"
employee.greet();  // outputs "Hello, my name is John Doe and my email is john.doe@example.com"
```
**In this example**, an object named `person` is created with two properties: `name` and `age`, and a method named `greet`. An object named `employee` is then created using the `Object.create` method, and it inherits from the `person` object. A new property named `email` is then added to the `employee` object, and a new `greet` method is added that **extends** the `greet` method of the `person` object by including the value of the `email` property. The `greet` methods of both the `person` and `employee` objects are then called, and their output is displayed to the console.

Prototype-based inheritance in JavaScript allows you to create new objects that inherit properties and methods from other objects, without the need for classes. This can simplify your code and reduce the amount of boilerplate code you need to write, as you can reuse and extend existing objects to create new objects.

### Closures: 
JavaScript supports closures. 

Closures in JavaScript allow you to capture the state of a function and its surrounding scope, even after the surrounding scope has returned. This allows you to create functions that can remember their state and be used later, even in different contexts. 
Here's an example that demonstrates the usefulness of closures:
 ```javascript
function createCounter() {
  let count = 0;
  return function() {
    count++;
    console.log(count);
  };
}

let counter1 = createCounter();
let counter2 = createCounter();

counter1();  // outputs 1
counter1();  // outputs 2
counter2();  // outputs 1
counter1();  // outputs 3
```
**In this example**, a function named `createCounter` is defined that returns another function. The inner function captures the state of the variable `count` and the outer function, even after the outer function has returned. Two separate instances of the counter are created using the `createCounter` function, and they are stored in the variables `counter1` and `counter2`. Each of the counters is then called, and they each maintain their own separate count, which is displayed to the console.

Closures in JavaScript allow you to capture the state of a function and its surrounding scope, even after the surrounding scope has returned. This can be useful for creating functions that can remember their state and be used later, even in different contexts.

### Event-driven Programming: 
JavaScript is often used in event-driven programming. 

Event-driven programming in JavaScript allows you to write code that responds to user and system events, such as mouse clicks, key presses, and network events. This allows you to create dynamic, interactive web pages and applications. 
Here's an example that demonstrates the usefulness of event-driven programming:
 ```javascript
let button = document.getElementById("myButton");
button.addEventListener("click", function() {
  console.log("Button was clicked!");
});
```
**In this example**, a button element with the id `myButton` is selected using the `getElementById` method. An event listener is then added to the button using the `addEventListener` method, which listens for the click event. When the button is clicked, the function inside the `addEventListener` method is called, and it outputs the message `"Button was clicked!"` to the console.

Event-driven programming in JavaScript allows you to write code that responds to user and system events, such as mouse clicks, key presses, and network events. This can be useful for creating dynamic, interactive web pages and applications, and it is a key aspect of web development with JavaScript


### Asynchronous Execution: 
JavaScript supports asynchronous execution.

Asynchronous execution in JavaScript allows you to run long-running or blocking operations, such as network requests or disk I/O, without freezing the user interface. This allows you to create responsive and fast web pages and applications, as the user can continue to interact with the page while the background operations are executing. 
Here's an example that demonstrates the usefulness of asynchronous execution:
 ```javascript
let button = document.getElementById("myButton");
button.addEventListener("click", function() {
  console.log("Button was clicked!");
  setTimeout(function() {
    console.log("This message is displayed after 2 seconds");
  }, 2000);
  console.log("This message is displayed immediately after the button was clicked");
});
```
**In this example**, a button element with the id `myButton` is selected using the `getElementById` method. An event listener is then added to the button using the `addEventListener` method, which listens for the click event. When the button is clicked, the function inside the `addEventListener` method is called, and it outputs the message `"Button was clicked!"` to the console. The `setTimeout` function is then called, which schedules a function to be executed after a specified number of milliseconds. In this case, the function is scheduled to be executed after 2 seconds. The message `"This message is displayed immediately after the button was clicked"` is then output to the console. After 2 seconds have passed, the function scheduled by `setTimeout` is executed, and it outputs the message `"This message is displayed after 2 seconds"` to the console.

Asynchronous execution in JavaScript allows you to run long-running or blocking operations, such as network requests or disk I/O, without freezing the user interface. This can be useful for creating responsive and fast web pages and applications, as the user can continue to interact with the page while the background operations are executing. This is an important aspect of web development with JavaScript.

### First-class Functions: 
JavaScript supports first-class functions.

First-class functions in JavaScript allow you to treat functions as values that can be assigned to variables, passed as arguments to other functions, and returned as values from functions. This allows you to write more flexible and reusable code, as you can manipulate functions in the same way that you manipulate other values such as numbers, strings, and objects. 
Here's an example that demonstrates the usefulness of first-class functions:
 ```javascript
let greet = function(name) {
  return "Hello, " + name;
};

let sayHello = function(greetingFunction, name) {
  console.log(greetingFunction(name));
};

sayHello(greet, "John Doe");  // outputs "Hello, John Doe"
```
**In this example**, a function named `greet` is defined that takes a `name` argument and returns a greeting `string`. A function named `sayHello` is then defined that takes two arguments: a `greetingFunction` and a `name`. The `sayHello` function then calls the `greetingFunction` with the name argument and outputs the result to the console. The greet function is then passed as the `greetingFunction` argument to the `sayHello` function, along with the name `"John Doe"`. When the `sayHello` function is called, it calls the greet function with the `"John Doe"` argument and outputs the greeting `string` `"Hello, John Doe"` to the console.

First-class functions in JavaScript allow you to treat functions as values that can be assigned to variables, passed as arguments to other functions, and returned as values from functions. This can be useful for writing more flexible and reusable code, as you can manipulate functions in the same way that you manipulate other values such as numbers, strings, and objects. This is a key aspect of functional programming with JavaScript.


**In conclusion**, the semantics of JavaScript play a crucial role in the behavior and functionality of the language. Understanding the meaning and interpretation of the language's constructs and statements is essential for writing effective and efficient JavaScript code.

## Syntax

The syntax of JavaScript is similar to that of other C-style programming languages, and uses a mix of statements, expressions, and operators to define the behavior of the program. 
For example, the following code defines a simple function that calculates the sum of two numbers:
 ```javascript
function sum(a, b) {
  return a + b;
}
```
**In this example**, the function keyword is used to define the function, and the parameters a and b are specified in parentheses. The function body is defined in curly braces, and the return keyword is used to specify the value that should be returned by the function.

The **syntax** of JavaScript is the set of rules and conventions that define how JavaScript code should be written and structured. Here are some of the most important things to note about the syntax of JavaScript:

### **Semicolons**
JavaScript uses semicolons to separate statements. While JavaScript can automatically insert semicolons in some cases, it's a good practice to use them explicitly to avoid any potential ambiguity.

### **Variables**
Variables in JavaScript are declared using the `var`, `let`, or `const` keywords. The `var` keyword is used to declare function-scoped variables, while the `let` and `const` keywords are used to declare block-scoped variables.

### **Data types**
JavaScript is a loosely-typed language, which means that you don't need to declare the type of a variable before you use it. JavaScript supports several data types, including **numbers**, **strings**, **booleans**, **objects**, **arrays**, and **symbols**.

### **Functions**
Functions in JavaScript are first-class citizens, which means they can be assigned to variables, passed as arguments to other functions, and returned as values from functions. Functions are declared using the `function` keyword, and they can be invoked using parentheses after the function name.

### **Objects**
JavaScript supports object-oriented programming, and objects are used to store and organize data and behavior. Objects are created using the object literal notation `{}`, or by using the `Object` constructor. **Properties** and **methods** of objects can be accessed using the dot notation `.` or square bracket notation `[]`.

### **Arrays**
JavaScript arrays are used to store ordered collections of values. Arrays are created using square brackets `[]`, and elements of arrays can be accessed using their index. JavaScript arrays also have a rich set of built-in methods, such as `map`, `filter`, and `reduce`, that allow you to manipulate arrays in a functional style.

### **Loops and conditionals**
JavaScript provides several ways to control the flow of your program, including **loops** and **conditionals**. The for loop and the while loop are used to repeat a block of code multiple times, while the if statement and the switch statement are used to conditionally execute code based on the value of an expression. 
See figure 1 for a brief overview:



![fig.1][conditional-flowchart]
fig.1





Here's an example that demonstrates how to use a loop and a conditional statement in JavaScript:
 ```javascript
let numbers = [1, 2, 3, 4, 5];

for (let i = 0; i < numbers.length; i++) {
  let number = numbers[i];

  if (number % 2 === 0) {
    console.log(number + " is even");
  } else {
    console.log(number + " is odd");
  }
}
```
**In this example**, we use a `for` loop to iterate over an array of numbers. For each iteration of the loop, we use a conditional statement (`if`...`else`) to determine if the current number is even or odd. If the number is even, we log a message to the console indicating that the number is even. If the number is odd, we log a message to the console indicating that the number is odd.

The `if`...`else` statement uses the modulo operator `%` to determine if the number is even or odd. The modulo operator returns the remainder of dividing one number by another. In this case, we are dividing the number by 2 and checking if the remainder is 0. If the remainder is 0, the number is even, and if the remainder is not 0, the number is odd.

By using a loop and a conditional statement together, we are able to process each number in the array and perform different actions based on the value of each number. This is a common pattern in programming, and it is a powerful way to control the flow of your program and make it more dynamic and interactive.

**In conclusion**, the syntax of JavaScript is the set of rules and conventions that define how JavaScript code should be written and structured. Understanding the syntax of JavaScript is an important part of becoming a proficient JavaScript developer, as it will help you write clear, readable, and maintainable code.


# Supported Paradigms


## Synapsis:

JavaScript supports several programming paradigms, including **object-oriented**, **functional**, and **procedural** programming. It also supports **declarative** and **imperative** programming styles. JavaScript uses** pass-by-value** semantics, but objects are passed by **reference**. The language also supports **dynamic typing**, meaning that the type of a variable can change during runtime.
One of the most important features of JavaScript is its support for **object-oriented programming**. This allows for the creation of objects and classes and supports **inheritance** and **polymorphism**. JavaScript also has functional capabilities, including the use of **closures**, **higher-order functions**, and the **this** keyword.


## **Supported paradigms**

### Imperative Programming: 
Imperative programming is a programming paradigm that emphasizes the description of the steps the computer should take to achieve a certain task. The main aspects of imperative programming are:

**Variables**: Imperative programming uses variables to store values that can be manipulated throughout the program's execution. In JavaScript, variables can be declared using the var, let, or const keywords.

**Control Structures**: Imperative programming uses control structures, such as if statements, for loops, and while loops, to control the flow of the program. JavaScript supports all of these control structures, allowing you to make decisions and repeat actions based on the values of variables.

**Procedures**: Imperative programming uses procedures, also known as functions, to encapsulate a block of code that can be reused throughout the program. JavaScript supports functions, which can be declared using the function keyword and can accept parameters and return values.

**Mutable State**: Imperative programming allows you to change the state of the program, such as the values stored in variables, throughout the program's execution. JavaScript supports mutable state, allowing you to change the values stored in variables as the program executes.

### Object-Oriented Programming (OOP): 
Object-Oriented Programming (OOP) is a programming paradigm based on the concept of **"objects"**, which can contain data and code that manipulates the data. 

**The main aspects of OOP are:**

**Objects**: Objects are instances of classes and represent real-world entities, such as a person, a bank account, or a car. In JavaScript, objects can be created using object literals or by using a constructor function.

**Classes**: Classes define the blueprint for objects, specifying the attributes and behavior that objects of that class will have. In JavaScript, classes can be created using class declarations or class expressions, and objects can be created using the `new` operator.
In JavaScript, classes can be declared using class declarations or class expressions. 
Here's an example of declaring a class using a class declaration:
 ```javascript
class Person {
  constructor(name, age) {
    this.name = name;
    this.age = age;
  }

  sayHello() {
    console.log(`Hello, my name is ${this.name} and I am ${this.age} years old.`);
  }
}
```
**In this example**, we have defined a class called `Person` with a constructor that takes two parameters: `name` and `age`. The constructor sets the name and age properties of the object.

We have also defined a method called `sayHello` that outputs a message to the console. To create an instance of the Person class, you can use the new operator:
 ```javascript
const person = new Person("John Doe", 30);
person.sayHello();
```
This will create a new instance of the `Person` class and call its `sayHello` method, which will output the message `"Hello, my name is John Doe and I am 30 years old"`. to the console.

**Inheritance**: Inheritance allows one class to inherit the properties and methods of another class, allowing you to create new classes that are specialized versions of existing classes. In JavaScript, inheritance is achieved through prototype-based inheritance, where objects can inherit from other objects. 
To demonstrate inheritance, let's extend the Person class from the previous example and create a new class called Student:
 ```javascriptclass Student extends Person {
  constructor(name, age, major) {
    super(name, age);
    this.major = major;
  }

  sayHello() {
    console.log(`Hello, my name is ${this.name} and I am ${this.age} years old. I am studying ${this.major}.`);
  }
}
```
**In this example**, the `Student` class extends the `Person` class using the `extends` keyword. This means that the `Student` class will inherit all the properties and methods of the `Person` class. The `Student` class also has its own constructor, which takes an additional parameter major, and its own implementation of the `sayHello` method, which adds the student's major to the message.

To create an instance of the `Student` class, you can use the `new` operator in the same way as with the `Person` class:
 ```javascript
const student = new Student("Jane Doe", 25, "Computer Science");
student.sayHello();
```
This will create a new instance of the `Student` class and call its `sayHello` method, which will output the message `"Hello, my name is Jane Doe and I am 25 years old. I am studying Computer Science."` to the console.

**Encapsulation**: Encapsulation is a fundamental concept in Object-Oriented Programming (OOP) that refers to the idea of keeping the internal state of an object hidden from the rest of the program, and only exposing a public interface for interacting with the object. Encapsulation is used to promote the separation of concerns and to reduce the coupling between different parts of the program.

In JavaScript, encapsulation can be achieved by using closures and by using the this keyword to access the object's properties and methods. Here's an example that demonstrates encapsulation in JavaScript:
 ```javascript
class BankAccount {
  constructor(balance) {
    this._balance = balance;
  }

  get balance() {
    return this._balance;
  }

  set balance(value) {
    if (value < 0) {
      console.log("Error: balance cannot be negative.");
      return;
    }
    this._balance = value;
  }

  deposit(amount) {
    this.balance += amount;
  }

  withdraw(amount) {
    this.balance -= amount;
  }
}
```
**In this example**, the `BankAccount` class has a `balance` property, but it is declared with an underscore prefix `_balance` to indicate that it should be treated as private. The class also has a `get` **accessor** for the `balance` property, which returns the value of the private `_balance` property, and a set accessor for the `balance` property, which validates the value being set and sets the value of the private `_balance` property.

The public interface of the `BankAccount` class consists of the `deposit` and `withdraw` methods, which allow you to manipulate the `balance`, and the `balance` property, which allows you to access the `balance`. However, the internal state of the object is hidden from the rest of the program, making it more difficult to accidentally or intentionally modify the `balance` in an invalid way.

This example demonstrates how to use encapsulation in JavaScript to create objects with a well-defined public interface and to keep their internal state hidden from the rest of the program.

**Polymorphism**: Polymorphism is a concept in Object-Oriented Programming (OOP) that refers to the ability of objects to take on multiple forms, such as having multiple implementations of a method for different types of objects. Polymorphism is used to create more flexible and reusable code, by allowing objects to behave in different ways based on their type or the context in which they are used.

In JavaScript, polymorphism can be achieved through function overloading and by using the `instanceof` operator to determine the type of an object. Here's an example that demonstrates polymorphism in JavaScript:
 ```javascript
class Shape {
  area() {
    throw new Error("This method must be overridden.");
  }
}

class Circle extends Shape {
  constructor(radius) {
    super();
    this.radius = radius;
  }

  area() {
    return Math.PI * this.radius * this.radius;
  }
}

class Rectangle extends Shape {
  constructor(width, height) {
    super();
    this.width = width;
    this.height = height;
  }

  area() {
    return this.width * this.height;
  }
}
```
In this example, the `Shape` class defines an abstract `area` method, which throws an error if it is called directly. The `Circle` and `Rectangle` classes extend the `Shape` class and provide concrete implementations of the `area` method, which calculate the area of a circle and a rectangle, respectively.

To use polymorphism in this example, you can create an array of Shape objects and call the area method on each of them:
 ```javascript
const shapes = [new Circle(5), new Rectangle(10, 20)];

for (const shape of shapes) {
  console.log(shape.area());
}
```
This will output the areas of the circle and the rectangle to the console, demonstrating that the same method (`area`) can behave differently based on the type of the object it is called on.

This example demonstrates how to use polymorphism in JavaScript to create objects that can behave differently based on their type or the context in which they are used, making your code more flexible and reusable.

These are the main aspects of OOP, and JavaScript supports many of them, although it uses a prototype-based approach to inheritance instead of the more traditional class-based approach. Nevertheless, JavaScript's support for OOP makes it a suitable language for developing object-oriented applications.

### Functional Programming: 
Functional programming is a programming paradigm that emphasizes the use of functions to build applications. In functional programming, **functions are treated as first-class citizens**, which means they can be assigned to **variables**, passed as **arguments** to other functions, and returned as **values** from **functions**. This allows you to write code that is more modular, reusable, and maintainable.

JavaScript supports functional programming and provides several features that allow you to write functional code. Here are some of the main aspects of functional programming and how JavaScript utilizes them:

**Immutable data**: In functional programming, you try to minimize the use of state and mutable data, as these can lead to bugs and make your code harder to understand. JavaScript provides several ways to create and manipulate immutable data, such as using the const keyword or using functional methods such as map and filter that return new arrays, instead of modifying existing ones.

**Higher-order functions**: Functions that take other functions as arguments or return functions as their result are called higher-order functions. Higher-order functions are a powerful tool in functional programming, as they allow you to write reusable, composable code. JavaScript provides several higher-order functions, such as map, filter, and reduce, that you can use to process arrays and other collections of data.

**Pure functions**: In functional programming, you try to write functions that are pure, meaning they have no side effects and always return the same result given the same input. JavaScript provides several features that allow you to write pure functions, such as closure and the functional methods provided by the Array prototype.

**Currying**: Currying is the process of transforming a function that takes multiple arguments into a sequence of functions that each take a single argument. Currying is a powerful tool in functional programming, as it allows you to create new functions by partial application of arguments. JavaScript provides several ways to curry functions, such as using closure or using functional libraries such as [**Ramda**](https://ramdajs.com/) or [**Lodash**](https://lodash.com/).

**In conclusion**, functional programming is a programming paradigm that emphasizes the use of functions to build applications. JavaScript supports functional programming and provides several features that allow you to write functional code, such as immutable data, higher-order functions, pure functions, and currying. By utilizing these features, you can write code that is more modular, reusable, and maintainable.

### Event-Driven Programming: 
Event-driven programming is a programming paradigm in which the flow of the program is determined by events, such as user actions, network events, or system events. In event-driven programming, you write event handlers, which are functions that respond to events, and you attach these handlers to elements or objects in your program.

JavaScript is a popular language for event-driven programming, as it provides several features that make it well-suited for building dynamic, interactive web applications. Here are some of the main aspects of event-driven programming and how JavaScript utilizes them:

**Event handling**: JavaScript provides several ways to handle events, such as using the `addEventListener` method to attach event handlers to [**DOM elements**](https://www.w3schools.com/js/js_htmldom_elements.asp), or using the `on` method provided by libraries such as [**jQuery**](https://jquery.com/). Event handlers can respond to a variety of events, such as mouse clicks, key presses, network events, and more.

**Callbacks**: In event-driven programming, you often need to write functions that are called when events occur. These functions are called callbacks. JavaScript supports callbacks and provides several ways to pass them as arguments to event-handling functions.

**Asynchronous execution**: In event-driven programming, you often need to perform long-running or blocking operations, such as network requests or disk I/O, without freezing the user interface. JavaScript provides several ways to perform asynchronous execution, such as using the `setTimeout` function, the `setInterval` function, or the `Promise` object.

**Event bubbling and capturing**: JavaScript provides two phases for event handling: bubbling and capturing. In the bubbling phase, events are first handled by the target element and then bubbled up to its parent elements. In the capturing phase, events are first handled by the parent elements and then captured by the target element. JavaScript provides several ways to control the phase of event handling, such as using the `useCapture` argument of the `addEventListener` method.

**In conclusion**, event-driven programming is a programming paradigm in which the flow of the program is determined by events. JavaScript is a popular language for event-driven programming, as it provides several features that make it well-suited for building dynamic, interactive web applications, such as event handling, callbacks, asynchronous execution, and event bubbling and capturing. By utilizing these features, you can write code that responds to user and system events and creates a dynamic, interactive user experience.

Related links:

[https://byby.dev/js-paradigms](https://byby.dev/js-paradigms)

[https://javascript.plainenglish.io/what-are-javascript-programming-paradigms-3ef0f576dfdb](https://javascript.plainenglish.io/what-are-javascript-programming-paradigms-3ef0f576dfdb)

[https://dev.to/alamin__yusuf/paradigms-in-javascript-1m31](https://dev.to/alamin__yusuf/paradigms-in-javascript-1m31)


# Under the Hood


## Synapsis:

JavaScript is a scripting language that is commonly used to add interactivity and dynamic behavior to web pages. It is an interpreted language that is executed directly by the browser or JavaScript engine, without being compiled into machine code. JavaScript uses automatic memory management, allowing for efficient allocation and deallocation of memory, although direct access to memory is not available. JavaScript is flexible and versatile, and it can interface with other languages and technologies, such as APIs, databases, and hardware, through web APIs such as Web Bluetooth and Web USB. Additionally, JavaScript is often used in combination with other languages, such as HTML, CSS, and server-side technologies like Node.js, and it can also interface with other languages through libraries and APIs.

## The Specifics:

### JavaScript as a scripting language 
JavaScript is often used as a scripting language, which means it is used to add interactivity and dynamic behavior to web pages.

### Interpretation and compilation 
JavaScript is an interpreted language, which means that it is executed directly by the browser or JavaScript engine, without being compiled into machine code first.

### Memory management 
JavaScript uses automatic memory management, which means that it automatically handles the allocation and deallocation of memory. You do not have direct access to memory in JavaScript, but you can manage memory indirectly by controlling the scope of variables and using garbage collection.

### Interfacing with other languages
JavaScript is a flexible and versatile language, and it can be used to interface with other languages and technologies. JavaScript can be used to call APIs, interact with databases, and interface with hardware through web APIs such as Web Bluetooth and Web USB.

### Interoperability with other languages
JavaScript is often used in combination with other languages, such as HTML, CSS, and server-side technologies like Node.js. JavaScript can also interface with other languages through libraries and APIs, such as the JavaScript-C++ interface provided by the [Emscripten ](https://emscripten.org/) toolchain.

Related Links:

[https://medium.com/javascript-scene/what-is-this-the-inner-workings-of-javascript-objects-d397bfa0708a](https://medium.com/javascript-scene/what-is-this-the-inner-workings-of-javascript-objects-d397bfa0708a)

[https://developer.mozilla.org/en-US/docs/Web/JavaScript/Memory_Management](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Memory_Management)

[https://developer.mozilla.org/en-US/docs/Web/JavaScript/Inheritance_and_the_prototype_chain](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Inheritance_and_the_prototype_chain)

# Conclusion


JavaScript is a highly versatile and flexible programming language that is widely used for web development. By understanding its syntax and semantics, data structures and libraries, supported programming paradigms, and inner workings, you can effectively use JavaScript to build complex and dynamic applications. With its vast array of libraries and frameworks and support for multiple programming paradigms, JavaScript is a valuable language to have in your toolkit.

## Some of the uses for JavaScript:

### Automation
JavaScript can be used to automate repetitive tasks, such as filling out forms, scraping data from websites, and generating reports. This can be done using libraries such as Puppeteer and Cheerio, or through custom scripts.

### Machine learning
JavaScript can be used to build and train machine learning models, using libraries such as TensorFlow.js and Brain.js. This allows you to bring machine learning capabilities to the browser, making it possible to build intelligent applications that run in the client.

### Game development
JavaScript can be used to build 2D and 3D games, using libraries such as Phaser, Pixi.js, and Three.js. This opens up the possibility of building games that run in the browser or on the desktop, without the need for specialized tools or programming languages.

### Virtual and augmented reality 
JavaScript can be used to build virtual and augmented reality experiences, using libraries such as A-Frame and React VR. This opens up the possibility of building immersive and interactive experiences that can run on the web or on mobile devices.

### Robotics
JavaScript can be used to control robots and other hardware, using libraries such as Johnny-Five and Cylon.js. This opens up the possibility of building intelligent and interactive systems that can be controlled from the browser or from a server.

## Finally 
JavaScript is a versatile and flexible language that has a wide range of uses beyond the traditional realm of web development. Whether you're automating tasks, building machine learning models, or creating virtual and augmented reality experiences, JavaScript is a powerful tool that can help you bring your ideas to life.

# 
The information in this wiki was collected by Justin Christie using a number of sources.
Most information was taken from: [Stackoverflow](https://stackoverflow.com/), [Mozilla's MDN web doc](https://developer.mozilla.org/en-US/), [Node.js's API documentation](https://nodejs.org/docs/latest-v17.x/api/), [javascript.info](https://javascript.info/), [Software Engineering Daily](https://softwareengineeringdaily.com/2018/10/03/javascript-and-the-inner-workings-of-your-browser/), [JavaScript for Dummies](https://www.dummies.com/article/technology/programming-web-design/javascript/javascript-for-dummies-cheat-sheet-207619/), [W3schools ](https://www.w3schools.com/whatis/whatis_js.asp) and the links shown throughout this wiki.
#

[jsLogo]: https://forkpoint.com/wp-content/uploads/js-logo.png "logo"
[conditional-flowchart]: https://i.stack.imgur.com/PSjYv.png "Conditional Flow Chart"