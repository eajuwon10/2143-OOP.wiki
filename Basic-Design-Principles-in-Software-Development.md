# Basic Design Principles in Software Development

**DRY(Don't Repeat Yourself)**

DRY(Don't Repeat Yourself) is a programming approach that emphasizes reducing code duplication by centralizing logic such that each piece of knowledge or behavior appears only once.

**KISS(Keep it Simple, Stupid)**

KISS (Keep it Simple, Stupid) is a design approach that encourages developers to build code that is as basic and direct as possible, minimizing extraneous complexities. It is critical for maintainable code since simple code is easier to comprehend, debug, test, and update, particularly by developers who are not original authors.
Oversimplifying code, on the other hand, might be harmful if necessary structure or flexibility are ignored. For example, disregarding design patterns or abstractions in a large system can result in repetitive code, poor scalability, or rigid designs that are difficult to adapt in the future. Simplicity should never be at the expense of clarity or long-term adaptability.

**Introduction to SOLID**

**Single Responsibility Principle (SRP):**

A Child should only have one reason to change, which means it should handle a single job or duty.

**Example in C++**
  
```cpp
class Invoice {
public:
    void calculateTotal() {
        // Calculation logic
    }
};

class InvoicePrinter {
public:
    void printInvoice(const Invoice& invoice) {
        // Print logic
    }
};
```

**Open-Closed Principle (OCP):**

Software entities should be extensible but not modifiable, allowing for new behavior while preserving old code.
Why SOLID matters: The SOLID principles encourage clean, modular, and scalable architecture, which is critical in large codebases to reduce errors, improve collaboration, and make future modifications safer and easier to manage.

**Example in C++ using polymorphism:**

```cpp
class Shape {
public:
    virtual double area() const = 0;
};

class Circle : public Shape {
public:
    double area() const override {
        return 3.14 * radius * radius;
    }
private:
    double radius = 5;
};
```

Diagram: SOLID Principles (Composition view)

```txt
+------------------+
| High-Level Module|
+--------+---------+
         |
         v
+------------------+
|  Abstraction     |
+--------+---------+
         ^
         |
+--------+---------+
| Low-Level Module |
+------------------+
```

**Resources and References**
* SOLID Principles in C++ – GeeksforGeeks
* Refactoring Guru
* Clean Code by Robert C. Martin
* Design Patterns by the Gang of Four