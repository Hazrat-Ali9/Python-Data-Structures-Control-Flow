# 🐍 Python Data Structures & Control Flow

---

## 📌 Overview

**Python Data Structures & Control Flow** is a practical programming knowledge hub designed to develop strong Python fundamentals through structured learning, hands-on coding, and problem-solving exercises.

This repository explores how Python stores, organizes, processes, and manipulates data while controlling program execution through conditions, loops, functions, and logical expressions.

It covers essential built-in data structures, including lists, tuples, sets, dictionaries, strings, and nested collections, alongside control-flow techniques such as conditional branching, iteration, loop control, and exception handling.

The primary objective is to build a strong foundation for advanced Python programming, Data Structures and Algorithms (DSA), competitive programming, backend development, and AI/ML engineering.

## 🎯 Learning Objectives

- Understand Python programming fundamentals.
- Master conditional statements and logical operators.
- Learn loops and iteration techniques.
- Work with Python lists, tuples, sets, and dictionaries.
- Understand strings and sequence manipulation.
- Process nested and multidimensional data structures.
- Implement searching and sorting techniques.
- Write reusable functions and modular programs.
- Understand algorithmic complexity.
- Develop structured problem-solving skills.
- Apply Python fundamentals to real-world programming problems.

## 🧠 1. Python Control Flow Fundamentals

Control flow determines the order in which instructions execute within a program.

### Conditional Statements

Python provides `if`, `elif`, and `else` for decision-making.

```python
age = 22

if age >= 18:
    print("You are eligible.")
elif age >= 13:
    print("You are a teenager.")
else:
    print("You are a child.")
```

### Multiple Conditions

```python
username = "hazrat"
password = "python123"

if username == "hazrat" and password == "python123":
    print("Login successful")
else:
    print("Invalid credentials")
```

### Logical Operators

| Operator | Meaning | Example |
|---|---|---|
| `and` | Both conditions must be true | `a > 0 and b > 0` |
| `or` | At least one condition is true | `a > 0 or b > 0` |
| `not` | Reverses a Boolean value | `not is_active` |

### Match-Case Statements

```python
def get_day(day):
    match day:
        case 1:
            return "Monday"
        case 2:
            return "Tuesday"
        case 3:
            return "Wednesday"
        case _:
            return "Invalid day"


print(get_day(2))
```

## 🔁 2. Loops & Iteration

Loops execute a block of code repeatedly.

### For Loop

```python
for number in range(1, 6):
    print(number)
```

### While Loop

```python
count = 1

while count <= 5:
    print(count)
    count += 1
```

### Nested Loops

```python
for row in range(1, 4):
    for column in range(1, 4):
        print(row, column)
```

### Loop Control Statements

**Break:**

```python
for number in range(1, 10):
    if number == 5:
        break

    print(number)
```

**Continue:**

```python
for number in range(1, 6):
    if number == 3:
        continue

    print(number)
```

**Pass:**

```python
for number in range(5):
    if number == 2:
        pass

    print(number)
```

### Enumerate

```python
languages = ["Python", "JavaScript", "C++"]

for index, language in enumerate(languages):
    print(index, language)
```

### Zip

```python
names = ["Ali", "Rahim", "Karim"]
scores = [90, 85, 95]

for name, score in zip(names, scores):
    print(name, score)
```

## 📦 3. Python Lists

Lists are ordered, mutable collections that allow duplicate values.

### List Operations

```python
numbers = [10, 20, 30, 40]

numbers.append(50)
numbers.insert(1, 15)
numbers.remove(30)

last_value = numbers.pop()

print(numbers)
print(last_value)
```

### List Slicing

```python
numbers = [10, 20, 30, 40, 50, 60]

print(numbers[1:4])
print(numbers[:3])
print(numbers[::2])
print(numbers[::-1])
```

### List Comprehension

```python
numbers = [1, 2, 3, 4, 5, 6]

squares = [number ** 2 for number in numbers]

even_numbers = [
    number
    for number in numbers
    if number % 2 == 0
]

print(squares)
print(even_numbers)
```

### Nested Lists

```python
matrix = [
    [1, 2, 3],
    [4, 5, 6],
    [7, 8, 9]
]

for row in matrix:
    for value in row:
        print(value, end=" ")

    print()
```

### List-Based Problem Solving

