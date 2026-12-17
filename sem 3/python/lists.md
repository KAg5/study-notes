# Define a List.

## Introduction

A **List** is a built-in data structure in Python that stores an **ordered and mutable collection of elements** within **square brackets `[ ]`**. It is widely used to store and manage collections of related data.

**Example:**

```python
fruits = ["Apple", "Banana", "Mango"]
```

## Characteristics of Lists

1. **Ordered Collection:** Elements are stored in a definite order. Each element has its own position.
2. **Mutable:** A list can be changed after it is created. Elements can be added, removed or modified.
3. **Different Data Types:** A list can store integers, floating-point numbers, strings, Boolean values, objects and other lists.  
    **Example:** `mixed = [10, "Python", True, 25.6]`
4. **Allows Duplicate Values:** The same value can appear more than once.  
    **Example:** `[10, 20, 10]`
5. **Supports Indexing:** An element is accessed using its index number. Indexing starts from **0**. Negative indexing starts from **-1**, which represents the last element.
6. **Dynamic Size:** The size of a list can increase or decrease during program execution.

## Functions, Methods and Operations

7. **List Functions:** Functions are used to get information from a list.
    - `len()` returns the total number of elements.
    - `max()` and `min()` return the largest and smallest values.
    - `sum()` returns the total of numeric values.
    - `sorted()` returns a sorted list.
8. **Adding Elements:** Python provides methods to add new elements.
    - `append()` adds an element at the end.
    - `insert()` adds an element at a specific position.
    - `extend()` adds the elements of another list.
9. **Removing Elements:** Elements can be removed when they are no longer required.
    - `remove()` removes a specified value.
    - `pop()` removes an element by its index.
    - `clear()` removes all elements.
10. **Other List Methods:** These methods help to manage list data.
    - `sort()` sorts the list and `reverse()` reverses it.
    - `count()` counts the occurrences of a value.
    - `index()` finds the position of a value.
    - `copy()` creates a copy of the list.
11. **List Operations:** Operators can be used with lists.
    - `+` performs **concatenation**, which joins lists.
    - `*` performs **repetition**.
    - `in` and `not in` check **membership**.

## Slicing, Nesting and Applications

12. **List Slicing:** Slicing extracts a specific part of a list and returns a **new list**. The syntax is `list_name[start:stop:step]`. The **start** index is included and the **stop** index is excluded. The **step** gives the interval between elements.

```python
numbers = [10, 20, 30, 40]
print(numbers[1:3])     # Output: [20, 30]
```

13. **Nested List:** A list inside another list is called a **Nested List**. It can be used for matrices and student databases.

```python
students = [["Ram", 90], ["Shyam", 85]]
print(students[1][0])   # Output: Shyam
```

14. **Applications:** Lists are used in **student attendance systems**, **shopping carts**, **to-do list applications**, **playlist management** and **online examinations**.

## Conclusion

A **List** is a flexible data structure that makes it easy to **store, access and modify** a collection of data.

---

## Quick Recall

_For revision only. Do not write this in the exam._

- **Definition:** Ordered, mutable, `[ ]`
- **Characteristics:** Ordered, Mutable, Mixed data, Duplicates, Indexing, Dynamic (**memory line: "OM MDID"**)
- **Functions:** `len`, `max`, `min`, `sum`, `sorted`
- **Add:** `append`, `insert`, `extend`
- **Remove:** `remove`, `pop`, `clear`
- **Manage:** `sort`, `reverse`, `count`, `index`, `copy`
- **Operations:** `+`, `*`, `in`, `not in`
- **Slicing:** `start:stop:step`
- **Nested:** List inside list
- **Applications:** Attendance, Cart, To-do, Playlist, Exam

# Explain List slicing with an example.

## Introduction

**List slicing** is a technique used to **extract a specific portion (sub-list)** from a list using the **colon (`:`) operator**. It retrieves multiple elements at once and returns a **new list** without modifying the original list.

## Syntax and Parameters

```python
list_name[start : stop : step]
```

