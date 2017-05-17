## MODULE neo_cs

`CS_OBJECT:CS()`<br>

Instantiates a CS_OBJECT directly. If you use the CGI Kit, it handles this detail for you.


### CLASS CS_OBJECT:

`parseFile(STRING:filename)`<br>
parses a CS template file and adds it to the parse syntax tree.

`STRING:parseStr(STRING:a_string)`<br>
Parses a string, and adds it to the parse syntax tree.
 
`STRING:render()`<br>
Renders the current syntax tree to a string.
