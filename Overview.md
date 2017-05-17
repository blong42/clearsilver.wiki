
"... _what the world needs now is another template system_ ..." -- Cracker, new verse to [Teen Angst](http://www.sing365.com/music/lyric.nsf/SongUnid/1CE65794C04BB78648256B04000B8C15)

ClearSilver is a fast, powerful, and language-neutral template system. It is designed to make it easy to create template driven static or dynamic websites.

ClearSilver is first and foremost designed to be extremely fast. It is coded completely in C and exported to your script language of choice (i.e. Python, Perl). As a result, it is notably faster than template systems written in a script language. However, its design has additional benefits. It is also one of the only template systems available which allows you to easily mix-and-match multiple programming languages with the same templates, even on the same page. This allows you to optimize your website by writing C-modules to handle speed-sensitive sections, while leaving the majority of your site in easy to write script code.

Features

* Fast, simple, language-neutral template system.
* Modules currently available for C, Python, Perl.
* Powerful template language supports variable substitution, template includes, conditionals, loops, macros, recursive macros, local variables.
* Full CGI-handling kit with support for CGI/1.1, RFC 2388, automatic gzip compression, and other CGI standards.
* "Pipelined" rendering model stores rendering data in an intermediate static dataset and makes debugging easier.
* Separate your web application from its appearance.
* Allow non-programmers access to edit parts of the site appearance.
* Open Source and non-restrictive license

## Template Basics

The rendering process for ClearSilver has two pieces: the dataset and the ClearSilver (CS) template files themselves. The dataset is a hierarchical namespace of strings which statements in the CS template reference. The CS template contains HTML and CS statements intermixed. Together they define the output of a given page.

![templating overview diagram](http://www.clearsilver.net/img/misc/Clearsilver-Architecture.gif)

### Separation between Application Logic and Template

When combined with a programming language such as C, Python, or Java, the HDF static dataset creates a layer of separation between the implementation of the application logic and the display of the output template. The application logic can be reordered and rewritten as necessary, as long as it produces the same static dataset. Likewise, the template can be rewritten and debugged separately because its only source data is the static HDF dataset.

## Related Information

* [[HDF Dataset]] Syntax
* [[Template Syntax]]
* [[vs XSLT]]
