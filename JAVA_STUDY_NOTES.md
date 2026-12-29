# Introduction to Java

Last updated: 26 Dec 2026

Java is a high-level, class-based, object-oriented programming language developed by Sun Microsystems in 1995 and now maintained by Oracle. It is used to build web, desktop, mobile, and enterprise applications.

- Java source code is compiled into bytecode, which runs on a compatible Java Virtual Machine (JVM). This supports the **Write Once, Run Anywhere (WORA)** principle.
- Java is general-purpose and statically typed: the compiler checks types as part of compilation.
- Java provides extensive standard libraries, automatic memory management through garbage collection, and support for multithreaded programs.
- Its syntax and structure are similar to those of C-based languages such as C++ and C#.

## Features of Java

- **Object-oriented programming:** Supports encapsulation, inheritance, polymorphism, and abstraction.
- **Platform independence:** Compiled bytecode can run on platforms with a compatible JVM.
- **Reliability:** Strong type checking, exception handling, and runtime checks help detect and manage errors.
- **Concurrency:** Supports multithreaded programming.
- **Memory management:** Garbage collection reclaims memory used by objects that are no longer reachable.
- **Performance:** The JVM can use just-in-time (JIT) compilation to optimize frequently executed code.
- **Standard library and ecosystem:** Provides libraries for collections, file handling, networking, and database connectivity, as well as frameworks such as Spring, Spring Boot, Hibernate, and Jakarta EE.

## Traditional Hello World Program

The traditional approach declares a class and the `public static void main(String[] args)` entry-point method. It works across widely used Java versions.

```java
public class HelloWorld {
    public static void main(String[] args) {
        System.out.println("Hello World!");
    }
}
```

**Output**

```text
Hello World!
```

## Simplified Hello World Program (Java 25+)

Java 25 supports compact source files and instance main methods, so a simple program can omit the explicit class declaration and traditional `main` method signature:

```java
void main() {
    System.out.println("Hello, World!");
}
```

**Output**

```text
Hello, World!
```

In Java 24, simple source files and instance main methods were preview features. They were finalized in Java 25 as **Compact Source Files and Instance Main Methods**.

For more details, see [How to Run a Java Program](https://www.geeksforgeeks.org/java/compilation-execution-java-program/).

## Structure of a Java Program

A traditional Java source file can contain a package declaration, imports, a class declaration, and methods. The `main` method is the entry point in this example:

```java
package com.example;

import java.util.List;

public class HelloWorld {
    public static void main(String[] args) {
        List<String> greetings = List.of("Hello", "Java");
        System.out.println(String.join(", ", greetings) + "!");
    }
}
```

## Uses of Java

- **Mobile applications:** Develop and maintain Android applications.
- **Desktop applications:** Build graphical applications using [JavaFX](https://www.geeksforgeeks.org/java/javafx-tutorial/) and Swing.
- **Web applications:** Develop web applications and REST APIs using frameworks such as Spring Boot.
- **Enterprise applications:** Build banking, e-commerce, and business management systems.
- **Game development:** Create games using frameworks such as LibGDX and jMonkeyEngine.
- **Big data applications:** Support distributed data processing using technologies such as [Apache Hadoop](https://www.geeksforgeeks.org/big-data/hadoop-an-introduction/).
- **Cloud applications:** Build cloud-based services and microservices.
- **IoT and embedded systems:** Develop software for supported embedded and connected devices.
- **Database applications:** Connect to relational databases and perform operations using [JDBC](https://www.geeksforgeeks.org/java/jdbc-tutorial/).

## JDK vs JRE vs JVM

See the separate [JDK vs JRE vs JVM notes](topics/JDK_Vs_JRE_Vs_JVM.md).

## Input and Output in Java

See the separate [Input and Output in Java notes](topics/Input_and_Output_in_Java.md).

## Identifiers in Java

See the separate [Identifiers in Java notes](topics/Identifiers_in_Java.md).

## Keywords in Java

See the separate [Keywords in Java notes](topics/Keywords_in_Java.md).

## Variables in Java

See the separate [Variables in Java notes](topics/Variables_in_Java.md).

## Data Types in Java

See the separate [Data Types in Java notes](topics/Data_Types_in_Java.md).

## Wrapper Classes in Java

See the separate [Wrapper Classes in Java notes](topics/Wrapper_Classes_in_Java.md).

## Operators in Java

See the separate [Operators in Java notes](topics/Operators_in_Java.md).

## Type Conversion in Java

See the separate [Type Conversion in Java notes](topics/Type_Conversion_in_Java.md).

## Decision Making in Java

See the separate [Decision Making in Java notes](topics/Decision_Making_in_Java.md).

## Loops in Java

See the separate [Loops in Java notes](topics/Loops_in_Java.md).

## Jump Statements in Java

See the separate [Jump Statements in Java notes](topics/Jump_Statements_in_Java.md).