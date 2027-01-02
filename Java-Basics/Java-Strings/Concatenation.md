# Java String Concatenation

The `+` operator can be used between strings to combine them. This is called concatenation:

### Example

```java
String firstName = "John";
String lastName = "Doe";
System.out.println(firstName + " " + lastName);
```

<div style="background-color: #d4edda; color: #155724; padding: 15px; border-left: 5px solid #28a745; border-radius: 4px; margin: 15px 0;">
  <strong>Note:</strong> We have added an empty text (<code>" "</code>) to create a space between <code>firstName</code> and <code>lastName</code> on print.
</div>

---

## Concatenation in Sentences

You can use string concatenation to build sentences with both text and variables:

### Example

```java
String name = "John";
int age = 25;
System.out.println("My name is " + name + " and I am " + age + " years old.");
```

### Result

```text
My name is John and I am 25 years old.
```

---

## The concat() Method

You can also use the `concat()` method to concatenate strings:

### Example

```java
String firstName = "John ";
String lastName = "Doe";
System.out.println(firstName.concat(lastName));
```

You can also join more than two strings by chaining `concat()` calls:

### Example

```java
String a = "Java ";
String b = "is ";
String c = "fun!";
String result = a.concat(b).concat(c);
System.out.println(result);
```

<div style="background-color: #d4edda; color: #155724; padding: 15px; border-left: 5px solid #28a745; border-radius: 4px; margin: 15px 0;">
  <strong>Note:</strong> While you can use <code>concat()</code> to join multiple strings, most developers prefer the <code>+</code> operator because it is shorter and easier to read.
</div>