# Java `var` Keyword

The `var` keyword was introduced in **Java 10** (released in 2018). It enables **local variable type inference**, letting the compiler automatically detect a variable's type from the initializer expression you assign to it.

This helps reduce repetition—especially for long or complex types—while keeping Java statically typed.

### Example

```java
var x = 5;  // x is an int
System.out.println(x);
```

When using `var`, the compiler infers that `5` is an `int`.

---

## Examples with Different Types

```java
var myNum = 5;          // int
var myDouble = 9.98;    // double
var myChar = 'D';       // char
var myBoolean = true;   // boolean
var myString = "Hello"; // String
```

---

## Important Notes

<div style="background-color:rgb(255, 255, 150); border-left: 4px solid #1e8e3e; padding: 12px 16px; border-radius: 4px; color:rgb(3, 42, 17);">
  <strong>Note:</strong> <code>var</code> must be initialized at declaration, and its inferred type is locked in:
  <ol>
    <li><strong>No uninitialized declarations:</strong> <code>var x;</code> fails to compile; <code>var x = 5;</code> is valid.</li>
    <li><strong>Type stays fixed:</strong> After <code>var x = 5;</code> (<code>int</code>), <code>x = 10;</code> works, but <code>x = 9.99;</code> causes a compile error.</li>
  </ol>
</div>

```java
var x;      // Error: cannot use 'var' on variable without initializer
var x = 5;  // OK

x = 10;     // OK - still an int
x = 9.99;   // Error: incompatible types: possible lossy conversion from double to int
```

---

## When to Use `var`

For simple local variables, explicit types (`int`, `double`, `char`, etc.) are often clearer at a glance. For verbose generic or parameterized types—such as `ArrayList` or `HashMap`—`var` can cut boilerplate and improve readability.

```java
// Without var
ArrayList<String> cars = new ArrayList<String>();

// With var
var cars = new ArrayList<String>();
```