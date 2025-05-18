# Composition & Aggregation

Composition is a "has-a" connection in which one object completely owns another. If the parent is destroyed, so are the components.
Aggregation is a "has-a" relationship, but with shared ownership, allowing the child to exist independently of the parent.
Composition implies a stronger form of ownership than aggregation.

**Differences from Inheritance**

● Composition and Aggregation imply a “has-a” relationship.
For example: A Car has an Engine (composition); a Team has Players(aggregation)
● Inheritance implies an “is-a” relationship For example: A Dog is a Animal.
So, inheritance models identity and common behavior, whereas composition/aggregation models functionality and part-whole relationship.

**Composition in C++**

```cpp
#include <iostream>
using namespace std;

class Heart {
public:
    Heart() {
        cout << "Heart created.\n";
    }
    ~Heart() {
        cout << "Heart destroyed.\n";
    }
};

class Person {
private:
    Heart heart; // Composition: heart is part of Person
public:
    Person() {
        cout << "Person created.\n";
    }
    ~Person() {
        cout << "Person destroyed.\n";
    }
};

int main() {
    Person p; // Heart will be created and destroyed with Person
    return 0;
}
```

**Aggregation in C++**

```cpp
#include <iostream>
using namespace std;

class Player {
public:
    string name;
    Player(string n) : name(n) {}
};

class Team {
private:
    Player* player; // Aggregation: player exists independently
public:
    Team(Player* p) : player(p) {}
    void showPlayer() {
        cout << "Team has player: " << player->name << endl;
    }
};

int main() {
    Player p1("Alice");
    Team t(&p1);
    t.showPlayer(); // Player exists even after team is destroyed
    return 0;
}
```

UML Diagram

```txt
          +----------------+           +----------------+
          |     Team       |<>-------->|    Player      |
          +----------------+Aggregation+----------------+
          | - name         |           | - name         |
          +----------------+           +----------------+

          +----------------+           +----------------+
          |    Person      |*--------->|     Heart      |
          +----------------+Composition+----------------+
          | - name         |           | - rate         |
          +----------------+           +----------------+
```
 
**External Resources and References**
* GeeksForGeeks: Composition vs Aggregation
* Programiz: C++ OOP Concepts
* "The C++ Programming Language" – Bjarne Stroustrup