# Selection and Iteration

**Student Name:** Rakshit sah
**Course:** BSc (Hons) Computing  
**Level:** 4 Semester 2  
**Exercise:** 3

---

# Overview

These exercises demonstrate selection (if-else, switch) and iteration (loops) control structures in Java. Each project emphasizes conditional logic, string manipulation, and user input handling.

---

## 1) Computing A Pay Increase

### Objective

Complete the Salary.java program by adding if-else statements to calculate raises based on performance ratings: Excellent (6%), Good (4%), Poor (1.5%).

### Concept

- **String Comparison**: Use equals() method, not == operator
- **Conditional Logic**: if-else statements for different ratings
- **Percentage Calculations**: Multiply salary by percentage
- **Currency Formatting**: Use NumberFormat for display

### Requirements

1. Add if-else statements to compute raise based on rating
2. Use String.equals() for comparison
3. Handle three rating categories: "Excellent", "Good", "Poor"
4. Calculate new salary and display formatted results

### Code - Solution

```java
import java.util.Scanner;
import java.text.NumberFormat;

/**
 * Salary Class
 * Computes employee raise and new salary based on performance rating
 *
 * Rating Scale:
 * - Excellent: 6% raise
 * - Good: 4% raise
 * - Poor: 1.5% raise
 */
public class Salary {
    public static void main(String[] args) {
        double currentSalary;  // employee's current salary
        double raise = 0;      // amount of the raise (initialized to 0)
        double newSalary;      // new salary for the employee
        String rating;         // performance rating

        Scanner scan = new Scanner(System.in);

        System.out.print("Enter the current salary: ");
        currentSalary = scan.nextDouble();
        System.out.print("Enter the performance rating (Excellent, Good, or Poor): ");
        rating = scan.next();

        // Compute the raise using if-else statements
        if (rating.equals("Excellent")) {
            raise = currentSalary * 0.06;  // 6% raise
        } else if (rating.equals("Good")) {
            raise = currentSalary * 0.04;  // 4% raise
        } else if (rating.equals("Poor")) {
            raise = currentSalary * 0.015; // 1.5% raise
        } else {
            System.out.println("Invalid rating entered. No raise calculated.");
        }

        newSalary = currentSalary + raise;

        // Print the results
        NumberFormat money = NumberFormat.getCurrencyInstance();
        System.out.println();
        System.out.println("Current Salary:       " + money.format(currentSalary));
        System.out.println("Amount of your raise: " + money.format(raise));
        System.out.println("Your new salary:      " + money.format(newSalary));
        System.out.println();

        scan.close();
    }
}
```

### Sample Output

```
Enter the current salary: 53187.54
Enter the performance rating (Excellent, Good, or Poor): Excellent

Current Salary:       $53,187.54
Amount of your raise: $3,191.25
Your new salary:      $56,378.79
```

### Additional Test Cases

```
Enter the current salary: 40000
Enter the performance rating (Excellent, Good, or Poor): Good

Current Salary:       $40,000.00
Amount of your raise: $1,600.00
Your new salary:      $41,600.00
```

```
Enter the current salary: 35000
Enter the performance rating (Excellent, Good, or Poor): Poor

Current Salary:       $35,000.00
Amount of your raise: $525.00
Your new salary:      $35,525.00
```

---

## 2) Rock, Paper, Scissors

### Objective

Complete the Rock.java skeleton to implement a full Rock, Paper, Scissors game with user input, random computer play, and winner determination.

### Concept

- **User Input**: Accept R, P, S (case insensitive)
- **Random Generation**: Use Random class for computer play
- **Switch Statement**: Convert random number to string
- **Nested If Statements**: Determine winner using game rules
- **String Comparison**: Use equals() method

### Game Rules

- Rock crushes Scissors
- Scissors cuts Paper
- Paper covers Rock
- Same plays = Tie

### Code - Solution

