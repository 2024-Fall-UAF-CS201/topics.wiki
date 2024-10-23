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
* `auto x = int{0};`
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
* `++`, both pre-increment (++x) and post-increment (x++)
* `--`, both pre-decrement (--x) and post-decrement (x--)

# Headers

You should understand, be able to explain, and be able to write statements to include relevant headers in C+=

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
  - The use of a while loop to access certain elements of a vector by index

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