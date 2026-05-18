# Writing Classes and Methods

**Student Name:** Raksit sah  
**Course:** BSc (Hons) Computing  
**Level:** 4 Semester 2  
**Exercises:** 5 & 6

---

# Overview

These exercises demonstrate the design and implementation of well-structured Java classes with proper encapsulation, getter/setter methods, and meaningful instance data. Each example showcases best practices in Object-Oriented Programming including constructors, instance variables, and driver classes.

---

## 1) Sphere

### Objective

Design and implement a class called `Sphere` that contains instance data representing a sphere's diameter. Include methods to calculate volume and surface area.

### Concept

- **Sphere Class**: Contains diameter as instance data
- **Constructors**: Accept and initialize diameter
- **Getter/Setter Methods**: Manage diameter with validation
- **Calculation Methods**: Volume and surface area using mathematical formulas
- **toString Method**: Provides descriptive output
- **Driver Class**: MultiSphere to demonstrate usage

### Code

```java
/**
 * Sphere Class
 * Represents a sphere with diameter and related calculations
 * 
 * Mathematical Formulas:
 * - Volume = (4/3) * π * r³
 * - Surface Area = 4 * π * r²
 */
public class Sphere {
    private double diameter;        // Diameter of the sphere
    private static final double PI = Math.PI;  // Mathematical constant

    /**
     * Constructor - Initialize sphere with diameter
     * @param diameter The diameter of the sphere
     */
    public Sphere(double diameter) {
        setDiameter(diameter);
    }

    /**
     * Get the diameter of the sphere
     * @return Diameter value
     */
    public double getDiameter() {
        return diameter;
    }

    /**
     * Set the diameter of the sphere with validation
     * @param diameter New diameter value (must be positive)
     */
    public void setDiameter(double diameter) {
        if (diameter > 0) {
            this.diameter = diameter;
        } else {
            System.out.println("Error: Diameter must be positive!");
        }
    }

    /**
     * Get the radius (half of diameter)
     * @return Radius value
     */
    public double getRadius() {
        return diameter / 2.0;
    }

    /**
     * Calculate and return the volume of the sphere
     * Formula: (4/3) * π * r³
     * @return Volume of sphere
     */
    public double calculateVolume() {
        double radius = getRadius();
        return (4.0 / 3.0) * PI * radius * radius * radius;
    }

    /**
     * Calculate and return the surface area of the sphere
     * Formula: 4 * π * r²
     * @return Surface area of sphere
     */
    public double calculateSurfaceArea() {
        double radius = getRadius();
        return 4 * PI * radius * radius;
    }

    /**
     * Return a description of the sphere
     * @return Formatted string with sphere details
     */
    @Override
    public String toString() {
        return String.format("Sphere: Diameter=%.2f, Volume=%.2f, Surface Area=%.2f", 
                             diameter, calculateVolume(), calculateSurfaceArea());
    }
}
```

```java
/**
 * MultiSphere Driver Class
 * Demonstrates instantiation and manipulation of Sphere objects
 */
public class MultiSphere {
    public static void main(String[] args) {
        System.out.println("=== SPHERE PROGRAM ===\n");

        // Create and display multiple spheres
        Sphere sphere1 = new Sphere(10.0);
        Sphere sphere2 = new Sphere(5.0);
        Sphere sphere3 = new Sphere(15.0);

        System.out.println("Initial Spheres:");
        System.out.println(sphere1);
        System.out.println(sphere2);
        System.out.println(sphere3);

        System.out.println("\nUpdating sphere1 diameter to 20.0");
        sphere1.setDiameter(20.0);
        System.out.println(sphere1);

        System.out.println("\nDetailed Information for sphere2:");
        System.out.println("Diameter: " + sphere2.getDiameter());
        System.out.println("Radius: " + sphere2.getRadius());
        System.out.println("Volume: " + String.format("%.2f", sphere2.calculateVolume()));
        System.out.println("Surface Area: " + String.format("%.2f", sphere2.calculateSurfaceArea()));
    }
}
```

---

## 2) Books

### Objective

Design and implement a class called `Book` that contains instance data for title, author, publisher, and copyright date. Include formatting and getter/setter methods.

### Concept

- **Book Class**: Contains title, author, publisher, and copyright date
- **Constructors**: Accept and initialize all data
- **Getter/Setter Methods**: Access and modify book information
- **toString Method**: Multi-line formatted description
- **Driver Class**: Bookshelf to manage multiple books

### Code