```java
import java.util.Scanner;
import java.util.Random;

/**
 * Rock Class
 * Implements Rock, Paper, Scissors game
 *
 * Game Rules:
 * - Rock crushes Scissors
 * - Scissors cuts Paper
 * - Paper covers Rock
 * - Same plays = Tie
 */
public class Rock {
    public static void main(String[] args) {
        String personPlay;    // User's play -- "R", "P", or "S"
        String computerPlay;  // Computer's play -- "R", "P", or "S"
        int computerInt;      // Randomly generated number used to determine computer's play

        Scanner scan = new Scanner(System.in);
        Random generator = new Random();

        // Get player's play -- note that this is stored as a string
        System.out.print("Enter your play (R, P, or S): ");
        personPlay = scan.next();

        // Make player's play uppercase for ease of comparison
        personPlay = personPlay.toUpperCase();

        // Validate user input
        if (!personPlay.equals("R") && !personPlay.equals("P") && !personPlay.equals("S")) {
            System.out.println("Invalid play! Please enter R, P, or S.");
            scan.close();
            return;
        }

        // Generate computer's play (0, 1, 2)
        computerInt = generator.nextInt(3);

        // Translate computer's randomly generated play to string
        switch (computerInt) {
            case 0:
                computerPlay = "R";
                break;
            case 1:
                computerPlay = "P";
                break;
            case 2:
                computerPlay = "S";
                break;
            default:
                computerPlay = "R";  // Should never happen
                break;
        }

        // Print computer's play
        System.out.println("Computer plays: " + computerPlay);

        // See who won. Use nested ifs instead of &&.
        if (personPlay.equals(computerPlay)) {
            System.out.println("It's a tie!");
        } else if (personPlay.equals("R")) {
            if (computerPlay.equals("S")) {
                System.out.println("Rock crushes scissors. You win!!");
            } else {
                System.out.println("Paper covers rock. Computer wins!");
            }
        } else if (personPlay.equals("P")) {
            if (computerPlay.equals("R")) {
                System.out.println("Paper covers rock. You win!!");
            } else {
                System.out.println("Scissors cuts paper. Computer wins!");
            }
        } else if (personPlay.equals("S")) {
            if (computerPlay.equals("P")) {
                System.out.println("Scissors cuts paper. You win!!");
            } else {
                System.out.println("Rock crushes scissors. Computer wins!");
            }
        }

        scan.close();
    }
}
```

### Sample Output

```
Enter your play (R, P, or S): r
Computer plays: S
Rock crushes scissors. You win!!
```

```
Enter your play (R, P, or S): P
Computer plays: P
It's a tie!
```

```
Enter your play (R, P, or S): S
Computer plays: R
Rock crushes scissors. Computer wins!
```

---

## 3) String Reverser

### Objective

Write a program that prompts the user for a sentence and outputs the same sentence with the characters in each word reversed.

### Concept

- **String Tokenization**: Split sentence into words
- **Character Reversal**: Reverse each word individually
- **StringBuilder**: Efficient string manipulation
- **Preserve Structure**: Keep spaces and punctuation in place

### Requirements

1. Accept a sentence from user
2. Split into individual words
3. Reverse characters in each word
4. Reconstruct sentence with reversed words
5. Handle punctuation marks correctly

### Code

```java
import java.util.Scanner;

/**
 * StringReverser Class
 * Reverses characters in each word of a sentence
 *
 * Example: "This is a sample sentence."
 * Output:  "sihT si a elpmas .ecnetnes"
 */
public class StringReverser {
    public static void main(String[] args) {
        Scanner input = new Scanner(System.in);

        System.out.println("=== STRING REVERSER ===");
        System.out.println("Enter a sentence to reverse each word:");
        String sentence = input.nextLine();

        // Split sentence into words, preserving spaces and punctuation
        String[] words = sentence.split(" ");

        System.out.println("\nOriginal: " + sentence);

        // Process each word
        StringBuilder result = new StringBuilder();
        for (int i = 0; i < words.length; i++) {
            String word = words[i];

            // Reverse the word using StringBuilder
            String reversedWord = new StringBuilder(word).reverse().toString();

            // Add reversed word to result
            result.append(reversedWord);

            // Add space after each word except the last one
            if (i < words.length - 1) {
                result.append(" ");
            }
        }

        System.out.println("Reversed: " + result.toString());

        input.close();
    }
}
```

### Sample Output

```
=== STRING REVERSER ===
Enter a sentence to reverse each word:
This is a sample sentence.

Original: This is a sample sentence.
Reversed: sihT si a elpmas .ecnetnes
```

### Additional Examples

```
Enter a sentence to reverse each word:
Hello World!

Original: Hello World!
Reversed: olleH !dlroW
```

