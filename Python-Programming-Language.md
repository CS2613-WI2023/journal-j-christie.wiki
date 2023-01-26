**Entry 1:**

For this entry I will discuss and explain my process for creating the solution outlined in Question 1 from Assignment 1. The first programming language that I was taught is Java, so I will often compare differences between Python and Java. I chose this method of chronicling my learning because I already knew Python and it was not until the 3rd assignments that really started discover new things.

I chose to use the List data type for the rooms and insurance_options variables, because it is a built-in Python data type that allows for a collection of items to be stored and accessed by index. In Java, instead of using the built-in List data type, we would use the Array class to store a collection of items that can be accessed by index.

I used a class Renter which has 3 instance variable name, room_number, days_staying. In Java I would if done the same things. The biggest difference I noticed was how inheritance was treated. In Java you would use key words where as in python it looked more like passing the parent class to the child class as a parameter. 

I used class inheritance and created two subclasses LongTermRenter and ShortTermRenter which inherits the properties of Renter class and added additional properties and methods. Java also has a concept of class inheritance, where a subclass can inherit properties and methods from a parent class, similar to what I had done with the LongTermRenter and ShortTermRenter classes in Python. The biggest difference I noticed in how inheritance was treated is that in Java you would use key words where as in Python it looked more like passing the parent class to the child class as a parameter.

I created a Room class that has properties room_number and current_renter and methods check_in, check_out, and __str__ for handling renter check-in and check-out.

I created a Insurance class that has properties name and cost and __str__ method for handling insurance options.

I used the super() function to call the parent class's __init__ method to initialize the properties inherited from the parent class. Accessing methods in the parent class from the child class is almost identical in that both use the "super" keyword.

I used the if-else statement for the check-in and check-out of renter and for deciding the renter is long term or short term renter. 

I used the enumerate() function to iterate over the insurance options and display them to the user. The enumerate function is very similar to the for lopp in Java. Which I found to be funny in that the for loop in Python was more like the foreach loop in Java. What I mean by this is that enumerate() allowed me to access both the interator and the enumerated objects and the for loop only gave me access to the enumerated object.

In the __str__ method, I used f-strings to insert the values of the class's properties into a string. This is also almost identical to Java, but not just Java. Every language I have learned, with the exception of VHDL, used an almost identical practice for explicitly defining string compiled at runtime.  

In the calculate_bill() method, I used the round() function to round the final bill amount to 2 decimal places. The round functionality was much easier to use in Python that it is in Java using the math class.

**Entry 2**

After doing Question two and three, I began to see how someone could really leverage the power of Python to solve problems in a timely manor. Although I do not like the flippant nature of coding in Python, I can see how it might allow developers to process less information when writing code. I also began to see the downside to this same functionality. By trading explicit instructions for instructions that depend highly on there context, Python has made it so that it might quick and versatile to develop something the first time, but the process of tracing code is much more arduous than other languages I have used. The debugger is essentially forced to memorize every data type used if they want to understand what they are reading. It almost began to paint a picture of a "throw it away and start over" as oppose to a "refine until it works" attitude. Other than those realizations there was not much else new that occurred to me.

There is still the piece of learning the pytest functions, but not really. Python unit testing is almost identical to unit testing in C and Java in that you are still calling functions and making assertions to their intended outputs. 


**Summary**

Python is a high-level programming language that is widely used in a variety of applications, including web development, data analysis, and machine learning. Its syntax and semantics are relatively simple, making it easy to learn and use.

The basics of Python are useful, but the language also has some unique aspects that can make it more powerful and efficient. Python has a number of built-in data structures, such as lists and dictionaries, which can be used to store and manipulate data. In addition, Python has a large number of libraries, both standard and specialized, which can be used to perform a wide range of tasks.

Python supports a variety of programming paradigms, including object-oriented, functional, and procedural programming. The language also supports declarative and imperative programming styles, and allows for both dynamic and static typing. Python has a number of advanced features, such as polymorphism and inheritance, which can be used to create complex and powerful programs.

Python is an interpreted language, which means that it is executed line by line by the Python interpreter. The language manages memory automatically, and does not provide direct access to memory. That being said, it does allow for the use of C extensions through the use of ctypes and cffi libraries. These libraries allow you to call C functions and use C data structures from within Python code, which can be useful in certain situations where low-level access to memory is necessary.

Additionally, Python's memory management is based on reference counting and garbage collection, so it does not allow for direct manipulation of memory addresses like C does. But it does provide ways to use C libraries to access the memory.

It's also worth mentioning that Python's Cython can be used to write C extensions for Python and it allows for direct memory manipulation.

So, while Python does not provide direct access to memory, it does provide ways to use C libraries and Cython to access memory when necessary. Python is also designed to be easily integrated with other languages and programs, making it a good choice for interfacing with other languages and systems.

In conclusion, Python is a versatile and powerful programming language that is easy to learn and use. Its built-in data structures, libraries, and programming paradigms make it a powerful tool for a wide range of tasks, while its simplicity and ease of integration make it a good choice for both beginners and experienced programmers.

_**My favorite thing about Python is that it allows both "low-level-esque" procedural functionalities as well high level OOP functionalities. In my opinion Python is the best language I have had the pleasure of using for building middleware.**_