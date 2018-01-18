## Primitive Types
### JVM Primitives

* `i8`: an 8-bit signed integer (`byte` in Java)
* `i16`: a 16-bit signed integer (`short` in Java)
* `i32`: a 32-bit signed integer (`int` in Java)
* `i64`: a 64-bit signed integer (`long` in Java)
* `f32`: a 32-bit floating-point decimal (`float` in Java)
* `f64`: a 64-bit floating-point decimal (`double` in Java)
* `char`: a single-character constant (`char` in Java)
* `bool`: a boolean, either true or false (`boolean` in Java)

### Primitive Aliases

In Cornflakes, there are two object types stored in the heap which follow the case-style of primitives. These two types are `string` and `object`, where `string` is an alias for `java.lang.String`, and `object` is an alias for `java.lang.Object`.