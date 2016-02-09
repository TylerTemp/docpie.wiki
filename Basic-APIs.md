```python
from docpie import docpie
docpie(doc, argv=None, help=True, version=None, ...)
```

For basic usage, `docpie` accepts one required argument and three optional arguments.

## doc

type: `str`; required

`doc` is the description of your program which `docpie` can
parse. It's usually the `__doc__` string of your python script, but
it can also be any string in correct format. Here is an example:

```python
"""
Usage: my_program.py [-hso FILE] [--quiet | --verbose] [INPUT ...]

Options:
 -h --help    show this
 -s --sorted  sorted output
 -o FILE      specify output file [default: ./test.txt]
 --quiet      print less text
 --verbose    print more text
"""

from docpie import docpie
print(docpie(__doc__))
```

[online demo \>\>](http://docpie.comes.today/try/?doc=Usage%3A+my_program.py+%5B-hso+FILE%5D+%5B--quiet+%7C+--verbose%5D+%5BINPUT+...%5D%0D%0A%0D%0AOptions%3A%0D%0A+-h+--help++++show+this%0D%0A+-s+--sorted++sorted+output%0D%0A+-o+FILE++++++specify+output+file+%5Bdefault%3A+.%2Ftest.txt%5D%0D%0A+--quiet++++++print+less+text%0D%0A+--verbose++++print+more+text&help=on&stdopt=on&attachopt=on&attachvalue=on&auto2dashes=on)

## argv

type: sequence; default: `None`

`argv` is the command line your program accepted and it
should be a list or tuple. When set to `None`, `docpie`
will use `sys.argv`.

**note:**

Don't pass `str` directly to `argv`, otherwise `docpie`
will split the `str` into a list by the white spaces,
which can be wrong. You may use `shlex` instead:

```python-interpreter
>>> import shlex
>>> cmd = input()
prog --config="/path/to/my config.json"
>>> shlex.split(cmd)
['prog', '--config=/path/to/my config.json']
```

## help

type: `bool`; default: `True`

`help` tells `docpie` to handle `-h` & `--help` automatically.

When it's set to `True`, `-h` will print "Usage" and "Option"
sections you defined, then exit; `--help` will print the whole
`doc`'s value and exit. set `help=False` if you want to
handle it by yourself.

See "Advanced Usage" if you want to customize the
behavior.

## version

type: any non-`None` printable object; default: `None`

`version` specifies the version of your program. When
it's not `None`, `docpie` will handle `-v` /
`--version`, print this value, and exit.

See "Advanced Usage" if you want to customize the
behavior.

-----------------------------------------------------

That's all you need to know to use `docpie`. Now you're good to go!

Don't read the following content before you start using it. It will only make things complex!

Come back to read the following section when you feel you need more customize :D