```python
def find_largest(numbers):
    if not numbers:
        raise ValueError("List cannot be empty")

    largest = numbers[0]

    for number in numbers:
        if number > largest:
            largest = number

    return largest


print(find_largest([12, 45, 23, 67, 34]))
```

## 🔒 4. Python Tuples

Tuples are ordered, immutable collections.

```python
coordinates = (10, 20)

print(coordinates[0])
print(coordinates[1])
```

### Tuple Unpacking

```python
person = ("Hazrat Ali", 22, "Python Developer")

name, age, profession = person

print(name)
print(age)
print(profession)
```

### Tuple Applications

- Representing fixed records.
- Returning multiple values from functions.
- Storing immutable sequences.
- Using hashable tuples as dictionary keys.

## 🎯 5. Python Sets

Sets store unique elements and support mathematical set operations.

```python
numbers = {1, 2, 3, 3, 4, 5}

print(numbers)
```

### Set Operations

```python
A = {1, 2, 3, 4}
B = {3, 4, 5, 6}

print(A | B)  # Union
print(A & B)  # Intersection
print(A - B)  # Difference
print(A ^ B)  # Symmetric difference
```

### Remove Duplicates

```python
numbers = [1, 2, 2, 3, 4, 4, 5]

unique_numbers = list(set(numbers))

print(unique_numbers)
```

Note: Sets do not guarantee a particular display order. Use an order-preserving approach if original ordering matters.

## 🗂️ 6. Python Dictionaries

Dictionaries store data as key-value pairs.

### Dictionary Fundamentals

```python
student = {
    "name": "Hazrat Ali",
    "department": "CSE",
    "language": "Python",
    "score": 95
}

print(student["name"])
print(student.get("score"))
```

### Dictionary Operations

```python
student["university"] = "University of Scholars"

student.update({
    "score": 98,
    "status": "Active"
})

student.pop("language")

for key, value in student.items():
    print(key, value)
```

### Dictionary Comprehension

```python
numbers = [1, 2, 3, 4, 5]

square_map = {
    number: number ** 2
    for number in numbers
}

print(square_map)
```

### Frequency Counter

```python
def frequency_counter(values):
    frequency = {}

    for value in values:
        frequency[value] = frequency.get(value, 0) + 1

    return frequency


print(frequency_counter([1, 2, 2, 3, 3, 3, 4]))
```

## 🔤 7. Python Strings

Strings are immutable sequences of Unicode characters.

### String Operations

```python
text = "Python Programming"

print(text.upper())
print(text.lower())
print(text.title())
print(text.replace("Python", "Advanced Python"))
print(text.split())
```

### String Slicing

```python
language = "Python"

print(language[0])
print(language[-1])
print(language[1:4])
print(language[::-1])
```

### Palindrome Checker

```python
def is_palindrome(text):
    normalized = "".join(
        char.lower()
        for char in text
        if char.isalnum()
    )

    return normalized == normalized[::-1]


print(is_palindrome("Madam"))
print(is_palindrome("Hello"))
```

### Anagram Checker

```python
def is_anagram(first, second):
    normalize = lambda text: sorted(
        char.lower()
        for char in text
        if char.isalnum()
    )

    return normalize(first) == normalize(second)


print(is_anagram("listen", "silent"))
```

## 🧩 8. Functions & Modular Programming

Functions make programs reusable, organized, and maintainable.

### Basic Function

```python
def calculate_sum(a, b):
    return a + b


print(calculate_sum(10, 20))
```

### Default Arguments

```python
def greet(name, message="Welcome"):
    return f"{message}, {name}!"


print(greet("Hazrat"))
```

### Variable-Length Arguments

```python
def calculate_total(*numbers):
    return sum(numbers)


print(calculate_total(10, 20, 30, 40))
```

### Keyword Arguments

```python
def create_profile(**details):
    return details


profile = create_profile(
    name="Hazrat Ali",
    role="Developer",
    language="Python"
)

print(profile)
```

### Lambda Functions

```python
square = lambda number: number ** 2

print(square(5))
```

### Recursive Functions

```python
def factorial(number):
    if number < 0:
        raise ValueError("Number must be non-negative")

    if number <= 1:
        return 1

    return number * factorial(number - 1)


print(factorial(5))
```

## 🔍 9. Searching Algorithms

Searching algorithms locate elements within a collection.

### Linear Search

