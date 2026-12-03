# Input, Output, String Formatting and Type Casting

---

## print()

print() function allows us to display text, variables and expressions on the console.  (Expressions means any combination of values, variables and function calls that evaluates to a single value.)

### Syntax

```python
print(object,sep=' ',end='\n',file=None,flush=False)
```

- **objects:** Values that we want to display.
- **sep:** Separates multiple values. Default is a space ( ).
- **end:** Specifies what to print at the end. Default is a newline (\n).
- **file:** Specifies where to print the output.
- **flush:** Specifies whether the output buffer should be flushed immediately.

### Example

```python
print("Hello World")
```

### Printing Variables

We can print multiple variables by separating them with commas.

**Example:**

```python
name = "Vrushti"
age = 21
print("My name is",name,"I am",age,"years old")
```

### sep parameter

```python
print("Python", "Java", "PHP", sep="-")

print(10, 20, 30, sep=",")

print("Hello", "World", sep=" ")
```

### end parameter

```python
print("Hello", end="")

print("Python")
```

**Output:**

```text
HelloPython
```

---

## input()

input() function is used to take user input. By default, it returns the user input in form of a string.

**Example:**

```python
name = input("Enter your name")
print("Hello,",name,"! Welcome")
```

### Taking Different types of User Input

We can change the user input from default string type to any other type by typecasting.

**Example:**

```python
i = int(input("How old are you?")
print("Your age is",i)
```

---

## Multiple input

In python we can take multiple inputs from the user in a single line using the input() function with split().

### 1. Using split()

```python
a,b,c = input("Enter Three values:").split()

print(a,b,c)
```

By default, input return string.

### 2. Multiple integer inputs

```python
a,b,c = map(int,input("Enter three values:").split())

print(a,b,c)
```

### 3. Multiple input using list

```python
numbers = list(map(int,input("Enter multiple number").split(",")))

print(numbers)
```

---

## f-string

allows us to insert variables or expressions directly inside a string.

### Syntax

```python
f"variable:{name}"
```

### Example

```python
a = 10

b = 20

print(f "Value a:{a} , value b:{b}")
```

### using expression

```python
print(f "sum: {a+b}")
```

### using f-string with float

```python
price = 20.45353

print(f "price: {price:.2f} ")
```

---

## format()

method is also used to insert variable and values into a string.

### Syntax

```python
"string: {}".format(value)
```

### Example

```python
name = Riya

age = 21

print("Name:{} and age:{}".format(name,age))
```

### Using position argument

```python
print("My name is {0} and I am {1} years old.".format("Riya", 20))
```

### Using named argument

```python
print("My name is {name} and I am {age} years old.".format(name="Riya", age=20))
```

### Using format() with float

```python
price = 99.5678

print("Price: {:.2f}".format(price))
```

---

## Output formatting

| Formatting | Example | Output |
|---|---|---|
| Decimal | `f"{10.567:.2f}"` | `10.57` |
| Left alignment | `f"{'Hi':<5}"` | `Hi` |
| Right alignment | `f"{'Hi':>5}"` | `   Hi` |
| Center alignment | `f"{'Hi':^5}"` | ` Hi  ` |
| Zero padding | `f"{25:05d}"` | `00025` |
| Comma separator | `f"{1000000:,}"` | `1,000,000` |
| Percentage | `f"{0.75:.2%}"` | `75.00%` |

---

## Type Casting

Type casting means converting one data type into another data type.

### For example

```text
int -> string

string -> int

float -> int

int -> float
```

### Example

```python
a = "10"

b = int(a)

print(b)

print(type(b)
```

**Output:**

```text
10

<class 'int'>
```

### Types of Type Casting

#### 1. Implicit Type Casting

Python automatically converts one data type into another.

**Example:**

```python
a = 10
b = 5.5

c = a + b
print(c)
print(type(c))
```

**Output:**

```text
15.5
<class 'float'>
```

#### 2. Explicit Type Casting

When the programmer manually converts one data type into another. it is called explicit type casting.

**Example:**

```python
a = 10.5

b = int(a)


print(b)

print(type(b)
```

**Output:**

```text
10.5

<class 'float'>
```
