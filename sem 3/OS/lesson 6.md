# **Define the term "file" as used in the context of an operating system. (5 Marks)**

## **1. Introduction**

A **file** is a named collection of related information stored on **secondary storage**. It provides a permanent way of storing programs and data, even after the computer is switched off or a program terminates.

## **2. Definition and Explanation**

1. **Named Collection:** A file is a collection of related information stored under a specific name so that it can be easily identified and accessed.

2. **Secondary Storage:** Files are stored on secondary storage devices such as hard disks (HDDs) and solid-state drives (SSDs).

3. **Logical Storage Unit:** From the operating system's perspective, a file is the smallest allotment of logical secondary storage. Data must be contained within a file to be written to secondary storage.

4. **Stores Different Types of Data:** A file can store programs in source and object form, as well as data. Data may be numeric, alphabetic, alphanumeric, or binary.

5. **Sequence of Information:** A file is generally a sequence of bits, bytes, lines, or records. Its meaning and internal structure are defined by the creator and user of the file.

6. **Persistent Storage:** Files retain information even after power failures, system restarts, or program termination. This makes them useful for long-term data storage.

7. **File Management:** The operating system provides mechanisms to store, retrieve, and manipulate files. It also manages operations such as creating, reading, writing, and deleting files.

**Example:** A file named `student.txt` may contain student names, roll numbers, and marks. It remains stored on the disk even after the computer is switched off.

## **3. Conclusion**

Thus, a file is a named collection of related information that provides a convenient and permanent method of storing and managing data on secondary storage.

## **Quick Recall**

**Definition:** Named collection of related information.

1. Named collection.
    
2. Secondary storage.
    
3. Smallest logical storage unit.
    
4. Stores programs and data.
    
5. Sequence of bits, bytes, lines, or records.
    
6. Persistent storage.
    
7. OS manages storage, retrieval, and manipulation.
    

Source: Operating System textbook, Section 6.1 (Introduction) and Section 6.2 (File Concept), pages 97–98; Chapter Summary, page 114.

SYIT Semester III– OPERATING SYSTEM(1).pdf

SYIT Semester III– OPERATING SYSTEM(1).pdf


# **List and briefly explain any five attributes commonly associated with a file. (5 Marks)**

## **1. Introduction**

**File attributes** are descriptive information, also known as **metadata**, maintained by the operating system for every file. They help the operating system identify, locate, manage, and protect files.

## **2. Five Common File Attributes**

1. **Name:**

- It is the symbolic, human-readable name given to a file.
    
- It is used by the user to identify and access the file.
    
- Example: `student.txt`.
    

2. **Identifier:**

- It is a unique tag, usually a number, assigned to identify a file within the file system.
    
- It acts as a non-human-readable name for the file.
    

3. **Type:**

- It indicates the category of a file.
    
- It helps the operating system identify and handle different types of files.
    
- Example: Text files, executable files, and archive files.
    

4. **Location:**

- It contains a pointer to the device and the location of the file on that device.
    
- It helps the operating system locate the file in secondary storage.
    

5. **Size:**

- It specifies the current size of the file.
    
- It is generally measured in bytes, words, or blocks. It may also specify the maximum allowed size.
    

## **3. Conclusion**

Thus, file attributes provide essential information that helps the operating system identify, locate, manage, and control files efficiently.

## **Quick Recall**

**File Attributes = N - I - T - L - S**

1. **Name:** Human-readable file name.
    
2. **Identifier:** Unique numerical tag.
    
3. **Type:** Category of file.
    
4. **Location:** Storage device and file position.
    
5. **Size:** Current and maximum file size.
    

Source: Operating System textbook, Section 6.2.1, Table 6.1, page 99. The textbook also lists Protection and Time, Date, and User Identification as additional attributes.

SYIT Semester III– OPERATING SYSTEM(1).pdf


# **Distinguish between a read pointer and a write pointer. (5 Marks)**

## **1. Introduction**

A **file pointer** is used by the operating system to track the current position within a file during input and output operations.

A **read pointer** tracks the location of the next read operation, whereas a **write pointer** tracks the location where the next write operation will take place.

## **2. Difference Between Read Pointer and Write Pointer**

|Read Pointer|Write Pointer|
|---|---|
|1. It tracks the location of the next read operation in a file.|1. It tracks the location of the next write operation in a file.|
|2. It is used when reading data from a file.|2. It is used when writing data into a file.|
|3. It specifies where the next block of data should be read from.|3. It specifies where the next information should be written.|
|4. It is automatically updated after a read operation.|4. It is automatically updated after a write operation.|
|5. It helps the operating system keep track of the current reading position.|5. It helps the operating system keep track of the current writing position.|

