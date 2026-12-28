[![Java for Everyone. Start with nothing. Finish ready for Spring Boot. Free and open source.](docs/images/banner.png)](src/introduction/hello/hello-world.md)

<div align="center">

**A free Java course you can finish at your own pace.**<br>
Clear guides, code you can run, and exercises to test yourself. No experience needed.

### [Start here: write your first Java program →](src/introduction/hello/hello-world.md)

[The path](#the-path) · [Set up](#set-up) · [Curriculum](#the-curriculum) · [Projects](#stage-5) · [Contributing](#contributing)

</div>

## The path

![The path has five stages. One, speak the language. Two, think in objects. Three, use the toolbox. Four, reach the outside world. Five, build real things. Then you're ready for Spring Boot.](docs/images/roadmap.png)

## How each topic works

![Read the guide, run the demo, try the exercises, then check the solutions.](docs/images/how-a-topic-works.png)

Do the exercises before you open the solutions. Getting stuck for a while is where most of the learning happens.

**Track your progress:** fork this repo, then tick off topics in your own copy of [PROGRESS.md](PROGRESS.md).

## Set up

1. Install **Java 21 or later** and [IntelliJ IDEA](https://www.jetbrains.com/idea/download/). The [first lesson](src/introduction/hello/hello-world.md) walks you through it.
2. Get the code:

   ```bash
   git clone https://github.com/Dancan254/java-for-everyone.git
   ```

3. In IntelliJ, choose **File > Open** and pick the folder.
4. Open any `.java` file with a `main` method and click the green arrow.

Only the JDBC topic needs an extra library, the H2 database. It's already listed in `pom.xml`, so IntelliJ can download it for you.

## The curriculum

New to Java? Go in order. Already know the basics? Jump to [objects](#stage-2), [streams](src/streams/streams.md) or the [projects](#stage-5).

<h3 id="stage-1"><img src="docs/images/stage-1.png" alt="1. Speak the language (5 topics)" width="100%"></h3>

| # | Topic | You’ll learn | Practice |
|---|-------|--------------|----------|
| 1 | **[Introduction](src/introduction/GUIDE.MD)** | Variables, data types, operators, user input, strings | [Exercises](src/introduction/exercise.md) · [Solutions](src/introduction/solutions/) |
| 2 | **[Conditionals](src/conditionals/Conditionals.MD)** | `if`/`else`, `switch`, the ternary operator | [Exercises](src/conditionals/exercise.md) · [Solutions](src/conditionals/solutions/) |
| 3 | **[Loops](src/loops/Loops.md)** | `for`, `while`, `do-while`, `break`, `continue` | [Exercises](src/loops/exercise.md) · [Solutions](src/loops/solutions/) |
| 4 | **[Methods](src/methods/methods.md)** | Parameters, return values, overloading, recursion | [Exercises](src/methods/exercise.md) · [Solutions](src/methods/solutions/) |
| 5 | **[Arrays](src/arrays/Arrays.md)** | One and two dimensions, sorting, copying | [Exercises](src/arrays/exercise.md) · [Solutions](src/arrays/solutions/) |

Extra reading: [the `var` keyword](src/introduction/var.md) · [strings in depth](src/introduction/strings/strings-deep-dive.md)

<h3 id="stage-2"><img src="docs/images/stage-2.png" alt="2. Think in objects (9 topics)" width="100%"></h3>

| # | Topic | You’ll learn |
|---|-------|--------------|
| 6 | **[OOP Fundamentals](src/oop/oop.md)** | Classes, objects, constructors, static vs instance |
| 7 | **[Encapsulation](src/oop/encapsulation.md)** | Access modifiers, getters and setters |
| 8 | **[Inheritance](src/oop/inheritance.md)** | `extends`, `super`, overriding |
| 9 | **[Polymorphism](src/oop/polymorphism.md)** | Compile-time and runtime polymorphism |
| 10 | **[Abstraction](src/oop/abstraction.md)** | Abstract classes and when to use them |
| 11 | **[Interfaces](src/oop/interfaces.md)** | Contracts, default methods, functional interfaces |
| 12 | **[Upcasting and Downcasting](src/oop/downcasting.md)** | Casting, `instanceof`, pattern matching |
| 13 | **[Records](src/oop/records.md)** | Immutable data classes, compact constructors |
| 14 | **[Sealed Classes](src/oop/sealed.md)** | Closed hierarchies, pattern matching in `switch` |

Practice for this whole stage: [Exercises](src/oop/exercise.md) · [Solutions](src/oop/solutions/)

Extra reading: [`equals()` and `hashCode()`](src/oop/equals-hashcode.md) · [`toString()`](src/oop/tostring.md) · [immutability](src/oop/immutability.md)

<h3 id="stage-3"><img src="docs/images/stage-3.png" alt="3. Use the toolbox (11 topics)" width="100%"></h3>

| # | Topic | You’ll learn | Practice |
|---|-------|--------------|----------|
| 15 | **[Exception Handling](src/exceptions/exceptions.md)** | `try`/`catch`, checked vs unchecked, custom exceptions | [Exercises](src/exceptions/exercise.md) · [Solutions](src/exceptions/solutions/) |
| 16 | **[Enums](src/enums/enums.md)** | Fields and methods, `EnumSet`, `EnumMap` | [Exercises](src/enums/exercise.md) · [Solutions](src/enums/solutions/) |
| 17 | **[Collections](src/collections/collections.md)** | `List`, `Set`, `Map`, `Queue`, and how to choose | [Exercises](src/collections/exercise.md) · [Solutions](src/collections/solutions/) |
| 18 | **[Comparator and Comparable](src/collections/comparator.md)** | Natural ordering, custom sorting | [Help write some](#contributing) |
| 19 | **[Iterators](src/collections/iterators.md)** | Safe removal, custom iterables | [Help write some](#contributing) |
| 20 | **[Generics](src/generics/generics.md)** | Bounded types, wildcards, type erasure | [Exercises](src/generics/exercise.md) · [Solutions](src/generics/solutions/) |
| 21 | **[Lambdas](src/lambdas/lambdas.md)** | Functional interfaces, method references | [Exercises](src/lambdas/exercise.md) · [Solutions](src/lambdas/solutions/) |
| 22 | **[Streams](src/streams/streams.md)** | Pipelines, collectors, grouping | [Exercises](src/streams/exercise.md) · [Solutions](src/streams/solutions/) |
| 23 | **[Optional](src/optional/optional.md)** | Handling missing values without `null` | [Exercises](src/optional/exercise.md) · [Solutions](src/optional/solutions/) |
| 24 | **[Date and Time](src/datetime/datetime.md)** | `LocalDate`, `Duration`, formatting | [Exercises](src/datetime/exercise.md) · [Solutions](src/datetime/solutions/) |
| 25 | **[Files and I/O](src/io/io.md)** | Reading, writing, try-with-resources | [Exercises](src/io/exercise.md) · [Solutions](src/io/solutions/) |

<h3 id="stage-4"><img src="docs/images/stage-4.png" alt="4. Reach the outside world (2 topics)" width="100%"></h3>

| # | Topic | You’ll learn | Practice |
|---|-------|--------------|----------|
| 26 | **[Networking](src/networking/networking.md)** | TCP, UDP, `HttpClient`, timeouts | [Exercises](src/networking/exercise.md) |
| 27 | **[JDBC](src/jdbc/jdbc.md)** | SQL from Java, transactions, the DAO pattern | [Exercises](src/jdbc/exercise.md) |

Extra reading: [Maven and Gradle](src/tooling/build-tools.md)

<h3 id="stage-5"><img src="docs/images/stage-5.png" alt="5. Build real things (13 projects)" width="100%"></h3>

![Three example programs that grow in size: a quiz game, a library system and a job board, each running in a terminal.](docs/images/projects.png)

| | Build these | When |
|---|-------------|------|
| **[Mini projects](src/projects.md)** | Quiz game, grade manager, bank accounts, shape calculator, animal simulator, library system, contact book | After stage 2 |
| **[Capstones](src/capstone-projects.md)** | Task manager, student enrolment, expense tracker, inventory system, chat server, job board | After stage 4 |

Finish a capstone and you’re ready to start Spring Boot.

## Contributing

Found a mistake, or a sentence that confused you? [Open an issue](https://github.com/Dancan254/java-for-everyone/issues). If it confused you, it will confuse someone else.

These would help most right now:

- Solutions for the [Networking](src/networking/exercise.md) and [JDBC](src/jdbc/exercise.md) exercises
- Beginner exercises for `ArrayList`, `HashMap` and `HashSet`, plus sorting and iterators
- Fixes and clearer explanations in any guide

To send a change, fork the repo, create a branch and open a pull request.

## Who made this

I’m **Ian Dancan**, a backend engineer in Nairobi and co-founder of the Kenya Java User Group. I’ve taught Java since 2023.

[X](https://x.com/your_javaguy) · [LinkedIn](https://www.linkedin.com/in/ian-dancan/) · [Substack](https://substack.com/@yourjavaguy)

<details>
<summary>Prefer to learn by video too?</summary>

- [Java Roadmap](https://youtu.be/na3gWTOBJEE), Amigoscode
- [Java Full Course](https://youtu.be/q6z_UCBM5Ek), Telusko
- [Amigoscode Academy](https://www.skool.com/amigoscode-academy), a learning community
- [Java Masterclass](https://www.udemy.com/course/java-the-complete-java-developer-course/), Tim Buchalka (paid)

</details>

If this helped you, star the repo so the next beginner can find it.

[MIT License](LICENSE)
