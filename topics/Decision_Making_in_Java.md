# Decision Making in Java - Conditional Statements

Last updated: 26 Nov 2026

Decision-making statements in [Java](https://www.geeksforgeeks.org/java/introduction-to-java/) control the flow of a program by selecting which block of code to execute based on specified conditions.

- Conditions in `if` and `if-else` statements must evaluate to a `boolean` value.
- Conditional statements support single, multiple, and nested checks.

## Types of Decision-Making Statements

Java provides several ways to select which code to execute:

1. The `if` statement executes a block when its condition is true.
2. The `if-else` statement chooses between two blocks.
3. Nested `if` statements check a condition inside another conditional block.
4. An `if-else-if` ladder checks multiple conditions in order.
5. A `switch` statement selects a branch based on a value.

## The `if` Statement

The [`if` statement](https://www.geeksforgeeks.org/java/java-if-statement-with-examples/) executes a block of code only when its condition is true.

```java
class Geeks {
    public static void main(String[] args) {
        int i = 10;

        if (i < 15) {
            System.out.println("Condition is True");
        }
    }
}
```

**Output**

```text
Condition is True
```

The condition is evaluated first. If it is true, the block runs; otherwise, the block is skipped. In either case, execution continues after the `if` statement. If curly braces are omitted, only the next statement belongs to the `if`; using braces is recommended for clarity.

## The `if-else` Statement

The [`if-else` statement](https://www.geeksforgeeks.org/java/java-if-else-statement-with-examples/) executes one block when the condition is true and another when it is false.

```java
class Geeks {
    public static void main(String[] args) {
        int i = 10;

        if (i < 15) {
            System.out.println("i is smaller than 15");
        } else {
            System.out.println("i is greater than or equal to 15");
        }
    }
}
```

**Output**

```text
i is smaller than 15
```

Java evaluates the condition and runs exactly one of the two branches. After that branch finishes, execution continues after the conditional statement.

## Nested `if` Statement

A [nested `if`](https://www.geeksforgeeks.org/java/nested-if-in-java/) is an `if` statement inside another `if` statement. It is useful when checking a second condition depends on the first condition being true.

```java
class Geeks {
    public static void main(String[] args) {
        int i = 10;

        if (i < 15) {
            System.out.println("i is smaller than 15");

            if (i == 10) {
                System.out.println("i is exactly 10");
            }
        }
    }
}
```

**Output**

```text
i is smaller than 15
i is exactly 10
```

The outer condition is checked first. The inner condition is reached only if the outer condition is true; its block runs only if the inner condition is also true.

## `if-else-if` Ladder

An `if-else-if` ladder checks multiple conditions from top to bottom. The block for the first true condition runs, and the remaining conditions are skipped. The final `else` branch is optional and runs if no preceding condition is true.

```java
class Geeks {
    public static void main(String[] args) {
        int i = 20;

        if (i == 10) {
            System.out.println("i is 10");
        } else if (i == 15) {
            System.out.println("i is 15");
        } else if (i == 20) {
            System.out.println("i is 20");
        } else {
            System.out.println("i is not present");
        }
    }
}
```

**Output**

```text
i is 20
```

## `switch` Statement

The [`switch` statement](https://www.geeksforgeeks.org/java/switch-statement-in-java/) is a multiway branch statement. It compares its expression with `case` labels and transfers execution to the matching branch.

```java
class Geeks {
    public static void main(String[] args) {
        int num = 20;

        switch (num) {
            case 5:
                System.out.println("It is 5");
                break;
            case 10:
                System.out.println("It is 10");
                break;
            case 15:
                System.out.println("It is 15");
                break;
            case 20:
                System.out.println("It is 20");
                break;
            default:
                System.out.println("Not present");
        }
    }
}
```

**Output**

```text
It is 20
```

The `switch` expression is evaluated and compared with each `case` label. When a case matches, its statements execute. In this traditional `switch` form, `break` exits the switch; without it, execution can continue into subsequent cases (fall-through). The optional `default` branch runs when no case matches.

## Ternary Operator (`? :`)

The ternary operator is a conditional operator that provides a concise way to choose between two expressions.

**Syntax**

```java
condition ? expressionIfTrue : expressionIfFalse
```

```java
class Geeks {
    public static void main(String[] args) {
        int a = 10;
        int b = 20;
        int max = (a > b) ? a : b;

        System.out.println("Maximum is " + max);
    }
}
```

**Output**

```text
Maximum is 20
```

The condition `a > b` is false, so the expression after the colon (`b`) is selected and assigned to `max`. Use the ternary operator for simple choices; use `if-else` when the branches require multiple statements or the expression would be difficult to read.