## **3. Conclusion**

Both pointers help the operating system maintain the current file position and perform reading and writing operations efficiently.

**Important Note:** In most operating systems, the read and write pointers are the same, which saves storage space and reduces complexity.

## **Quick Recall**

**Read Pointer:** Read - Next read location - Read data - Automatically updated.

**Write Pointer:** Write - Next write location - Write data - Automatically updated.

**Remember:** Read pointer = Where to read next. Write pointer = Where to write next.

Source: Operating System textbook, Section 6.2.2, File Operations, page 100.

SYIT Semester III– OPERATING SYSTEM(1).pdf

# **What is meant by a magic number, and how is it used to determine a file's type? (5 Marks)**

## **1. Definition of Magic Number**

A **magic number** is a special sequence of bytes stored at the beginning of certain files. It helps the operating system identify the actual type of a file.

## **2. How Magic Number Determines a File's Type**

1. **Stored at the beginning:** A magic number is stored in the initial bytes of a file.
    
2. **File inspection:** The operating system or a utility examines these initial bytes to identify the file.
    
3. **Pattern recognition:** The detected byte sequence is matched against known patterns associated with different file types.
    
4. **File identification:** Based on the matching pattern, the system determines the approximate type of the file.
    
5. **Independent of extension:** Magic numbers help identify files even when they do not have a file-name extension.
    

## **3. Examples**

- **PDF files:** Can be identified using their magic number even without a `.pdf` extension.
    
- **Executable programs:** Their initial bytes can help identify them as executable files.
    
- **Shell scripts:** Their initial contents can help identify them as scripts.
    

## **4. Conclusion**

Magic numbers provide a reliable way to identify a file's type by examining its initial bytes rather than depending only on its file-name extension.

**Important:** UNIX/Linux systems use magic numbers to identify file types, whereas Windows systems rely more heavily on file-name extensions.

## **Quick Recall**

**Magic Number = Special bytes at the beginning of a file.**

Remember the process:

1. Stored at the beginning.
    
2. Initial bytes are inspected.
    
3. Pattern is matched.
    
4. File type is identified.
    
5. Works even without an extension.
    

**Key Difference:** Extension identifies a file using its name; magic number identifies it by examining its contents.

SYIT Semester III– OPERATING SYSTEM(1).pdf


# **Differentiate between sequential access and direct access with the help of an example each. (5 Marks)**

## **1. Introduction**

**File access methods** define how information stored in a file is read or written. Two common methods are sequential access and direct access.

## **2. Difference Between Sequential Access and Direct Access**

|Basis|Sequential Access|Direct Access|
|---|---|---|
|**1. Meaning**|Information is processed in order, one record after another.|Records can be accessed directly in any order.|
|**2. Access order**|Records are accessed in a fixed sequence.|Records can be accessed in no particular order.|
|**3. File pointer**|Reading the next portion automatically advances the file pointer.|A specific record can be accessed using its relative record number.|
|**4. Searching**|To reach a particular record, preceding records are generally processed first.|A specific record can be accessed without reading every preceding record.|
|**5. File structure**|Suitable for processing information sequentially.|Commonly used with fixed-length logical records.|
|**6. Applications**|Used in text editing, compilation, tape processing, and log files.|Used in databases and on-demand transaction processing.|

## **3. Examples**

**A. Sequential Access Example**

Reading a text file from beginning to end, one line after another, is an example of sequential access.

- The first line is read.
    
- The next line is read.
    
- The process continues in order until the end of the file.
    

**B. Direct Access Example**

Consider a database containing 1,000 student records. If a program needs the 500th record, it can directly access that record using its relative record number without reading the first 499 records.

## **4. Conclusion**

Sequential access processes records in a fixed order, whereas direct access allows records to be accessed in any order. Direct access is particularly useful for applications such as databases that require quick access to specific records.

## **Quick Recall**

**Sequential Access = One record after another.**

**Direct Access = Access any record directly.**

Remember:

1. Order: Fixed sequence vs any order.
    
2. Pointer: Automatically advances vs specified record.
    
3. Searching: Processes preceding records vs direct retrieval.
    
4. Examples: Text editing vs databases.
    
5. Usage: Sequential processing vs quick record retrieval.
    

SYIT Semester III– OPERATING SYSTEM(1).pdf

SYIT Semester III– OPERATING SYSTEM(1).pdf


# **What is an index-sequential access method, and why is a master index used with very large files? (5 Marks)**

## **1. Definition of Index-Sequential Access Method**

