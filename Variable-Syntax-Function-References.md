## Variable Syntax Function References
Getters and setters can be called normally, but they also can be referenced like variables.

### Getters
As an example, you can call a method named `getVariable()` in two ways:

```
var x = obj.getVariable()
var x = obj.variable
```

The first is the traditional way to get the variable. The second is syntactical sugar for the first.
To reference a getter with variable-syntax, there is a small, but specific, set of requirements:

* The function should have no parameters
* The function should have a return type which is not `void`

The getter does _not_ have to start with the word `get`. If a function which meets the requirements that does not start with `get` exists and is named the same at the variable-syntax given, it will be called. For example,

```
use java.util.Random
// ...
var randomGenerator = Random()
var oneWay = randomGenerator.nextInt()
var anotherWay = randomGenerator.nextInt
```

Although the function `nextInt` does not start with the word `get`, it can still be called using variable-syntax because it meets the requirements.

### Setters
To call a setter `setVariable(i32)`, you can use two ways as well:

```
obj.setVariable(1)
obj.variable = 1
```

The second is syntactical sugar for the first. Similar to getters, there are a specific set of requirements for this to work:

* The function _should start with the word_ `get`
* The function should have exactly 1 parameter
* The function should have a return type which is `void`

This means that a function with 1 parameter and returns `void` cannot be called using variable-syntax unless it starts with the word `set`. The reason for this is that otherwise, extremely bad-looking could could be written. For example,

```
use java.io.ObjectOutputStream
// ...
var toWrite = object()
var oos = ObjectOutputStream(FileOutputStream("myfile"))
oos.writeObject = toWrite
```

Because the `writeObject` function has 1 parameter and returns `void`, it would be able to be called without the requirement of the setter starting with the word `set`. In the above example, the code makes no sense at all because the `writeObject` method does not set anything at all. This is why this requirement exists.