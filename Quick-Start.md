`docpie` can:

* read & analyze the help message you defined, and
* convert the command-line your app received to an `dict`.

The help message you give to `docpie` is quite similar to
`man` page with some formalization. Here is a quick
example:

```python
"""
Naval Fate.

Usage:
  naval_fate ship new <name>...
  naval_fate ship <name> move <x> <y> [--speed=<km/h>]
  naval_fate ship shoot <x> <y>
  naval_fate mine (set|remove) <x> <y> [--moored|--drifting]
  naval_fate -h | --help
  naval_fate --version

Options:
  -h -? --help    Show this screen.
  --version       Show version.
  --speed=<km/h>  Speed in knots.[default: 10]
  --moored        Moored (anchored) mine.
  --drifting      Drifting mine.
"""

from docpie import docpie
print(docpie(__doc__))
```


[online demo >>](http://docpie.comes.today/try/?doc=Naval+Fate.%0D%0A%0D%0AUsage%3A%0D%0A++naval_fate+ship+new+%3Cname%3E...%0D%0A++naval_fate+ship+%3Cname%3E+move+%3Cx%3E+%3Cy%3E+[--speed%3D%3Ckn%3E]%0D%0A++naval_fate+ship+shoot+%3Cx%3E+%3Cy%3E%0D%0A++naval_fate+mine+%28set|remove%29+%3Cx%3E+%3Cy%3E+[--moored|--drifting]%0D%0A++naval_fate+-h+|+--help%0D%0A++naval_fate+-v+|+--version%0D%0A%0D%0AOptions%3A%0D%0A++-h+-%3F+--help+++++Show+this+screen.%0D%0A++-v+--version+++++Show+version.%0D%0A++--speed%3D%3Ckn%3E+++++Speed+in+knots.+[default%3A+10]%0D%0A++--moored+++++++++Moored+%28anchored%29+mine.%0D%0A++--drifting+++++++Drifting+mine.&argv=ship+Guardian+move+10+50+--speed%3D20&help=on&version=Naval+Fate+2.0&stdopt=on&attachopt=on&attachvalue=on&auto2dashes=on)

This example defines several usage patterns in "`Usage:`"
section. Each pattern starts with the executable program name `
naval_fate`, followed by some combinations of _`Command`_
(`ship`, `new`, `move`, etc.), _`Argument`_
(`<name>`, `<x>`, `<y>`)
and _`Option`_(`--speed=<km/h>`, `--version`, etc.).

Here are also some symbols in "`Usage`" to indicate the requirement of each element:
`( )`(parentheses) & `[ ]`(brackets) for _required element(s)_ & _optional element(s)_; `|`
(pipe) for _exclusive cases_; `...`(ellipsis)
for _repeatable element(s)_.

Below "`Usage`" is the "`Options`" section. The
options and descriptions are listed here. "`Options`" section defines the _synonymous_(e.g.
short options `-?` & `-h` are the same as long
option `--help`), the _expecting argument_(e.g. `--speed`
requires one value) and the _default value_(e.g. by default `--speed`
values `"10"`) of each option.

`docpie` will generate a parser according to the message
above. When the app receives the command-line, `docpie` will
parse it into an appropriate key-value pair dictionary. `docpie`
will also automaticly print this message when `-h`/`-?`/
`--help` appears in the command-line.

------------------------------------

docpie has been tested with Python:

*   2.6, 2.7
*   3.2, 3.3, 3.4, 3.5
*   pypy-2.0, pypy-2.6, pypy3-2.4
