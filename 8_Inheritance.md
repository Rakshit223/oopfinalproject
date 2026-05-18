# Java Inheritance Lab

**Student Name:** Raksit sah 
**Course:** BSc (Hons) Computing  
**Level:** 4 Semester 2

---

# Inheritance Lab Projects

Inheritance is a fundamental Object-Oriented Programming concept that allows classes to inherit properties and methods from parent classes. This lab demonstrates different inheritance scenarios where child classes extend parent classes and add specialized functionality.

## 1) Hospital System (Using Inheritance)

### Concept

This program demonstrates single-level inheritance where different employee types inherit common properties and methods from the parent `Employee` class. Each employee type has specialized methods for their specific job role.

**Key Points:**
- Parent class `Employee` contains common data (employee ID) and methods
- Child classes (Doctor, Nurse, Cleaner, Receptionist) inherit from Employee
- Child classes extend the parent with role-specific methods
- All employees have access to the parent's `showId()` method

### Code

```java
/**
 * Employee Class - Parent class for all hospital employees
 * Contains common properties and methods for all employee types
 */
class Employee {
    private int empId;          // Unique employee identifier

    /**
     * Constructor to initialize employee with ID
     * @param id Employee ID number
     */
    Employee(int id) {
        this.empId = id;        // Store employee ID
    }

    /**
     * Display the employee's ID
     * Available to all child classes (inherited method)
     */
    void showId() {
        System.out.println("Employee ID: " + empId);
    }

    /**
     * Get employee ID
     * @return The employee ID
     */
    protected int getEmpId() {
        return empId;
    }
}
```

```java
/**
 * Doctor Class - Child of Employee
 * Inherits employee properties and adds medical functionality
 */
class Doctor extends Employee {

    /**
     * Constructor for Doctor
     * @param id Doctor's employee ID
     */
    Doctor(int id) {
        super(id);              // Call parent constructor
    }

    /**
     * Doctor-specific method: Treat patients
     * Demonstrates specialized role functionality
     */
    void treatPatient() {
        System.out.println("Doctor " + getEmpId() + " is treating patients");
    }
}

/**
 * Nurse Class - Child of Employee
 * Inherits employee properties and adds nursing functionality
 */
class Nurse extends Employee {

    /**
     * Constructor for Nurse
     * @param id Nurse's employee ID
     */
    Nurse(int id) {
        super(id);              // Call parent constructor
    }

    /**
     * Nurse-specific method: Assist doctor
     * Demonstrates support role functionality
     */
    void assistDoctor() {
        System.out.println("Nurse " + getEmpId() + " is assisting doctor");
    }
}

/**
 * Cleaner Class - Child of Employee
 * Inherits employee properties and adds cleaning functionality
 */
class Cleaner extends Employee {

    /**
     * Constructor for Cleaner
     * @param id Cleaner's employee ID
     */
    Cleaner(int id) {
        super(id);              // Call parent constructor
    }

    /**
     * Cleaner-specific method: Clean rooms
     * Demonstrates maintenance role functionality
     */
    void cleanRoom() {
        System.out.println("Cleaner " + getEmpId() + " is sweeping");
    }
}

/**
 * Receptionist Class - Child of Employee
 * Inherits employee properties and adds reception functionality
 */
class Receptionist extends Employee {

    /**
     * Constructor for Receptionist
     * @param id Receptionist's employee ID
     */
    Receptionist(int id) {
        super(id);              // Call parent constructor
    }

    /**
     * Receptionist-specific method: Manage front desk
     * Demonstrates administrative role functionality
     */
    void manageDesk() {
        System.out.println("Receptionist " + getEmpId() + " is managing front desk");
    }
}

/**
 * HospitalTest Driver Class
 * Demonstrates inheritance with different employee types
 */
public class HospitalTest {
    public static void main(String[] args) {
        System.out.println("=== HOSPITAL EMPLOYEE SYSTEM ===");
        System.out.println();

        // Create Doctor object - inherits Employee
        Doctor d = new Doctor(101);
        d.showId();             // Uses inherited method
        d.treatPatient();       // Uses Doctor-specific method
        System.out.println();

        // Create Nurse object - inherits Employee
        Nurse n = new Nurse(102);
        n.showId();             // Uses inherited method
        n.assistDoctor();       // Uses Nurse-specific method
        System.out.println();

        // Create Cleaner object - inherits Employee
        Cleaner c = new Cleaner(103);
        c.showId();             // Uses inherited method
        c.cleanRoom();          // Uses Cleaner-specific method
        System.out.println();

        // Create Receptionist object - inherits Employee
        Receptionist r = new Receptionist(104);
        r.showId();             // Uses inherited method
        r.manageDesk();         // Uses Receptionist-specific method
    }
}
```

