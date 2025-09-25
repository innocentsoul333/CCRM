# Campus Course & Records Manager (CCRM)

A Java control panal for handling students, courses, enrollments, and grades in an institute.

## Features inside application

- Student Management Section(add, update, deactivate, search)
- Course Management Section(add, update, deactivate, search by various criteria)
- Processing enrollments and validating credit loads.
- Grade Recording and GPA Calculation
- Data Import and Export from CSV files or to CSV files
- Backup and Restore functionality
- Various reports and statistics

## Technical Requirements Demonstrated

- Object-Oriented Programming Fundamentals: understanding and practical application of the four pillars: Encapsulation, Inheritance, Abstraction, and Polymorphism.
- Robust Exception Handling: Expertise in implementing try-catch-finally blocks, explaning and utilizing custom exception classes, managing checked and unchecked exceptions for good code.
- Modern File System Operations: Competency in file input/output using the NIO.2 API, including path manipulation and asynchronous file operations.
- Declarative Data Processing: Proficient use of the Java Stream API for efficient, fluent, and functional processing of collections and data, including terminal and intermediate operations.
- Advanced Date and Time Management: Practical experience with the java.time  API, ensuring accurate and reliable manipulation of dates, times, durations, and time zones.
- Architectural Design Elements: Mastery of using Interfaces to define contracts and Abstract Classes for creating partially implemented base functionality.
- Class Structure and Design Patterns: Skillful use of Nested Classes , particularly for implementing object creation patterns like the Builder Pattern.
- Enhanced Enumerations: Use of Enums with custom constructors, fields, and methods to create state-driven constant groups.
- Functional Programming Constructs: Fluent application of Lambda Expressions and built-in to write concise, highly understandable code.
- Software Design Patterns: Hands-on experience implementing fundamental design patterns, specifically the Singleton Pattern and the Builder Pattern.
- Algorithmic Techniques: Application of Recursion for solving problems by breaking them down smaller

## Evolution of Java over the time

- 1995: Java 1.0 released
- 1997: Java 1.1 introduced inner classes and JDBC
- 2004: Java 5 introduced generics, annotations, autoboxing
- 2014: Java 8 introduced lambdas, streams, and new date/time API
- 2021: Java 17 LTS released with sealed classes and pattern matching

## Java Platforms Comparison

| Platform | Purpose | Target Environment |
|----------|---------|-------------------|
| Java SE | Standard Edition | Desktop and server applications |
| Java EE | Enterprise Edition | Large-scale distributed systems |
| Java ME | Micro Edition | Embedded and mobile devices |

## Java Architecture

- **JDK** (Java Development Kit): JDK is the complete set of tools and resources you need to create, compile, and run Java programs. If you want to write and test Java code, you need the JDK installed on your machine.
- **JRE** (Java Runtime Environment):The JRE is the essential package you need if you just want to run a Java program, not write or compile one.
- **JVM** (Java Virtual Machine):  The JVM is the core engine that actually runs your compiled Java code. It's not a physical machine; it's a program that simulates a computer
## Installation and Setup

### Windows Installation

1. Download JDK from Oracle's website

2. Run the installer and follow the prompts give 

3. Set JAVA_HOME environment variable to JDK installation path

4. Add %JAVA_HOME%\bin to PATH environment variable

### Eclipse IDE Setup

1. Download Eclipse IDE for Java Developers

2. Extract and run eclipse.exe

3. Create a new Java project

4. Configure build path to use the installed JDK

5. Create packages and classes as per the project structure

## How to Run code

1. Clone the repository

2. Open the project in Eclipse or any Java IDE

3. Ensure Java 8 or later is configured

4. Run the `Main.java` class

## Sample Commands to test

The application provides a menu-driven interface. Follow the prompts to:

1. Add students and courses

2. Enroll students in courses

3. Record grades

4. Generate transcripts

5. Import/export data

6. Create backups

## Enabling Assertions

To enable assertions during runtime, use the `-ea` flag:
