# Assigment2
#Basic Forks and C Style Development

##Description:

This project is about some basic concepts in os using C programming and linux commands.
it demonstrates how to create processes , manage running processes , compile C programs , and link multiple files together.
##Features:

Creating process using fork().
Getting PID using getpid().
Running processes in the background.
Managing processes using linux commands.
Linking multiple C source files (Linker).
Checking shared libraries using ldd (Loader).
Compiling programs using makefile.
##Requirements: To run this project , we need:

Ubuntu Linux.
GCC compiler.
Terminal.
##Installation: 1- make sure that GCC and Make are installed on Ubuntu. can install them using this commands :

sudo apt install gcc
sudo apt update
sudo apt install build-essential 2- open the project dir in the terminal.
##Usage: -> To compile all programs , run :

make -> To run the programs , use their executable names :
./ex1_process_creation
./ex5_output_program
./ex6_simple_program -> To remove the generated executable files , run :
make clean
##Programs:

###1-Process Creation :

The first program demonstrates how to create a new process using fork().
it checks the return value to detemine whether the code is running in the parent process or the child process.
it uses getpid() to display the PID. ###2-Process Management : -> This part demonstrates how to manage processes using linux commands. -> Some of the commands used are :
sleep : Runs a process for a specific amount of time.
jobs : Displays background jobs.
ps : Displays running Processes.
kill : Terminates a process.
kill -STOP : Pauses a process.
kill -CONT : Resumes a paused process. ###3-Linking Multiple C files :
this example contains 2 c files . the first file defines a function called hello() , while the second file calls that functions.
Both files are compiled and linked together to create one executable program. ###4-Shared Libraries :
The final program demonstrates how to compile and run a simple c program.
The ldd command is used to dispaly the shared libraries required by the executable.
These libraries help program use functions provided by the system.
##MakeFile:

The makefile is used to compile all the c programs automatically instead of writing separate GCC commands every time.
it provides a clean target to remove the generated excutable files.
##License:

This project is distributed under the MIT License. See the license file for more info.
