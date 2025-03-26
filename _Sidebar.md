# Instance Variables are defined inside the class but outside any method. they are unique to each object of the class and each object get its own copy of instance variables.
Example from the class Car code:
private:
    string brand; //Instance variable(seperate for each object)
    int year;

## Member variable exist for each instance of the class. Instance variables and member variables are the same unless we specifically refer to static class variables.

### Class variables(static variables) are defined once and persist throughout execution.the memory for static variables is allocated once, at the program startup.
Example from the class Car code:
private:
    string brand; 
    int year;
    static int totalCars; //Static class variable
public:
    ...
      totalCars++; //Increment count of total cars
    ...
    static void displayTotalCars(){ //Static method can access only static variables
        cout << "Total Cars: " << totalCars << endl;
    }
};
//Define static variable outside class
int Car::totalCars = 0;
int main(){
    ...
    Car::displayTotalCars(); //Call static method
Image:
[
](https://images.app.goo.gl/ws6YrwRLpXtgde3y7)  

External Resources:
C++ Classes and Objects - GeeksforGeeks
C++ Static Members - GeeksforGeeks

References:
Bjarne Stroustrup, The C++ Programming Language.
E. Balagurusamy, Object-Oriented Programming with C++.

