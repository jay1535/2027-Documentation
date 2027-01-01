# Java Constants (`final`)

## Constants (`final` Keyword)

When you do not want a variable's value to change, use the `final` keyword.

A variable declared with `final` becomes a **constant**, which means unchangeable and read-only.

### Example

```java
final int myNum = 15;
myNum = 20;  // Error: cannot assign a value to final variable 'myNum'
```

---

## When to Use `final`?

You should declare variables as `final` when their values should never change — for example, the number of minutes in an hour, or your birth year.

### Example

```java
final int MINUTES_PER_HOUR = 60;
final int BIRTHYEAR = 1980;
```

<div style="background-color:rgb(255, 255, 150); border-left: 4px solid #1e8e3e; padding: 12px 16px; border-radius: 4px; color:rgb(3, 42, 17);">
  <strong>Note:</strong> By convention, <code>final</code> variables in Java are usually written in uppercase (e.g., <code>BIRTHYEAR</code>).
</div>