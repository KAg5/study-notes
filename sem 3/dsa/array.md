## Define an Array and Explain Its Characteristics — 7 Marks

### Introduction — Definition

An **array** is a **linear data structure** that stores a collection of elements of the **same data type** in **contiguous memory locations**. Each element is accessed using an **index or subscript**.

### Characteristics of an Array

**1. Same Data Type**

- An array stores elements of the **same data type**.
    
- Example: `A = [10, 20, 30, 40, 50]` stores integer values.
    

**2. Contiguous Memory Allocation**

- Array elements are stored in **consecutive memory locations**.
    
- Since memory is linear, elements are stored one after another.
    
- Example:
    

```text
A = [10] [20] [30] [40] [50]
      0    1    2    3    4    ← Index
```

**3. Index-Based Access**

- Each element is identified by an **index** or **subscript**.
    
- In the example above:
    
    - `A[0] = 10`
        
    - `A[2] = 30`
        
    - `A[4] = 50`
        

**4. Fixed Size**

- An array generally has a **fixed size**, which means its allocated size cannot be easily changed during execution.
    
- If the allocated size is larger than required, **memory may be wasted**.
    

**5. Direct / Random Access**

- Elements can be accessed directly using their index.
    
- Therefore, arrays provide **fast access** compared with linked lists.
    

**6. Insertion and Deletion Are Costly**

- Insertion or deletion at a particular position may require **shifting elements**.
    
- Therefore, these operations are comparatively costly.
    
- Example:
    

```text
Before:  10  20  30  40
Insert 25 at index 2

After:   10  20  25  30  40
                     ↑
              Elements shifted
```

**7. Supports Various Operations and Types**

- Common array operations include **traversal, insertion, deletion, searching, sorting, and merging**.
    
- Arrays can be **one-dimensional, two-dimensional, or multi-dimensional**.
    

### Example

Consider:

```text
Array A = [10, 20, 30, 40, 50]

Index:    0   1   2   3   4
Value:   10  20  30  40  50
```

Here, all elements are integers, stored in **contiguous memory**, and can be accessed directly using their **index**.

### Conclusion

Thus, an **array** is a simple and efficient linear data structure, especially suitable for applications requiring **fast direct access** to elements.


## One-Dimensional Array Representation in Memory — 7 Marks

### Introduction — Definition

A **one-dimensional (1-D) array** is a linear collection of elements of the **same data type**, stored in **contiguous memory locations**. Each element is identified and accessed using a single **index or subscript**.

### Memory Representation

In a 1-D array, elements are stored **one after another in consecutive memory locations**. The first element is stored at the **base address**, and the addresses of subsequent elements are obtained by adding the size of each element.

For example:

```text
Array A = [10, 20, 30, 40, 50]

Index:       0       1       2       3       4
           ┌─────┬─────┬─────┬─────┬─────┐
Value:     │ 10  │ 20  │ 30  │ 40  │ 50  │
           └─────┴─────┴─────┴─────┴─────┘
Memory:    1000  1004  1008  1012  1016
```

If each integer occupies **4 bytes**, the elements are stored at addresses separated by 4 bytes.

### Address Calculation

The address of an element in a 1-D array is calculated using:

**LOC(A[i]) = Base(A) + w × (i − LB)**

Where:

- **LOC(A[i])** = Address of the required element
    
- **Base(A)** = Base address of the array
    
- **w** = Size of each element in bytes
    
- **i** = Index of the required element
    
- **LB** = Lower bound of the index
    

### Suitable Example

Given:

- **Base address = 1000**
    
- **Element size = 4 bytes**
    
- **Lower bound = 0**
    
- Find the address of **A[3]**
    

Using the formula:

**LOC(A[3]) = 1000 + 4 × (3 − 0)**

**= 1000 + 12**

**= 1012**

Therefore, the **address of A[3] is 1012**.

### Key Points

1. Elements are stored in **contiguous memory locations**.
    
2. Each element is accessed using an **index**.
    
3. The **base address** is the address of the first element.
    
4. The address of any element can be calculated using its **index and element size**.
    
5. Contiguous storage enables **direct/random access** to array elements.
    

### Conclusion

Thus, one-dimensional arrays use **contiguous memory representation**, allowing the address of any element to be calculated directly and providing **fast access** to stored data.


## Derive the Address Calculation Formula for a One-Dimensional Array — 7 Marks

### Introduction

A **one-dimensional array** stores elements of the same data type in **contiguous memory locations**. Therefore, the address of any element can be calculated using its **base address, index, element size, and lower bound**.

### Derivation of Address Formula

Consider a one-dimensional array:

**A[LB ... UB]**

Where:

- **LB** = Lower Bound
    
- **UB** = Upper Bound
    
- **i** = Index of required element
    
- **Base(A)** = Address of the first element `A[LB]`
    
- **w** = Size of each element in bytes
    

#### Step 1: Address of the First Element

The first element is:

**A[LB]**

Its address is:

**LOC(A[LB]) = Base(A)**

#### Step 2: Number of Elements Before A[i]

Before `A[i]`, there are:

**(i − LB)** elements.

