# Python Variables and Operators

## Variables

Variables are used to store data that can be referenced and manipulated during program execution.

A variable is a name that is assigned to a value.

Unlike java and many other languages, python variables do not require explicit declaration of type. type of the variable is inferred based on the value assigned.

### Example

```python
x = 5

name = "Alex"

print(x)

print(name)
```

### Rules for naming variables

1. Names can contain letters , digits and underscores(\_).
2. The first character cannot be digit.
3. Names are case-sensitive so myVar and myvar are treated differently.
4. Keywords such as if, else and for cannot be used as variable names.

### Assigning same value

```python
a = b = c = 100

print(a,b,c)
```

### Assigning different value

```python
a,b,c = 10,20,30

print(a,b,c)
```

---

## Concept of Object Reference

let us assign a variable x to value 5.

```python
x = 5
```

When x=5 is executed, python creates an object to represent the value 5 and makes x reference this object.

```text
x --> 5
```

Now, let's assign another variable y to the variable x.

```python
y = x
```

This statement creates y and references the same object as x , not x itself. This is called a **shared reference,** where multiple variables reference the same object.

```text
x --> 5 <-- y
```

Now if we writes,

```python
x = "Vrushti"
```

Python creates a new object for the value "Vrushti" and makes x reference this new object.

```text
y --> 5

"Vrushti" <-- x
```

The variable y remains unchanged. still referencing the original object 5. Now if we assign a new value to y:

```python
y = "Computer"
```

```text
5 --> Garbage

x --> "Vrushti"

y --> "Computer"
```

Python variables store references to objects. not the actual values themselves. When a variable is reassigned, it starts referencing a new object while old unreferenced object becomes eligible for garbage collection.

---

## Operators

Operators are used to perform operations on values and variables.

- Operators: Special Symbols like -,+,\*,/ etc.
- Operands: values on which the operator is applied.

### Types of Operators

#### 1. Arithmetic Operators

Addition , Multiplication , Subtraction , and Division

**Example:**

```python
a = 15

b = 4

print("Addition :",a+b)

print("Subtraction :",a-b)

print("Multiplication :",a*b)

print("Division :",a/b)

print("Floor Division :",a/b)

print("Modulus :",a%b)

print("Exponentiation :",a**b)
```

#### 2. Comparison Operators

Comparison Operators compares values. If either returns True or False according to the condition.

**Example**

```python
a = 13

b = 33

print(a>b)

print(a<b)

print(a==b)

print(a!=b)

print(a>=b)

print(a<=b)
```

**Output:**

```text
False

True

False

True

False

True
```

#### 3. Logical Operators

Logical AND , Logical OR and Logical NOT

**AND:**

| a | b | Result |
|---|---|---|
| T | T | T |
| T | F | F |
| F | T | F |
| F | F | F |

**OR**

| a | b | Result |
|---|---|---|
| T | T | T |
| T | F | T |
| F | T | T |
| F | F | F |

**NOT**

| a | Result |
|---|---|
| T | F |
| F | T |

**Example:**

```python
a = True

b = False

print(a and b)

print(a or b)

print(not a)
```

**Output:**

```text
False

True

False
```

#### 4. Bitwise Operators

Bitwise operators act on bits and perform bit by bit operations. These are used to operate on binary number.

- Bitwise NOT
- Bitwise shift
- Bitwise AND
- Bitwise XOR
- Bitwise OR

**Example:**

```python
a = 10

b = 4

print(a & b)

print(a | b)

print(~a)

print(a ^ b)

print(a >> 2)

print(a << 2)
```

**Output:**

```text
0

14

-11

14

2

40
```

**1 to 8 binary number:**

1. `0001`
2. `0010`
3. `0011`
4. `0100`
5. `0101`
6. `0110`
7. `0111`
8. `1000`

```text
& - 1 only if both bits are 1 else 0 example: 0101 & 0011 = 0001 (1)

| - 1 if at least one bit is 1 else 0 example: 0101 | 0011 = 0111 (7)

^(XOR) - 1 if bits are different, 0 if same example: 0101 ^ 0011 = 0110 (6)

~(NOT) - Flips every but example: ~0101 = 11111010 = -6

<<(Left shift) - Shits bits left by n fills right with 0s example: 0101 << 1 = 1010(10)

>>(Right shift) - Shifts bits right by n example: 0101 >> 1 = 0010 (2)
```

#### 5. Identity Operators

"is" and "is not" are the identity operator. used to check if two values are located on the same part of memory.

**Example:**

```python
a = 10

b = 20

c = a

print(a is not b)

print(a is c)
```

**Output:**

```text
True

True
```

#### 6. Membership Operators

"in" and "not in" are the membership operator used to test whether a value or variable is in a sequence.

**Example:**

```python
a = [10,20,30,40]

value = 10

print(value in a)
```

**Output:**

```text
True
```

#### 7. Assignment Operators

Assignment Operators are used to assign values to the variables.

**Example:**

```python
a = 10

b = a

print(b)

b += a

print(b)

b -= a

print(b)

b *= a

print(b)
```

**Output:**

```text
10

20

10

100
```

#### 8. Ternary Operators

Ternary operator also known as conditional expressions. It simply allows testing a condition in a single line replacing the multiline if-else, making the code compact.

**Syntax:**

```python
[on_true] if [expression] else [on_false]
```

**Example:**

```python
a,b = 10,20

min = a if a < b else b

print(min)
```

**Output:**

```text
10
```

---

## Type()

type() function is used to check data type of variable.

**Example:**

```python
a = 55

name = "Vrushti"

print(type(a))

print(type(name))
```

**Output:**

```text
<class 'int'>

<class 'str'>
```
