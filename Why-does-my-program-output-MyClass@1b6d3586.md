# Contents
> * [Custom class](#custom-class)
>   * [Reproducing the issue](#reproducing-the-issue)
>   * [Solution](#solution)
> * [Array](#array)
>   * [Reproducing the issue](#reproducing-the-issue-1)
>   * [Solution](#solution-1)

___

# Custom class

## Reproducing the issue

Given the class

```java
class MyClass {
    
}
```

And given an instance of the class

```java
MyClass instance = new MyClass();
```

Attempting to print the instance

```java
System.out.println(instance)
```

Or attempting to append the instance to a UI element as a `String`

```java
String text = instance.toString();
textField.setText(text);
```

Results in output similar to the following

```
MyClass@1b6d3586
```
<sup>_(Or something similar)_</sup>

## Solution

Override the `toString()` method in `MyClass`

```java
class MyClass {
    @Override
    public String toString() {
        return "New output";
    }
}
```

You can output the data you desire

```java
class MyClass {
    private String textData;
    private int numberData;

    @Override
    public String toString() {
        return textData + " " + numberData;
    }
}
```

You may now print your object as expected

```java
MyClass instance = new MyClass();
System.out.println(instance);
```

___

# Array

## Reproducing the issue

Given the array

```java
String[] array = { "one", "two" };
```

Attempting to print the arary

```java
System.out.println(array);
```

Results in the following:
```
[Ljava.lang.String;@e9e54c2
```
<sup>_(Or something similar)_</sup>

## Solution

Use `Arrays.toString` to convert the array to a `String`

```java
String s = Arrays.toString(array);
System.out.println(s);
```