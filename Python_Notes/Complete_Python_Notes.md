## Print Function:

```python
print(anything) # It prints the output on the screen
```

If we want to print a string, we have to put it in double/single quotes:

```python
print("Aoa") 
```

Each calls prints the text on a newline by default.
If you want to print multiple words on the same line, you can use the end parameter:

```python
print("Hi!", end=" ")
print ("I am Ali") # This will print the text on same line
```

## Exit Function:

```python
exit()     # It terminates the script/program
```

## Mixing text and numbers in single output:

We can mix numbers and text and print them at the same time, provided that they are separated by a comma:

```python
print("I love ", "Allah the",1)
```

And when we separate outputs by a comma, by default it puts one space between them.
We can also use + to output multiple values but it doesn't put any space between them and the datatype of the output text should be syntactically correct:

```python
print ("Ali" + " is" + "My name") # : This is correct
print ("hi" + 425) # : Wrong
```

## Single output multiple times:

```python
print("Ya Ali\n" * 200) # It will print Ya Ali, 200 times. It works with other datatypes also.
```

## Taking Input:

We can take input using this function:

```python
input("What's your name: ")  # This text would be displayed before taking the input. It converts the input from the user to a string automatically
```

To store it into a variable, just do:

```python
name = input("What is your name : ")
```

The input function returns that input which is stored in the variable as string.
We can't pass more than one argument to input using the comma, but we can use plus for it:

```python
input("hello", "How are you") # This is wrong
input("hello" + "How are you") # This is correct
```

## Data Types:

In python, variables do not need to be declared separately. They are declared the moment they are assigned a value.
So, in python we can declare variables without mentioning their data types. This thing is awesome as compared to cpp, where we have to mention the data type while declaring variables
We can print the datatype of any variable using this syntax:

```python
print (type(variable))
```

Built-in data types:

* `int` i.e. `x = 3`

* `float` i.e, `x = 3.1`

* `complex` i.e, `x = 4 + 2j` # It consists of one real and the other imaginary part

* `bool` i.e, `x = True`

* `string` i.e, `x = "This is string"`

* `list` i.e, `x = ["apple", "banana", "cherry"]`

* `tuple` i.e, `x = ("apple", "banana", "cherry")`

* `range` i.e, `x = range(6)`

* `dict` i.e, `x = {"name" : "John", "age" : 36}`

* `set` i.e, `x = {"apple", "banana", "cherry"}`

* `frozenset` i.e, `x = frozenset({"apple", "banana", "cherry"})`

* `bool` i.e, `x = True`

* `bytes` i.e, `x = b"Hello"`

* `bytearray` i.e, `x = bytearray(5)`

* `memoryview` i.e, `x = memoryview(bytes(5))`

* `NoneType` i.e, `x = None`

## Range:

```python
for i in range(1, 11):
    print(i)
```

The key gotcha: `range(start, stop)` is exclusive of stop, so to include 10 you must write `range(1, 11)`.
If you just want to repeat something 10 times and don't care about the index value:

```python
for _ in range(10):
    print("hello")
```

This mirrors the C++ pattern `for (int i = 1; i <= 10; i++)` — Python's `range(1, 11)` is equivalent to `i < 11`, which is the same as `i <= 10`.

* `range(5)` : `0 1 2 3 4`

* `range(1,5)`: `1 2 3 4`

* `range(1,10,2)` : `1 3 5 7 9`

* `range(5,0,-1)`: `5 4 3 2 1`

## String:

* `lower()`: Converts all characters in a string to lowercase.

* `upper()`: Converts all characters in a string to uppercase.

* `capitalize()`: Capitalizes only the first character of the string.

* `title()`: Capitalizes the first letter of every word.

* `find(substring)`: Returns the lowest index where the substring is found. Returns -1 if not found.

* `count(substring)`: Returns the number of times a substring appears in the string.

* `startswith(substring)`: Returns True if the string starts with the specified substring.

* `endswith(substring)`: Returns True if the string ends with the specified substring.

* `strip([chars])`: Removes leading and trailing characters (whitespace by default).
  `"   hello   ".strip()` --> `"hello"`

* `replace(old, new)`: Replaces all occurrences of an old substring with a new one.

* `split([separator])`: Splits the string into a list of substrings based on the separator (whitespace by default).
  `"apple,banana,grape".split(",")` --> `['apple', 'banana', 'grape']`

* `join(iterable)`: Joins elements of an iterable (like a list) into a string, using the string as a separator.
  `"-".join(["2026", "11", "03"])` --> `"2026-11-03"`

* `isalnum()`: Returns True if all characters are alphanumeric (letters and numbers).

* `isalpha()`: Returns True if all characters are alphabetic letters.

* `isdigit()`: Returns True if all characters are digits.

* `isspace()`: Returns True if all characters are whitespace.

Note: Strings in Python are immutable, meaning none of these methods modify the original string in place. Instead, they return a new string (or list/boolean).

## fstring:

Decimal Precision (`:.nf`): Rounds floating-point numbers to $n$ decimal places.

```python
pi = 3.14159
print(f"Pi is approximately {pi:.2f}")  
# Output: Pi is approximately 3.14
```

Thousands Separator (`:,`): Adds a comma separator for readability.

```python
population = 8000000
print(f"City population: {population:,}")  
# Output: City population: 8,000,000
```

Percentage (`:%`): Multiplies by 100 and adds a % sign.

```python
score = 0.856
print(f"Score: {score:.1%}")  
# Output: Score: 85.6%
```

You can align text within a specific field width using alignment characters:

* `<`: Left-aligned

* `>`: Right-aligned (default for numbers)

* `^`: Centered

```python
name = "Alice"
print(f"{name:>10}")  # Right-aligned in a width of 10 -> '     Alice'
print(f"{name:<10}")  # Left-aligned in a width of 10  -> 'Alice     '
print(f"{name:^10}")  # Centered in a width of 10      -> '  Alice   '
```

You can also specify a fill character right before the alignment symbol:

```python
print(f"{name:*^10}")  # Centered, padded with '*' -> '**Alice***'
```

If you need to display numbers in binary, hexadecimal, or octal formats:

