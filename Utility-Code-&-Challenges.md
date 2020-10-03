# Utility Code

Many small utility classes and functions were made to ease the coding of this project.

## `data.JsonData`

Most of the time the data retrieved from smash.gg have values that are very nested in the JSON. Sometimes values must be retrieved in a form like:

```python
value = json["aaaa"]["bbbb"]["cccc"]["dddd"]["eeee"]
```

Is there a better way? I had an idea where instead of using multiple bracket notations, you could give it a single string, where the subsequent keys are separated by periods. This way, the above code could be shortened to:

```python
value = json["aaaa.bbbb.cccc.dddd.eeee"]
```

Not much shorter but way faster to type and easier to look at. This behavior has been implemented in `octogon.data.JsonData`. This class is also used to read and write information to the scoreboard. 

## `web.tag`

(based on the `pyhtml` module)

This class was made to make it easier for me to build HTML tags. I used `pyhtml` at first, but the lack of the ability to append children to an element resulted in some awkward coding. This implementation is close to `pyhtml`, but adds the ability to add child elements to an existing one.
In addition, you can assign the element IDs and classes in CSS selector notation, for example:

```python
from octogon.web.tag import div

elm = div("#id1.class1.class2")("content")
print(elm)
```
```html
<div id="id1" class="class1 class2">
    content
</div>
```

```python
from octogon.web.tag import div, span

elm = div()
elm.add_child(div(".class1")("content"))
elm.add_child(span(".class2")("content"))
print(elm)
```
```html
<div>
    <div class="class1">
        content
    </div>
    <span class="class2">
        content
    </span>
</div>
```

This class is used frequently when rendering HTML for serving overlays.

## `utils.defaultdict`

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

# Challenges

## smash.gg API limitations

Some information is simply not exposed on smash.gg's API, such as [the name of the character a player selected](https://github.com/smashgg/developer-portal/issues/102). Things like character selections are returned only as IDs. Stage choice and bans aren't present either.
I actually had to end up scraping data from the smash.gg character select screen in order to deduce which ID was which character. The resulting lookup table can be found in [`lookup.py`](https://github.com/branden-akana/octogon-panel/blob/master/src/octogon/lookup.py).
