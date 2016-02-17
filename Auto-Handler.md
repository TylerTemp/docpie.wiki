### Auto Handle

When `help=True` or `version="sth"`, `docpie` will automatically
handle these arguments.

Taking `version="0.0.1"` as an example, `docpie` will deal with
it following these steps:

1.  check if "--version" is defined in "Options"
2.  if so, map all the synonymous options to  function `Docpie.version_handler`
3.  otherwise, check if `-v` is defined in "Options", and do similar work as
    step `2`
4.  if neither `-v` nor `--version` is defined in "Options", then just
    map `--version` & `-v` to `Docpie.version_handler`
5.  Check whether these `option`-s in `argv`.
6.  If find the option, to say `--version`, then call
    `Docpie.version_handler(pie, "--version")`. the `pie` is the instance
    of `Docpie`
7.  By default, print the value of `version` and exit

You can use `extra` argument or `set_auto_handler` function to change the
default behavior.

### `extra` argument

`extra` is a `dict`, the key is the name of the auto-handled `option`,
the value is a callback object which accepts two arguments: the first
one is the `Docpie` instance, the second one is the name of this `option`.

When `argv` contain this option, `Docpie` will call the callback
object first.

```python
"""
Example for Docpie!

Usage: example.py [options]

Options:
  -v, --obvious    print more infomation  # note the `-v` is here
  --version        print version
  -h, -?, --help   print this infomation

Hidden Options:
  --moo            the Easter Eggs!

Have fun, my friend.
"""
from docpie import Docpie
import sys


def moo_handler(pie, flag):
    print("Alright you got me. I'm an Easter Egg.\n"
          "You may use this program like this:\n")
    print(pie.usage_text)
    print("")    # compatible python2 & python3
    print(pie.option_sections[''])
    sys.exit()    # Don't forget to exit

pie = Docpie(__doc__, version='0.0.1')
pie.set_config(
  extra={
    '--moo': moo_handler,  # set moo handler
  }
)

pie.docpie()
print(pie)
```

Now when pass `--moo`, it will run `moo_handler` (note: see next part for
`pie.option_sections`).

Now try:

```bash
example.py -v
example.py --version
example.py --moo
```

### set\_auto\_handler function

```python
Docpie.set_auto_handler(flag, handler)
```

When set `extra`, the synonymous options you defined will not be
checked by `Docpie`. But `set_auto_handler` can do the check and
make all synonymous options have the same behavior.

`flag` is the name of auto-handled `option`, `handler` is a callable
object wich accept `Docpie` instance and the name of the `option`
as it's arguments.

```python
"""
Usage: [options]

Options: --moo, -m     the Easter Eggs!
"""

from docpie import Docpie
import sys

def moo_handler(pie, flag):
    print("I'm an Easter Egg!")
    sys.exit()

pie = Docpie(__doc__)
pie.set_auto_handler('-m', moo_handler)
pie.docpie()
print(pie)
```

Now `Docpie` will handle both `-m` and `--moo`.
