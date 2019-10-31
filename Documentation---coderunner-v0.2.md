# Getting Started
You can install CodeRunner by running
```bash
pip install coderunner
```

# Methods
The CodeRunner Class provides the following methods
## Run()
Use `Run` for initializing your program variables.
All the arguments of the `Run()` are briefly described below
- **program_name**
The Program Name is the path of source code to run.
- **language**
Specify the Programming language as a string, currently supported languages are : 
  1. C (gcc 7.2.0)
  2. C++ (g++ 7.2.0)
  3. Java (OpenJDK 8)
  4. Python (3.6.0)
- **Output**
The path to the expected output file.
- **Input**
The path to the standard input file (the input you want to give to the program).

**Note** : In a _Java_ program the class name should always be `Main`.

## getStatus()
Use this to submit the Program Files to the Judge0's Server.

getStatus() returns the following : 

## getError()
Returns any kind of error which occurred during program execution.
## getStandardOutput()
Returns the Standard Output of your program if everything works fine.
## getTime()
Returns the program execution time.
## getMemory()
Returns the memory consumed by your program