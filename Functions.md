

Clearsilver has some built-in functions for expressions. These
functions allow access and manipulation of expression arguments.
Currently, all functions return string or numeric values. Functions
can be used in expressions anywhere a variable could be used.
<p>
<table border=1>
<tr><th>Function</th><th>Arguments</th><th>Description</th></tr>
<tr><td>subcount(var)</td><td>An HDF variable</td>
  <td>Returns the number of child nodes for the HDF variable</td></tr>
<tr><td>name(local)</td><td>A local variable</td>
  <td>Returns the HDF variable name for a local variable alias</td></tr>
<tr><td>first(local)</td><td>A local variable</td>
  <td>Returns true iff the local variable is the first in a loop or
  each</td></tr>
<tr><td>last(local)</td><td>A local variable</td>
  <td>Returns true iff the local variable is the last in a loop or
  each</td></tr>
<tr><td>abs(expr)</td><td>A numeric expression</td>
  <td>Returns the absolute value of the numeric expressions</td></tr>
<tr><td>max(expr, expr)</td><td>Two numeric expressions</td>
  <td>Returns the larger of two numeric expressions</td></tr>
<tr><td>min(expr, expr)</td><td>Two numeric expressions</td>
  <td>Returns the smaller of two numeric expressions</td></tr>
<tr><td nowrap>string.slice(expr, start, end)</td><td>A string expression, and two numeric expressions</td>
  <td>Returns the string slice starting at start and ending at end,
  similar to the Python slice operator</td></tr>
<tr><td nowrap>string.find(string, substr)</td><td>Two string expressions</td>
  <td>Returns the numeric position of the substring in the string (if
  found), otherwise returns -1
  similar to the Python string.find method</td></tr>
<tr><td>string.length(expr)</td><td>A string expression</td>
  <td>Returns the length of the string expression</td></tr>
<tr><td>_(expr)</td><td>A string expression</td>
  <td>Only available if compiled with gettext support, returns the translated
  version of the string expression as returned by gettext()</td></tr>
</table>
<h2>Template Filters</h2>
The Clearsilver API allows the user to add string manipulation functions
to the built-in functions. These functions can take just one string
argument and return a string. The Clearsilver CGI Kit has several Web
specific filters that are added to Clearsilver. These filters can be
added in C via the <code>cgi_register_strfuncs()</code> function, and
are included by default in the CS layer of most of the language
wrappers.
<p>
<table border=1>
<tr><td>url_escape</td>
  <td>This URL encodes the string. This converts characters such as
  <tt>?</tt>, <tt>&</tt>, and <tt>=</tt> into their URL safe
  equivilants using the <tt>%hh</tt> syntax. </td></tr>
<tr><td>html_escape</td>
  <td>This HTML escapes the string. This converts characters such
  as <tt>&gt;</tt>, <tt>&lt;</tt>, and <tt>&amp;</tt> into their
  HTML safe equivilants such as <tt>&amp;gt;</tt>, <tt>&amp;lt;</tt>,
  and <tt>&amp;amp;</tt>.
  </tr>
<tr><td>js_escape</td>
  <td>This Javascript escapes the string so it will be valid data for
  placement into a Javascript string. This converts characters
  such as <tt>"</tt>, <tt>'</tt>, and <tt>\</tt> into their Javascript
  string safe equivilants <tt>\"</tt>, <tt>\'</tt>, and <tt>\\</tt>.</td>
  </tr>
<tr><td>text_html</td>
  <td>This pretty-formats normal text into an HTML fragment, attempting
  to detect paragraph boundaries and allowing it to wrap reasonably.
  </tr>
<tr><td>html_strip</td>
  <td>This removes all HTML tags and then converts any &amp; based HTML
  escaped data into normal text. Combine this with html_escape() if you
  would like to strip the HTML tags from text and display the result
  in an HTML safe way.</td>
  </tr>
<tr><td>url_validate</td>
  <td>Function to validate a URL for protecting against XSS. Ensures
  that the URL is a relative URL or an absolute url with a safe scheme
  (currently http, https, ftp or mailto). This is to avoid dangerous
  schemes like javascript. It then HTML escapes the URL. An unsafe
  URL is replaced by '#'.</td>
  </tr>
<tr><td>css_url_validate</td>
  <td>Similar to url_validate except it escapes the URL for use in
  CSS.</td>
  </tr>
<tr><td>null_escape</td>
  <td>This escape function just outputs the given string as is. The
  auto-escape system assumes that anything explicitly escaped is
  correctly escaped.</td>
  </tr>
</TABLE>

These filters can be used anywhere in an expression. This makes them
extremely useful for composing URLs or forcing data to be HTML
safe. Here are some examples:

```
<?cs var:html_escape(Page.Title) ?>
<?cs set:url = "http://www.google.com/q=" + url_escape(Query.q) ?>

<IMG onclick="handleClick('<?cs var:js_escape(url)')" SRC="foo.gif">

<A HREF="/newurl?_done=<?cs var:url_escape(url) ?>">click here</A>
```