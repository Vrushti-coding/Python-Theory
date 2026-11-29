# Modules, Pip, Comments and Escape Sequence Characters

---

## Module

A module is a python file that contains reusable code, such as functions, variables and classes.

### Example

```python
import math

print(math.sqrt(25))

print(math.pi)
```

### Types of Module

#### 1. Build-in Module

These modules come with python. you don't need to install them separately.

**Example:**

`math, random, datetime, os, sys, keyword, statistics`

```python
import random

print(random.randint(1,10))
```

#### 2. User-defined Module

A module created by the programmer is called a user-defined module.

**Example:**

**`calculator.py`**

```python
def add(a,b):
    return a+b

def subtract(a,b):
    return a-b
```

**`main.py`**

```python
import calculator

print(calculator.add(10,5))

print(calculator.subtract(10,5))
```

#### 3. External Modules

These modules are created by other developers and are generally installed separately.

**Example:**

`numpy, pandas, requests, matplotlib, flask`

---

## Pip

It is Python's package installer. We use pip to install, update and uninstall external packages.

For example, numpy is an external package. We can install it using pip.

### Pip Commands

| Command | Description |
|---|---|
| `pip install numpy` | install package |
| `pip uninstall numpy` | uninstall package |
| `pip list` | show installed packages |
| `pip show numpy` | show package information |
| `pip install --upgrade numpy` | update package |
| `pip freeze` | list installed packages and versions |

`pip list` and `pip freeze` both are same but their output formats are different.

### Example: Install and use NumPy

**Install NumPy:**

```bash
pip install numpy
```

**Then write this python code:**

```python
import numpy as np

numbers = np.array([10,20,30])

print(numbers)

print(numbers.sum())
```

**Output:**

```text
[10 20 30]

60
```

---

## Comments

Comments are used to write something which the programmer does not want to execute.

### Types of comments

#### 1. Single line comment

To write a single line comment just add a ‘#’ at the start of the line.

**Example:**

```python
# This is a Single-Line Comment
```

#### 2. Multi line comment

To write multi-line comments you can use ‘#’ at each line or you can use the multiline string (""" """)

**Example:**

```python
"""This is an amazing

example of a Multiline

comment!"""
```

---

## Escape Sequence Characters

An escape sequence is a special combination of characters that starts with a backslash and is used to represent special characters inside a string.

| Escape Sequence | Description |
|---|---|
| `\n` | New line |
| `\t` | Horizontal tab |
| `\\` | Backslash |
| `\'` | Single quotation |
| `\"` | Double quotation |

### Example

```python
print("Name:\tVrushti\nLanguage:\tPython\nFramework:\tFlask")
```

**Output:**

```text
Name:   Vrushti
Language:   Python
Framework:   Flask
```