**Index-sequential access** is a file access method in which an auxiliary index is used to locate records quickly.

The index contains **pointers to the various blocks** of a file. To find a particular record, the system first searches the index and then uses the pointer obtained to access the required record directly.

## **2. Working of Index-Sequential Access**

1. **Index creation:** An auxiliary index is created for the file.
    
2. **Key mapping:** The index contains keys and pointers to the locations of records or blocks.
    
3. **Index searching:** When a particular record is required, the system first searches the index.
    
4. **Pointer retrieval:** The index provides a pointer to the location of the required record.
    
5. **Direct access:** The system uses that pointer to access and retrieve the required record directly.
    

## **3. Why Is a Master Index Used with Very Large Files?**

1. **Large index size:** With very large files, the index file itself may become too large to be conveniently stored in memory.
    
2. **Secondary indexes:** To manage this, an index for the index file may be created. The primary index contains pointers to secondary index files.
    
3. **Master index creation:** A small master index is introduced to point to the secondary indexes.
    
4. **Reduced searching:** Searching the master index reduces the range of the search in the secondary index.
    
5. **Faster record retrieval:** It limits the number of index entries that must be scanned before the required record is located and read directly.
    

## **4. Conclusion**

Index-sequential access uses an auxiliary index to locate records efficiently. A master index is used with very large files to reduce index searching and improve record retrieval.

## **Quick Recall**

**Index-Sequential Access = Search Index → Get Pointer → Access Record.**

**Master Index = Index of Secondary Indexes.**

Remember:

1. Auxiliary index contains pointers.
    
2. Search the index first.
    
3. Obtain the record's pointer.
    
4. Access the record directly.
    
5. Master index reduces the search range in large indexes.
    

SYIT Semester III– OPERATING SYSTEM(1).pdf


# **Define a Master File Directory (MFD) and a User File Directory (UFD). (5 Marks)**

## **1. Introduction**

A **two-level directory structure** is a file organisation method in which each user has a separate directory. It consists of two main components: the Master File Directory (MFD) and the User File Directory (UFD).

## **2. Master File Directory (MFD)**

The **Master File Directory (MFD)** is the main directory that maintains information about all users in the system.

1. **User identification:** It contains entries indexed by the user's name or account number.
    
2. **UFD location:** Each entry points to the corresponding user's User File Directory.
    
3. **User lookup:** When a user logs in or a job starts, the system searches the MFD to locate that user's UFD.
    

## **3. User File Directory (UFD)**

The **User File Directory (UFD)** is a private directory maintained separately for each user.

1. **File information:** It contains entries for the files belonging to that particular user.
    
2. **Unique file names:** All file names within a UFD must be unique.
    
3. **File searching:** When a user refers to a file, only that user's UFD is searched.
    
4. **Independent naming:** Different users can have files with identical names without causing naming conflicts.
    

## **4. Conclusion**

The MFD identifies users and points to their respective UFDs, while each UFD maintains the files belonging to its user. This two-level directory structure helps prevent file-name conflicts between different users.

## **Quick Recall**

**MFD = Master File Directory**

- Main directory of the system.
    
- Contains user names or account numbers.
    
- Points to individual UFDs.
    

**UFD = User File Directory**

- Private directory of each user.
    
- Contains that user's file entries.
    
- File names must be unique within the UFD.
    

**Remember:** MFD → Identifies the user → Points to UFD → UFD identifies the user's files.

SYIT Semester III– OPERATING SYSTEM(1).pdf



# **What is the difference between an absolute path name and a relative path name? (5 Marks)**

## **1. Introduction**

A **path name** specifies the location of a file within a directory structure. Operating systems commonly support two types of path names: absolute path names and relative path names.

## **2. Difference Between Absolute and Relative Path Names**

|Basis|Absolute Path Name|Relative Path Name|
|---|---|---|
|**1. Meaning**|Specifies the complete path from the root directory to the required file.|Specifies the path from the current or working directory to the required file.|
|**2. Starting point**|Always begins at the root directory.|Begins at the current working directory.|
|**3. Path information**|Contains the directory names followed from the root to the file, including the final file name.|Contains the directory names followed from the current directory to the file, including the final file name.|
|**4. Dependency**|Does not depend on the current working directory.|Depends on the current working directory.|
|**5. Usage**|Used when the complete location of a file needs to be specified.|Used when accessing files relative to the current working directory.|

## **3. Examples**

**A. Absolute Path Name**

`/home/student/documents/notes.txt`

This path starts from the root directory `/` and specifies the complete location of the file.

**B. Relative Path Name**

`documents/notes.txt`

If the current working directory is `/home/student`, this relative path identifies the same file.

