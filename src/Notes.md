# Java

Java is a widely used, object-oriented, and platform-independent programming language and computing platform. Developed
by Sun Microsystems (now Oracle) in the 1990s, it was designed with the principle of "Write Once, Run Anywhere" (WORA).

## Here's how Java achieves this and its key characteristics:

### Platform Independence:

Java code is compiled into an intermediate format called bytecode. This bytecode is then executed by the Java Virtual
Machine (JVM), which is available for various operating systems and hardware platforms. This allows the same Java code
to run on diverse devices without modification.

### Object-Oriented:

Java follows the object-oriented programming (OOP) paradigm. This means it organizes code around objects, which are
instances of classes. Key OOP concepts in Java include:

- Encapsulation: Bundling data and methods that operate on the data within a single unit (class).
- Inheritance: Allowing a new class to inherit properties and behaviors from an existing class.
- Polymorphism: Enabling objects to take on multiple forms, allowing a single interface to represent different
  underlying implementations.
- Abstraction: Hiding complex implementation details and showing only essential features.

### Automatic Memory Management:

Java includes automatic garbage collection, which automatically manages memory allocation and deallocation, reducing the
risk of memory leaks and simplifying development.

### Robustness and Security:

Java incorporates features like exception handling and a security manager to enhance application robustness and
security.

### Multithreading:

Java supports multithreading, allowing multiple parts of a program to execute concurrently, improving performance for
certain applications.

### Extensive Libraries:

Java provides a vast set of standard libraries (Java API) that offer pre-built functionalities for various tasks,
including networking, database connectivity, and graphical user interface development.

### Java is used in a wide range of applications, including:

- Web Applications: Server-side development, frameworks like Spring and Jakarta EE.
- Mobile Applications: Primarily Android app development.
- Enterprise Software: Large-scale business applications.
- Big Data: Data processing engines and frameworks like Apache Hadoop.
- Cloud Computing: Building and deploying cloud-based applications.
- Gaming: Development of various games, especially for mobile platforms.

## Anatomy of a Java Program

the smallest building block of a java program is a function:

a function is a block of code that performs a specific task.

```java
ReturnType Name(args) {
    ...
}
```

in java, a function must have a return type in the beginning, for those that return a value, and those functions that
doesn't return a value, it's `void`, then a descriptive name, and finally, the parameters for the function.

Now every Java program must have at least one function, which is the `main` function. So the `main` function is the
entry point of the program and every time we run a Java program, the `main` function is called.

In Java, a function can't exist on its own; it must belong to a class. And that class is also called `Main`

A class is basically a container for functions and variables.

In Java all these `methods` and `classes` should have an access modifier. An access modifier is a special keyword that determines if other classes and methods can access the class or method. e.g. `public`, `private`, `protected`

so we get:

```java
public class Main{
    public void main(){
        ...
    }
}
```



- Main Class: The entry point of a Java program.
- Package: A collection of classes and interfaces.
- Class: A collection of methods and fields.
- Method: A block of code that performs a specific task.
- Field: A variable that is declared inside a class.