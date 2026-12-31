# Classes and Objects in OOP

**Last Updated:** 24 Dec, 2026

In Data Structures, programs often work with complex data and operations that need to be organized efficiently. Object-Oriented Programming concepts like classes and objects help structure data and related operations in a clear and manageable way.

- Combines data (variables) and operations (functions) within a single structure.
- Helps manage complex implementations by keeping related functionality together.
- Improves reusability and organization when implementing data structures.

**Example:** `Dog` is a class, and `Tommy` is an object of that class.

![Class and Object Diagram](../images/class-and-object/ClassAndObject.png)

---

## Class

A **class** is a blueprint or template used to create objects. It defines the structure that specifies the data members (attributes) and functions (methods) an object will contain. A class typically contains two main components:

- **Attributes (Data Members):** Attributes are the properties or characteristics of an object. They store information related to the object.
- **Methods (Functions):** Methods define the actions or behaviors that an object can perform.

### Features of a Class

- Describes the data and operations related to a particular entity.
- Serves as a reusable template from which multiple objects can be created.
- Helps organize code by grouping related variables and functions.
- Supports modular programming, making programs easier to understand and maintain.

<details>
<summary><b>Java Code</b></summary>

```java
public class Car {

    // Attribute
    String color;
    String model;

    // Method
    public void startEngine() {
        System.out.println("Engine started");
    }
}
```

</details>

---

## Object

An **object** is an instance of a class. It represents a real-world entity created using the class blueprint.

- Stores actual values for class attributes.
- Allows you to call methods defined in the class.
- Multiple objects can exist from the same class, each holding different data.

<details>
<summary><b>Java Code</b></summary>

```java
// Define a class
class Car {
    // Attribute
    String color;
    String model;

    // Method: starts the engine
    void startEngine() {
        System.out.println(model + " engine started");
    }

    // Method: stops the engine
    void stopEngine() {
        System.out.println(model + " engine stopped");
    }
}

public class Main {

    public static void main(String[] args) {

        // Create first car object
        Car myCar = new Car();
        myCar.color = "Red";
        myCar.model = "Toyota";

        // Use attributes and methods
        System.out.println("My car color: " + myCar.color);
        myCar.startEngine();
        myCar.stopEngine();
    }
}
```

</details>

### Output

```text
My car color: Red
Toyota engine started
Toyota engine stopped
```

---

## Classes and Objects in Data Structures

In Data Structures, classes and objects help organize data and the operations performed on that data. A class acts as a blueprint that defines the structure and behavior, while an object is an instance of that class used to perform operations.

- Allow you to reuse code (write once, use many times).
- Make it easier to represent real-world structures like:
  - **Stack** (`push`, `pop`)
  - **Queue** (`enqueue`, `dequeue`)
  - **Linked List** (nodes with `data` + `next` pointer)

### Example: Stack Using Class and Object

In a Stack data structure, elements are inserted and removed following the **LIFO (Last In, First Out)** principle. A class can be used to define the structure of the stack and the operations performed on it.

Here, the class represents the stack design, while the objects allow us to perform stack operations such as `push` and `pop`.

<details>
<summary><b>Java Code</b></summary>

```java
// Class representing a Stack
class Stack {
    int[] arr = new int[5];
    int top = -1;

    // Method to push element
    void push(int x) {
        if (top == 4) {
            System.out.println("Stack Overflow");
            return;
        }
        arr[++top] = x;
    }

    // Method to pop element
    void pop() {
        if (top == -1) {
            System.out.println("Stack Underflow");
            return;
        }
        top--;
    }

    // Method to display stack
    void display() {
        for (int i = top; i >= 0; i--) {
            System.out.print(arr[i] + " ");
        }
        System.out.println();
    }
}

public class Main {

    // driver code
    public static void main(String[] args) {

        // Creating stack object
        Stack s = new Stack();

        // Performing operations
        s.push(10);
        s.push(20);
        s.push(30);

        System.out.print("Stack elements: ");
        s.display();

        s.pop();

        System.out.print("After pop: ");
        s.display();
    }
}
```

</details>

### Output

```text
Stack elements: 30 20 10
After pop: 20 10
```