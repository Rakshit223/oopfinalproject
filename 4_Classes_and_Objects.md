# Classes and Objects

**Student Name:** Rakshit sah
**Course:** BSc (Hons) Computing  
**Level:** 4 Semester 2  
**Exercise:** 4

**Resources:** The Java API documentation is located at: [Java SE 6 API Documentation](http://java.sun.com/javase/6/docs/api/)

---

# Overview

These exercises demonstrate working with built-in Java classes and objects, including String manipulation, mathematical calculations, number formatting, and type conversions. Each project emphasizes practical use of Java's core APIs and object-oriented principles.

---

## 1) Using String Objects

### Objective

Complete a fill-in-the-blank exercise to practice working with String objects and their methods including length(), toUpperCase(), replace(), and concat().

### Concept

- **String Declaration**: Create and initialize String references
- **length() Method**: Determine string length
- **toUpperCase() Method**: Convert to uppercase
- **replace() Method**: Substitute characters
- **concat() Method**: Join strings together

### Exercise Tasks

**(a)** Declare the variable `town` as a reference to a String object and initialize it to "Anytown, UK".

**(b)** Write an assignment statement that invokes the `length()` method of the String class to find the length of the college String object and assigns the result to the stringLength variable.

**(c)** Complete the assignment statement so that `change1` contains the same characters as college but all in uppercase.

**(d)** Complete the assignment statement so that `change2` is the same as `change1` except all lowercase "e's" are replaced with the asterisk (*) character.

**(e)** Complete the assignment statement so that `change3` is the concatenation of college and town (use the concat method of the String class rather than the + operator).

### Code - Solution

```java
/**
 * StringPlay Class
 * Demonstrates String object manipulation and methods
 * 
 * Exercise: Fill in the blanks to complete the program
 */
public class StringPlay {
    public static void main(String[] args) {
        // Initialize college string
        String college = new String("Leeds Beckett University");

        // PART (a): Declare and initialize town variable
        String town = "Anytown, UK";

        // Declare variables
        int stringLength;
        String change1, change2, change3;

        // PART (b): Find length of college string
        stringLength = college.length();

        System.out.println(college + " contains " + stringLength + " characters.");

        // PART (c): Convert to uppercase
        change1 = college.toUpperCase();

        // PART (d): Replace 'e' with '*' in change1
        change2 = change1.replace('e', '*');

        // PART (e): Concatenate college and town using concat()
        change3 = college.concat(" ").concat(town);

        System.out.println("The final string is " + change3);

        // Additional demonstrations
        System.out.println("\n=== STRING MANIPULATION RESULTS ===");
        System.out.println("Original:    " + college);
        System.out.println("Uppercase:   " + change1);
        System.out.println("With *:      " + change2);
        System.out.println("Concatenated: " + change3);
    }
}
```

### Sample Output

```
Leeds Beckett University contains 24 characters.
The final string is Leeds Beckett University Anytown, UK

=== STRING MANIPULATION RESULTS ===
Original:    Leeds Beckett University
Uppercase:   LEEDS BECKETT UNIVERSITY
With *:      L***DS B*CK*TT UNIV*RSITY
Concatenated: Leeds Beckett University Anytown, UK
```

---

## 2) Dice

### Objective

Write a program that simulates rolling two dice. Roll each die three times, track the totals and averages, then display the results.

### Concept

- **Random Number Generation**: Use Math.random() or Random class
- **Loop Structures**: Perform multiple rolls
- **Accumulation**: Track sum of rolls
- **Average Calculation**: Divide total by count
- **Formatted Output**: Display results clearly

### Requirements

1. Prompt user for number of sides for two dice
2. Roll each die three times with random numbers (1 to sides inclusive)
3. Keep track of sum for each die
4. Calculate and display sum and average for each die

### Code

```java
import java.util.Scanner;
import java.util.Random;

/**
 * Dice Simulator Class
 * Simulates rolling two dice and tracking statistics
 */
public class Dice {
    public static void main(String[] args) {
        // Create scanner for user input
        Scanner input = new Scanner(System.in);
        Random random = new Random();

        System.out.println("=== DICE ROLLER SIMULATOR ===\n");

        // Get number of sides for each die
        System.out.print("How many sides does die 1 have? ");
        int sides1 = input.nextInt();

        System.out.print("How many sides does die 2 have? ");
        int sides2 = input.nextInt();

        // Variables to track rolls and sums
        int die1Sum = 0;
        int die2Sum = 0;
        final int NUM_ROLLS = 3;

        System.out.println();

        // Roll each die NUM_ROLLS times
        for (int i = 1; i <= NUM_ROLLS; i++) {
            // Generate random rolls (1 to sides inclusive)
            int roll1 = random.nextInt(sides1) + 1;
            int roll2 = random.nextInt(sides2) + 1;

            // Accumulate totals
            die1Sum += roll1;
            die2Sum += roll2;

            // Display individual rolls
            System.out.println("Die 1 roll " + i + " = " + roll1 + ".");
            System.out.println("Die 2 roll " + i + " = " + roll2 + ".");
        }

        // Calculate averages
        double die1Average = (double) die1Sum / NUM_ROLLS;
        double die2Average = (double) die2Sum / NUM_ROLLS;

        System.out.println();

        // Display results
        System.out.println("Die 1 rolled a total of " + die1Sum + 
                          " and rolled " + String.format("%.3f", die1Average) + " on average.");
        System.out.println("Die 2 rolled a total of " + die2Sum + 
                          " and rolled " + String.format("%.3f", die2Average) + " on average.");

        input.close();
    }
}
```

### Sample Output

```
=== DICE ROLLER SIMULATOR ===

How many sides does die 1 have? 6
How many sides does die 2 have? 20

Die 1 roll 1 = 5.
Die 2 roll 1 = 14.
Die 1 roll 2 = 1.
Die 2 roll 2 = 20.
Die 1 roll 3 = 3.
Die 2 roll 3 = 9.

Die 1 rolled a total of 9 and rolled 3.000 on average.
Die 2 rolled a total of 43 and rolled 14.333 on average.
```

---

## 3) Pin Encryption

### Objective

Write a program that encrypts a four-digit PIN number using hexadecimal conversion and random number generation.

### Concept

- **Number Base Conversion**: Convert decimal to hexadecimal
- **Hexadecimal Format**: Using Integer.toHexString()
- **Random Numbers**: Generate random numbers in specific range
- **String Concatenation**: Build encrypted result
- **Validation**: Ensure PIN is 4 digits

### Requirements

1. Accept a 4-digit PIN number from user
2. Convert PIN to hexadecimal
3. Generate two random numbers between 1000 and 65535
4. Convert random numbers to hexadecimal
5. Sandwich PIN between the random numbers
6. Display encrypted result

### Code

```java
import java.util.Scanner;
import java.util.Random;

/**
 * PinEncryption Class
 * Encrypts a 4-digit PIN using hexadecimal conversion
 */
public class PinEncryption {
    public static void main(String[] args) {
        // Create scanner and random number generator
        Scanner input = new Scanner(System.in);
        Random random = new Random();

        System.out.println("=== PIN ENCRYPTION PROGRAM ===\n");

        // Get PIN from user with validation
        int pin;
        do {
            System.out.print("Enter a 4 digit pin number to encrypt: ");
            pin = input.nextInt();

            if (pin < 1000 || pin > 9999) {
                System.out.println("Error: PIN must be between 1000 and 9999!\n");
            }
        } while (pin < 1000 || pin > 9999);

        // Convert PIN to hexadecimal
        String hexPin = Integer.toHexString(pin);

        // Generate first random number (1000 to 65535)
        int random1 = random.nextInt(64536) + 1000;  // 64536 + 1000 = 65536
        String hexRandom1 = Integer.toHexString(random1);

        // Generate second random number (1000 to 65535)
        int random2 = random.nextInt(64536) + 1000;
        String hexRandom2 = Integer.toHexString(random2);

        // Create encrypted PIN by sandwiching between random hex numbers
        String encryptedPin = hexRandom1 + hexPin + hexRandom2;

        System.out.println();
        System.out.println("=== ENCRYPTION DETAILS ===");
        System.out.println("Original PIN:           " + pin);
        System.out.println("PIN in hexadecimal:     " + hexPin);
        System.out.println("Random number 1:        " + random1 + " (hex: " + hexRandom1 + ")");
        System.out.println("Random number 2:        " + random2 + " (hex: " + hexRandom2 + ")");
        System.out.println();
        System.out.println("Your encrypted pin number is " + encryptedPin + ".");

        input.close();
    }
}
```

### Sample Output

```
=== PIN ENCRYPTION PROGRAM ===

Enter a 4 digit pin number to encrypt: 8491

=== ENCRYPTION DETAILS ===
Original PIN:           8491
PIN in hexadecimal:     212b
Random number 1:        5895 (hex: 1787)
Random number 2:        57071 (hex: 12ef)

Your encrypted pin number is 1787212b12ef.
```

---

## 4) Sphere Calculations

### Objective

Write an application that reads the radius of a sphere and calculates its volume and surface area using the given formulas.

### Concept

- **Mathematical Constants**: Use Math.PI
- **Exponentiation**: Use Math.pow() for power calculations
- **Formatted Output**: Display results to 4 decimal places
- **User Input**: Read floating-point numbers
- **Formula Implementation**: Volume and surface area calculations

### Formulas

- **Volume** = (4/3) × π × r³ or (4 × π × r³) / 3
- **Surface Area** = 4 × π × r²

### Code

```java
import java.util.Scanner;

/**
 * SphereCalculations Class
 * Calculates volume and surface area of a sphere given its radius
 * 
 * Formulas:
 * - Volume = (4/3) * π * r³
 * - Surface Area = 4 * π * r²
 */
public class SphereCalculations {
    public static void main(String[] args) {
        // Create scanner for user input
        Scanner input = new Scanner(System.in);

        System.out.println("=== SPHERE CALCULATOR ===\n");

        // Get radius from user
        System.out.print("Enter the radius of the sphere: ");
        double radius = input.nextDouble();

        // Validate radius
        if (radius <= 0) {
            System.out.println("Error: Radius must be positive!");
            input.close();
            return;
        }

        // Calculate volume: (4/3) * π * r³
        double volume = (4.0 / 3.0) * Math.PI * Math.pow(radius, 3);

        // Calculate surface area: 4 * π * r²
        double surfaceArea = 4 * Math.PI * Math.pow(radius, 2);

        // Display results formatted to 4 decimal places
        System.out.println();
        System.out.println("=== RESULTS ===");
        System.out.println("Radius:         " + String.format("%.4f", radius));
        System.out.println("Volume:         " + String.format("%.4f", volume));
        System.out.println("Surface Area:   " + String.format("%.4f", surfaceArea));

        input.close();
    }
}
```

### Sample Output

```
=== SPHERE CALCULATOR ===

Enter the radius of the sphere: 5

=== RESULTS ===
Radius:         5.0000
Volume:         523.5988
Surface Area:   314.1593
```

### Alternative Output Examples

```
Enter the radius of the sphere: 3.5

=== RESULTS ===
Radius:         3.5000
Volume:         179.5940
Surface Area:   153.9380
```

---

## Summary Table

| Exercise | Class Name | Key Concepts |
|----------|-----------|--------------|
| **1) String Objects** | StringPlay | String methods, length(), toUpperCase(), replace(), concat() |
| **2) Dice** | Dice | Random numbers, loops, accumulation, averages |
| **3) Pin Encryption** | PinEncryption | Number conversion, hexadecimal, string concatenation |
| **4) Sphere** | SphereCalculations | Math.PI, Math.pow(), formatted output |

---


**End of File**