## **4. Conclusion**

An absolute path name specifies a file's location starting from the root directory, whereas a relative path name specifies its location starting from the current working directory.

## **Quick Recall**

**Absolute Path = Root Directory to File.**

**Relative Path = Current Directory to File.**

Remember:

1. Starting point: Root vs current directory.
    
2. Path: Complete path vs path relative to current location.
    
3. Dependency: Independent vs dependent on working directory.
    
4. Example: `/home/student/documents/notes.txt` vs `documents/notes.txt`.
    

SYIT Semester III– OPERATING SYSTEM(1).pdf


# **Distinguish between a hard link and a symbolic link. (5 Marks)**

## **1. Introduction**

**Hard links** and **symbolic links** are two methods of sharing files in an acyclic-graph directory structure. They allow the same file to be accessed through multiple directory entries.

## **2. Difference Between Hard Link and Symbolic Link**

|Basis|Hard Link|Symbolic Link|
|---|---|---|
|**1. Meaning**|A directory entry that points directly to the shared file's data on disk.|A separate small file that contains a text pointer (path name) to the linked file.|
|**2. Reference**|Multiple directory entries refer to the same underlying file.|The link contains the path name of the actual file.|
|**3. Storage**|Does not create a separate copy of the file's data.|Creates a separate small file containing the path name.|
|**4. File deletion**|The file's data is not removed until every hard link to it has been deleted and its reference count reaches zero.|If the target file is deleted, the symbolic link may become a dangling link.|
|**5. Link resolution**|Points directly to the shared file's data.|The operating system resolves the stored path name to locate the actual file.|

## **3. Examples**

**A. Hard Link Example**

Suppose two directory entries point directly to the same file data on disk. Both entries refer to the same underlying file, and its data remains stored until all hard links are deleted.

**B. Symbolic Link Example**

Suppose a symbolic link contains the path name `/home/student/notes.txt`.

When the operating system encounters this link, it follows the stored path to locate the actual file. If the original file is deleted, the link may become a dangling link.

## **4. Conclusion**

A hard link directly references the shared file's data, whereas a symbolic link is a separate file containing the path name of the linked file. A symbolic link may become dangling if its target is deleted.

## **Quick Recall**

**Hard Link = Direct reference to file data.**

**Symbolic Link = Separate file containing a path name.**

Remember:

1. Reference: Direct data reference vs path-name pointer.
    
2. Storage: Shared underlying file vs separate small file.
    
3. Deletion: Data remains until all hard links are deleted vs may become dangling.
    
4. Resolution: Direct reference vs path resolution.
    

SYIT Semester III– OPERATING SYSTEM(1).pdf


# **What is meant by “mounting” a file system? (5 Marks)**

## **1. Definition of File-System Mounting**

**Mounting a file system** is the process of attaching a file system to an existing directory structure so that its files become available to processes on the system.

A file system must be mounted before it can be accessed and used by processes.

## **2. Working of File-System Mounting**

1. **Device selection:** The operating system is given the name of the device containing the file system.
    
2. **Mount point selection:** The location within the existing directory structure where the new file system will be attached is specified. This location is called the **mount point**.
    
3. **Mount point directory:** Typically, the mount point is an empty directory.
    
4. **File-system verification:** After mounting, the operating system checks whether the device contains a valid file system by examining its superblock or a similar structure.
    
5. **Directory structure update:** If the file system is valid, the operating system records the mounted file system and its type in its in-memory directory structure.
    
6. **File accessibility:** After successful mounting, files can be accessed using the usual path names.
    

## **3. Examples**

- **UNIX/Linux:** A file system containing a user's files may be mounted at `/home`.
    
- **USB drive:** A removable USB drive may be mounted at `/media/usb`. Its files can then be accessed through this directory.
    

**Windows:** Windows generally assigns each disk volume a separate root using drive letters such as `C:` or `D:`. Recent versions also support mounting a volume at an arbitrary directory.

## **4. Conclusion**

Mounting makes a file system available to the operating system by attaching it to an existing directory structure through a mount point. The operating system verifies the file system before allowing access to its files.

## **Quick Recall**

**Mounting = Attaching a file system to an existing directory structure.**

Remember the process:

1. Select the device.
    
2. Specify the mount point.
    
3. Check the file system.
    
4. Update the directory structure.
    
5. Make files accessible.
    

**Examples:** `/home` and `/media/usb`.

SYIT Semester III– OPERATING SYSTEM(1).pdf


# Explain, with a labelled diagram, the six basic operations that may be performed on a file.

## Introduction

