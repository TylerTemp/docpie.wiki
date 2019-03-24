*   [Summary](#summary)
*   [Element Rules](#element-rules)
    *   [\<argument\> ARGUMENT](#argument-argument)
    *   [-o --option](#-o---option)
    *   [command](#command)
    *   [\[Optional Element(s)\]](#optional-elements)
    *   [(Required Elements)](#required-elements)
    *   [this | or | that](#this--or--that)
    *   [element...](#element)
    *   [\[options\]](#options)
    *   [--](#--)
*   [Tips](#tips)



## Summary

`Usage` section starts with "**Usage:**"
(case-_insensitive_), ends with a _visibly_ empty line.
Each usage pattern should starts with your program's name.
You can write more than one usage pattern in "`Usage`" section.
The help message must has & only has one "`Usage`" section.

A one usage pattern example may look like:

    Usage: my_program

[online demo >>](http://docpie.comes.today/try/?doc=Usage%3A+my_program%5Cn%5Cn%5CnThis+program+accepts+no+argument.&help=on&stdopt=on&attachopt=on&attachvalue=on&auto2dashes=on&replace=on)

A multi usage patterns example may look like:

    Usage:
        my_program [options] command <argument> --option
        my_program [options] [optional-command] (REQUIRED-ARGUMENT)
        my_program [options] (--either-this | --or-that)
        my_program [options] <repeatable-arg>...

[online demo  >>](http://docpie.comes.today/try/?argvnofilestr=1%202&attachopt=on&attachvalue=on&auto2dashes=on&doc=%20%20%20%20Usage%3A%5Cn%20%20%20%20%20%20%20%20my_program%20%5Boptions%5D%20command%20%3Cargument%3E%20--option%5Cn%20%20%20%20%20%20%20%20my_program%20%5Boptions%5D%20%5Boptional-command%5D%20%28REQUIRED-ARGUMENT%29%5Cn%20%20%20%20%20%20%20%20my_program%20%5Boptions%5D%20%28--either-this%20%7C%20--or-that%29%5Cn%20%20%20%20%20%20%20%20my_program%20%5Boptions%5D%20%3Crepeatable-arg%3E...&help=on&replace=on&stdopt=on)

When one usage pattern goes too long you can separate into several lines, but the following lines need to indent more:

```
Usage:
    prog [--long-option-1] [--long-option-2]
         [--long-option-3] [--long-option-4]  # Good
    prog [--long-option-1] [--long-option-2]
      [--long-option-3] [--long-option-4]     # Works but not so good
    prog [--long-option-1] [--long-option-2]
    [--long-option-3] [--long-option-4]       # Not work. Need to indent more.
```


Each `Command`/`Option`/`Argument` is separated
by white space or `[`, `]`, `(`,
`)`, `|`, `...`. long `Option`
& its expecting argument can be separated by `=`. The
format rules are as follow.

## Element Rules

### \<argument\> ARGUMENT

`Argument` is the word which is surrounded by a pair of
`<>` or the letters are all in upper-case.

    Usage: my_program <input> <output>
           my_program INPUT OUTPUT

[online demo >>](http://docpie.comes.today/try/?doc=Usage%3A+pie.py+%3Cinput%3E+%3Coutput%3E%5Cn+++++++pie.py+INPUT+OUTPUT%5Cn%5CnExample%3A%0D%0A++++pie.py+%2Ftmp%2Fin.txt+%2Ftmp%2Fout.txt&help=on&stdopt=on&attachopt=on&attachvalue=on&auto2dashes=on&replace=on)

### -o --option

`Option` has two forms: word starts with one dash
("`-`") followed by one letter is short option,
two dashes ("`--`") followed by serveral letters is
long option. Note:

1.  You can write several short options together, e.g. `-abc`
will be interpreted as `-a -b -c`.
2.  `-a<arg>` means `Option(-a)` excepts one `Argument(<arg>)`,

    `-a <arg>` means a `Option(-a)` (with no argument) and a positional `Argument(<arg>)`.

3.  `--long=<arg>` means `Option(--long)` excepts one `Argument(<arg>)`.

    `--long <arg>` means a `Option(--long)` (with no argument) and a positional `Argument(<arg>)`.


4.  If you define “`options`”, then the meaning of `-a <arg>` and `--long <arg>` will keep the same
    as what “`options`” announces.

### command

Any other words that do not in the format of `Argument` &
`Option` are interpreted as `Command`.

    Usage: get help pull

[online demo >>](http://docpie.comes.today/try/?doc=Usage%3A+get+help+pull%5Cn%5Cn%0D%0AThis+program+only+accepts+%60help+pull%60&argv=help+pull&help=on&stdopt=on&attachopt=on&attachvalue=on&auto2dashes=on&replace=on)

### \[Optional Element(s)\]

Elements inside `[]` (square brackets) are optional elements.
It does not matter if the elements are in the same pair of brackets
or not.

    Usage: my_program [command --option ARGUMENT]

[online demo >>](http://docpie.comes.today/try/?doc=Usage%3A+pie.py+%5Bcommand+--option+ARGUMENT%5D%5Cn%5Cn%5CnThis+is+equal+to+%60%5Bcommand%5D+%5B--option%5D+%5BARGUMENT%5D%60&argv=command+--option+all&help=on&stdopt=on&attachopt=on&attachvalue=on&auto2dashes=on&replace=on)

is equal to

    Usage: my_program [command] [--option] [<argument>]

[online demo >>](http://docpie.comes.today/try/?doc=Usage%3A+pie.py+%5Bcommand%5D+%5B--option%5D+%5B%3Cargument%3E%5D&help=on&stdopt=on&attachopt=on&attachvalue=on&auto2dashes=on)

If you need all elements appear or be omitted, use `()` (see below).

Then writing options can be easy & human-readable

    Usage: my_program [-docpie]

[inline demo >>](http://docpie.comes.today/try/?doc=Usage%3A+my_program+%5B-docpie%5D&argv=-c+-d+-e&help=on&stdopt=on&attachopt=on&attachvalue=on&auto2dashes=on)

### (Required Elements)

Any element inside `()`(parentheses) is required except those
which are nested in `[]`

    Usage: my_program (--this [<arg>] | --that)

[online demo >>](http://docpie.comes.today/try/?doc=Usage%3A+pie.py+%28--this+%5B%3Carg%3E%5D+%7C+--that%29%5Cn%5Cn%5CnExample%3A%5Cn++++pie.py+--this%5Cn++++pie.py+--this+element%5Cn++++pie.py+--that&help=on&stdopt=on&attachopt=on&attachvalue=on&auto2dashes=on&replace=on)

You can nest `()` in a `[]` so when one element
appears, others must appear together.

    Usage: my_program [(command --option ARGUMENT)]

[online demo >>](http://docpie.comes.today/try/?doc=Usage%3A+my_program+%5B%28command+--option+ARGUMENT%29%5D%5Cn%5CnThese+3+elements+must+all+appear+or+be+omitted.&argv=command+--option+arg&help=on&stdopt=on&attachopt=on&attachvalue=on&auto2dashes=on&replace=on)

### this | or | that

`|` (pipe) separates elements into several exclusive
matching cases. To group them, use `()` if one case must match or `[]`
if any case is optional.

    Usage: rank (--first | --second | --third)

[online demo >>](http://docpie.comes.today/try/?doc=Usage%3A+pie.py+%28--first+%7C+--second+%7C+--third%29%0D%0A%5CnExample%3A%5Cn++++pie.py+--first%5Cn++++pie.py+--second%5Cn++++pie.py+--third%5Cn&help=on&stdopt=on&attachopt=on&attachvalue=on&auto2dashes=on&replace=on)

You can also group duplicated elements, they'll be counted when matching.

    Usage: my_program [-v | -vv | -vvv]

[online demo >>](http://docpie.comes.today/try/?doc=Usage%3A+pie.py+%5B-v+%7C+-vv+%7C+-vvv%5D&argv=-v+-v&help=on&stdopt=on&attachopt=on&attachvalue=on&auto2dashes=on)

### element...

`...` (ellipsis) means the **closest one** element/group at
left is repeatable.

    Usage: cp <source>... <target> <logfile>

[online demo >>](http://docpie.comes.today/try/?doc=Usage%3A+cp+%3Csource%3E...+%3Ctarget%3E+%3Clogfile%3E&argv=a.txt+b.txt+c.txt+~%2FDocuments%2F+-&help=on&stdopt=on&attachopt=on&attachvalue=on&auto2dashes=on)

Note `...` only effect the one left element/group. Which means

    Usage: my_program -a<arg>...
           my_program --all=<arg>...

[online demo >>](http://docpie.comes.today/try/?doc=Usage%3A+pie.py+-a%3Carg%3E...%5Cn+++++++pie.py+--all%3D%3Carg%3E...%5Cn%5CnExample%3A%5Cn++++pie.py+-a+1+2+3%5Cn++++pid.py+--all+1+2+3&argv=-a+1+2+3+4+5&help=on&stdopt=on&attachopt=on&attachvalue=on&auto2dashes=on&replace=on)

indicates that `Option(-a)` expects repeatable `Argument(<arg>)`.
So does `Option(--all)`. It can match `-a 1 2 3`. But

    Usage: my_program (-a<arg>)...
           my_program (--all=<arg>)...

[online demo >>](http://docpie.comes.today/try/?doc=Usage%3A+pie.py+%28-a%3Carg%3E%29...%5Cn+++++++pie.py+%28--all%3D%3Carg%3E%29...%5Cn%5CnExample%3A%5Cn++++pie.py+-a+1+-a+2++-a+3%5Cn++++pie.py+--all%3D1+--all%3D2+--all%3D3&argv=--all%3D1+--all+2+--all%3D3&help=on&stdopt=on&attachopt=on&attachvalue=on&auto2dashes=on&replace=on)

means that `Option(-a)` & `Option(--all)` themselve
are repeatable. It can match `--all=1 --all=2 --all=3`

### \[options\]

`[options]` is a shortcut for all options listed in
"`Options`" section. You can simply consider it as
all optional options. More details are in the next section.

    Usage:
      program [options] now

    Options:
      --terminate  terminate the daemon process
      --reload     reload the config file
      --restart    restart the service

[online demo >>](http://docpie.comes.today/try/?doc=Usage%3A%5Cn++program+%5Boptions%5D+now%5Cn%5CnOptions%3A%5Cn++--terminate++terminate+the+daemon+process%5Cn++--reload+++++reload+the+config+file%5Cn++--restart++++restart+the+service&argv=--reload+--restart+now&help=on&stdopt=on&attachopt=on&attachvalue=on&auto2dashes=on&replace=on)

is equal to

    Usage: program [--terminate] [--reload] [--restart] now

[online demo >>](http://docpie.comes.today/try/?doc=Usage%3A+program+%5B--terminate%5D+%5B--reload%5D+%5B--restart%5D+now&argv=--terminate+now&help=on&stdopt=on&attachopt=on&attachvalue=on&auto2dashes=on)

### --

`--` (double dashes) usually means the end of the options.
Anything after the first `--` will be considered as
positional argument no matter how it looks like. For more information
please check [here](http://unix.stackexchange.com/questions/11376/what-does-double-dash-mean-also-known-as-bare-double-dash).
You do not need to declare it in your "Usage", `docpie` will
handle it for you.

    Usage: cat [<file> ...]

[online demo >>](http://docpie.comes.today/try/?doc=Usage%3A+pie.py+%5B-b%5D+%5B-e%5D+%5B%3Cfile%3E...%5D&argv=--+-v+--help.txt&help=on&stdopt=on&attachopt=on&attachvalue=on&auto2dashes=on)

Then for ` -- -v --help`, `docpie` will give `-v` &
`--help` to `<file>` instead of handling
them as Option.

## Tips

1\. you can write several short options into one. `-abc` can mean `-a -b -c`.

```python
from docpie import docpie
print(docpie('''Usage: prog -abc''', ['prog', '-a', '-bc']))
# {'--': False, '-a': True, '-b': True, '-c': True}
```

[online demo \>\>](http://docpie.comes.today/try/?doc=Usage%3A+prog+-abc&argv=-a+-bc&help=on&stdopt=on&attachopt=on&attachvalue=on&auto2dashes=on)

2\. You can also write short option and its value together

```python
'''
Usage:
  prog [options]

Options:
  -a <value>  -a expects one value
'''
from docpie import docpie
print(docpie(__doc__, ['prog', '-abc']))
# {'--': False, '-a': 'bc'}
```

[online demo \>\>](http://docpie.comes.today/try/?doc=Usage%3A%5Cn++prog+%5Boptions%5D%5Cn%5CnOptions%3A%5Cn++-a+%3Cvalue%3E++-a+expects+one+value&argv=-abc&help=on&stdopt=on&attachopt=on&attachvalue=on&auto2dashes=on&replace=on)

3\. If your pattern allows to match argument-less option (a flag) several
times:

    Usage: my_program.py [-v | -vv | -vvv]


[online demo \>\>](http://docpie.comes.today/try/?doc=Usage%3A+pie.py+%28-vvv+%7C+-vv+%7C+-v%29%5Cn%5CnExample%3A%5Cn++++pie.py+-v+-vv%5Cn++++pie.py+-v+-v%5Cn++++pie.py+-v&help=on&stdopt=on&attachopt=on&attachvalue=on&auto2dashes=on&replace=on)

then number of occurrences of the option will be counted. I.e.
`args['-v']` will be `2` if program was invoked as
`my_program -vv`. Same works for commands.

If your usage patterns allows to match same-named option with argument
or positional argument several times, the matched arguments will be
collected into a list:

    Usage: program.py <file> <file> --path=<path>...


[online demo \>\>](http://docpie.comes.today/try/?doc=Usage%3A+program.py+%3Cfile%3E+%3Cfile%3E+--path%3D%3Cpath%3E...&argv=file1+file2+--path+.%2Fhere+.%2Fthere&help=on&stdopt=on&attachopt=on&attachvalue=on&auto2dashes=on)

(It's strongly suggested to specify it in "Options")

Then `program.py file1 file2 --path ./here ./there` will give you
`{'<file>': ['file1', 'file2'], '--path': ['./here', './there']}`

Also note that the `...` only has effect to `<path>`. You can also
write in this way:

    Usage: program.py <file> <file> (--path=<path>)...


[online demo \>\>](http://docpie.comes.today/try/?doc=Usage%3A+program.py+%3Cfile%3E+%3Cfile%3E+%28--path%3D%3Cpath%3E%29...&argv=file1+file2+--path%3D.%2Fhere+--path%3D.%2Fthere&help=on&stdopt=on&attachopt=on&attachvalue=on&auto2dashes=on)

Then it can match
`program.py file1 file2 --path=./here --path=./there` with the same
result.
