# Linked List: Definition, Features and Advantages — 8 Marks

### Introduction — 1 Mark

A **linked list** is a **dynamic linear data structure** in which elements are stored in separate, **non-contiguous memory locations** and connected using **pointers**. Each element is called a **node**, containing data and the address of the next node.

### Structure of a Node

Each node consists of two main parts:

```text
        ┌──────────┬──────────┐
        │   Data   │   Next   │
        └──────────┴──────────┘
             │          │
             │          └── Address of next node
             └───────────── Stored value
```

### Example

```text
Head
 ↓
┌────┬─────┐    ┌────┬─────┐    ┌────┬──────┐
│ 10 │  •──┼───→│ 20 │  •──┼───→│ 30 │ NULL │
└────┴─────┘    └────┴─────┘    └────┴──────┘
```

The **last node points to NULL**, indicating the end of the linked list.

## Features of Linked List

**1. Uses Nodes**  
A linked list is made up of individual **nodes**, with each node containing data and a link to another node.

**2. Stores Non-Contiguously**  
Nodes are stored in **non-contiguous memory locations**, unlike arrays.

**3. Supports Dynamic Size**  
The size can **grow or shrink dynamically** during program execution according to requirements.

**4. Maintains Sequential Access**  
Elements are accessed **sequentially** by following links from one node to the next.

**5. Uses Pointers**  
Each node contains a **pointer** storing the address of the next node, creating a connection between nodes.

## Advantages of Linked List

**6. Provides Dynamic Memory Allocation**  
Memory is **allocated as needed**, allowing the list to expand or contract without requiring a fixed size.

**7. Simplifies Insertion and Deletion**  
Elements can be inserted or deleted **without shifting other elements**, making these operations easier than in arrays.

**8. Reduces Unnecessary Memory Allocation**  
Memory is allocated according to the number of required nodes, helping avoid **wastage caused by pre-allocating a large fixed array**.

### Quick Recall

**Nodes → Non-contiguous → Dynamic → Sequential → Pointers → Allocate → Insert/Delete → Efficient**

### Conclusion — 1 Mark

Thus, a linked list provides **dynamic storage and flexible insertion/deletion** by connecting independently stored nodes through **pointers**, making it useful when the size of data changes frequently.



# Structure of a Node in a Linked List — 8 Marks

### Introduction — 1 Mark

A **node** is the basic building block of a **linked list**. Each node contains **data** and a **pointer/link** that stores the address of the next node.

### Structure of a Node

A node in a **singly linked list** consists of two main fields:

```text
          NODE
    ┌───────────────┐
    │      DATA     │
    ├───────────────┤
    │      NEXT     │
    └───────────────┘
          │      │
          │      └── Address of next node
          └───────── Actual data
```

### 1. Data Field

The **data field** stores the **actual value or information** contained in the node.

For example:

```text
DATA = 50
```

The data may represent an integer, character, record, or other information.

### 2. Next Field

The **next field** is a **pointer** that stores the **address of the next node** in the linked list. This field establishes the connection between consecutive nodes.

For the last node, the next field contains **NULL**, indicating the end of the list.

### Complete Linked List Example

```text
 Head
  ↓
┌──────┬──────┐     ┌──────┬──────┐     ┌──────┬──────┐
│ DATA │ NEXT │ ──→ │ DATA │ NEXT │ ──→ │ DATA │ NULL │
│  10  │  •   │     │  20  │  •   │     │  30  │      │
└──────┴──────┘     └──────┴──────┘     └──────┴──────┘
  Node 1               Node 2               Node 3
```

Here, **10, 20, and 30** are data values, while the **NEXT** fields connect the nodes. The last node points to **NULL**.

### Key Features of a Node

1. **Contains data** representing the stored information.
    
2. **Contains a pointer/link** to connect it with the next node.
    
3. Nodes can occupy **non-contiguous memory locations**.
    
4. The **last node contains NULL** in its next field.
    

### Conclusion — 1 Mark

Thus, a linked-list node consists primarily of a **data field and a next-pointer field**, which together allow individual nodes to be connected into a **linked sequence**.



# Singly Linked List — 8 Marks

### Introduction — 1 Mark

A **singly linked list** is a linear data structure in which each element is stored in a **node** containing **data** and a **pointer to the next node**. The nodes are connected sequentially, and the last node points to **NULL**.

### Structure of a Singly Linked List

Each node contains two parts:

- **DATA** — stores the actual value.
    
- **NEXT** — stores the address of the next node.
    

