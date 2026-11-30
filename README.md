# os-assignment2

Operating Systems (CSE233) - Assignment 2: process creation with `fork()`, background processes, and the roles of the linker and loader in C.

## Description

This repository contains small C programs and a Makefile that demonstrate:

- Creating a process with `fork()` (`process_creation.c`)
- Linking two source files together (`file1.c`, `file2.c`)
- Inspecting dynamic libraries loaded at run time with `ldd` (`simple_program.c`)

The written explanations (each example, the linker, the loader, and the process-management commands) are in `answers.txt`.

## Requirements

- Linux (or GitHub Codespaces)
- `gcc` and `make`

## Installation

```bash
git clone https://github.com/yomna-0/os-assignment2.git
cd os-assignment2
```

## Usage

Build all programs:

```bash
make
```

Run all programs:

```bash
make run
```

Or run them one by one:

```bash
./process_creation
./output_program
./simple_program
ldd simple_program
```

Remove the compiled files:

```bash
make clean
```

## Project structure

| File | Description |
|------|-------------|
| `process_creation.c` | Exercise 1: `fork()` example |
| `file1.c`, `file2.c` | Exercise 5: linker example |
| `simple_program.c` | Exercise 6: loader example (`ldd`) |
| `Makefile` | Builds and runs the examples |
| `answers.txt` | Explanations and answers |

## Screenshots

Screenshots of compiling and running the programs are in the `screenshots/` folder.

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file.