A **file** is a **named collection of related information** recorded on **secondary storage**. It is treated as an **abstract data type**, and the operating system defines a set of operations for it. The **six basic operations** are **Create, Write, Read, Reposition, Delete and Truncate**.

## Six Basic File Operations

### 1. Creating a File

- **Space allocation:** The operating system first finds space for the new file in the **file system**.
- **Directory entry:** An entry for the new file is then made in the **directory**.

### 2. Writing a File

- **System call:** A write call specifies the **file name** and the **information to be written**.
- **Write pointer:** The system keeps a **write pointer** to the location of the next write. It is **updated automatically**.

### 3. Reading a File

- **System call:** A read call specifies the **file name** and the **memory location** where the next block should be placed.
- **Read pointer:** A **read pointer** tracks the location of the next read.
- **Common pointer:** In most systems, the read and write pointers are the **same**. This saves space and reduces complexity.

### 4. Repositioning Within a File

- **Directory search:** The directory is searched for the appropriate file entry.
- **File seek:** The **current file position** is set to a given value. Hence, this operation is also called **file seek**.

### 5. Deleting a File

- **Directory search:** The directory is searched for the named file.
- **Release:** Once found, all **file space** and the **directory entry** are released.

### 6. Truncating a File

- **Content removal:** The **contents** of the file are erased, but the file itself remains.
- **Attributes retained:** All attributes are kept, except **file length**, which is **reset to zero**.

## Related File Operations

1. **Additional operations:** **Append** (add data at the end), **Rename** (change the file name) and **Copy** (create a second, independent copy) are built on top of the basic operations.
2. **Open and Close:** Many systems require **open()** before a file is first used and **close()** after processing. This avoids repeated directory searches.
3. **Open-file table:** The **open()** call returns a pointer to an entry in the **per-process open-file table**. Later read, write and seek operations use this pointer instead of the file name, which **reduces overhead**.

## Conclusion

The six basic operations allow the operating system to **create, access, modify and remove files** in a controlled manner.

---

## Quick Recall

**Memory line:** **C**an **W**e **R**eally **R**emember **D**ata **T**oday?

1. **Create:** find space, make directory entry
2. **Write:** file name, data, write pointer
3. **Read:** file name, memory location, read pointer
4. **Reposition:** search directory, set position, file seek
5. **Delete:** release space and directory entry
6. **Truncate:** erase contents, keep attributes, length zero

**Related:** append, rename, copy, open(), close(), open-file table

---

**Draw the diagram in your exam:** The question asks for a labelled diagram, so don't skip it. I left it out of the answer because your formatting rules exclude diagrams. Your material has no figure for this topic, so this is a simple suggested one:

- Draw a box in the centre labelled **File**.
- Draw six boxes around it labelled **Create, Write, Read, Reposition (Seek), Delete** and **Truncate**.
- Join each box to the centre with a line.
- Add the caption **"Basic Operations on a File"**.

# Compare and contrast single-level, two-level, tree-structured, acyclic graph, and general graph directory structures. Under what circumstances would each be preferred?

## Introduction

A **directory** is a file that contains information about other files, such as their **name, location and attributes**. A **directory structure** organises these files, and the five structures differ mainly in **grouping, naming and sharing**.

## Types of Directory Structures

### 1. Single-Level Directory

1. **Structure:** All files are kept in **one directory**. It is easy to support and understand.
2. **Limitation:** Every file must have a **unique name**, and names become hard to remember as files increase.
3. **Preferred when:** The system is **very small** or **single-purpose**.

### 2. Two-Level Directory

1. **Structure:** A **Master File Directory (MFD)** points to a separate **User File Directory (UFD)** for each user.
2. **Comparison:** Unlike single-level, different users can use the **same file name**. However, it isolates users and makes cooperation difficult.
3. **Preferred when:** There are multiple **independent users**, as in early batch-oriented systems.

### 3. Tree-Structured Directory

1. **Structure:** Users can create **subdirectories** to any depth. Each file has a unique **path name**, which may be **absolute** or **relative**.
2. **Comparison:** It provides better **grouping and searching** than two-level, but does not allow branches to **share** files or directories.
3. **Preferred when:** A **general-purpose system** or personal computer needs organised files without sharing between branches.

### 4. Acyclic-Graph Directory

1. **Structure:** It is a tree-like structure that allows **shared files and subdirectories**, but **no cycles**. Sharing uses **hard links** or **symbolic links**.
2. **Comparison:** It is more flexible than a tree, but creates **deletion and accounting** problems. For example, deleting a target file can leave a **dangling symbolic link**.
3. **Preferred when:** Users need **controlled sharing**, such as two programmers working on a joint project.