---

## 2) Player Statistics System

### Concept

This program demonstrates multi-level inheritance where a parent class contains common athlete data, and child classes extend it with sport-specific statistics. This is an excellent example of code reuse through inheritance.

**Key Points:**
- Parent class `PlayerStats` contains common data (name, matches played)
- Child classes (FootballStats, CricketStats, CyclingStats) inherit parent properties
- Child classes add sport-specific attributes and methods
- Each child class can display their unique statistics

### Code

```java
/**
 * PlayerStats Class - Parent class for all athletes
 * Contains common statistics for any sports player
 */
class PlayerStats {
    private String name;       // Player's name
    private int matches;       // Number of matches played

    /**
     * Constructor to initialize player basic information
     * @param name Player's name
     * @param matches Number of matches played
     */
    PlayerStats(String name, int matches) {
        this.name = name;
        this.matches = matches;
    }

    /**
     * Display basic player information
     * Common method for all player types
     */
    void display() {
        System.out.println("Player: " + name);
        System.out.println("Matches: " + matches);
    }

    /**
     * Get player name
     * @return Player's name
     */
    protected String getName() {
        return name;
    }
}
```

```java
/**
 * FootballStats Class - Child of PlayerStats
 * Extends player stats with football-specific data
 */
class FootballStats extends PlayerStats {
    private int goals;         // Number of goals scored

    /**
     * Constructor for Football player
     * @param name Player's name
     * @param matches Matches played
     * @param goals Goals scored
     */
    FootballStats(String name, int matches, int goals) {
        super(name, matches);   // Call parent constructor
        this.goals = goals;
    }

    /**
     * Display football-specific statistics
     * Calls parent's display() and adds football data
     */
    void showFootballStats() {
        display();              // Call inherited method
        System.out.println("Goals: " + goals);
    }
}

/**
 * CricketStats Class - Child of PlayerStats
 * Extends player stats with cricket-specific data
 */
class CricketStats extends PlayerStats {
    private int runs;          // Total runs scored

    /**
     * Constructor for Cricket player
     * @param name Player's name
     * @param matches Matches played
     * @param runs Total runs scored
     */
    CricketStats(String name, int matches, int runs) {
        super(name, matches);   // Call parent constructor
        this.runs = runs;
    }

    /**
     * Display cricket-specific statistics
     * Calls parent's display() and adds cricket data
     */
    void showCricketStats() {
        display();              // Call inherited method
        System.out.println("Runs: " + runs);
    }
}

/**
 * CyclingStats Class - Child of PlayerStats
 * Extends player stats with cycling-specific data
 */
class CyclingStats extends PlayerStats {
    private int distance;      // Distance covered in kilometers

    /**
     * Constructor for Cycling athlete
     * @param name Player's name
     * @param matches Races participated
     * @param distance Distance covered in km
     */
    CyclingStats(String name, int matches, int distance) {
        super(name, matches);   // Call parent constructor
        this.distance = distance;
    }

    /**
     * Display cycling-specific statistics
     * Calls parent's display() and adds cycling data
     */
    void showCyclingStats() {
        display();              // Call inherited method
        System.out.println("Distance: " + distance + " km");
    }
}

/**
 * PlayerTest Driver Class
 * Demonstrates inheritance with different sports players
 */
public class PlayerTest {
    public static void main(String[] args) {
        System.out.println("=== PLAYER STATISTICS SYSTEM ===");
        System.out.println();

        // Create Football player - inherits PlayerStats
        FootballStats f = new FootballStats("Ronaldo", 50, 30);
        System.out.println("--- Football Player ---");
        f.showFootballStats();
        System.out.println();

        // Create Cricket player - inherits PlayerStats
        CricketStats c = new CricketStats("Kohli", 100, 5000);
        System.out.println("--- Cricket Player ---");
        c.showCricketStats();
        System.out.println();

        // Create Cycling athlete - inherits PlayerStats
        CyclingStats cy = new CyclingStats("John", 20, 800);
        System.out.println("--- Cycling Athlete ---");
        cy.showCyclingStats();
    }
}
```

