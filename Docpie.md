## Summary

Normally the `docpie` and the basic arguments are all your need,
But you can do more tricks with `Docpie` class.

When calling

```python
from docpie import docpie
print(docpie(__doc__))
```

It's equal to:

```python
from docpie import Docpie
pie = Docpie(__doc__)
pie.docpie()
print(pie)
```

`Docpie` accepts any arguments of `docpie` except `argv`

```python
Docpie(doc, help=True, version=None,
       stdopt=True, attachopt=True, attachvalue=True,
       auto2dashes=True, name=None, case_sensitive=False,
       optionsfirst=False, appearedonly=False, namedoptions=False, extra={})
```

`Docpie.docpie` accepts `argv` argument. As it's said before,
use `sys.argv` when it's set to `None`

```python
Docpie.docpie(argv=None)
```

## Docpie Attributes

argument `extra` and function `set_auto_handler` (see auto handler section)
will get a `Docpie` instance.
The following attribute may help you customize the behavior.

```python
pie = Docpie(__doc__)
```

*   `pie.doc` is the `doc` argument you passed
*   `pie.version` is the `version` you set (default: `None`)
*   `pie.usage_text` is the "`Usage`" section you write
*   `pie.option_sections` is a `dict`, which contains all the
    "`Options`" sections you write. The key is the characters
    before "`Options:`" (white spaces striped):

        usage: example.py <command> [options]

        # the key will be an empty string
        options:
           -h, --help        print this message

        # the key will be 'help'
        help options:
           -o, --out=<file>  output file

        # the key will be 'advanced control'
        advanced control options:
           -u, --up          move upward
           -d, --down        move downward


## set_config

```python
set_config(help=True, version=None,
           stdopt=True, attachopt=True, attachvalue=True,
           auto2dashes=True, name=None, case_sensitive=False,
           optionsfirst=False, appearedonly=False, extra={})
```

`set_config` can shadow any argument you passed to `Docpie` except
`doc`.

**note**:
change `stdopt`, `attachopt`, `attachvalue`, `case_sensitive`(*deprecated*), `name`
will cause the `Docpie` re-initialize. Create a new `Docpie` instead.


## section title

You can change the section title by overriding `usage_name`
and `option_name` when inheriting `Docpie`

```python
"""
NAME
    example - an example of changing title in docpie

SYNOPSIS
    example [options]

OPTIONS
    -h, -?, --help    print this message
    -v, --version     print version
"""

from docpie import Docpie


class MyPie(Docpie):
    usage_name = 'SYNOPSIS'
    option_name = 'OPTIONS'


pie = MyPie(__doc__)
pie.docpie()
print(pie)
```

## Serialization and JSONlization ##

You can also serialize the `Docpie` object and load it whenever you want.

Use `Docpie.convert_to_docpie(dic)` to convert it back.

**note**:
If you passed `extra` argument or called `set_auto_handler` function,
this part of information will lost, because JSON can not store a
callable object. You need to call `set_config(extra={...})` or
`set_auto_handler(...)` after you load the instance.

Here is the full example with  [pickle](https://docs.python.org/3/library/pickle.html).

In developing:

```python
"""
This is my cool script!

Usage: script.py [options] (--here|--there)

Options:
  --here
  --there
  -h, --help
  -v, --version

Have fun then.
"""

import json
try:
    import cPickle as pickle
except ImportError:    # py3 maybe
    import pickle
from docpie import Docpie


pie = Docpie(__doc__)

with open('myscript.docpie.pickle', 'wb') as pkf:
    pickle.dump(pie, pkf)

# omit `encoding` if you're using python2
with open('myscript.docpie.json', 'w', encoding='utf-8') as jsf:
    json.dump(pie.convert_2_dict(), jsf)
```

In release:

```python
"""
This is my cool script!

Usage: script.py [options] (--here|--there)

Options:
  --here
  --there
  -h, --help
  -v, --version

Have fun then.
"""

import os
import json
try:
    import cPickle as pickle
except ImportError:    # py3 maybe
    import pickle
from docpie import Docpie

pie = None

if os.path.exists('myscript.docpie.pickle'):
    with open('myscript.docpie.pickle', 'rb') as pkf:
        try:
            pie = pickle.load(pkf)
        except BaseException:
            pass

if pie is None and os.path.exists('myscript.docpie.json'):
    # omit `encoding` if you're using python2
    with open('myscript.docpie.json', 'r', encoding='utf-8') as jsf:
        try:
            pie = Docpie.convert_2_docpie(json.load(jsf))
        except BaseException:
            pie = Docpie(__doc__)
        else:
            # set extra if you have changed `extra` before
            pie.set_config(extra={})

print(pie.docpie())
```

## preview

`preview` function gives you a quick view of how `docpie` understand your
help message

```python
"""
Usage:
    prog [options]

Options:
    -h, --help
"""

from docpie import Docpie
pie = Docpie(__doc__)
pie.preview()
# ========================[Quick preview of Docpie 0.3.1]=========================
# ----------------------------------- sections -----------------------------------
# Usage:
#     prog [options]
#
# Options:
#     -h, --help
# ------------------------------------- str --------------------------------------
# [Usage:]
#     [`--help/-h`]
#
# [Options:]
#
# Options:
#     [`--help/-h`]
#
# ------------------------------------- repr -------------------------------------
# [Usage:]
#     Optional(Option(--help, -h, ref=None))
#
# [Options:]
#
# Options:
#     Optional(Option(--help, -h, ref=None))
#
# -------------------------------- auto handlers ---------------------------------
# --help <function Docpie.help_handler at 0x111ac3510>
# -h <function Docpie.help_handler at 0x111ac3510>
```
