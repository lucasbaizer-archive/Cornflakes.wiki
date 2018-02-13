### Throwing Exceptions
To throw an exception, simply use the `throw` keyword as you would in Java. Followed by an instance of a `java.lang.Throwable` type, this will throw the exception. For example,

```
throw IOException()
throw RuntimeException()
throw Throwable()
```

all work. Whereas the following do not work:

```
throw 1
throw object()
throw Random()
```

because the given values are not subclasses of `java.lang.Throwable`.