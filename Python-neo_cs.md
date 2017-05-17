## MODULE neo_cs

`neo_cs:CS()`<br>

Instantiates a CS_OBJECT directly. If you use the CGI Kit, it handles this detail for you.

```python
class CS_OBJECT:
    def parseFile(STRING:filename):
        "parses a CS template file and adds it to the parse syntax tree."

class String: 
    def parseStr(STRING:a_string):
        "Parses a string, and adds it to the parse syntax tree."
    def render():
        "Renders the current syntax tree to a string."
```