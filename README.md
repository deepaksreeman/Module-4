# Module 4 - Python Programs

This README brings together five programs on classes, dictionaries, exception handling, and files.

## Contents

1. [Circle Area with a Class](#1-circle-area-with-a-class)
2. [Merge Two Dictionaries](#2-merge-two-dictionaries)
3. [Sort a Dictionary](#3-sort-a-dictionary)
4. [Handle an Index Error](#4-handle-an-index-error)
5. [Count Lines Not Starting with `T`](#5-count-lines-not-starting-with-t)

---

## 1. Circle Area with a Class

### Aim

To calculate the area of a circle using a class named `cse` and a method named `mech`.

### Procedure

1. Define the `cse` class and its `mech` method.
2. Read the circle's radius.
3. Calculate the area using `pi * radius ** 2`.
4. Create an object and call its method.

### Program

```python
import math


class cse:
    def mech(self, radius):
        area = math.pi * radius ** 2
        print(area)


radius = float(input())
circle = cse()
circle.mech(radius)
```

### Output

```text
Input:
5

Output:
78.53981633974483
```

### Result

The program executes successfully and produces the expected output.

---

## 2. Merge Two Dictionaries

### Aim

To merge two dictionaries, with values from the second dictionary taking precedence for duplicate keys.

### Procedure

1. Define two dictionaries.
2. Use dictionary unpacking to combine them.
3. Print the merged dictionary.

### Program

```python
dict1 = {"a": 1, "b": 2}
dict2 = {"b": 3, "c": 4}

merged = {**dict1, **dict2}
print(merged)
```

### Output

```text
{'a': 1, 'b': 3, 'c': 4}
```

### Result

The program executes successfully and produces the expected output.

---

## 3. Sort a Dictionary

### Aim

To sort a dictionary alphabetically by its keys and by its values.

### Procedure

1. Define a dictionary of names and scores.
2. Sort its items by key and convert the result back to a dictionary.
3. Sort its items by value and convert the result back to a dictionary.
4. Print both sorted dictionaries.

### Program

```python
scores = {"Maya": 82, "Arun": 95, "Zoe": 76}

sorted_by_key = dict(sorted(scores.items()))
sorted_by_value = dict(sorted(scores.items(), key=lambda item: item[1]))

print("Sorted by keys:", sorted_by_key)
print("Sorted by values:", sorted_by_value)
```

### Output

```text
Sorted by keys: {'Arun': 95, 'Maya': 82, 'Zoe': 76}
Sorted by values: {'Zoe': 76, 'Maya': 82, 'Arun': 95}
```

### Result

The program executes successfully and produces the expected output.

---

## 4. Handle an Index Error

### Aim

To handle an `IndexError` raised when trying to access an element outside a list's range.

### Procedure

1. Define a list of integers.
2. Try to access an index outside the list's range.
3. Catch `IndexError` and print a clear message.

### Program

```python
list1 = [10, 20, 30]

try:
    print(list1[5])
except IndexError:
    print("You're out of list range")
```

### Output

```text
You're out of list range
```

### Result

The program executes successfully and produces the expected output.

---

## 5. Count Lines Not Starting with `T`

### Aim

To count the lines in `story.txt` that do not start with the letter `T`.

### Procedure

1. Open `story.txt` in read mode.
2. Initialize a counter to zero.
3. For each line, increment the counter if it does not start with `T`.
4. Print the counter.

### Program

```python
count = 0

with open("story.txt", "r", encoding="utf-8") as file:
    for line in file:
        if not line.startswith("T"):
            count += 1

print(count)
```

### Sample `story.txt`

```text
The sun is bright.
A bird sings.
The sky is blue.
Trees sway.
```

### Output

```text
1
```

### Result

The program executes successfully and produces the expected output.
