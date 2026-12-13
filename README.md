# Programming with C and C++

A collection of small C programming exercises, with a handful of C++ examples, covering language fundamentals and data handling.

## What is in this repository

The programs are independent examples rather than one application. The `c_program/` directory contains exercises on:

| Topic | Examples |
|---|---|
| Console I/O and control flow | `io.c`, `switch.c`, `while.c`, `nestedloop.c` |
| Functions and recursion | `func.c`, `func4.c`, `recursion.c`, `callbyref.c` |
| Arrays and algorithms | `array.c`, `2darray2.c`, `sorting.c`, `dsa1.c` |
| Strings and pointers | `string.c`, `string2.c`, `pointers.c`, `arraypointer.c` |
| Structures and unions | `struct.c`, `structfunc.c`, `union.c` |
| File handling | `filehandling.c`, `filehandling2.c`, `fh5.c`, `fh6.c` |
| Small interactive/math exercises | `area.c`, `calculator.c`, `fibonacci.c`, `atm.c` |

There is no shared application entry point or build system. Compile and run one source file at a time. Some files are incomplete or depend on compiler extensions or platform-specific headers, so not every example will build on every system.

## Build and run one example

Install a C compiler such as GCC or Clang. From the repository root, build the `dsa1.c` array-printing example:

```sh
gcc c_program/dsa1.c -o dsa1
./dsa1
```

On Windows with MinGW:

```powershell
gcc c_program/dsa1.c -o dsa1.exe
.\dsa1.exe
```

For a C++ example, use a C++ compiler such as `g++` and compile its `.cpp` file separately.

Do not compile every source file into one executable: the examples are separate programs and many define their own entry point.

## Repository layout

```text
.
├── README.md
└── c_program/
    ├── *.c       # C exercises
    ├── *.cpp     # C++ examples
    ├── *.dat     # Data used by some file-handling examples
    └── *.exe     # Checked-in Windows binaries
```

## Limitations

- There is no shared test suite, CI workflow, or release/deployment process.
- Some examples use non-standard or unsafe C constructs, legacy compiler extensions, or Windows-only headers.
- `httplb.c` is an unfinished socket-programming fragment, not a working load balancer.
- Some file-handling examples expect data files in the current working directory.
- No license file is present in this repository.
