# Adding Numbers and Strings

<div style="background-color: #d4edda; color: #155724; padding: 15px; border-left: 5px solid #28a745; border-radius: 4px; margin: 15px 0;">
  <strong>Warning:</strong> Java uses the <code>+</code> operator for both addition and concatenation. Numbers are added. Strings are concatenated.
</div>

If you add two numbers, the result will be a number:

### Example

```java
int x = 10;
int y = 20;
int z = x + y;  // z will be 30 (an integer/number)
```

If you add two strings, the result will be a string concatenation:

### Example

```java
String x = "10";
String y = "20";
String z = x + y;  // z will be 1020 (a String)
```

If you add a number and a string, the result will be a string concatenation:

### Example

```java
String x = "10";
int y = 20;
String z = x + y;  // z will be 1020 (a String)
```