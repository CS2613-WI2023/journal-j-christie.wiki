![rlogo][rlogo] 

# **Introduction**
Racket is a powerful, versatile, and extensible programming language that has its roots in the Lisp family of languages. This wiki is designed to help future students learn, understand, and effectively use Racket in their projects, research, and professional work. Our goal is to provide comprehensive coverage of Racket's **Data Structures**, **Libraries**, **Syntax**, **Semantics**, and **Supported Paradigms** to ensure a well-rounded understanding of the language.

In addition to the core language features, this wiki aims to provide insights into how Racket operates **"Under the Hood"**. Topics covered include **Interpretation and Compilation**, **Memory Management**, **Interfacing with Other Languages**, **Interoperability with Other Languages**, **Racket's Macro System**,  **Runtime System** and **Standard Library**. Understanding these aspects of Racket will not only help you write more efficient and maintainable code but also deepen your appreciation for the language's design and architecture.

Racket has a wide range of applications and is used across various industries. It is particularly popular in the fields of education, research, artificial intelligence, and software development. Some common use cases include building [**domain-specific languages**](https://dl.acm.org/doi/pdf/10.1145/2063176.2063195), [**implementing interpreters and compilers**](https://williamjbowman.com/resources/wjb2022-hashlang-x64.pdf), [**creating web applications**](https://plt.cs.northwestern.edu/snapshots/current/pdf-doc/web-server.pdf), and [**designing interactive graphics**](https://docs.racket-lang.org/gui/index.html) and [**games.**](https://docs.racket-lang.org/games/index.html)

Racket was originally developed as a scripting language for the PLT Scheme project at Rice University, which aimed to develop tools and environments for programming language research. Over time, Racket evolved into a general-purpose programming language, and the project was renamed Racket in 2010 to reflect this shift ([https://racket-lang.org/new-name.html](https://racket-lang.org/new-name.html)).

We hope you find this wiki to be a valuable resource as you embark on your journey to mastering Racket. **Happy learning!**

# **Data Structures and Libraries**
## **Synapse**:
Racket's use of data structures is unique compared to other programming languages because of its emphasis on functional programming and its rich set of data types and libraries. In this section we will discuss some of the the different data structures used by `#lang racket` and `#lang slideshow`, touching briefly on the `2htdp/image`,`2htdp/universe` and `racket/class` libraries.

## **Racket**

![code][code]

In `#lang racket`, Racket provides a wide range of data structures, including lists, vectors, sets, hash tables, and graphs, as well as functions for manipulating and transforming these data structures. These data structures and functions are designed to work seamlessly with Racket's functional programming paradigm, allowing developers to write expressive and efficient code that is easy to reason about.

### **Numbers**
Racket supports various types of numeric values, including integers, rational numbers, real numbers, and complex numbers. The language offers a wide range of built-in functions for performing arithmetic, comparison, and other operations on these numeric types, including `+`, `-`, `*`, and `/`.
```clojure
; Integer arithmetic
(+ 3 4) ; => 7
(- 9 2) ; => 7
(* 3 4) ; => 12
(/ 12 4) ; => 3

; Rational numbers
(define rational-number (/ 3 4)) ; => 3/4

; Real numbers
(define real-number 3.14)

; Complex numbers
(define complex-number (make-rectangular 3 4)) ; => 3+4i

; Numeric comparisons
(< 3 4) ; => #t
(= 3 4) ; => #f
(>= 4 4) ; => #t

; Mathematical functions
(sqrt 9) ; => 3
(exp 2) ; => 7.38905609893065
(log 10) ; => 2.302585092994046
```
In this example, we demonstrate basic arithmetic with integers and show how to work with other numeric types, such as rational, real, and complex numbers. We also showcase some built-in comparison and mathematical functions that operate on these numeric types.

Racket handles numbers with great flexibility, supporting exact and inexact representations, automatic promotion between numeric types, and extensive numerical functions. This makes Racket suitable for various applications that require numerical computation, from simple calculations to complex scientific simulations.

### **Strings** 
Racket provides built-in support for strings, which are sequences of characters. Strings are a fundamental data type in Racket and can be created using double quotes. Strings can be manipulated using various built-in functions, such as `string-append`, `string-length`, `substring`, and `string-ref`.
```clojure
; Creating a string
(define my-string "Hello, Racket!")

; Concatenating strings using string-append
(define greeting "Hello")
(define name "Racket")
(string-append greeting ", " name "!") ; => "Hello, Racket!"

; Getting the length of a string using string-length
(string-length my-string) ; => 13

; Extracting a substring using substring
(substring my-string 0 5) ; => "Hello"

; Accessing a character in a string using string-ref
(string-ref my-string 0) ; => #\H

; Replacing a character in a string
(string-set! my-string 7 #\W) ; => "Hello, Wacket!"
```
In this example, we create a string `my-string` and demonstrate various built-in functions for string manipulation. We show how to concatenate strings using `string-append`, get the length of a string using `string-length`, extract a substring using `substring`, and access a specific character using `string-ref`. Finally, we demonstrate how to replace a character in a string using `string-set!`.

Racket's comprehensive string support makes it easy to work with text data in various applications, from simple text processing to more complex natural language processing tasks.


### **Classes**
Racket's class system provides an object-oriented programming (OOP) approach to structuring code. Classes can be defined using the class form, and objects can be created using the new operator. Classes can have fields and methods, which can be accessed and called using the send function.

```clojure

#lang racket

; Defining a simple class with a field and a method
(define my-class
  (class object%
    (init-field [value 0])
    (define/public (get-value) value)
    (define/public (set-value new-value)
      (set! value new-value))))

; Creating an object of the class
(define my-object (new my-class [value 42]))

; Accessing the object's field using a getter method
(send my-object get-value) ; => 42

; Setting the object's field using a setter method
(send my-object set-value 84)
(send my-object get-value) ; => 84
```
In this example, we define a class `my-class` with an `init-field` named `value`, which has a default value of 0. We also define two public methods, `get-value` and `set-value`. The `get-value` method returns the current value of the `value` field, while the `set-value` method sets the `value` field to a new value.

Next, we create an object `my-object` using the `new` operator, initializing the `value` field to 42. We then demonstrate how to access and modify the object's field using the `get-value` and `set-value` methods with the `send` function.

### **Functions**
In Racket, functions are first-class values, which means that they can be treated like any other value, such as a number or a string. This is a fundamental feature of functional programming, and it allows for more expressive and flexible code.

Here are some ways in which Racket uses first-class functions:

Functions can be passed as arguments to other functions. This allows for functions to be more modular and reusable. For example, the built-in `map` function in Racket takes a function and a list as arguments, applies the function to each element of the list, and returns a new list containing the results. This means that you can use any function that takes one argument, such as `add1` or `sqr`, with `map` without having to modify the map function itself.

```clojure
(map add1 '(1 2 3)) ; => (2 3 4)
(map sqr '(1 2 3))  ; => (1 4 9)
```

Functions can be returned as values from other functions.
This allows for functions to be used as factories that generate other functions on the fly. For example, you can define a function that returns a function that multiplies its argument by a given factor:

```clojure
(define (make-multiplier factor)
  (lambda (x) (* x factor)))

(define double (make-multiplier 2))
(define triple (make-multiplier 3))

(double 5) ; => 10
(triple 5) ; => 15
```
In this example, the `make-multiplier` function returns a new function that multiplies its argument by the `factor` parameter. The `double` and `triple` functions are created by calling `make-multiplier` with different factors.

Functions can be stored in data structures.
This allows for functions to be used as values in a more general way, and enables the creation of more complex data structures. For example, you can define a list of functions and apply them to a value using map:

```clojure
(define functions (list add1 sqr))
(map (lambda (f) (f 5)) functions) ; => (6 25)
```
In this example, the functions list contains two functions, add1 and sqr. The map function applies each function in the list to the value 5 and returns a new list containing the results.

### **Lists**
Racket's built-in list data structure is a linked list of values. Lists are a fundamental data structure in Racket, and they can be created using the `cons` operator. Lists can be manipulated using various built-in functions, such as `cons`, `car`, `cdr`, `map`, and `filter`.

```clojure
; Creating a list using cons
(define my-list (cons 1 (cons 2 (cons 3 empty))))
; Equivalent to: (define my-list (list 1 2 3))

; Accessing the first element (head) of the list using car
(car my-list) ; => 1

; Accessing the rest (tail) of the list using cdr
(cdr my-list) ; => (2 3)

; Mapping a function over the list using map
(map add1 my-list) ; => (2 3 4)

; Filtering the list using filter
(filter (lambda (x) (> x 1)) my-list) ; => (2 3)

; Combining map and filter
(map add1 (filter (lambda (x) (> x 1)) my-list)) ; => (3 4)
```
In this example, we create a list `my-list` using the `cons` operator. We then demonstrate how to access the head and tail of the list using `car` and `cdr`. We also show how to use the `map` function to apply a function (`add1`) to each element of the list, and how to use the `filter` function to select elements that meet a certain condition (in this case, elements greater than 1). Finally, we combine `map` and `filter` to both select and transform elements in the list.

### **Vectors**
Vectors are an ordered collection of elements, similar to arrays. Unlike lists, vectors are indexed by integers, and their elements can be accessed in constant time. Vectors can be created using the vector operator and manipulated using various built-in functions, such as vector-ref and vector-map.
```clojure
; Creating a vector using the vector operator
(define my-vector (vector 1 2 3))

; Accessing an element of the vector using vector-ref
(vector-ref my-vector 1) ; => 2

; Updating an element of the vector using vector-set!
(define my-updated-vector (vector-copy my-vector))
(vector-set! my-updated-vector 1 42)
my-updated-vector ; => #(1 42 3)

; Mapping a function over the vector using vector-map
(vector-map add1 my-vector) ; => #(2 3 4)

; Accessing the length of the vector using vector-length
(vector-length my-vector) ; => 3

; Creating a vector of a specific size and initializing it with a value
(define my-initialized-vector (make-vector 5 0))
; my-initialized-vector => #(0 0 0 0 0)
```
In this example, we create a vector `my-vector` using the `vector` operator. We then demonstrate how to access and update elements of the vector using `vector-ref` and `vector-set!`. We also show how to use the `vector-map` function to apply a function (`add1`) to each element of the vector, and how to get the length of the vector using `vector-length`. Finally, we demonstrate how to create a vector of a specific size and initialize it with a default value using `make-vector`.

### **Hash Tables**
Hash tables are a data structure that allows developers to associate keys with values. They are useful for implementing dictionaries and other key-value data structures. Racket's built-in hash table implementation provides functions for inserting, retrieving, and deleting key-value pairs.
```clojure
; Creating a hash table
(define my-hash-table (make-hash))

; Inserting key-value pairs into the hash table
(hash-set! my-hash-table "key1" "value1")
(hash-set! my-hash-table "key2" "value2")

; Retrieving a value by key from the hash table
(hash-ref my-hash-table "key1") ; => "value1"

; Checking if a key exists in the hash table
(hash-has-key? my-hash-table "key2") ; => #t

; Deleting a key-value pair from the hash table
(hash-remove! my-hash-table "key2")

; Iterating over the hash table using hash-for-each
(hash-for-each my-hash-table (lambda (key value)
                                (printf "Key: ~a, Value: ~a\n" key value)))
```
In this example, we create a hash table `my-hash-table`. We then demonstrate how to insert key-value pairs into the hash table using `hash-set!`. We show how to retrieve a value by key using `hash-ref` and how to check if a key exists in the hash table using `hash-has-key?`. We also demonstrate how to delete a key-value pair from the hash table using `hash-remove!`. Finally, we show how to iterate over the hash table and perform an action for each key-value pair using `hash-for-each`.

### **Sets**
Racket's set data structure is an unordered collection of unique values. Sets can be created using the `set` operator and manipulated using various built-in functions, such as `set-union` and `set-intersect`.
```clojure
; Creating sets
(define my-set (set 1 2 3))
(define another-set (set 2 3 4))

; Checking membership in a set using set-member?
(set-member? my-set 1) ; => #t
(set-member? my-set 4) ; => #f

; Adding an element to a set using set-add
(set-add my-set 4) ; => (set 1 2 3 4)

; Removing an element from a set using set-remove
(set-remove my-set 3) ; => (set 1 2)

; Computing the union of two sets using set-union
(set-union my-set another-set) ; => (set 1 2 3 4)

; Computing the intersection of two sets using set-intersect
(set-intersect my-set another-set) ; => (set 2 3)

; Computing the difference of two sets using set-subtract
(set-subtract my-set another-set) ; => (set 1)
```
In this example, we create two sets my-set and another-set. We demonstrate how to check for membership in a set using set-member? and how to add and remove elements from a set using set-add and set-remove, respectively. We then show how to compute the union, intersection, and difference of two sets using set-union, set-intersect, and set-subtract, respectively.

### **Racket Operators of Note**
In Racket, `map`, `apply`, and `eval` are essential higher-order functions and operators that enable powerful functional programming techniques.

**map**

`map` is a higher-order function that takes a function and one or more lists as arguments. It applies the given function to each element of the input lists in parallel and returns a new list with the results.
```clojure
(define (square x) (* x x))

(map square '(1 2 3 4)) ; => '(1 4 9 16)
```
In this example, we define a `square` function and use `map` to apply it to each element of a list.

**apply**

`apply` is a higher-order function that takes a function and a list of arguments. It applies the given function to the arguments in the list, effectively "spreading" the list into individual arguments.
```clojure
(define (sum x y z) (+ x y z))

(apply sum '(1 2 3)) ; => 6
```
Here, we define a `sum` function and use `apply` to call it with the arguments provided in a list.

**eval**

`eval` is a special function that takes a Racket expression, usually represented as a list, and evaluates it as code. This allows for dynamic code generation and execution.
```clojure
(eval '(+ 1 2 3)) ; => 6
```
In this example, we use `eval` to evaluate a simple addition expression.

It's important to note that using `eval` can lead to security risks and performance issues if not used carefully. It's often better to use other, safer alternatives when available.

These three operators, `map`, `apply`, and `eval`, showcase Racket's support for functional programming and dynamic code execution. They allow for concise and powerful code that can express complex operations with ease.

## Slideshow

![images][images]

In #lang slideshow, Racket provides data structures for working with geometric shapes, such as rectangles, circles, lines, and paths. These data structures can be easily manipulated and transformed using built-in functions and macros, allowing developers to create complex visual presentations with ease. Additionally, #lang slideshow provides a domain-specific language (DSL) for creating visual presentations, which makes it easy to create and customize slideshows with images, text, and other graphics.

### **Bitmaps**
A bitmap is a rectangular array of pixels, where each pixel can be colored in a specific way. In Racket, bitmaps can be created using the `make-bitmap` function and manipulated using various built-in functions, such as `bitmap-set-pixel` and `bitmap-copy`. For the purposes of this wiki we will not elaborate too much on the low-level manipulation of bitmaps so much as the high-level abstract manipulation of images. 
For example, you can load a bitmap image from a file and display it using the 2htdp/image library:
```clojure
#lang slideshow

(require 2htdp/image)

; Loading a bitmap image from a file
(define my-image (bitmap "path/to/image-file.png"))

; Displaying the image
(place-image my-image 0 0 (empty-scene 100 100))
```
In this example, we first import the `2htdp/image` library. Then, we load a bitmap image from a file using the `bitmap` function. Finally, we display the image using the `place-image` function, which places the image on an `empty-scene` with a specified width and height.

While the `2htdp/image` library does not directly offer low-level bitmap manipulation functions like `bitmap-set-pixel!` or `bitmap-ref`, it provides a wide range of high-level functions for creating and manipulating images, such as `overlay`, `rotate`, and `scale`. These functions can be used to create and manipulate bitmap images indirectly.

It should be noted that in order to display an image on a scene and make it visible to the user, you need to place the image on a scene and then display the scene using the appropriate display function or a graphical canvas. In Racket, you can use the `2htdp/universe` library for creating and displaying interactive graphical scenes.

Here's an example of creating a scene with an image and displaying it using 2htdp/universe and 2htdp/image libraries:
``` clojure
#lang slideshow
(require 2htdp/universe)
(require 2htdp/image)

; Create an image (a solid red circle)
(define my-image (circle 50 "solid" "red"))

; Create a scene (a blank 200x200 scene)
(define my-scene (empty-scene 200 200))

; Place the image on the scene at coordinates (100, 100)
(define my-scene-with-image (place-image my-image 100 100 my-scene))

; Define the main function to display the scene with the image
(define (main scene)
  (big-bang scene
            [to-draw identity]
            [stop-when (lambda (x) #f)]))

; Start the main function with the scene containing the image
(main my-scene-with-image)
```
In this example, we create a red circle image using `circle`, create a blank scene using `empty-scene`, and place the image on the scene using `place-image`. We then define a `main` function that displays the scene using the `big-bang` function from the `2htdp/universe` library. Finally, we start the `main` function with the scene containing the image, which displays the scene to the user.

### **Pict**
A `pict` is an abstract data type in Racket that represents a 2D image or graphic. Picts can be created using various built-in functions, such as `circle`, `rectangle`, and `text`. Picts can be combined using various composition functions, such as beside and above, to create more complex images. Key functions for manipulating picts include `pict->bitmap`, `hc-append`, and `translate`.
```clojure
#lang slideshow
(require 2htdp/image)

; Creating picts using built-in functions
(define circle-pict (circle 20 "solid" "red"))
(define rectangle-pict (rectangle 40 20 "solid" "blue"))

; Converting a pict to a bitmap using pict->bitmap
(define circle-bitmap (pict->bitmap circle-pict))

; Combining picts horizontally using hc-append
(define combined-picts (hc-append circle-pict rectangle-pict))

; Translating a pict (moving it) using translate
(define translated-circle (translate circle-pict 10 10))

; Display the resulting picts
(circle-pict)
(rectangle-pict)
(circle-bitmap)
(combined-picts)
(translated-circle)
```
In this example, we create a circle pict and a rectangle pict using the `circle` and `rectangle` functions. We then convert the circle pict to a bitmap using the `pict->bitmap` function. Next, we combine the circle and rectangle picts horizontally using the `hc-append` function. We also demonstrate how to translate (move) a pict using the `translate` function. Finally, we display the resulting picts to show the effects of the various operations.

Note that the picts will be displayed in the REPL(Read-Eval-Print Loop) when running this code. To display them in a graphical window, you can use the `2htdp/universe` library, as shown in the example found in the **Bitmap** subsection of this wiki. In layman's terms the REPL is the console window shown in the Dr. Racket IDE.

### **Canvas**
A canvas is a 2D drawing surface in Racket that can be used to create interactive graphics or animations. Canvases can be created using the `make-canvas` function and manipulated using various built-in functions, such as `canvas-draw-line` and `canvas-draw-text`. This wiki will not explore the canvas very deeply as is is included in '#lang racket/gui'. Which we **do not** cover. For more information I would suggest visiting the Racket documents page found [**here**](https://docs.racket-lang.org/gui/canvas_.html).

### **Image Libraries**
Racket also provides support for working with external image libraries, such as the [**ImageMagic**](https://imagemagick.org/) library. These libraries provide additional functionality for manipulating and transforming images in various ways.


# Syntax and Semantics
Racket is a versatile programming language that combines a rich set of syntax and semantics to provide powerful abstractions and support for various programming paradigms. In this section, we will provide an overview of Racket's syntax and semantics, along with examples to help illustrate key concepts.

## Synopsis
Racket's syntax and semantics are designed to be expressive, concise, and extensible, making it easy to create and manipulate complex data structures, control structures, and functions.

Syntax: Racket uses a simple, parentheses-based syntax that allows for easy nesting of expressions, making it well-suited for functional programming and other advanced programming paradigms.
Semantics: Racket's semantics encompass a wide range of programming constructs, including lexical scoping, first-class functions, and macros, allowing developers to build powerful abstractions and create domain-specific languages.

## **Semantics**
Racket's semantics provide the foundation for its expressive power and support for various programming paradigms. this section will cover some of the key semantic features included in Racket.

### **Loose Typing**
Racket is a dynamically-typed language, which means that types are checked at runtime rather than during compilation. However, Racket also offers a static typing system via the typed/racket library, which allows you to enforce type checking at compile time.

### **Dynamic Object Model**
Racket allows you to create, modify, and extend objects at runtime. It also supports first-class objects, classes, and instances, which allows for a more dynamic and flexible object model.

### **Class-based Inheritance**
Racket employs a class-based object system, supporting classes, instances, and both single and multiple inheritance. This allows for the creation of hierarchical relationships between classes, where a derived class can inherit properties and methods from its parent class or classes. Racket's powerful and flexible object-oriented system enables a wide range of programming styles and paradigms, facilitating the implementation of complex structures and designs.

### **Closures**
Racket fully supports closures, which are functions that "capture" the values of variables from their surrounding environment. This allows for powerful functional programming techniques and facilitates the creation of higher-order functions. In Racket, closures are functions that capture their surrounding environment, allowing them to reference variables even after those variables have gone out of scope. 
Here's an example demonstrating the use of closures in Racket:
```clojure
#lang racket

; Define a function that returns a closure
(define (make-adder x)
  (lambda (y)
    (+ x y)))

; Create a closure by calling the make-adder function
(define add5 (make-adder 5))

; Use the closure to add 5 to different numbers
(add5 3) ; => 8
(add5 10) ; => 15
(add5 20) ; => 25
```
In this example, we define a `make-adder` function that takes a single argument `x`. The function returns a lambda (an anonymous function) that captures the value of `x` in its environment. When we create the `add5` closure by calling `(make-adder 5)`, the `add5` function holds a reference to the captured `x` value (5 in this case), allowing it to add 5 to any number we pass as its argument.

### **Anonymous Functions**
In Racket, `lambda` is used to create anonymous functions or closures. These functions can be used as arguments, assigned to variables, or returned as results. The `lambda` keyword is followed by a list of arguments, and then the function body.

These examples show the versatility of `lambda` in Racket, enabling the creation of anonymous functions and closures, and supporting functional programming techniques:

**Using lambda as an argument:**
```clojure
(map (lambda (x) (* x 2)) '(1 2 3 4)) ; => '(2 4 6 8)
```
Here, we use `lambda` to create an anonymous function that doubles its input and pass it to the `map` function.

**Assigning a lambda to a variable:**
```clojure
(define square (lambda (x) (* x x)))
(square 5) ; => 25
```
We create an anonymous function using `lambda` that squares its input, and assign it to a variable named `square`.

**Returning a lambda from another function**
```clojure
(define (make-adder x) (lambda (y) (+ x y)))
(define add3 (make-adder 3))
(add3 5) ; => 8
```
We define a `make-adder` function that returns a `lambda`, capturing the value of `x`. The `add3` closure holds a reference to the captured `x` value (3 in this case).


### **Asynchronous Execution**
Racket provides support for asynchronous programming through the use of threads, futures, and channels. This allows for concurrent execution of tasks and efficient handling of input/output operations without blocking the main program execution.

### **Lexical Scoping**
Racket follows the lexical scoping rules, which determine the visibility and lifetime of variables based on their position within the source code. This scoping allows for the creation of closures and encourages modular, reusable code.
```clojure
(define (make-adder x)
  (lambda (y) (+ x y)))

(define add5 (make-adder 5))
(add5 3) ; => 8
```
### **First-class Functions**
Functions in Racket are first-class citizens, meaning they can be passed as arguments, returned from other functions, and assigned to variables. This feature enables powerful functional programming techniques, such as higher-order functions and currying. To find more information on Racket's use of functions please refer to the subsection on **Functions** found in the **Data Structures and Libraries** section of this wiki. 

### **Macros**
Racket supports macros, which allow developers to extend the language's syntax and create custom constructs. Macros are a powerful tool for code generation, abstraction, and creating domain-specific languages.
```clojure
(define-syntax-rule (define-constant name value)
  (define name (let-syntax ([_ (syntax-rules () [(x) value])]) _)))

(define-constant pi 3.14159)
pi ; => 3.14159
```
## **Syntax**
Racket's syntax is based on S-expressions, which are simple, parenthesized expressions that make it easy to represent and manipulate code as data. Some key syntax features include:

### **Prefix Notation**
Racket uses prefix notation for function and operator application, placing the function or operator before its arguments.
```clojure 
(+ 1 2) ; => 3
(* 2 3) ; => 6
```
### **Lists and Cons Cells**
Racket represents lists using cons cells, which are pairs of values that can be combined to form a linked list.
```clojure
(define my-list (list 1 2 3))
(define my-cons-list (cons 1 (cons 2 (cons 3 empty))))
```
### **Quoting**
Racket provides a quoting mechanism to create literal data structures without evaluating them as code.
```clojure
'(1 2 3) ; => (list 1 2 3)
```
By understanding and mastering Racket's syntax and semantics, developers can leverage the language's full power and expressiveness, leading to elegant and efficient solutions for a wide range of programming problems.

# **Supported Paradigms**

![hackers][hackers]

## **Synapse**

Racket is a versatile programming language that supports various programming paradigms, including functional, imperative, object-oriented, logic, metaprogramming, concurrent and parallel, and reactive programming. Its flexibility allows programmers to choose the most suitable paradigm for their specific application or combine multiple paradigms as needed. This section provides an overview of the different programming paradigms supported by Racket and how the language enables their use.

## **Functional Programming**
Racket supports functional programming by emphasizing the use of pure functions, first-class functions, and higher-order functions. It encourages immutability and the use of recursion for control flow.
```clojure
; Define a pure function that adds two numbers
(define (add x y)
  (+ x y))

; Use higher-order function `map` to apply `add` to two lists
(map add '(1 2 3) '(4 5 6)) ; => (5 7 9)

```
In this example, we define a pure function `add` that takes two numbers and returns their sum. We then use a higher-order function, `map`, which takes a function (`add`) and applies it to elements of two lists. This showcases Racket's support for pure functions and higher-order functions, both of which are key features of functional programming.

## **Imperative Programming**
Racket supports imperative programming by allowing mutable state through `set!` and other mutable data structures, and providing constructs for iteration and looping, such as `for`, `for-each`, and `while`.

```clojure
; Define a variable with initial value
(define x 0)

; Update the variable (mutable state) using `set!`
(set! x (+ x 1))

; Use a `for` loop to iterate over a range of numbers
(for ([i (in-range 5)])
  (displayln i))

```
Here, we define a variable `x` and update its value using the `set!` operator, demonstrating mutable state. Additionally, we show a `for` loop, which is a common imperative programming construct for iterating over a range of numbers.

## **Object-Oriented Programming**
Racket has a built-in object system with support for classes, instances, inheritance, and polymorphism. It provides constructs for defining classes, methods, and encapsulating state within objects.

```clojure
; Define a class with a method
(define my-class%
  (class object%
    (init-field x)
    (define/public (get-x) x)))

; Create an instance of the class
(define obj (new my-class% [x 42]))

; Call a method on the object
(send obj get-x) ; => 42

```
This example demonstrates Racket's object system by defining a class `my-class%` with a method `get-x`. We create an instance of the class and call the method on the object. This showcases Racket's support for classes, instances, methods, and encapsulation, which are essential features of object-oriented programming.

## **Logic Programming**
Racket supports logic programming through external libraries, such as `racket-logic`, which enables expressing relationships and constraints to search for solutions using logical inference and backtracking.

```clojure
; Requires the `racket-logic` library
(require logic)

; Define a simple relation between two terms
(define (sibling x y)
  (conde
    [(== x 'alice) (== y 'bob)]
    [(== x 'bob) (== y 'alice)]))

; Find a sibling of Alice
(run* (q) (sibling 'alice q)) ; => (bob)

```
In this example, we use the `logic` library to define a simple relation between two terms, `sibling`. We then use `run*` to find a sibling of Alice. This demonstrates Racket's ability to express relationships and constraints, and search for solutions using logical inference and backtracking, which are core concepts in logic programming.

## **Metaprogramming**
Racket has a powerful macro system that allows programmers to extend the language's syntax and semantics, enabling the creation of domain-specific languages and manipulation of code as data.

```clojure
; Define a simple macro to create a lambda function that adds a constant value
(define-syntax-rule (add-const n)
  (lambda (x) (+ x n)))

; Use the macro to create a function that adds 5
(define add-5 (add-const 5))

(add-5 3) ; => 8

```
This example shows Racket's powerful macro system by defining a simple macro `add-const` that creates a lambda function to add a constant value. We use the macro to create a function `add-5` that adds 5 to its argument. This showcases Racket's support for extending the language's syntax and semantics and manipulating code as data.

## **Concurrent and Parallel Programming**
Racket provides support for concurrency and parallelism through various libraries, such as `racket/future`, `racket/promise`, and `racket/place`, which enable concurrent and parallel execution of tasks.

```clojure
; Requires the `racket/future` library
(require racket/future)

; Create a future to compute a long-running task in parallel
(define my-future (future (lambda () (expt 2 64))))

; Get the result of the future when it's ready
(touch my-future) ; => 18446744073709551616

```
In this example, we use the `racket/future` library to create a future that computes a long-running task in parallel. We then use `touch` to get the result of the future when it's ready. This demonstrates Racket's support for concurrent and parallel execution of tasks.

## **Reactive Programming**
Racket supports reactive programming through libraries like `frp`, which allows for building applications with reactive data flow and event-driven programming patterns.

```clojure
; Requires the `frp` library
(require frp)

; Create a reactive value
(define x (cell 0))

; Define a reactive computation based on `x`
(define y (lift (lambda (x) (+ x 1)) x))

; Update the value of `x`
(set-cell! x 5)

; Access the value of `y`, which is automatically updated
(cell-ref y) ; => 6

```
Here, we use the `frp` library to create a reactive value `x` and define a reactive computation `y` based on `x`. When the value of `x` is updated, the value of `y` is automatically updated as well. This example showcases Racket's support for reactive programming, which enables building applications with reactive data flow and event-driven programming patterns.

# **Under the Hood** 
![underhood][underhood]

## **Synapse**

This section explores various aspects of Racket's internal workings, including interpretation and compilation, memory management, interfacing and interoperability with other languages, the macro system, runtime system, and standard library. Racket balances rapid development with optimized performance through its bytecode and JIT compilation processes. Its memory management uses a generational garbage collector to manage memory allocation efficiently. Racket offers mechanisms for interfacing with other languages and promotes interoperability through polyglot programming, data serialization, network communication, and language bridges. The powerful macro system enables metaprogramming, syntax extension, and domain-specific language creation. The runtime system manages the execution of Racket programs, including concurrency and parallelism, input/output operations, and garbage collection. Lastly, Racket's standard library offers a rich collection of built-in functions, data structures, and modules to support robust and efficient programming.

## **Interpretation and Compilation**

Racket is both an interpreted and compiled language. The source code written in Racket is first compiled to bytecode, which is then executed by the Racket virtual machine. The Racket virtual machine features a Just-In-Time (JIT) compiler, which further compiles the bytecode to native machine code during execution. This two-step process enables Racket to achieve a balance between rapid development (interpretation) and optimized performance (compilation).

### **Bytecode Compilation**
When Racket code is loaded, it is initially compiled to an intermediate representation called bytecode. Bytecode is a low-level, platform-independent representation of the source code that is designed to be efficiently executed by the Racket virtual machine. This compilation step helps catch syntax errors and other issues before the code is executed.

### **Just-In-Time (JIT) Compilation**
During execution, the Racket virtual machine employs a JIT compiler to further optimize the performance of the code. The JIT compiler translates the bytecode into native machine code for the specific platform on which the program is running. By compiling the bytecode to machine code during execution, the JIT compiler can apply optimizations based on runtime information, such as the types of data being used or the frequency of certain operations. This results in improved performance compared to interpreting the bytecode directly.

The combination of bytecode compilation and JIT compilation allows Racket to provide the benefits of both interpretation and compilation, making it an attractive choice for a wide range of applications.



## **Memory Management**
Racket's memory management is based on automatic garbage collection, which means that the language handles memory allocation and deallocation for you. The garbage collector (GC) is responsible for reclaiming memory that is no longer in use, ensuring that your programs don't leak memory and that the system resources are used efficiently.

Racket's garbage collector is a generational collector, which means that it divides the memory into different "generations" based on the age of the objects. New objects are allocated in a "nursery" generation, and as they survive garbage collection cycles, they may be promoted to older generations. This approach takes advantage of the fact that most objects tend to have short lifetimes, allowing the garbage collector to focus on younger generations and collect garbage more efficiently.

Racket also provides support for soft, weak, and ephemeron references, which offer different levels of control over object lifetimes and can be used to build more sophisticated memory management schemes. These reference types can be used when you need to manage resources that are expensive or limited, such as file handles or network connections.

In addition to automatic memory management, Racket allows you to control memory usage and garbage collection behavior using various parameters and settings. You can tune the garbage collector's performance, trigger manual garbage collection, and monitor memory usage using Racket's built-in functions and libraries.

To learn more about Racket's memory management, you can consult the Racket documentation, particularly the sections on garbage collection ([https://docs.racket-lang.org/reference/garbagecollection.html](https://docs.racket-lang.org/reference/garbagecollection.html)) and memory management ([https://docs.racket-lang.org/reference/memory.html](https://docs.racket-lang.org/reference/memory.html)).


## **Interfacing with Other Languages**

Racket provides several mechanisms for interfacing with other programming languages, allowing you to leverage existing libraries, tools, and codebases when building your applications. These mechanisms make it possible to combine the strengths of Racket with those of other languages, enabling seamless integration and interoperation.

### **Foreign Function Interface (FFI)**
Racket's FFI allows you to call functions written in other languages, such as C, directly from your Racket code. The racket/foreign library provides the necessary tools to define foreign functions, specify their types and calling conventions, and manage memory when passing data between Racket and the foreign language. This feature is particularly useful when you need to use high-performance or low-level libraries that are not available in Racket.

### **Embedding Racket**
You can embed the Racket runtime into applications written in other languages, such as C or C++. By embedding Racket, you can use Racket's powerful features, such as its macro system and dynamic evaluation capabilities, within the context of another language. The Racket embedding API provides functions for initializing the Racket runtime, evaluating Racket expressions, and interacting with Racket values from the host language.

##

To learn more about interfacing with other languages in Racket, consult the Racket documentation, specifically the sections on the foreign function interface (https://docs.racket-lang.org/foreign/index.html) and embedding Racket (https://docs.racket-lang.org/inside/embedding.html). Additionally, explore the available language interoperability libraries on the Racket package server (https://pkgs.racket-lang.org/).


## **Interoperability with Other Languages**

Racket promotes interoperability with other programming languages, making it easy to integrate Racket code with existing software systems and libraries. This flexibility allows developers to leverage the strengths of multiple languages and frameworks, thus creating more efficient and powerful applications.

### **Polyglot Programming**
Racket supports polyglot programming by offering libraries and tools that facilitate communication and integration with various programming languages. These libraries often provide high-level, Racket-like APIs to interact with foreign languages, enabling seamless integration and code reuse across different ecosystems.

### **Data Serialization and Deserialization**
Racket provides libraries for working with common data serialization formats, such as JSON, XML, and MessagePack. These libraries make it easy to exchange data between Racket and other languages, allowing for efficient communication and data processing.

### **Network Communication**
Racket includes libraries for various network protocols, such as HTTP, WebSocket, and TCP, which enable communication between Racket programs and services implemented in other languages. By using these libraries, you can create distributed systems and microservices architectures that combine Racket with other languages and technologies.

### **Language Bridges**
Racket features several language bridges that allow you to directly use code written in other languages, such as Python, JavaScript, or Java, within your Racket programs. These bridges enable you to access libraries, functions, and objects from other languages, effectively extending Racket's capabilities and making it even more versatile.

##
To explore available interoperability libraries and tools for Racket, consult the Racket package server ([https://pkgs.racket-lang.org/](https://pkgs.racket-lang.org/)), which hosts numerous packages that facilitate communication and integration with other programming languages. Additionally, the Racket documentation ([https://docs.racket-lang.org/](https://docs.racket-lang.org/)) provides further information on network communication and data serialization libraries.


## **Racket's Macro System**

Racket's macro system is a powerful feature that enables metaprogramming, allowing programmers to extend the language's syntax and semantics, create domain-specific languages, and manipulate code as data. Racket's macro system stands out for its expressiveness and flexibility, making it an essential tool for advanced Racket developers.

### **Syntax Extension**
Racket macros empower developers to create new syntactic constructs and control structures, allowing them to define custom language features tailored to their specific needs. This can lead to more readable and expressive code by providing abstractions that are better suited to the problem domain.

### **Domain-Specific Languages**
The macro system enables the creation of domain-specific languages (DSLs) within Racket. DSLs are specialized languages tailored to particular problem domains, such as web development, data processing, or scientific computing. By embedding DSLs in Racket, you can create expressive and efficient solutions for your specific use cases.

### **Code Generation and Transformation**
Racket macros allow you to generate and manipulate code programmatically, providing powerful metaprogramming capabilities. Macros can be used to automate repetitive tasks, optimize code for performance, or enforce coding standards and best practices.

### **Hygienic Macros**
Racket features a hygienic macro system, which ensures that macros do not introduce unintended variable capture or name clashes. This makes Racket macros more robust and reliable compared to non-hygienic macro systems found in some other programming languages.

##

To learn more about Racket's macro system, consult the Racket documentation on macros ([https://docs.racket-lang.org/reference/Macros.html](https://docs.racket-lang.org/reference/Macros.html)) and the Racket Guide's chapter on creating languages with macros ([https://docs.racket-lang.org/guide/macros.html](https://docs.racket-lang.org/guide/macros.html)). These resources offer in-depth explanations, examples, and best practices for using Racket macros effectively.

## **Runtime System**

Racket's runtime system is responsible for managing the execution of Racket programs, including memory management, garbage collection, and handling system-level interactions such as input/output operations and concurrency. The runtime system plays a crucial role in ensuring the performance, reliability, and efficiency of Racket programs.

### **Concurrency and Parallelism**
The runtime system provides support for concurrent and parallel programming through various libraries and constructs, such as `racket/future`, `racket/promise`, and `racket/place`. These enable concurrent and parallel execution of tasks, allowing you to take advantage of multicore processors and improve the performance of your Racket programs.

### **Input/Output Operations**
Racket's runtime system handles input/output operations, such as file handling and network communication. It provides asynchronous and synchronous I/O capabilities, which can be used to build efficient and responsive applications.

### **Garbage Collection**
See, **Memory Management.**

### **Foreign Function Interface (FFI)**
See, **Interfacing with Other Languages.**

### **JIT Compilation**
See, **Interpretation and Compilation.**

##
To learn more about Racket's runtime system, consult the Racket documentation ([https://docs.racket-lang.org/](https://docs.racket-lang.org/)), which covers various aspects of the runtime system in detail. Additionally, exploring the Racket source code ([https://github.com/racket/racket](https://github.com/racket/racket)) can provide insights into the inner workings of the runtime system and its implementation.

## **Standard Library**

Racket's standard library is a rich collection of built-in functions, data structures, and modules that provide a wide range of functionality to help you write robust and efficient programs. The standard library is designed to be modular, allowing you to import and use only the functionality you need, keeping your programs lean and efficient. Some key aspects of Racket's standard library include:

### **Data Structures**
Racket provides a variety of built-in data structures, such as lists, vectors, hash tables, sets, and more. These data structures come with a comprehensive set of functions and procedures for manipulation and iteration, simplifying the process of working with data in Racket programs. For more information see the **Data Structures and Libraries** section of this wiki.

### **Control Structures**
The standard library includes various control structures for conditional execution, iteration, and recursion, such as `if`, `cond`, `when`, `unless`, `for`, `for-each`, and `letrec`. These constructs allow you to implement complex logic and control flow in your Racket programs. For more information see the **Supported Paradigms** section of this wiki.

### **File and Network I/O**
Racket's standard library includes functions and modules for working with files and network communication. This includes file handling, reading and writing data, and establishing network connections using various protocols like HTTP, TCP, and UDP.

### **Concurrency and Parallelism**
As previously mentioned, Racket's standard library provides support for concurrent and parallel programming through various libraries and constructs, such as `racket/future`, `racket/promise`, and `racket/place`. These libraries enable you to build efficient, concurrent, and parallel programs that can take advantage of multicore processors.

### **Object System**
The standard library includes Racket's built-in object system, which supports classes, instances, inheritance, and polymorphism. This enables you to implement object-oriented programming patterns in your Racket applications. For more information see the **Supported Paradigms** and **Data Structures and Libraries** sections of this wiki.


### **Graphics and GUI**
Racket comes with libraries for creating graphical user interfaces (GUI) and working with 2D graphics and images. The `racket/gui` library provides a cross-platform GUI toolkit, while the `2htdp/image` and `2htdp/universe` libraries offer functions for creating and manipulating images and interactive graphical scenes.

### **Third-Party Libraries**
In addition to the standard library, Racket has a growing ecosystem of third-party libraries, which can be installed and managed using the Racket package manager, `raco`. These libraries cover a wide range of functionality, including web development, database access, and scientific computing.

##

To explore Racket's standard library further, consult the Racket documentation ([https://docs.racket-lang.org/](https://docs.racket-lang.org/)), which provides an extensive overview of the available modules, functions, and data structures. The documentation also includes examples and tutorials to help you get started with using the standard library in your Racket programs.

# **Conclusion**

In conclusion, Racket is a versatile and powerful programming language that has much to offer for developers, educators, and researchers alike. As a descendant of the Lisp family, Racket inherits a rich history and a solid foundation, which is reflected in its strong emphasis on functional programming, extensibility, and macros.

Racket's unique pedagogical approach has made it a popular choice for teaching computer science and programming concepts, as demonstrated by the widespread use of the "How to Design Programs" curriculum. Additionally, its extensive libraries, packages, and tools contribute to an efficient and user-friendly programming environment that fosters creativity, experimentation, and learning.

Over the years, Racket has evolved to support a wide range of applications, including web development, scripting, systems programming, and even domain-specific languages. The language's modular and flexible nature allows developers to easily tailor Racket to suit their particular needs, making it an invaluable tool for tackling complex problems.

As the Racket community continues to grow, so does its ecosystem of resources and support. With an active community and ongoing development, Racket is well-positioned to remain a relevant and valuable programming language for years to come. Embracing the philosophy of "batteries included, but replaceable," Racket empowers its users with the ability to develop powerful, expressive, and efficient programs in a wide array of domains, all while enjoying the benefits of a supportive and innovative community.

## **Key Points**

For quick refence, here are some key points about the Racket Programming language that should be considered when choosing whether or not to use Racket when implementing your next software solution.

**Parentheses and prefix notation:** Racket, like other Lisp family languages, uses parentheses to denote function calls and expressions. This syntax, combined with prefix notation, might seem unfamiliar at first but offers great readability and consistency once you get used to it.

**Functional programming:** Racket emphasizes functional programming, which encourages the use of pure functions and discourages mutable state. This approach can lead to more modular, maintainable, and easier-to-understand code.

**Macros:** One of Racket's key strengths is its macro system, which allows developers to create new syntactic constructs and extend the language. Macros can be used to implement domain-specific languages or enhance the expressiveness of Racket code.

**Teaching and learning:** Racket is widely used for teaching programming concepts, especially through the "How to Design Programs" (HtDP) curriculum. DrRacket, its integrated development environment, has been designed with beginners in mind, offering a user-friendly interface and a set of tools for learning and experimentation.

**Dynamic typing**: Racket is a dynamically-typed language, which means that type checking is performed at runtime, rather than at compile time. This allows for greater flexibility and quicker prototyping but can also introduce potential runtime errors.

**Interoperability:** Racket provides the Foreign Function Interface (FFI) to call functions written in other languages like C. This allows developers to leverage existing libraries and code, increasing the capabilities of Racket programs.

**Concurrency and parallelism:** Racket includes support for lightweight threads and parallelism, which can help developers write concurrent or parallel code more easily. Racket's concurrency model is based on message passing and avoids shared memory, which helps minimize potential issues related to concurrent programming.

**Community and resources:** Racket has an active, welcoming community, which is an invaluable resource for learning and support. The Racket community contributes to the development of libraries, packages, and tools, which are available through the package manager.

**Ecosystem:** Racket boasts a rich ecosystem of libraries and packages, covering a variety of domains, such as web development, graphics, databases, and more. This extensive ecosystem allows developers to leverage existing solutions and focus on the unique aspects of their projects.

**Research and experimentation:** Racket's flexible and extensible nature makes it a popular choice for research and experimentation in programming languages, compilers, and software engineering. Its features encourage exploration and innovation, enabling researchers to push the boundaries of programming languages and tools.

## 
**I hope you enjoyed my wiki!**

**-Justin**

## 

# **Useful References:**

[Racket Guide](https://docs.racket-lang.org/guide/index.html)

[Racket References](https://docs.racket-lang.org/reference/index.html)

[Racket on Github](https://github.com/racket/racket)

[PLT (Northeastern): Publications](https://www2.ccs.neu.edu/racket/pubs/)

[Racket on Stackoverflow](https://stackoverflow.com/questions/tagged/racket)

[Racket on Discord](https://discord.com/invite/6Zq8UJk)

[Beautiful Racket, by Matthew Butterick](https://beautifulracket.com/)

[The Realm of Racket, by Matthias Felleisen](https://archive.org/details/realmofracketlea0000fell/mode/2up )    *(note, you will need to sign up and "borrow" this book in order to read it)

[Dr. Racket Online IDE](https://onecompiler.com/racket)


[rlogo]: https://raw.githubusercontent.com/github/explore/80688e429a7d4ef2fca1e82350fe8e3517d3494d/topics/racket/racket.png "rlogo"
[underhood]: https://media.giphy.com/media/wyhn6TTkLu5pke0RvT/giphy.gif "under the hood"
[hackers]: https://media.giphy.com/media/XTAqdwCL2oEus/giphy.gif "hackers"
[images]: https://media.giphy.com/media/v1.Y2lkPTc5MGI3NjExODVkNDM3N2U0ZDQwNWRmNTkyOTg0NzRmMmY0NmFkN2Q5MjJmYzg5ZSZjdD1n/8PWAME10lhUti/giphy.gif "images" 
[code]: https://media.giphy.com/media/65n8RPEa3r65q/giphy.gif "code"