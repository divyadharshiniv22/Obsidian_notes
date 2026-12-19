## 1. Python fundamentals

### Q1. What is Python?

Python is a high-level, general-purpose, dynamically typed language known for readable syntax. It is used for web backends (Django, FastAPI), data analysis and machine learning, automation and scripting. Its biggest strength is the ecosystem: the standard library plus hundreds of thousands of packages on PyPI.

> **In simple words:** "Python is a high-level, interpreted, general-purpose programming language. It has simple and readable syntax, which makes it easy to learn and use.

Python is dynamically typed, meaning we don't need to declare the variable's data type explicitly.

It is widely used in web development, data analysis, machine learning, artificial intelligence, automation, and backend development.

Popular Python frameworks include Django, Flask, and FastAPI."

**Example:**

```python
# A quick script: count word frequency
from collections import Counter
print(Counter("the cat and the hat".split()).most_common(1))  # [('the', 2)]
```

### Q2. Is Python compiled or interpreted?

Both, in a sense. CPython (the standard implementation) first compiles source code to **bytecode** (cached as `.pyc` files in `__pycache__`), then the Python Virtual Machine executes that bytecode. Calling Python "interpreted" is a useful simplification. Other implementations differ: PyPy uses a JIT compiler, Jython runs on the JVM.

> **In simple words:** "Python is an interpreted language. Internally, it first compiles the source code into bytecode, and then the Python Virtual Machine (PVM) executes that bytecode. So, Python involves both compilation and interpretation."
> 
**Example:** view the bytecode CPython generates:

```python
import dis
def add(a, b): return a + b
dis.dis(add)   # shows LOAD_FAST, BINARY_OP, RETURN_VALUE ...
```

`python -m py_compile mod.py` creates `__pycache__/mod.cpython-3xx.pyc`.

### Q3. What are Python's key features?

- Readable, concise syntax
- Dynamic typing (but strongly typed)
- Automatic memory management (reference counting plus a cyclic garbage collector)
- Portable across operating systems
- Multi-paradigm: procedural, object-oriented and functional styles
- Large standard library ("batteries included") and a huge third-party ecosystem

> **In simple words:** 
> ### **Q3. What are the key features of Python?**

Interview Model Answer

"Python has several important features:

1. **Simple and Readable:** Python has easy-to-understand syntax, which makes it easy to learn and write code.

2. **Dynamically Typed:** We don't need to declare variable data types explicitly. Python identifies the data type automatically.

3. **Automatic Memory Management:** Python automatically manages memory using reference counting and garbage collection.

4. **Portable:** Python code can run on different operating systems like Windows, Linux and macOS.

5. **Object-Oriented:** Python supports object-oriented programming concepts like classes, objects, inheritance and polymorphism.

6. **Large Library Support:** Python provides many built-in libraries and third-party packages for different applications.

These features make Python a popular programming language for web development, automation, data analysis and artificial intelligence."
**Example:**

```python
nums = [1, 2, 3, 4]
squares = list(map(lambda n: n * n, nums))   # functional
class Dog:                                   # OOP
    def speak(self): return "Woof"
import json; json.dumps({"a": 1})            # batteries included
```

### Q4. What is PEP 8?

PEP 8 is the official Python style guide. Key rules: 4 spaces per indent, `snake_case` for functions and variables, `PascalCase` for classes, `UPPER_CASE` for constants, lines limitedto 79 characters (72 for comments and docstrings; many teams use 88, `black`'s default), and consistent whitespace. Tools like `black`, `ruff` and `flake8` enforce it automatically.

> **In simple words:** "PEP 8 stands for Python Enhancement Proposal 8. It is the official style guide for writing Python code.

It provides guidelines for writing clean, readable, and consistent code.

For example, it recommends using 4 spaces for indentation, snake_case for variable and function names, and PascalCase for class names.

**Example:**

```python
MAX_RETRIES = 3              # UPPER_CASE constant

class UserAccount:           # PascalCase class
    def get_balance(self):   # snake_case method, 4-space indent
        return 0
```

### Q5. Why is indentation important?

Python uses indentation instead of braces to define blocks (functions, loops, conditionals, classes). Wrong indentation changes the program's meaning or raises `IndentationError`. Use 4 spaces and never mix tabs and spaces (that raises `TabError`).

> **In simple words:**  "Indentation is important in Python because it defines the blocks of code, such as functions, loops, conditional statements, and classes.

Unlike other programming languages, Python uses indentation instead of curly braces to define code blocks.

If the indentation is incorrect, Python may raise an IndentationError or the program may behave differently..

**Example:**

```python
if True:
    print("inside")
print("outside")             # different block because of indentation

def f():
print("x")                   # IndentationError: expected an indented block
```

### Q6. What is a variable?

A variable is a **name bound to an object**. Assignment (`x = 5`) binds the name to an object; it doesn't copy a value into a box. The type belongs to the object, not the name, so no type declaration is needed.

> **In simple words:** A variable is like a name tag stuck on a value. `x = 5` sticks the tag "x" on 5. Two tags can be stuck on the same thing.

**Example:**

```python
a = [1, 2]
b = a          # b is bound to the SAME list, not a copy
b.append(3)
print(a)       # [1, 2, 3]
```

### Q7. What is dynamic typing?

Types are checked at runtime, and a name can be rebound to objects of different types (`x = 5` then `x = "five"`). Python is dynamically typed but also **strongly typed**: `"5" + 5` raises `TypeError` rather than silently converting.

> **In simple words:** You don't tell Python the type, it works it out while the program runs. The same variable can hold a number now and text later. But Python won't mix types for you, so `"5" + 5` is an error.

**Example:**

```python
x = 5
x = "five"     # fine: dynamic typing
"5" + 5        # TypeError: can only concatenate str (not "int") to str
"5" + str(5)   # '55': explicit conversion is needed
```

### Q8. What is the difference between `==` and `is`?

`==` compares **values** (calls `__eq__`). `is` compares **identity**, i.e. whether both names point to the same object in memory.

> **In simple words:** `==` asks "do these look the same?" `is` asks "are these the exact same thing?" Two identical twins are `==` but not `is`.

**Example:**

```python
a = [1]; b = [1]; c = a
a == b          # True  (same value)
a is b          # False (different objects)
a is c          # True  (same object)
id(a) == id(c)  # True
```

Use `is` only for singletons like `None`. Don't rely on `is` for small integers or strings, since caching is an implementation detail.

### Q9. What is `None`?

`None` is Python's singleton object (type `NoneType`) that represents "no value". Functions without a `return` statement return `None`. It is falsy. Always test it with `is None` / `is not None`, not `== None`.

> **In simple words:** `None` means "nothing here" or "empty". A function that doesn't return anything gives back `None`. Check it with `if x is None`.

**Example:**

```python
def greet(): print("hi")
result = greet()
print(result)          # None
if result is None:     # correct way to test
    print("no value")
bool(None)             # False (falsy)
```