genui{"learning_viz":{"type_id":"SINGLY_LINKED_LIST_POINTERS"}}

### Suitable Example

Consider a singly linked list containing **10, 20 and 30**:

```text
        HEAD
          ↓
    ┌──────┬──────┐
    │  10  │  •───┼────┐
    └──────┴──────┘    ↓
                 ┌──────┬──────┐
                 │  20  │  •───┼────┐
                 └──────┴──────┘    ↓
                              ┌──────┬──────┐
                              │  30  │ NULL │
                              └──────┴──────┘
```

Here:

- **HEAD** stores the address of the first node.
    
- The first node contains **10** and points to the second node.
    
- The second node contains **20** and points to the third node.
    
- The third node contains **30** and points to **NULL**, marking the end.
    

### Features

**1. Dynamic Structure**  
The list can **grow or shrink dynamically** during program execution.

**2. Non-Contiguous Storage**  
Nodes can be stored in **different memory locations** and are connected through pointers.

**3. Sequential Access**  
Elements are accessed **sequentially** by following the `NEXT` pointer from one node to another.

**4. Easy Modification**  
Insertion and deletion can be performed by **changing links**, without shifting other elements as in an array.

### Advantages

- **Dynamic memory allocation** allows flexible size.
    
- **Insertion and deletion** are easier than in arrays.
    
- It avoids allocating a large fixed block of memory in advance.
    

### Conclusion — 1 Mark

Thus, a **singly linked list** connects nodes in a **single forward direction** using next pointers, providing **dynamic storage and flexible insertion/deletion**.


# Memory Representation of Linked Lists — 8 Marks

### Introduction — 1 Mark

A **linked list** is a **dynamic linear data structure** in which elements are stored in **separate, non-contiguous memory locations** and connected using **pointers**. Each element is called a **node**, containing **data** and the address of the next node.

## Memory Representation

Unlike arrays, linked-list nodes are **not stored contiguously** in memory. Each node can be located at a different memory address, while its **NEXT pointer** stores the address of the next node.

### Diagram

```text
              HEAD
               │
               ↓
Memory
Address 100    ┌──────┬─────┐
               │  10  │ 250 │
               └──────┴──┬──┘
                          │
                          ↓
Memory
Address 250    ┌──────┬─────┐
               │  20  │ 400 │
               └──────┴──┬──┘
                          │
                          ↓
Memory
Address 400    ┌──────┬──────┐
               │  30  │ NULL │
               └──────┴──────┘
```

**Memory flow:** `100 → 250 → 400 → NULL`

### Components of Memory Representation

**1. Node**  
A **node** is the basic unit of a linked list and contains **data and a pointer**.

**2. Data Field**  
The **data field** stores the actual value of the node.

**3. Next Pointer**  
The **NEXT pointer** stores the **address of the next node**, thereby connecting the nodes.

**4. Head Pointer**  
The **HEAD** points to the **first node** of the linked list.

**5. NULL Pointer**  
The last node contains **NULL** in its next field, indicating the **end of the linked list**.

### Suitable Example

For the linked list:

```text
10 → 20 → 30 → NULL
```

The memory representation can be:

|**Node**|**Address**|**Data**|**Next**|
|---|--:|--:|--:|
|Node 1|100|10|250|
|Node 2|250|20|400|
|Node 3|400|30|NULL|

These addresses show that the nodes are stored at **different memory locations**, but pointers maintain their logical sequence.

### Key Difference from Arrays

|**Array**|**Linked List**|
|---|---|
|**Contiguous** memory|**Non-contiguous** memory|
|Accessed using **index**|Accessed using **pointers**|
|Usually **fixed size**|**Dynamic size**|
|No pointer field required|Requires **extra memory for pointers**|

### Conclusion — 1 Mark

Thus, linked-list nodes are stored in **non-contiguous memory locations** and connected through **pointers**, with **HEAD identifying the first node** and **NULL marking the end**.


# Traversal Operation in Linked List — 8 Marks

### Introduction — 1 Mark

**Traversal** in a linked list means **visiting every node one by one** from the first node to the last node. It is performed by following the **NEXT pointer** until `NULL` is reached.

## Working of Traversal

Consider the linked list:

```text
       HEAD
         ↓
     ┌────┬───┐    ┌────┬───┐    ┌────┬──────┐
     │ 10 │ •─┼───→│ 20 │ •─┼───→│ 30 │ NULL │
     └────┴───┘    └────┴───┘    └────┴──────┘
```

The traversal starts from **HEAD** and visits:

