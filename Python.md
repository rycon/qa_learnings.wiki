This page will contain the general python details I've learned.

# Functions

Functions are reusable code that can be referenced within or across files. When they are referenced across files, you first need to import from the file. If the file is within anothre folder, you need to append the file name with the folder name.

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
2. The name of the function, the python naming convention uses lowercase and underscores.
3. Arguments can be passed into the function, these are used within the functions code. For example, I could pass in a value to be used.
4. The "Type Hint" of the argument. Helps the reader understand the data type, and the IDE can use for auto complete, and error checking.
5. The function "Return Type", similar to the type hint, they help with readability, and the IDE can use it for auto complete and error checking. If you set the return type to boolean, and the function returns a string, the IDE will flag the error.

## Tips I Found to Write Better Functions
They mainly came from this [YouTube video](https://www.youtube.com/watch?v=yatgY4NpZXE)
1. Keep the function focused on doing one task; this depends on the level of abstraction; I need to learn more about this
2. Separate the command from the query. I'm not 100% on this, I need to explore this more
3. Only fetch or use the information needed. If you have a file with a lot of details, only pull the data you need for the function.


# Type Hints
As I was practicing and learning more about PlayWright to write API tests, the examples I found in the [PlayWright API documentation](https://playwright.dev/python/docs/api-testing) had `from typing import Generator`. The function I was looking at had Generator in the function header. I was wondering what it was as I had never seen it before, and I was struggling to get this code into a helper to reuse across my tests. I thought maybe these hints were interfering with this. This isn't the case.

I found [this video](https://www.youtube.com/watch?v=dgBCEB2jVU0). It explains what Hints are, and why you should or should not use them. This section has my findings.

## What are Type Hints?
Most programming languages, outside of Python, require you to specify the return type and the data type of your arguments. In Python, you are not required to do this.

The way he explains it in the video, when you have an argument in a function, you can specify the type, string, int, etc. As well as the data type that the function will return.

So if I look at the function I mentioned above, it begins to make more sense to me. `playwright: Playwright` is hinting that the type passed in must be Playwright, and the function will return a Generator. I need to look into what Generator does.

```python
def call_object_endpoint(playwright: Playwright,) -> Generator[APIRequestContext, None, None]:
                                     ^- playwright type ^- returns generator and some details
```

## Why Not Type Hints?
It's argued that hints go against the intent of Python, and the creator never intended for types to be enforced. That enforcing type can limit the use of code, especially where a function can use multiple data types.

Not all Python libraries have type hints, which can lead to inconsistent code.

## Why Use Them?
1. They can make the intent of the code clearer, and lead to less documentation. Having the type in the function header makes it easier to understand what arguments you should pass in. The return type makes it clear what to expect, and there is error checking if the return type is different.
2. The IDE can use the type to help error check the code as it's being written, as well as provide auto complete. This helps catch mistakes and potential defects.
3. Helps you design and enforce your data structures. If you make a change you will catch issues sooner, and while designing your code it makes you think about what will be passed. Apparently there is a concept of Type Driven Development.
4. They can replace unit tests where the tests validate the code handles data correctly.
