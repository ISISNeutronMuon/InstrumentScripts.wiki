> [Wiki](Home) > [Code Style](Code-Style)

Good code style although not essential will make it easier to share the code. 

### IDE

We recommend coding in [PyCharm community edition](https://www.jetbrains.com/pycharm/) and turning on PEP8 warning and missing doc string warnings. This will make it easier to keep the code clean (look for a tick on the file in the top right hand corner to know it is clean).

### Documentation

We recommend using docstrings for all code and including example code for external interfaces. For example

```python
def my_function(use_greatnes=True):
    """
    Does something great.

    Args:
        use_greatness (bool, optional): switch to switch on greatness.

    Examples:
        Switch greatness off:

        >>> my_function(False)
    """
    ...
```
