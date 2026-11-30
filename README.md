
# Basic Forks and C Style Development

## Description

- This project covers basic Operating System concepts using C programming and Linux commands.
- It demonstrates process creation, process management, compiling C programs, linking multiple source files, and inspecting shared libraries.

## Features

- Creating processes using `fork()`.
- Getting process IDs using `getpid()`.
- Running processes in the background.
- Managing processes using Linux commands.
- Linking multiple C source files.
- Inspecting shared libraries using `ldd`.
- Compiling C programs using GCC.

## Requirements

To run this project, the following are required:

- Ubuntu Linux.
- GCC compiler.
- Make.

## Installation

1. Update the package list:

   ```bash
   sudo apt update
   ```

2. Install GCC and Make:

   ```bash
   sudo apt install build-essential
   ```

3. Open the project directory in the terminal.

## Usage

To compile all programs, run:

```bash
make
```

To run the programs:

```bash
./process_connection
./output_program
./simple_program
```

To remove generated executable files:

```bash
make clean
```

## Programs

### 1. Process Creation

- Demonstrates creating a new process using `fork()`.
- Checks the return value of `fork()` to distinguish between the parent and child processes.
- Uses `getpid()` to display process IDs.

### 2. Process Management

This section demonstrates managing processes using Linux commands:

- `sleep`: Runs a process for a specified duration.
- `jobs`: Displays background jobs.
- `ps`: Displays running processes.
- `kill`: Terminates a process.
- `kill -STOP`: Pauses a process.
- `kill -CONT`: Resumes a paused process.

### 3. Linking Multiple C Files

- Contains two C source files.
- `file1.c` defines a function called `hello()`.
- `file2.c` calls the `hello()` function.
- Both files are compiled and linked into a single executable.

### 4. Loader and Shared Libraries

- Demonstrates compiling and running a simple C program.
- Uses `ldd` to display the shared libraries required by the executable.
- These libraries provide functions used by the program.

## Makefile

- Compiles the C programs automatically using Make.
- Avoids writing separate GCC commands for every program.
- Includes a `clean` target to remove generated executable files.

## Screenshots

Screenshots demonstrate the compilation and execution of the different lab examples.

## License

This project is licensed under the MIT License.