1. **Start:** It is the index where slicing begins. This element is **included**. If omitted, slicing starts from the beginning (index 0).
2. **Stop:** It is the index where slicing ends. This element is **excluded**. If omitted, slicing continues to the end of the list.
3. **Step:** It is the **interval** between selected elements. Its default value is **1**.

## Indexing in List Slicing

Consider the following list:

```python
students = ["Shubhangi", "Rahul", "Priya", "Amit", "Sneha", "Riya"]
```

4. **Positive Indexing:** It counts from **left to right**, starting at **0**. Here, the indexes are **0 to 5**.
5. **Negative Indexing:** It counts from **right to left**, starting at **-1**. Here, `-1` is `"Riya"` and `-6` is `"Shubhangi"`.

## Examples of List Slicing

6. **Slice from Start to Stop:** Selects elements from index 1 up to index 3. Index 4 is excluded.

```python
print(students[1:4])
# Output: ['Rahul', 'Priya', 'Amit']
```

7. **Slice from Beginning:** When **start is omitted**, slicing begins at index 0.

```python
print(students[:3])
# Output: ['Shubhangi', 'Rahul', 'Priya']
```

8. **Slice up to End:** When **stop is omitted**, slicing continues to the last element.

```python
print(students[2:])
# Output: ['Priya', 'Amit', 'Sneha', 'Riya']
```

9. **Copy Entire List:** When both **start and stop are omitted**, a copy of the list is created.

```python
print(students[:])
# Output: ['Shubhangi', 'Rahul', 'Priya', 'Amit', 'Sneha', 'Riya']
```

10. **Slice with Step Value:** A step of **2** selects every second element.

```python
print(students[0:6:2])
# Output: ['Shubhangi', 'Priya', 'Sneha']
```

11. **Slice with Negative Index:** A start of **-3** selects the last three elements.

```python
print(students[-3:])
# Output: ['Amit', 'Sneha', 'Riya']
```

12. **Reverse a List:** A step of **-1** returns the elements in **reverse order**.

```python
print(students[::-1])
# Output: ['Riya', 'Sneha', 'Amit', 'Priya', 'Rahul', 'Shubhangi']
```

## Importance of List Slicing

13. **Multiple Element Access:** It retrieves a group of elements in a single statement.
14. **Original List Remains Safe:** Slicing produces a new list, so the original list is **not modified**.

## Conclusion

**List slicing** provides a simple way to **extract, copy and reverse** list elements using `start`, `stop` and `step`.

---

## Quick Recall

_For revision only. Do not write this in the exam._

- **Definition:** Extract sub-list, `:`, new list
- **Syntax:** `[start:stop:step]`
- **Rule:** Start included, stop excluded, step default 1
- **Indexing:** Left starts at `0`, right starts at `-1`
- **Examples:**
    - `[1:4]` middle
    - `[:3]` beginning
    - `[2:]` end
    - `[:]` copy
    - `[0:6:2]` alternate
    - `[-3:]` last three
    - `[::-1]` reverse
- **Importance:** Multiple elements, original unchanged


# What is a Nested List?

## Introduction

A **Nested List** is a **list inside another list**. Each inner list can store a group of related values. Nested lists are used to store **multidimensional data**.

## Structure of a Nested List

**Example:**

```python
students = [
    ["Ram", 90],
    ["Shyam", 85],
    ["Rita", 95]
]
```

1. **Outer List:** It is the **main list** that contains all the inner lists. Here, `students` is the outer list.
2. **Inner List:** It is a list stored as an **element of the outer list**. Here, `["Ram", 90]` is an inner list.
3. **Related Data:** Each inner list keeps connected information together, such as a student's **name and marks**.

## Accessing Elements

4. **Two Indexes:** An individual element is accessed using two indexes.

```python
list_name[outer_index][inner_index]
```

5. **Outer Index:** The first index selects the **inner list**. Indexing starts from **0**.

```python
print(students[1])        # Output: ['Shyam', 85]
```

6. **Inner Index:** The second index selects an **element inside that list**.