### 5. General Graph Directory

1. **Structure:** Links are allowed between any directories, so **cycles** may occur.
2. **Comparison:** It gives **maximum naming flexibility**, but traversal may enter an **infinite loop**. Unreachable cycles need **garbage collection**, which is very time-consuming.
3. **Preferred when:** Maximum flexibility is essential in an **advanced system**. It is rarely used and needs care.

## Comparison Table

|Structure|Grouping|Sharing|Cycles|Main problem|
|---|---|---|---|---|
|**Single-level**|None|One common directory|No|Name clashes|
|**Two-level**|By user|Limited, using path names|No|User isolation|
|**Tree**|Subdirectories|No sharing between branches|No|No shared objects|
|**Acyclic graph**|Subdirectories|Yes|No|Deletion and accounting|
|**General graph**|Subdirectories|Yes|Allowed|Complex traversal|

## Conclusion

Directory structures become **more flexible but more complex** from single-level to general graph, so the choice depends on the need for **organisation and sharing**.

---

## Quick Recall

**Memory line:** **S**ome **T**eachers **T**each **A**ll **G**rades

1. **Single-level:** one directory, unique names, small system
2. **Two-level:** MFD, UFD, independent users
3. **Tree:** subdirectories, path names, general-purpose system
4. **Acyclic graph:** sharing, links, no cycles, joint projects
5. **General graph:** cycles, garbage collection, rare advanced use

**Flow:** one folder, user folders, subfolders, sharing, cycles

---

**Note:** You didn't give marks, so I wrote this as a **7-mark answer**.


# Describe the sequential, direct, and indexed access methods in detail. Explain why database systems typically prefer direct or indexed access over sequential access.

## Introduction

An **access method** is the way in which information stored in a file is **accessed and read into computer memory**. The three principal methods are **sequential, direct and indexed access**.

## Sequential Access

1. **Basic idea:** Information is processed **in order**, one record after another. It is the **simplest and most common** method.
2. **Read and write:** A **read** gets the next portion and advances the **file pointer**. A **write** adds data at the **end of the file**, which creates a new end of file.
3. **Movement:** The file can be **reset** to the beginning. Some systems can also **skip** forward or backward by **n records**.
4. **Uses:** It is used by **text editors and compilers**, and for **log files and tape processing**.

## Direct (Relative) Access

1. **Basic idea:** The file is viewed as a **numbered sequence of blocks or records**. Programs can read or write them in **any order**.
2. **Record format:** It is used with **fixed-length logical records** and is based on the **disk model**, since disks allow random access to any block.
3. **Relative block number:** It gives the block's position from the **beginning of the file**. The first block is **block 0**, even if its physical location is different.
4. **Example:** A program may **read block 14**, then **read block 53**, and then **write block 7**.

## Indexed Access

1. **Basic idea:** It is generally built on **direct access**. An **index**, like the index of a book, contains **pointers** to file blocks.
2. **Working:** The **index is searched first**. The pointer obtained is then used to **directly access** the file and find the required record.
3. **Large files:** If the index is too large to keep in memory, an **index for the index** is created. The **primary index** points to **secondary index files**, which point to the data.
4. **Index-sequential access:** A small **master index** narrows the search in the secondary index. This reduces the number of entries scanned.

## Why Databases Prefer Direct or Indexed Access

1. **Immediate access:** Databases hold **large amounts of information** and need specific records quickly.
2. **No unnecessary reading:** Sequential access reads preceding records to reach the required one. **Direct access** computes the block and reads it directly.
3. **Fast key-based search:** **Indexed access** maps a **key** to a record location. For example, a database can use a student's **roll number** to locate that student's record.
4. **Random requests:** Database queries may request records in **any order**. Direct and indexed access support this, and modern database indexes use structures such as the **B+ tree**.

## Conclusion

**Sequential access** suits processing data in order, while **direct and indexed access** suit databases because they locate required records **quickly**.

---

## Quick Recall

**Memory line:** **Sequential = in order, Direct = by number, Indexed = by key**

- **Sequential:** one after another, file pointer, reset and skip, editors and compilers
- **Direct:** numbered blocks, fixed-length records, block 0, order 14, 53, 7
- **Indexed:** index, pointers, primary and secondary index, master index
- **Database preference:** immediate access, no unnecessary reading, key search, random requests

---

**Note:** You didn't give marks, so I wrote this as a **7 to 8 mark answer**.


# Discuss the problem of cycles in a general graph directory structure and explain the two techniques commonly used to overcome it.

## Introduction

A **general graph directory** allows **links between any two directories**. This can create **cycles**, where following the links leads back to an already visited directory.

