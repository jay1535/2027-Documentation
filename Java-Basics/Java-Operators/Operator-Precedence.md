# Java Operator Precedence

When a calculation contains more than one operator, Java follows order of operations rules to decide which part to calculate first.

For example, multiplication happens before addition:

### Example

```java
int result1 = 2 + 3 * 4;     // 2 + 12 = 14
int result2 = (2 + 3) * 4;   // 5 * 4 = 20

System.out.println(result1);
System.out.println(result2);
```

---

## Why Does This Happen?

In `2 + 3 * 4`, the multiplication is done first, so the answer is `14`.
If you want the addition to happen first, you must use parentheses: `(2 + 3) * 4`, which gives `20`.

<div style="background-color: #d4edda; color: #155724; padding: 15px; border-left: 5px solid #28a745; border-radius: 4px; margin: 15px 0;">
  <strong>Tip:</strong> Always use parentheses <code>( )</code> if you want to make sure the calculation is done in the order you expect. It also makes your code easier to read.
</div>

---

## Order of Operations

Here are some common operators, from highest to lowest priority:

- `()` — Parentheses
- `*, /, %` — Multiplication, Division, Modulus
- `+, -` — Addition, Subtraction
- `>, <, >=, <=` — Comparison
- `==, !=` — Equality
- `&&` — Logical AND
- `||` — Logical OR
- `=` — Assignment

---

## Another Example

Subtraction and addition are done from left to right, unless you add parentheses:

### Example

```java
int result1 = 10 - 2 + 5;    // (10 - 2) + 5 = 13
int result2 = 10 - (2 + 5);  // 10 - 7 = 3

System.out.println(result1);
System.out.println(result2);
```

<div style="background-color: #d4edda; color: #155724; padding: 15px; border-left: 5px solid #28a745; border-radius: 4px; margin: 15px 0;">
  <strong>Note:</strong> Parentheses always come first. Use them to control the order of your calculations.
</div>