```text
10 → 20 → 30 → NULL
```

Therefore, the output is:

```text
10 20 30
```

## Algorithm for Linked List Traversal

**Algorithm: TRAVERSE(HEAD)**

1. **START**
    
2. Set **`temp = head`**.
    
3. Repeat while **`temp != NULL`**:
    
    - Print **`temp → data`**.
        
    - Move `temp` to the next node using **`temp = temp → next`**.
        
4. **STOP**
    

The provided study material gives the same traversal logic: initialize `temp` with `head`, print the data while `temp != NULL`, and move to the next node.

## Step-by-Step Example

For:

```text
HEAD → 10 → 20 → 30 → NULL
```

|**Step**|**temp points to**|**Action**|
|---|---|---|
|1|10|Print **10**, move to next|
|2|20|Print **20**, move to next|
|3|30|Print **30**, move to next|
|4|NULL|Stop traversal|

### Key Points

- **HEAD** provides the starting point.
    
- A temporary pointer **`temp`** moves through the list.
    
- Each node's **data** is accessed and processed.
    
- **NEXT** is followed to reach the next node.
    
- Traversal terminates when **`temp == NULL`**.
    

### Conclusion — 1 Mark

Thus, linked-list traversal sequentially visits **every node from HEAD to NULL** by repeatedly following the **NEXT pointer**.


Explain insertion at beginning in linked list.
**Introduction**
**Insertion at the beginning** of a **singly linked list** is an operation that adds a **new node** before the current **head node**, making the newly created node the new head. It is an efficient $O(1)$ constant-time operation as it requires no traversal.

  

**Visual Aid**

  

Plaintext

```
BEFORE INSERTION:
         +------+------+    +------+------+
HEAD---> |  20  |  *---|--->|  30  | NULL |
         +------+------+    +------+------+

STEP 1 & 2: Create New Node & Allocate Data
         +------+------+
NEW ---> |  10  | NULL |
         +------+------+

STEP 3: NEW->next = HEAD
         +------+------+    +------+------+    +------+------+
NEW ---> |  10  |  *---|--->|  20  |  *---|--->|  30  | NULL |
         +------+------+    +------+------+    +------+------+
                              ^
                              |
                            HEAD

STEP 4: HEAD = NEW
         +------+------+    +------+------+    +------+------+
HEAD---> |  10  |  *---|--->|  20  |  *---|--->|  30  | NULL |
         +------+------+    +------+------+    +------+------+
```

_Verbal Flow:_ Create `NEW` node $\rightarrow$ Assign data $\rightarrow$ Link `NEW->next` to current `HEAD` $\rightarrow$ Update `HEAD` to point to `NEW`.

  

**Step-by-Step Procedure**

  

1. **Memory Allocation:** Dynamically allocate memory for the **new node**.
    
      
    
2. **Data Assignment:** Store the required value in the **data field** of the new node (`NEW->data = value`).
    
      
    
3. **Pointer Linking:** Set the **next pointer** of the new node to store the address of the current **head node** (`NEW->next = HEAD`).
    
      
    
4. **Head Pointer Reassignment:** Update the **head pointer** to point directly to the newly inserted node (`HEAD = NEW`).
    
      
    

**Algorithm**

  

Plaintext

```
START
Step 1: Create a new node and allocate memory dynamically.
Step 2: Read the value to be inserted.
Step 3: Set NEW->data = value
Step 4: Set NEW->next = HEAD
Step 5: Set HEAD = NEW
STOP
```

**C Function Implementation**

  

C

```
struct Node {
    int data;
    struct Node* next;
};

void insertAtBeginning(struct Node** head_ref, int new_data) {
    // Step 1 & 2: Allocate node and assign data
    struct Node* new_node = (struct Node*)malloc(sizeof(struct Node));
    new_node->data = new_data;

    // Step 3: Link new node to the current head
    new_node->next = *head_ref;

    // Step 4: Move head pointer to point to the new node
    *head_ref = new_node;
}
```

**Complexity Analysis**

  

1. **Time Complexity:** **$O(1)$** (Constant Time) — The operation takes constant time because no list traversal is required regardless of list size.
    
      
    
2. **Space Complexity:** **$O(1)$** (Auxiliary Space) — Only a fixed amount of extra memory is allocated for the single **new node**.
    
      
    

**Conclusion**

  

Insertion at the beginning provides an optimal **$O(1)$ time complexity** operation, making singly linked lists ideal for implementing **LIFO (Last In First Out)** structures like **stacks**.