* `:b` – Binary

* `:x` or `:X` – Hexadecimal (lowercase or uppercase)

* `:o` – Octal

```python
number = 255
print(f"Binary: {number:b}")  # Output: Binary: 11111111
print(f"Hex: {number:x}")     # Output: Hex: ff
print(f"Octal: {number:o}")   # Output: Octal: 377
```

Conversion flags force Python to use a specific built-in function on the object before formatting it:

* `!s`: Calls str() on the value.

* `!r`: Calls repr() on the value (great for showing quotes around strings or debugging).

* `!a`: Calls ascii() on the value.

```python
text = "Hello"

print(f"{text!s}")  # Output: Hello
print(f"{text!r}")  # Output: 'Hello' (includes string quotes)
```

When working with datetime objects, you can format them directly inside an f-string using format codes:

```python
import datetime

now = datetime.datetime(2026, 11, 3, 14, 30)

print(f"Date: {now:%Y-%m-%d}")     # Output: Date: 2026-11-03
print(f"Time: {now:%H:%M:%S}")     # Output: Time: 14:30:00
```

## round() method:

Syntax:

```python
round(x,y)
```

This methods rounds 'x' to 'y' decimal places and returns the rounded value.
Example:

```python
print( round(3.124 + 2, 2) )
# Output : 5.12
```

## Lists:

List is a changeable (mutable) and ordered (indexed) collection of data which can store different datatypes unlike arrays
i.e, `thisIsAList = ["This", "is", "mix", 353, "data"]`
It's index, just like arrays starts from 0.
And the last value of the list can be accessed using the -1 index and so on.
But we here's the twist, you can print your entire list using the print function just as you print a simple variable:

```python
print (list_name)    # Just like that
```

We can append a list to a list just like we update any other variable of any datatype:

```python
list_name = list_name + ["new", "things", "to", "the", "list"]  # Pay attention to the fact that we are actually adding a list to a list
```

### 'append' method:

We can use the append function to put anything at the end of the list and the append means that it does not erase the previous list, in fact, it adds something at the end of the existing list

```python
list_name.append("new data")  # But we can add only one item at a time
list_name.append("something new", "everything new") # This will give us error
```

### 'extend' method:

In order to append multiple items in the list, we use the extend method. It is like adding a list to a list. It means that when we use extend method, we are actually passing the whole list as argument:

```python
orders.extend (["Rasmalai", "Desi Ghee", "Pure Desi Yogurt"]) # Look at this, we passed a list, not a single item
```

### 'insert' method:

If we want to put anything to a specific position (index) in a list. We use insert method. e.g,

```python
orders.insert(0, 52) # It will add 52 to the 0th (first) index of the list and push other items one step ahead
```

### 'clear' method:

If we want to, for some reason, delete our entire list, we can just type:

```python
orders.clear()   # Where orders is our list name, it can be anything and clear is the method to wipe it all.
```

### 'remove' method:

To delete something specific from the list, we use this method. But, in order to remove that thing, we must explicitly provide the exact value of that thing;

```python
orders = ["list", 23, "hi"]
orders.remove("list")   # It will remove "list" from this list.
orders.remove(34)       # This will give us an error because 34 does not exist in the list
```

### 'pop' method:

This method is used to remove items from the list using their index numbers:

```python
orders.pop(1)    # This will remove the item present on index 1, which is 2nd item. 
```

Fun Fact! It doesn't just delete that thing from the index, it also returns it. Which means, if we delete anything from the list using pop, we can also print it to make sure that we have deleted the right thing, or you can use it for some other purpose, I DON'T KNOW!!

```python
orders = ["list", 23, "hi"]
print(orders.pop(0)) 
# Result:
# list
```

### List Comprehension:

A list comprehension is a short way to build a new list from another group, in one line.
It is like telling a helper: "Take every apple, wash it, and put it in a new basket."
Comprehension:
A one-line way to build a list, set or dictionary from a loop.
A comprehension makes a new list. The old one stays the same.
The loop variable (like n) belongs to the comprehension. It does not leak out.

Why do we use it?

* Shorter than a normal 'for loop' with append.

* Easy to read once you know the pattern.

* Very common in real Python code.

Syntax:

```python
[expression for item in group]
```

Example: 

```python
print([n*n for n in range(0,6)])
#Here n*n is appended to the list after each iteration, which we are going to print
```

Position matters: 'if' at the end filters. 'if/else' at the front chooses:

```python
[expression for item in group if condition]
```

Example: 

```python
print([eve for eve in range(1, 11) if eve%2 == 0])
#Even numbers between 1 and 11 (11 excluded)
```

```python
[a_if_true if condition else b_if_false for item in group]
```

Example: 

```python
print([f"{num} is even" if num%2 == 0 else f"{num} is odd" for num in range(1, 11)])
```

If Expression is in the form of loop:

```python
print( [[row * col for col in range(1, 4)] for row in range(1, 4)] )
[[row * col for col in range(1, 4)] #This part is the Expression, it means that, for every iteration in the outer (second loop), 'for row in range(1, 4)', the whole loop would be executed and the output would be like this:
# [[1, 2, 3], [2, 4, 6], [3, 6, 9]]
```

## 'all()' Function and Generator Expression:

```python
def is_prime(n):
    return n > 1 and all(n % d != 0 for d in range(2, n))
print([n for n in range(20) if is_prime(n)])
```

Let me explain this code:
The Outer print statement has a list comprehension in it, the number n is appended to the list if the function is_prime(n) returns true, is_prime returns true when:

1. `n > 1`

2. There is another comprehension in which the loop runs from 2 to n (n excluded), if `n%d != 0` for all the values, only then would this all method return true.
   The outer print statement would run from 0 to 20, 20 excluded and print the list of prime numbers.

## 'enumerate()' Function:

Enumerate is a builtin python function, it takes an iterable (like a list or string) and adds a counter to it, returning a lazy iterator of `(index, item)` tuples. By-default, the counter starts from zero.

Example:
E:1

```python
with open("data.txt", "r",  encoding="utf-8") as file:
    for number, line in enumerate(file, start=1):  #If I don't write start=1, the counter would start from zero
        print(number, line.strip())
```

