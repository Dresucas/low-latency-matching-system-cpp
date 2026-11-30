# Everything that is needed to be known to build this application

assuming knowledge of C++ syntax and basics is known.

## 1. Build and Headers

- ### CMake and Ninja Build workflow
- ### Header Files and #pragma once
- ### Forward Declarations

## 2. Templates and Modern Types

- ### Function and Class templates
- ### Scoped enums and underlying types
- ### Compile time check with `static_assert`
- ### non-owning views: `std::span` and `std::string_view'
- ### Unions

## 3. RAII and Ownership

- ### RAII and `std::unique_ptr`
- ### Move semantics and deleting copy/move

---

# 1.1 CMake

to compile a single C file, we use the <b>gcc compiler</b> via the cmd: <br>

### gcc {flag} -o hello hello.c

(can use `-O3` as a flag to optimize the code (O3 is the highest level of optimization))

(-o specifies that we want the compilation process to create the hello.exe object from the hello.c source.)

## In case of Multiple code files in the same exe (using gcc)

### gcc {flags} -o EXE_NAME main.c another.c

or we can compile each of the files individually and then use those compiled files together while creating the binary.
eg:

### `gcc -c main.c` <br>

### `gcc -c another.c`<br>

### `gcc -o exe_name main.o another.o`<br>

this is not feasible in case of a codebase with a lot of files. thus we use the auomation tool : **MAKE**<br>
![alt text](image-1.png)<br>
example of a complex Make File<br>
![alt text](image-2.png)

## The C in CMake stands for Cross-Platform

![alt text](image-3.png)
