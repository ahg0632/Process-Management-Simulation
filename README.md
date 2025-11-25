# Process Management Simulation

Assignment to simulate a process manager that manages the state of a process

## Description

This simulation was created to understand how a process manager changes the state of a process using mutexes to ensure a thread can modify a state at a time

## Setup

**Requirements:**

- IDE of choice
- C++ compiler
- C++ plugins (Optional)

*MinGW Installer: [mingw](https://www.msys2.org/)*

*VSCode C++: [docs](https://code.visualstudio.com/docs/languages/cpp)*

### Run

- Navigate active directory in console to the respective file path from the files in the repo. Ex.`~/myFile`
- Run the following commmand to compile

```bash
//For g++
g++ main.cpp -o main

//For gcc
gcc main.cpp -o main

//To compile multiple cpp files (versions given)
g++ *.cpp -o main
gcc *.cpp -o main
```

- Run the following command to run the file

```bash
./main

//Another option
main.exe

//main is synonymous with what you named the output file to be after the -o flag
```

### VScode Run Option

- press `F5` to run with debugging by default or `Ctrl+F5` to run without debugging
- If different keybinds look for the ribbon at the top and look for `Run` and look at the dropdown for the run commands
- Select `Run Without Debugging` or `Start Debugging`

### Terminate

- Focus on the terminal window in the IDE
- Press the following keystrokes `Ctrl+c` to terminate the program
