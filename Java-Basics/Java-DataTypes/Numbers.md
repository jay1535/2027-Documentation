# Java Numbers

Primitive number types are divided into two groups:

- **Integer types** store whole numbers, positive or negative (such as `123` or `-456`), without decimals. Valid types are `byte`, `short`, `int`, and `long`. Which type you should use depends on the numeric value.
- **Floating-point types** represent numbers with a fractional part, containing one or more decimals. There are two types: `float` and `double`.

Even though there are many numeric types in Java, the most used for numbers are `int` (for whole numbers) and `double` (for floating-point numbers).

## Quick Memory Cheat Sheet

| Type | Approx. Size / Range | Easy Way to Remember |
| :--- | :--- | :--- |
| `byte` | 1 byte (`-128` to `127`) | **B**ite-sized: about `2^7` = 128 (±128) |
| `short` | 2 bytes (`-32,768` to `32,767`) | **S**mall town: ~32 thousand (`2^15`) |
| `int` | 4 bytes (`-2.14B` to `2.14B`) | **I**nternet/default: ~2 billion (`2^31`) |
| `long` | 8 bytes (`-9.22e18` to `9.22e18`) | **L**arge/galaxy: ~9 quintillion (`2^63`), needs `L` |
| `float` | 4 bytes (~6–7 decimals) | **F**lashy/fast: ~6–7 digits after `.`, needs `f` |
| `double` | 8 bytes (~15–16 decimals) | **D**ouble precision: ~15–16 digits after `.`, optional `d` |

---

## Integer Types

### `byte`

The `byte` data type can store whole numbers from `-128` to `127`. This can be used instead of `int` or other integer types to save memory when you are certain that the value will be within `-128` and `127`.

```java
byte myNum = 100;
System.out.println(myNum);
```

### `short`

The `short` data type can store whole numbers from `-32768` to `32767`.

```java
short myNum = 5000;
System.out.println(myNum);
```

### `int`

The `int` data type can store whole numbers from `-2147483648` to `2147483647`. In general, and in this tutorial, `int` is the preferred data type when creating variables with a numeric value.

```java
int myNum = 100000;
System.out.println(myNum);
```

### `long`

The `long` data type can store whole numbers from `-9223372036854775808` to `9223372036854775807`. This is used when `int` is not large enough to store the value.

<div style="background-color:rgb(255, 255, 150); border-left: 4px solid #1e8e3e; padding: 12px 16px; border-radius: 4px; color:rgb(3, 42, 17);">
  <strong>Note:</strong> End <code>long</code> literals with <code>L</code> (e.g., <code>15000000000L</code>). Uppercase <code>L</code> avoids confusion with the digit <code>1</code>.
</div>

```java
long myNum = 15000000000L;
System.out.println(myNum);
```

---

## Floating-Point Types

You should use a floating-point type whenever you need a number with a decimal, such as `9.99` or `3.14515`.

The `float` and `double` data types can store fractional numbers. End literals with `f` for `float` and `d` for `double`.

### `float` Example

```java
float myNum = 5.75f;
System.out.println(myNum);
```

### `double` Example

```java
double myNum = 19.99d;
System.out.println(myNum);
```

### Use `float` or `double`?

The precision of a floating-point value indicates how many digits the value can have after the decimal point. `float` has a precision of about **6–7 decimal digits**, while `double` has a precision of about **15–16 digits**. Therefore, it is safer to use `double` for most calculations.

---

## Scientific Numbers

A floating-point number can also be a scientific number with `e` (or `E`) to indicate the power of 10:

```java
float f1 = 35e3f;
double d1 = 12E4d;
System.out.println(f1);
System.out.println(d1);
```