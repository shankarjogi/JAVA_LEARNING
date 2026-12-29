# Operators in Java

Last updated: 23 Dec 2026

Java operators are symbols used to perform operations on variables and values. They enable data manipulation, mathematical calculations, comparisons, and decision-making in programs.

- Operators work with one, two, or three operands.
- They help construct expressions and control program execution.
- Precedence and associativity rules determine how expressions are grouped.

Java operators are commonly classified into the following types.

## Arithmetic Operators

[Arithmetic operators](https://www.geeksforgeeks.org/java/java-arithmetic-operators-with-examples/) perform mathematical operations such as addition, subtraction, multiplication, division, and remainder.

```java
class Geeks {
    public static void main(String[] args) {
        int a = 10, b = 3;

        System.out.println("Addition: " + (a + b));
        System.out.println("Subtraction: " + (a - b));
        System.out.println("Multiplication: " + (a * b));
        System.out.println("Division: " + (a / b));
        System.out.println("Remainder: " + (a % b));
    }
}
```

**Output**

```text
Addition: 13
Subtraction: 7
Multiplication: 30
Division: 3
Remainder: 1
```

**Explanation:** Arithmetic operators perform calculations on `a` and `b`. Since both operands are integers, division truncates the result toward zero.

## Unary Operators

[Unary operators](https://www.geeksforgeeks.org/java/java-unary-operator-with-examples/) work on a single operand. This example demonstrates increment (`++`), decrement (`--`), and unary minus (`-`).

```java
class GFG {
    public static void main(String[] args) {
        int a = 10, b = 10;

        // Increment and decrement
        System.out.println("Post-increment: " + (a++));
        System.out.println("Pre-increment: " + (++a));
        System.out.println("Post-decrement: " + (b--));
        System.out.println("Pre-decrement: " + (--b));

        // Unary minus
        System.out.println("Negation: " + (-a));
    }
}
```

**Output**

```text
Post-increment: 10
Pre-increment: 12
Post-decrement: 10
Pre-decrement: 8
Negation: -12
```

**Explanation:** Prefix operators update the value before returning it, while postfix operators return the original value before updating it. The unary minus operator changes the sign of a value.

## Assignment Operator

The [assignment operator](https://www.geeksforgeeks.org/java/java-assignment-operator-with-examples/) (`=`) assigns the result of a constant, variable, or valid expression to a compatible variable on the left. It has right-to-left associativity, allowing chained assignments.

```java
class GFG {
    public static void main(String[] args) {
        int a = 10;

        // Compound assignments
        a += 5;
        System.out.println(a);

        a -= 3;
        System.out.println(a);

        a *= 2;
        System.out.println(a);

        a /= 4;
        System.out.println(a);

        a %= 4;
        System.out.println(a);
    }
}
```

**Output**

```text
15
12
24
6
2
```

**Explanation:** Each compound assignment updates the value of `a`. For example, `a += 5` adds `5` to the current value and stores the result in `a`.

> **Note:** Compound assignments such as `+=` and `-=` can make update expressions more concise.

## Relational Operators

[Relational operators](https://www.geeksforgeeks.org/java/java-relational-operators-with-examples/) check relationships such as equality, greater than, and less than. They return Boolean results and are often used in loops and conditional statements.

```java
class Geeks {
    public static void main(String[] args) {
        int a = 10, b = 5;

        // Comparison operations
        System.out.println(a > b);
        System.out.println(a < b);
        System.out.println(a >= b);
        System.out.println(a <= b);
        System.out.println(a == b);
        System.out.println(a != b);
    }
}
```

**Output**

```text
true
false
true
false
false
true
```

**Explanation:** Each expression compares `a` and `b` and returns either `true` or `false`.

## Logical Operators

[Logical operators](https://www.geeksforgeeks.org/java/java-logical-operators-with-examples/) perform logical AND and OR operations. The conditional AND (`&&`) and OR (`||`) operators short-circuit: the second condition is not evaluated when the first operand determines the result.

```java
class Geeks {
    public static void main(String[] args) {
        boolean a = true, b = false;

        // Logical operations
        System.out.println(a && b);
        System.out.println(a || b);
        System.out.println(!a);
    }
}
```

**Output**

```text
false
true
false
```

- `&&` returns `true` when both operands are true. It skips the second operand if the first is false.
- `||` returns `true` when at least one operand is true. It skips the second operand if the first is true.
- `!` reverses a Boolean value.

## Ternary Operator

The [ternary operator](https://www.geeksforgeeks.org/java/java-ternary-operator/) selects one of two expressions based on a Boolean condition. It takes three operands.

**Syntax:**

```java
condition ? expression1 : expression2;
```

```java
class Geeks {
    public static void main(String[] args) {
        int a = 20, b = 10;

        // Find the greater value
        int max = (a > b) ? a : b;
        System.out.println(max);
    }
}
```

**Output**

```text
20
```

**Explanation:** Since `a` is greater than `b`, the ternary operator selects `a` and assigns its value to `max`.

## Bitwise and Shift Operators

[Bitwise](https://www.geeksforgeeks.org/java/bitwise-operators-in-java/) and [shift operators](https://www.geeksforgeeks.org/java/shift-operator-in-java/) perform operations on the binary representation of integer values.

- Bitwise operators (`&`, `|`, `^`, `~`) manipulate individual bits using AND, OR, XOR, and complement operations.
- Shift operators (`<<`, `>>`, `>>>`) move bits to the left or right.

```java
class Geeks {
    public static void main(String[] args) {
        int a = 10, b = 12;

        // Bitwise operations
        System.out.println("AND: " + (a & b));
        System.out.println("OR: " + (a | b));
        System.out.println("XOR: " + (a ^ b));
        System.out.println("Complement: " + (~a));

        // Shift operations
        System.out.println("Left Shift: " + (a << 2));
        System.out.println("Signed Right Shift: " + (a >> 1));
        System.out.println("Unsigned Right Shift: " + (a >>> 1));
    }
}
```

**Output**

```text
AND: 8
OR: 14
XOR: 6
Complement: -11
Left Shift: 40
Signed Right Shift: 5
Unsigned Right Shift: 5
```

**Explanation:**

- `&`, `|`, and `^` perform operations on corresponding bits of both operands.
- `~` inverts all bits of its operand.
- `<<` shifts bits to the left.
- `>>` shifts bits to the right while preserving the sign.
- `>>>` shifts bits to the right and fills vacant positions with zeros.

> **Note:** Bit shifting is not always equivalent to multiplication or division by powers of two because of overflow, sign handling, and rounding differences.

## `instanceof` Operator

The [`instanceof` operator](https://www.geeksforgeeks.org/java/instanceof-keyword-in-java/) checks whether an object is an instance of a specified class or implements a specified interface. It returns a Boolean value.

**Syntax:**

```java
objectReference instanceof Type
```

```java
class Geeks {
    public static void main(String[] args) {
        Object obj = "Hello";

        System.out.println(obj instanceof String);
        System.out.println(obj instanceof Integer);
    }
}
```

**Output**

```text
true
false
```

**Explanation:** The object contains a `String` value, so the first expression returns `true` and the second returns `false`.

## Common Mistakes to Avoid

- Using `=` for assignment when `==` is intended for comparison.
- Comparing calculated floating-point values using `==` without considering precision errors.
- Using `==` instead of `equals()` to compare string contents.
- Ignoring operator precedence in complex expressions.
- Confusing prefix and postfix increment or decrement operators.

**Related article:** [Operator Precedence and Associativity in Java](https://www.geeksforgeeks.org/java/operator-precedence-and-associativity-in-java/).