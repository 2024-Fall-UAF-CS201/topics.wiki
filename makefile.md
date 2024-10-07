Sample `makefile`:

```makefile
all: hw
	./hw

hw: hw.c++
	g++ -std=c++17 -o hw hw.c++

clean:
	rm -f hw

.PHONY: clean all

```