```java
/**
 * Book Class
 * Represents a book with title, author, publisher, and copyright information
 */
public class Book {
    private String title;           // Title of the book
    private String author;          // Author's name
    private String publisher;       // Publishing company
    private int copyrightYear;      // Copyright/Publication year

    /**
     * Constructor - Initialize book with all details
     * @param title Book title
     * @param author Author name
     * @param publisher Publisher name
     * @param copyrightYear Copyright year
     */
    public Book(String title, String author, String publisher, int copyrightYear) {
        this.title = title;
        this.author = author;
        this.publisher = publisher;
        this.copyrightYear = copyrightYear;
    }

    /**
     * Get the book title
     * @return Title
     */
    public String getTitle() {
        return title;
    }

    /**
     * Set the book title
     * @param title New title
     */
    public void setTitle(String title) {
        this.title = title;
    }

    /**
     * Get the author name
     * @return Author
     */
    public String getAuthor() {
        return author;
    }

    /**
     * Set the author name
     * @param author New author
     */
    public void setAuthor(String author) {
        this.author = author;
    }

    /**
     * Get the publisher name
     * @return Publisher
     */
    public String getPublisher() {
        return publisher;
    }

    /**
     * Set the publisher name
     * @param publisher New publisher
     */
    public void setPublisher(String publisher) {
        this.publisher = publisher;
    }

    /**
     * Get the copyright year
     * @return Copyright year
     */
    public int getCopyrightYear() {
        return copyrightYear;
    }

    /**
     * Set the copyright year
     * @param copyrightYear New year
     */
    public void setCopyrightYear(int copyrightYear) {
        this.copyrightYear = copyrightYear;
    }

    /**
     * Return multi-line formatted description of the book
     * @return Formatted book information
     */
    @Override
    public String toString() {
        return "================================\n" +
               "BOOK DETAILS\n" +
               "================================\n" +
               "Title:           " + title + "\n" +
               "Author:          " + author + "\n" +
               "Publisher:       " + publisher + "\n" +
               "Copyright Year:  " + copyrightYear + "\n" +
               "================================";
    }
}
```

```java
/**
 * Bookshelf Driver Class
 * Demonstrates instantiation and manipulation of Book objects
 */
public class Bookshelf {
    public static void main(String[] args) {
        System.out.println("=== BOOKSHELF PROGRAM ===\n");

        // Create multiple book objects
        Book book1 = new Book("Java Programming", "Herb Schildt", "McGraw-Hill", 2020);
        Book book2 = new Book("Clean Code", "Robert Martin", "Prentice Hall", 2008);
        Book book3 = new Book("Design Patterns", "Gang of Four", "Addison-Wesley", 1994);

        // Display books
        System.out.println(book1);
        System.out.println();

        System.out.println(book2);
        System.out.println();

        System.out.println(book3);
        System.out.println();

        // Update a book
        System.out.println("Updating book1 title...");
        book1.setTitle("Advanced Java Programming");
        System.out.println(book1);
    }
}
```

---

## 3) Bulb

### Objective

Design and implement a class called `Bulb` that represents a light bulb that can be turned on and off. Demonstrate with a Lights driver class.

### Concept

- **Bulb Class**: Represents a light bulb with on/off state
- **State Management**: Track whether bulb is on or off
- **Action Methods**: Turn bulb on and off
- **Status Method**: Display current state
- **Driver Class**: Lights to manipulate multiple bulbs

### Code

```java
/**
 * Bulb Class
 * Represents a light bulb with on/off functionality
 */
public class Bulb {
    private boolean isOn;           // Current state of the bulb
    private String location;        // Location of the bulb (e.g., "Bedroom")
    private int wattage;            // Power consumption in watts

    /**
     * Constructor - Initialize bulb with location and wattage
     * @param location Where the bulb is located
     * @param wattage Power consumption in watts
     */
    public Bulb(String location, int wattage) {
        this.location = location;
        this.wattage = wattage;
        this.isOn = false;          // Bulb starts off
    }

    /**
     * Turn the bulb on
     */
    public void turnOn() {
        isOn = true;
        System.out.println("✓ Bulb in " + location + " turned ON");
    }

    /**
     * Turn the bulb off
     */
    public void turnOff() {
        isOn = false;
        System.out.println("✗ Bulb in " + location + " turned OFF");
    }

    /**
     * Get the current state of the bulb
     * @return True if on, false if off
     */
    public boolean getState() {
        return isOn;
    }

    /**
     * Display the status of the bulb
     */
    public void displayStatus() {
        String state = isOn ? "ON" : "OFF";
        System.out.println(location + " - " + state + " (" + wattage + "W)");
    }

    /**
     * Return description of the bulb
     * @return Formatted bulb information
     */
    @Override
    public String toString() {
        String state = isOn ? "ON" : "OFF";
        return location + " Bulb: " + state + " - " + wattage + " Watts";
    }
}
```

