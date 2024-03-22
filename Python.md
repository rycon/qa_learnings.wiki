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