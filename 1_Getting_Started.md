# Getting Started

**Student Name:** Rakshit Sah
**Course:** BSc (Hons) Computing  
**Level:** 4 Semester 2  
**Exercise:** 1

---

# Overview

This exercise introduces fundamental Java programming concepts including project setup, basic syntax, compilation, error handling, and simple output formatting. Each project demonstrates essential Java development practices and IDE usage.

---

## 1) HelloWorld Project

### Objective

Create a new project called "HelloWorld" and write a simple Java program that displays "Hello World" to the console.

### Concept

- **Project Structure**: Standard Java project layout
- **Main Method**: Entry point for Java applications
- **Print Statement**: Using System.out.println()
- **Basic Syntax**: Class declaration and method structure

### Code

```java
/**
 * HelloWorld Class
 * A simple Java program that displays "Hello World" to the console
 *
 * This is the traditional first program for learning any programming language
 */
public class HelloWorld {
    /**
     * Main method - the entry point of the program
     * @param args Command line arguments (not used in this program)
     */
    public static void main(String[] args) {
        // Print "Hello World" to the console
        System.out.println("Hello World");
    }
}
```

### Sample Output

```
Hello World
```

---

## 2) Test Project - Error Introduction and Fixing

### Objective

Create a Test project, compile and run the given code, then introduce and fix various errors to understand compiler messages.

### Original Code

```java
public class Test
{
   //----------------------------------------------------
   //  Prints a statement.
   //----------------------------------------------------
   public static void main (String[] args)
   {
      System.out.println ("An Emergency Broadcast");
   }
}
```

### Sample Output

```
An Emergency Broadcast
```

### Error Analysis and Fixes

#### a. Change Test to test
**Error:** `class test` - Class names should start with uppercase letter  
**Compiler Message:** Usually no error, but violates Java naming conventions  
**Fix:** Change back to `Test`

#### b. Change Emergency to emergency
**Error:** `System.out.println ("An emergency Broadcast");`  
**Compiler Message:** No error - string literals are case-sensitive but this is valid  
**Fix:** No fix needed, but change back to original for consistency

#### c. Remove the first quotation mark
**Error:** `System.out.println (An Emergency Broadcast");`  
**Compiler Message:** Syntax error - unclosed string literal  
**Fix:** Add back the opening quotation mark: `System.out.println ("An Emergency Broadcast");`

#### d. Change main to man
**Error:** `public static void man (String[] args)`  
**Compiler Message:** Runtime error - main method not found  
**Fix:** Change back to `main`

#### e. Change println to bogus
**Error:** `System.out.bogus ("An Emergency Broadcast");`  
**Compiler Message:** Cannot find symbol - method bogus() doesn't exist  
**Fix:** Change back to `println`

#### f. Remove the semicolon
**Error:** `System.out.println ("An Emergency Broadcast")`  
**Compiler Message:** Syntax error - missing semicolon  
**Fix:** Add semicolon: `System.out.println ("An Emergency Broadcast");`

#### g. Remove the last brace
**Error:** Missing closing brace `}` for class or method  
**Compiler Message:** Syntax error - reached end of file while parsing  
**Fix:** Add back the closing brace `}` for the class

### README.md Update

After completing the exercise, update README.md:

```
1 Hello World -- completed on time
```

### Git Commit

```bash
git add .
git commit -m "Exercise 1 done - HelloWorld and Test projects completed"
```

---

## 3) PersonalDetails Project

### Objective

Create a project called "PersonalDetails" that outputs personal information to the screen.

### Concept

- **Multiple Print Statements**: Using multiple System.out.println() calls
- **String Concatenation**: Combining strings with + operator
- **Personal Information**: Name, address, age, phone, etc.
- **Formatted Output**: Clear, readable display

### Code

```java
/**
 * PersonalDetails Class
 * Displays personal information including name, address, age, and contact details
 */
public class PersonalDetails {
    public static void main(String[] args) {
        // Display header
        System.out.println("=== PERSONAL DETAILS ===");
        System.out.println();

        // Personal information
        System.out.println("Name: Ram Raman Yadav");
        System.out.println("Address: Kathmandu, Nepal");
        System.out.println("Age: 22");
        System.out.println("Phone Number: +977-123-456-7890");
        System.out.println("Email: ram.yadav@student.thebritishcollege.edu.np");
        System.out.println("Course: BSc (Hons) Computing");
        System.out.println("Level: 4");
        System.out.println("Semester: 2");

        System.out.println();
        System.out.println("=== END OF DETAILS ===");
    }
}
```

### Sample Output

```
=== PERSONAL DETAILS ===

Name: Rakshit sah
Address: Kathmandu, Nepal
Age: 23
Phone Number: 9817752278
Email: rakshit24@student.thebritishcollege.edu.np
Course: BSc (Hons) Computing
Level: 4
Semester: 2

=== END OF DETAILS ===
```

---

## 4) Diamond Pattern

### Objective

Write an application that prints a diamond shape using asterisks (*) without any unneeded characters.

### Concept

- **Pattern Printing**: Using nested loops for rows and columns
- **Symmetrical Shape**: Diamond has top and bottom halves
- **Spacing Control**: Using spaces to center the asterisks
- **Loop Logic**: Different logic for top and bottom halves

