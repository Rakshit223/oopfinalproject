# Data and Expressions

**Student Name:** Rakshit sah 
**Course:** BSc (Hons) Computing  
**Level:** 4 Semester 2  
**Exercise:** 2

---

# Overview

These exercises demonstrate fundamental Java concepts including data types, expressions, arithmetic operations, string concatenation, and formatted output. Each project emphasizes proper use of variables, operators, and input/output operations.

---

## 1) Table of Student Grades

### Objective

Write a Java program that prints a formatted table with at least 5 students showing their lab points, bonus points, and total scores.

### Concept

- **String Concatenation**: Use + operator for building strings
- **Escape Characters**: Use backslash for special characters
- **Tab Alignment**: Use \t for column alignment
- **Arithmetic Operations**: Add lab and bonus points for totals

### Requirements

1. Print decorative border using slash and backslash characters
2. Use tabs for column alignment
3. Include at least 5 students with made-up names and points
4. Calculate and display totals for each student
5. Use + operator for both addition and string concatenation

### Code

```java
/**
 * StudentGrades Class
 * Displays a formatted table of student grades with lab points, bonus points, and totals
 */
public class StudentGrades {
    public static void main(String[] args) {
        // Print decorative border
        System.out.println("///////////////////\\\\\\\\\\\\\\\\\\\\\\");
        System.out.println("==          Student Points          ==");
        System.out.println("\\\\\\\\\\\\\\\\\\\\\\///////////////////");
        System.out.println();

        // Print table header
        System.out.println("Name            Lab     Bonus   Total");
        System.out.println("----            ---     -----   -----");

        // Student 1: Joe
        String name1 = "Joe";
        int lab1 = 43;
        int bonus1 = 7;
        int total1 = lab1 + bonus1;
        System.out.println(name1 + "\t\t" + lab1 + "\t" + bonus1 + "\t" + total1);

        // Student 2: William
        String name2 = "William";
        int lab2 = 50;
        int bonus2 = 8;
        int total2 = lab2 + bonus2;
        System.out.println(name2 + "\t\t" + lab2 + "\t" + bonus2 + "\t" + total2);

        // Student 3: Mary Sue
        String name3 = "Mary Sue";
        int lab3 = 39;
        int bonus3 = 10;
        int total3 = lab3 + bonus3;
        System.out.println(name3 + "\t\t" + lab3 + "\t" + bonus3 + "\t" + total3);

        // Student 4: Additional student
        String name4 = "Alex";
        int lab4 = 47;
        int bonus4 = 6;
        int total4 = lab4 + bonus4;
        System.out.println(name4 + "\t\t" + lab4 + "\t" + bonus4 + "\t" + total4);

        // Student 5: Additional student
        String name5 = "Sarah";
        int lab5 = 41;
        int bonus5 = 9;
        int total5 = lab5 + bonus5;
        System.out.println(name5 + "\t\t" + lab5 + "\t" + bonus5 + "\t" + total5);

        System.out.println();
        System.out.println("Table complete!");
    }
}
```

### Sample Output

```
///////////////////\\\\\\\\\\\\\\\\\\\
==          Student Points          ==
\\\\\\\\\\\\\\\\\\\///////////////////


Name            Lab     Bonus   Total
----            ---     -----   -----
Joe             43      7       50
William         50      8       58
Mary Sue        39      10      49
Alex            47      6       53
Sarah           41      9       50

Table complete!
```

---

## 2) Computing Averages

### Objective

Complete the Average.java program by filling in the blanks to read three integers from the user and compute their average.

### Concept

- **Variable Declaration**: Declare appropriate data types
- **Scanner Input**: Use nextInt() for integer input
- **Type Casting**: Convert integers to double for accurate division
- **Arithmetic Operations**: Calculate average using division
- **Formatted Output**: Display result with println()

### Requirements

1. Fill in blanks to read three integer values from user
2. Compute the average of the three values
3. Print the average with appropriate message
4. Handle floating-point division correctly

### Code - Solution

```java
import java.util.Scanner;

/**
 * Average Class
 * Reads three integers from user and computes their average
 */
public class Average {
    public static void main(String[] args) {
        int val1, val2, val3;
        double average;
        Scanner scan = new Scanner(System.in);

        // get three values from user
        System.out.println("Please enter three integers and " +
                          "I will compute their average");

        System.out.print("Enter the first value: ");
        val1 = scan.nextInt();

        System.out.print("Enter the second value: ");
        val2 = scan.nextInt();

        System.out.print("Enter the third value: ");
        val3 = scan.nextInt();

        // compute the average
        average = (val1 + val2 + val3) / 3.0;

        // print the average
        System.out.println("The average is " + average);

        scan.close();
    }
}
```

### Sample Output

```
Please enter three integers and I will compute their average
Enter the first value: 5
Enter the second value: 2
Enter the third value: 7
The average is 4.666666666666667
```

### Additional Test Cases

```
Enter the first value: 10
Enter the second value: 20
Enter the third value: 30
The average is 20.0
```

---

## 3) Miles to Kilometers

### Objective

Write an application that converts miles to kilometers using the conversion factor 1 mile = 1.60935 km.

### Concept

- **Floating-Point Input**: Read miles as double
- **Conversion Factor**: Use constant for miles-to-km conversion
- **Arithmetic Operations**: Multiply miles by conversion factor
- **Formatted Output**: Display both original and converted values

### Requirements