---

## Summary of Inheritance Concepts

| Concept | Example | Benefit |
|---------|---------|---------|
| **Single Inheritance** | Doctor extends Employee | Code reuse for single parent-child relationship |
| **Inherited Methods** | `showId()` used by all employee types | Avoid code duplication |
| **Extended Functionality** | Child classes add specialized methods | Organize related functionality |
| **Constructor Chaining** | `super()` calls parent constructor | Initialize parent properties |
| **Protected Access** | Child classes access parent members | Secure but flexible data access |

---

**End of File**
 * CricketStats Class - Child of PlayerStats
 * Extends player stats with cricket-specific data
 */
class CricketStats extends PlayerStats {
    private int runs;          // Total runs scored

    /**
     * Constructor for Cricket player
     * @param name Player's name
     * @param matches Matches played
     * @param runs Total runs scored
     */
    CricketStats(String name, int matches, int runs) {
        super(name, matches);   // Call parent constructor
        this.runs = runs;
    }

    /**
     * Display cricket-specific statistics
     * Calls parent's display() and adds cricket data
     */
    void showCricketStats() {
        display();              // Call inherited method
        System.out.println("Runs: " + runs);
    }
}

/**
 * CyclingStats Class - Child of PlayerStats
 * Extends player stats with cycling-specific data
 */
class CyclingStats extends PlayerStats {
    private int distance;      // Distance covered in kilometers

    /**
     * Constructor for Cycling athlete
     * @param name Player's name
     * @param matches Races participated
     * @param distance Distance covered in km
     */
    CyclingStats(String name, int matches, int distance) {
        super(name, matches);   // Call parent constructor
        this.distance = distance;
    }

    /**
     * Display cycling-specific statistics
     * Calls parent's display() and adds cycling data
     */
    void showCyclingStats() {
        display();              // Call inherited method
        System.out.println("Distance: " + distance + " km");
    }
}

/**
 * PlayerTest Driver Class
 * Demonstrates inheritance with different sports players
 */
public class PlayerTest {
    public static void main(String[] args) {
        System.out.println("=== PLAYER STATISTICS SYSTEM ===");
        System.out.println();

        // Create Football player - inherits PlayerStats
        FootballStats f = new FootballStats("Ronaldo", 50, 30);
        System.out.println("--- Football Player ---");
        f.showFootballStats();
        System.out.println();

        // Create Cricket player - inherits PlayerStats
        CricketStats c = new CricketStats("Kohli", 100, 5000);
        System.out.println("--- Cricket Player ---");
        c.showCricketStats();
        System.out.println();

        // Create Cycling athlete - inherits PlayerStats
        CyclingStats cy = new CyclingStats("John", 20, 800);
        System.out.println("--- Cycling Athlete ---");
        cy.showCyclingStats();
    }
}
```

---

## Summary of Inheritance Concepts

| Concept | Example | Benefit |
|---------|---------|----------|
| **Single Inheritance** | Doctor extends Employee | Code reuse for single parent-child relationship |
| **Inherited Methods** | `showId()` used by all employee types | Avoid code duplication |
| **Extended Functionality** | Child classes add specialized methods | Organize related functionality |
| **Constructor Chaining** | `super()` calls parent constructor | Initialize parent properties |
| **Protected Access** | Child classes access parent members | Secure but flexible data access |

---

**End of File**
