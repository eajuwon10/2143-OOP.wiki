# Abstraction

Abstraction in object-oriented programming (OOP) is the concept of concealing complex implementation details and displaying only the most important properties of an object to the user.
Real world analogy: When driving a car, you use the steering wheel and pedals without needing to understand the engine or transmission- abstraction hides the complexity so you can focus on driving. 

**Key Concepts:**

* Focus on what an object accomplishes rather than how it does it.
* Achieved in programming by using abstract classes, interfaces, and access modifiers.
* Supports code that is clearer, modular, and easier to maintain.

**Code Example (C++):**

```cpp
class Shape {
public:
    virtual double getArea() = 0; // Pure virtual function (abstract)
};

class Circle : public Shape {
    double radius;
public:
    Circle(double r) : radius(r) {}
    double getArea() override {
        return 3.14 * radius * radius;
    }
};
```
Here, Shape defines what every shape must do (provide an area), but each subclass decides how.

**External Resources:**
* GeeksforGeeks – Abstraction in OOP
* Programiz Tutorial on Abstraction in C++

**Reference:**
* "Object-Oriented Software Engineering" by Ivar Jacobson – Covers abstraction in modeling and design.