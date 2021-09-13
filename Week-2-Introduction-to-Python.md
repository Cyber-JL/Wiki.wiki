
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
|  |  |  |  |

### Data Types

| Data Type | Examples |
| --------- | -------- |  
| Integers | -2, -1, 0, 1, 2, 3, 4, 5 |
| Floating-point numbers | -1.25, -1.0, -0.5, 0.0, 0.5, 1.0, 1.25 |
| Strings | 'a', 'aa', 'aaa', 'Hello!', '11 cats' |
|  |  |

### Variable Names

| Valid Variable Names | Invalid Variable Names |
| --------- | -------- |  
| balance | current-balance |
| currentbalance | current balance |
| current_balance | 4account |
| _spam | 42 |
| SPAM | total_$um |
| account4 | 'hello' |

***


In Python, an object is a chunk of data that contains at least the following:
* A _type_ that defines what it can do
* A _unique id_ to distinguish it from other objects
* A _value_ consistent with its type
* A _reference count_ that tracks how often its object is used

| Name | Type | Matuble? | Examples |  
|--|--|--|--|
| Boolean | bool | no | True, Fales |
| Integer | int | no | 47, 25000, 25_000 |
| Floating point | float | no | 3.14, 2.7e5 |
| Complex | complex | no | 3j, 5 + 9j |
| Text string | str | no | 'alas', "alack", '''a verse attack''' |
| List | list | yes | ['Winken', 'Blinken', 'Nod' |
| Tuple | tulpe | no | (2, 4, 8) |
| Bytes | bytes | no | b'ab\xff' |
| ByteArray | bytearray | yes | bytearray(...) |
| Set | set | yes | set([3, 5, 7]) |
| Frozen set | frozenset | no | frozenset(['Elsa', 'Otto']) |
| Dictionary | dict | yes | {'game': 'bingo', 'dog': 'dingo', 'drummer': 'Ringo'} |

Python variable names have some rules:

*They can contain only these characters:

  *Lowercase letters (a through z)

  *Uppercase letters (A through Z)

  *Digits (0 through 9)

  *Underscore (_)

*They are case-sensitive: thing, Thing, and THING are different names.

*They must begin with a letter or an underscore, not a digit

*Names that begin with an underscore are treated specially 

*They cannot be one of Python’s reserved words (also known as keywords).


Within a Python program, you can find the reserved words with

_help("keywords")_

or:

_import keyword_
_keyword.kwlist_