```python
def linear_search(numbers, target):
    for index, number in enumerate(numbers):
        if number == target:
            return index

    return -1


print(linear_search([10, 20, 30, 40], 30))
```

Time Complexity: O(n)

### Binary Search

Binary search works on sorted collections.

```python
def binary_search(numbers, target):
    left = 0
    right = len(numbers) - 1

    while left <= right:
        mid = left + (right - left) // 2

        if numbers[mid] == target:
            return mid

        if numbers[mid] < target:
            left = mid + 1
        else:
            right = mid - 1

    return -1


numbers = [10, 20, 30, 40, 50]

print(binary_search(numbers, 40))
```

Time Complexity: O(log n)

## 🔃 10. Sorting Algorithms

Sorting organizes data into a particular order.

### Bubble Sort

```python
def bubble_sort(numbers):
    arr = numbers.copy()

    for i in range(len(arr)):
        swapped = False

        for j in range(0, len(arr) - i - 1):
            if arr[j] > arr[j + 1]:
                arr[j], arr[j + 1] = arr[j + 1], arr[j]
                swapped = True

        if not swapped:
            break

    return arr


print(bubble_sort([5, 2, 8, 1, 9]))
```

Average/Worst Time Complexity: O(n²)

### Python Built-in Sorting

```python
numbers = [5, 2, 8, 1, 9]

print(sorted(numbers))

numbers.sort(reverse=True)

print(numbers)
```

Python's built-in sorting uses Timsort, with O(n log n) worst-case time complexity.

## 📚 11. Essential Built-in Data Structures

| Structure | Ordered | Mutable | Duplicates | Typical Use |
|---|---|---|---|---|
| List | Yes | Yes | Yes | Dynamic sequences |
| Tuple | Yes | No | Yes | Fixed collections |
| Set | No guaranteed order | Yes | No | Uniqueness and membership |
| Dictionary | Yes (insertion order) | Yes | Keys are unique | Key-value mapping |
| String | Yes | No | Yes | Text processing |

### Choosing the Right Data Structure

- Use a list for ordered collections that change.
- Use a tuple for fixed sequences.
- Use a set for uniqueness and membership checks.
- Use a dictionary for fast key-based lookups.
- Use a string for text representation.

## ⚙️ 12. Stack & Queue Fundamentals

### Stack — LIFO

Last In, First Out.

```python
stack = []

stack.append(10)
stack.append(20)
stack.append(30)

print(stack.pop())
print(stack)
```

### Queue — FIFO

First In, First Out.

```python
from collections import deque

queue = deque()

queue.append(10)
queue.append(20)
queue.append(30)

print(queue.popleft())
print(queue)
```

### When to Use Them

| Structure | Application |
|---|---|
| Stack | Undo functionality |
| Stack | Expression evaluation |
| Stack | Depth-First Search |
| Queue | Task scheduling |
| Queue | Breadth-First Search |
| Queue | Message processing |

## 🧮 13. Algorithmic Complexity

Big-O notation describes how an algorithm's resource requirements grow as input size increases.

| Complexity | Name | Example |
|---|---|---|
| O(1) | Constant | List indexing |
| O(log n) | Logarithmic | Binary search |
| O(n) | Linear | Linear search |
| O(n log n) | Linearithmic | Efficient comparison sorting |
| O(n²) | Quadratic | Nested-loop comparison |
| O(2ⁿ) | Exponential | Naive recursive Fibonacci |

### Example: Constant-Time Lookup

```python
student = {
    "name": "Hazrat Ali",
    "score": 95
}

print(student["score"])
```

Dictionary lookup is O(1) on average.

## 🧠 14. Practical Problem-Solving Challenges

Practice these programming problems to improve logical thinking.

1. Find the maximum and minimum elements.
2. Calculate the sum of an array.
3. Reverse a list without using `reverse()`.
4. Remove duplicate elements.
5. Find the second-largest element.
6. Count even and odd numbers.
7. Check whether a number is prime.
8. Generate Fibonacci numbers.
9. Check whether a string is a palindrome.
10. Count character frequencies.
11. Find common elements between two lists.
12. Merge two sorted arrays.
13. Implement binary search.
14. Find two numbers that add up to a target.
15. Group words by their anagram signatures.

## 🧪 15. Unit Testing with Pytest

Testing helps verify that individual functions produce expected results.

Install:

