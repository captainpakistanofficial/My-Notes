## Object Oriented Programming (OOP):
The grouping of related functions, attributes and other related data into a single container, then managing relationship between multiple containers, hiding messy details and handling different forms is known as OOP.
* The Container/blueprint is the **Class**
* The live instance of that **Class** is called **Object**. i.e., A car has an engine, four wheels, a metallic frame and seats etc, it's a **class**, and the actual cars that really exist, like 'Toyota Fortuner' or 'Honda Civic' are the **objects** of this class. It means that they are built on this blueprint.
* This technique of grouping of related functions, attributes and other related data into a container is known as **Encapsulation**.
* The hiding of the messy details is called **Abstraction** (We'll discuss it later, in detail).
* Polymorphism is the ability of different objects to respond to the same command in their own unique way (for example, telling a Dog, Cat, and Duck to .speak(), and getting a bark, a meow, and a quack).
*There is not need to be worried if you don't get it now, just continue reading these notes and everything will be crystal-clear (Inshallah!)*


Examples:
E:1
```python
class Animal:
    def speak(self):
        print ("Hi! I am a talking animal, isn't it WONDERFUL!!")    #Well, seriously, I don't know how an animal speaks, anyways..
    
    #If you already know python more than me and wondering why haven't I created a constructor, please be patient, the constructor would be discussed later

animal1 = Animal()  #Fun fact: If you don't put () here, then animal1 would not be an object, rather it would become the alias or nickname of the class Animal.
animal.speak()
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