### Diamond Analysis

```
       *     <- Row 1: 7 spaces, 1 asterisk
      ***    <- Row 2: 6 spaces, 3 asterisks
     *****   <- Row 3: 5 spaces, 5 asterisks
    *******  <- Row 4: 4 spaces, 7 asterisks
     *****   <- Row 5: 5 spaces, 5 asterisks
      ***    <- Row 6: 6 spaces, 3 asterisks
       *     <- Row 7: 7 spaces, 1 asterisk
```

### Code

```java
/**
 * Diamond Class
 * Prints a diamond shape using asterisks
 *
 * Pattern Analysis:
 * - Top half: increasing asterisks, decreasing spaces
 * - Bottom half: decreasing asterisks, increasing spaces
 * - Total rows: 7
 * - Maximum width: 7 characters
 */
public class Diamond {
    public static void main(String[] args) {
        System.out.println("=== DIAMOND PATTERN ===");
        System.out.println();

        int totalRows = 7;
        int maxWidth = 7;

        // Top half of diamond (including middle row)
        for (int row = 1; row <= 4; row++) {
            // Print leading spaces
            for (int space = 1; space <= maxWidth - row; space++) {
                System.out.print(" ");
            }

            // Print asterisks (odd numbers: 1, 3, 5, 7)
            for (int asterisk = 1; asterisk <= 2 * row - 1; asterisk++) {
                System.out.print("*");
            }

            System.out.println();
        }

        // Bottom half of diamond
        for (int row = 3; row >= 1; row--) {
            // Print leading spaces
            for (int space = 1; space <= maxWidth - row; space++) {
                System.out.print(" ");
            }

            // Print asterisks
            for (int asterisk = 1; asterisk <= 2 * row - 1; asterisk++) {
                System.out.print("*");
            }

            System.out.println();
        }

        System.out.println();
        System.out.println("=== PATTERN COMPLETE ===");
    }
}
```

### Alternative Solution (Simpler)

```java
/**
 * DiamondSimple Class
 * A simpler approach to printing the diamond pattern
 */
public class DiamondSimple {
    public static void main(String[] args) {
        // Print diamond line by line
        System.out.println("       *");
        System.out.println("      ***");
        System.out.println("     *****");
        System.out.println("    *******");
        System.out.println("     *****");
        System.out.println("      ***");
        System.out.println("       *");
    }
}
```

### Sample Output

```
=== DIAMOND PATTERN ===

       *
      ***
     *****
    *******
     *****
      ***
       *

=== PATTERN COMPLETE ===
```

---

## Questions and Answers

### a. What is the latest version of the Java SDK that is available?

**Answer:** As of April 2026, the latest version of Java SE (Standard Edition) is Java 23, which was released in September 2024. Java follows a 6-month release cycle, so new versions are released regularly. However, for enterprise and educational use, LTS (Long-Term Support) versions like Java 21 (LTS) and Java 17 (LTS) are more commonly used due to their stability and extended support periods.

### b. What is the difference between Java SE and Java ME?

**Answer:**
- **Java SE (Standard Edition)**: The core Java platform for desktop, server, and general-purpose applications. It includes the full Java language, JVM, and standard libraries for developing comprehensive applications.
- **Java ME (Micro Edition)**: A lightweight version of Java designed for embedded systems, mobile devices, and resource-constrained environments. It has a smaller footprint and is optimized for devices with limited memory and processing power. Java ME is largely obsolete now, replaced by Android development and other mobile platforms.

### c. Which operating system is Java available for?

**Answer:** Java is available for multiple operating systems including:
- Windows (all versions)
- macOS (Intel and Apple Silicon)
- Linux (various distributions)
- Solaris
- AIX
- HP-UX

Java's "Write Once, Run Anywhere" philosophy means the same Java code can run on any platform with a compatible JVM.

### d. Give some other IDEs for Java apart from Eclipse and IntelliJ?

**Answer:** Other popular Java IDEs include:
- **NetBeans**: Free, open-source IDE from Oracle, good for Java development
- **Visual Studio Code (VS Code)**: Lightweight, extensible editor with Java extensions
- **BlueJ**: Educational IDE designed for learning Java, used in many universities
- **JDeveloper**: Oracle's enterprise IDE for Java and database development
- **Android Studio**: Specialized IDE for Android development (based on IntelliJ)
- **Eclipse IDE for Java Developers**: The standard Eclipse distribution for Java

### e. What is the main() function for in a Java program?

**Answer:** The `main()` method is the entry point of a Java application. When you run a Java program, the JVM looks for a `public static void main(String[] args)` method to start execution. It serves as the starting point where the program begins running. The `args` parameter allows command-line arguments to be passed to the program when it's executed from the command line.

---

## Summary Table

| Exercise | Project Name | Key Concepts |
|----------|-------------|--------------|
| **1) Hello World** | HelloWorld | Basic syntax, main method, print statements |
| **2) Test Program** | Test | Error handling, compilation, debugging |
| **3) Personal Details** | PersonalDetails | Multiple outputs, string concatenation |
| **4) Diamond Pattern** | Diamond | Loops, pattern printing, spacing control |

---

**End of File**
