# Further Arrays – Programming Projects (Java Solutions)

**Student Name:** Raksit sah 
**Course:** BSc (Hons) Computing  
**Level:** 4 Semester 2

## 1) Histogram Program

This program creates a histogram by counting how many numbers fall into each range (1-10, 11-20, etc.) for numbers between 1-100.

```java
import java.util.Scanner;

/**
 * Histogram Program
 * Creates a histogram showing distribution of numbers in ranges
 */
public class Histogram {

    public static void main(String[] args) {
        // Create scanner object for user input
        Scanner input = new Scanner(System.in);

        // Array to store count of 10 ranges (1-10, 11-20, ..., 91-100)
        int[] ranges = new int[10];

        System.out.println("Enter numbers between 1 to 100 (Enter 0 to stop):");

        // Loop to accept user input until 0 is entered
        while (true) {
            int num = input.nextInt();

            // Exit condition: stop when user enters 0
            if (num == 0) {
                break;
            }

            // Validate input is within acceptable range
            if (num >= 1 && num <= 100) {
                // Calculate which range this number belongs to (0-9 index)
                int index = (num - 1) / 10;
                // Increment count for this range
                ranges[index]++;
            } else {
                System.out.println("Invalid number! Enter between 1-100.");
            }
        }

        // Display the histogram with asterisks
        System.out.println("\nHistogram:");
        for (int i = 0; i < ranges.length; i++) {
            // Calculate start and end of current range
            int start = i * 10 + 1;
            int end = i * 10 + 10;

            // Print range label
            System.out.print(start + "-" + end + " | ");

            // Print asterisks to represent count
            for (int j = 0; j < ranges[i]; j++) {
                System.out.print("*");
            }
            System.out.println();
        }

        input.close();
    }
}
```
---

## 2) L&L Bank Accounts

This program demonstrates bank account management with deposit, withdrawal, and interest calculation features.

```java
/**
 * Account Class
 * Manages individual bank account operations
 */
public class Account {

    private String name;        // Customer account name
    private double balance;     // Current account balance

    /**
     * Constructor to initialize account with name and balance
     * @param name Customer name
     * @param balance Initial balance
     */
    public Account(String name, double balance) {
        this.name = name;
        this.balance = balance;
    }

    /**
     * Deposit amount into the account
     * @param amount Amount to deposit (must be positive)
     */
    public void deposit(double amount) {
        if (amount > 0) {
            balance += amount;
        } else {
            System.out.println("Invalid deposit amount!");
        }
    }

    /**
     * Withdraw amount from the account
     * @param amount Amount to withdraw (must be positive and not exceed balance)
     */
    public void withdraw(double amount) {
        if (amount > 0 && amount <= balance) {
            balance -= amount;
        } else {
            System.out.println("Invalid withdrawal!");
        }
    }

    /**
     * Add 3% interest to the account balance
     */
    public void addInterest() {
        balance += balance * 0.03;
    }

    /**
     * Display account details
     */
    public void display() {
        System.out.println("Name: " + name + ", Balance: " + balance);
    }
}
```

```java
import java.util.ArrayList;

/**
 * BankDriver Class
 * Manages multiple bank accounts and performs operations
 */
public class BankDriver {

    public static void main(String[] args) {
        // Create ArrayList to store multiple accounts
        ArrayList<Account> accounts = new ArrayList<>();

        // Add sample accounts to the list
        accounts.add(new Account("Ram", 1000));
        accounts.add(new Account("Shyam", 2000));

        // Perform deposit and withdrawal operations
        accounts.get(0).deposit(500);      // Ram deposits 500
        accounts.get(1).withdraw(300);     // Shyam withdraws 300

        // Add 3% interest to all accounts
        for (Account acc : accounts) {
            acc.addInterest();
        }

        // Display all accounts
        System.out.println("Final Account Details:");
        for (Account acc : accounts) {
            acc.display();
        }
    }
}
```

---

## 3) Post Codes

This program stores and displays person information with their post codes using an ArrayList.

```java
/**
 * Person Class
 * Stores personal information including name and postal code
 */
public class Person {

    private String firstName;   // First name of the person
    private String lastName;    // Last name of the person
    private String postCode;    // Postal code of residence

    /**
     * Constructor to initialize person with name and post code
     * @param f First name
     * @param l Last name
     * @param p Postal code
     */
    public Person(String f, String l, String p) {
        firstName = f;
        lastName = l;
        postCode = p;
    }

    /**
     * Display person's information in a formatted manner
     */
    public void display() {
        System.out.println(firstName + " " + lastName + " - " + postCode);
    }
}
```

