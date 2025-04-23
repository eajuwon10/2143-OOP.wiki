# Classes and Objects

In OOP, classes and objects are foundational concepts. A class is defined as a blueprint or template fro cresting objects. It defines the set of properties(attributes) and behaviors(methods) that the objects created from the class will have. It doesn't represent a specific object; it's more like a design for creating objects.   

An object is an instance of a class that can store data and execute functions.

**Example code:**

```cpp
#include <iostream>
using namespace std;
//Define class
class Car {
private:
    string brand;
    int year;
public:
    //Constructor
    Car(string b, int y){
       brand = b;
       year = y;
    }
    //Display car details
    void displayInfo(){
       cout << "Brand: " << brand << ", Year: " << year << endl;
    }
};
int main(){
    //Creating objects of the class
    Car car1("Toyota", 2022);
    Car car2("Ford", 2020);
    //Calling method
    car1.displayinfo();
    car2.displayinfo();

    return 0;
}
```

Output:

```
Brand: Toyota, Year: 2022
Brand: Ford, Year: 2020
```

Here's a simple diagram explaining how classes and objects work: 

```txt
          +----------+
          |   Car.   |
          +----------+
          | - brand  |
          | - year   |
          +----------+
          | + displayinfo()  |
          +----------+
               |
    ------------------------
     |                    |
+---------+       +-------------+
| Car1    |       | Car2        |
| Toyota  |       | Ford        |
| 2022    |       | 2020        |
+---------+       +-------------+
```

**External resources:**
* C++ Classes and Objects - GeeksforGeeks
* Official C++ Documentation - Classes

**Reference:**
* E. Balagurusamy, Object-Oriented Programming with C++.