```bash
pip install pytest
```

Create `test_algorithms.py`:

```python
from algorithms import binary_search, factorial


def test_binary_search_found():
    assert binary_search([10, 20, 30, 40], 30) == 2


def test_binary_search_not_found():
    assert binary_search([10, 20, 30, 40], 50) == -1


def test_factorial():
    assert factorial(5) == 120


def test_factorial_zero():
    assert factorial(0) == 1
```

Run:

```bash
pytest -v
```

## 📁 16. Recommended Repository Structure

```text
Python-Data-Structures-Control-Flow/
│
├── README.md
│
├── control-flow/
│   ├── conditional-statements.py
│   ├── logical-operators.py
│   ├── for-loops.py
│   ├── while-loops.py
│   └── loop-control.py
│
├── data-structures/
│   ├── lists.py
│   ├── tuples.py
│   ├── sets.py
│   ├── dictionaries.py
│   ├── strings.py
│   └── nested-collections.py
│
├── functions/
│   ├── basic-functions.py
│   ├── lambda-functions.py
│   └── recursion.py
│
├── algorithms/
│   ├── searching/
│   ├── sorting/
│   └── complexity/
│
├── problem-solving/
│   ├── arrays/
│   ├── strings/
│   ├── mathematics/
│   └── collections/
│
├── stack-queue/
│   ├── stack.py
│   └── queue.py
│
├── tests/
│   └── test_algorithms.py
│
└── projects/
    ├── student-management/
    ├── expense-tracker/
    └── inventory-system/
```

## 💡 17. Real-World Mini Projects

### 1. Student Management System
- Store student information.
- Calculate grades and averages.
- Search and update student records.
- Use lists and dictionaries.

### 2. Expense Tracker
- Record income and expenses.
- Categorize transactions.
- Calculate total spending.
- Generate summary reports.

### 3. Inventory Management System
- Manage product records.
- Track stock quantities.
- Search products.
- Calculate inventory value.

### 4. Quiz Application
- Store questions and answers.
- Validate user responses.
- Calculate scores.
- Display final results.

### 5. Contact Management System
- Add and remove contacts.
- Search by name or phone.
- Update contact information.
- Store records using dictionaries.

## 🗺️ 18. Learning Roadmap

- [ ] Python syntax and variables
- [ ] Data types and operators
- [ ] Conditional statements
- [ ] Logical expressions
- [ ] For and while loops
- [ ] Break, continue, and pass
- [ ] Lists and list comprehension
- [ ] Tuples and unpacking
- [ ] Sets and set operations
- [ ] Dictionaries and dictionary comprehension
- [ ] String manipulation
- [ ] Functions and lambda expressions
- [ ] Recursion
- [ ] Searching algorithms
- [ ] Sorting algorithms
- [ ] Stack and queue
- [ ] Big-O complexity
- [ ] Problem-solving challenges
- [ ] Unit testing
- [ ] Real-world Python projects

## 📚 19. Learning Resources

- [Python Official Documentation](https://docs.python.org/3/)
- [Python Tutorial](https://docs.python.org/3/tutorial/)
- [Python Data Structures](https://docs.python.org/3/tutorial/datastructures.html)
- [Python Built-in Types](https://docs.python.org/3/library/stdtypes.html)
- [Python Collections](https://docs.python.org/3/library/collections.html)
- [Python Algorithms and Complexity](https://wiki.python.org/moin/TimeComplexity)
- [Pytest Documentation](https://docs.pytest.org/)

## 🤝 Contributing

Contributions are welcome!

You can contribute by:

- Adding Python examples.
- Improving explanations.
- Sharing new problem-solving techniques.
- Adding algorithm implementations.
- Improving code quality and readability.
- Creating practical mini projects.
- Reporting issues and suggesting improvements.

### Contribution Workflow

1. Fork this repository.
2. Create a feature branch.
3. Add or improve code examples.
4. Test your changes.
5. Submit a pull request.

## 👨‍💻 Author

**Hazrat Ali**  

Software Engineer | Full-Stack Developer | Python Programmer | AI/ML Researcher

- GitHub: [@Hazrat-Ali9](https://github.com/Hazrat-Ali9)
- Portfolio: [hazratali.dev](https://hazratali.dev/)
- LinkedIn: [Hazrat Ali](https://www.linkedin.com/in/hazratali9/)

---
