# Contents

> * [Reproducing the issue](#reproducing-the-issue)
> * [Solution](#solution)
> * [Pressing Enter is the issue](#pressing-enter-is-the-issue)
> * [Code Demos](#code-demos)

___

# Reproducing the issue

Given the input:

```
1
2
Hello World
```

This will be buffered as

```
1\n2\nHello World\n
```

Writing a `Scanner` to read the data:

```java
Scanner scanner = new Scanner(System.in);

System.out.println(scanner.nextInt());
System.out.println(scanner.nextInt());
System.out.println(scanner.nextLine());
```

The code above will print

```
1
2
```

"Hello World" did not print.
___

# Solution

Add a dummy `nextLine()` after the last non-`nextLine()` call.

```java
Scanner scanner = new Scanner(System.in);

System.out.println(scanner.nextInt());
System.out.println(scanner.nextInt());
scanner.nextLine(); // dummy call

System.out.println(scanner.nextLine());
```
___

# Pressing "Enter" is the issue

Notice the extra `\n` characters that were added? 

**When the user presses <kbd>Enter</kbd> or <kbd>Return</kbd> to submit data via console, `\n` get added after the input**

**The only method capable of consuming `\n` by default is `nextLine()`**

Let's see how `Scanner` is processing input:

### Diving in

* **Step 1:** Reading the first number

  * Buffer Before: `1\n2\nHello World\n`

  * Operation: `nextInt()` - _looks for the next available number, consumes it_
  
  * Value Consumed: `1`

  * Buffer After: `\n2\nHello World\n`

* **Step 2:** Reading the 2nd number

  * Buffer before: `\n2\nHello World\n1`

  * Operation: `nextInt()` - _looks for the next available number, consumes it_

  * Value Consumed: `2`

  * Buffer After: `\nHello World\n`

* **Step 3:** Reading the sentence **(!! This is where the issue occurs !!)**

  * Buffer before: `\nHello World\n`

  * Operation: `nextLine()` - _consumes everything from the beginning, up to the next `\n`

  * Value Consumed: `\n`

  * Buffer After: `Hello World\n`

___

# Code Demos

> * [scanner/**ScannerNextLineIssueDemo**](https://github.com/discorddioxin/Java-Demos/blob/master/scanner/ScannerNextLineIssueDemo.java)
> 
> * [scanner/**ScannerNextLineFixDemo**](https://github.com/discorddioxin/Java-Demos/blob/master/scanner/ScannerNextLineFixDemo.java)