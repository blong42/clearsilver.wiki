MODULE neo_util

```python
# neo_util module


def escape(STRING:src,CHAR:prefix,STRING:string_of_chars): STRING
def unescape(STRING:src,CHAR:prefix) : STRING

#  These functions are extremely fast "generic" character
#  escapers. For example, to do HTTP URL escaping you could do:

  fixed_url = escape(my_url,"%"," &=/?")
  if my_url != unescape(fixed_url,"%"):
    raise "this shouldn't happen"

#  This can be used in a variety of string escaping situations,
#  and we use it because C is fast and Python is slow. 

def HDF() : HDF_DATASET
```

  This function instantiates an HDF_DATASET object. 
