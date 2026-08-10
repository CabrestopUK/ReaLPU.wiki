To build the project, you need dependencies:
* g++
* make (there is another way; however, this is easier to just have)
* standard std library headers

_Note: this project was built using a great windows c++/c environment w64devkit; check it out [here](https://github.com/skeeto/w64devkit)_

***
## compile (easy)
`make`

Yes, it really is that simple; just type "make" into the directory the code is in, and my (sloppy) makefile will do all the heavy lifting.

`make clean` to remove all the waste object files

`make check` to build with extra compiler flags `-Wall -Wextra -Wshadow -Werror`

***
## compile (more difficult)
1. `g++ -c main.cpp -o main.o`
	
2. `g++ -c type-utils.cpp -o type-utils.o`
	
3. `g++ -c account-utils.cpp -o account-utils.o` 
	
4. `g++ main.o account-utils.o type-utils.o -o main` 