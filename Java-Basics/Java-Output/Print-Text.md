# Java Output / Print

## Print Text

You learned from the previous chapter that you can use the `println()` method to output values or print text in Java:

### Example

```java
System.out.println("Hello World!");
```

You can add as many `println()` methods as you want. Note that it will add a new line for each method:

### Example

```java
System.out.println("Hello World!");
System.out.println("I am learning Java.");
System.out.println("It is awesome!");
```

---

## Double Quotes

Text must be wrapped inside double quotation marks (`""`).

If you forget the double quotes, an error occurs:

### Example

```java
System.out.println("This sentence will work!");
System.out.println(This sentence will produce an error);
```

---

## The `print()` Method

There is also a `print()` method, which is similar to `println()`.

The only difference is that it does not insert a new line at the end of the output:

### Example

```java
System.out.print("Hello World! ");
System.out.print("I will print on the same line.");
```