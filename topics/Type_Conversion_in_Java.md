# Type Conversion in Java with Examples

Last updated: 4 May 2026

Java provides primitive data types with defined value ranges and precision. When assigning or combining values of different types, Java may convert them automatically or require an explicit cast.

- Java has eight primitive data types.
- Widening conversions are generally allowed automatically when converting a value to a compatible type with a broader range, such as `int` to `long`.
- Narrowing conversions, such as `double` to `int`, generally require an explicit cast and may lose information.
- Widening does not always preserve precision; for example, converting a sufficiently large `long` to `float` can round the value.

## Types of Type Conversion

Java primitive conversions are commonly described as widening (automatic) or narrowing (explicit).

### Widening or Automatic Conversion

A widening primitive conversion is allowed automatically when the source and destination types are compatible. Common numeric conversions include `byte` to `short`, `int` to `long`, and `long` to `float`. Not every conversion preserves the exact value: floating-point types have limited precision. Java does not implicitly convert numeric values to `char` or `boolean`, and `boolean` is not compatible with numeric types.

```java
class GFG {
    public static void main(String[] args) {
        int i = 100;

        // Automatic conversion from int to long
        long l = i;

        // Automatic conversion from long to float
        float f = l;

        System.out.println("Int value: " + i);
        System.out.println("Long value: " + l);
        System.out.println("Float value: " + f);
    }
}
```

**Output**

```text
Int value: 100
Long value: 100
Float value: 100.0
```

### Narrowing or Explicit Conversion

A narrowing conversion converts a value to a type that cannot represent every value of the source type. Write a cast with the target type in parentheses. The result can lose a fractional part, overflow the target's range, or lose precision.

`int` and `char` are both numeric types, but Java does not implicitly convert an `int` variable to `char`. An explicit cast is required:

```java
int num = 88;
char ch = (char) num;
System.out.println(ch);
```

**Output**

```text
X
```

If the value is outside the `char` range, the cast keeps only the low 16 bits; it does not report an overflow error.

### Casting a Floating-Point Value

When a finite floating-point value is cast to an integral type, its fractional part is discarded by rounding toward zero. If the integral result is outside the target type's range, the result is narrowed according to Java's conversion rules.

```java
class GFG {
    public static void main(String[] args) {
        double d = 100.04;

        long l = (long) d;
        int i = (int) l;

        System.out.println("Double value: " + d);
        System.out.println("Long value: " + l);
        System.out.println("Int value: " + i);
    }
}
```

**Output**

```text
Double value: 100.04
Long value: 100
Int value: 100
```

### Narrowing to `byte`

Converting an integer to `byte` keeps the low 8 bits, producing a value in the `byte` range from -128 through 127. When the source is floating point, Java first converts it to an integer value by discarding the fractional part, then narrows that result.

```java
class GFG {
    public static void main(String[] args) {
        int i = 257;
        double d = 323.142;

        byte b = (byte) i;
        System.out.println("Conversion of int to byte:");
        System.out.println("i = " + i + ", b = " + b);

        b = (byte) d;
        System.out.println("\nConversion of double to byte:");
        System.out.println("d = " + d + ", b = " + b);
    }
}
```

**Output**

```text
Conversion of int to byte:
i = 257, b = 1

Conversion of double to byte:
d = 323.142, b = 67
```

## Type Promotion in Expressions

Java applies binary numeric promotion when evaluating arithmetic expressions:

1. `byte`, `short`, and `char` operands are promoted to `int` in most arithmetic expressions.
2. If either operand is `double`, the operation uses `double`; otherwise, if either is `float`, it uses `float`; otherwise, if either is `long`, it uses `long`; all other operands use `int`.

```java
class GFG {
    public static void main(String[] args) {
        byte b = 42;
        char c = 'a';
        short s = 1024;
        int i = 50000;
        float f = 5.67f;
        double d = 0.1234;

        double result = (f * b) + (i / c) - (d * s);
        System.out.println("result = " + result);
    }
}
```

**Output**

```text
result = 626.7784146484375
```

In this example, `i / c` uses integer division after numeric promotion, while the other operations promote to floating-point types. The final result is a `double` because `d` is a `double`.

## Explicit Casting in Expressions

An arithmetic expression involving `byte`, `short`, or `char` operands is generally evaluated as an `int`. Assigning the result to a smaller type therefore requires a cast:

```java
class GFG {
    public static void main(String[] args) {
        byte b = 50;

        b = (byte) (b * 2);
        System.out.println(b);
    }
}
```

**Output**

```text
100
```

Compound assignment operators such as `b *= 2` include an implicit cast back to the left-hand type, unlike the equivalent plain assignment `b = b * 2`.

## Primitive Type Widths

| Data type | Defined width or value set |
| --- | --- |
| `boolean` | `true` or `false`; storage representation is not specified as a bit width by the Java language |
| `byte` | 8-bit signed integer |
| `char` | 16-bit unsigned UTF-16 code unit |
| `short` | 16-bit signed integer |
| `int` | 32-bit signed integer |
| `long` | 64-bit signed integer |
| `float` | 32-bit IEEE 754 floating-point value |
| `double` | 64-bit IEEE 754 floating-point value |

These are defined value widths, not guarantees about the total memory used by a variable or object in a particular JVM.

## Implicit and Explicit Conversion Compared

| Aspect | Implicit conversion | Explicit conversion |
| --- | --- | --- |
| Syntax | No cast is written. | A cast such as `(int)` is written. |
| Typical use | Widening conversions between compatible primitive types. | Narrowing conversions, or conversions such as `int` to `char`. |
| Information loss | May lose precision for some conversions, such as `long` to `float`. | May discard fractional values, overflow the target range, or lose precision. |
| Example | `long value = 42;` | `int value = (int) 42.8;` |

Use implicit conversions where Java permits them, and use explicit casts when a narrowing conversion is intended. Check the target type's range and precision whenever a cast may discard information.