# Introduction
This document describes solutions to common use cases.

In all examples below, it is assumed you have already included the static import at the top of all your class as follows:
```
import static com.github.opennano.reflectionassert.ReflectionAssertions.*;
```

# Use Cases
## Strict Object Comparison
Consider the following class:

```
class MyObject {

  String myStringField;
  int myIntField;
  
  MyObject(String myStringField, int myIntField) {
    this.myStringField = myStringField;
    this.myIntField = myIntField;
  }
}
```

Let's compare two instances of this object:

```
MyObject expected = new MyObject("abc", 123);
MyObject actual = new MyObject("abc", 123);
assertReflectionEquals(expected, actual);
```
This code will execute normally, not throwing an exception, because both fields are equal. Now let's try again when the fields aren't the same:

```
MyObject expected = new MyObject("abc", 123);
MyObject actual = new MyObject("xyz", 123);
assertReflectionEquals(expected, actual);
```
This time we will get a ReflectionAssertionException with the following message:

```
Path:       $.myStringField
Expected:   "abc"
Actual:     "xyz"
```