#### Step 3: Memory Occupied Before A[i]

Each element requires **w bytes**.

Therefore, memory occupied by the elements before `A[i]` is:

**(i − LB) × w**

#### Step 4: Address of A[i]

Add this memory offset to the base address:

**LOC(A[i]) = Base(A) + (i − LB) × w**

### Final Address Calculation Formula

[  
\boxed{\text{LOC}(A[i]) = \text{Base}(A) + w(i-LB)}  
]

This is the **address calculation formula for a one-dimensional array**.

### Example

Given:

- **Base(A) = 1000**
    
- **w = 4 bytes**
    
- **LB = 0**
    
- Find the address of **A[3]**
    

Substitute the values:

**LOC(A[3]) = 1000 + 4(3 − 0)**

**= 1000 + 12**

**= 1012**

Therefore,

**Address of A[3] = 1012**.

### Memory Representation

```text
Index:      0       1       2       3       4
          ┌─────┬─────┬─────┬─────┬─────┐
Array:    │ 10  │ 20  │ 30  │ 40  │ 50  │
          └─────┴─────┴─────┴─────┴─────┘
Address:  1000  1004  1008  1012  1016
                              ↑
                            A[3]
```

### Conclusion

Thus, the address of any element in a one-dimensional array is obtained by adding the **offset `(i − LB) × w`** to the **base address**, enabling **direct/random access** to array elements.


## Row-Major and Column-Major Representation of Two-Dimensional Arrays — 7 Marks

### Introduction

A **two-dimensional (2-D) array** is an array arranged in the form of **rows and columns**. Its elements can be stored in memory in two common ways: **row-major order** and **column-major order**.

### Example 2-D Array

Consider the following array:

```text
        Column
          0    1    2
       ┌────┬────┬────┐
Row 0  │ 10 │ 20 │ 30 │
       ├────┼────┼────┤
Row 1  │ 40 │ 50 │ 60 │
       ├────┼────┼────┤
Row 2  │ 70 │ 80 │ 90 │
       └────┴────┴────┘
```

### 1. Row-Major Representation

In **row-major order**, elements are stored **row by row**. All elements of the first row are stored first, followed by the second row, and so on.

For the above array:

```text
Row 0 → 10  20  30
Row 1 → 40  50  60
Row 2 → 70  80  90

Memory order:
10 → 20 → 30 → 40 → 50 → 60 → 70 → 80 → 90
```

Thus, **complete rows are stored sequentially**.

### 2. Column-Major Representation

In **column-major order**, elements are stored **column by column**. All elements of the first column are stored first, followed by the second column, and so on.

For the above array:

```text
Column 0 → 10  40  70
Column 1 → 20  50  80
Column 2 → 30  60  90

Memory order:
10 → 40 → 70 → 20 → 50 → 80 → 30 → 60 → 90
```

Thus, **complete columns are stored sequentially**.

### Difference

|**Row-Major**|**Column-Major**|
|---|---|
|Stores elements **row by row**|Stores elements **column by column**|
|First row is stored completely|First column is stored completely|
|Example: `10,20,30,40,...`|Example: `10,40,70,20,...`|
|Commonly associated with **C/C++**|Commonly associated with **Fortran/MATLAB**|

> **Memory Trick:**  
> **Row-major → Rows first**  
> **Column-major → Columns first**

### Conclusion

Therefore, **row-major** representation stores a 2-D array **row-wise**, whereas **column-major** representation stores it **column-wise**. Both methods convert the 2-D array into a linear sequence of memory locations.



## Algorithm and C Program for Array Traversal — 7 Marks

### Introduction

**Array traversal** is the process of **accessing and processing each element of an array one by one**. It is commonly used to display elements, calculate sums, or find maximum/minimum values.

### Algorithm: Array Traversal

**Algorithm: TRAVERSE(A, n)**

1. **START**
    
2. Initialize the array `A` with `n` elements.
    
3. Set **`i = 0`**.
    
4. Repeat while **`i < n`**:
    
    - Display `A[i]`.
        
    - Increment `i` by 1.
        
5. **STOP**
    

This follows the source algorithm: initialize the array, set `i = 0`, print `A[i]` while `i < n`, and increment `i`.

### Example

Consider:

```text
A = [10, 20, 30, 40, 50]

Index:   0   1   2   3   4
Value:  10  20  30  40  50
```

**Traversal output:**

```text
10 20 30 40 50
```

### C Program

```c
#include <stdio.h>

int main()
{
    int A[] = {10, 20, 30, 40, 50};
    int n = 5;
    int i;

    printf("Array elements are:\n");

    for (i = 0; i < n; i++)
    {
        printf("%d ", A[i]);
    }

    return 0;
}
```

### Output

```text
Array elements are:
10 20 30 40 50
```

### Key Point

The **`for` loop** starts from index `0` and continues until `i < n`, thereby visiting **every element exactly once**.

### Conclusion

Thus, **array traversal** provides a simple way to access and process all elements of an array sequentially.


## Insertion Operation in Arrays — 7 Marks

### Introduction

