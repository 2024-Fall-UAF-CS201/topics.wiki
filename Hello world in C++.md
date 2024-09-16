This file is `hello.c++`

```c++
#include <iostream>

int main() {

	std::cout << "Hello, world" << "\n";

	return 0;
}
```

Next we compile the program

```bash
$ g++ -std=c++17 -o hello hello.c++
```

This creates a file called `hello`

Next we run the program:
```bash
$ ./hello
```

Let's see what needs to be checked in to git

```bash
$ git status

$ git add hello.c++
$ git commit -m "Wrote hello world in C++"
$ git push
```