## Tuples:

Tuples can store data just as the list does, but they are immutable (unchangeable) while lists are mutable.
i.e, `thisIsATuple = ("Yes", "this", "is", "immutable")`

### Tuples vs list:

Tuples are faster than lists, because lists store data in two blocks of memory as it allows us to change data while tuples store data in one block making them more fast as compared to list

## Dictionary | Dict:

In a dict comprehension, a repeated key keeps the last value.
Empty `{}` is a dictionary, not a set.

Dictionary Comprehension:

```python
{k: v for x in group}	
# Where 'k' is the Key name and 'v' is the key value
```

Note: Comprehension is discussed in detail in the List Section

Examples:
E:1

```python
squares = {n: n * n for n in range(1, 6)}
print(squares)
```

E:2

```python
marks = {"Ali": 72, "Sara": 91, "Omar": 48, "Hina": 85}
passed = {name: mark for name, mark in marks.items() if mark >= 50}
```

E:3

```python
prices = {"tea": 2.0, "cake": 4.0}
with_tax = {item: round(price * 1.1, 2) for item, price in prices.items()}
print(with_tax)
```

## Sets:

Empty `{}` is a dictionary, not a set.

Set Comprehension:

```python
{x for x in group}
#It is a single item like in list and in curly braces, like dictionary.
```

Note: Comprehension is discussed in detail in the List Section

Examples:
E:1

```python
names = ["Ali", "Amna", "Sara", "Sana", "Salman"]
firsts = {name[0] for name in names}
print(sorted(firsts))
# Without sorted(set), it would print the values in random order, the insertion order itself is also not preserved.
```

## zip() Function:

`zip()` simply acts like a zipper on a jacket. It takes two (or more) lists and pairs their items together, first with first, second with second, and so on.

If one list is longer than the other, `zip()` just stops when the shorter list runs out.
It doesn't build the pairs until you wrap it in something like `list()` or `dict()`.
Zip returns the pairs in the form of tuples.

Example:
E:1

```python
names = ["Ali", "Sara"]
ages = [25, 22]
# Pairs them up: ("Ali", 25) and ("Sara", 22)
pairs = list(zip(names, ages))
```

## Variable Names:

Variable names = letters(A-Z & a-z) + numbers(0-9) + \_, but don't start with a number, and don't use reserved keywords.

Naming Conventions:

* Camel Case : `thisIsMyVariable`

* Pascal Case: `ThisIsMyVariable`

* Snake Case : `this_is_my_variable`

Many Values to Multiple Variables:
Python allows you to assign values to multiple variables in one line:

```python
x, y, z = 1243, "Hi", 41
```

Single value to Multiple Variables:

```python
x = y = z = "Orange"
```

Unpack a Collection:
If you have a collection of values in a list, tuple etc. Python allows you to extract the values into variables. This is called unpacking.

```python
fruits = ["apple", "banana", "cherry"]
x, y, z = fruits # But if we do x,y,z,a = fruits, it would give error
print(x)
print(y)
print(z)
```

Global vs Local Variable:
Normally, the variable created outside a particular function can be used in that function also and is global variable, but if a variable is created inside a function, it cannot be used outside it and it called Local Variable. In order to create a global variable inside a function, use the keyword "global" before it.
i.e.,

```python
global x
x = "Yes/No"  # Noticed something.... We wrote the keyword before the identifier to let the interpreter know that now, we are dealing with the global variable. If the global variable existed before and we still assigned it some value, it would overwrite the previous one, otherwise it would create a new global variable. Good Catch :)
```

## Semi-Colon:

Python uses new lines to complete a command, as opposed to other programming languages which often use semicolons or parentheses
But if we want to put multiple statements in single line, we can use semicolon between them.
For example:

```python
print("Hello World"); print ("HI")  # Correct
print("Hello World") print("HI") # Wrong
```

## Comment:

Single-line
In order to comment out anything in python script, just put a `#` behind it
you can use a multiline string.

Multiline
Since Python will ignore string literals that are not assigned to a variable, you can add a multiline string (triple quotes) in your code, and place your comment inside it:

```python
"""
This is a 
Multiline string
Trust me
"""
```

## Newline:

In Python, `\n` is used to generate a newline just as in cpp.

## To check Version of the interpreter:

```python
import sys
print (sys.version)
```

## Indentation:

Python uses indentation to indicate a block of code. The number of spaces is up to you as a programmer, the most common use is four, but it has to be at least one.
For example:

```python
if 5 > 2:
    print("Five is greater")
```

is not same as:

```python
if 5 > 2:
print("Five is greater")
```

You have to use the same number of spaces in the same block of code, otherwise Python will give you an error:

```python
if 5 > 2:
 print("Five is greater")
    print("Five is really greater than 2") # This is wrong because number of spaces in the same block are not the same
```

## Type Casting:

If you want to specify the data type of a variable, this can be done with casting.
`str`, `int`, `float`
For Example:

```python
x = str(3) # : Here 3 is not 3, it is "3"; a string. 
y = float(3) # : Here, 3 is 3.0
z = int("Hy") # This is wrong because Hy can never be an integer
```

And this type-casting is for changing to datatype to a new one. Such as this integer is changed to string.
But, if we put `""` around this 3 while using this casting method, it would be useless, because we would be changing a string to a string.
The thing inside the casting function must be a valid expression. Then Python attempts to convert its value to the requested type.

## Conditionals:

Conditionals have a very simple syntax, just write if, then the condition, colon. i.e,.

```python
if 5 > 2 :
 print ("This condition is true. Pretty obvious") # Keep Indentation in mind
else : 
 print ("False")
```

We can also use `or`, `and` etc just like we use `||` `&&` in cpp:

```python
if name == "Ali" or name == "ali":
 print ("Welcome Sir! You are our special guest!!")
elif name == "Ben" or name == "ben":          # Just as we use else if in c++ and elif in bash, we use elif in python.
 print ("Are you BEN 10!!!!")
 print ("Just kidding...Sorry Sir...Come in!")
else : 
 print ("Welcome " + name + " !!")
```

## Logical Operators:

