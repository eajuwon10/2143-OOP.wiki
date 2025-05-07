# Inheritance

Inheritance is a fundamental concept in Object-Oriented Programming (OOP) that allows one class (called a subclass or derived class) to inherit the properties and behaviors (attributes and methods) of another class (called a superclass or base class).

Key Terms:
Base Class (Superclass): The class whose features are inherited.
Derived Class (Subclass): The class that inherits from the base class.
Access Specifiers: public, protected, and private define how base class members are accessed in the derived class.

**Example in C++**

```cpp
class Animal {
public:
    void speak() {
        cout << "Animal sound" << endl;
    }
};

class Dog : public Animal {
public:
    void bark() {
        cout << "Woof!" << endl;
    }
};

// Usage
Dog d;
d.speak();  // Inherited from Animal
d.bark();   // Defined in Dog
```

UML Diagram Illustration

```txt
      Animal
     +-------+
     |speak()|
     +-------+
         ▲
         |
        Dog
     +-------+
     |bark() |
     +-------+
```

The different types of Inheritance are:
- Single Inheritance: One subclass inherits from one superclass.
- Multiple Inheritance (C++ only): A subclass inherits from multiple superclasses.
- Multilevel Inheritance: A class inherits from a derived class.
- Hierarchical Inheritance: Multiple subclasses inherit from one superclass.

**External Resources**
* C++ Inheritance - GeeksforGeeks
* C++ Inheritance - TutorialsPoint
* [YouTube Video - Inheritance in OOP](https://www.youtube.com/watch?v=8bZh5LMaSmE)