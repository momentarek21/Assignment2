# Assignment2
# CSE233 — Assignment 2: Basic Forks and C Style Development

Lab 5 (Process Management) implemented as a small C project demonstrating process creation, process control, linking, and loading in Linux.

## About the Lab

This project covers two main topics:

- **Process Management:** Creating child processes using `fork()` and controlling processes through Linux commands.
- **Linking and Loading:** Understanding how C source files are compiled, linked, and loaded into memory.

## What This Project Demonstrates

- Creating parent and child processes using `fork()`.
- Identifying processes using `getpid()`.
- Managing background processes using `jobs`, `ps`, and `kill`.
- Suspending and resuming processes using `SIGSTOP` and `SIGCONT`.
- Linking multiple C source files.
- Inspecting shared libraries using `ldd`.

## Requirements

- Linux environment.
- GCC compiler.
- Make utility.

## Project Structure

```text
Assignment2/
├── process_creation.c
├── file1.c
├── file2.c
├── simple_program.c
├── Makefile
├── README.md
└── answers.txt
```

## Source Code

### 1. process_creation.c

Creates a child process using `fork()`.

```c
#include <stdio.h>
#include <unistd.h>

int main() {
    pid_t pid = fork();

    if (pid == 0) {
        printf("This is the child process. PID: %d\n", getpid());
    }
    else if (pid > 0) {
        printf("This is the parent process. PID: %d\n", getpid());
    }
    else {
        printf("Fork failed.\n");
    }

    return 0;
}
```

### 2. file1.c

Defines the `hello()` function.

```c
#include <stdio.h>

void hello() {
    printf("Hello from modified file1!\n");
}
```

### 3. file2.c

Calls the function defined in `file1.c`.

```c
void hello();

int main() {
    hello();
    return 0;
}
```

### 4. simple_program.c

A simple program used to inspect shared libraries.

```c
#include <stdio.h>

int main() {
    printf("This is a simple program.\n");
    return 0;
}
```

## Makefile

The Makefile automates compilation and execution.

```makefile
CC = gcc
TARGETS = process_creation output_program simple_program

all: $(TARGETS)

process_creation: process_creation.c
	$(CC) process_creation.c -o process_creation

output_program: file1.c file2.c
	$(CC) file1.c file2.c -o output_program

simple_program: simple_program.c
	$(CC) simple_program.c -o simple_program

run: all
	./process_creation
	./output_program
	./simple_program
	ldd simple_program

clean:
	rm -f $(TARGETS)
```

## The Six Exercises

| Exercise | Description |
|---|---|
| 1 | Creating processes using `fork()`. |
| 2 | Starting background processes using `sleep 300 &`. |
| 3 | Finding and terminating processes using `ps` and `kill`. |
| 4 | Suspending and resuming processes using `kill -STOP` and `kill -CONT`. |
| 5 | Linking `file1.c` and `file2.c` into one executable. |
| 6 | Inspecting shared libraries using `ldd`. |

## Linker and Loader

**Linker:** Combines program components and resolves function references between source files.

**Loader:** Loads the executable and its required shared libraries into memory.

The command below displays shared library dependencies:

```bash
ldd simple_program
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

Remove executable files:

```bash
make clean
```

## Written Answers and Screenshots

- `answers.txt` contains explanations and answers for the lab exercises.
- `screenshots/` contains screenshots demonstrating compilation, execution, and process management commands.

## Conclusion

This project provides practical experience with Linux process management, C programming, linking, loading, and automated compilation.




