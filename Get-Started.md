# Installing the Library
Currently, JARY is provided as an ELF64 shared module and must be compiled from the source code. Users must then load the `libjary.so` binary dynamically to use the module. The signature of all exposed functionality are all written in the `jary.h` header file within the `include/jary/` directory of the project source code. 

## Requirements
Compiling the shared module requires a couple of packages to be installed on your GNU/Linux system:
* CMake >= 3.22
* gcc >= 13.3
* sqlite3 >= 3.4


## Get the source
The source code can be downloaded from the repo using git:
```sh
git clone https://github.com/CTRLRLTY/JARY.git
```
Then switch to the `latest` branch:
```sh
cd JARY
git switch latest
```
## Compiling the library
Configure the `cmake` project into a `build` folder as a **release** build: 
```sh
cmake -DCMAKE_BUILD_TYPE=Release -S . -B ./build
```
Other options that can effect the build process can be checked by using the `-LH` flag on the build directory:
```sh
cmake -LH ./build/
```
Reconfigure the build directory to include other options. Finally compile the shared module and install it:
```sh
cmake --build ./build --target=jary
cmake --install ./build --component=jary
```
