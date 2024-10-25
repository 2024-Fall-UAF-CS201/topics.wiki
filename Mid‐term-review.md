The mid-term exam will be an in-class pencil-and-paper exam. Here is a selection of concepts and skills to prepare for the mid-term exam:

# Coding basics in C++

You should be able to write and explain every part of the following programs:
  * The [[minimal C++ program]]
  * [[Hello world in C++]]

# Compilation using g++

* You should be able to provide the full g++ command needed to [[compile]] a C++ program into a named executable using the C++17 standard
* You should be able to describe what each part of this command means and does

# Types

You should be able to provide a list of the most important types that we regularly use, and describe what each type represents:

## Primitive types

* bool
* char
* int
* double

You should be able to recognize, produce, and describe literal values for each of the above primitive types

## More complex types
  
* std::string
* std::[[vector]]


# Variables

You should understand and be able to produce and describe how variables are declared and defined, including the difference between

* `int x;`
* `auto x = 0;`
* `auto x = int{0.0};`
* `auto x = int(0.0);`
* `auto x = static_cast<int>(0.0);`

# Operators

You should understand and be able to explain and use basic operators over primitive types, including

* `+`
* `-`
* `*`
* `/`
* `%`
* `+=`
* `-=`
* `*=`
* `/=`
* `%=`

# Headers

You should understand, be able to explain, and be able to write statements to include relevant headers in C++

* Global headers (using <>) vs local headers (using "")
* List and use common headers including
  - `<string>`
  - `<vector>`
  - `<iostream>`

# Standard streams

You should understand and be able to explain the concepts of 

* Standard output stream (and its relationship with `std::cout`)
* Standard input stream (and its relationship with `std::cin`)
* Standard error stream (and its relationship with `std::cerr`)


# Loops

* You should be able to read, explain the parts of, and effectively and correctly use
  - Traditional `for` loops
  - Ranged `for`-each loops
  - `while` loops
* You should understand the difference between these different types of loops
* You should be able to explain use when and why it might be better to use one of these types of loops instead of the other
* You should be able to understand, read, and write nested loops
* You should be able to use `std::cin` as the condition of a loop and be able to explain how and why this works 

# Conditionals

You should be able to read, explain the parts of, and effectively and correctly use
* `if` statements, including those with and without
* `else if`
* `else`

# Functions

* You should be able to identify, name, and describe the four parts of every function
  - Function name
  - Function return type
  - Function parameter list
  - Function body
* You should be able to write a simple function that returns a value
* You should be able to call simple functions, including those that take no parameters and those that take parameters

# Vectors

* You should have a basic understanding of and be able to demonstrate use of
  - Initializing an empty vector
  - Initializing a vector with initial values
  - Getting the size of a vector
  - Accessing a particular element of a vector by its index
  - The concept of zero-based indexing
  - The use of a for-each loop to access every element of a vector
  - How to add elements to a vector
  - The use of a traditional for loop to access certain elements of a vector by index


# Strings

* You should have a basic understanding of and be able to demonstrate use of
  - Initializing an empty string
  - Initializing a string with an initial value
  - Accessing a particular element of a string by its index
  - The use of `+` to concatenate strings

# Combining all of the above

You should be able to combine all of the above concepts and be able to explain and write programs and functions that utilize them all in concert. 

For example, you should be able to
* write a function that accepts a vector of numbers as its parameter and returns the largest (or smallest) number in the vector
* write a program that accepts user input from standard input and tells the user whether there are any neighboring duplicate values

# Errors

You should understand and be able to explain, identify, describe, debug, and fix various types of errors, including
* Syntax errors
* Logic errors



# More details

## Basics

What language are we using?

C++

### How to compile a C++ program from the terminal

```bash
g++ -std=c++17 -o program file.c++
```

* g++ is the compiler
* -std=c++17 sets the version of C++
* -o program sets the name of the output executable being created
* file.c++ file being compiled