```java
import java.util.ArrayList;
import java.util.Scanner;

/**
 * PostCodeApp Class
 * Manages collection of person records with post code information
 */
public class PostCodeApp {

    public static void main(String[] args) {
        // Create scanner for user input
        Scanner input = new Scanner(System.in);
        // Create ArrayList to store person objects
        ArrayList<Person> list = new ArrayList<>();

        System.out.println("Enter data (FirstName LastName PostCode). Type 'stop' to finish:");

        // Loop to accept up to 25 entries or until user types 'stop'
        while (list.size() < 25) {
            // Read first name
            String first = input.next();

            // Check if user wants to exit
            if (first.equalsIgnoreCase("stop")) {
                break;
            }

            // Read last name and postal code
            String last = input.next();
            String code = input.next();

            // Add new person record to the list
            list.add(new Person(first, last, code));
        }

        // Display all records
        System.out.println("\nRecorded List:");
        for (Person p : list) {
            p.display();
        }

        input.close();
    }
}
```

---

## 4) Quiz Time

This program implements a quiz system that stores questions with answers and manages the quiz functionality.

```java
/**
 * Question Class
 * Represents a single quiz question with its correct answer
 */
public class Question {

    private String question;    // The quiz question text
    private String answer;      // The correct answer to the question

    /**
     * Constructor to create a question with its answer
     * @param q The question text
     * @param a The correct answer
     */
    public Question(String q, String a) {
        question = q;
        answer = a;
    }

    /**
     * Get the question text
     * @return The question string
     */
    public String getQuestion() {
        return question;
    }

    /**
     * Get the correct answer
     * @return The answer string
     */
    public String getAnswer() {
        return answer;
    }

    /**
     * Check if provided answer is correct
     * @param userAnswer The user's answer to check
     * @return True if answer is correct, false otherwise
     */
    public boolean isCorrect(String userAnswer) {
        return userAnswer.equalsIgnoreCase(answer);
    }
}
```

```java
import java.util.ArrayList;
import java.util.Scanner;

/**
 * QuizApp Class
 * Manages quiz functionality including question storage and scoring
 */
public class QuizApp {

    private ArrayList<Question> questions;   // List of quiz questions
    private int score;                        // Current quiz score

    /**
     * Constructor - initializes the quiz
     */
    public QuizApp() {
        questions = new ArrayList<>();
        score = 0;
    }

    /**
     * Add a question to the quiz
     * @param q The question to add
     */
    public void addQuestion(Question q) {
        questions.add(q);
    }

    /**
     * Start and run the quiz
     */
    public void startQuiz() {
        Scanner input = new Scanner(System.in);
        score = 0;

        System.out.println("\n=== QUIZ TIME ===\n");

        // Loop through each question
        for (int i = 0; i < questions.size(); i++) {
            Question q = questions.get(i);
            System.out.println("Question " + (i + 1) + ": " + q.getQuestion());
            System.out.print("Your answer: ");

            // Get user input
            String userAnswer = input.nextLine();

            // Check if answer is correct
            if (q.isCorrect(userAnswer)) {
                System.out.println("✓ Correct!\n");
                score++;
            } else {
                System.out.println("✗ Incorrect. Correct answer: " + q.getAnswer() + "\n");
            }
        }

        // Display final score
        displayScore();
        input.close();
    }

    /**
     * Display final quiz score and percentage
     */
    private void displayScore() {
        int total = questions.size();
        double percentage = (score * 100.0) / total;

        System.out.println("=== QUIZ COMPLETE ===");
        System.out.println("Your Score: " + score + "/" + total);
        System.out.println("Percentage: " + String.format("%.2f%%", percentage));
    }

    /**
     * Main method to run the quiz program
     */
    public static void main(String[] args) {
        // Create quiz instance
        QuizApp quiz = new QuizApp();

        // Add sample questions
        quiz.addQuestion(new Question("What is the capital of France?", "Paris"));
        quiz.addQuestion(new Question("What is 2 + 2?", "4"));
        quiz.addQuestion(new Question("What is the largest planet?", "Jupiter"));

        // Start the quiz
        quiz.startQuiz();
    }
}
```

---

**End of File**
```
import java.util.ArrayList;
import java.util.Scanner;

public class Quiz {

    ArrayList<Question> questions = new ArrayList<>();

    public void addQuestion(Question q) {
        questions.add(q);
    }

    public void giveQuiz() {

        Scanner input = new Scanner(System.in);
        int score = 0;

        for (Question q : questions) {

            System.out.println(q.question);
            String userAnswer = input.nextLine();

            if (userAnswer.equalsIgnoreCase(q.answer)) {
                score++;
            }
        }

        System.out.println("Your Score: " + score + "/" + questions.size());
        input.close();
    }
}
// Main class
public class QuizTime {

    public static void main(String[] args) {

        Quiz quiz = new Quiz();

        quiz.addQuestion(new Question("What is 2+2?", "4"));
        quiz.addQuestion(new Question("Capital of Nepal?", "Kathmandu"));
        quiz.addQuestion(new Question("Java is programming language? (yes/no)", "yes"));

        quiz.giveQuiz();
    }
}