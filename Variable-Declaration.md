### Local Variables

Local variables can be declared in several different ways:

```
var stringValue = "a value"
var explicitlyTypedStringValue: string = "a value"
var uninitializedStringType: string
```

A value can be assigned to a variable, and the variable will assume the type of the value. A variable can be given an explicit type and a value, and the compiler will ensure the type matches the value. A variable can be given a type and no value.

The following will error:

```
var untypedWithoutValue
var typedWithIncorrectValue: string = 1
```

The first one errors because no type can be assumed, and the second errors because the value does not correspond with the explicit type.

Constant variables use the `const` keyword instead of the `var` keyword. Constant variables must be assigned a value when they are declared.

### Member Variables
Member variables are declared like local variables, but _require an explicit type_. They can also have modifiers, such as `public`, `static`, etc. For example,

```
public static var first: i32 = 1
var second: string = "hello"
private const third: object = object()
```

all compile, whereas

```
public static var first = 1
```

does not compile because it was not given an explicit type.

### Parameters
Parameters are declared like local variables, but require an explicit type, similar to member variables. They do not use the `var` or `const` keyword. For example,

```
public func myFunction(firstParameter: i32) {
    // ...
}
```

### Variable Mutability Paradigm
It is a common paradigm in Cornflakes to only declare a variable as a `var` instead of a `const` if it is ever changed. It you have a variable which has a value that is never changed, then you should always use `const`.