```java
/**
 * Lights Driver Class
 * Demonstrates control of multiple Bulb objects
 */
public class Lights {
    public static void main(String[] args) {
        System.out.println("=== LIGHTS CONTROL PROGRAM ===\n");

        // Create bulbs in different locations
        Bulb livingRoomBulb = new Bulb("Living Room", 60);
        Bulb bedroomBulb = new Bulb("Bedroom", 40);
        Bulb kitchenBulb = new Bulb("Kitchen", 100);
        Bulb bathroomBulb = new Bulb("Bathroom", 50);

        System.out.println("Initial Status:");
        livingRoomBulb.displayStatus();
        bedroomBulb.displayStatus();
        kitchenBulb.displayStatus();
        bathroomBulb.displayStatus();

        System.out.println("\nTurning on bulbs...");
        livingRoomBulb.turnOn();
        bedroomBulb.turnOn();
        kitchenBulb.turnOn();

        System.out.println("\nCurrent Status:");
        System.out.println(livingRoomBulb);
        System.out.println(bedroomBulb);
        System.out.println(kitchenBulb);
        System.out.println(bathroomBulb);

        System.out.println("\nTurning off bedroom and kitchen...");
        bedroomBulb.turnOff();
        kitchenBulb.turnOff();

        System.out.println("\nFinal Status:");
        livingRoomBulb.displayStatus();
        bedroomBulb.displayStatus();
        kitchenBulb.displayStatus();
        bathroomBulb.displayStatus();
    }
}
```

---

## 4) Account

### Objective

Modify the Account class from previous examples to permit opening an account with just a name and account number, assuming an initial balance of zero.

### Concept

- **Account Class**: Enhanced with overloaded constructors
- **Constructor 1**: Name, account number, initial balance
- **Constructor 2**: Name and account number (zero balance)
- **Deposit/Withdraw Methods**: Modify balance with validation
- **Driver Class**: Transactions demonstrating both constructors

### Code

```java
/**
 * Account Class
 * Represents a bank account with balance management
 */
public class Account {
    private String accountHolder;   // Name of account holder
    private int accountNumber;      // Unique account number
    private double balance;         // Current account balance

    /**
     * Constructor 1 - Initialize account with all details
     * @param holder Account holder's name
     * @param number Account number
     * @param initialBalance Initial balance
     */
    public Account(String holder, int number, double initialBalance) {
        this.accountHolder = holder;
        this.accountNumber = number;
        this.balance = initialBalance;
    }

    /**
     * Constructor 2 - Initialize account with zero balance
     * @param holder Account holder's name
     * @param number Account number
     */
    public Account(String holder, int number) {
        this.accountHolder = holder;
        this.accountNumber = number;
        this.balance = 0.0;         // Default to zero
    }

    /**
     * Get account holder's name
     * @return Holder name
     */
    public String getAccountHolder() {
        return accountHolder;
    }

    /**
     * Get account number
     * @return Account number
     */
    public int getAccountNumber() {
        return accountNumber;
    }

    /**
     * Get current balance
     * @return Current balance
     */
    public double getBalance() {
        return balance;
    }

    /**
     * Deposit money into account
     * @param amount Amount to deposit (must be positive)
     */
    public void deposit(double amount) {
        if (amount > 0) {
            balance += amount;
            System.out.println("✓ Deposited: $" + String.format("%.2f", amount));
        } else {
            System.out.println("✗ Deposit amount must be positive!");
        }
    }

    /**
     * Withdraw money from account
     * @param amount Amount to withdraw (must be positive and available)
     */
    public void withdraw(double amount) {
        if (amount > 0 && amount <= balance) {
            balance -= amount;
            System.out.println("✓ Withdrew: $" + String.format("%.2f", amount));
        } else {
            System.out.println("✗ Invalid withdrawal amount!");
        }
    }

    /**
     * Add interest to the account (3%)
     */
    public void addInterest() {
        balance += balance * 0.03;
        System.out.println("✓ Interest added (3%): $" + String.format("%.2f", balance * 0.03));
    }

    /**
     * Display account details
     */
    public void display() {
        System.out.println("Account: " + accountNumber + " | Holder: " + accountHolder + 
                          " | Balance: $" + String.format("%.2f", balance));
    }

    /**
     * Return account information
     * @return Formatted account details
     */
    @Override
    public String toString() {
        return "Account #" + accountNumber + ": " + accountHolder + " - Balance: $" + 
               String.format("%.2f", balance);
    }
}
```

