**D2TXT** implements [`collections.abc.MutableSequence`](https://docs.python.org/3/library/collections.abc.html#collections.abc.MutableSequence) and can be treated like a [`list`](https://docs.python.org/3/library/stdtypes.html#list) of rows. Each row (**D2TXTRow**) can be treated like a [`dict`](https://docs.python.org/3/library/stdtypes.html#dict) with column names as keys and cell contents as values. **D2TXT** supports uses cases like:

```python
skills_txt[3]['EType'] = 'cold'
```

This is similar to the [Mapping Protocol Access in `ConfigParser` objects](https://docs.python.org/3/library/configparser.html#mapping-protocol-access). So similar that I considered directly subclassing **D2TXT** from `ConfigParser`.

I decided against it, because:

1. `ConfigParser` contains code for reading, modifying, and writing INI files. Extra code that **D2TXT** does not need in most cases.
2. The underlying API may behave unexpectedly. No need to add complexity.