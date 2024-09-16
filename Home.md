
## Basics of compilation

* Recognize, read, write, [[compile]], and run 
	* a [[minimal C++ program]]
	* [[Hello world in C++]]

## Version control with git

After editing a file
```bash
$ git add filename
$ git commit -m "Human-readable message"
$ git push
```

To exclude a file from version control, list it in `.gitignore`
```
hello
```
## Literals

* Recognize, read, and write instances of
	* integer literals
		* `1`
	* floating point literals
		* `3.14`
	* boolean literals
		* `true`
		* `false`
	* character literals
		* `'H'`
		* `'e'`
		* `'7'`
	* string literals
		* `"Hello"`
		* `"\n"`
		* `"H"`
		* `"1"`

## I/O

* Recognize, read, and write code that  
	* [[prints a message to the standard output stream]], where the contents of the message are
		* a string, integer, floating point, or character literal
		* a variable
		* two or more of the above
	* [[reads user input from the standard input stream]] into a variable


## Variables

* Recognize, read, and write code that
	* [[declares and initializes a mutable variable]] of value type

## Sequential collection

* Recognize, read, and write code that
	* creates an empty mutable sequential collection ([[vector]])
	* appends an item to the end of a mutable sequential collection
	* uses a `for`-each loop to iterate over each element in a sequential collection


## Control flow

* Recognize, read, and write code that uses 
	* a `for` loop that iterates from $i$ to $j$ with increment $\pm k$
	* a `for`-each loop that iterates over each element in a collection
	* a `while` loop and user input to
		* iterate until an accumulator variable reaches a specified threshold
		* add user-provided values into a sequential collection


## Functions

* Recognize, read, and write code that
	* declares and implements a basic function with arguments and a non-void return type
	* calls a basic function with arguments
	* stores the result of a function call in a variable

