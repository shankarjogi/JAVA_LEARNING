# Identifiers in Java

Last updated: 24 Dec 2026

An identifier in Java is a name assigned to a programming element such as a variable, class, method, package, or interface.

- Java supports Unicode characters in identifiers.
- Meaningful identifiers improve code readability and maintainability.

```java
class Geeks {
    public static void main(String[] args) {
        int x = 9;
        System.out.println(x);
    }
}
```

**Output**

```text
9
```

In this program, `Geeks`, `main`, `String`, `args`, and `x` are identifiers.

## Rules for Naming Java Identifiers

- Identifiers are case-sensitive; for example, `name` and `Name` are different identifiers.
- An identifier cannot begin with a digit.
- Spaces and most punctuation symbols, such as `@`, `#`, and `-`, are not allowed in identifiers.
- Reserved keywords and literals (`true`, `false`, and `null`) cannot be used as identifiers.
- A single underscore (`_`) cannot be used as an identifier in Java 9 and later.
- Java does not specify a fixed maximum length for identifiers.

Java identifiers can use letters and many Unicode characters. The dollar sign (`$`) and underscore (`_`) are also permitted, and digits may be used after the first character.

> **Note:** Java keywords and the literals `true`, `false`, and `null` are reserved. The underscore (`_`) is also a reserved keyword starting with Java 9.

### Examples of Valid Identifiers

- `myVariable`
- `MYVARIABLE`
- `x`
- `x1`
- `_myVariable`
- `$myVariable`
- `sumOfArray`
- `geeks123`

### Examples of Invalid Identifiers

- `My Variable` — contains a space.
- `123geeks` — begins with a digit.
- `a+c` — contains a plus sign.
- `variable-2` — contains a hyphen.
- `sum_&_difference` — contains an ampersand.