1. Read miles from user as floating-point value
2. Use conversion factor: 1 mile = 1.60935 km
3. Calculate kilometers
4. Display results with appropriate formatting

### Code

```java
import java.util.Scanner;

/**
 * MilesToKilometers Class
 * Converts miles to kilometers using standard conversion factor
 *
 * Conversion: 1 mile = 1.60935 kilometers
 */
public class MilesToKilometers {
    public static void main(String[] args) {
        // Conversion factor
        final double MILES_TO_KM = 1.60935;

        Scanner input = new Scanner(System.in);

        System.out.println("=== MILES TO KILOMETERS CONVERTER ===");
        System.out.print("Enter distance in miles: ");
        double miles = input.nextDouble();

        // Convert miles to kilometers
        double kilometers = miles * MILES_TO_KM;

        System.out.println();
        System.out.println("Distance Conversion:");
        System.out.println(miles + " miles = " + String.format("%.2f", kilometers) + " kilometers");

        input.close();
    }
}
```

### Sample Output

```
=== MILES TO KILOMETERS CONVERTER ===
Enter distance in miles: 10

Distance Conversion:
10.0 miles = 16.09 kilometers
```

### Additional Examples

```
Enter distance in miles: 25.5

Distance Conversion:
25.5 miles = 41.04 kilometers
```

---

## 4) Square Calculations

### Objective

Write an application that prompts for and reads an integer representing the length of a square's side, then calculates and prints the square's perimeter and area.

### Concept

- **Integer Input**: Read side length as int
- **Perimeter Formula**: perimeter = 4 × side
- **Area Formula**: area = side × side
- **Multiple Calculations**: Compute both perimeter and area

### Requirements

1. Read integer side length from user
2. Calculate perimeter (4 × side)
3. Calculate area (side × side)
4. Display both results clearly

### Code

```java
import java.util.Scanner;

/**
 * SquareCalculations Class
 * Calculates perimeter and area of a square given its side length
 *
 * Formulas:
 * - Perimeter = 4 × side
 * - Area = side × side
 */
public class SquareCalculations {
    public static void main(String[] args) {
        Scanner input = new Scanner(System.in);

        System.out.println("=== SQUARE CALCULATOR ===");
        System.out.print("Enter the length of the square's side: ");
        int side = input.nextInt();

        // Calculate perimeter and area
        int perimeter = 4 * side;
        int area = side * side;

        System.out.println();
        System.out.println("Square Calculations:");
        System.out.println("Side length: " + side);
        System.out.println("Perimeter: " + perimeter);
        System.out.println("Area: " + area);

        input.close();
    }
}
```

### Sample Output

```
=== SQUARE CALCULATOR ===
Enter the length of the square's side: 5

Square Calculations:
Side length: 5
Perimeter: 20
Area: 25
```

### Additional Examples

```
Enter the length of the square's side: 12

Square Calculations:
Side length: 12
Perimeter: 48
Area: 144
```

---

## 5) Fraction

### Objective

Write an application that prompts for and reads the numerator and denominator of a fraction as integers, then prints the decimal equivalent.

### Concept

- **Integer Input**: Read numerator and denominator as ints
- **Division Operation**: Divide numerator by denominator
- **Type Casting**: Ensure floating-point division
- **Decimal Output**: Display result as decimal

### Requirements

1. Read numerator as integer
2. Read denominator as integer
3. Calculate decimal equivalent (numerator ÷ denominator)
4. Handle division by zero (basic validation)
5. Display result as decimal

### Code

```java
import java.util.Scanner;

/**
 * Fraction Class
 * Converts a fraction (numerator/denominator) to its decimal equivalent
 */
public class Fraction {
    public static void main(String[] args) {
        Scanner input = new Scanner(System.in);

        System.out.println("=== FRACTION TO DECIMAL CONVERTER ===");
        System.out.print("Enter the numerator: ");
        int numerator = input.nextInt();

        System.out.print("Enter the denominator: ");
        int denominator = input.nextInt();

        // Validate denominator
        if (denominator == 0) {
            System.out.println("Error: Division by zero is not allowed!");
            input.close();
            return;
        }

        // Calculate decimal equivalent
        double decimal = (double) numerator / denominator;

        System.out.println();
        System.out.println("Fraction: " + numerator + "/" + denominator);
        System.out.println("Decimal equivalent: " + decimal);

        input.close();
    }
}
```

### Sample Output

```
=== FRACTION TO DECIMAL CONVERTER ===
Enter the numerator: 3
Enter the denominator: 4

Fraction: 3/4
Decimal equivalent: 0.75
```

### Additional Examples

```
Enter the numerator: 7
Enter the denominator: 2

Fraction: 7/2
Decimal equivalent: 3.5
```

```
Enter the numerator: 1
Enter the denominator: 3

Fraction: 1/3
Decimal equivalent: 0.3333333333333333
```

---

## Summary Table

| Exercise | Class Name | Key Concepts |
|----------|-----------|--------------|
| **1) Student Grades** | StudentGrades | String concatenation, escape characters, tab alignment |
| **2) Computing Averages** | Average | Scanner input, arithmetic operations, type casting |
| **3) Miles to Kilometers** | MilesToKilometers | Floating-point arithmetic, constants, formatted output |
| **4) Square Calculations** | SquareCalculations | Integer arithmetic, geometric formulas |
| **5) Fraction** | Fraction | Division operations, input validation, decimal conversion |

---

**End of File**
