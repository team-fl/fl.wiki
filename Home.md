Welcome to the fl wiki!

Fl is an experimental functional language written in C++ for Linux. It has a simple syntax, but supports powerful functional programming features, such as:

* functions as first class objects
* anonymous lambda functions
* higher order functions (functions that generate functions)
* tail recursion optimization (doesn't flood the stack)
* partial function application ('curried' functions)

In addition, the language is fully object oriented:
* everything is an object, even literals such as integers and boolean values
* classes have constructors
* single inheritance
* methods and attributes
* operator overloading
* run time type information (method discovery, classes are objects)

The type system is unusual, in that no type checking is done, despite rich type information being available. This allows for a high degree of function re-use (at the cost of not being able to rely on the interpreter to spot type-related programming errors for you).