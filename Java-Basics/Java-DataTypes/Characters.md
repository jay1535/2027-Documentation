# Java Characters

## Characters (`char`)

The `char` data type is used to store a single character. The character must be surrounded by single quotes, like `'A'` or `'c'`.

### Example

```java
char myGrade = 'B';
System.out.println(myGrade);
```

Alternatively, if you are familiar with ASCII values, you can use those to display certain characters:

### Example (ASCII Values)

```java
char myVar1 = 65, myVar2 = 66, myVar3 = 67;
System.out.println(myVar1);
System.out.println(myVar2);
System.out.println(myVar3);
```

<div style="background-color:rgb(255, 255, 150); border-left: 4px solid #1e8e3e; padding: 12px 16px; border-radius: 4px; color:rgb(3, 42, 17);">
  <strong>Note:</strong> ASCII <code>65</code>, <code>66</code>, and <code>67</code> correspond to <code>A</code>, <code>B</code>, and <code>C</code>.
</div>

---

## Strings (`String`)

The `String` data type is used to store a sequence of characters (text). String values must be surrounded by double quotes.

### Example

```java
String greeting = "Hello World";
System.out.println(greeting);
```
## More About `String`

The `String` type is so widely used and integrated in Java that some call it **"the special ninth type"**.

<div style="background-color:rgb(255, 255, 150); border-left: 4px solid #1e8e3e; padding: 12px 16px; border-radius: 4px; color:rgb(3, 42, 17);">
  <strong>Note:</strong> A <code>String</code> in Java is actually a <strong>non-primitive</strong> data type because it refers to an object. It comes with built-in methods for string operations. Don't worry if "object" isn't clear yet—strings and objects are covered in detail later.
</div>