As I was practicing and learning more about PlayWright to write API tests, the examples I found in the [PlayWright API documentation](https://playwright.dev/python/docs/api-testing) had an import for typing->generator. The function I was looking at had Generator in the function header. I was wondering what it was as I had never seen it before, and I was struggling to get this code into a helper to reuse across my tests. I thought maybe these hints were interfering with this. This isn't the case (I think)

I found [this video](https://www.youtube.com/watch?v=dgBCEB2jVU0). It explains what Hints are, and why you should or should not use them. This page contains my findings.

# What are Type Hints?
Most programming languages outside of Python, require you to specify the return type and the type of your arguments. In Python you are not required to do this.

The way he explains it in the video, when you have an argument in a function, you can specify the type, string, int, etc. 

So if I look at the function I mentioned above, it begins to make more sense to me. `playwright: Playwright` is hinting that the type passed in 

```python
def call_object_endpoint(playwright: Playwright,) -> Generator[APIRequestContext, None, None]:
                                     ^- playwright type ^- returns a generator, looks to use yield, I need to investigate
```

# Why Not Type Hints?
It's argued that hints go against the intent of Python, and the creator never intended for types to be enforced. That enforcing type can limit the use of code, especially where a function can use multiple types.

Not all Python libraries have type hints, which can lead to inconsistent code.

# Why Use Them?
1. They can make the intent of the code clearer, and lead to less documentation. Having the type in the function header makes it easier to understand what arguments you should pass in.
2. The IDE can use the type to help error check the code as it's being written, as well as provide auto complete. This helps catch mistakes and potential defects.
3. Helps you design and enforce your data structures. If you make a change you will catch issues sooner, and while designing your code it makes you think about what will be passed. Apparently there is a concept of Type Driven Development.