# Key Features of Python Programming — 8 Marks

## Introduction — 1 Mark

Python is a high-level, interpreted, general-purpose programming language known for its simple syntax and readability. It is widely used in software development because it supports rapid development, multiple programming approaches, and a rich collection of libraries.

## Key Features of Python

1. Simple and Easy to Learn

- Python has a simple and readable syntax similar to the English language.
    
- It reduces programming complexity and makes code easier to understand and maintain.
    

2. Interpreted Language

- Python code is executed by the Python interpreter.
    
- It supports interactive execution and makes testing and debugging easier.
    

3. High-Level Language

- Python provides high-level abstractions, allowing programmers to focus on problem-solving rather than low-level hardware details.
    
- Memory management is handled automatically in ordinary Python programming.
    

4. Dynamically Typed

- Python does not require the programmer to explicitly declare a variable's data type.
    
- The type is determined at runtime.
    

Example:

```
x = 10x = "Hello"
```

Here, `x` can refer to an integer and later to a string.

5. Object-Oriented Programming

- Python supports classes, objects, inheritance, and encapsulation.
    
- It helps developers organize code into reusable and manageable components.
    

6. Cross-Platform Compatibility

- Python programs can run on different operating systems, such as Windows, Linux, and macOS, with little or no modification when the required environment is available.

7. Extensive Libraries and Modules

- Python provides a large standard library and many third-party packages.
    
- These support tasks such as file handling, networking, web development, data analysis, and automation.
    

8. Supports Multiple Programming Paradigms

- Python supports procedural, object-oriented, and functional programming.
    
- This flexibility allows developers to choose an approach suitable for the problem.
    

## Applications of Python

Python's features make it useful for:

- Web development
    
- Artificial intelligence and machine learning
    
- Data science and analysis
    
- Automation and scripting
    
- Software testing and prototyping
    

## Conclusion — 1 Mark

Thus, Python is widely used in software development because of its simple syntax, interpreted execution, dynamic typing, cross-platform compatibility, object-oriented support, and extensive libraries, which help developers build applications efficiently.

# Explain the steps involved in writing and executing a Python program. What is the role of the Python interpreter and IDLE? (8 Marks)

## 1. Introduction

Python is a high-level, interpreted programming language used to develop various software applications. A Python program is written using Python syntax and executed by the Python interpreter, which processes the code and produces the output.

## 2. Steps Involved in Writing and Executing a Python Program

1. Install Python

