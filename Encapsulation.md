# Encapsulation

Encapsulation is one of the four fundamental pillars of object‑oriented programming (alongside abstraction, inheritance, and polymorphism). At its core, encapsulation is the bundling of data (attributes) and the methods (functions) that operate on that data into a single unit, typically a class. More importantly, it controls access to that data, exposing only what is necessary (via public methods) and hiding the internal representation (via private or protected members).

Imagine a class that represent a bank account:

```cpp
class BankAccount {
private:
	double balance;
public:
	BankAccount(double initialBalance)
		: balance{initialBalance}
	{
		If (initialBalance < 0)
			Throw std::invalid_argument(“...”);
		}
…
	}
…
int main(){
	try {
	      BankAccount acct(100.0);
	      acct.deposit(50.0);
	      std::cout << “...”<< acct.getbalance()<<”\n”;
	      acct.withdrawn(30.0);
	      std::cout<<”...”<<acct.getBalance()<<”\n”;
…
}
return 0;
```

Diagram:

```txt
+------------------+
|  BankAccount     |
|------------------|
| - balance: double|   ← private data
|------------------|
| +deposit()       |   ← public method
| +getBalance()    |   ← public method
+------------------+
```

**Relevant Resources:**
* GeeksForGeeks – Encapsulation in OOP
https://www.geeksforgeeks.org/encapsulation-in-cpp/
* TutorialsPoint – OOP Concepts
https://www.tutorialspoint.com/cplusplus/cpp_encapsulation.htm

**Reference:**
* “Object-Oriented Programming in C++” by Robert Lafore – Chapters on Classes and Data Hiding.
