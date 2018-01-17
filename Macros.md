Macros are similar to `#define` statements in C and C++. The difference is that they only apply to function calls. This means that you can call a macro, and it will resolve to the macro's resolution. To define a macro, use the following call:

`macro define <name> as <replacement>`

To use a macro from another class, use the following call:

`macro use <name> from <class>`

To use all macros from a class, use the following call:

`macro use * from <class>`

To reference a macro from code, use the following syntax:

`[name]!([parameters])`

For example, `println!("Hello, World!")`