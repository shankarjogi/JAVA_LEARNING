# JDK vs JRE vs JVM

The Java Development Kit (JDK), Java Runtime Environment (JRE), and Java Virtual Machine (JVM) are related parts of the Java platform, each serving a different purpose in developing and running applications.

## JDK (Java Development Kit)

The [JDK](https://www.geeksforgeeks.org/java/jdk-in-java/) is the set of tools developers use to develop, compile, test, and debug Java applications. It includes a Java runtime as well as development tools such as:

- `javac` compiles Java source files (`.java`) into bytecode (`.class`).
- `java` launches Java applications.
- `jdb` provides debugging capabilities.
- `jar` packages classes and resources into JAR files.
- `javadoc` generates documentation from source code.

For example, a developer uses `javac` to compile a program and `java` to run it.

## JRE (Java Runtime Environment)

The [JRE](https://www.geeksforgeeks.org/java/jre-in-java/) traditionally means the components needed to run Java applications. It consists of a JVM and supporting runtime libraries, such as APIs for strings, collections, and input/output; it does not provide development tools such as the Java compiler.

An application user needs a compatible runtime to run a compiled program, but does not need the compiler. Since Java 11, Oracle has not provided a separate JRE download. Applications can use a JDK runtime or a custom runtime image created with `jlink`.

## JVM (Java Virtual Machine)

The [JVM](https://www.geeksforgeeks.org/java/how-jvm-works-jvm-architecture/) loads and executes Java bytecode on the underlying operating system and hardware. Its main responsibilities include:

- Loading classes and checking bytecode validity.
- Executing bytecode, using interpretation and Just-In-Time (JIT) compilation.
- Managing runtime memory and reclaiming unreachable objects through garbage collection.

The JVM implementation is platform-specific, while the same compiled bytecode can run on different platforms that provide compatible JVMs.

## JDK vs JRE vs JVM at a Glance

| Aspect | JDK | JRE | JVM |
| --- | --- | --- | --- |
| Main purpose | Develop, compile, and run Java applications | Provide the libraries and runtime needed to run applications | Load and execute Java bytecode |
| Typical users | Java developers | Application users (conceptually) | Used internally by the Java runtime |
| Development tools | Includes tools such as `javac` and `jdb` | Does not include development tools | Does not include development tools |
| Platform dependency | Platform-specific distribution | Platform-specific runtime | Platform-specific implementation |
| Availability | Distributed as a development kit | Separate Oracle JRE downloads discontinued starting with Java 11 | Included in compatible Java runtimes |