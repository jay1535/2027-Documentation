# Java Assignment Operators

Assignment operators are used to assign values to variables.

In the example below, we use the assignment operator (`=`) to assign the value `10` to a variable called `x`:

### Example

```java
int x = 10;
```

The addition assignment operator (`+=`) adds a value to a variable:

### Example

```java
int x = 10;
x += 5;
```

## All Assignment Operators

| Operator | Example | Same As |
| :--- | :--- | :--- |
| `=` | `x = 5` | `x = 5` |
| `+=` | `x += 3` | `x = x + 3` |
| `-=` | `x -= 3` | `x = x - 3` |
| `*=` | `x *= 3` | `x = x * 3` |
| `/=` | `x /= 3` | `x = x / 3` |
| `%=` | `x %= 3` | `x = x % 3` |
| `&=` | `x &= 3` | `x = x & 3` |
| `\|=` | `x \|= 3` | `x = x \| 3` |
| `^=` | `x ^= 3` | `x = x ^ 3` |
| `>>=` | `x >>= 3` | `x = x >> 3` |
| `<<=` | `x <<= 3` | `x = x << 3` |

<div style="background-color: #d4edda; color: #155724; padding: 15px; border-left: 5px solid #28a745; border-radius: 4px; margin: 15px 0;">
  <strong>Note:</strong> Most assignment operators are just shorter ways of writing code. For example, <code>x += 5</code> is the same as <code>x = x + 5</code>, but shorter and often easier to read.
</div>

---

## Real-Life Example: Tracking Savings

Assignment operators can also be used in real-life scenarios. For example, you can use the `+=` operator to keep track of savings when you add money to an account:

### Example

```java
int savings = 100; 
savings += 50; // add 50 to savings
System.out.println("Total savings: " + savings);
```