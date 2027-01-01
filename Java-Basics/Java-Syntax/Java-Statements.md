# Java Statements

## Statements

A computer program is a list of "instructions" to be "executed" by a computer.

In a programming language, these programming instructions are called **statements**.

The following statement "instructs" the compiler to print the text `"Java is fun!"` to the screen:

### Example

```java
System.out.println("Java is fun!");
```

It is important that you end the statement with a semicolon (`;`).

If you forget the semicolon (`;`), an error will occur and the program will not run:

### Example (Missing Semicolon)

```java
System.out.println("Java is fun!")
```

### Result

```text
error: ';' expected
```

> **Tip:** You can think of a statement like a sentence in English. Just as sentences end with a period (`.`), Java statements end with a semicolon (`;`).

---

## Many Statements

Most Java programs contain many statements.

The statements are executed, one by one, in the same order as they are written:

### Example

```java
System.out.println("Hello World!");
System.out.println("Have a good day!");
System.out.println("Learning Java is fun!");
```

### Example Explained

From the example above, we have three statements:

1. `System.out.println("Hello World!");`
2. `System.out.println("Have a good day!");`
3. `System.out.println("Learning Java is fun!");`

- The first statement is executed first (prints `"Hello World!"` to the screen).
- Then the second statement is executed (prints `"Have a good day!"` to the screen).
- Finally, the third statement is executed (prints `"Learning Java is fun!"` to the screen).