# Polymorphism

Polymorphism is the ability of different classes to respond to the same function call in their own way. In simpler terms, it means one interface can be used for different data types or objects—allowing the same method name (like draw() or speak()) to behave differently depending on the object calling it.
Polymorphism is considered one of the pillars of OOP alongside encapsulation and inheritance because it promotes flexibility and reusability. It lets developers write generic code that can work with objects of different types, reducing duplication and making it easier to extend systems without modifying existing code. 

There are two primary types of polymorphism in OOP:

Compile-time (**Static**) Polymorphism: Obtained through method overloading or operator overloading. The method that will be invoked is determined at compile time.

Run-time (**Dynamic**) Polymorphism: Method overriding allows a subclass to offer a particular implementation of a method declared in its superclass. The method that will be invoked is determined at runtime.

**Here's a basic example that shows dynamic polymorphism using virtual functions in C++:**

```cpp
#include <iostream>
using namespace std;

class Animal {
public:
    virtual void speak() {
        cout << "Animal speaks" << endl;
    }
};

class Dog : public Animal {
public:
    void speak() override {
        cout << "Dog barks" << endl;
    }
};

class Cat : public Animal {
public:
    void speak() override {
        cout << "Cat meows" << endl;
    }
};

int main() {
    Animal* a1 = new Dog();
    Animal* a2 = new Cat();

    a1->speak(); // Outputs: Dog barks
    a2->speak(); // Outputs: Cat meows

    delete a1;
    delete a2;

    return 0;
}
```
In this example, the base class Animal defines the speak function, which is then overridden by the derived classes Dog and Cat. The appropriate method is invoked at runtime based on the actual object type.

**External Resources:**

For further reading and tutorials on polymorphism:
* [Polymorphism in C++ - GeeksforGeeks](https://www.geeksforgeeks.org/cpp-polymorphism/)
* [Polymorphism in C++ - W3Schools](https://www.w3schools.com/cpp/cpp_polymorphism.asp)
* [Polymorphism (Computer Science) - Wikipedia](https://en.wikipedia.org/wiki/Polymorphism_(computer_science))