## Problem of Cycles

1. **Cause:** Cycles can occur when the restriction on **links to subdirectories** is relaxed and arbitrary links are permitted.
2. **Traversal problem:** Routines that visit every file, such as **backup**, must be able to handle cycles.
3. **Infinite loop:** A routine may keep following a **cyclic reference forever** unless it avoids revisiting it.
4. **Reference-count problem:** Directories in a cycle may **reference one another**. Their **reference counts stay above zero**, even when the group cannot be reached from the **root**.
5. **Wasted disk space:** Such unreachable structures are called **orphaned cyclic structures**. Reference counting alone cannot reclaim their space.

## Techniques to Overcome the Problem

### 1. Limiting Links or Aliases

1. **Basic idea:** The use of **links or aliases** is greatly restricted while constructing directories.
2. **Working:** The structure is kept **acyclic by design**. For example, new links are typically limited to **files rather than subdirectories**.
3. **Benefit:** Cycles are **prevented from occurring**, so traversal is simpler.
4. **Limitation:** It reduces **naming and sharing flexibility**.

### 2. Garbage Collection

1. **Basic idea:** Cycles are permitted, and **unreachable space is reclaimed** later.
2. **Traverse and mark:** The **whole file system** is traversed, and all **accessible objects are marked**.
3. **Reclaim:** Everything that is **not marked** is removed, and its space is freed.
4. **Limitation:** It is **extremely time-consuming**. It is rarely used unless necessary, such as when **disk space is dangerously low**.

## Conclusion

**Limiting links prevents cycles**, while **garbage collection cleans up unreachable cyclic structures**.

---

## Quick Recall

**Memory line:** **Cycles cause loops and waste; restrict links or collect garbage.**

- **Cause:** arbitrary links between directories
- **Problems:** infinite loop, reference count above zero, orphaned structures, wasted space
- **Technique 1:** limit links, stay acyclic, less flexibility
- **Technique 2:** traverse, mark, reclaim, time-consuming

---

**Note:** You didn't give marks, so I wrote this as a **7-mark answer**.


# With the help of a diagram, explain the layered structure of a file system, describing the responsibility of each layer from the I/O control layer up to the logical file system.

## Introduction

A **file system** is organised into **layers**. Each layer **uses the services of the layer below it** to provide features to the layer above. This **reduces design and implementation complexity**.

## Layers of the File System (Bottom to Top)

### 1. I/O Control Layer

1. **Components:** It consists of **device drivers** and **interrupt handlers**, which transfer information between **main memory and disk**.
2. **Device driver:** It acts as a **translator**. It converts a high-level command, such as **"retrieve block 123"**, into **hardware-specific instructions** for the controller.

### 2. Basic File System

1. **Block commands:** It issues **generic commands** to the device driver to **read and write physical blocks**, identified by their **disk addresses**.
2. **Buffers and caches:** It generally manages **memory buffers and caches** for file-system, directory and data blocks. A buffer is **allocated before transfer** and freed afterwards.

### 3. File-Organisation Module

1. **Address translation:** It knows about files and translates **logical block addresses** into **physical block addresses**, using the file's allocation type and location.
2. **Free-space manager:** It **tracks unallocated blocks** and provides them when requested.

### 4. Logical File System

1. **Metadata management:** It manages all file-system information **except the actual file contents**. It also manages the **directory structure**.
2. **File-Control Block:** It maintains file structure using **FCBs**, called **inodes** in UNIX. An FCB stores details such as **ownership, permissions, size and data location**.
3. **Protection:** It checks the requesting process against the file's **access permissions** before passing the request downward.

## Benefit of Layering

**Code sharing:** Multiple file systems can share the **basic file system and I/O control layer**, while using their own upper layers. The UNIX/Linux **Virtual File System (VFS)** uses this approach in a related form.

## Conclusion

The layered design converts a **user's file request** into **physical disk block transfers** in an organised manner.

---

## Quick Recall

**Memory line (top to bottom):** **L**azy **F**riends **B**ring **I**ce-cream

- **Logical file system:** metadata, directory, FCB, protection
- **File-organisation module:** logical to physical blocks, free space
- **Basic file system:** block read and write, buffers, caches
- **I/O control:** device drivers, interrupt handlers
- **Benefit:** less complexity, code sharing

---

**Draw the diagram in your exam:** I left it out of the answer because your formatting rules exclude diagrams. Draw boxes **one below another**, joined by downward arrows, in this order:

1. **Application Programs**
2. **Logical File System**
3. **File-Organisation Module**
4. **Basic File System**
5. **I/O Control**
6. **Devices (Disk)**

