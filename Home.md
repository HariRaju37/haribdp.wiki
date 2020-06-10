## Lesson1: Basics of Python

### 1. State differences between Python 2 and Python 3 version.

Differences between Python 2 and Python 3:

**1. Print function Syntax:**

In Python 2, no need of parenthesis, where as in Python 3 parenthesis are must.

**2. Division Operator:**

In python 2, result will be nearest whole number.

7/5=2

In python 3, result will be float.

7/5=1.4

**3. String type:**
In Python 2, default string type is ASCII.
In Python 3, default String type is Unicode.

## Question2

2. Write a python program for the following

Input the string “Python” as a list of characters from console, delete at least 2 characters, reverse the resultant          string and print it.

Code:
val = str(input("Enter a word : "))
print("You have just entered:",val)
val = val[:-2]
print("You have just entered:",val)
val = val[::-1]
print("\n Reversed String =",val)




