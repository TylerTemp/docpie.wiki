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

### Docpie Attribute

argument `extra` and function `set_auto_handler` (see auto handler section)
will get a `Docpie` instance.
The following attribute may help you customize the behavior.

```python
pie = Docpie(__doc__)
```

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


### set_config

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
