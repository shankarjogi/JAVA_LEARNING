# Keywords in Java

Last updated: 23 Dec 2026

Java keywords are predefined words with special meanings in the language. They define program structure, data types, control flow, access permissions, and other language features.

- Java keywords are case-sensitive and are written in lowercase.
- Some words, such as `const` and `goto`, are reserved but unused in Java.

**Example:** Using keywords to declare a constant and control program execution.

```java
class Geeks {
    public static void main(String[] args) {
        // Using final and int keywords
        final int x = 10;

        // Using if and else keywords
        if (x > 10) {
            System.out.println("Greater than 10");
        } else {
            System.out.println("Less than or equal to 10");
        }
    }
}
```

**Output**

```text
Less than or equal to 10
```

**Explanation:**

- `class`, `public`, `static`, and `void` define the class and `main` method.
- `final` and `int` declare an integer variable that cannot be reassigned.
- `if` and `else` control program execution based on the condition.

## Types of Java Keywords

Java SE 26 defines 51 reserved keywords and 17 contextual keywords.

### Reserved Keywords

Reserved keywords have fixed meanings in Java and cannot be used as identifiers.

> Examples include `int`, `class`, `if`, `return`, and `private`.

### Contextual Keywords

Contextual keywords have special meanings only in particular language constructs. Outside those contexts, some may be used as identifiers, subject to Java's naming restrictions.

> Examples include `var`, `record`, `sealed`, and `yield`.

**Note:** The values `true`, `false`, and `null` are literals, not keywords.

## Java Reserved Keywords List (Java SE 26)

The following tables group reserved keywords by their primary purpose.

### Data Type Keywords

These keywords specify primitive data types or indicate that a method returns no value.

| Keyword | Usage |
| --- | --- |
| `boolean` | Represents a Boolean value, `true` or `false`. |
| `byte` | Declares an 8-bit signed integer. |
| `short` | Declares a 16-bit signed integer. |
| `int` | Declares a 32-bit signed integer. |
| `long` | Declares a 64-bit signed integer. |
| `float` | Declares a 32-bit floating-point value. |
| `double` | Declares a 64-bit floating-point value. |
| `char` | Declares a 16-bit UTF-16 code unit. |
| `void` | Indicates that a method does not return a value. |

### Control Flow Keywords

These keywords control decisions, loops, and execution flow.

| Keyword | Usage |
| --- | --- |
| `if` | Executes code when a condition is true. |
| `else` | Provides an alternative branch to an `if` statement. |
| `switch` | Selects execution based on a value or pattern. |
| `case` | Defines a branch in a `switch` construct. |
| `default` | Defines a fallback branch in a `switch` construct. |
| `for` | Executes a loop, often with initialization and iteration. |
| `while` | Repeats a block while a condition is true. |
| `do` | Executes a loop body before checking its condition. |
| `break` | Terminates an enclosing loop or `switch` statement. |
| `continue` | Skips to the next iteration of a loop. |
| `return` | Exits a method or returns a value. |

### Exception Handling and Assertion Keywords

These keywords help handle exceptional conditions and verify assumptions.

| Keyword | Usage |
| --- | --- |
| `try` | Defines a block for exception handling or resource management. |
| `catch` | Handles an exception from an associated `try` statement. |
| `finally` | Defines cleanup code that normally executes after a `try` statement. |
| `throw` | Explicitly throws an exception. |
| `throws` | Declares exception types a method or constructor may throw. |
| `assert` | Checks an assumption when assertions are enabled. |

### Object-Oriented Keywords

These keywords support classes, objects, inheritance, and object-oriented behavior.