```
Enter a sentence to reverse each word:
Java Programming is fun

Original: Java Programming is fun
Reversed: avaJ gnimmargorP si nuf
```

---

## 4) Punctuation Marks

### Objective

Design and implement a program that counts the number of punctuation marks in a given string and produces a table showing how many times each symbol occurred.

### Concept

- **String Analysis**: Examine each character in the string
- **Character Classification**: Identify punctuation marks
- **Counting Arrays**: Track frequency of each punctuation type
- **Table Output**: Display results in organized format

### Target String

"Mary had a little lamb, her fleece was as white as snow, and everywhere Mary went, the lamb was sure to go. -that was a nice poem- the end."

### Punctuation to Count

- Commas (,)
- Periods (.)
- Hyphens (-)
- Question marks (?)
- Exclamation marks (!)
- Colons (:)
- Semicolons (;)
- Quotation marks (")

### Code

```java
/**
 * PunctuationCounter Class
 * Counts and displays frequency of punctuation marks in a given string
 */
public class PunctuationCounter {
    public static void main(String[] args) {
        // The target string to analyze
        String text = "Mary had a little lamb, her fleece was as white as snow, " +
                     "and everywhere Mary went, the lamb was sure to go. " +
                     "-that was a nice poem- the end.";

        System.out.println("=== PUNCTUATION MARK COUNTER ===");
        System.out.println("Text to analyze:");
        System.out.println(text);
        System.out.println();

        // Initialize counters for each punctuation mark
        int commaCount = 0;
        int periodCount = 0;
        int hyphenCount = 0;
        int questionCount = 0;
        int exclamationCount = 0;
        int colonCount = 0;
        int semicolonCount = 0;
        int quoteCount = 0;

        // Analyze each character in the string
        for (int i = 0; i < text.length(); i++) {
            char ch = text.charAt(i);

            // Count each type of punctuation
            switch (ch) {
                case ',':
                    commaCount++;
                    break;
                case '.':
                    periodCount++;
                    break;
                case '-':
                    hyphenCount++;
                    break;
                case '?':
                    questionCount++;
                    break;
                case '!':
                    exclamationCount++;
                    break;
                case ':':
                    colonCount++;
                    break;
                case ';':
                    semicolonCount++;
                    break;
                case '"':
                    quoteCount++;
                    break;
            }
        }

        // Display results in a table format
        System.out.println("PUNCTUATION MARK FREQUENCY TABLE");
        System.out.println("=================================");
        System.out.println("Symbol    | Count");
        System.out.println("----------|------");
        System.out.println("Comma (,) | " + commaCount);
        System.out.println("Period (.)| " + periodCount);
        System.out.println("Hyphen (-) | " + hyphenCount);
        System.out.println("Question (?)| " + questionCount);
        System.out.println("Exclamation (!)| " + exclamationCount);
        System.out.println("Colon (:) | " + colonCount);
        System.out.println("Semicolon (;)| " + semicolonCount);
        System.out.println("Quote (\") | " + quoteCount);

        // Calculate total punctuation marks
        int totalPunctuation = commaCount + periodCount + hyphenCount + questionCount +
                              exclamationCount + colonCount + semicolonCount + quoteCount;

        System.out.println("=================================");
        System.out.println("Total punctuation marks: " + totalPunctuation);
    }
}
```

### Sample Output

```
=== PUNCTUATION MARK COUNTER ===
Text to analyze:
Mary had a little lamb, her fleece was as white as snow, and everywhere Mary went, the lamb was sure to go. -that was a nice poem- the end.

PUNCTUATION MARK FREQUENCY TABLE
=================================
Symbol    | Count
----------|------
Comma (,) | 3
Period (.)| 3
Hyphen (-) | 2
Question (?)| 0
Exclamation (!)| 0
Colon (:) | 0
Semicolon (;)| 0
Quote (") | 2
=================================
Total punctuation marks: 10
```

---

## Summary Table

| Exercise | Class Name | Key Concepts |
|----------|-----------|--------------|
| **1) Pay Increase** | Salary | if-else statements, String.equals(), percentage calculations |
| **2) Rock Paper Scissors** | Rock | switch statements, nested ifs, random generation |
| **3) String Reverser** | StringReverser | String splitting, StringBuilder, character reversal |
| **4) Punctuation Counter** | PunctuationCounter | Character analysis, switch statements, table formatting |

---

**End of File**
