# Complete Python Programming Course

A full Python course from basics to advanced — variables, control flow, data structures, functions, OOP, exception handling, file handling, and modules/libraries.

## Table of Contents

1. [Python Basics](#chapter-1--python-basics--variables-data-types--operators)
2. [Control Flow](#chapter-2--control-flow--ifelse-loops)
3. [Lists, Tuples, Dictionaries & Sets](#chapter-3--lists-tuples-dictionaries--sets)
4. [Functions](#chapter-4--functions)
5. [Object-Oriented Programming](#chapter-5--object-oriented-programming-in-python)
6. [Exception Handling](#chapter-6--exception-handling)
7. [File Handling](#chapter-7--file-handling)
8. [Modules, Libraries & Virtual Environments](#chapter-8--modules-libraries--virtual-environments)

---

## Chapter 1 — Python Basics: Variables, Data Types & Operators

Python is "dynamically typed" — you don't declare a type, Python figures it out automatically based on the value you assign.

```python
age = 25                   # int
price = 19.99               # float
name = "Jemin"              # string
is_fun = True                # boolean (capital T/F in Python!)
```

No semicolons needed at the end of lines (unlike Java/C). Indentation matters a lot in Python — it defines code blocks (more in Chapter 2).

### Data Types
| Type | Description | Example |
|---|---|---|
| `int` | whole numbers | `10`, `-5` |
| `float` | decimal numbers | `3.14`, `-0.5` |
| `str` | text | `"hello"` |
| `bool` | True / False | |
| `list` | ordered, changeable collection | `[1,2,3]` |
| `tuple` | ordered, unchangeable collection | `(1,2,3)` |
| `dict` | key-value pairs | `{"name": "Jemin"}` |
| `set` | unordered, unique values | `{1,2,3}` |

Check a variable's type:
```python
type(age)        # <class 'int'>
```

### Operators
```python
# Arithmetic: +  -  *  /  //  %  **
print(10 / 3)    # 3.3333... (division always returns float)
print(10 // 3)   # 3 (floor division, drops the decimal)
print(10 % 3)    # 1 (modulus / remainder)
print(2 ** 3)    # 8 (exponent / power)
```

Comparison: `==  !=  >  <  >=  <=`
Logical: `and  or  not` (Python uses words, not `&& || !`)

### Type Conversion
```python
int("5")          # converts string to int → 5
str(100)          # converts int to string → "100"
float("3.14")     # converts string to float → 3.14
```

### Strings
```python
name = "Python"
print(name.upper())          # PYTHON
print(name.lower())          # python
print(len(name))             # 6
print(name[0])               # P (strings are indexable!)
print(name[0:3])             # Pyt (slicing)
print(name + " rocks")       # concatenation
print(name * 2)              # PythonPython (repeats the string!)
```

f-strings (modern way to format strings):
```python
age = 25
print(f"I am {age} years old")    # I am 25 years old
```

### Input/Output
```python
name = input("Enter your name: ")   # always returns a STRING
age = int(input("Enter your age: ")) # convert manually if you need a number
print(f"Hello {name}, you are {age} years old")
```

> **Key takeaway:** Python infers types automatically and is far less strict than Java about declaring things explicitly — this makes it faster to write, but means you should still be careful about what type a variable actually holds.

---

## Chapter 2 — Control Flow: if/else, loops

### Indentation = Code Blocks
Python does NOT use curly braces `{}` like Java/C. Instead, indentation (spaces/tabs) defines what code belongs inside an if/loop/function. Standard: 4 spaces per indent level. Mixing tabs and spaces causes errors!

### If / Elif / Else
```python
score = 85

if score >= 90:
    grade = "A"
elif score >= 80:          # 'elif' = else if (Python's own keyword)
    grade = "B"
elif score >= 70:
    grade = "C"
else:
    grade = "F"

print(grade)
```

### Ternary-Style Expression
```python
result = "Even" if number % 2 == 0 else "Odd"
```

### For Loop — iterates over a SEQUENCE, not a counter
```python
for i in range(1, 6):          # 1,2,3,4,5 (stops BEFORE 6)
    print(i)

for fruit in ["apple", "banana", "mango"]:   # loop directly over a list
    print(fruit)
```

```python
range(5)          # 0,1,2,3,4
range(2, 10)      # 2 through 9
range(0, 10, 2)   # 0,2,4,6,8 (step of 2)
```

### While Loop
```python
countdown = 5
while countdown > 0:
    print(countdown)
    countdown -= 1          # Python has NO ++ or -- ; use += / -=
print("Liftoff!")
```

### Break and Continue
```python
for i in range(1, 11):
    if i == 5:
        break              # exits the loop completely
    print(i)

for i in range(1, 11):
    if i % 2 == 0:
        continue           # skips this iteration, moves to next
    print(i)
```

### Nested Loops
```python
for i in range(1, 4):
    for j in range(1, 4):
        print(i * j, end="\t")
    print()    # newline after each row
```

> **Key takeaway:** Indentation is not optional style in Python — it's required syntax. Get used to consistent 4-space indentation from the start.

---

## Chapter 3 — Lists, Tuples, Dictionaries & Sets

### Lists — ordered, changeable (mutable), allows duplicates
```python
fruits = ["apple", "banana", "mango"]
fruits.append("grape")          # add to end
fruits.insert(1, "kiwi")         # insert at specific position
fruits.remove("banana")          # remove by value
fruits.pop()                     # removes and returns the LAST item
fruits[0]                        # access by index
fruits[-1]                       # negative index = from the END
fruits[1:3]                      # slicing — items from index 1 up to (not including) 3
len(fruits)                      # number of items
"apple" in fruits                # True/False — check membership
fruits.sort()                    # sorts in place
fruits.reverse()                 # reverses in place
```

List comprehension (Python's powerful one-liner for building lists):
```python
squares = [x**2 for x in range(1, 6)]            # [1,4,9,16,25]
evens = [x for x in range(1, 11) if x % 2 == 0]  # [2,4,6,8,10]
```

### Tuples — ordered, UNCHANGEABLE (immutable)
```python
point = (10, 20)
point[0]            # 10
# point[0] = 99     ❌ Error! Tuples cannot be modified after creation
```

Use tuples when data should never change (e.g. coordinates, fixed settings). Tuples are also faster than lists since Python optimizes immutable data.

### Dictionaries — key-value pairs, like a real-world dictionary
```python
person = {"name": "Jemin", "age": 25, "city": "Kottarakkara"}
person["name"]                    # "Jemin"
person["age"] = 26                # update a value
person["email"] = "jemin@x.com"   # add a new key-value pair
del person["city"]                # remove a key
person.keys()                     # all keys
person.values()                   # all values
person.items()                    # all key-value pairs

for key, value in person.items():
    print(f"{key}: {value}")

"name" in person                  # True/False — checks if KEY exists
```

### Sets — unordered, UNIQUE values only (no duplicates)
```python
unique_numbers = {1, 2, 3, 3, 2}    # becomes {1, 2, 3} automatically
unique_numbers.add(4)
unique_numbers.remove(1)

set_a = {1, 2, 3}
set_b = {2, 3, 4}
set_a.union(set_b)            # {1,2,3,4} — combines both
set_a.intersection(set_b)     # {2,3}     — common elements only
set_a.difference(set_b)       # {1}       — in set_a but NOT in set_b
```

> **Key takeaway:** Use LIST for ordered/changeable data, TUPLE for fixed data, DICT for key-value lookups, SET for unique values and fast membership checks.

---

## Chapter 4 — Functions

### Defining a Function
```python
def greet(name):
    print(f"Hello, {name}!")

greet("Jemin")          # call the function
```

### Return Values
```python
def add(a, b):
    return a + b

result = add(3, 4)      # result = 7
```

### Default Parameter Values
```python
def greet(name, greeting="Hello"):
    print(f"{greeting}, {name}!")

greet("Jemin")                    # uses default: "Hello, Jemin!"
greet("Anna", "Hi")                # overrides default: "Hi, Anna!"
```

### Keyword Arguments
```python
def describe_pet(name, animal_type="dog"):
    print(f"{name} is a {animal_type}")

describe_pet(animal_type="cat", name="Whiskers")   # order doesn't matter with keywords!
```

### *args and **kwargs (variable-length arguments)
```python
def add_all(*numbers):              # accepts ANY number of positional args, as a tuple
    return sum(numbers)

add_all(1, 2, 3, 4)                  # 10

def print_info(**details):           # accepts ANY number of keyword args, as a dict
    for key, value in details.items():
        print(f"{key}: {value}")

print_info(name="Jemin", age=25)
```

### Scope — local vs global variables
```python
x = 10              # global variable

def my_function():
    x = 20          # this is a LOCAL variable, separate from the global one
    print(x)        # prints 20

my_function()
print(x)            # prints 10 — global x was never changed
```

To modify a global variable inside a function, use the `global` keyword:
```python
def change_global():
    global x
    x = 99
```

### Lambda Functions — small, anonymous, one-line functions
```python
square = lambda x: x ** 2
print(square(5))           # 25

# Often used with functions like map() and filter():
numbers = [1, 2, 3, 4, 5]
doubled = list(map(lambda x: x * 2, numbers))         # [2,4,6,8,10]
evens = list(filter(lambda x: x % 2 == 0, numbers))    # [2,4]
```

> **Key takeaway:** Functions let you organize code into reusable, testable pieces. `*args`/`**kwargs` give flexibility when you don't know exactly how many arguments will be passed in.

---

## Chapter 5 — Object-Oriented Programming in Python

### Defining a Class
```python
class Car:
    def __init__(self, brand, color):     # __init__ = the constructor
        self.brand = brand                 # 'self' = refers to the current object
        self.color = color
        self.speed = 0

    def accelerate(self, amount):
        self.speed += amount
        print(f"{self.brand} is now at {self.speed} km/h")

    def display_info(self):
        print(f"Brand: {self.brand}, Color: {self.color}, Speed: {self.speed}")
```

### Creating Objects
```python
car1 = Car("Tesla", "Red")
car1.accelerate(50)
car1.display_info()
```

### Inheritance
```python
class ElectricCar(Car):                       # ElectricCar inherits from Car
    def __init__(self, brand, color, battery_size):
        super().__init__(brand, color)          # calls the PARENT's __init__
        self.battery_size = battery_size

    def display_info(self):                     # OVERRIDING the parent's method
        super().display_info()                   # call parent's version first
        print(f"Battery size: {self.battery_size} kWh")

tesla = ElectricCar("Tesla", "White", 75)
tesla.display_info()
```

### Encapsulation — Python convention (no true "private" like Java)
```python
class BankAccount:
    def __init__(self, balance):
        self._balance = balance        # single underscore = "protected" (convention only)
        self.__pin = "1234"             # double underscore = "private" (name-mangled)

    def get_balance(self):
        return self._balance

    def deposit(self, amount):
        if amount > 0:
            self._balance += amount
```

Python relies on naming conventions rather than strict enforcement — `_var` signals "don't touch this from outside," but it's not blocked by the language.

### Class Methods vs Static Methods vs Instance Methods
```python
class Circle:
    pi = 3.14159                          # class variable — shared by ALL instances

    def __init__(self, radius):
        self.radius = radius              # instance variable — unique per object

    def area(self):                        # instance method — needs 'self'
        return Circle.pi * self.radius ** 2

    @staticmethod
    def describe():                        # static method — no access to self or class
        print("A circle is a round shape.")

    @classmethod
    def from_diameter(cls, diameter):       # class method — receives the class itself
        return cls(diameter / 2)
```

### Magic Methods (Dunder Methods)
Special methods Python calls automatically:
```python
class Point:
    def __init__(self, x, y):
        self.x = x
        self.y = y

    def __str__(self):                      # called by print()
        return f"Point({self.x}, {self.y})"

    def __add__(self, other):                # called by the + operator
        return Point(self.x + other.x, self.y + other.y)

p1 = Point(1, 2)
p2 = Point(3, 4)
print(p1 + p2)              # Point(4, 6) — thanks to __add__
```

> **Key takeaway:** Python's OOP is more flexible/less strict than Java's — encapsulation relies on naming conventions, and "magic methods" let your custom objects work naturally with built-in functions/operators.

---

## Chapter 6 — Exception Handling

### Basic Try/Except
```python
try:
    result = 10 / 0
except ZeroDivisionError:
    print("Cannot divide by zero!")

print("Program continues running")
```

### Multiple Except Blocks
```python
try:
    numbers = [1, 2, 3]
    print(numbers[10])
except IndexError:
    print("Index doesn't exist!")
except ZeroDivisionError:
    print("Math error!")
except Exception as e:                 # generic fallback — always LAST
    print(f"Some other error: {e}")
```

### Else and Finally
```python
try:
    x = 10 / 2
except ZeroDivisionError:
    print("Error!")
else:
    print("No error occurred!")        # runs ONLY if no exception happened
finally:
    print("This always runs")          # runs no matter what
```

### Raising Your Own Exceptions
```python
def withdraw(balance, amount):
    if amount > balance:
        raise ValueError("Insufficient funds!")
    return balance - amount

try:
    withdraw(100, 200)
except ValueError as e:
    print(e)
```

### Custom Exception Classes
```python
class InsufficientFundsError(Exception):
    def __init__(self, message):
        super().__init__(message)

def withdraw(balance, amount):
    if amount > balance:
        raise InsufficientFundsError("Not enough funds in account")
    return balance - amount

try:
    withdraw(100, 500)
except InsufficientFundsError as e:
    print(f"Transaction failed: {e}")
```

### Common Built-in Exceptions
| Exception | Meaning |
|---|---|
| `ValueError` | wrong value type/format (e.g. `int("abc")`) |
| `TypeError` | wrong data type used in an operation |
| `IndexError` | list index out of range |
| `KeyError` | dictionary key doesn't exist |
| `FileNotFoundError` | file doesn't exist when trying to open it |
| `ZeroDivisionError` | dividing by zero |

> **Key takeaway:** Python's exception handling is similar to Java's but more lightweight — `except` instead of `catch`, and exceptions are commonly used for control flow, not just rare error cases.

---

## Chapter 7 — File Handling

### Writing to a File
```python
with open("output.txt", "w") as file:      # "w" = write mode (overwrites existing content)
    file.write("Hello, line 1\n")
    file.write("Line 2\n")
# file automatically closes after the 'with' block ends!
```

### Reading a File
```python
with open("output.txt", "r") as file:       # "r" = read mode (default)
    content = file.read()                     # reads ENTIRE file as one string
    print(content)

with open("output.txt", "r") as file:
    for line in file:                          # iterate line by line (memory efficient)
        print(line.strip())                     # .strip() removes the trailing newline

with open("output.txt", "r") as file:
    lines = file.readlines()                   # reads ALL lines into a LIST
    print(lines)
```

### Appending to a File
```python
with open("output.txt", "a") as file:         # "a" = append mode (adds to end, doesn't erase)
    file.write("This line was appended\n")
```

### File Modes Summary
| Mode | Meaning |
|---|---|
| `"r"` | read (file must exist) |
| `"w"` | write (creates new or overwrites existing file) |
| `"a"` | append (creates new or adds to end of existing file) |
| `"r+"` | read and write |
| `"x"` | create a new file, fails if it already exists |

### Working with CSV Files
```python
import csv

with open("data.csv", "w", newline="") as file:
    writer = csv.writer(file)
    writer.writerow(["Name", "Age"])
    writer.writerow(["Jemin", 25])

with open("data.csv", "r") as file:
    reader = csv.reader(file)
    for row in reader:
        print(row)
```

### Checking If a File Exists
```python
import os
if os.path.exists("output.txt"):
    print("File exists!")
```

### Deleting a File
```python
import os
os.remove("output.txt")
```

> **Key takeaway:** Always use `with open(...) as file:` — it automatically closes the file for you, even if an error happens, which prevents file corruption or memory leaks.

---

## Chapter 8 — Modules, Libraries & Virtual Environments

### What Is a Module?
A module is simply a `.py` file containing functions/classes that you can import and reuse in other files.

```python
# mymodule.py
def greet(name):
    return f"Hello, {name}!"

# main.py
import mymodule
print(mymodule.greet("Jemin"))
```

### Different Import Styles
```python
import math                      # import the whole module
print(math.sqrt(16))              # access via module name

from math import sqrt             # import ONLY what you need
print(sqrt(16))                    # use directly, no prefix needed

from math import sqrt as sq       # import with an alias (rename it)
print(sq(16))

import math as m                  # alias the whole module
print(m.pi)
```

### Built-in Modules You'll Use Often
| Module | Purpose |
|---|---|
| `math` | mathematical functions (sqrt, floor, ceil, pi) |
| `random` | random number generation |
| `datetime` | working with dates and times |
| `os` | interacting with the operating system |
| `json` | reading/writing JSON data |
| `re` | regular expressions (pattern matching) |

```python
import random
print(random.randint(1, 10))         # random number between 1-10
print(random.choice(["a","b","c"]))   # random pick from a list
```

### Third-Party Libraries (installed via pip)
```bash
pip install requests
pip install pandas
pip install numpy
```

```python
import requests
response = requests.get("https://api.example.com/data")
print(response.json())
```

### Virtual Environments — isolating project dependencies
Each Python project should have its own isolated environment, so installing a library for one project doesn't conflict with another project's needs.

```bash
python -m venv myenv              # create a virtual environment
source myenv/bin/activate          # activate it (Mac/Linux)
myenv\Scripts\activate              # activate it (Windows)
pip install requests                # installs ONLY inside this environment
deactivate                          # exit the virtual environment
```

### requirements.txt — tracking your project's dependencies
```bash
pip freeze > requirements.txt       # saves installed packages + versions to a file
pip install -r requirements.txt     # installs everything listed in that file
```

> **Key takeaway:** Python's real power comes from its massive ecosystem of libraries. Virtual environments keep each project's dependencies separate and prevent version conflicts between different projects.
