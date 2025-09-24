# C++ Coding Reference

---

## Elements & Syntax

- **`#include <iostream>`**: Includes the standard input/output stream library.
- **`using namespace std;`**: Allows usage of standard library names without the `std::` prefix.
- **`int main()`**: Entry point of a C++ program.
- **`cout` / `cin`**: Output/input streams for console I/O.
- **`return 0;`**: Indicates successful program termination.

```cpp
#include <iostream>
using namespace std;

int main() {
    cout << "Hello, World!" << endl;
    return 0;
}
```

---

## Variables & Data Types

- **`int`**: Integer type.
- **`double`**: Floating-point type.
- **`char`**: Character type.
- **`bool`**: Boolean type.
- **`string`**: String type (requires `#include <string>`).

```cpp
int age = 20;
double gpa = 3.75;
char grade = 'A';
bool isStudent = true;
string name = "Alice";
```

---

## Control Structures

- **If-Else Statement**

```cpp
if (age > 18) {
    cout << "Adult";
} else {
    cout << "Minor";
}
```

- **Switch Statement**

```cpp
switch (grade) {
    case 'A': cout << "Excellent"; break;
    case 'B': cout << "Good"; break;
    default: cout << "Keep trying!";
}
```

- **Loops**

```cpp
for (int i = 0; i < 5; i++) {
    cout << i << endl;
}

int i = 0;
while (i < 5) {
    cout << i << endl;
    i++;
}

do {
    cout << i << endl;
    i--;
} while (i > 0);
```

---

## Functions

- **Function Declaration and Definition**

```cpp
int add(int a, int b) {
    return a + b;
}

int main() {
    cout << add(2, 3);
}
```

---

## Arrays & Vectors

- **Array**

```cpp
int numbers[3] = {1, 2, 3};
cout << numbers[0];
```

- **Vector (dynamic array, requires `#include <vector>`)**

```cpp
#include <vector>
vector<int> nums = {1, 2, 3};
nums.push_back(4);
cout << nums[3];
```

---

## Classes & Objects

```cpp
class Car {
public:
    string brand;
    int year;
    void honk() {
        cout << "Beep!" << endl;
    }
};

int main() {
    Car myCar;
    myCar.brand = "Toyota";
    myCar.year = 2020;
    myCar.honk();
}
```

---

## Pointers & References

```cpp
int x = 10;
int* ptr = &x; // Pointer to x
cout << *ptr;  // Dereference pointer

int& ref = x;  // Reference to x
ref = 20;
```

---

## Advanced Features

- **Templates**

```cpp
template <typename T>
T add(T a, T b) {
    return a + b;
}
```

- **STL Containers**

```cpp
#include <map>
map<string, int> ages;
ages["Alice"] = 20;
```

- **Smart Pointers (C++11 and later)**

```cpp
#include <memory>
unique_ptr<int> p1 = make_unique<int>(10);
shared_ptr<int> p2 = make_shared<int>(20);
```

---

## Comments

```cpp
// This is a single-line comment

/*
This is a
multi-line comment
*/
```

---

## Input/Output

```cpp
cout << "Enter your name: ";
string name;
cin >> name;
cout << "Hello, " << name << endl;
```

---

## File I/O

```cpp
#include <fstream>
ofstream fout("output.txt");
fout << "Hello, file!";
fout.close();

ifstream fin("output.txt");
string line;
getline(fin, line);
cout << line;
fin.close();
```

---

## Error Handling

```cpp
try {
    throw runtime_error("An error occurred");
} catch (exception& e) {
    cout << e.what();
}
```

---

## Meaning of C++ Code

---

- **`#include <...>`**: Imports a library.
- **`using namespace std;`**: Avoids prefixing with `std::`.
- **`int main()`**: Program entry point.
- **`cout` / `cin`**: Output/input streams.
- **`return 0;`**: Successful exit.
- **`class`**: Defines a class (object blueprint).
- **`public` / `private`**: Access specifiers.
- **`template <typename T>`**: Generic programming.
- **`vector`, `map`**: STL containers.
- **`unique_ptr`, `shared_ptr`**: Smart pointers for memory management.
- **`try` / `catch`**: Exception handling.
- **`ofstream` / `ifstream`**: File output/input streams.
- **`*` / `&`**: Pointer and reference operators.

---

# Studying C++

---

## Tips for Learning C++

- **Start with the Basics:**
  Understand C++ syntax, data types, variables, and basic input/output.
- **Practice Control Structures:**
  Write programs using if-else, switch, loops (for, while, do-while).
- **Work with Functions:**
  Learn to declare, define, and call functions. Practice passing arguments by value and by reference.
- **Understand Object-Oriented Programming:**
  Study classes, objects, inheritance, encapsulation, and polymorphism.
- **Explore Standard Library:**
  Use STL containers like `vector`, `map`, and algorithms.
- **Experiment with Advanced Features:**
  Try templates, exception handling, smart pointers, and C++20 modules if your compiler supports them.
- **Read and Write Code Regularly:**
  The best way to learn is by doing. Solve problems and build small projects.
- **Debug and Analyze:**
  Use debugging tools and read error messages carefully to improve your code.
- **Refer to Documentation:**
  Use resources like [cplusplus.com](https://cplusplus.com/) and [cppreference.com](https://en.cppreference.com/).

---

## Example Study Plan

1. **Week 1:**

   - Variables, data types, operators, basic I/O
   - Simple programs (Hello World, calculator)
2. **Week 2:**

   - Control structures (if, switch, loops)
   - Practice with small logic problems
3. **Week 3:**

   - Functions and arrays
   - Modularize code and solve array problems
4. **Week 4:**

   - Pointers and references
   - Dynamic memory allocation
5. **Week 5:**

   - Classes and objects
   - Constructors, destructors, member functions
6. **Week 6:**

   - Inheritance, polymorphism
   - Practice with OOP concepts
7. **Week 7:**

   - STL containers and algorithms
   - File I/O
8. **Week 8+:**

   - Templates, exception handling, smart pointers
   - Explore modules and advanced C++ features

---

## Helpful Resources

- [C++ Reference](https://en.cppreference.com/)
- [Cplusplus.com](https://cplusplus.com/)
- [LearnCpp.com](https://www.learncpp.com/)
- [GeeksforGeeks C++](https://www.geeksforgeeks.org/c-plus-plus/)

---

## Modules (C++20 Feature)

- **Modules** provide a modern alternative to header files, improving compile times and encapsulation.
- A module is defined with the `module` keyword and imported with `import`.

### Example: Creating and Using a Module

**math.ixx** (module interface file)

```cpp
export module math;

export int add(int a, int b) {
    return a + b;
}

export int multiply(int a, int b) {
    return a * b;
}
```

**main.cpp**

```cpp
import math;
#include <iostream>
using namespace std;

int main() {
    cout << "2 + 3 = " << add(2, 3) << endl;
    cout << "4 * 5 = " << multiply(4, 5) << endl;
    return 0;
}
```

### Meaning of Module Code

- **`export module math;`**: Declares a module named `math`.
- **`export int add(int a, int b)`**: Exports the `add` function from the module.
- **`import math;`**: Imports the `math` module for use in another file.
- Modules help avoid issues like multiple inclusion and speed up compilation.

---
