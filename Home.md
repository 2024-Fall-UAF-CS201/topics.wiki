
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
		* `auto list = std::vector<int>{};`
	* appends an item to the end of a mutable sequential collection
		* `list.push_back(17);`
	* uses a `for`-each loop to iterate over each element in a sequential collection
		* `for (auto item : list) { /* do something with item */ }`

## Control flow

* Recognize, read, and write code that uses 
	* a `for` loop that iterates from $i$ to $j$ with increment $\pm k$
		* `for (auto index = int{i}; index < j; index += k) { /* */ }`
	* a `for`-each loop that iterates over each element in a collection
		* `for (auto item : list) { /* do something with item */ }`
	* a `while` loop and user input to
		* iterate until an accumulator variable reaches a specified threshold
		* add user-provided values into a sequential collection

```c++
auto user_input = int{0};
auto accumulator = int{0};
auto threshold = int{100};

while (accumulator < threshold) {

	cin >> user_input;

	accumulator += user_input;
}
```

Use cin as argument

```c++
while (cin >> user_input) {   // Type Ctrl+D to terminate loop

}
```

## Functions

* Recognize, read, and write code that
	* declares and implements a basic function with arguments and a non-void return type
	* calls a basic function with arguments
	* stores the result of a function call in a variable

```c++
int add_three_numbers(int x, int y, int z) {

	return x + y + z;
}

string greeting(string first_name) {
	return "Hello, " + first_name;
}

int main() {

	auto result = add_three_numbers(17, 100, 3);

	auto g = greeting("John");
}
```