```java
/**
 * Transactions Driver Class
 * Demonstrates both Account constructors and operations
 */
public class Transactions {
    public static void main(String[] args) {
        System.out.println("=== BANK ACCOUNT SYSTEM ===\n");

        // Create account with initial balance
        Account account1 = new Account("Ram Raman", 1001, 5000.0);
        System.out.println("Account 1 (with initial balance):");
        account1.display();

        System.out.println("\nDepositng and withdrawing from Account 1...");
        account1.deposit(1500);
        account1.withdraw(2000);
        account1.addInterest();
        account1.display();

        System.out.println("\n" + "=".repeat(50));

        // Create account with zero balance (NEW FEATURE)
        Account account2 = new Account("Shyam Kumar", 1002);
        System.out.println("\nAccount 2 (zero balance - NEW CONSTRUCTOR):");
        account2.display();

        System.out.println("\nPerforming transactions on Account 2...");
        account2.deposit(3000);
        account2.deposit(500);
        account2.withdraw(1000);
        account2.addInterest();
        account2.display();

        System.out.println("\n" + "=".repeat(50));

        // Another account with zero balance
        Account account3 = new Account("Hari Prasad", 1003);
        System.out.println("\nAccount 3 (zero balance):");
        System.out.println(account3);
        account3.deposit(2500);
        account3.display();
    }
}
```

---

## 5) Cards

### Objective

Design and implement a class called `Card` that represents a standard playing card. Create a program that deals five random cards.

### Concept

- **Card Class**: Represents a single playing card
- **Suit and Face Values**: Standard deck properties
- **Enum Usage**: Type-safe suit and face representations
- **Random Card Generation**: Deal random cards
- **Driver Class**: CardDealer to deal multiple random cards

### Code

```java
/**
 * Card Class
 * Represents a standard playing card with suit and face value
 */
public class Card {
    /**
     * Enum for card suits
     */
    public enum Suit {
        HEARTS("♥"), DIAMONDS("♦"), CLUBS("♣"), SPADES("♠");
        
        private String symbol;
        
        Suit(String symbol) {
            this.symbol = symbol;
        }
        
        public String getSymbol() {
            return symbol;
        }
    }

    /**
     * Enum for card face values
     */
    public enum FaceValue {
        ACE("Ace", 1), TWO("2", 2), THREE("3", 3), FOUR("4", 4), 
        FIVE("5", 5), SIX("6", 6), SEVEN("7", 7), EIGHT("8", 8), 
        NINE("9", 9), TEN("10", 10), JACK("Jack", 11), 
        QUEEN("Queen", 12), KING("King", 13);
        
        private String name;
        private int value;
        
        FaceValue(String name, int value) {
            this.name = name;
            this.value = value;
        }
        
        public String getName() {
            return name;
        }
        
        public int getValue() {
            return value;
        }
    }

    private Suit suit;              // Card suit
    private FaceValue faceValue;    // Card face value

    /**
     * Constructor - Initialize card with suit and face value
     * @param suit Card suit
     * @param faceValue Card face value
     */
    public Card(Suit suit, FaceValue faceValue) {
        this.suit = suit;
        this.faceValue = faceValue;
    }

    /**
     * Get the card's suit
     * @return Suit
     */
    public Suit getSuit() {
        return suit;
    }

    /**
     * Get the card's face value
     * @return Face value
     */
    public FaceValue getFaceValue() {
        return faceValue;
    }

    /**
     * Return card representation
     * @return Formatted card display
     */
    @Override
    public String toString() {
        return faceValue.getName() + " of " + suit + " " + suit.getSymbol();
    }
}
```

```java
import java.util.Random;

/**
 * CardDealer Driver Class
 * Demonstrates dealing random playing cards
 */
public class CardDealer {
    public static void main(String[] args) {
        System.out.println("=== PLAYING CARD DEALER ===\n");

        // Arrays for generating random cards
        Card.Suit[] suits = Card.Suit.values();
        Card.FaceValue[] faceValues = Card.FaceValue.values();
        Random random = new Random();

        // Deal 5 random cards
        System.out.println("Dealing 5 Random Cards:\n");
        for (int i = 1; i <= 5; i++) {
            // Generate random indices
            int randomSuitIndex = random.nextInt(suits.length);
            int randomFaceIndex = random.nextInt(faceValues.length);

            // Create card
            Card randomCard = new Card(suits[randomSuitIndex], faceValues[randomFaceIndex]);

            // Display card
            System.out.println("Card " + i + ": " + randomCard);
        }

        System.out.println("\n" + "=".repeat(40));
        System.out.println("Dealing Another Hand:\n");

        // Deal another hand
        for (int i = 1; i <= 5; i++) {
            Card randomCard = new Card(
                suits[random.nextInt(suits.length)],
                faceValues[random.nextInt(faceValues.length)]
            );
            System.out.println("Card " + i + ": " + randomCard);
        }
    }
}
```

---

## Summary

| Program | Class | Key Features |
|---------|-------|--------------|
| **Sphere** | Sphere, MultiSphere | Getters, Setters, Mathematical Calculations |
| **Books** | Book, Bookshelf | Multi-line toString, Data Management |
| **Bulb** | Bulb, Lights | State Management, Multiple Objects |
| **Account** | Account, Transactions | Overloaded Constructors, Balance Operations |
| **Cards** | Card, CardDealer | Enums, Random Generation, Collections |

---


**End of File**
