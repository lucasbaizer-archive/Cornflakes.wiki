### What is operator overloading?
Operator overloading allows objects to have mathematical or boolean operations performed on them, with the logic for doing so being explicitly written in the form a [function](https://github.com/LucasBaizer/Cornflakes/wiki/Functions).

### Declaring Operator Overloads
Operator overloads look like the following:

```
[modifiers] static operator func [operator]([parameter of declaring type], [comparing variable]) -> [declaring type] {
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