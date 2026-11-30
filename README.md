# Basic Forks and C Style Development

## Description:
- This project is about some basic concepts in OS using C programming and Linux commands.
- It demonstrates how to create processes, manage running processes, compile C programs, and link multiple files together.

## Features:
- Creating processes using fork().
- Getting PID using getpid().
- Running processes in the background.
- Managing processes using Linux commands.
- Linking multiple C source files (Linker).
- Checking shared libraries using ldd (Loader).
- Compiling programs using Makefile.

## Requirements:
To run this project, we need:
- Ubuntu Linux.
- GCC compiler.
- Terminal.

## Installation:
1- Make sure that GCC and Make are installed on Ubuntu.
   Can install them using these commands:
  - sudo apt update
  - sudo apt install gcc
  - sudo apt install build-essential

2- Open the project directory in the terminal.

## Usage:
-> To compile all programs, run:
  - make

-> To run the programs, use their executable names:
  - ./process_connection
  - ./output_program
  - ./simple_program

-> To remove the generated executable files, run:
  - make clean

## Programs:

### 1- Process Creation:
- The first program demonstrates how to create a new process using fork().
- It checks the return value to determine whether the code is running in the parent process or the child process.
- It uses getpid() to display the PID.

### 2- Process Management:
-> This part demonstrates how to manage processes using Linux commands.

-> Some of the commands used are:
  - sleep: Runs a process for a specific amount of time.
  - jobs: Displays background jobs.
  - ps: Displays running processes.
  - kill: Terminates a process.
  - kill -STOP: Pauses a process.
  - kill -CONT: Resumes a paused process.

### 3- Linking Multiple C Files:
- This example contains 2 C files. The first file defines a function called hello(), while the second file calls that function.
- Both files are compiled and linked together to create one executable program.

### 4- Shared Libraries:
- The final program demonstrates how to compile and run a simple C program.
- The ldd command is used to display the shared libraries required by the executable.
- These libraries help programs use functions provided by the system.

## Makefile:
- The Makefile is used to compile all the C programs automatically instead of writing separate GCC commands every time.
- It provides a clean target to remove the generated executable files.

## License:
- This project is distributed under the MIT License. See the LICENSE file for more info.
