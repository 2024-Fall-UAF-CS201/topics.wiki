
# Vector

## Create an empty vector 

### of integers

```c++
#include <vector>

using std::vector;

int main() {

	auto empty_list = vector<int>{};

	return 0;
}
```

### of strings

```c++
#include <string>
#include <vector>

using std::string;
using std::vector;

int main() {

	auto empty_list = vector<string>{};

	return 0;
}
```


## Add to vector

```c++
#include <iostream>
#include <vector>

using std::cin;
using std::vector;

int main() {

	auto list = vector<int>{};

	list.push_back(13);
	list.push_back(17);
	list.push_back(-10500);

	auto user_input = int{0};

	cout << "Please enter some integers: "
	while (cin >> user_input) {

		list.push_back(user_input);
	
	}

	cout << "There are " << list.size() << " items in the vector\n";

	cout << "The values are \n";
	for (auto item : list) {

		cout << item << "\n";

	}

	return 0;
}
```