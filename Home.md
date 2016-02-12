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
* strong typed, class-based enumerations (with member discovery and string conversion)

The type system is unusual, in that no type checking is done, despite rich type information being available. This allows for a high degree of function re-use (at the cost of not being able to rely on the interpreter to spot type-related programming errors for you).

Another interesting feature of the language is type conversion chains. You can define methods on a class that tell the interpreter how to convert an object of one type into an object of another arbitrary type (int to string, for example). In well-defined circumstances, the interpreter will chain these conversion methods together automatically to convert objects (in the above example, if you also define how to convert a string into an object of type foo, the interpreter will deduce how to convert an int to a foo, by building the conversion chain int->string->foo, calling the appropriate sequence of conversion methods). Where multiple sequences of conversion methods are possible, the interpreter automatically selects the shortest route.