**Insertion** in an array means **adding a new element at a specific position** in the array. Since array elements are stored in **contiguous memory locations**, elements may need to be shifted to create space for the new element.

### Steps of Array Insertion

Suppose we have:

```text
A = [10, 20, 30, 40]
```

We want to insert **25 at position 2**.

#### Step 1: Shift Elements

Elements from the insertion position are shifted **one position to the right**.

```text
Before:
Index:  0   1   2   3
        10  20  30  40

Shift:
                30 → 40
                20 → 30

After shifting:
Index:  0   1   2   3   4
        10  20  20  30  40
```

#### Step 2: Insert the New Element

Place **25** at position 2:

```text
Final:
Index:  0   1   2   3   4
        10  20  25  30  40
                  ↑
              Inserted
```

### Algorithm for Insertion

**Algorithm: INSERT(A, n, pos, item)**

1. **START**
    
2. Set `i = n − 1`.
    
3. Repeat while **`i ≥ pos`**:
    
    - Set `A[i + 1] = A[i]`.
        
    - Decrement `i` by 1.
        
4. Set **`A[pos] = item`**.
    
5. Increment `n` by 1.
    
6. **STOP**
    

### Example

Given:

```text
A = [10, 20, 30, 40]
n = 4
pos = 2
item = 25
```

After shifting the elements and inserting `25`:

```text
Before:  10  20  30  40
After:   10  20  25  30  40
```

Thus, **25 is inserted at position 2**, and the elements after that position are shifted one place to the right.

### Important Point

Insertion in an array can be **costly** because shifting of existing elements is required.

### Conclusion

Thus, array insertion involves **creating space by shifting elements to the right and placing the new element at the required position**.



## Deletion Operation in Arrays — 7 Marks

### Introduction

**Deletion** in an array means **removing an element from a specific position**. After deletion, the elements following the deleted element are **shifted one position to the left** to maintain the order of the array.

### Steps of Array Deletion

Consider the array:

```text
A = [10, 20, 30, 40, 50]
```

Suppose we want to delete the element **30** at position `2`.

#### Step 1: Identify the Element

```text
Index:   0   1   2   3   4
Value:  10  20  30  40  50
                  ↑
               Delete
```

#### Step 2: Shift Elements to the Left

The elements after `30` are shifted one position to the left.

```text
40 → position 2
50 → position 3
```

#### Step 3: Result

```text
Before:  10  20  30  40  50
After:   10  20  40  50
```

Thus, **30 is deleted** and the remaining elements are shifted left.

### Algorithm for Deletion

**Algorithm: DELETE(A, n, pos)**

1. **START**
    
2. Set `i = pos`.
    
3. Repeat while **`i < n − 1`**:
    
    - Set `A[i] = A[i + 1]`.
        
    - Increment `i` by 1.
        
4. Decrement **`n` by 1**.
    
5. **STOP**
    

### Suitable Example

Given:

```text
A = [10, 20, 30, 40, 50]
n = 5
pos = 2
```

Delete the element at position `2`:

```text
Before:
10 → 20 → 30 → 40 → 50
             ↑
           Delete

After:
10 → 20 → 40 → 50
```

### Important Point

Deletion in an array is **costly** when the element is removed from the middle because the subsequent elements must be **shifted to the left**.

### Conclusion

Thus, array deletion involves **removing the required element, shifting subsequent elements to the left, and reducing the effective array size by one**.



## Linear Search — 7 Marks

### Introduction — Definition

**Linear search** is a searching technique in which each element of an array is **checked sequentially from the beginning until the required element is found or the array ends**.

It is suitable for both **sorted and unsorted arrays**.

### Algorithm: Linear Search

**Algorithm: LINEAR_SEARCH(A, n, key)**

1. **START**
    
2. Set `i = 0`.
    
3. Repeat while **`i < n`**:
    
    - If `A[i] == key`, then display **“Element found”** and its position.
        
    - Otherwise, increment `i` by 1.
        
4. If `i == n`, display **“Element not found”**.
    
5. **STOP**
    

### Example

Consider the array:

```text
A = [10, 25, 30, 45, 50]
```

Suppose we want to search for **45**.

```text
Step 1: 10 ≠ 45  → Continue
Step 2: 25 ≠ 45  → Continue
Step 3: 30 ≠ 45  → Continue
Step 4: 45 = 45  → Element found
```

Therefore, **45 is found at index 3**.

```text
Index:   0    1    2    3    4
         ↓    ↓    ↓    ↓    ↓
Array:  10   25   30   45   50
                         ↑
                      Found
```

### Time Complexity

The time required depends on the position of the searched element.

|Case|Situation|Time Complexity|
|---|---|---|
|**Best Case**|Element is at the first position|**O(1)**|
|**Average Case**|Element is somewhere in the middle|**O(n)**|
|**Worst Case**|Element is at the last position or absent|**O(n)**|

### Key Points

- Elements are checked **one by one**.
    
- It does **not require the array to be sorted**.
    
- It is simple and easy to implement.
    
- For large arrays, it can be slower because many elements may need to be checked.
    

### Conclusion

Thus, **linear search** is a simple sequential searching method with **O(1) best-case** and **O(n) average/worst-case time complexity**.


## Binary Search — 7 Marks

### Introduction — Definition

**Binary search** is an efficient searching technique used to find an element in a **sorted array**. It repeatedly divides the search range into **two halves** and eliminates the half that cannot contain the required element.

### Algorithm: Binary Search

**Algorithm: BINARY_SEARCH(A, n, key)**

1. **START**
    
2. Set **`low = 0`** and **`high = n − 1`**.
    
3. Repeat while **`low ≤ high`**:
    
    - Calculate the middle position:  
        **`mid = (low + high) / 2`**
        
    - If **`A[mid] == key`**, return the position of the element.
        
    - If **`key < A[mid]`**, set **`high = mid − 1`**.
        
    - Otherwise, set **`low = mid + 1`**.
        
4. If `low > high`, display **“Element not found”**.
    
5. **STOP**
    

### Suitable Example

Consider the sorted array:

```text
A = [10, 20, 30, 40, 50, 60, 70]

Index:  0   1   2   3   4   5   6
```

Suppose we want to search for **60**.

**Step 1:**

```text
low = 0, high = 6
mid = (0 + 6) / 2 = 3

A[3] = 40
```

Since **60 > 40**, search the **right half**.

**Step 2:**

```text
low = 4, high = 6
mid = (4 + 6) / 2 = 5

A[5] = 60
```

Since **A[5] = 60**, the element is **found at index 5**.

### Working of Binary Search

```text
[10] [20] [30] [40] [50] [60] [70]
                    ↑
                  Mid=40
                    │
              60 > 40
                    ↓
              Search right half

                    [50] [60] [70]
                          ↑
                       Mid=60
                          │
                        Found
```

### Time Complexity

|Case|Time Complexity|
|---|---|
|**Best Case** — element found at middle|**O(1)**|
|**Average Case**|**O(log n)**|
|**Worst Case**|**O(log n)**|

### Important Points

- Binary search requires a **sorted array**.
    
- It divides the search space into **two halves** at every step.
    
- It is faster than **linear search** for large sorted arrays.
    
- The search continues until the element is found or the search range becomes empty.
    

### Conclusion

Thus, **binary search** efficiently searches a **sorted array** by repeatedly dividing the search range into two halves, giving a **worst-case time complexity of O(log n)**.



## Differentiate Between Linear Search and Binary Search — 7 Marks

### Introduction

**Linear search** checks elements **sequentially**, whereas **binary search** repeatedly divides a **sorted array into two halves** to find the required element.

### Difference Between Linear Search and Binary Search

|**Basis**|**Linear Search**|**Binary Search**|
|---|---|---|
|**1. Searching method**|Checks elements **one by one**.|Divides the search range into **two halves**.|
|**2. Data requirement**|Can be performed on **sorted or unsorted** data.|Requires the data to be **sorted**.|
|**3. Comparison**|Compares the key with each element sequentially.|Compares the key with the **middle element**.|
|**4. Search direction**|Moves from the **beginning towards the end**.|Moves to the **left or right half** depending on the comparison.|
|**5. Best-case complexity**|**O(1)**|**O(1)**|
|**6. Worst-case complexity**|**O(n)**|**O(log n)**|
|**7. Efficiency**|Less efficient for **large arrays**.|More efficient for **large sorted arrays**.|

### Example

For the array:

```text
A = [10, 20, 30, 40, 50, 60, 70]
```

To search for **60**:

**Linear Search:**

```text
10 → 20 → 30 → 40 → 50 → 60 ✓
```

It checks each element until 60 is found.

**Binary Search:**

```text
[10 20 30 40 50 60 70]
          ↓
         40
          ↓
Search right half
          ↓
      [50 60 70]
          ↓
         60 ✓
```

It eliminates half of the elements after each comparison.

### Conclusion

Thus, **linear search is simple and works on unsorted data**, while **binary search is faster but requires sorted data**, making it more suitable for large datasets.


## Various Operations Performed on Arrays — 7 Marks

### Introduction

**Array operations** are the basic manipulations performed on an array to **access, modify, search, and organize its elements**. The major operations are **traversal, insertion, deletion, searching, sorting, and merging**.

### 1. Traversal

**Traversal** means accessing and processing **each element of an array one by one**.

**Example:**

```text
A = [10, 20, 30, 40, 50]

Traversal → 10  20  30  40  50
```

It can be used to **display elements, calculate sum, find maximum/minimum, or update values**.

### 2. Insertion

**Insertion** means **adding a new element at a specific position** in an array.

Example:

```text
Before: 10  20  30  40
Insert 25 at position 2

After:  10  20  25  30  40
```

Elements after the insertion position are shifted to create space. Therefore, insertion can be **costly**.

### 3. Deletion

**Deletion** means **removing an element from a specific position**.

Example:

```text
Before: 10  20  30  40  50
Delete 30

After:  10  20  40  50
```

The elements following the deleted element are shifted to maintain the sequence. Array insertion and deletion are generally **costly because shifting is required**.

### 4. Searching

**Searching** means finding a particular element in an array.

Two common searching techniques are:

- **Linear Search** — checks elements sequentially.
    
- **Binary Search** — repeatedly divides a **sorted array** into two halves.
    

Example:

```text
A = [10, 20, 30, 40, 50]
Search = 30

Result → Element found at index 2
```

### 5. Sorting

**Sorting** means arranging array elements in a particular order, usually **ascending or descending**.

Example:

```text
Before: 40  10  30  20
After:  10  20  30  40
```

Sorting makes data easier to **search and process**.

### 6. Merging

**Merging** means combining elements of two arrays into a **single array**.

Example:

```text
A = [10, 20, 30]
B = [40, 50, 60]

Merged Array = [10, 20, 30, 40, 50, 60]
```

### Summary

```text
             ARRAY OPERATIONS
                    │
     ┌──────────────┼──────────────┐
     ↓              ↓              ↓
 Traversal       Insertion      Deletion
     │              │              │
     └──────────────┼──────────────┘
                    ↓
              Searching
                    ↓
                Sorting
                    ↓
                Merging
```

### Conclusion

Thus, **traversal, insertion, deletion, searching, sorting, and merging** are the major operations used to **process and manage data stored in arrays**.



## Compare Arrays and Linked Lists — 7 Marks

### Introduction

**Array** and **linked list** are **linear data structures** used to store and manage collections of data. They differ mainly in **memory allocation, size, access method, and insertion/deletion operations**.

### Difference Between Arrays and Linked Lists

|**Basis**|**Array**|**Linked List**|
|---|---|---|
|**1. Memory allocation**|Elements are stored in **contiguous memory locations**.|Nodes are stored in **non-contiguous memory locations**.|
|**2. Structure**|Consists of elements stored sequentially.|Consists of **nodes**, where each node contains **data and a pointer** to the next node.|
|**3. Size**|Generally **fixed** in size.|**Dynamic**; size can grow or shrink during execution.|
|**4. Access**|Supports **random/direct access** using an index.|Uses **sequential access**; elements must be traversed from the beginning.|
|**5. Insertion**|**Costly**, because elements may need to be shifted.|**Easier**, as links/pointers can be changed.|
|**6. Deletion**|**Costly**, because elements may need to be shifted.|**Easier** compared with arrays.|
|**7. Memory usage**|Requires less memory because there is no pointer field.|Requires **extra memory for pointers**.|
|**8. Access speed**|**Faster** because of direct/random access.|**Slower** because of sequential access.|

The provided study material summarizes the key differences as **contiguous vs. non-contiguous memory, fixed vs. dynamic size, random vs. sequential access, and costly vs. easy insertion/deletion**.

### Example

**Array:**

```text
A = [10] [20] [30] [40]
      ↓     ↓     ↓     ↓
   Contiguous memory
```

**Linked List:**

```text
[10 | •] → [20 | •] → [30 | •] → [40 | NULL]
```

In a linked list, each node contains **data and a pointer to the next node**, and the nodes need not be stored next to each other in memory.

### Conclusion

Thus, **arrays** are preferred when **fast direct access** is required, whereas **linked lists** are preferred when **dynamic size and easier insertion/deletion** are important.


## Advantages and Disadvantages of Arrays — 7 Marks

### Introduction

An **array** is a **linear data structure** that stores elements of the **same data type** in **contiguous memory locations**. Elements can be accessed directly using an **index**.

### Advantages of Arrays

**1. Fast Access**

- Elements can be accessed directly using their **index**.
    
- This provides **fast/random access** to data.
    

**2. Easy Traversal**

- Elements can be accessed sequentially using a simple loop.
    
- Therefore, **traversal is easy**.
    

**3. Memory Efficient**

- Arrays do not require extra memory for pointers or links.
    
- Hence, they have relatively **low memory overhead**.
    

**4. Useful for Matrices and Tables**

- Arrays are suitable for representing **matrices, tables, and similar structured data**.
    

### Disadvantages of Arrays

**1. Fixed Size**

- An array generally has a **fixed size**.
    
- Its size cannot be easily increased or decreased during execution.
    

**2. Costly Insertion and Deletion**

- Insertion or deletion may require **shifting elements**.
    
- Therefore, these operations can be costly.
    

**3. Memory Wastage**

- If the allocated array size is larger than the actual requirement, some memory remains unused.
    
- Thus, **memory wastage is possible**.
    

**4. Homogeneous Elements Only**

- An array stores elements of the **same data type**.
    
- Therefore, it does not directly support storing different data types as array elements.
    

### Summary

```text
                 ARRAYS
                    │
          ┌─────────┴─────────┐
          ↓                   ↓
     Advantages          Disadvantages
          │                   │
   • Fast access        • Fixed size
   • Easy traversal     • Costly insertion/
   • Memory efficient     deletion
   • Matrices/tables    • Memory wastage
                        • Same data type
```

### Conclusion

Thus, arrays provide **fast access, easy traversal, and efficient storage**, but their **fixed size, costly insertion/deletion, possible memory wastage, and homogeneous nature** are important limitations.


# Short Notes on Arrays — 7 Marks

## a. Multi-Dimensional Arrays

