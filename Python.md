This page will contain the general Python details I've learned.

# Terminology
To help me better understand the differences between concepts, below are definitions of words I've heard across my career.

## Classes
Classes are used to describe objects within Python. A class is a tool used to create data structures that contain information about something. I can use functions to perform operations on the data.

A class should have a constructor.

### Constructors
A constructor is a method that is called when the object is created. There is a type of constructor called the initializer, and looks like this `def __init__(self):`.

Within the above construtor, you can define variables to be used, For example, I can create a LoginPage class, and have the PlqyWright locators added as variables to be used. 

Example: 
```python
self._username = page.locator("[data-test=\"username\"]")
```
In the above the example, the underscore is used to make the variable private to the class. It cannot be referenced by code oustide the class.py file. This is called encapsulation, and is a concept in Object-Oriented Programming. The variable should only be used by getters and setters within the class. The `_username` value will never be updated by the code, it's always constant.

## Functions
Functions are independent pieces of code that can be called from anywhere. Functions are called by name `my_function()`

## Methods
Methods are functions that are defined as part of a class. Unlike functions, methods are tied to the class they are a part of, and need an object o class instance to be invoked. Methods require _self_ as the first argument. They are called by dot notation `iri.data`

# Naming Conventions
Typically Python uses snake case when naming, for example `test_user_login.py`, `def test_user_login():`, etc. 

The one exception I've come across is naming classes. Classes follow the Pascal naming convention of `LoginPage`. 

# Functions

Functions are reusable code that can be referenced within or across files. When they are referenced across files, you first need to import from the file. If the file is within an external folder, you need to append the file name with the folder name.

One disadvantage I can see against using this is, if I only want to use one function from the package, there could be wasted resources by loading the ones I don't want to use. I have no idea of the impact though.

```python
from utils.yaml_parser import load_test_data
from config_parser import get_baseurl
```
## Function Header

```python
def test_put_object(api_request_context: APIRequestContext) -> None:
^- 1 ^- 2           ^- 3                 ^- 4               ^- 5
```

1. Def is used to define your function. I've seen examples where await follows, and it's used for asynchronous code. I don't know much about this.
2. The name of the function; the python naming convention uses lowercase and underscores.
3. Arguments can be passed into the function, these are used within the function's code. For example, I could pass in a value to be used.
4. This passing in the APIRequestContext class for use in the function.
5. The function "Return Type", similar to the type hint, helps with readability, and the IDE can use it for auto complete and error checking. If you set the return type to boolean, and the function returns a string, the IDE will flag the error.

## Arguments
Look into default values.
You can pass a class into a function as an argument, which will inherit all the details and functions from the class. You can access the function or information from the class by typing the name, and then the function to access `class_name.function_name`

## Parameters
Parameters and arguments are not the same thing.

## Tips I Found to Write Better Functions
They mainly came from this [YouTube video](https://www.youtube.com/watch?v=yatgY4NpZXE)
1. Keep the function focused on doing one task; this depends on the level of abstraction; I need to learn more about this
2. Separate the command from the query. I'm not 100% on this, I need to explore this more
3. Only fetch or use the information needed by the function. If you have a file with a lot of details, only pull the data you need for the function.
4. Adding `*,` before the function parameters forces the use of [keyword arguments](https://www.w3schools.com/python/gloss_python_function_keyword_arguments.asp)
5. Keep the number of parameters low. Having too many makes it harder to read or understand, and likely will lead to overly complex functions. You can pass a class in as well which will reduce the number of arguments.



## Type Hints
As I was practicing and learning more about PlayWright to write API tests, the examples I found in the [PlayWright API documentation](https://playwright.dev/python/docs/api-testing) had `from typing import Generator`. The function I was looking at had Generator in the function header. I was wondering what it was as I had never seen it before, and I was struggling to get this code into a helper to reuse across my tests. I thought maybe these hints were interfering with this. This isn't the case.

I found [this video](https://www.youtube.com/watch?v=dgBCEB2jVU0). It explains what Hints are, and why you should or should not use them. This section has my findings.

### What are Type Hints?
Most programming languages, outside of Python, require you to specify the return type and the data type of your arguments. In Python, you are not required to do this.

The way he explains it in the video, when you have an argument in a function, you can specify the type, string, int, etc. As well as the data type that the function will return.

So if I look at the function I mentioned above, it begins to make more sense to me. endpoint: str is hinting that the type passed in must be a string, and the function will return a Generator. I need to look into what Generator does.

```python
def call_object_endpoint(endpoint: str) -> Generator[APIRequestContext, None, None]:
                         ^- endpoint is a string ^- returns generator and some details
```

### Why Not Type Hints?
It's argued that hints go against the intent of Python, and the creator never intended for types to be enforced. That enforcing type can limit the use of code, especially where a function can use multiple data types.

Not all Python libraries have type hints, which can lead to inconsistent code.

### Why Use Them?
1. They can make the intent of the code clearer, and lead to less documentation. Having the type in the function header makes it easier to understand what arguments you should pass in. The return type makes it clear what to expect, and there is error checking if the return type is different.
2. The IDE can use the type to help error check the code as it's being written, as well as provide auto complete. This helps catch mistakes and potential defects.
3. Helps you design and enforce your data structures. If you make a change you will catch issues sooner, and while designing your code it makes you think about what will be passed. Apparently there is a concept of Type Driven Development.
4. They can replace unit tests where the tests validate the code handles data correctly.

# Classes
You can access the details within the classes by typing the class name, then the function name, `class_name.function_name`, this looks like a protocal?

Classes can be used to create sub objects. Which can be used to create data structures for use in a function. The class can also reference another class to load it as an object. You can then pass parameters to the class and the items with:

```python
@dataclass
class Card:
    number: str
    exp_month: int
    exp_year: int

@dataclass
class Customer:
    name: str
    phone: str
    card: Card
    ...

card = Card(number="123...", exp_month=1, exp_year=2026)
user = Customer(name="John", phone="1112223333", card=card)
```

# f Strings
A cool thing I found was f strings. I can pass an ID or other bit of data in a string. In the past I've used `.replace(id, 123)`, but this is much easier to read!

There are tons of other uses for this, but for now I'm just going to learn and remember this use.

# Python Packages
Python supports "converting" a directory into a Python package. Some IDE's such as PyCharm, will allow you to create a package from the right click menu, and other IDE's such as VSCode do not.

In either case, what defines the folder as a package is the __init__.py file that is within the folder. This file can be left empty, or it can have code or variables that are initiated when the package is called.

The main benefit to this, it simplifies the import code and allows me to import the folder name only. However, the init file needs to reference the import of the functions or classes I want to allow access to.

It's cool, but I'm not sure if there is much benefit right now for me. Most of my use cases have a few imports. If I was working on a more complex project, with many utils, helpers, and classes, I could see the need for this.

Example `__init__.py`

```python
from utils.yaml_parser import load_test_data
from utils.config_parser import get_endpoint
```

Example in a `test.py` file
```python
import utils
```