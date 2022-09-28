If `x` and `y` are the same type:

```java
int x = 10;
int y = 10;
```
Both operations proceed without error:

```java
x += y;
x = x + y;

// no errors
```

But, if we used different types...

```java
int x = 10;
long y = 10; // now a long

x += y; // WORKS FINE
x = x + y; // ERROR
```

# *How? Why?*

There are 3 main topics involved here:

- [**Integer Operations** - *JLS §4.2.2*](https://docs.oracle.com/javase/specs/jls/se19/html/jls-4.html#jls-4.2.2)
- [**Simple Assignment Operations** - *JLS §15.26.1*](https://docs.oracle.com/javase/specs/jls/se19/html/jls-15.html#jls-15.26.1)
  - [**Assignment Contexts** - *JLS §5.2*](https://docs.oracle.com/javase/specs/jls/se19/html/jls-5.html#jls-5.2)
- [**Compound Assignment Operations** - *JLS §15.26.2*](https://docs.oracle.com/javase/specs/jls/se19/html/jls-15.html#jls-15.26.2)

**To understand the error, you must understand these topics.**

## Integer Operations

`x + y` is an **Integer Operation**. It uses a _numerical operator_.

What does the JLS have to say about it?

> The Java programming language provides a number of operators that act on integral values:
> - The *numerical operators*, which **result in a value of type `int` or `long`**:
>   - The additive operators + and -
> 
> [<sup>*JLS §4.2.2 - Integer Operations*</sup>](https://docs.oracle.com/javase/specs/jls/se19/html/jls-4.html#jls-4.2.2)

### Addition always returns an `int` or `long`??

This is true, _for [integral types](https://docs.oracle.com/javase/specs/jls/se19/html/jls-4.html#jls-4.2.1)_.

> The values of the **integral types** are integers in the following ranges:
> - For `byte`, from -128 to 127, inclusive
> - For `short`, from -32768 to 32767, inclusive
> - For `int`, from -2147483648 to 2147483647, inclusive
> - For `long`, from -9223372036854775808 to 9223372036854775807, inclusive
> - For `char`, from '\u0000' to '\uffff' inclusive, that is, from 0 to 65535
> 
> [<sup>*JLS §4.2.1 - Integral Types and Values*</sup>](https://docs.oracle.com/javase/specs/jls/se19/html/jls-4.html#jls-4.2.1)

If using a _[floating point type](https://docs.oracle.com/javase/specs/jls/se19/html/jls-4.html#jls-4.2.3)_, such as `float` or `double`, the result would be a floating point value.

> If at least one of the operands to a binary operator is of floating-point type, then the operation is a floating-point operation, **even if the other operand is integral**.
> 
> [<sup>*JLS §4.2.4 - Floating-Point Operations*</sup>](https://docs.oracle.com/javase/specs/jls/se19/html/jls-4.html#jls-4.2.4)

### Puzzler

What if both values were `short` values?

```java
short x = 10;
short y = 10;

short answer = x + y; // ERROR
```

`answer` expected a `short` value. But the rule above says `x + y` can't return a `short`.

### Diving in

What does an integer operation return? A `long`? An `int`?

> If an integer operator *(other than a shift operator)* **has at least one operand of type long**, then the operation is carried out using 64-bit precision, and **the result of the numerical operator is of type long**.
> 
> [<sup>*JLS §4.2.2 - Integer Operations*</sup>](https://docs.oracle.com/javase/specs/jls/se19/html/jls-4.html#jls-4.2.2)

In our initial code, `x + y` would return a `long`. **We cannot assign a `long` value to an `int` variable!**

> If the type of the right-hand operand is not assignment compatible with the type of the variable *(§5.2)*, then a compile-time error occurs.
> 
> [<sup>**JLS §15.26.1 - Simple Assignment Operator =**</sup>](https://docs.oracle.com/javase/specs/jls/se19/html/jls-15.html#jls-15.26.1)

§5.2 brings us to Assignment Contexts, which explains compatibility between types.

> Assignment contexts allow the value of an expression to be assigned *(§15.26)* to a variable; the type of the expression must be converted to the type of the variable.
> 
> Assignment contexts allow the use of one of the following:
> 
> - *[somewhat long list of compatibilities]*
> 
> [<sup>**JLS §5.2 - Assignment Contexts</sup>**](https://docs.oracle.com/javase/specs/jls/se19/html/jls-5.html#jls-5.2)

`long -> int` is a **narrowing primitive conversion**

> 22 specific conversions on primitive types are called the narrowing primitive conversions:
> - long to byte, short, char, or int
> 
> [<sup>**JLS §5.1.3 - Narrowing Primitive Conversion**</sup>](https://docs.oracle.com/javase/specs/jls/se19/html/jls-5.html#jls-5.1.3)

Narrowing primitive conversions are not on the list of compatibilities.

Thus, an error occurs when trying to assign a `long` value to an `int` variable.

**`x + y` returned a `long`, hence the error in our initial code!**

## Compound Assignment Operations

Under Construction/Coming soon.

Here's the gist:

> `E1 op= E2` is equivalent to `E1 = (T) ((E1) op (E2))`
> 
> [<sup>**JLS §15.26.2 - Compound Assignment Operations**</sup>](https://docs.oracle.com/javase/specs/jls/se19/html/jls-15.html#jls-15.26.2)

The result of `E1 op E2`, such as `shortValue + longValue`, is always casted to the first/leftmost operand.

This bypasses the rules of numeric promotion which occurs during integer operations using numerical operators.

## Summary

Under Construction/Coming soon.

Here's the gist:

```java
int x = 10;
long y = 10; 

x += y; // LINE 1, WORKS
x = x + y; // LINE 2, ERROR
```

Line 1 expands to `x = (int) (x + y)`, since the first operand, `x`, is an `int` value.

Line 2 expands to `x = (long) x + y`, since one of the operands, `y`, is a `long` balue