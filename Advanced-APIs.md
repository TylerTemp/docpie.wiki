```python
from docpie import docpie
docpie(doc, argv=None, help=True, version=None,
       ...,
       help_style='python',
       auto2dashes=True, name=None, case_sensitive=False,
       optionsfirst=False, appearedonly=False, namedoptions=False, extra={})
```

*   `helpstyle`: how `docpie` should print the `__doc__` when
*   `auto2dashes`: handling `--` command automatically
*   `name`: see "Basic APIs" section
*   `case_sensitive`: *depracated*
*   `optionsfirst`: use it when you need to wrap the command-line interface
    of another program
*   `appearedonly`: remove not-appeared options from result
*   `namedoptions`: allow to specify "options" sections in "Usage" pattern
*   `extra`: See "Auto Handler" section

**Note**: For these arguments, pass key-word value instead of positional value.

## helpstyle

type: `str`; default: `"python"`; avaliable: `"python"` (default), `"dedent"`, `"raw"`

how should `docpie` print help message when got `-h/--help` or hit an
error of an not-acceptable user input.

*   `"python"`: format to python [PEP-257](https://www.python.org/dev/peps/pep-0257/)
    docstring flavor. This is recommended because it can:

    1.  remove unesseary empty line

            docpie.docpie("""

               Usage: prog [options]

               Options:
                 -a --all
                 -h --help

            """, argv=['prog', '--help'])

            # Usage: prog [options]
            #
            # Options:
            #   -a --all
            #   -h --help
            #

    2.  pretty dedent(see example above)
    3.  add linebreaker when docstring is not ends with linebreaker

            >>> docpie.docpie('Usage: prog [-h]', argv=['prog', '-h'])
            Usage: prog [-h]
            $

*   `"dedent"`: remove indent
*   `"raw"`: print as-is

## auto2dashes

type: `bool`; default: `True`

When set to `True`, `docpie` will handle `--` (which means "end of command line
flag", see [here](http://www.cyberciti.biz/faq/what-does-double-dash-mean-in-ssh-command/))
automatically.

```python
from docpie import docpie
print(docpie('Usage: prog <file>'), ['prog', '--', '--test'])
# {'--': True, '<file>': '--test'}
```

[online demo \>\>](http://docpie.comes.today/try/?doc=Usage%3A+prog+%3Cfile%3E&argv=--+test&help=on&stdopt=on&attachopt=on&attachvalue=on&auto2dashes=on)

## case_sensitive

*Depracated*

`docpie` is case-insensitive.

## optionsfirst

type: `bool`; default: `False`

If it's set to `True`, any
elements after the first positional elements in `argv` will be
interpreted as positional argument.

```python
"""
Usage: sudo [-v] [<command>] [<options>...]
"""

from docpie import docpie
import sys

sys.argv = ['sudo', 'cp', '-v', 'a.txt', '/tmp']
print(docpie(__doc__, optionsfirst=True))
# {'--': False,
#  '-v': False,
#  '<command>': 'cp',
#  '<options>': ['-v', 'a.txt', '/tmp']}

sys.argv = ['sudo', '-v', 'cp', '-v', 'a.txt', '/tmp']
print(docpie(__doc__, optionsfirst=True))
# {'--': False,
#  '-v': True,
#  '<command>': 'cp',
#  '<options>': ['-v', 'a.txt', '/tmp']}
```

[online demo \>\>](http://docpie.comes.today/try/?doc=Usage%3A+sudo+%5B-v%5D+%5B%3Ccommand%3E%5D+%5B%3Coptions%3E...%5D%5Cn%5CnAny+element+in+argv+after+first+non-option+will+be+parsed+as+command%2Fargument.&argv=-v+cp+-v+a.txt+%2Ftmp&help=on&stdopt=on&attachopt=on&attachvalue=on&auto2dashes=on&optionsfirst=on&replace=on)

It's useful when you need to dispatch your program with others.
See [example-get](https://github.com/TylerTemp/docpie/tree/master/docpie/example/git)

## appearedonly

type: `bool`; default: `False`

**Note**:

1. You may not need this argument when you follow the POSIX standard
2. This argument only affects `option`

When it's set to `True`, `docpie` will not add options that never appeared in `argv`. Consider the following situation:

```
Usage: prog [options]

Options:
   -s, --sth=[<value>]    Just an example. Not POSIX standard
```

For `argv` as `['prog']` or `['prog', '--sth']`, the results will
both be `--sth=None`. But if you set `appearedonly=False`, then
for the first case, `--sth` will not appear in the result.

```python
from docpie import docpie
args = docpie(__doc__)
if '--sth' in args:
    if args['--sth'] is None:
        print('--sth is in argv without value')
    else:
        print('--sth is in argv with value %s' % args['--sth'])
else:
    print('--sth is not in argv')
```

## namedoptions

type: `bool`; default: `False`

When set to `True`, you can use named options placeholder.
`docpie` will replace it with correct options section.
For example:

```
Usage:
    prog [options] cmd1
    prog [dev-options] cmd2

Options:
    -h      print help message

Dev Options:
    -d, --debug           debug mode
    -o, --output=<file>   debug output file
```

will be parsed as

```
Usage:
    prog [-h] cmd1
    prog [-d | --debug] [-o<file> | --output=<file>] cmd2
```

For `[options]`, the prefix should *NOT* contain any spaces.
Use "-" and "\_" instead, which will be interpreted as one space.

`docpie` will looks for the correct "Options" section case-insensitively.