```python
print(students[1][0])     # Output: Shyam
print(students[1][1])     # Output: 85
```

## Working with Nested Lists

7. **Modifying Elements:** Lists are **mutable**, so values in a nested list can be changed.

```python
students[1][1] = 88
print(students[1])        # Output: ['Shyam', 88]
```

8. **Adding an Inner List:** The `append()` method adds a new inner list at the end.

```python
students.append(["Amit", 80])
```

9. **Traversing a Nested List:** A `for` loop can be used to access each inner list one by one.

```python
for record in students:
    print(record[0], record[1])
```

## Applications of Nested Lists

10. **Matrix:** It stores values in **rows and columns**.

```python
matrix = [[1, 2], [3, 4]]
```

11. **Student Database:** It stores details such as the **names and marks** of multiple students.
12. **Shopping Cart:** It can store each product with related details, such as its **name and price**.
13. **Game Boards:** It represents positions on a board using **rows and columns**.

## Conclusion

A **Nested List** helps to **organize related and multidimensional data** within a single list.

---

## Quick Recall

_For revision only. Do not write this in the exam._

- **Definition:** List inside list, multidimensional data
- **Structure:** Outer list, inner list, related data
- **Access:** `list[outer][inner]`, starts at `0`
- **Example:** `students[1][0]` gives `Shyam`
- **Operations:** Modify, `append()`, `for` loop
- **Applications:** Matrix, Student database, Shopping cart, Game boards (**"MSSG"**)



# Differentiate between List and Tuple.

## Introduction

A **List** is an **ordered and mutable** collection of elements enclosed within **square brackets `[ ]`**. A **Tuple** is an **ordered and immutable** collection of elements enclosed within **parentheses `( )`**.

**Examples:**

```python
fruits = ["Apple", "Banana", "Mango"]     # List
colors = ("Red", "Blue", "Green")         # Tuple
```

## Differences between List and Tuple

|No.|Basis|List|Tuple|
|---|---|---|---|
|1|**Mutability**|It is **mutable** and can be changed after creation.|It is **immutable** and cannot be changed after creation.|
|2|**Syntax**|Elements are written within **`[ ]`**.|Elements are written within **`( )`**.|
|3|**Adding Elements**|New elements can be added.|New elements cannot be added.|
|4|**Removing Elements**|Existing elements can be removed.|Existing elements cannot be removed.|
|5|**Modifying Elements**|An element can be replaced with a new value.|An element cannot be replaced.|
|6|**Speed**|It is comparatively **slower**.|It is comparatively **faster**.|
|7|**Memory**|It is less **memory-efficient**.|It is more **memory-efficient**.|
|8|**Methods**|It has many methods such as `append()`, `remove()` and `sort()`.|It has limited methods such as `count()` and `index()`.|
|9|**Use**|It is used for data that **may change**.|It is used for **fixed or constant data**.|
|10|**Applications**|Shopping cart, to-do list and playlist.|GPS coordinates, RGB color values and names of months.|

## Example of Mutability

**List allows modification:**

```python
numbers = [10, 20, 30]
numbers[0] = 50
print(numbers)     # Output: [50, 20, 30]
```

**Tuple does not allow modification:**

```python
numbers = (10, 20, 30)
numbers[0] = 50    # TypeError
```

## Similarities between List and Tuple

1. **Ordered:** Both maintain the order of elements.
2. **Duplicate Values:** Both allow the same value to appear more than once.
3. **Different Data Types:** Both can store values such as integers, strings and Boolean values.
4. **Common Functions:** Both support `len()`, `max()`, `min()` and `sum()`. The `max()` and `min()` values must be comparable, and `sum()` is used for numeric values.

## Conclusion

Use a **List** when data needs to be **changed**, and a **Tuple** when data should remain **fixed**.

---

## Quick Recall

_For revision only. Do not write this in the exam._

