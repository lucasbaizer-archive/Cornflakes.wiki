### Package Declaration

The first line of a Cornflakes file typically involves a package declaration, although it is optional. This is done like so:

`package my.package.name`

Semicolons at the end of lines is _always optional_.

### Class Declaration

After a package declaration, a class declaration is required. This is done like so:

`<modifiers> class <name> [extends] [superclass] [implements] [interfaces...]`

The following class declarations compile:

```
public class MyClass
class MyClass
public class MyClass extends MySuperclass
public class MyClass implements MySuperinterface
public class MyClass extends MySuperclass implements MySuperinterface, MyOtherSuperinterface
```

To declare a class a serializable, use the `serial` keyword.

### Use Statements

To 'import' a class, use the `use` keyword. An example of this would be:

`use java.io.IOException`

You can use a class and give it an alias using the `as` keyword. An example of this would be:

`use java.io.IOException as TheException`

and then to reference the class later in your code, you would reference it as its alias.

To import multiple classes from one package, you can use the following syntax:

`use java.io.{IOException, InputStream, OutputStream}`

### Macro Statements

Macros are similar to `#define` statements in C and C++. The difference is that they only apply to function calls. This means that you can call a macro, and it will resolve to the macro's resolution. To define a macro, use the following call:

`macro define <name> as <replacement>`

To use a macro from another class, use the following call:

`macro use <name> from <class>`

To use all macros from a class, use the following call:

`macro use * from <class>`