| Keyword | Usage |
| --- | --- |
| `class` | Declares a class. |
| `interface` | Declares an interface. |
| `extends` | Specifies class inheritance or interface extension. |
| `implements` | Specifies interfaces implemented by a class. |
| `new` | Creates objects or arrays. |
| `this` | Refers to the current object or invokes another constructor in the same class. |
| `super` | Refers to superclass members or invokes a superclass constructor. |
| `abstract` | Declares an abstract class or method. |
| `final` | Restricts reassignment, overriding, or inheritance, depending on its use. |
| `static` | Declares a member or construct associated with a class rather than an instance, where applicable. |
| `enum` | Declares an enumeration type. |
| `instanceof` | Tests whether a reference matches a specified type or pattern. |

### Access Control Keywords

These keywords specify the accessibility of classes and their members.

| Keyword | Usage |
| --- | --- |
| `public` | Allows access wherever the declaration is accessible under Java's access rules. |
| `protected` | Allows access within the package and qualifying subclass contexts. |
| `private` | Restricts access to the enclosing top-level class or interface and its nested declarations. |

### Package and Import Keywords

These keywords organize Java code and make types or members available through imports.

| Keyword | Usage |
| --- | --- |
| `package` | Declares the package containing a compilation unit. |
| `import` | Imports types or static members for use in a compilation unit. |

### Multithreading and Synchronization Keywords

These keywords support synchronization and visibility between threads.

| Keyword | Usage |
| --- | --- |
| `synchronized` | Uses an object's monitor to provide mutual exclusion. |
| `volatile` | Provides specified visibility and ordering guarantees for field accesses. |

### Other Modifier Keywords

These keywords provide additional declarations and behaviors.

| Keyword | Usage |
| --- | --- |
| `transient` | Marks an instance field to be excluded from default Java object serialization. |
| `native` | Declares a method implemented outside Java through a native interface. |
| `strictfp` | An obsolete modifier retained for compatibility; it has no effect on modern Java floating-point evaluation. |

### Reserved but Unused Keywords

The following keywords are reserved even though they are not used for ordinary Java program constructs.

| Keyword | Usage |
| --- | --- |
| `const` | Reserved but not used in Java. |
| `goto` | Reserved but not used in Java. |

### Unnamed Variables and Patterns

| Keyword | Usage |
| --- | --- |
| `_` | Used for unnamed variables and patterns in supported contexts; it cannot be used as an identifier. |

## Java Contextual Keywords List

The following table lists contextual keywords and their usage.

| Keyword | Usage |
| --- | --- |
| `var` | Enables local variable type inference. |
| `record` | Declares a record class. |
| `sealed` | Restricts which types can directly extend or implement a class or interface. |
| `non-sealed` | Allows further extension of an eligible subclass or subinterface of a sealed type. |
| `permits` | Specifies the permitted direct subclasses or subinterfaces of a sealed type. |
| `yield` | Produces a value from a switch expression branch. |
| `when` | Introduces a guard condition in a pattern-based switch case. |
| `module` | Declares a Java module. |
| `open` | Declares an open module. |
| `requires` | Declares a module dependency. |
| `transitive` | Makes a module dependency readable to modules that depend on the current module. |
| `exports` | Makes a package available to other modules. |
| `opens` | Makes a package available for reflective access at runtime. |
| `uses` | Declares a service dependency. |
| `provides` | Declares a service implementation provided by a module. |
| `with` | Specifies service provider implementations. |
| `to` | Specifies target modules in qualified exports or opens directives. |

## What Happens if We Use a Keyword as a Variable Name?

A reserved keyword cannot be used as a variable name because it already has a defined meaning in the Java language.

**Example:** Attempting to use `this` as a variable name.

```java
class Geeks {
    public static void main(String[] args) {
        String this = "Hello World";
        System.out.println(this);
    }
}
```

**Result:** Compilation error.

**Explanation:**

- `this` is a reserved keyword used to refer to the current object in applicable contexts.
- The compiler does not allow it to be declared as a variable name.
- The exact compiler error message may differ between Java versions.

## Related Articles

- [Literals](https://www.geeksforgeeks.org/java/literals-in-java/)
- [Identifiers](https://www.geeksforgeeks.org/java/java-identifiers/)