- **Main difference:** List is mutable `[ ]`, Tuple is immutable `( )`
- **Changes:** Add, Remove, Modify (**List yes, Tuple no**)
- **Performance:** Tuple is faster and saves memory
- **Methods:** List has many, Tuple has `count()` and `index()`
- **Use:** List for changing data, Tuple for fixed data
- **Applications:** Cart, To-do, Playlist / GPS, RGB, Months
- **Example:** List updates, Tuple gives `TypeError`
- **Similarities:** Ordered, Duplicates, Mixed data, Common functions


# Define Dictionary.

## Introduction

A **Dictionary** is a built-in data structure in Python that stores data in the form of **key-value pairs** within **curly braces `{}`**. Each **key is unique** and is associated with a corresponding **value**.

**Syntax:**

```python
dictionary_name = {"key1": value1, "key2": value2}
```

**Example:**

```python
student = {"Name": "Shubhangi", "Marks": 90}
```

## Characteristics of Dictionaries

1. **Key-Value Pairs:** Data is stored as pairs. A colon (`:`) separates each key from its value, and commas separate the pairs.
2. **Unique Keys:** Keys **cannot be duplicated** and must be **immutable**, such as strings or numbers.
3. **Flexible Values:** Values can be duplicated and can be of **any data type**, including lists, tuples and other dictionaries.
4. **Mutable:** Items can be **added, updated or removed** after the dictionary is created.
5. **Access by Key:** Values are accessed using **keys** instead of index numbers.

```python
print(student["Name"])     # Output: Shubhangi
```

## Creating and Modifying Dictionaries

6. **Creating a Dictionary:** It can be created using `{}` or the **`dict()`** function.

```python
student = dict(name="Shubhangi", age=20)
```

7. **Adding an Item:** Assign a value to a **new key**.

```python
student["city"] = "Mumbai"
```

8. **Updating a Value:** Assign a new value to an **existing key**.

```python
student["age"] = 21
```

9. **Deleting an Item:** The **`del`** statement deletes a specified key and its value.

```python
del student["city"]
```

## Operators and Methods

10. **Membership Operators:** `in` and `not in` check whether a **key** is present or absent.

```python
print("name" in student)     # Output: True
```

11. **Finding Length:** `len()` returns the **number of key-value pairs**.
12. **Methods to Access Data:**
    - `keys()` returns all keys.
    - `values()` returns all values.
    - `items()` returns all key-value pairs.
    - `get()` returns the value of a key.
13. **Methods to Manage Data:**
    - `update()` adds or modifies pairs.
    - `pop()` removes a specified key.
    - `popitem()` removes the last item.
    - `clear()` removes all items.
    - `copy()` creates a copy.

## Traversal and Applications

14. **Using a `for` Loop:** A `for` loop with `items()` displays each key and value.

```python
for key, value in student.items():
    print(key, ":", value)
```

15. **Applications:** Dictionaries are used in **student databases**, **contact books**, **banking systems**, **employee management** and **inventory management**.

## Conclusion

A **Dictionary** helps to **store, retrieve and manage related data efficiently** using keys.

---

## Quick Recall

_For revision only. Do not write this in the exam._

- **Definition:** Key-value pairs, `{}`, unique keys
- **Characteristics:** Pairs, Unique keys, Any values, Mutable, Key access
- **Create and modify:** `{}`, `dict()`, Add, Update, `del`
- **Operators:** `in`, `not in`, `len()`
- **Access methods:** `keys`, `values`, `items`, `get`
- **Manage methods:** `update`, `pop`, `popitem`, `clear`, `copy`
- **Traversal:** `for key, value in items()`
- **Applications:** Student, Contact, Bank, Employee, Inventory


# Explain any five Dictionary methods.

## Introduction

A **Dictionary** is a **mutable** data structure that stores data as **key-value pairs**. **Dictionary methods** are built-in functions used to **access, update and remove** dictionary data.

**Consider the following dictionary:**

```python
student = {"name": "Ram", "marks": 90}
```

## 1. keys() Method

1. **Purpose:** The `keys()` method returns **all the keys** of a dictionary.
2. **Syntax:** `dictionary_name.keys()`
3. **Example:**

