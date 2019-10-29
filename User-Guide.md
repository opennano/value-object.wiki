# Introduction
This document describes solutions to common use cases.

In all examples below, it is assumed you have already included the static imports at the top of all your class as follows:
```
import static com.github.opennano.reflectionassert.ReflectionAssertions.*;
import static com.github.opennano.reflectionassert.LeniencyMode.*;
```

# Use Cases
## Comparing Numbers
All subtypes of Number are always comparable with each other. This is done internally by converting the Number to a double value. Thus this test will pass
```
assertReflectionEquals(1, 1f);
```
because the integer 1 will be promoted to a double, as will the float 1.0, and that double value is the same.
## Comparing Collections
Collections and arrays are always comparable with each other, provided the collection iterator provides values in a guaranteed order. The comparison engine will compare each item in the collection or array by index. If the values do not match, a difference is reported. If the size of each collection or array is different, them missing or unexpected differences will be reported for all unmatched positions. If an unordered collection is used (and IGNORE_ORDER is not specified), an exception will be thrown as the test would otherwise not produce consistent results.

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

## Object Comparison Ignoring Defaults
Using the same class as above, we can also tell the comparison engine to ignore specific fields by setting them to Java default values (null, 0, false, etc.). Here's an example where the String field is ignored:

```
MyObject expected = new MyObject(null, 123);
MyObject actual = new MyObject("abc", 123);
assertReflectionEquals(expected, actual, IGNORE_DEFAULTS);
```
This code will execute normally, not throwing an exception, because the expected object's string field is a Java default (null). Note that this operation is not symmetric: reversing the expected and actual object would throw an exception because the comparison engine will expect "abc" and instead get a null. Comparison would also fail if we exclude the IGNORE_DEFAULTS hint as the engine would then compare null and "abc".

## Object Comparison Ignoring Collection Order
In many cases collection order is not important to the object being tested, or you may be using an API that does not guarantee order (i.e. Set<String>). In this case, order should be ignored.

Let's compare a collection and array that are the same but have a different order:

```
assertReflectionEquals(Arrays.asList(1, 2), new int[]{2, 1}, LENIENT_ORDER);
```
This code will execute normally, not throwing an exception, because both 2 and 1 are present in both the expected and actual objects. Note that the comparison seemlessly handles comparing a List and array, as well as comparing int and Integer elements.

## Object Comparison Ignoring Dates
In many cases timestamps are created on objects in the course of running a test, for example an "updateDate" field on a persistent record. Setting expectations against dynamic values such as this is tedious and counterproductive--what we typically want is to assert that a date was set, but ignore the actual value it was set to. This can be done by specifying the LENIENT_DATES hint:
```
assertReflectionEquals(new Date(1), new Date(2), LENIENT_DATES);
```
This code will execute normally, not throwing an exception, because both values are non-null dates. If either were null this assertion would fail. The would also pass if both arguments were null.

## Combining Leniency Modes
Any of the leniency modes described above can be combined. In fact, the combination of ignoring defaults and collection order is typical and so a convenience method, assertLenientEquals(), is provided for it. A call to 
```
assertLenientEquals(expected, actual)
```
is identical to calling
```
assertReflectionEquals(expected, actual, IGNORE_DEFAULTS, LENIENT_ORDER);
```