A **multi-dimensional array** is an array having **more than one dimension**, used to represent data in multiple rows, columns, or dimensions.

### Types

- **One-dimensional array** — stores elements in a single sequence.
    
- **Two-dimensional array** — stores elements in **rows and columns**, commonly used for matrices.
    
- **Multi-dimensional array** — has more than two dimensions.
    

### Example — 2-D Array

```text
A =  [ 10  20  30 ]
     [ 40  50  60 ]
     [ 70  80  90 ]
```

Elements are accessed using two indices, such as `A[0][1] = 20`.

**Application:** Multi-dimensional arrays are commonly used for **matrix representation**.

## b. Array Representation

**Array representation** refers to how array elements are **stored in computer memory**. Elements of an array are stored in **contiguous memory locations**, one after another. Each element is accessed using an **index or subscript**.

### Example

```text
A = [10] [20] [30] [40] [50]
      0    1    2    3    4     ← Index
```

If each element occupies 4 bytes and the base address is 1000:

```text
A[0] → 1000
A[1] → 1004
A[2] → 1008
A[3] → 1012
A[4] → 1016
```

The address of an element can be calculated using:

**LOC(A[i]) = Base(A) + w × (i − LB)**

where **Base(A)** is the base address, **w** is the size of each element, `i` is the index, and **LB** is the lower bound.

## c. Array Operations

**Array operations** are the basic operations performed to **process and manipulate array elements**. The major operations are:

1. **Traversal** — accessing and processing each element one by one.  
    Example: Displaying all elements of an array.
    
2. **Insertion** — adding a new element at a specific position.
    
3. **Deletion** — removing an element from a specific position. Subsequent elements may need to be shifted.
    
4. **Searching** — finding a particular element in the array.
    
5. **Sorting** — arranging elements in a particular order.
    
6. **Merging** — combining elements of two arrays into a single array.
    

### Quick Summary

|**Topic**|**Key Point**|
|---|---|
|**Multi-dimensional array**|Stores data in multiple dimensions|
|**Array representation**|Elements stored in **contiguous memory**|
|**Array operations**|**Traversal, insertion, deletion, searching, sorting, merging**|

### Conclusion

Thus, **multi-dimensional arrays** organize data across multiple dimensions, **array representation** describes their memory organization, and **array operations** provide methods for processing and manipulating the stored elements.



## Memory Representation of Arrays with Diagrams — 7 Marks

### Introduction

**Array representation** refers to how array elements are **stored inside computer memory**. In an array, elements are stored in **contiguous memory locations**, one after another, and each element is accessed using an **index or subscript**.

### 1. One-Dimensional Array Representation

Consider the array:

```text
A = [10, 20, 30, 40, 50]
```

The elements are stored sequentially in memory:

```text
        Index
          ↓
       ┌────┬────┬────┬────┬────┐
A =    │ 10 │ 20 │ 30 │ 40 │ 50 │
       └────┴────┴────┴────┴────┘
          0    1    2    3    4
```

If each element occupies **4 bytes** and the base address is **1000**, the memory representation is:

```text
Element:    A[0]    A[1]    A[2]    A[3]    A[4]
            ↓       ↓       ↓       ↓       ↓
Address:   1000    1004    1008    1012    1016
Value:      10      20      30      40      50
```

Thus, each successive element is stored **4 bytes after** the previous element.

### 2. Address Calculation

The address of any element can be calculated using:

[  
\boxed{\text{LOC}(A[i]) = \text{Base}(A) + w(i-LB)}  
]

Where:

- **LOC(A[i])** = Address of the required element
    
- **Base(A)** = Base address of the array
    
- **w** = Size of each element in bytes
    
- **i** = Index of the required element
    
- **LB** = Lower bound of the array
    

### Example

Given:

- Base address = **1000**
    
- Element size = **4 bytes**
    
- Lower bound = **0**
    
- Required element = **A[3]**
    

Therefore:

[  
LOC(A[3]) = 1000 + 4(3-0)  
]

[  
=1000+12=\boxed{1012}  
]

Hence, the **address of A[3] is 1012**.

### 3. Important Characteristics of Memory Representation

- Elements are stored in **contiguous memory locations**.
    
- Every element has an **index/subscript**.
    
- The **base address** represents the address of the first element.
    
- The address of any element can be calculated using its **index and element size**.
    
- Contiguous storage allows **direct/random access** to elements.
    

### Conclusion

Thus, array memory representation stores elements **consecutively in memory**, making it possible to calculate the address of any element directly using the **base address, index, lower bound, and element size**.


## Applications of Arrays in Computer Science — 7 Marks

### Introduction

An **array** is a **linear data structure** that stores elements of the **same data type** in **contiguous memory locations**. Due to its **fast direct/random access**, arrays are widely used in computer science.

### Applications of Arrays

**1. Matrix Representation**

- Arrays are used to represent **matrices and tables**.
    
- Two-dimensional arrays are particularly suitable for storing data in **rows and columns**.
    

**2. Searching Algorithms**

- Arrays are used to store collections of data on which **searching algorithms** such as linear search and binary search can be performed.
    

**3. Sorting Algorithms**

