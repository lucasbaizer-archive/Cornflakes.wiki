### What is operator overloading?
Operator overloading allows objects to have mathematical or boolean operations performed on them, with the logic for doing so being explicitly written in the form a [function](https://github.com/LucasBaizer/Cornflakes/wiki/Functions). Instead of using the `func` keyword, operator overloads use the `operator` keyword, and the `static` keyword is implied.

### Declaring Operator Overloads
Operator overloads look like the following:

```
[modifiers] operator [operator]([parameter of declaring type], [comparing variable]) -> [declaring type] {
    // ...
}
```

For example, to declare an override for the `+` mathematical operator for the `CustomNumber` object to add two `CustomNumber`s together, the class structure could look something like this:

```
class CustomNumber

var val: i32

constructor(val: i32) {
    super()

    this.val = val
}

static operator func +(par1: CustomNumber, par2: CustomNumber) -> CustomNumber {
    return CustomNumber(par1.val + par2.val)
}
```

To use the overload, an example could look like this:

```
var x = CustomNumber(1)
var y = CustomNumber(2)
var sum = x + y
println!(sum.val)
```

and this would print `3`.

### Predefined Operator Overloads
The `add`, `subtract`, `multiply`, and `divide` methods are overloaded for `java.lang.BigInteger` and `java.lang.BigDecimal` (via the `+`, `-`, `*`, and `/` operators). In the future, all operators will be overloaded for these classes.

The `equals` method is overloaded for `java.lang.String` objects using the `==` operator. So, you no longer have to do that awful Java notation where to compare strings you have to use the `equals` method.