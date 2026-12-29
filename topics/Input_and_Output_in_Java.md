# Input and Output in Java

Last updated: 22 Dec 2026

Input and output are fundamental operations in Java programs. Input allows a program to receive data, while output allows it to display results.

- Java commonly uses the `Scanner` class to take console input.
- `System.out.print()`, `System.out.println()`, and `System.out.printf()` are commonly used to display output.

## Input and Output

Data generally flows in two directions in a Java program: `System.in` receives standard input, `System.out` displays regular output, and `System.err` displays error messages. Standard input is normally connected to the keyboard, while output streams are normally connected to the console.

For example, a program can read two numbers, add them, and display their sum:

```java
import java.util.Scanner;

class GFG {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        System.out.print("Enter first number: ");
        int a = sc.nextInt();

        System.out.print("Enter second number: ");
        int b = sc.nextInt();

        System.out.println("Sum: " + (a + b));

        sc.close();
    }
}
```

**Example console session**

```text
Enter first number: 10
Enter second number: 20
Sum: 30
```

Here, `Scanner` reads the values entered by the user, while `System.out.println()` displays the result.

## Printing Output

Java provides the standard output stream [System.out](https://www.geeksforgeeks.org/java/system-out-println-in-java/) for displaying information on the console. The three commonly used methods are:

### 1. Using `System.out.print()`

The `print()` method displays output without adding a new line.

```java
class GFG {
    public static void main(String[] args) {
        System.out.print("Hello ");
        System.out.print("Geeks");
    }
}
```

**Output**

```text
Hello Geeks
```

Both statements produce output on the same line.

### 2. Using `System.out.println()`

The `println()` method prints the given value and then moves to the next line.

```java
class GFG {
    public static void main(String[] args) {
        System.out.println("Hello");
        System.out.println("Geeks");
    }
}
```

**Output**

```text
Hello
Geeks
```

### 3. Using `System.out.printf()`

The `printf()` method is used when formatted output is required.

```java
class GFG {
    public static void main(String[] args) {
        String name = "Alice";
        int age = 25;

        System.out.printf("Name: %s, Age: %d%n", name, age);
    }
}
```

**Output**

```text
Name: Alice, Age: 25
```

Here, `%s` formats a string, `%d` formats an integer, and `%n` inserts a platform-appropriate line separator.

## Taking Input

Java provides several ways to take input. For beginners, the `Scanner` class from the `java.util` package is one of the simplest approaches.

Import `Scanner` and create an object connected to standard input:

```java
import java.util.Scanner;

Scanner sc = new Scanner(System.in);
```

`System.in` represents the standard input stream, which is normally connected to the keyboard.

### Example: Taking Integer Input

```java
import java.util.Scanner;

class GFG {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        System.out.print("Enter your age: ");
        int age = sc.nextInt();

        System.out.println("Your age is: " + age);

        sc.close();
    }
}
```

**Example console session**

```text
Enter your age: 25
Your age is: 25
```

## Taking Different Types of Input

The `Scanner` class provides different methods for different types of data.

| Method | Used for | Example |
| --- | --- | --- |
| [`nextInt()`](https://www.geeksforgeeks.org/java/scanner-nextint-method-in-java-with-examples/) | Integer | `int n = sc.nextInt();` |
| [`nextLong()`](https://www.geeksforgeeks.org/java/scanner-nextlong-method-in-java-with-examples/) | Long integer | `long n = sc.nextLong();` |
| [`nextFloat()`](https://www.geeksforgeeks.org/java/scanner-nextfloat-method-in-java-with-examples/) | Float | `float n = sc.nextFloat();` |
| [`nextDouble()`](https://www.geeksforgeeks.org/java/scanner-nextdouble-method-in-java-with-examples/) | Double | `double n = sc.nextDouble();` |
| [`nextBoolean()`](https://www.geeksforgeeks.org/java/scanner-nextboolean-method-in-java-with-examples/) | Boolean | `boolean b = sc.nextBoolean();` |
| [`next()`](https://www.geeksforgeeks.org/java/scanner-next-method-in-java-with-examples/) | Single word/token | `String s = sc.next();` |
| [`nextLine()`](https://www.geeksforgeeks.org/java/scanner-nextline-method-in-java-with-examples/) | Complete line | `String s = sc.nextLine();` |

### Example: Reading Different Types

```java
import java.util.Scanner;

class GFG {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        System.out.print("Enter name: ");
        String name = sc.nextLine();

        System.out.print("Enter age: ");
        int age = sc.nextInt();

        System.out.print("Enter marks: ");
        double marks = sc.nextDouble();

        System.out.println("\nStudent Details");
        System.out.println("Name: " + name);
        System.out.println("Age: " + age);
        System.out.println("Marks: " + marks);

        sc.close();
    }
}
```

**Example console session**

```text
Enter name: Alice
Enter age: 20
Enter marks: 89.5

Student Details
Name: Alice
Age: 20
Marks: 89.5
```

## Other Ways to Take Input

Other Java mechanisms for reading input include:

- [BufferedReader](https://www.geeksforgeeks.org/java/java-io-bufferedreader-class-java/)
- `Console`
- `StreamTokenizer`

For beginner programs, `Scanner` is generally easier to understand because it directly provides methods such as `nextInt()`, `nextDouble()`, and `nextLine()`.