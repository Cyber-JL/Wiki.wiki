### Math Operations
| Operator | Operation | Example | Answer |
|----------|-----------|---------|--------|
|    **    | Exponent  |  2 ** 3 |   8    |
|    %     | Modulus/Reminders   | 22 % 8 | 6 |
| // | Integer division/floored quotient | 22 // 8 | 2 |
| / | Division | 22 / 8 | 2 |
| * | Multiplication | 3 * 5 | 15 |
| - | Subtraction | 5 - 2 | 3 |
| + | Addition | 2 + 2 | 4 |
| == | Equal | n == 3 | 
| != | Not Equal | 3 != 2 |
| > | Greater Than | 3 > 2 |
| < | Less Than | 2 < 3 |   
| >= | Greater Than or Equal | x >= 10 | 
| <= | Less Than or Equal | y <= 1 |       

    >>> 2 + 3 * 6
    20
    >>> (2 + 3) * 6
    30
    >>> 48565878 * 578453
    28093077826734
    >>> 2 ** 8
    256
    >>> 23 / 7
    3.2857142857142856
    >>> 23 // 7
    3
    >>> 23 % 7
    2
    >>> 2 + 2
    4
    >>> (5 - 1) * ((7 + 1) / (3 - 1))
    16.0
### Data Types
| Name | Type | Matuble? | Examples |  
|--|--|--|--|
| Boolean | bool | no | True, Fales |
| Integer | int | no | 47, 25000, 25_000 |
| Floating point | float | no | 3.14, 2.7e5 |
| Complex | complex | no | 3j, 5 + 9j |
| Text string | str | no | 'alas', "alack", '''a verse attack''' |
| List | list | yes | ['Winken', 'Blinken', 'Nod'] |
| Tuple | tulpe | no | (2, 4, 8) |
| Bytes | bytes | no | b'ab\xff' |
| ByteArray | bytearray | yes | bytearray(...) |
| Set | set | yes | set([3, 5, 7]) |
| Frozen set | frozenset | no | frozenset(['Elsa', 'Otto']) |
| Dictionary | dict | yes | {'game': 'bingo', 'dog': 'dingo', 'drummer': 'Ringo'} |
| Strings | 'a', 'aa', 'aaa', 'Hello!', '11 cats' |
### Functions
| Function | purpose | Example | Output |
|----------|-----------|---------|---------|
| `print()` | displays the string value inside the parentheses on the screen  | `print('Hello world!')` | Hello world! |
| `input()` | waits for the user to type some text on the keyboard and press ENTER | `myName = input()` | n/a |
| `lens` | a string value (or a variable containing a string), and the function evaluates to the integer value of the number of characters in that string. | `len('hello')` | 5 |
| `str()` | function is handy when you have an integer or float that you want to concatenate to a string. | `str(-3.14)` | -3.14 |
| `int()` | function is also helpful if you have a number as a string value that you want to use in some mathematics. | `int(42)` | 42 |
| `float()` | Numbers with a decimal point | `float(5.1)` | 5.1 |


|  |  |  |  |

### Commenting Functions

In this course I expect all functions to be commented according to the following style guide.  This style guide was not made up, and is not a "hoop" to jump through.  This is based (with some modifications) on Google's Python Style Guide that they require that all of their developers follow. 

Python dynamically generates help documentation based on the docstrings that you create.  

Each function must start with a docstring that includes:

