```python
# neo_util module

#  These functions are extremely fast "generic" character
#  escapers. We use them because C is fast and Python is slow. 

def escape(STRING:src,CHAR:prefix,STRING:string_of_chars): STRING
def unescape(STRING:src,CHAR:prefix) : STRING

#  This function instantiates an HDF_DATASET object. 

def HDF() : HDF_DATASET
```

For example, to do HTTP URL escaping you could do:

```python
  fixed_url = escape(my_url,"%"," &=/?")
  if my_url != unescape(fixed_url,"%"):
    raise "this shouldn't happen"
```