- Arrays provide a suitable structure for implementing **sorting algorithms** to arrange data in ascending or descending order.
    

**4. Stack Implementation**

- Arrays can be used to implement a **stack**, where elements are inserted and removed according to the **LIFO (Last In, First Out)** principle.
    

**5. Queue Implementation**

- Arrays can also be used to implement a **queue**, where elements follow the **FIFO (First In, First Out)** principle.
    

**6. Image Processing**

- Arrays are used to represent and process **image data**.
    
- Image pixels can be organized using one-dimensional or multi-dimensional arrays.
    

### Summary Diagram

```text
                    ARRAYS
                       │
        ┌──────────────┼──────────────┐
        ↓              ↓              ↓
     Matrices      Searching       Sorting
        │              │              │
        ├──────────────┼──────────────┤
        ↓              ↓              ↓
      Stack          Queue      Image Processing
```

### Conclusion

Thus, arrays are widely used in computer science for **matrix representation, searching, sorting, stack and queue implementation, and image processing**, mainly because they provide **simple storage and fast direct access**.



# Insertion and Deletion in Arrays — 7 Marks

### Introduction

**Insertion** means adding a new element at a specific position in an array, while **deletion** means removing an element from a specific position. Since array elements are stored in **contiguous memory locations**, shifting of elements is generally required.

## 1. Insertion in an Array

In **insertion**, elements from the required position are shifted **one position to the right** to create space for the new element.

### Diagram

Suppose `25` is inserted at position `2`:

```text
Before:
Index →   0    1    2    3
          ┌────┬────┬────┬────┐
Array →   │ 10 │ 20 │ 30 │ 40 │
          └────┴────┴────┴────┘
                     ↑
                  Position 2

Shift elements to the right:

          10   20   30   40
                    ──→  ──→

After insertion:
Index →   0    1    2    3    4
          ┌────┬────┬────┬────┬────┐
Array →   │ 10 │ 20 │ 25 │ 30 │ 40 │
          └────┴────┴────┴────┴────┘
                    ↑
                 Inserted
```

### Algorithm

**INSERT(A, n, pos, item)**

1. **START**
    
2. Set `i = n − 1`.
    
3. Repeat while `i ≥ pos`:
    
    - Set `A[i + 1] = A[i]`.
        
    - Decrease `i` by 1.
        
4. Set `A[pos] = item`.
    
5. Increase `n` by 1.
    
6. **STOP**
    

**Example:**  
`A = [10, 20, 30, 40]`, insert `25` at position `2`.

**Result:** `A = [10, 20, 25, 30, 40]`

---

## 2. Deletion in an Array

In **deletion**, the selected element is removed and the elements following it are shifted **one position to the left** to maintain the sequence.

### Diagram

Suppose `30` is deleted from position `2`:

```text
Before:
Index →   0    1    2    3    4
          ┌────┬────┬────┬────┬────┐
Array →   │ 10 │ 20 │ 30 │ 40 │ 50 │
          └────┴────┴────┴────┴────┘
                     ↑
                  Delete

Shift elements to the left:

          10   20   30   40   50
                       ←──  ←──

After deletion:
Index →   0    1    2    3
          ┌────┬────┬────┬────┐
Array →   │ 10 │ 20 │ 40 │ 50 │
          └────┴────┴────┴────┘
```

### Algorithm

**DELETE(A, n, pos)**

1. **START**
    
2. Set `i = pos`.
    
3. Repeat while `i < n − 1`:
    
    - Set `A[i] = A[i + 1]`.
        
    - Increase `i` by 1.
        
4. Decrease `n` by 1.
    
5. **STOP**
    

**Example:**  
`A = [10, 20, 30, 40, 50]`, delete the element at position `2`.

**Result:** `A = [10, 20, 40, 50]`

### Key Point

Both **insertion and deletion can be costly** in arrays because elements may have to be **shifted** to maintain the order.

### Conclusion

Thus, **insertion shifts elements to the right**, whereas **deletion shifts elements to the left**. Both operations modify the arrangement of elements in an array.


# Array Traversal and Searching Techniques — 7 Marks

### Introduction

**Array traversal** means accessing and processing each element of an array **one by one**. **Searching** means finding a particular element or value in an array.

## 1. Array Traversal

In traversal, each element is accessed sequentially from the **first element to the last element**.

### Algorithm: Array Traversal

1. **START**
    
2. Set `i = 0`.
    
3. Repeat while **`i < n`**:
    
    - Access or display `A[i]`.
        
    - Increment `i` by 1.
        
4. **STOP**
    

### Example

```text
A = [10, 20, 30, 40, 50]

Traversal:
10 → 20 → 30 → 40 → 50
```

Traversal can be used to **display elements, calculate sum, find maximum/minimum, and update values**.

---

## 2. Array Searching Techniques

Searching is used to **find a specific element** in an array. Two common techniques are:

### A. Linear Search

**Linear search** checks each element **sequentially** until the required element is found or the array ends.

**Example:**

```text
A = [10, 20, 30, 40, 50]
Search = 40

10 ≠ 40 → Continue
20 ≠ 40 → Continue
30 ≠ 40 → Continue
40 = 40 → Found
```

