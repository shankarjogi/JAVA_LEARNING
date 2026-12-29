# Loops in Java

Last updated: 18 Dec 2026

Loops in programming execute a block of code repeatedly until a specified condition is met. They help reduce code duplication and make programs more efficient and readable. In [Java](https://www.geeksforgeeks.org/java/java/), loops are essential for handling repetitive tasks.

- Execute code multiple times based on a condition.
- Avoid repetitive code.

**Example:** Printing even numbers from 2 to 10.

```java
public class GFG {
    public static void main(String[] args) {
        for (int i = 2; i <= 10; i += 2) {
            System.out.println(i);
        }
    }
}
```

**Output**

```text
2
4
6
8
10
```

The loop starts at 2 and increments by 2 until its condition becomes false.

## Types of Loops

Java provides several loops for repeating a block of code based on a condition or traversing an array or collection.

### `for` Loop

The [`for` loop](https://www.geeksforgeeks.org/java/java-for-loop-with-examples/) is useful when the number of iterations is known. Its header groups the initialization, condition, and update expression.

**Syntax**

```java
for (initialization; condition; update) {
    // Code to execute
}
```

**Example:** Print numbers from 0 to 10 on one line.

```java
class Geeks {
    public static void main(String[] args) {
        for (int i = 0; i <= 10; i++) {
            System.out.print(i + " ");
        }
    }
}
```

**Output**

```text
0 1 2 3 4 5 6 7 8 9 10 
```

Initialization runs once before the loop begins. The condition is checked before each iteration; when it is true, the body runs and then the update expression executes. The loop terminates when the condition is false.

### `while` Loop

A [`while` loop](https://www.geeksforgeeks.org/java/java-while-loop-with-examples/) checks its condition before executing the body. It is useful when repetition depends on a condition and the number of iterations may not be known in advance.

**Syntax**

```java
while (condition) {
    // Code to execute
}
```

**Example:** Print numbers from 0 to 10 on one line.

```java
class Geeks {
    public static void main(String[] args) {
        int i = 0;
        while (i <= 10) {
            System.out.print(i + " ");
            i++;
        }
    }
}
```

**Output**

```text
0 1 2 3 4 5 6 7 8 9 10 
```

The condition is evaluated before each iteration. If it is true, the body executes; otherwise, the loop ends. Ensure that the body updates state used by the condition when necessary, or the loop may never terminate.

### `do-while` Loop

The [`do-while` loop](https://www.geeksforgeeks.org/java/java-do-while-loop-with-examples/) checks its condition after executing the body, so the body always runs at least once.

**Syntax**

```java
do {
    // Code to execute
} while (condition);
```

**Example:** Print numbers from 0 to 10 on one line.

```java
class Geeks {
    public static void main(String[] args) {
        int i = 0;
        do {
            System.out.print(i + " ");
            i++;
        } while (i <= 10);
    }
}
```

**Output**

```text
0 1 2 3 4 5 6 7 8 9 10 
```

After the body runs, the condition is evaluated. If it is true, another iteration begins. Note that the `while` condition at the end of a `do-while` loop must be followed by a semicolon.

### Enhanced `for` Loop (`for-each`)

The [enhanced `for` loop](https://www.geeksforgeeks.org/java/for-each-loop-in-java/) simplifies traversal of arrays and collections without explicitly managing an index.

**Syntax**

```java
for (dataType variable : arrayOrCollection) {
    // Use the current element
}
```

**Example:** Iterate through an array of names.

```java
class Geeks {
    public static void main(String[] args) {
        String[] names = {"Sweta", "Gudly", "Amiya"};

        for (String name : names) {
            System.out.println("Name: " + name);
        }
    }
}
```

**Output**

```text
Name: Sweta
Name: Gudly
Name: Amiya
```

The enhanced `for` loop visits each element in iteration order. Use a traditional `for` loop when you need an index or need to control traversal more directly.

## Common Loop Mistakes

- **Infinite loops:** The condition never becomes false, or the loop body does not update the state that controls it.
- **Off-by-one errors:** Incorrect boundaries cause too many or too few iterations, such as using `i <= 5` instead of `i < 5` when exactly five iterations are needed starting at 0.
- **Skipped iterations or elements:** Modifying a loop variable or changing a collection unexpectedly can skip work.
- **Accidental empty loop bodies:** A stray semicolon after a loop header can make the body empty.

## Difference Between Java Loops

| Feature | `for` | `while` | `do-while` | Enhanced `for` |
| --- | --- | --- | --- | --- |
| Condition check | Before each iteration | Before each iteration | After each iteration | Managed by traversal |
| Minimum executions | 0 | 0 | 1 | 0 |
| Update | Usually in loop header | Usually inside body | Usually inside body | Automatic traversal |
| Suitable for | Known iteration counts or indexed traversal | Condition-based repetition | Repetition that must run at least once | Arrays and collections |