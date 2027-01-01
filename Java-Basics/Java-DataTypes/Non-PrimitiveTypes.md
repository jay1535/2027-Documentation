# Java Non-Primitive Data Types

## Overview

Non-primitive data types are called **reference types** because they refer to objects rather than storing the raw value directly.

Examples of non-primitive types include `String`, Arrays, Classes, Interfaces, and more (covered in detail in later chapters).

---

## Primitive vs. Non-Primitive Data Types

| Feature | Primitive Data Types | Non-Primitive (Reference) Data Types |
| :--- | :--- | :--- |
| **Origin** | Predefined and built into Java | Created by the programmer (except `String`) |
| **Methods** | Cannot call methods directly | Can call methods to perform operations |
| **Naming Convention** | Start with a lowercase letter (e.g., `int`, `char`) | Typically start with an uppercase letter (e.g., `String`) |
| **Nullability** | Always hold a value | Can be `null` |

<div style="background-color:rgb(255, 255, 150); border-left: 4px solid #1e8e3e; padding: 12px 16px; border-radius: 4px; color:rgb(3, 42, 17);">
  <strong>Note:</strong> Because non-primitive variables hold references, assigning one reference variable to another points both to the same underlying object.
</div>