```python
print(student.keys())
# Output: dict_keys(['name', 'marks'])
```

## 2. values() Method

4. **Purpose:** The `values()` method returns **all the values** of a dictionary.
5. **Syntax:** `dictionary_name.values()`
6. **Example:**

```python
print(student.values())
# Output: dict_values(['Ram', 90])
```

## 3. items() Method

7. **Purpose:** The `items()` method returns **all key-value pairs**. Each pair is shown as a **tuple**.
8. **Syntax:** `dictionary_name.items()`
9. **Example:** It is commonly used with a `for` loop.

```python
for key, value in student.items():
    print(key, ":", value)

# Output:
# name : Ram
# marks : 90
```

## 4. get() Method

10. **Purpose:** The `get()` method returns the **value of a specified key**.
11. **Missing Key:** If the key is absent, it returns **`None`** by default instead of producing an error.
12. **Example:**

```python
print(student.get("name"))    # Output: Ram
print(student.get("age"))     # Output: None
```

## 5. update() Method

13. **Purpose:** The `update()` method **adds new key-value pairs** or **modifies existing values**.
14. **Syntax:** `dictionary_name.update({key: value})`
15. **Example:** Here, `marks` is modified and `city` is added.

```python
student.update({"marks": 95, "city": "Mumbai"})
print(student)
# Output: {'name': 'Ram', 'marks': 95, 'city': 'Mumbai'}
```

## Conclusion

**Dictionary methods** make data **access and modification** simple and efficient.

---

## Quick Recall

_For revision only. Do not write this in the exam._

**Memory line: "KVIGU"**

- **keys():** All keys
- **values():** All values
- **items():** All key-value pairs, tuples, `for` loop
- **get():** Value of a key, missing gives `None`
- **update():** Add or modify pairs



# Write a Python program to create a Dictionary and display all keys and values.

## Introduction

A **Dictionary** stores data as **key-value pairs** within **curly braces `{}`**. All keys and values can be displayed using the **`keys()`**, **`values()`** and **`items()`** methods.

## Program

```python
# Create a dictionary
student = {
    "Name": "Shubhangi",
    "Roll No": 101,
    "Course": "B.Sc. IT",
    "City": "Mumbai"
}

# Display all keys
print("Keys:")
for key in student.keys():
    print(key)

# Display all values
print("\nValues:")
for value in student.values():
    print(value)

# Display all key-value pairs
print("\nKey-Value Pairs:")
for key, value in student.items():
    print(key, ":", value)
```

## Output

```text
Keys:
Name
Roll No
Course
City

Values:
Shubhangi
101
B.Sc. IT
Mumbai

Key-Value Pairs:
Name : Shubhangi
Roll No : 101
Course : B.Sc. IT
City : Mumbai
```

## Explanation of the Program

1. **Creating the Dictionary:** A dictionary named `student` is created using `{}`.
2. **Keys:** `"Name"`, `"Roll No"`, `"Course"` and `"City"` are the keys. Each key is **unique**.
3. **Values:** `"Shubhangi"`, `101`, `"B.Sc. IT"` and `"Mumbai"` are the corresponding values.
4. **keys() Method:** `student.keys()` returns all the keys. The `for` loop prints them one by one.
5. **values() Method:** `student.values()` returns all the values. The `for` loop prints each value.
6. **items() Method:** `student.items()` returns all **key-value pairs**.
7. **for Loop:** In the last loop, `key` receives the key and `value` receives its value during each **iteration**.
8. **print() Function:** It displays the headings and dictionary data. The **`\n`** character inserts a new line.

## Conclusion

The **`keys()`, `values()` and `items()`** methods with a **`for` loop** provide an easy way to display dictionary data.

---

## Quick Recall

_For revision only. Do not write this in the exam._

- **Create:** `student = {key: value}`
- **Keys:** `for key in student.keys()`
- **Values:** `for value in student.values()`
- **Both:** `for key, value in student.items()`
- **Display:** `print()`
- **Memory line:** **"Create, Keys, Values, Items"**