### How to compile a C++ program from the terminal with more than one C++ file

```bash
g++ -std=c++17 -c fileA.c++   # Will create fileA.o, the binary representation of that C++ file
g++ -std=c++17 -c fileB.c++   # Will create fileB.o, the binary representation of that C++ file
g++ -std=c++17 -c fileC.c++   # Will create fileC.o, the binary representation of that C++ file
g++ -o program fileA.o fileB.o fileC.o  # Links the files together along with any needed system object files (for example, the code for <iostream>)
```

## Types

* int `1`
* char `'1'`
* double `1.0` 
* bool `true`
* std::string `"1"`
* std::vector

For each of these, you should know what it is and be able to describe it, and identify and provide examples of primitives


## Operations

* `+`
* `-`
* `*`
* `/`
* `%`  # Remainder after integer division 

Check if a number is even 
```c++
if (x % 2 == 0) {
  // number is even
} else {
  // number is odd
}
```

Check if number is odd
```c++
if (x % 2 != 0) {
  // number is odd
}
```


## Loops

### `for` loops

```c++
for (int j=0; j < 3000; j += 1) {

}
```

Print 100 through 1, but not 17

```c++
for (int j{100}; j > 0; j -= 1) {

   if (j == 17) {
     continue; // skips rest of loop body and restarts at next value
   }

   // rest of loop body
   cout << j << "\n";
}
```

### `while` loops

Read user input using while loop:

```c++
while (cin >> myInputVariable) {

}
```


A loop that runs forever, unless x = 12

```c++
while (x != 12) {

}
```

An infinite loop

```c++
while (true) {

   if (someCondition) {
     break; // exits the loop
   }

}
```


### `for`-each loops

```c++
for (auto entry : myVector) {

}
```

### Nested loops

```c++
int x{100};

for (int k{0}; k < 10; k += 2) {
   for (int j{17}; j > 10; j -= 1) {
      x += 1;
   }
}

cout << x << "\n";
```

## Functions and return

4 parts of every function

1. name
2. return type
3. parameter list (may be empty)
4. body

Write a function to check if a number is odd
```c++
bool isOdd(int x) {
   return x % 2 != 0;
}
```

Identify the four parts of the above function
1. isOdd
2. bool
3. (int x)
4. everything between the curly braces `{ return x % 2 != 0; }`


### Return

The `return` keyword means "give this value to whoever called this function"

```c++
int main() {
  auto result = isOdd(5);  // The value returned by isOdd is given back to main and stored in result 
}
```
### Return vs printing

What does printing a value do?

```c++
   cout << "Hello world\n"; // sends this string to the standard output stream
```

* Outputs that value to wherever you printed it, presumably the standard output stream of the terminal

Write a function that returns true if a number is greater than 17 and odd, or returns true if the number is 6

```c++
bool myCoolFunction(int x, std::ostream & out) {
   if (x > 17 and x % 2 != 0) {
      out << "This is the droid you were looking for\n";
      return true;
   } else if (x == 6) {
      out << "Six is the loveliest number\n";
      return true;
   } else {
      out << "I guess " << x << " isn't the number you were looking for\n";
      return false;
   }
}

void otherFunction() {
   auto result = myCoolFunction(101, std::cout);
   // result stores the value returned by myCoolFunction
}
```

## std::vector

Write code that reads integers from the user, stores them in a vector, then prints each item in reverse order

```c++
auto items = std::vector<int>{};
int item;

while (cin >> item) {
   
  items.push_back(item);

}

// Print in order
for (auto item : items) {
   cout << item << "\n";
}

// Print in normal order using a for loop
for (int j{0}; j < items.size(); j += 1) {
   cout << items.at(j) << "\n";
}

// Print in reverse order
// Think this through
```

## Include

```c++
#include <vector>
#include "foo.h"
```

## Headers

Explain why is it important to use #pragma once in headers?
```c++
# pragma once

// Some code here
```
