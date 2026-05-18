# Java Polymorphism Lab

**Student Name:** Raksit sah  
**Course:** BSc (Hons) Computing  
**Level:** 4 Semester 2

---

# Polymorphism Lab Projects

Polymorphism is a core Object-Oriented Programming concept that allows objects to take multiple forms. This lab demonstrates two important polymorphic patterns: **Method Overriding** and **Interface Implementation**.

## 1) Firm Vacation (Method Overriding)

### Concept

This program demonstrates **method overriding**, where different employee types override the base `getVacationDays()` method to provide different behaviors. Despite having the same reference type (`Employee`), each object executes its own version of the method.

**Key Points:**
- Polymorphism allows same method name with different implementations
- Base class `Employee` defines the default behavior
- Each subclass overrides `getVacationDays()` with appropriate vacation days
- Objects are treated as `Employee` type but behave according to their actual class

### Code

```java
/**
 * Employee Class - Base class for all employees
 * Demonstrates polymorphic method overriding
 */
class Employee {
    private String name;        // Employee name

    /**
     * Constructor to initialize employee
     * @param name Employee name
     */
    Employee(String name) {
        this.name = name;
    }

    /**
     * Get vacation days - default implementation (can be overridden)
     * @return Number of vacation days
     */
    int getVacationDays() {
        return 10;  // Base employee gets 10 days
    }

    /**
     * Display employee's vacation information
     * Uses polymorphism to call appropriate getVacationDays() method
     */
    void display() {
        System.out.println(name + " gets " + getVacationDays() + " vacation days");
    }
}

/**
 * Manager Class - Extends Employee
 * Overrides getVacationDays() with higher vacation days
 */
class Manager extends Employee {

    /**
     * Constructor for Manager
     * @param name Manager name
     */
    Manager(String name) {
        super(name);
    }

    /**
     * Override method - Managers get more vacation days
     * @return 30 vacation days for managers
     */
    @Override
    int getVacationDays() {
        return 30;  // Managers get premium vacation
    }
}

/**
 * Developer Class - Extends Employee
 * Overrides getVacationDays() with moderate vacation days
 */
class Developer extends Employee {

    /**
     * Constructor for Developer
     * @param name Developer name
     */
    Developer(String name) {
        super(name);
    }

    /**
     * Override method - Developers get standard vacation days
     * @return 20 vacation days for developers
     */
    @Override
    int getVacationDays() {
        return 20;  // Developers get standard vacation
    }
}

/**
 * Intern Class - Extends Employee
 * Overrides getVacationDays() with minimal vacation days
 */
class Intern extends Employee {

    /**
     * Constructor for Intern
     * @param name Intern name
     */
    Intern(String name) {
        super(name);
    }

    /**
     * Override method - Interns get limited vacation days
     * @return 5 vacation days for interns
     */
    @Override
    int getVacationDays() {
        return 5;   // Interns get minimal vacation
    }
}

/**
 * FirmTest Driver Class
 * Demonstrates polymorphism with Employee objects
 */
public class FirmTest {
    public static void main(String[] args) {
        // Polymorphism: Different objects, same reference type (Employee)
        // Each will call its own overridden getVacationDays() method
        Employee e1 = new Manager("Ram");
        Employee e2 = new Developer("Shyam");
        Employee e3 = new Intern("Hari");

        // Display vacation days for each employee
        // Shows polymorphic behavior - same method, different results
        e1.display();
        e2.display();
        e3.display();
    }
}
```

---

## 2) Encryptable Interface (Interface Implementation)

### Concept

This program demonstrates **interface polymorphism**, where different classes implement the same interface but provide different encryption methods. The interface acts as a contract that enforces implementation of specific methods.

**Key Points:**
- Interface `Encryptable` defines a contract with `encrypt()` and `decrypt()` methods
- Multiple classes implement the interface with different algorithms
- Objects can be treated with the interface reference type
- Each class provides its own unique encryption strategy

### Code

```java
/**
 * Encryptable Interface
 * Contract that defines encryption and decryption methods
 */
interface Encryptable {
    /**
     * Encrypt the data
     */
    void encrypt();

    /**
     * Decrypt the data
     */
    void decrypt();
}
```

```java
/**
 * Secret Class - Implements Encryptable
 * Uses simple suffix encryption method
 */
class Secret implements Encryptable {
    private String text;        // Text to encrypt/decrypt

    /**
     * Constructor to initialize secret text
     * @param text Secret message
     */
    Secret(String text) {
        this.text = text;
    }

    /**
     * Encrypt by appending numeric code
     * Simple encryption: appends "123" to text
     */
    @Override
    public void encrypt() {
        text = text + "123";     // Add suffix for "encryption"
        System.out.println("Encrypted Secret: " + text);
    }

    /**
     * Decrypt by removing numeric code
     * Reverses encryption by removing the appended "123"
     */
    @Override
    public void decrypt() {
        text = text.replace("123", "");  // Remove suffix
        System.out.println("Decrypted Secret: " + text);
    }
}
```

```java
/**
 * Password Class - Implements Encryptable
 * Uses string reversal encryption method
 */
class Password implements Encryptable {
    private String pass;        // Password to encrypt/decrypt

    /**
     * Constructor to initialize password
     * @param pass Password string
     */
    Password(String pass) {
        this.pass = pass;
    }

    /**
     * Encrypt by reversing the password string
     * Uses StringBuilder to reverse the string
     */
    @Override
    public void encrypt() {
        // Reverse the string using StringBuilder
        pass = new StringBuilder(pass).reverse().toString();
        System.out.println("Encrypted Password: " + pass);
    }

    /**
     * Decrypt by reversing again
     * Reversal is symmetric - reversing twice returns original
     */
    @Override
    public void decrypt() {
        // Reverse again to get original password
        pass = new StringBuilder(pass).reverse().toString();
        System.out.println("Decrypted Password: " + pass);
    }
}
```

```java
/**
 * EncryptTest Driver Class
 * Demonstrates interface polymorphism with different encryption implementations
 */
public class EncryptTest {
    public static void main(String[] args) {
        // Interface reference can point to any implementing class
        Encryptable obj;

        System.out.println("=== SECRET ENCRYPTION ===");
        // Create Secret object and assign to interface reference
        obj = new Secret("hello");
        obj.encrypt();          // Calls Secret's encrypt method
        obj.decrypt();          // Calls Secret's decrypt method

        System.out.println();

        System.out.println("=== PASSWORD ENCRYPTION ===");
        // Create Password object and assign to interface reference
        obj = new Password("mypassword");
        obj.encrypt();          // Calls Password's encrypt method
        obj.decrypt();          // Calls Password's decrypt method
    }
}
```

---

## Summary of Polymorphism Concepts

| Concept | Example | Benefit |
|---------|---------|----------|
| **Method Overriding** | Employee subclasses override `getVacationDays()` | Flexibility in behavior based on object type |
| **Interface Implementation** | Secret and Password implement `Encryptable` | Different classes can be treated uniformly |
| **Polymorphic Reference** | `Employee e = new Manager()` | Code flexibility and extensibility |

---

**End of File**
```

---
