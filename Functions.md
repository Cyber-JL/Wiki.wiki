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
