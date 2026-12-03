# Python Keywords and Data Types

## Keywords

Keywords are special reserved words that are part of the language itself. They define rules and structure of python programs which means you cannot use them as a names for your variables ,functions ,classes or any other identifiers.

Total 35 reserved keywords in python.

### Getting List of all python keywords

```python
import keyword

print("The list of keywords are:")

print(keyword.kwlist)
```

**Output:**

```text
The list of keywords are:

['False', 'None', 'True', 'and', 'as', 'assert', 'async', 'await', 'break', 'class', 'continue', 'def', 'del', 'elif', 'else', 'except', 'finally', 'for', 'from', 'global', 'if', 'import', 'in', 'is', 'lambda', 'nonlocal', 'not', 'or', 'pass', 'raise', 'return', 'try', 'while', 'with', 'yield']
```

### Keywords vs Identifiers

**Keyword:**

- Reserved words that have a specific meaning.
- cannot use as variables names.
- Examples: if ,else ,elif ,for ,while ,switch etc.
- Part of python syntax.
- They cannot be redefined or changed.

**Identifiers:**

- Names given to variables ,functions ,classes etc.
- Example: x ,no ,sum ,result
- User-defined, meaningful names in the code.
- Can be redefined and defined by the programmer.

---

## Data Types

Data types define the type of value stored in a variable. since python treats everything as an objects, each value is associated with a specific data type.

### 1. Numeric Data types

Used to store numeric values. It can be an integer, floating number or even a complex number.

It supports three main numeric types:

- a. Integer
- b. Float
- c. Complex

**Example:**

```python
a = 5

b = 5.0

c = 2 + 4j

print(type(a))

print(type(b))

print(type(c))
```

**Output:**

```text
<class 'int'>

<class 'float'>

<class 'complex'>
```

### 2. Sequence Data types

A sequence is an ordered collection of items. Elements in a sequence can be accessed using indexing.

#### a. String

Strings are used to store text data. A string is represented using the str class and can be created using single, double or triple quotes.

**Example:**

```python
s = 'welcome to my tutorial'

print(s)

print(type(s))

# access string with index

print(s[1])

print(s[-1])
```

**Output:**

```text
Welcome to my house

<class 'str'>

e

l
```

#### b. List

Lists are ordered and mutable collections used to store multiple items in a single variable. Elements in a list can be of different data types and are accessed using indexing.

**Example:**

```python
a = [1,2,3]

print(a)

b = ["Geeks", "For", "Geeks", 4, 5]

print(b[3])

print(b[-3])
```

**Output:**

```text
[1, 2, 3]

4

Geeks
```

#### c. Tuple

Tuple are ordered and immutable collections used to store multiple items in a single variable. Once created, tuple elements cannot be modified and are accessed using indexing.

**Note:** A tuple with a single element must include a trailing comma, otherwise Python treats it as a normal value instead of a tuple.

**Example:**

```python
t1 = (1,)

print(t1)

t2 = ('Geeks', 'For', 'Geeks', 1, 2)

print(t2[3])

print(t2[-3])
```

**Output:**

```text
<class 'tuple'>

1

Geeks
```

#### d. range()

Generates a sequence of numbers.

**Syntax:**

```python
range(starting number, ending number, step)
```

**Example:**

```python
a = range(1,10)

print(a)
```

**Output:**

```text
range(1,10)
```

**range() in for loop:**

```python
for i in range(1,5):

    print(i)
```

**Output:**

```text
1

2

3

4
```

### 3. Boolean Data type

Boolean data type represents one of two values: True or False.

**Example:**

```python
print(type(True))

print(type(False))
```

**Output:**

```text
<class 'bool'>

<class 'bool'>
```

### 4. Set Data type

Sets are unordered and mutable collections used to store unique elements. Since sets are unordered, elements cannot be accessed using indexing. Elements are usually accessed by iterating through the set using a loop.

**Example:**

```python
s1 = {"a","b","a","c","b"}

print(s1)

s2 = {"Vraj", "Vrushti", "viraj"}

for i in s2:

    print(i)
```

**Output:**

```text
{'b','a','c'}

Vraj

Vrushti

Viraj
```

**Note:** Sets in Python are unordered, so the order of elements when printed may vary each time the code is run.

#### Frozenset

A Frozenset is an immutable version of a set.

It means we can create a frozenset, but we cannot add, remove, or change its elements after creation.

**Example:**

```python
a = frozenset([10,20,30])

print(a)
```

**Output:**

```text
frozenset({10,20,30})
```

### 5. Dictionary Data type

Dictionary are used to store data in key value pairs. Each key in a must be unique and values are accessed using their keys with square brackets [] or get () method.

**Note:** Dictionary keys are case sensitive, the same name but different cases of Key will be treated distinctly.

**Example:**

```python
d = {1: 'Vraj', 2: 'Vrushti', 3: 'Miraj'}

print(d[1])

print(d.get(2))
```

**Output:**

```text
Vraj

Vrushti
```

### 6. None Data type

Used to represent the absence of a value.

**Example:**

```python
a = None

print(a)
```

**Output:**

```text
None
```

### 7. Binary data type

Used to store binary data

#### a. bytes

- Immutable binary data

**Example:**

```python
a = b"hello"

print(a)
```

**Output:**

```text
b'hello'
```

#### b. bytearray

- Mutable binary data

**Example:**

```python
a = bytearray(5)

print(a)
```

**Output:**

```text
bytearray(b'\\x00\\x00\\x00\\x00\\x00')
```

#### c. memoryview

- Provides a view of binary data without copying it.

**Example:**

```python
a = memoryview(b"Hello")

print(a)
```

**Output:**

```text
<memory at 0x000001FD6F515FC0>
```

---

## Mutable data type

Mutable means we can change the value of an object after it is created without creating a new object.

**For Example:**

- List
- Dictionary
- Set

**Example:**

```python
lst = [1,2,3]

lst[1]=4

print(lst)
```

**Output**

```text
[1,4,3]
```

---

## Immutable data type

Immutable means we cannot change the value of an object after it is created.

**For Example:**

- Integer
- Float
- String
- Tuple
- Boolean
- Frozenset

**Example:**

```python
name = "Python"

name[0] = "J"

print(name)
```

**Output:**

```text
Type error
```
