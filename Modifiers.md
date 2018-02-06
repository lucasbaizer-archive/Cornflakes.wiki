## Access Modifiers
Access modifiers designate the accessibility of classes, member variables, and functions. [This documentation](https://docs.oracle.com/javase/tutorial/java/javaOO/accesscontrol.html) explains this concept well, and contains the names for the modifiers in Java as well as Cornflakes.

## Staticity
The `static` modifier can be used with member variables and functions to designate that they can be referenced without an instance of their declaring class.

## Class-Specific Modifiers
* `abstract` designates a class as being abstract; instances of the class cannot be created, and it can contain abstract functions
* `sealed` designates a class as being unable to be subclassed from
* `serial` designates a class to be serializable; this is the replacement for implementing the `java.io.Serializable` interface

## Constructor and Function-Specific Modifiers
* `abstract` designates a function to be abstract; it has no body and must be implemented by subclasses which are not abstract
* `final` designates a function as being unable to be overridden
* `sync` designates a function to be synchronized; when it is called, a monitor is locked on the current class (for `static sync` functions) or on the instance (for instance `sync` functions)
* `this` designates a function to be an indexer function (see [Indexer Functions](Indexer-Functions))
* `override` designates a function to be overridden from the superclass/superinterface implementation
* `iter` designates a function to be an iterator function (see [Iterator Functions](Iterator-Functions))
* `operator` designates a function to be an operator overload (see [Operator Overloading](Operator-Overloading))