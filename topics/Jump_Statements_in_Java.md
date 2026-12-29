# Jump Statements in Java

Last updated: 26 Nov 2026

Jump statements transfer control from one part of a program to another. They are commonly used to skip or terminate loop iterations, exit loops or `switch` statements, and return from methods.

- `continue` skips the rest of the current loop iteration.
- `break` exits the nearest enclosing loop or `switch` statement; a labeled `break` can exit a labeled statement.
- `return` completes the current method, optionally supplying a value to its caller.

## Types of Jump Statements

### `continue` Statement

The [`continue` statement](https://www.geeksforgeeks.org/java/continue-statement-in-java/) skips the remaining statements in the current iteration of a loop and proceeds to its next iteration. In a `for` loop, the update expression runs before the condition is checked again.

```java
class GFG {
    public static void main(String[] args) {
        for (int i = 0; i < 5; i++) {
            if (i == 2) {
                continue;
            }
            System.out.println(i);
        }
    }
}
```

**Output**

```text
0
1
3
4
```

When `i` is `2`, `continue` skips the `println` call for that iteration. The loop then continues with the next value of `i`.

### `break` Statement

The [`break` statement](https://www.geeksforgeeks.org/java/break-statement-in-java/) terminates the nearest enclosing loop or `switch` statement. Control continues with the statement immediately following it.

**Example:** Stop the loop when `i` reaches `4`.

```java
class GFG {
    public static void main(String[] args) {
        int n = 10;
        for (int i = 0; i < n; i++) {
            if (i == 4) {
                break;
            }
            System.out.println(i);
        }
    }
}
```

**Output**

```text
0
1
2
3
```

When `i` becomes `4`, `break` exits the loop immediately, so that value is not printed.

#### Labeled `break`

A labeled `break` exits the labeled statement, which can be useful for leaving nested loops directly.

```java
class Geeks {
    public static void main(String[] args) {
        outer:
        for (int i = 0; i < 3; i++) {
            for (int j = 0; j < 3; j++) {
                if (j == 2) {
                    break outer;
                }
                System.out.println(i + " " + j);
            }
        }
    }
}
```

**Output**

```text
0 0
0 1
```

When `j` becomes `2`, `break outer` exits the labeled outer loop as well as the inner loop.

### `return` Statement

The [`return` statement](https://www.geeksforgeeks.org/java/return-keyword-java/) exits the current method. A method with a non-`void` return type must return a value of a compatible type; a `void` method can use `return` without a value.

```java
class Geeks {
    static int add(int a, int b) {
        return a + b;
    }

    public static void main(String[] args) {
        System.out.println(add(5, 10));
    }
}
```

**Output**

```text
15
```

The `add` method returns the sum to its caller, and `main` prints that value. `return` is a reserved keyword and cannot be used as an identifier.