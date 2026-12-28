# Your First Java Program

You don't need any experience for this lesson. By the end, you will have Java on your computer and a program you ran yourself.

## 1. Install Java

You need the **JDK** (Java Development Kit), version 21 or later. It turns your code into something your computer can run.

1. Download it from [Adoptium](https://adoptium.net/) or [Oracle](https://www.oracle.com/java/technologies/downloads/), then run the installer.
2. Open a terminal. On Windows, that's Command Prompt or PowerShell. On a Mac, it's Terminal.
3. Type this and press Enter:

   ```bash
   java -version
   ```

You should see a version number that starts with 21 or higher. If you see "command not found" or "not recognized", close the terminal, open a new one and try again.

## 2. Install an editor

Download [IntelliJ IDEA](https://www.jetbrains.com/idea/download/). The free version has everything this course needs.

Choose **File > Open** and pick the `java-for-everyone` folder. If IntelliJ asks for an SDK, choose the JDK you just installed.

## 3. Run your first program

Open [`HelloWorld.java`](HelloWorld.java), in this same folder:

```java
package introduction.hello;

public class HelloWorld {

    public static void main(String[] args) {
        System.out.println("Hello, World!");
    }
}
```

Click the green arrow next to `main`. You should see this at the bottom of the window:

```
Hello, World!
```

That's it. You just ran a Java program.

You can also run it from a terminal, inside the `java-for-everyone` folder:

```bash
java src/introduction/hello/HelloWorld.java
```

## 4. What each line means

| Line | What it does |
|------|--------------|
| `package introduction.hello;` | Says which folder the file lives in |
| `public class HelloWorld` | Starts a class, a container for code. Its name matches the file name |
| `public static void main(String[] args)` | The starting point. Java looks for `main` and runs what's inside it |
| `System.out.println(...)` | Prints a line of text to the screen |
| `{` and `}` | Mark where a block of code starts and ends |
| `;` | Ends an instruction, like a full stop |

You don't need to understand `public`, `static` or `void` yet. For now, copy that line exactly. You'll learn what they mean in [Methods](../../methods/methods.md) and [OOP Fundamentals](../../oop/oop.md).

## 5. What happens when you click Run

1. **You write** code in a `.java` file.
2. **The compiler checks it** and turns it into bytecode. If you made a mistake, it stops and tells you which line.
3. **The JVM** (Java Virtual Machine) runs the bytecode.

The same bytecode runs on Windows, Mac and Linux, because each one has its own JVM.

## 6. Break it on purpose

Errors are normal, and every developer sees them daily. Cause a few now, so they won't scare you later. Undo each change before trying the next.

| Try this | What Java says |
|----------|----------------|
| Delete the `;` | `';' expected` |
| Change `println` to `printn` | `cannot find symbol` |
| Delete the last `"` | `unclosed string literal` |
| Delete the last `}` | `reached end of file while parsing` |

Read the line number in the message first. The mistake is on that line, or just before it.

## 7. Your turn

1. Change the program so it greets you by name.
2. Print three lines: your name, your city, and why you're learning Java.
3. Replace `println` with `print`. What changes?
4. Print this shape:

   ```
   *
   **
   ***
   ```

<details>
<summary>Show the answers</summary>

```java
// 1
System.out.println("Hello, Amina!");

// 2
System.out.println("Amina");
System.out.println("Nairobi");
System.out.println("I want to build my own apps");

// 3: print stays on the same line, and println moves to a new one afterwards

// 4
System.out.println("*");
System.out.println("**");
System.out.println("***");
```

</details>

---

**Next:** [Introduction to Java](../GUIDE.MD), where you'll store your first pieces of data.
