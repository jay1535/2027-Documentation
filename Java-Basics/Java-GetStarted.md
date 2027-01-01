# Java Install & Quickstart

## Java Install

If you want to run Java on your own computer, follow the instructions below.

Some PCs might have Java already installed.

### Check if Java is Installed

To check if you have Java installed on a Windows PC, search in the start bar for **Java** or type the following in Command Prompt (`cmd.exe`):

```text
C:\Users\Your Name>java -version
```

If Java is installed, you will see something like this (depending on version):

```text
java version "22.0.0" 2024-08-21 LTS
Java(TM) SE Runtime Environment 22.9 (build 22.0.0+13-LTS)
Java HotSpot(TM) 64-Bit Server VM 22.9 (build 22.0.0+13-LTS, mixed mode)
```

If you do not have Java installed on your computer, you can download it at [oracle.com](https://www.oracle.com).

> **Note:** In this tutorial, we will write Java code in a text editor. However, it is possible to write Java in an Integrated Development Environment (IDE), such as **IntelliJ IDEA**, **NetBeans**, or **Eclipse**, which are particularly useful when managing larger collections of Java files.

---

## Java Quickstart

In Java, every application begins with a class name, and that class must match the filename.

Let's create our first Java file, called `Main.java`, which can be done in any text editor (like Notepad).

The file should contain a "Hello World" message, which is written with the following code:

### `Main.java`

```java
public class Main {
  public static void main(String[] args) {
    System.out.println("Hello World");
  }
}
```

Don't worry if you don't understand the code above — we will discuss it in detail in later chapters. For now, focus on how to run the code above.

### Compile and Run

1. Save the code in Notepad as `Main.java`.
2. Open Command Prompt (`cmd.exe`), navigate to the directory where you saved your file, and type `javac Main.java`:

```text
C:\Users\Your Name>javac Main.java
```

This will compile your code. If there are no errors in the code, the command prompt will take you to the next line.

3. Now, type `java Main` to run the file:

```text
C:\Users\Your Name>java Main
```

### Output

```text
Hello World
```