A one sentence description
Optional: A paragraph expanding on the one sentence description (not needed for simple functions)
List of arguments with their usage and type
Return value, it's usage and type
Assumptions and conditions
Optional: Errors that can be thrown (We haven't covered error handling yet, so feel free to ignore this for now)

***
## Useful Links
### Google's Style Guide on commenting functions:
https://google.github.io/styleguide/pyguide.html#383-functions-and-methods
### How to import and use the math Module
https://docs.python.org/3/library/math.html
### Built in Functions
https://docs.python.org/3/library/functions.html
# Flow Control p1
### Boolean Values
While the integer, floating-point, and string data types have an unlimited number of possible values, the Boolean data type has only two values: `True` and `False`. (Boolean is capitalized because the data type is named after mathematician George Boole.) When typed as Python code, the Boolean values `True` and `False` lack the quotes you place around strings, and they always start with a capital T or F, with the rest of the word in lowercase.

### Comparison Operators  

Comparison operators compare two values and evaluate down to a single Boolean value. 

### Boolean Operators

The three Boolean operators (`and`, `or`, and `not`) are used to compare Boolean values. Like comparison operators, they evaluate these expressions down to a Boolean value. 

The `and` and `or` operators always take two Boolean values (or expressions), so they’re considered binary operators. The `and` operator evaluates an expression to `True` if both Boolean values are `True`; otherwise, it evaluates to `False`.

On the other hand, the `or` operator evaluates an expression to `True` if either of the two Boolean values is `True`. If both are `False`, it evaluates to `False`.

### The not Operator

Unlike `and` and `or`, the `not` operator operates on only one Boolean value (or expression). The `not` operator simply evaluates to the opposite Boolean value.

### Mixing Boolean and Comparison Operators

Since the comparison operators evaluate to Boolean values, you can use them in expressions with the Boolean operators.

Recall that the `and`, `or`, and `not` operators are called Boolean operators because they always operate on the Boolean values `True` and `False`. While expressions like `4 < 5` aren’t Boolean values, they are expressions that evaluate down to Boolean values. Try entering some Boolean expressions that use comparison operators into the interactive shell.

The computer will evaluate the left expression first, and then it will evaluate the right expression. When it knows the Boolean value for each, it will then evaluate the whole expression down to one Boolean value. You can think of the computer’s evaluation process for `(4 < 5)` and `(5 < 6)`

The Boolean operators have an order of operations just like the math operators do. After any math and comparison operators evaluate, Python evaluates the `not` operators first, then the `and` operators, and then the `or` operators.

# Flow Control p2

### Element of Flow Control
Flow control statements often start with a part called the condition, and all are followed by a block of code called the clause. Before you learn about Python’s specific flow control statements, I’ll cover what a condition and a block are.

### Conditions

which are the same thing as expressions; condition is just a more specific name in the context of flow control statements. Conditions always evaluate down to a Boolean value, `True` or `False`. A flow control statement decides what to do based on whether its condition is `True` or `False`, and almost every flow control statement uses a condition.

### Blocks of Code

Lines of Python code can be grouped together in blocks. You can tell when a block begins and ends from the indentation of the lines of code. There are three rules for blocks.

    1. Blocks begin when the indentation increases.
    2. Blocks can contain other blocks.
    3. Blocks end when the indentation decreases to zero or to a containing block’s indentation.
Blocks are easier to understand by looking at some indented code

### Program Execution
The program execution (or simply, execution) is a term for the current instruction being executed. If you print the source code on paper and put your finger on each line as it is executed, you can think of your finger as the program execution.

Not all programs execute by simply going straight down, however. If you use your finger to trace through a program with flow control statements, you’ll likely find yourself jumping around the source code based on conditions, and you’ll probably skip entire clauses.

### Flwo Control Statments
https://youtu.be/lWeCgEbk-Ro

### if Statements

The most common type of flow control statement is the `if` statement. An `if` statement’s clause (that is, the block following the if statement) will execute `if` the statement’s condition is `True`. The clause is skipped if the condition is `False`.

In plain English, an `if` statement could be read as, “If this condition is true, execute the code in the clause.” In Python, an `if` statement consists of the following:

  * The `if` keyword
  * A condition (that is, an expression that evaluates to True or False)
  * A colon
  * Starting on the next line, an indented block of code (called the if clause)

### else Statments
An `if` clause can optionally be followed by an `else` statement. The `else` clause is executed only when the `if` statement’s condition is `False`. In plain English, an else statement could be read as, “If this condition is true, execute this code. Or else, execute that code.” An `else` statement doesn’t have a condition, and in code, an `else` statement always consists of the following:

  * The `else` keyword
  * A colon
  * Starting on the next line, an indented block of code (called the else clause)

### elif Statment

While only one of the `if` or `else` clauses will execute, you may have a case where you want one of many possible clauses to execute. The `elif` statement is an “else if” statement that always follows an `if` or another `elif` statement. It provides another condition that is checked only if any of the previous conditions were False. In code, an `elif` statement always consists of the following:

  * The `elif` keyword
  * A condition (that is, an expression that evaluates to True or False)
  * A colon
  * Starting on the next line, an indented block of code (called the elif clause)