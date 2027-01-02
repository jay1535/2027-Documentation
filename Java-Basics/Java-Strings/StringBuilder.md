# Java StringBuilder

In the String Concatenation chapter, you learned to join strings with the `+` operator. But a `String` cannot be changed after it is created. When you add text to a string, Java does not change the old string—it creates a new string every time.

A `StringBuilder` is a string that can be changed. You can add, insert, replace, delete, and reverse text, and Java keeps changing the same text. Think of it like a document that you keep editing, instead of writing a new copy for every change.

### Example

```java
StringBuilder sb = new StringBuilder("Hello");
sb.append(" World");
System.out.println(sb);
```

### Example Explained

- `new StringBuilder("Hello")` creates a `StringBuilder` with the text `"Hello"`.
- `sb.append(" World")` adds `" World"` to the end of the text.
- `System.out.println(sb)` prints the text: `Hello World`

<div style="background-color: #d4edda; color: #155724; padding: 15px; border-left: 5px solid #28a745; border-radius: 4px; margin: 15px 0;">
  <strong>Note:</strong> The <code>new</code> keyword creates the <code>StringBuilder</code>. You will learn more about <code>new</code> in the Classes and Objects chapter.
</div>

---

## Add Text with append()

The `append()` method adds text to the end. You can call it as many times as you like, and it also works with numbers. Empty parentheses, `new StringBuilder()`, create an empty `StringBuilder`:

### Example

```java
StringBuilder sb = new StringBuilder();
sb.append("Liam");
sb.append(" has ");
sb.append(3);
sb.append(" apples");
System.out.println(sb);
```

<div style="background-color: #d4edda; color: #155724; padding: 15px; border-left: 5px solid #28a745; border-radius: 4px; margin: 15px 0;">
  <strong>Tip:</strong> You can also write several <code>append()</code> calls on one line: <code>sb.append("Liam").append(" has ").append(3);</code>
</div>

---

## Insert, Replace and Delete

A `StringBuilder` can also change text in the middle. These methods use positions, just like `charAt()`. Remember that Java counts positions from `0`:

- `insert(position, text)` inserts text at a position
- `replace(start, end, text)` replaces the characters from `start` to `end`
- `delete(start, end)` removes the characters from `start` to `end`

### Example

```java
StringBuilder sb = new StringBuilder("I like cats");
sb.insert(7, "black ");      // I like black cats
sb.replace(13, 17, "dogs");  // I like black dogs
sb.delete(7, 13);            // I like dogs
System.out.println(sb);
```

<div style="background-color: #d4edda; color: #155724; padding: 15px; border-left: 5px solid #28a745; border-radius: 4px; margin: 15px 0;">
  <strong>Note:</strong> The <code>end</code> position is not included. <code>delete(7, 13)</code> removes the characters at positions <code>7</code> to <code>12</code>, which is the text <code>"black "</code>.
</div>

---

## Reverse Text

The `reverse()` method reverses the order of the characters:

### Example

```java
StringBuilder sb = new StringBuilder("Hello");
sb.reverse();
System.out.println(sb);  // olleH
```

This is the quickest way to reverse a string in Java.

---

## Convert to a String

Use `toString()` to turn a `StringBuilder` into a normal `String`. You need this when you want to use `String` methods, like `toUpperCase()`, or store the text in a `String` variable:

### Example

```java
StringBuilder sb = new StringBuilder("hello");
sb.append(" world");
String text = sb.toString();
System.out.println(text.toUpperCase());  // HELLO WORLD
```

---

## String vs. StringBuilder

Use a `String` for text that does not change, like a name or a message.

Use a `StringBuilder` when you change the text many times, for example when you add text inside a loop (you will learn about loops in a later chapter). It is faster, because Java does not have to create a new string for every change.