Many small interfaces were made to ease the coding of this project.

#### defaultdict

(based on `Collections.defaultdict` from the Python standard library)

To help with caching data queried from smash.gg (since calling the API takes time), I subclassed a dict and implemented `get_or_default(key, fn)`.
This will either return the value with the given key in the dict, or set the value in the dict to the default value and return that.
But unlike `dict.setdefault(key, default)` where `default` is the default value that may get stored, `fn` is a function that returns a default value.

What's the difference? Consider this code:

```python
def heavy_function():  # an expensive function
    print('heavy function called')
    return 1

cache = {}

# will call heavy_function() three times
cache.setdefault(0, heavy_function())
cache.setdefault(0, heavy_function())
cache.setdefault(0, heavy_function())
```

`heavy_function()` will be called three times because Python evaluates the innermost called functions before the outer ones.
However, with `defaultdict` this problem is avoided using a function as a default value:

```python
from octogon.utils import defaultdict

def heavy_function():  # an expensive function
    print('heavy function called')
    return 1

cache = defaultdict()

# will call heavy_function() once
cache.get_or_default(0, lambda: heavy_function())
cache.get_or_default(0, lambda: heavy_function())
cache.get_or_default(0, lambda: heavy_function())
```