Caption it **"Layered File-System Architecture"**. This matches Figure 6.9 in your material, so check your copy for its exact labels.


# Explain the concept of file sharing in a multiuser environment. How do access-control lists improve upon the traditional owner/group/other protection scheme?

## Introduction

**File sharing** allows different users to access the same **files and directories**. It helps users **collaborate** and avoids keeping duplicate copies, but access must be controlled through **protection mechanisms**.

## File Sharing in a Multiuser Environment

1. **Owner and group:** The **owner** can change attributes and grant access. Other users may receive some of these rights, individually or as members of a **group**.
2. **Sharing over a network:** Files on **remote computers** can also be shared. A **distributed file system** attaches a remote file system to the local directory structure.
3. **Shared lock:** It works like a **reader lock**. Several processes can hold it **at the same time**.
4. **Exclusive lock:** It works like a **writer lock**. Only **one process** can hold it at a time, which helps prevent reading **partially updated data**.

## Traditional Owner/Group/Other Scheme

1. **Owner:** Usually the user who **created the file**.
2. **Group:** A set of users who **share the file** and need similar access.
3. **Other:** **All remaining users** in the system.
4. **Permissions:** Each class has separate **read, write and execute** permissions. The scheme is **economical but coarse**.

## Improvements Provided by Access-Control Lists

An **Access-Control List (ACL)** specifies the **operations allowed to individual users or groups** for a file.

1. **Individual control:** Permissions can be set for **specific users**, not only for three broad classes.
2. **Multiple groups:** Different users and groups can receive **different permissions** on the same file.
3. **Finer control:** For example, one user may be allowed to **read and write**, while another is allowed only to **read**.
4. **Trade-off:** ACLs need a **larger, more complex data structure**. The list must be consulted, and possibly searched, on access, causing a small **run-time overhead**.

## Comparison

|Feature|Owner/Group/Other|Access-Control List|
|---|---|---|
|**Access given to**|Three user classes|Listed users and groups|
|**Level of control**|Coarse|Fine|
|**Data structure**|Simple and economical|Larger and more complex|
|**Overhead**|Lower|Slightly higher|

## Conclusion

ACLs provide **more precise protection** than the owner/group/other scheme, at the cost of extra **storage and processing**.

---

## Quick Recall

**Memory line:** **Share files, lock updates, control users.**

- **Sharing:** collaboration, owner, group, network
- **Locks:** shared for readers, exclusive for writer
- **Traditional:** owner, group, other; read, write, execute
- **ACL:** individual users, multiple groups, fine control
- **Trade-off:** larger list, run-time overhead

---

**Note:** You didn't give marks, so I wrote this as a **7-mark answer**.


# What is a file-control block (FCB)? Describe the information it typically stores and its role during the processing of an open() system call.

## Introduction

A **File-Control Block (FCB)** is a data structure that stores the **metadata of a file**. It is called an **inode** in many UNIX-family file systems. The **logical file system** uses it to get the information needed for file operations.

## Information Stored in an FCB

1. **File permissions:** Specify the **access rights** to the file.
2. **File dates:** Record the **creation, access and write** dates.
3. **Owner and group:** Identify the **user and group** associated with the file.
4. **File size:** Stores the **size of the file**.
5. **Data block location:** Shows where the file's **data blocks** are stored.
6. **Index structure:** Modern index-based systems may store a pointer to it, such as **direct, indirect and doubly indirect blocks** or a **B-tree**.

## Role of FCB During open()

1. **File request:** The user or application supplies the file's **path name** to the **open()** call.
2. **Locating the FCB:** The operating system uses the path name to find the **corresponding FCB**.
3. **Protection check:** The **logical file system** compares the requesting process's identity with the **access permissions**.
4. **Loading into memory:** A copy of the FCB is loaded into an **in-memory table of open files**.
5. **Returning a handle:** An entry in the **per-process open-file table** is returned to the process as a **file descriptor** or **file handle**.
6. **Later operations:** **Read, write and seek** calls use this handle to reach the file information quickly.
7. **Performance benefit:** The system avoids **searching the directory again** for every input or output request.

## Conclusion

The **FCB** holds a file's essential information, and loading it during **open()** makes later access **efficient**.

---

## Quick Recall

**Memory line:** **FCB = file's identity card**

- **Stores:** permissions, dates, owner, group, size, data location, index pointer
- **open() flow:** path name, locate FCB, check permission, load into memory, return descriptor
- **Benefit:** fast read, write and seek without repeated directory search

---

**Note:** You didn't give marks, so I wrote this as a **7-mark answer**.