Thus, **40 is found at index 3**.

**Time Complexity:**

- **Best Case:** O(1)
    
- **Average Case:** O(n)
    
- **Worst Case:** O(n)
    

### B. Binary Search

**Binary search** repeatedly divides the search range into **two halves**. It requires the array to be **sorted**.

**Example:**

```text
A = [10, 20, 30, 40, 50, 60, 70]
Search = 60

        10 20 30 40 50 60 70
                  ↑
                Mid=40

60 > 40 → Search right half

                  50 60 70
                     ↑
                   Mid=60

                    Found
```

**Time Complexity:**

- **Best Case:** O(1)
    
- **Average Case:** O(log n)
    
- **Worst Case:** O(log n)
    

### Difference Between Searching Techniques

|**Linear Search**|**Binary Search**|
|---|---|
|Checks elements **one by one**|Divides array into **two halves**|
|Works on **sorted or unsorted** arrays|Requires a **sorted** array|
|Worst case: **O(n)**|Worst case: **O(log n)**|
|Simple to implement|More efficient for large sorted arrays|

### Conclusion

Thus, **traversal** processes every array element sequentially, while **linear and binary search** are used to locate specific elements. **Binary search is faster for large sorted arrays**, whereas linear search is simpler and does not require sorted data.


## Binary Search — 7 Marks

### Introduction

**Binary search** is a searching technique used to find an element in a **sorted array**. It repeatedly divides the search range into **two halves** and eliminates the half that cannot contain the required element.

### Working Example

Consider the sorted array:

```text
A = [10, 20, 30, 40, 50, 60, 70]

Index:  0   1   2   3   4   5   6
```

Suppose we want to search for **60**.

**Step 1: Find the middle element**

```text
low = 0, high = 6

mid = (0 + 6) / 2 = 3

A[3] = 40
```

Since **60 > 40**, discard the left half and search the right half.

```text
[10  20  30  40] | [50  60  70]
                    ↑
                Search here
```

**Step 2: Find the middle of the remaining part**

```text
low = 4, high = 6

mid = (4 + 6) / 2 = 5

A[5] = 60
```

Since **A[5] = 60**, the element is **found at index 5**.

### Algorithm

**Algorithm: BINARY_SEARCH(A, n, key)**

1. **START**
    
2. Set `low = 0` and `high = n − 1`.
    
3. Repeat while **`low ≤ high`**:
    
    - Calculate `mid = (low + high) / 2`.
        
    - If `A[mid] == key`, return the position.
        
    - If `key < A[mid]`, set `high = mid − 1`.
        
    - Otherwise, set `low = mid + 1`.
        
4. If `low > high`, display **“Element not found”**.
    
5. **STOP**
    

### Important Points

- Binary search requires a **sorted array**.
    
- It compares the search value with the **middle element**.
    
- Each comparison eliminates approximately **half of the remaining elements**.
    
- **Best-case time complexity:** O(1)
    
- **Worst-case time complexity:** **O(log n)**
    

### Conclusion

Thus, **binary search** is an efficient technique for searching a **sorted array** by repeatedly dividing the search space into two halves.



## How Arrays Are Stored in Memory — 7 Marks

### Introduction

An **array** stores a collection of elements of the **same data type** in **contiguous memory locations**. Each element is identified and accessed using an **index or subscript**.

### Memory Representation

Consider the array:

```text
A = [10, 20, 30, 40, 50]
```

The elements are stored **one after another** in memory.

```text
Index:       0       1       2       3       4
           ┌─────┬─────┬─────┬─────┬─────┐
Value:     │ 10  │ 20  │ 30  │ 40  │ 50  │
           └─────┴─────┴─────┴─────┴─────┘
Memory:    1000  1004  1008  1012  1016
```

If each element occupies **4 bytes** and the base address is **1000**, consecutive elements are stored 4 bytes apart.

### Address Calculation

The address of any element is calculated using:

[  
\boxed{LOC(A[i]) = Base(A) + w(i-LB)}  
]

Where:

- **LOC(A[i])** = Address of the required element
    
- **Base(A)** = Base address of the array
    
- **w** = Size of each element in bytes
    
- **i** = Index of the required element
    
- **LB** = Lower bound of the index
    

### Example

Given:

- Base address = **1000**
    
- Element size = **4 bytes**
    
- Lower bound = **0**
    
- Required element = **A[3]**
    

[  
LOC(A[3]) = 1000 + 4(3-0)  
]

[  
= 1000 + 12  
]

[  
\boxed{LOC(A[3]) = 1012}  
]

Therefore, **A[3] is stored at memory address 1012**.

### Important Characteristics

1. Elements are stored in **contiguous memory locations**.
    
2. Each element is accessed using an **index**.
    
3. The **base address** is the address of the first element.
    
4. The address of any element can be calculated directly.
    
5. This arrangement provides **direct/random access** to array elements.
    

### Conclusion

Thus, arrays are stored **sequentially in contiguous memory**, allowing the address of any element to be calculated directly using its **base address, index, element size, and lower bound**.