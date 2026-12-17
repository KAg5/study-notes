# Define Regular Expressions.

## Introduction

A **Regular Expression (Regex)** is a **sequence of characters that defines a search pattern**. It is used to **search, match, extract, validate and replace** text in strings. Python supports Regular Expressions through the **`re` module**.

## Basic Concepts

1. **Search Pattern:** A pattern describes the text that needs to be found.
2. **re Module:** It is Python's **built-in module** for Regular Expressions. It must be imported before use.

```python
import re
```

3. **search() Function:** It searches a string for a pattern and returns a **match object** if found. Otherwise, it returns `None`.

```python
import re
text = "Welcome to Python Programming"
if re.search("Python", text):
    print("Pattern Found")     # Output: Pattern Found
```

4. **findall() Function:** It returns **all matching patterns** as a list.

## Sequence Characters

**Sequence characters** begin with a **backslash (`\`)** and match specific types of characters.

5. **Digits:** `\d` matches a digit, while `\D` matches a non-digit.
6. **Word Characters:** `\w` matches letters, digits and underscore. `\W` matches non-word characters.
7. **Whitespace:** `\s` matches spaces and tabs, while `\S` matches non-whitespace characters.

```python
print(re.findall(r"\d", "Roll No: 101"))     # Output: ['1', '0', '1']
```

## Special Characters

**Special characters**, also called **metacharacters**, have special meanings in patterns.

8. **Any Character:** `.` matches any single character except a new line by default.
9. **Position Characters:** `^` matches the **beginning** of a string, and `$` matches the **end**.
10. **Repetition Characters:** `*` means **zero or more**, `+` means **one or more**, and `?` means **zero or one** occurrence. `{}` specifies the number of repetitions.
11. **Character Sets:** `[abc]` matches any one of the listed characters. `[^0-9]` matches a non-digit.
12. **Grouping and OR:** `()` groups patterns, and `|` means **logical OR**, as in `cat|dog`.

## Applications

13. **Data Validation:** Regex checks the format of **email addresses, phone numbers and passwords**.
14. **Text Processing:** It is used for **data cleaning, web scraping, information extraction from HTML and log file analysis**.

## Conclusion

**Regular Expressions** provide a powerful and simple way to perform **pattern matching and text processing**.

---

## Quick Recall

_For revision only. Do not write this in the exam._

- **Definition:** Sequence of characters, search pattern
- **Uses:** Search, Match, Extract, Validate, Replace
- **Module and functions:** `re`, `search()`, `findall()`
- **Sequences:** `\d \D`, `\w \W`, `\s \S`
- **Special:** `.`, `^ $`, `* + ? {}`, `[]`, `() |`
- **Applications:** Validation, Cleaning, Scraping, HTML, Logs


# Explain the purpose of the re module.

## Introduction

The **`re` module** is Python's **built-in module** for working with **Regular Expressions**. Its purpose is to **search, match, extract, validate and replace** text using **patterns**.

**Syntax:**

```python
import re
```

## Main Purposes of the re Module

1. **Pattern Matching:** It checks whether text follows a particular **search pattern**.
2. **Searching Text:** The **`search()`** function finds the first occurrence of a pattern. It returns a **match object** if found, otherwise **`None`**.

```python
import re
text = "Welcome to Python Programming"
if re.search("Python", text):
    print("Pattern Found")     # Output: Pattern Found
```

3. **Finding All Matches:** The **`findall()`** function returns **all matching patterns** as a list.

```python
print(re.findall(r"\d", "Roll No: 101"))
# Output: ['1', '0', '1']
```

4. **Extracting Information:** It retrieves required data, such as **email addresses** and **mobile numbers**, from text.

```python
text = "Mobile: 9876543210"
print(re.findall(r"\d{10}", text))
# Output: ['9876543210']
```

5. **Replacing Text:** The **`sub()`** function replaces matching text with new text.

```python
print(re.sub("Java", "Python", "I like Java"))
# Output: I like Python
```

6. **Data Validation:** It checks the **format** of email addresses, phone numbers and passwords.
7. **Using Sequence Characters:** It supports sequences such as **`\d`** (digit), **`\w`** (word character) and **`\s`** (whitespace).
8. **Using Special Characters:** It supports **metacharacters** such as **`.`**, **`^`**, **`$`**, **`*`** and **`+`** to define advanced patterns.

## Applications of the re Module

9. **HTML Information Retrieval:** It extracts simple information, such as a **web page title**.

```python
html = "<title>Python Tutorial</title>"
print(re.findall(r"<title>(.*?)</title>", html))
# Output: ['Python Tutorial']
```

10. **Web Scraping:** It extracts required data from **web pages**.
11. **Data Cleaning:** It removes **unwanted characters** from data.
12. **Document Searching:** It searches for **keywords** in documents.
13. **Log File Analysis:** It helps to find **suspicious patterns** for cybersecurity.
14. **Social Media Processing:** It detects **hashtags and mentions**.

## Conclusion

The **`re` module** makes **text searching and processing** easier through pattern matching.

---

## Quick Recall

_For revision only. Do not write this in the exam._

- **Definition:** Built-in module, Regular Expressions, `import re`
- **Purposes:** Match, Search, Find all, Extract, Replace, Validate
- **Functions:** `search()`, `findall()`, `sub()`
- **Patterns:** `\d \w \s` and `. ^ $ * +`
- **Applications:** HTML, Scraping, Cleaning, Documents, Logs, Social media


# Differentiate between sequence characters and special characters.

## Introduction

**Sequence characters** and **special characters** are used to define patterns in **Regular Expressions**. **Sequence characters** begin with a **backslash (`\`)** and match specific types of characters. **Special characters**, also called **metacharacters**, are symbols with special meanings that help to build search patterns.

## Differences between Sequence Characters and Special Characters

|No.|Basis|Sequence Characters|Special Characters|
|---|---|---|---|
|1|**Meaning**|Represent specific **types of characters**.|Define **rules and structure** of a pattern.|
|2|**Form**|Begin with a **backslash**.|Are symbols used without a backslash for their special meaning.|
|3|**Main Purpose**|Match digits, word characters and whitespace.|Specify position, repetition, choice and grouping.|
|4|**Examples**|`\d`, `\w`, `\s`|`.`, `^`, `$`, `*`, `+`|
|5|**Position Matching**|The listed sequences do not specify the start or end of a string.|`^` matches the start and `$` matches the end.|
|6|**Repetition**|They do not specify repetition by themselves.|`*`, `+`, `?` and `{}` specify repetition.|
|7|**Grouping and Choice**|The listed sequences do not group patterns.|`()` groups patterns and a vertical bar means **OR**.|

## Common Sequence Characters

1. **Digit and Non-digit:** `\d` matches a digit, while `\D` matches a non-digit.
2. **Word and Non-word:** `\w` matches letters, digits and underscore. `\W` matches other characters.
3. **Space and Non-space:** `\s` matches whitespace, while `\S` matches non-whitespace.
4. **Line and Tab:** `\n` matches a new line and `\t` matches a tab.

## Common Special Characters

5. **Any Character:** `.` matches any single character except a new line by default.
6. **Position:** `^` checks the **beginning** and `$` checks the **end**.
7. **Repetition:** `*` means **zero or more**, `+` means **one or more**, and `?` means **zero or one**.
8. **Character Set:** `[abc]` matches `a`, `b` or `c`.

## Example

```python
import re
text = "Roll 101"

print(re.findall(r"\d", text))      # Sequence character
# Output: ['1', '0', '1']

print(re.findall(r"^Roll", text))   # Special character
# Output: ['Roll']
```

## Conclusion

**Sequence characters** mainly identify **what type of character** to match, while **special characters** control **how the pattern is matched**.

---

## Quick Recall

_For revision only. Do not write this in the exam._

- **Sequence:** Backslash, character type
- **Special:** Metacharacters, pattern rules
- **Differences:** Meaning, Form, Purpose, Examples, Position, Repetition, Grouping
- **Sequence pairs:** `\d \D`, `\w \W`, `\s \S`, `\n \t`
- **Special:** `.`, `^ $`, `* + ?`, `[]`
- **Memory line:** **"Sequence = WHAT, Special = HOW"**



# Explain any five sequence characters with examples.

## Introduction

**Sequence characters** are special sequences in **Regular Expressions** that begin with a **backslash (`\`)**. They are used to match **specific types of characters**, such as digits, spaces and word characters. They are used with Python's **`re` module**.

The following examples use `import re` and the **`findall()`** function, which returns **all matches as a list**.

## 1. Digit Character: `\d`

1. **Purpose:** `\d` matches any **digit**, such as 0 to 9.
2. **Use:** It is useful for extracting **roll numbers and mobile numbers**.

```python
print(re.findall(r"\d", "Roll 101"))
# Output: ['1', '0', '1']
```

## 2. Non-digit Character: `\D`

3. **Purpose:** `\D` matches any character that is **not a digit**.
4. **Use:** It matches letters, spaces and symbols.

```python
print(re.findall(r"\D", "A1@2"))
# Output: ['A', '@']
```

## 3. Word Character: `\w`

5. **Purpose:** `\w` matches **letters, digits and underscore (`_`)**.
6. **Use:** It is useful for finding characters in **words and usernames**.

```python
print(re.findall(r"\w", "a_1@"))
# Output: ['a', '_', '1']
```

## 4. Non-word Character: `\W`

7. **Purpose:** `\W` matches any **non-word character**.
8. **Use:** It identifies characters such as **`@`, `#`, `%` and spaces**.

```python
print(re.findall(r"\W", "a@b#c"))
# Output: ['@', '#']
```

## 5. Whitespace Character: `\s`

9. **Purpose:** `\s` matches any **whitespace character**, such as a space, tab or new line.
10. **Use:** It is useful for finding or separating text at **spaces**.

```python
print(re.findall(r"\s", "I love Python"))
# Output: [' ', ' ']
```

## Important Points

11. **Raw String:** The prefix **`r`** treats backslashes literally in the Python string, so the pattern reaches the `re` module correctly.
12. **Opposite Pairs:** **`\d` and `\D`** are opposites. Similarly, **`\w` and `\W`** are opposites.

## Conclusion

**Sequence characters** provide a **short and simple way** to match common types of characters.

---

## Quick Recall

_For revision only. Do not write this in the exam._

- `\d`: Digit
- `\D`: Non-digit
- `\w`: Letter, digit, underscore
- `\W`: Non-word character
- `\s`: Whitespace
- **Points:** `r` for raw string, `findall()` returns a list
- **Memory line:** **"Small matches, Capital opposite"**


# Explain any five special characters with examples.

## Introduction

**Special characters**, also called **metacharacters**, are symbols with **special meanings** in **Regular Expressions**. They are used to define **search patterns** with Python's **`re` module**.

The following examples use `import re` and the **`findall()`** function, which returns **all matches as a list**.

## 1. Dot Character: `.`

1. **Purpose:** The dot matches **any single character** except a new line by default.
2. **Use:** It is used when one character in a pattern can vary.

```python
print(re.findall(r"P.thon", "Python Pithon Pthon"))
# Output: ['Python', 'Pithon']
```

## 2. Caret Character: `^`

3. **Purpose:** The caret matches the **beginning of a string**.
4. **Use:** It checks whether a string **starts** with a particular pattern.

```python
print(re.findall(r"^Python", "Python is easy"))
# Output: ['Python']
```

## 3. Dollar Character: `$`

5. **Purpose:** The dollar symbol matches the **end of a string**.
6. **Use:** It checks whether a string **ends** with a particular pattern.

```python
print(re.findall(r"Python$", "I love Python"))
# Output: ['Python']
```

## 4. Asterisk Character: `*`

7. **Purpose:** The asterisk matches **zero or more occurrences** of the preceding character or group.
8. **Use:** In `ab*`, the letter `a` is required, while `b` can appear any number of times or be absent.

```python
print(re.findall(r"ab*", "a ab abbb"))
# Output: ['a', 'ab', 'abbb']
```

## 5. Plus Character: `+`

9. **Purpose:** The plus symbol matches **one or more occurrences** of the preceding character or group.
10. **Use:** In `ab+`, at least **one `b`** must follow `a`.

```python
print(re.findall(r"ab+", "a ab abbb"))
# Output: ['ab', 'abbb']
```

## Important Points

11. **Position Characters:** **`^` and `$`** specify **where** a match should occur.
12. **Repetition Characters:** **`*` and `+`** specify **how many times** the preceding item can occur.

## Conclusion

**Special characters** help to create **flexible and powerful search patterns**.

---

## Quick Recall

_For revision only. Do not write this in the exam._

- `.`: Any one character
- `^`: Beginning
- `$`: End
- `*`: Zero or more
- `+`: One or more
- **Memory line:** **"Any, Start, End, Zero+, One+"**


# Write a Python program to validate an email address using Regular Expressions.

## Introduction

**Email validation** is the process of checking whether an email address follows the **correct format**. It can be performed using a **Regular Expression** and Python's **`re` module**.

## Program

```python
import re

# Accept an email address from the user
email = input("Enter email address: ")

# Define the email pattern
pattern = r"^[\w.+-]+@[\w-]+(\.[\w-]+)+$"

# Validate the email address
if re.search(pattern, email):
    print("Valid Email Address")
else:
    print("Invalid Email Address")
```

## Sample Output 1

```text
Enter email address: student@gmail.com
Valid Email Address
```

## Sample Output 2

```text
Enter email address: student@gmail
Invalid Email Address
```

## Explanation of the Program

1. **Import Module:** `import re` imports the Regular Expression module.
2. **Accept Input:** The **`input()`** function accepts the email address as a string.
3. **Define Pattern:** The variable `pattern` stores the required email format. The prefix **`r`** represents a **raw string**.
4. **Validate Email:** The **`search()`** function checks the email against the pattern. The **`if-else`** statement displays the result.

## Explanation of the Pattern

5. **Start:** `^` marks the **beginning** of the string.
6. **Username:** `[\w.+-]+` matches **one or more** letters, digits, underscores, dots, plus signs or hyphens.
7. **At Symbol:** `@` separates the **username** and **domain name**.
8. **Domain Name:** `[\w-]+` matches one or more word characters or hyphens.
9. **Domain Extension:** `(\.[\w-]+)+` requires at least one part beginning with a dot, such as **`.com`** or **`.ac.in`**. Here, `\.` means an actual dot.
10. **End:** `$` marks the **end** of the string.

## Important Point

11. **Format Checking:** This is a **basic validation**. It does not cover every email rule or check whether the email account actually exists.

## Conclusion

**Regular Expressions** provide a simple way to **check the basic format of an email address**.

---

## Quick Recall

_For revision only. Do not write this in the exam._

- **Steps:** Import `re`, Input, Pattern, `search()`, `if-else`
- **Pattern order:** `^`, Username, `@`, Domain, `.extension`, `$`
- **Valid:** `student@gmail.com`
- **Invalid:** `student@gmail`
- **Limit:** Checks format only
- **Memory line:** **"Start, Name, At, Domain, Dot, End"**


# Write a Python program to extract the title from an HTML file.

## Introduction

A **Regular Expression** can be used to extract simple information from an **HTML file**. The title of a web page is written between the **`<title>`** and **`</title>`** tags. Python's **`re` module** is used to find this text.

## HTML File: `sample.html`

```html
<html>
<head>
<title>Python Tutorial</title>
</head>
<body>
<h1>Welcome</h1>
</body>
</html>
```

## Python Program

```python
import re

# Open and read the HTML file
with open("sample.html", "r") as file:
    html = file.read()

# Extract the title
title = re.findall(r"<title>(.*?)</title>", html)

# Display the result
if title:
    print("Title:", title[0])
else:
    print("Title not found")
```

## Output

```text
Title: Python Tutorial
```

## Explanation of the Program

1. **Import Module:** `import re` imports the Regular Expression module.
2. **Open File:** The **`open()`** function opens `sample.html` in **read mode (`r`)**.
3. **with Statement:** It **automatically closes** the file after use.
4. **Read File:** The **`read()`** method reads the file contents into the variable `html`.
5. **Find Title:** The **`findall()`** function returns the matching title text as a **list**.
6. **Display Result:** `title[0]` gives the **first match**. If the list is empty, `"Title not found"` is displayed.

## Explanation of the Pattern

7. **Opening Tag:** `<title>` matches the **start** of the title.
8. **Grouping:** `()` **captures** only the text between the tags.
9. **Any Characters:** `.*` matches **zero or more characters** on the same line.
10. **Minimum Match:** `?` after `.*` makes it **non-greedy**, so it stops at the first closing tag.
11. **Closing Tag:** `</title>` matches the **end** of the title.

## Important Point

12. **Limitation:** This program is suitable for a **simple title on one line with lowercase tags**. For complex HTML, a parsing library such as **BeautifulSoup** is recommended.

## Conclusion

The **`re.findall()`** function provides a simple way to **extract the title from an HTML file**.

---

## Quick Recall

_For revision only. Do not write this in the exam._

- **Steps:** Import, Open, Read, Find, Display
- **File:** `with open("sample.html", "r")`
- **Pattern:** `<title>(.*?)</title>`
- **Parts:** Opening tag, Group, Any text, Non-greedy, Closing tag
- **Output:** `title[0]`
- **Limit:** Simple HTML, use BeautifulSoup for complex HTML
- **Memory line:** **"I ORFD" (Import, Open, Read, Find, Display)**