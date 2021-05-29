# Contents
> * [Reproducing the issue](#reproducing-the-issue)
> * [Solution](#solution)

___

# Reproducing the issue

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

___

# Solution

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