Download and install Python from the official website, [python.org](https://www.python.org/). The installation includes the Python interpreter and usually IDLE.

2. Open a Code Editor or IDLE

Open IDLE (Integrated Development and Learning Environment) or another text editor to write the Python program.

3. Write the Program

Write the instructions using correct Python syntax. For example:

```
a = 10b = 20sum = a + bprint("Sum =", sum)
```

4. Save the Program

Save the program with the `.py` extension, such as `addition.py`. Saving the program allows it to be executed again later.

5. Execute the Program

Run the program using IDLE's Run Module option (F5) or execute it from the command line using:

```
python addition.py
```

6. Interpret and Process the Code

The Python interpreter processes the source code, checks for syntax errors, and executes the instructions. If an error occurs, it displays an error message.

7. Display the Output

The result is displayed on the screen. For the above program, the output is:

```
Sum = 30
```

8. Debug and Modify the Program

If the program produces an error or an incorrect result, identify the problem, correct the code, save it, and run it again.

## 3. Role of the Python Interpreter

The Python interpreter is software that processes and executes Python instructions.

Its main functions are:

1. Code Processing: Processes the Python source code for execution.
    
2. Error Detection: Identifies syntax errors and reports them to the programmer.
    
3. Execution: Executes program instructions and performs the specified operations.
    
4. Output Generation: Produces the required result based on the program instructions.
    

## 4. Role of IDLE

IDLE (Integrated Development and Learning Environment) is a development environment provided with Python installations. It makes writing, testing, and executing Python programs easier, especially for beginners.

Its main functions are:

1. Code Editor: Provides an editor for writing and modifying Python programs.
    
2. Interactive Shell: Allows Python statements to be executed one at a time.
    
3. Program Execution: Runs saved Python programs using the Run Module option.
    
4. Syntax Highlighting: Uses different colours to distinguish keywords, strings, and other code elements.
    
5. Debugging Support: Provides tools to execute code step by step and inspect program behaviour.
    

## 5. Difference Between Python Interpreter and IDLE

|Python Interpreter|IDLE|
|---|---|
|Processes and executes Python code.|Provides an environment to write, test, and run code.|
|Can be used through the command line or other tools.|Provides a code editor and interactive shell.|
|Reports errors encountered during execution.|Helps display errors and supports debugging.|
|Performs the actual interpretation and execution.|Makes interaction with the interpreter easier.|

## 6. Conclusion

Writing and executing a Python program involves writing, saving, running, testing, and correcting the code. The Python interpreter executes the instructions, while IDLE provides a convenient environment for developing and testing Python programs.



# What are variables in Python? How are they declared and used? Explain with examples. (8 Marks)

## 1. Introduction

A variable in Python is a name used to refer to a value or object stored in memory. Variables are used to store data such as numbers, strings, and Boolean values so that they can be accessed and manipulated during program execution.

## 2. Declaration of Variables in Python

In Python, variables are created automatically when a value is assigned to them using the assignment operator (`=`). Unlike some other programming languages, Python does not require explicit variable declaration or specification of the data type.

Syntax:

```
variable_name = value
```

Example:

```
age = 18name = "Rahul"price = 99.50
```

Here, `age`, `name`, and `price` are variable names that refer to integer, string, and floating-point values, respectively.

## 3. Rules for Naming Variables

The following rules must be followed when naming Python variables:

1. Letters and Underscores: A variable name can contain letters, digits, and underscores.
    
2. Starting Character: A variable name must begin with a letter or an underscore, not a digit.
    
3. No Spaces: Spaces are not allowed in variable names. Use underscores to separate words.
    
4. Case-Sensitive: Variable names are case-sensitive; for example, `age` and `Age` are different.
    
5. Keywords Not Allowed: Python keywords, such as `if`, `for`, and `class`, cannot be used as variable names.
    

Examples:

```
student_name = "Amit"  # Validage2 = 20              # Valid_marks = 85            # Valid# Invalid examples:# 2age = 20# student name = "Amit"
```

## 4. How Variables Are Used in Python

Variables can be used in several ways:

1. Storing Values

Variables store values for later use.

```
age = 18
```

Here, the value `18` is assigned to `age`.

2. Performing Calculations

Variables can be used in mathematical operations.

```
a = 10b = 20sum = a + bprint(sum)
```

Output:

```
30
```

3. Updating Values

The value associated with a variable can be changed during program execution.

```
x = 10x = 25print(x)
```

Output:

```
25
```

4. Storing Different Data Types

Python variables can refer to values of different data types.

```
x = 100x = "Python"print(x)
```

Output:

```
Python
```

This demonstrates dynamic typing, where a variable can refer to values of different types at different times.

5. Assigning Multiple Variables

Python allows multiple variables to be assigned values in a single statement.

```
a, b, c = 10, 20, 30print(a, b, c)
```

Output:

```
10 20 30
```

## 5. Types of Values Stored in Variables

|Data type|Example|Description|
|---|---|---|
|Integer (`int`)|`age = 18`|Stores whole numbers.|
|Float (`float`)|`price = 99.5`|Stores decimal numbers.|
|String (`str`)|`name = "Rahul"`|Stores text.|
|Boolean (`bool`)|`is_valid = True`|Stores `True` or `False`.|

## 6. Conclusion

Variables are essential in Python because they allow programs to store, access, modify, and process data. Python uses assignment-based variable creation and dynamic typing, making variables simple and flexible to use.



# Explain the concept of command-line arguments in Python. How are they accessed using the `sys` module? (8 Marks)

## 1. Introduction

Command-line arguments are values passed to a Python program when it is executed from the command line or terminal. They allow users to provide input to a program without modifying its source code.

Python provides the `sys` module, particularly `sys.argv`, to access command-line arguments.

## 2. Concept of Command-Line Arguments

Command-line arguments are supplied after the Python script name when executing a program in the terminal.

Syntax:

```
python program.py arg1 arg2
```

Here, `program.py` is the Python file, while `arg1` and `arg2` are command-line arguments passed to the program.

Example:

```
python addition.py 10 20
```

In this example, `10` and `20` are the arguments passed to `addition.py`.

## 3. Accessing Arguments Using the `sys` Module

The `sys` module provides access to variables and functions used by the Python interpreter. Its `sys.argv` attribute stores the command-line arguments in a list of strings.

Important points about `sys.argv`:

1. Import the Module: Use `import sys` to access the module.
    
2. Access the List: Use `sys.argv` to retrieve the arguments.
    
3. Script Name: `sys.argv[0]` contains the script name or path used to execute it.
    
4. First Argument: `sys.argv[1]` contains the first argument supplied after the script name.
    
5. Remaining Arguments: `sys.argv[2]`, `sys.argv[3]`, and so on, contain subsequent arguments.
    
6. String Values: All command-line arguments are initially stored as strings, so numeric arguments must be converted before performing arithmetic.
    

## 4. Example Program

Consider the following program saved as `addition.py`:

```
import sysa = int(sys.argv[1])b = int(sys.argv[2])result = a + bprint("Sum =", result)
```

Execution in the terminal:

```
python addition.py 10 20
```

Output:

```
Sum = 30
```

Explanation:

- `import sys` imports the `sys` module.
    
- `sys.argv[1]` accesses the first argument, `"10"`.
    
- `sys.argv[2]` accesses the second argument, `"20"`.
    
- `int()` converts the string values into integers.
    
- The program adds the two numbers and displays the result.
    

## 5. Example of `sys.argv`

Suppose the following command is executed:

```
python test.py Hello 25
```

The contents of `sys.argv` are conceptually represented as follows:

|Index|Value|Meaning|
|---|---|---|
|`sys.argv[0]`|`"test.py"`|Script name|
|`sys.argv[1]`|`"Hello"`|First argument|
|`sys.argv[2]`|`"25"`|Second argument|

The total number of entries can be obtained using `len(sys.argv)`. In this example, it returns `3`, because the list includes the script name and two arguments.

## 6. Advantages of Command-Line Arguments

1. Flexibility: Different input values can be supplied without changing the program code.
    
2. Automation: Programs can be executed easily through scripts and automated tasks.
    
3. Efficiency: Arguments allow programs to run directly with the required input.
    
4. Reusability: The same program can process different values on different executions.
    

## 7. Conclusion

Command-line arguments provide a convenient way to pass input to Python programs during execution. The `sys.argv` list from the `sys` module allows programs to access these arguments by index, while functions such as `int()` can convert them into the required data types.


# Differentiate between `if`, `if...else`, and `if...elif...else` statements in Python. Provide examples for each. (8 Marks)

## 1. Introduction

Conditional statements in Python are used to make decisions based on whether a condition is `True` or `False`. The `if`, `if...else`, and `if...elif...else` statements allow a program to execute different blocks of code depending on the conditions.

## 2. `if` Statement

The `if` statement executes a block of code only when the specified condition is true. If the condition is false, the block is skipped.

Syntax:

```
if condition:    statements
```

Example:

```
age = 20if age >= 18:    print("Eligible to vote")
```

Output:

```
Eligible to vote
```

Explanation: Since `age` is 20 and the condition `age >= 18` is true, the message is displayed.

## 3. `if...else` Statement

The `if...else` statement is used when there are two possible outcomes. The `if` block executes when the condition is true; otherwise, the `else` block executes.

Syntax:

```
if condition:    statements1else:    statements2
```

Example:

```
number = 7if number % 2 == 0:    print("Even number")else:    print("Odd number")
```

Output:

```
Odd number
```

Explanation: The number 7 is not divisible by 2 without a remainder. Therefore, the condition is false, and the `else` block executes.

## 4. `if...elif...else` Statement

The `if...elif...else` statement is used to check multiple conditions. Python checks the conditions in order and executes the first block whose condition is true. If none of the conditions is true, the `else` block executes.

Syntax:

```
if condition1:    statements1elif condition2:    statements2else:    statements3
```

Example:

```
marks = 75if marks >= 90:    print("Grade A")elif marks >= 60:    print("Grade B")else:    print("Grade C")
```

Output:

```
Grade B
```

Explanation: The first condition (`marks >= 90`) is false, while the second condition (`marks >= 60`) is true. Therefore, the program displays `Grade B`.

## 5. Difference Between the Three Statements

|Basis|`if`|`if...else`|`if...elif...else`|
|---|---|---|---|
|Purpose|Executes code when a condition is true.|Selects between two alternatives.|Selects among multiple alternatives.|
|Conditions|Checks one condition.|Checks one condition.|Checks multiple conditions.|
|Else block|Not required.|Required for the two-way structure.|Used as the final default block; optional in Python.|
|Execution|Executes the `if` block if true.|Executes either the `if` or `else` block.|Executes the first matching block.|
|Usage|Checking a single condition.|Making a two-way decision.|Making decisions among several choices.|

## 6. Conclusion

The `if` statement is used for single-condition decisions, `if...else` for two-way decisions, and `if...elif...else` for multiple-condition decisions. These statements control the flow of a Python program based on specified conditions.


# Write a Python program using a `for` loop and an `else` clause. Explain how the `else` suite works with loops. (8 Marks)

## 1. Introduction

In Python, the `for` loop is used to iterate over a sequence of elements, such as a list, string, or range of numbers. The `else` clause can be used with a loop to execute a block of code when the loop completes normally, without being terminated by a `break` statement.

## 2. Syntax of a `for...else` Loop

```
for variable in sequence:    statementselse:    statements
```

- `for` repeats the loop for each element in the sequence.
    
- `else` executes after the loop finishes normally.
    
- Indentation defines the body of both the loop and the `else` suite.
    

## 3. Python Program Using a `for` Loop and `else` Clause

```
for i in range(1, 6):    print(i)else:    print("Loop completed successfully")
```

Output:

```
1
2
3
4
5
Loop completed successfully
```

Explanation:

1. The `range(1, 6)` function generates numbers from 1 to 5.
    
2. The `for` loop assigns each number to the variable `i`.
    
3. The `print(i)` statement displays each number.
    
4. After all iterations are completed, the loop terminates normally.
    
5. The `else` suite executes and displays `"Loop completed successfully"`.
    

## 4. How the `else` Suite Works with Loops

The `else` suite behaves differently depending on how the loop terminates.

1. Normal Completion

When a loop finishes all its iterations without encountering a `break` statement, the `else` suite executes.

```
for i in range(3):    print(i)else:    print("Finished")
```

Output:

```
0
1
2
Finished
```

2. Termination Using `break`

If a `break` statement terminates the loop, the `else` suite is skipped.

```
for i in range(5):    if i == 3:        break    print(i)else:    print("Finished")
```

Output:

```
0
1
2
```

Here, the loop stops when `i` becomes 3, so the `else` suite does not execute.

3. Empty Sequence

If the sequence contains no elements, the loop body does not execute, but the `else` suite executes because the loop was not terminated by `break`.

```
for i in []:    print(i)else:    print("No elements found")
```

Output:

```
No elements found
```

## 5. Important Points

1. The `else` clause is optional in a `for` loop.
    
2. The `else` suite executes when the loop completes normally.
    
3. The `else` suite is skipped when the loop terminates through `break`.
    
4. The `continue` statement does not prevent the `else` suite from executing if the loop eventually finishes normally.
    
5. The loop's `else` clause is useful in searching and checking whether a condition was met.
    

## 6. Conclusion

The `for...else` construct provides a way to execute additional statements after a loop completes. Its key feature is that the `else` suite executes only when the loop finishes without being terminated by `break`, making it useful for searching and validation tasks.


# Write a Python program using a `while` loop and an `else` clause. Explain how the `else` suite works with loops. (8 Marks)

## 1. Introduction

A `while` loop in Python repeatedly executes a block of statements as long as a specified condition is true. The `else` clause can be used with a `while` loop to execute a block of statements when the loop terminates normally without being interrupted by a `break` statement.

## 2. Syntax of a `while...else` Loop

```
while condition:    statementselse:    statements
```

- `while` checks the condition before each iteration.
    
- Loop body executes as long as the condition remains true.
    
- `else` suite executes when the loop terminates normally.
    
- Indentation defines the loop body and the `else` suite.
    

## 3. Python Program Using a `while` Loop and `else` Clause

```
i = 1while i <= 5:    print(i)    i = i + 1else:    print("Loop completed successfully")
```

Output:

```
1
2
3
4
5
Loop completed successfully
```

Explanation:

1. The variable `i` is initialized to `1`.
    
2. The `while` loop checks whether `i <= 5`.
    
3. If the condition is true, the current value of `i` is displayed.
    
4. The statement `i = i + 1` increases the value of `i` by one.
    
5. When `i` becomes `6`, the condition becomes false and the loop terminates normally.
    
6. The `else` suite executes and displays `"Loop completed successfully"`.
    

## 4. How the `else` Suite Works with Loops

1. Normal Termination

When the loop condition becomes false, the loop terminates normally and the `else` suite executes.

```
i = 1while i <= 3:    print(i)    i += 1else:    print("Finished")
```

Output:

```
1
2
3
Finished
```

2. Termination Using `break`

If a `break` statement terminates the loop, the `else` suite is skipped.

```
i = 1while i <= 5:    if i == 3:        break    print(i)    i += 1else:    print("Finished")
```

Output:

```
1
2
```

Here, the loop stops when `i` becomes `3`. Therefore, the `else` suite does not execute.

3. Use of `continue`

The `continue` statement skips the remaining statements in the current iteration and proceeds to the next iteration. If the loop eventually terminates normally, the `else` suite executes.

```
i = 0while i < 3:    i += 1    if i == 2:        continue    print(i)else:    print("Finished")
```

Output:

```
1
3
Finished
```

## 5. Important Points

1. The `else` clause is optional in a `while` loop.
    
2. It executes when the loop terminates normally because its condition becomes false.
    
3. It is not executed when the loop is terminated by `break`.
    
4. The `continue` statement does not prevent the `else` suite from executing if the loop eventually terminates normally.
    
5. The `while...else` construct is useful in searching, checking conditions, and validating results.
    

## 6. Conclusion

The `while...else` construct allows Python to execute additional statements after a loop finishes. The main point to remember is that the `else` suite executes when the loop terminates normally but is skipped when the loop is terminated by `break`.


# What is the purpose of `break`, `continue`, and `pass` statements in Python? Explain each with an example. (8 Marks)

## 1. Introduction

Python provides `break`, `continue`, and `pass` statements to control the flow of a program. The `break` statement terminates a loop, `continue` skips the current iteration, and `pass` acts as a placeholder that performs no operation.

## 2. `break` Statement

The `break` statement is used to terminate a `for` or `while` loop immediately when a specified condition is satisfied. Program execution continues with the first statement after the loop.

Example:

```
for i in range(1, 6):    if i == 4:        break    print(i)print("Loop ended")
```

Output:

```
1
2
3
Loop ended
```

Explanation:

1. The loop iterates through numbers from 1 to 5.
    
2. When `i` becomes 4, the condition `i == 4` becomes true.
    
3. The `break` statement terminates the loop immediately.
    
4. The statement after the loop executes.
    

Purpose: To stop a loop when a required condition or result is reached.

## 3. `continue` Statement

The `continue` statement skips the remaining statements in the current iteration and moves to the next iteration of the loop. It does not terminate the entire loop.

Example:

```
for i in range(1, 6):    if i == 3:        continue    print(i)
```

Output:

```
1
2
4
5
```

Explanation:

1. The loop iterates through numbers from 1 to 5.
    
2. When `i` becomes 3, the condition `i == 3` becomes true.
    
3. The `continue` statement skips `print(i)` for that iteration.
    
4. The loop continues with the next number, 4.
    

Purpose: To skip unwanted values or iterations while allowing the loop to continue.

## 4. `pass` Statement

The `pass` statement is a null statement in Python. It performs no operation when executed and allows the program to continue normally. It is commonly used as a placeholder when a statement is syntactically required but its implementation has not yet been written.

Example:

```
for i in range(1, 6):    if i == 3:        pass    print(i)
```

Output:

```
1
2
3
4
5
```

Explanation:

1. The loop iterates through numbers from 1 to 5.
    
2. When `i` becomes 3, the `pass` statement executes without doing anything.
    
3. The `print(i)` statement still executes.
    
4. The loop continues normally until all iterations are completed.
    

Purpose: To provide an empty block or placeholder for future code without causing a syntax error.

## 5. Difference Between `break`, `continue`, and `pass`

|Basis|`break`|`continue`|`pass`|
|---|---|---|---|
|Purpose|Terminates the loop.|Skips the current iteration.|Performs no operation.|
|Effect on loop|Stops the loop immediately.|Moves to the next iteration.|Does not change the loop's flow.|
|Execution|Continues after the loop.|Continues with the next iteration.|Proceeds to the next statement.|
|Common use|Stopping when a condition is met.|Skipping unwanted iterations.|Placeholder for incomplete code.|

## 6. Conclusion

The `break`, `continue`, and `pass` statements serve different purposes in Python. `break` stops a loop, `continue` skips an iteration, and `pass` does nothing, helping programmers control program execution and structure their code effectively.



# How are arrays created in Python using the `array` module? Explain indexing, slicing, and basic array operations with examples. (8 Marks)

## 1. Introduction

An array is a data structure used to store multiple elements of the same data type under a single variable name. In Python, the built-in `array` module provides a way to create arrays containing elements of a specified type, such as integers or floating-point numbers.

## 2. Creating Arrays Using the `array` Module

To create an array, first import the `array` module and use the `array()` function.

Syntax:

```
import arrayarray_name = array.array(typecode, elements)
```

- `import array` imports the array module.
    
- `typecode` specifies the type of elements to store.
    
- `elements` is an iterable containing the initial values.
    

Common typecodes include:

|Typecode|Data type|
|---|---|
|`'i'`|Signed integer|
|`'f'`|Floating-point number|
|`'d'`|Double-precision floating-point number|

Example:

```
import arraynumbers = array.array('i', [10, 20, 30, 40, 50])print(numbers)
```

Output:

```
array('i', [10, 20, 30, 40, 50])
```

Here, `numbers` is an integer array containing five elements.

## 3. Array Indexing

Indexing is used to access individual elements of an array using their positions. Python arrays use zero-based indexing, meaning the first element has index `0`.

Example:

```
import arraynumbers = array.array('i', [10, 20, 30, 40, 50])print(numbers[0])print(numbers[2])print(numbers[-1])
```

Output:

```
10
30
50
```

Explanation:

- `numbers[0]` accesses the first element.
    
- `numbers[2]` accesses the third element.
    
- `numbers[-1]` accesses the last element.
    

An element can also be modified using its index.

```
numbers[1] = 25print(numbers)
```

Output:

```
array('i', [10, 25, 30, 40, 50])
```

## 4. Array Slicing

Slicing is used to extract a portion of an array by specifying a range of indices.

Syntax:

```
array_name[start:stop:step]
```

- `start` specifies the starting index and is included.
    
- `stop` specifies the ending index and is excluded.
    
- `step` specifies the interval between selected elements.
    

Example:

```
import arraynumbers = array.array('i', [10, 20, 30, 40, 50])print(numbers[1:4])print(numbers[:3])print(numbers[::2])
```

Output:

```
array('i', [20, 30, 40])
array('i', [10, 20, 30])
array('i', [10, 30, 50])
```

Explanation:

1. `numbers[1:4]` extracts elements at indices 1, 2, and 3.
    
2. `numbers[:3]` extracts the first three elements.
    
3. `numbers[::2]` selects every second element.
    

## 5. Basic Array Operations

Python arrays support several basic operations.

1. Traversal

Traversal means accessing each element of an array one by one.

```
for n in numbers:    print(n)
```

This prints every element of the array on a separate line.

2. Insertion

The `insert()` method adds an element at a specified index.

```
numbers.insert(1, 15)print(numbers)
```

Output:

```
array('i', [10, 15, 20, 30, 40, 50])
```

3. Appending

The `append()` method adds an element at the end of the array.

```
numbers.append(60)
```

4. Deletion

The `remove()` method deletes the first occurrence of a specified value.

```
numbers.remove(30)print(numbers)
```

The value `30` is removed from the array.

5. Searching

The `index()` method returns the index of the first occurrence of a specified value.

```
print(numbers.index(40))
```

Output:

```
3
```

6. Finding the Length

The `len()` function returns the number of elements in the array.

```
print(len(numbers))
```

This displays the current number of elements.

## 6. Advantages of Python Arrays

1. Type Consistency: Elements are stored using a specified data type.
    
2. Memory Efficiency: Arrays can use less memory than lists for suitable numeric data.
    
3. Easy Access: Indexing provides direct access to individual elements.
    
4. Convenient Operations: Built-in methods support insertion, deletion, searching, and other operations.
    

## 7. Conclusion

The Python `array` module provides an efficient way to store elements of a specified data type. Indexing accesses individual elements, slicing extracts a range of elements, and methods such as `append()`, `insert()`, `remove()`, and `index()` perform basic array operations.


# Explain the difference between a function and a method in Python. Provide examples of both. (8 Marks)

## 1. Introduction

A function is a reusable block of code that performs a specific task and can be called whenever required. A method is a function associated with an object or class and is generally called using that object or class.

Both functions and methods help in code reusability, modularity, and reducing repetition in Python programs.

## 2. Function in Python

A function is a block of code defined using the `def` keyword. It can accept arguments, perform operations, and return a result. A function is generally called by its name.

Syntax:

```
def function_name(parameters):    statements    return value
```

Example:

```
def add(a, b):    return a + bresult = add(10, 20)print(result)
```

Output:

```
30
```

Explanation:

1. The `def` keyword defines the function `add()`.
    
2. The parameters `a` and `b` receive the values `10` and `20`.
    
3. The `return` statement returns their sum.
    
4. The function is called using `add(10, 20)`.
    

Here, `add()` is a function because it is defined independently and called directly by its name.

## 3. Method in Python

A method is a function associated with an object or class. It is commonly called using the dot (`.`) operator on an object. Instance methods usually receive the instance as their first parameter, conventionally named `self`.

Example:

```
text = "python programming"result = text.upper()print(result)
```

Output:

```
PYTHON PROGRAMMING
```

Explanation:

1. The variable `text` stores a string object.
    
2. The `upper()` method is called using `text.upper()`.
    
3. It returns a new string containing uppercase characters.
    
4. The result is displayed using `print()`.
    

Here, `upper()` is a method associated with the string object.

Example of a user-defined method:

```
class Student:    def display(self):        print("Welcome to Python")s = Student()s.display()
```

Output:

```
Welcome to Python
```

Here, `display()` is an instance method defined inside the `Student` class and called using the object `s`.

## 4. Difference Between Function and Method

|Basis|Function|Method|
|---|---|---|
|Definition|A reusable block of code.|A function associated with an object or class.|
|Declaration|Commonly defined independently using `def`.|Commonly defined inside a class or provided by an object’s type.|
|Calling|Called using its name, such as `add()`.|Commonly called using dot notation, such as `text.upper()`.|
|Association|Not necessarily associated with an object.|Associated with an object or class.|
|First parameter|No automatic instance parameter.|Instance methods conventionally use `self` as the first parameter.|
|Example|`len("Python")`|`"Python".upper()`|

## 5. Advantages of Functions and Methods

1. Code Reusability: Both allow code to be used multiple times.
    
2. Modularity: They divide a program into smaller, manageable parts.
    
3. Readability: They make programs easier to understand and maintain.
    
4. Reduced Duplication: They avoid writing the same code repeatedly.
    

## 6. Conclusion

Functions and methods are important building blocks of Python programming. A function is generally called independently by its name, whereas a method is associated with an object or class and is commonly accessed using dot notation. Both improve code organization, readability, and reusability.