We can use `'or'` and `'and'` etc as our logical operators just like we use `||` and `&&` in cplus plus
i.e,

```python
a,b = 10,20
if not a > b:   # If a is not greater than b. But, we can simply use if a <= b
 print("A is not greater than b")
```

## Attribute '.__name__':

In Python, classes and functions automatically carry a `__name__` attribute that stores their name as a plain string.

Example:
E:1

```python
a = 5
print(type(a).__name__)
# Output : 5
```

## repr() function:

`repr()` is a built-in Python function (not a method, since you call `repr(x)` rather than `x.repr()`) that returns a string showing the developer-facing, unambiguous representation of an object.
While `str()` formats an object to look nice for end users, `repr()` formats it so you can see its exact data type and contents, ideally looking like valid Python code you could copy-paste to recreate the object.
(Note: Under the hood, calling the function `repr(obj)` automatically triggers the object's internal `obj.__repr__()` dunder method.)

| Value | `print(x)` (uses str) | `print(repr(x))` | Why `repr()` helps | 
| ----- | ----- | ----- | ----- | 
| `"hello"` | `hello` | `'hello'` | Shows quotes so you know it's a string, not a variable | 
| `"5"` vs `5` | `5` vs `5` | `'5'` vs `5` | Distinguishes a string `"5"` from an integer `5` | 
| `"hi\n"` | `hi` (plus blank line) | `'hi\n'` | Reveals hidden characters like newlines (`\n`) or spaces | 
| `None` | `None` | `None` | Identical | 

Examples:
E:1

```python
text = "hello "  # Notice the trailing space
print(text)        
print(repr(text))
# Output: hello 
#         'hello '
```

## Try / Except (Exception Handling):

It is python's way of saying:
"Try to do this. If something goes wrong, don't crash, handle the error this way instead."
Exception:
An error that happens while the program runs.
Traceback:
The message Python prints about an error. Read the last line first.

Examples:
E:1

```python
quantity = input("How many do you want: ")
try:
    quantity = int(quantity)
    print("Sure Sir,", quantity, "it is!")
except ValueError:
    print("Invalid Choice! Insert an Integer")
# If the user enters any number i.e, 3, it is converted to int 3. Otherwise, it raises valueerror, i.e, user enters 'hi'. It cannot be converted into int, so it raises valueError which is treated by our Except Code
```

E:2
One except for several errors:

```python
for value in ["5", "x", None]:
    try:
        print(int(value))
    except (ValueError, TypeError) as error:
        print("Bad value:", repr(value), "->", type(error).__name__)
```

Simpler Version:
E:3

```python
for value in ["5", "x", None]:
    try:
        print(int(value))
    except (ValueError, TypeError) as error:
        print(error)
```

* `else`: Runs only when the try block had no error.

* `finally`: Runs always, error or not. Good for clean-up.

* `raise`: Make an error yourself.

* `Custom exception`: Your own error type, with a name that explains your problem.

Examples:
E:4

```python
text = "10"

try:
    number = int(text)
except ValueError:
    print("Not a number")
else:
    print("Good, got", number)
finally:
    print("Done (always printed)")

# Output: Good, got 10
#         Done (always printed)
```

Types of Errors:

| Error | Description | Example | 
| ----- | ----- | ----- | 
| `ValueError` | Right datatype, wrong value | `int("abc")` | 
| `TypeError` | Wrong datatype | `"5" + 81` | 
| `ZeroDivisionError` | Division by Zero | `10/0` | 
| `IndexError` | If The Requested Index Doesn't Exist | `print(["Ali"][1])` | 
| `KeyError` | Missing Dictionary Key | `print( {}["a"] )` | 
| `NameError` | Name not defined | `print(hi)` | 
| `FileNotFoundError` | File does not exist | `open("no.txt")` | 
| `AttributeError` | When the thing has no such method | `(5).upper()` | 

```python
# Accurate Error handling and Prioritization:
# E:5
num = input ("Enter something: ")
try :
    num = int(num)
    print ("Converted to Integer")
except ValueError as error:
    print(error)
except Exception:
    print("This is error!")

# 1. We  can deal with errors either by just writing 'Exception' or by writing the actual error name, 'ValueError' here, by the way, latter is the better way to do it.
# 2. We have also written "ValueError as error". This statement copies the actual error statement in the variable error, it can be anything.
# 3. We have written two except statements here, but the one closest to the error would be executed. In this case, the except statement 1 would be executed, but, if we encounter an error other than ValueError, Except statement 2 would be executed. We can write as many statements as we want, because it would make it easier for us to handle each error separately.
# 4. If we remove the 'except ValueError' statement, the second one would be executed. 
```

How to print Tracebacks safely:
code:
E:6

```python
import traceback
for value in ["5", "x", None]:
    try:
        print(int(value))
    except (ValueError, TypeError) as error:
        print(traceback.format_exc())
```

'finally' runs even when the function returns early:
E:7

```python
def test():
    try:
        return "from try"
    finally:
        print("cleaning up")
print(test())
# Output :	cleaning up
#           from try
```

Custom Errors:
E:8

```python
class InsufficientFundsError(Exception):
    """Raised when you try to take out too much money."""

def withdraw(balance, amount):
    if amount > balance:
        raise InsufficientFundsError(f"Need {amount - balance} more")
    return balance - amount

try:
    withdraw(100, 150)
except InsufficientFundsError as error:
    print("Denied:", error)
```

Custom Errors and Inheritance:

```python
class AppError(Exception):
    pass

class EmptyNameError(AppError):
    pass

def make_user(name):
    if not name.strip():
        raise EmptyNameError("Name is empty")
    return {"name": name}

try:
    make_user("   ")
except EmptyNameError as error:
    print("Specific:", error)
except AppError:
    print("General app error")

# Output : Specific: Name is empty
```

Why is `'except Empty...'` block executed and `'except AppError'` block isn't ?

As `EmptyNameError` inherits from `AppError`, every `EmptyNameError` IS ALSO an `AppError` (just like a Lion is also an Animal).
Here is how Python decides which except block runs:

* Order matters (top to bottom): Python checks except blocks from top to bottom and runs only the first one that matches.

* Specific first: Since `EmptyNameError` is placed on top, it catches `EmptyNameError` and prints `"Specific: Name is empty"`. Python then skips all remaining except blocks.

What if `AppError` were first? If you swapped the order and put `except AppError:` on top, `AppError` would catch `EmptyNameError` because of inheritance, and the specific `EmptyNameError` block below it would never run. Then the output would be:
`#Output : General app error`

Why keep `except AppError:` at the bottom?
It acts as a safety net. If the developer later adds another error class like `class InvalidEmailError(AppError):` and raises it inside the same function, the first block (`EmptyNameError`) won't match it, so it falls through and gets caught by `except AppError:` instead of crashing the program.

E:9
Re-raise, or chain with from, to keep the story

```python
def read_age(text):
    try:
        return int(text)
    except ValueError as error:
        raise ValueError(f"Bad age: {text!r}") from error

try:
    read_age("abc")
except ValueError as error:
    print(error)
    print("Because of:", repr(error.__cause__))
```

Explanation:
This code catches a confusing, low-level error and replaces it with a clearer one while keeping the original error attached for debugging. When `read_age("abc")` tries to convert `"abc"` into an integer with `int(text)`, Python throws a generic `ValueError` that doesn't explain where the bad data came from. Instead of letting that vague message crash the program on its own, the function's `except` block catches it, saves it in the variable `error`, and raises a brand-new, more helpful `ValueError` (`"Bad age: 'abc'"`, where `{text!r}` simply acts as a shortcut for `repr(text)` to wrap `'abc'` in quotes). By adding `from error` at the end of the `raise` line, Python links the two exceptions together like a chain, storing the older, original `ValueError` inside the new error's `.__cause__` attribute rather than throwing it away. Finally, the outer `try/except` block catches this new `ValueError` and prints both the user-friendly message (`error`) and the hidden underlying root cause (`error.__cause__`), giving developers the full story of what broke and why.

## Assert | A Debugging tool:

`assert` is a debugging tool that tests if a condition is True. If it is True, Python does nothing and moves on; if it is False, Python immediately crashes the program with an `AssertionError`.
Syntax:

```python
assert condition, "Optional error message"
```

Examples:
E:1

```python
def average(numbers):
    assert len(numbers) > 0, "list must not be empty"
    print ("Asserted successfully")
    return sum(numbers) / len(numbers)

try:
    average([])
except AssertionError as error:
    print("Assertion failed:", error)

# Output : Assertion failed: list must not be empty
```

## Function vs Methods:

* Function: A standalone block of code that is defined independently of any class. You can call it anywhere in your code after it's defined.

* Method: A function that is associated with a specific object or class. It belongs to the object's namespace.
  So, this method is just like the functions created inside the class which we have studied in cpp. But there is one difference:
  The `self` Parameter: In C++, the pointer to the current object (`this`) is implicit. You don't have to write it in your parameter list. In Python, you must explicitly include `self` (or whatever name you choose, though `self` is standard) as the first parameter in the method definition so the object can reference itself.

```cpp
class Dog {
public:
    void bark() { // 'this' is implicit
        cout << "Woof" << endl;
    }
};
```

```python
class Dog:
    def bark(self): # Self must be explicitly stated
        print ("Woof")
```

## lower() method:

In Python, `lower()` is a string method that returns a new string with all uppercase characters converted to lowercase, leaving the original string unchanged since strings are immutable. Non-alphabetic characters like numbers, spaces, and symbols are unaffected, and if the string already has no uppercase letters, the same string is returned as-is. It's most commonly used for case-insensitive comparisons, such as normalizing user input or matching data regardless of capitalization.

example:

```python
name = "Ben"
if name.lower() == "ben" :  # In this way if the user enters Ben or BEN or bEn, it is treated as ben which makes the code clean for us
    print ("You are Ben")
```

Compare this to:

```python
if name == "ben" or name == "Ben" or name == "BEN" :
    print ("You are Ben")
```

## Some Libraries:

Well.. Right now I don't know much about the python libraries, but I have learned a couple of them.

1. 

```python
import os
os.system("clear")   # It clears the terminal in a python system
```

2. 

```python
import time
time.sleep(x) # Replace x with any number and everything else is pretty self explanatory
```

3. 

```python
import platform
os.system("cls" if platform.system() == "Windows" else "clear")    # Clears the terminal on both windows and linux   
```

## Switch Case in python:

```python
match order:

    case 1:
        order = orders[0]
        price = prices[0]
     
    case 2:
        order = orders[1]
        price = prices[1]

    case 3:
        order = orders[2]
        price = prices[2]

    case 4:
        order = orders[3]
        price = prices[3]

    case _:                      # Default case
        print("Invalid Choice!")
        print("Please put a number between 1 - 8")
        print("Thank you :)")
        exit()
```

## File Handling:

File Handling Basics in Python
Python makes file handling simple using the built-in `open()` function.

Common modes:

* `"r"` — read

* `"w"` — write (creates a new file or overwrites an existing one)

* `"a"` — append

* `"x"` — create a new file; gives an error if it already exists

* `"b"` — binary mode, e.g. `"rb"`

* `"t"` — text mode (default)

1. Opening a file

```python
file = open("example.txt", "r")
```

2. Reading a file

Read the entire file:

```python
file = open("example.txt", "r")
content = file.read()
print(content)
file.close()
```

Read one line:

```python
file = open("example.txt", "r")
line = file.readline()
print(line)
file.close()
```

Read all lines into a list:

```python
file = open("example.txt", "r")
lines = file.readlines()
print(lines)
file.close()
```

3. Using `with` — recommended
   The `with` statement automatically closes the file:

```python
with open("example.txt", "r") as file:
    content = file.read()
    print(content)
# content = file.read() copies the whole file content into the variable.

# We can also store every line separately in the variable with this command:
  contentLines = file.readlines()
# It stores each line separately in a list.
    
# We can also read a single line from the file:
  contentLine = file.readline()
# readline() reads one line each time you call it
```

Example:

```python
with open("poem.txt", encoding="utf-8") as file:
    first = file.readline()
    second = file.readline()
print(repr(first), repr(second))   #See the repr function for more details
# Output: 'Roses are red\n' 'Violets are blue\n'
```

Using Enumerate function: #See the Enumerate function section for more details

```python
with open("data.txt", encoding="utf-8") as file:
    for number, line in enumerate(file, start=1):
        print(number, line.strip())
```

```python
from pathlib import Path
path = Path("poem.txt")
print(path.suffix)     #suffix: something that comes after something, path.suffix prints the file extension
print(path.stem)       #It prints the file name without extension 
```

To Open any file, read the entire file as one giant string, and automatically close the file:

```python
from pathlib import Path
path = Path("poem.txt")
print(path.read_text(encoding="utf-8").splitlines())
```

`encoding="utf-8"` ensures special characters (like emojis, accents, or non-English scripts) are decoded properly instead of crashing on different operating systems.
Result at this step: A single string with newline characters inside, e.g., `"Roses are red\nViolets are blue\n"`.

`.splitlines()`
Takes that single string and splits it into a list of strings wherever a line break (`\n`, `\r\n`, etc.) occurs, removing the newline characters themselves.

Final result: `['Roses are red', 'Violets are blue']`.

Why use `.splitlines()` instead of `.split("\n")`?

* Cross-platform: Automatically handles both Windows (`\r\n`) and Mac/Linux (`\n`) line endings.

* Cleaner ending: If the file ends with a trailing newline, `.split("\n")` leaves an annoying empty string `""` at the end of your list, whereas `.splitlines()` ignores that trailing newline cleanly.

(Note: Because `read_text()` loads the whole file into memory at once, it is great for small/medium text files like `poem.txt`, though for multi-gigabyte log files you would read line-by-line instead.)

4. Writing to a file

```python
with open("example.txt", "w") as file:
    file.write("Hello, Python!")
```

`"w"` overwrites existing content.

5. Appending to a file

```python
with open("example.txt", "a") as file:
    file.write("\nThis is a new line.")
```

`"a"` adds content to the end without deleting existing content.

6. Reading line by line
   This is useful for large files:

```python
with open("example.txt", "r") as file:
    for line in file:
        print(line.strip())
```

`strip()` removes the newline and extra whitespace around the line.

7. Checking if a file exists
   Using `pathlib`:

```python
from pathlib import Path
file = Path("example.txt")

if file.exists():
    print("File exists")
else:
    print("File does not exist")
```

Quick example

```python
# Write
with open("students.txt", "w") as file:
    file.write("Ali\nSara\nAhmed")

# Read
with open("students.txt", "r") as file:
    for student in file:
        print(student.strip())

# Append
with open("students.txt", "a") as file:
    file.write("\nZain")
```


## Object Oriented Programming (OOP):

The grouping of related functions, attributes and other related data into a single container, then managing relationship between multiple containers, hiding messy details and handling different forms is known as OOP.
* The Container/blueprint is the **Class**.
* The live instance of that **Class** is called **Object**. i.e., A car has an engine, four wheels, a metallic frame and seats etc, it's a **class**, and the actual cars like 'Toyota Fortuner' or 'Honda Civic' are the **objects** of this class. It means that they are built on this blueprint.
* This technique of grouping of related functions, attributes and other related data into a container is known as **Encapsulation**.
* The hiding of the messy details is called **Abstraction** (We'll discuss it later, in detail).
* Polymorphism is the ability of different objects to respond to the same command in their own unique way (for example, telling a Dog, Cat, and Duck to .speak(), and getting a bark, a meow, and a quack).
* Passing down attributes and methods from a parent class to a child class is called **Inheritance**.
* A function that belongs to a class is known as **method** of that class.
* A reference to the current object calling the method is called **self**. It means that **self** has the actual memory address of the object calling a method.

*There is no need to be worried if you don't get it now, just continue reading these notes and everything will be crystal-clear (Inshallah!)*


Examples:
E:1
```python
class Animal:
    def speak(self):    # This is a *method* and *self* is the reference to the object
        print ("Hi! I am a talking animal, isn't it WONDERFUL!!")    #Well, seriously, I don't know how an animal speaks, anyways..
    
    #If you already know python more than me and wondering why haven't I created a constructor, please be patient, the constructor would be discussed later

animal1 = Animal()  #Fun fact: If you don't put () here, then animal1 would not be an object, rather it would become the alias or nickname of the class Animal.
animal1.speak()
```
Output:
`Hi! I am a talking animal, isn't it WONDERFUL!!`

* The naming convention used for python classes is CapWords or PascalCase, e.g., StudentClass, LandAnimals etc.

E:2
Let's take that same `class`:
```python
class Animal:
    species = "Canis lycaon"

animal1 = Animal()
print (animal1.species)

```
Output: `Canis lycaon`

Now pay attention...`species` is a **Class Attribute**, where an **attribute** is rougly a variable or list or anything else that is declared (or initialized) in a class to be used by an object.
What is a **Class Attribute**? A Class Attribute is an attribute which belongs to the whole `class` and is shared by all objects.

Now, look at this example:
E:2.5
```python
class Animal:
    species = "Canis lycaon"

animal1 = Animal()
animal2 = Animal()
animal2.species = "Allium Cepa"

print (Animal.species)  # As species is a class attribute, we can print it directly using the class name
print (animal1.species)
print (animal2.species)
print (animal1.species)

```
Output:
```python
Canis lycaon
Canis lycaon
Allium Cepa
Canis Lycaon
```

In the statement `animal2.species = "Allium Cepa"`, the species of only one object is changed. But, if you want to change that name for all objects, type this `Animal.species = "Allium Cepa"`. Now if we do this:
```python
print (animal1.species)
```
Output: `Allium Cepa`


A useful trick: count how many objects were made:
E:2.6
```python
class Player:
    count = 0

    def __init__(self, name):
        self.name = name
        Player.count += 1

Player("Ali")
Player("Ahmed")

print(Player.count)
```
Output: `2`

### What is a Constructor
A constructor is a class method that runs automatically eachtime an object is created.

Examples:
E:3
```python
class Animal:
    def __init__(self): #   This wierd looking thing is our constructor and it never returns anything
        pass            #   pass means that "Our method is doing nothing, please move on"

animal1 = Animal
```
* __init__ : It has double underscores on each side (also called dunder method)
* We use it to initialize the attributes of an object when it's created.
* What does it mean? Let's have a look at another example:

E:4
```python
class Cars:
    def __init__ (self, modelName, brand): # The modelName, brand and self are parameters, something that is declared inside the parentheses of a function/method. Here we are asking to send arguments to fill these variables with some values. Argument is something that is passed to the method/function from the outside.

        self.modelName = modelName
        self.brand     = brand

car1 = Cars("Civic", "Honda")   # This "Civic" and "Honda" are the arguments.
print (car1.brand, car1.modelName)
```
Let's understand a few things from this example:
* `self` is written as parameter in every method of the class where object attributes have to be used.
* The attributes that are created inside this constructor are known as **Instance Attributes** and each object has its own Instance Attributes, so, they are not shared unlike Class Attributes.
* Whenever we want to initialize an Instance Attribute (i.e., `brand`), we write self behind it, like this `self.brand = brand`, otherwise the interpreter won't know which object's attribute is this or simply say that *It won't work otherwise.*

Bonus Fact: You can give new attributes to an object which are not yet declared in the class:
E:5
Take the same example and add this:

```python
car1.color = "Red"
print (car1.color)

```
Output: `Red`
Though making an object by hand-adding attributes works, it is easy to forget one.

#### Parameterized Constructor with Default Parameters
Suppose we are lazy and don't want to pass any value as argument, we just we our object to have any default, any basic value on its own. That's what this topic is about.
Let's understand it with an example:

E:6

```python

class Students:
    def __init__ (self, name="Null", section="Null"):
        self.name    = name
        self.section = section

s1 = Students()
print (s1.name, s1.section)
```
Output: `Null Null`
Here, we didn't pass any argument, so the constructor initialized the parameters with default values, GOT IT!!
**Fun Fact**: `s1.name` is same as `Students.name(s1)`

More Examples:

E:7

```python
class Person:
    def __init__(self, name, age):
        if age < 0:
            raise ValueError("Age cannot be negative")
        self.name = name
        self.age = age

try:
    Person("Ali", -5)
except ValueError as error:
    print("Oops:", error)
    ```
Output: `Oops: Age cannot be negative`
Here, we have raised a ValueError inside the constructor, so that no wrong value is mistakenly stored.

We can also create a list of objects:
E:8
```python

students_list = [Students("Ali", "Y2"), Students("Mesam", "Y5"), Students("Hamza", "Y3")]
print(students_list[0].name)

```
Output: `Ali`

To see an object's attributes and their values, type `print(var(object_name))`
E:9

```python
print (var(students_list[0]))

```
Output: `{'name': 'Ali', 'section': 'Y2'}`
The output is displayed in the form of dictionary.

#### List as a Class Attribute vs Instance Attribute
When we create list as a Class Attribute, it is shared among all the objects, so one object can access the list and see or modify the data of other objects.

E:10
```python
class Students:
    marks = []
    def __init__ (self, name):
        self.name = name

student1 = Students("Aariz")
student1.marks.append(31)

student2 = Students("Hamid")
print (student2.marks)  # Here we are calling the list from student2, it should be empty, but it isn't!!!

```
Output: `[31]`

So, what's the optimal way of creating a list?
*Create it inside the constructor (as an instance attribute)*

E:11
```python
class Students:
    def __init__ (self, name):
        self.name = name
        self.marks = []

student1 = Students("Aariz")
student1.marks.append(31)

student2 = Students("Hamid")
pirint (student2.marks) # What do you think the output would be?

```
Output: `[]` Perfect!

### Encapsulation
The grouping of related functions, attributes and other related data into a single container and managing who can access it.

* Public: Everyone can directly access it, i.e., `name`
* Protected: Everyone can still access it, but this time with an underscore, i.e., `_name`. WOW! WHAT A SAFETY MEASURE!!!
* Private: Lo and Behold! This time we are putting two underscores behind it, `__name`, and the Python changes its name, so it is harder to use by accident. Finally ... something.
Here is a quick Example:

E:12
```python
class Agents:
    def __init__ (self, name, pin, secret):
        self.name = name
        self._pin = pin
        self.__secret = secret

agent_1 = Agents ("Ali", 3982, "I am batman")
```
Now, let's print each attribute:
`print(agent_1.name)` gives `Ali`
`print(agent_1._pin)` gives `3982`
`print(agent_1.__secret)` would give this error `AttributeError: 'Agents' object has no attribute '__secret'` 

How to access it then? Use this ninja technique:
`print (object_name._ClassName__attribute_name)`, in our case, it would be:
`print (agent_1._Agents__secret)`
Output: `I am batman` 

#### Setters / Getters
Setters are used to initialize or update private attributes (others too, ofcourse) and getters are used to get their value.

**Examples**
E:13
```python
class Agents:
    def __init__ (self, name, pin, secret):
        self.name = name
        self._pin = pin
        self.set_secret (secret)    # Here we have called the setter method.
    
    def set_secret (self, secret):  # This method not only gives value to the attributes but can also
        self.__secret = secret      # be used to check the provided value for errors

    def get_secret (self):
        return self.__secret

agent_1 = Agents ("Ali", 3982, "I am batman")
print (agent_1.get_secret())
```
Output: `I am batman`



## Inheritance
In Inheritance, the child class inherits all the characteristics (attributes) of parent class and also has some of its own attributes.
(Just like US! By the way, we don't inherit all the characteristics from our parents, but, that's a debate of genetics...)

### Parent class (base class, superclass)
Parent class is literally the **Parent**.
Other classes inherit from it.

### Child class (derived class, subclass)
The new class that inherits from the Parent.

### Override
Write a method in the child with the same name as the parent's, to replace it.

Examples:
E:1
```python
class Animal:
    pass

class Wolf(Animal): #Wolf is the child, Animal is the parent class
    pass

W1 = Wolf()
print (isinstance (W1, Animal)) #It will print True, because Class Wolf inherits from Animal, so its object
                                #will also be an object of the class Animal

print (isinstance (W1, Wolf))   #It will print True
print (issubclass (Wolf, Animal))   #is_subclass tells whether Wolf is the child class of Animal or not

```
Output:
```python
True
True
True
```

E:2
```python
class Animal:
    def speak(self):
        print ("Ummm...Hello......I don't know what to say actually.....")  #Poor Animal :(

class Wolf (Animal):
    pass

Wolf1 = Wolf()
Wolf1.speak()   #We can easily access the methods of parent class in the child class
```

Output: `Ummm...Hello......I don't know what to say actually.....`

#### Overriding
E:3 Overriding or Method Overriding | When we create a method in a child class with same name as in the parent class, the object of the child class runs the method of child class itself when called
```python
class Animal:
    def speak(self):
        print ("Ummm...Hello......I don't know what to say actually.....")

class Wolf(Animal):
    def speak(self):
        print ("I am an Alpha Wolf! Awoooo")

Animal1 = Animal()
Animal1.speak()

Wolf1 = Wolf()
Wolf1.speak()
```

Output:
```python
Ummm...Hello......I don't know what to say actually.....
I am an Alpha Wolf! Awoooo
```

E:4 We can add new methods in the child class as well
```python
class Wolf (Animal):
    def speech(self):
        print ("Peace be upon the Commander of the Faithful, Mola Ali as")

Wolf2 = Wolf()
Wolf2.speech()
```

Output: `Peace be upon the Commander of the Faithful, Mola Ali as`

#### __mro__ AND __bases__
E:5 What is `__mro__` and `__bases__`
`MRO` stands for Method Resolution Order. It is actually the order in which the methods are searched and executed. It means that whenever we call a method, it searchesit in a particular parttern and when it encounters the first method, it executes it.
`Bases` tells who is the parent.

```python
print (Wolf.__mro__)
print (Wolf.__bases__)

```

Output:
```python
(<class '__main__.Wolf'>, <class '__main__.Animal'>, <class 'object'>)
(<class '__main__.Animal'>,)
```

Explanation:
This is how the overriding works. Because our interpreter looks for methods in this order. First it looks it the class whose object is calling the method, then it searches in the parent class and then grand parents (if they exist).

#### Grandchild
E:6
```python
class Animal:
    def speak(self):
        print ("Ummm...Hello......I don't know what to say actually.....")

    def color(self):
        print ("It depends on which animal are you talking about")

class Wolf(Animal):
    def speak(self):
        print ("I am an Alpha Wolf! Awoooo")

class Cub(Wolf):    #Here Cub is the grandchild of Class Animal and direct child of Class Wolf. It can
    pass            #use the methods of both classes


cub1 = Cub()
cub1.color()
cub1.speak()    #Interesting fact! It prioritizes the methods of its parent class over grand parent class whenever overriding happens
                #This is practical example of Method Resolution Order
```

Output:
```python
It depends on which animal are you talking about
I am an Alpha Wolf! Awoooo
```

#### super()
E:7 What if you want to access the parent's version of that method:
```python
class Animal:
    def __init__ (self, name):
        self.name = name
    def speak(self):
        print ("Ummm...Hello......I don't know what to say actually.....")

class Wolf(Animal):
    def __init__ (self, name, breed):
        self.breed = breed
        super().__init__(name)  #Using the super() method, we have called the constructor of the parent class.
                                #We can do the same with other methods as well

    def speak(self):
        super().speak()     #Here we have called the speak method of the parent class. Look at the output!
        print ("I am an Alpha Wolf! Awoooo")

    def introduction(self):
        print("I am ", self.name)

Wolf3 = Wolf("Alpha 01", "Eurasian Wolf")
Wolf3.speak()
Wolf3.introduction()
```

Output:
```python
Ummm...Hello......I don't know what to say actually.....
I am an Alpha Wolf! Awoooo
I am  Alpha 01
```

#### Multiple Inheritance
E:8
```python
class Wolf():
    def __init__ (self, name = "Aplha" , breed = None):
        self.breed = breed
        self.name = name

    def speak(self):
        print ("I am an Alpha Wolf! Awoooo")

    def introduction(self):
        print("I am ", self.name)


class Tiger():
    def __init__ (self, name = "Max", breed = None):
        self.breed = breed
        self.name = name

    def speak(self):
        print ("I am a Tiger, that's all")

    def introduction(self):
        print("I am ", self.name)

class Unknown(Wolf, Tiger):
    pass

animal1 = Unknown()
animal1.speak()
```

Output: `I am an Alpha Wolf! Awoooo`
The speak function of Class Wolf is executed because its name comes first during class creation `class Unknown(Wolf, Tiger)`. If we had placed the Tiger first, then the Tiger's method would have been executed.
Let's check the MRO of this class:

`(<class '__main__.Unknown'>, <class '__main__.Wolf'>, <class '__main__.Tiger'>, <class 'object'>)`
Wolf comes first because its name comes first during class creation. I hope you got it.


#### The Diamond Problem
          Animal
         /      \
       Wolf     Dog
         \      /
          WolfDog

Suppose a child class has two parents and those parent classes inherit from a single grandparent class.
Now imagine that both the parent classes and the grandparent class have a method `speak()` and we call the speak method from the object of class WolfDog, how would it solve this problem? Which class's method would it call?
Actually, we have already encountered and solved this problem. Remember the MRO. It solves the problem. It tells us which class gets priority and thus the methods are searched and executed in that order.
E:9
```python
class Animal:
    def __init__ (self, name):
        self.name = name
    def speak(self):
        print ("Ummm...Hello......I don't know what to say actually.....")

class Wolf(Animal):
    def __init__ (self, name, breed):
        self.breed = breed
        super().__init__(name)

    def speak(self):
        print ("I am an Alpha Wolf! Awoooo")

    def introduction(self):
        print("I am ", self.name)


class Dog(Animal):

    def speak(self):
        print (".......")

    def introduction(self):
        print("Name's ", self.name)

class WolfDog (Wolf, Dog):
    pass

wolfdog_1 = WolfDog ("Killer Wolf", "Asian Wolf")
wolfdog_1.speak()
```

Output: `I am an Alpha Wolf! Awoooo`


