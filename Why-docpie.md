In contrast with `argparse`, `docpie` can

1.  reduce the code, in all the following updating you only need to
    modify your help message
2.  greatly reduce the learning curve, what you see is what you get

In contrast with `docopt`, `docpie` can

1.  some BUGs in `docopt` do not exist in `docpie`:
    [#71 \>\>][#71],
    [#282 \>\>][#282],
    [#130 \>\>][#130],
    [#275 \>\>][#275],
    [#209 \>\>][#209]
2.  support `cp` style command line

    ```python
    '''
    Usage: mycopy.py <source_file>... <target_directory>;
    '''

    from docpie import docpie
    from docopt import docopt

    print('---- docopt ----')
    try:
       print(docopt(__doc__))
    except BaseException as e:
       print(e)

    print('---- docpie ----')
    try:
       print(docpie(__doc__))
    except BaseException as e:
       print(e)
    ```

    output：

    ```
    $ python mycopy.py ./docpie/*.py ./docpie/test/*.py ~/my_project
    ---- docopt ----
    Usage: mycopy.py <source_file>... <target_directory>
    ---- docpie ----
    {'--': False,
     '<source_file>': ['./docpie/setup.py', './docpie/test/*.py'],
     '<target_directory>': '/Users/tyler/my_project'}
    ```

    [oneline demo \>\>][mycopy_py]

3.  automatically deal `--` command, you don't need to write it again in your
    help message.

    ```python
    """Usage: prog <hello>"""
    from docpie import docpie
    print(docpie(__doc__))
    ```

    [oneline demo \>\>][helloworld]

    When inputting `-- --world` it will return
    `{'--': True, '<hello>': '--world'}`

4.  specific program's name

    ```python
    """
    Usage:
        myscript.py config
        $ python myscript.py make
        $ sudo python myscript.py make install
    """
    from docpie import docpie
    print(docpie(__doc__, name='myscript.py'))
    ```

    [oneline demo \>\>][myscript_py]

5.  `pickle` & JSONlize `Docpie` instance
6.  define and customize the automatically handled `option`-s
7.  More flexible format in "Options" section

    ```
    Usage: prog [options]

    Options:
        -r...               repeatable options
        --input=<files>...  repeatable values
        --output[=<file>]   optional value
    ```

Note
----

However, `docopt` is light-weight and has been tested by many users.

If you've already used `docopt`, here is a quick look of differences
between `docpie` with `docopt` besides what's been mentioned above.

*   `docpie` is indent sensitive, while `docpie` parse lines which starts
    with `-` as options. Which means

    ```
    Usage: prog [options]

    Options:
        -h
            print this message  # works on `docpie` and `docopt`
        --verbose
            print more message while running. It's the oppose of
            --quiet  # works on `docpie` but not `docopt`,
            # because it starts with `-` and `docopt` will parse
            # it as `--quite` option
    ```

*   the `argv` argument receive all `argv`, which means the `argv[0]` is
    usually the executed file name, however, `docopt` accepts `argv[1:]`
    as its `argv` argument

    ```python
    """Usage: prog cmd"""
    from docopt import docopt
    from docpie import docpie
    print(docopt(__doc__, ['cmd']))
    print(docpie(__doc__, ['my_script.py', 'cmd']))
    ```

[#71]: http://docpie.comes.today/try/?doc=Usage%3A%5Cn++pie.py++%5B-f+LEVEL%5D+%5B--%5D+%3Citems%3E...%5Cn%5CnTest+for+docopt+issue+%2371+in+docpie%5Cnwhen+auto2dashes+is+off%2C++-f+--+1+2+++should+fail.&argv=-f+--+1+2&help=on&stdopt=on&attachopt=on&attachvalue=on&replace=on
[#282]: http://docpie.comes.today/try/?doc=Usage%3A%5Cn++selenium_prob_launcher.py+%5B-v%5D%5Cn%5CnOptions%3A%5Cn++-v%2C+--verbose%5Cn%5CnExample%3A%5Cn++blabla+alalal%5Cn%5CnTest+for+docopt+issue+%23282+in+docpie&help=on&stdopt=on&attachopt=on&attachvalue=on&auto2dashes=on&replace=on
[#130]: http://docpie.comes.today/try/?doc=Usage%3A%5Cn++check_snmp+storage+(-h+%7C+--help)%5Cn++check_snmp+storage+-w+%3Cwarning%3E+-c+%3Ccritical%3E%5Cn++++++-H+%3Chost-address%3E+-t+%3Ctimeout%3E%5Cn++++++(--v2c+-C+%3Ccommunity%3E+%7C+-l+%3Clogin%3E+-x+%3Cpasswd%3E+-X+%3Cprivpass%3E+-L+%3Cprotocols%3E)%5Cn%5CnOptions%3A%5Cn++-h%2C+--help%5Cn++++++++Show+this+help+message+and+exit.%5Cn++-H+%3Chost-address%3E%2C+--host%3D%3Chost-address%3E%5Cn++++++++Set+the+address+of+the+host.%5Cn++-t+%3Ctimeout%3E%2C+--timeout%3D%3Ctimeout%3E%5Cn++++++++Set+the+timeout%2C+in+seconds%2C+of+the+SNMP+request.%5Cn++--v2c%5Cn++++++++Use+SNMP+V2c+instead+of+SNMP+V3.%5Cn++-C+%3Ccommunity%3E%2C+--community%3D%3Ccommunity%3E%5Cn++++++++Set+the+community+password+for+SNMP+V2c.%5Cn++-l+%3Clogin%3E%2C+--login%3D%3Clogin%3E%5Cn++++++++Set+the+login+for+SNMP+V3.%5Cn++-x+%3Cpasswd%3E%2C+--passwd%3D%3Cpasswd%3E%5Cn++++++++Set+the+auth+password+for+SNMP+V3.%5Cn++-X+%3Cprivpass%3E%2C+--privpass%3D%3Cprivpass%3E%5Cn++++++++Set+the+priv+password+for+SNMP+V3.%5Cn++-L+%3Cprotocols%3E%2C+--protocols%3D%3Cprotocols%3E%5Cn++++++++Set+the+auth+and+priv+protocols+for+SNMP+V3.+The+authorised%5Cn++++++++values+are%3A+%22md5%2Cdes%22+%22md5%2Caes%22+%22sha%2Cdes%22+and+%22sha%2Caes%22.%5Cn++-w+%3Cwarning%3E%2C+--warning%3D%3Cwarning%3E%5Cn++++++++With+-w+80%2C+the+ckeck+raises+a+warning+if+one+local%5Cn++++++++files+system+at+least+is+full+at+more+than+80%25.%5Cn++-c+%3Ccritical%3E%2C+--critical%3D%3Ccritical%3E%5Cn++++++++With+-c+90%2C+the+ckeck+raises+a+critical+if+one+local%5Cn++++++++files+system+at+least+is+full+at+more+than+90%25.%5Cn%5CnTest+for+docopt+issue+%23130+in+docpie&argv=storage+-w+80+-c+90+-H+127.0.0.1+-t+300+--v2c+-C+pwd&help=on&stdopt=on&attachopt=on&attachvalue=on&auto2dashes=on&replace=on
[#275]: http://docpie.comes.today/try/?doc=usage%3A%5Cn++script+foo+%3Cbar%3E+%5B-v+...%5D+%5Boptions%5D%5Cn%5CnOptions%3A%5Cn++-v...++++++++++++++++++increase+verbosity%5Cn%5CnTest+for+docopt+issue+%23275+in+docpie&argv=foo+asd+-vvv&help=on&stdopt=on&attachopt=on&attachvalue=on&auto2dashes=on&replace=on
[#209]: http://docpie.comes.today/try/?doc=usage%3A+git+%5B--version%5D+%5B--exec-path%3D%3Cpath%3E%5D+%5B--html-path%5D%5Cn+++++++++++%5B-p%7C--paginate%7C--no-pager%5D+%5B--no-replace-objects%5D%5Cn+++++++++++%5B--bare%5D+%5B--git-dir%3D%3Cpath%3E%5D+%5B--work-tree%3D%3Cpath%3E%5D%5Cn+++++++++++%5B-c%3Cname%3E%3D%3Cvalue%3E%5D+%5B--help%5D%5Cn+++++++++++%3Ccommand%3E+%5B%3Cargs%3E...%5D%5Cn%5Cnoptions%3A%5Cn+++-p%2C+--paginate%5Cn+++-h%2C+--help%5Cn%5CnThe+most+commonly+used+git+commands+are%3A%5Cn+++add++++++++Add+file+contents+to+the+index%5Cn+++branch+++++List%2C+create%2C+or+delete+branches%5Cn+++checkout+++Checkout+a+branch+or+paths+to+the+working+tree%5Cn+++clone++++++Clone+a+repository+into+a+new+directory%5Cn+++commit+++++Record+changes+to+the+repository%5Cn+++push+++++++Update+remote+refs+along+with+associated+objects%5Cn+++remote+++++Manage+set+of+tracked+repositories%5Cn%5CnSee+%27git+help+%3Ccommand%3E%27+for+more+information+on+a+specific+command.%5Cn%5CnTest+docopt+issue+%23209+in+docpie&argv=checkout+.&help=on&stdopt=on&attachopt=on&attachvalue=on&auto2dashes=on&optionsfirst=on&replace=on
[my_copy]: http://docpie.comes.today/try/?doc=My+copy+script%5Cn%5CnUsage%3A%5Cn++cp.py+%5Boptions%5D+%3Csource_file%3E+%3Ctarget_file%3E%5Cn++cp.py+%5Boptions%5D+%3Csource_file%3E...+%3Ctarget_directory%3E%5Cn%5CnOptions%3A%5Cn++-h+-%3F+--help++++print+this+screen%5Cn++--version+++++++print+the+version+of+this+script%5Cn++-v+--verbose++++print+more+information+while++running&argv=.%2Fdocpie%2F*.py+.%2Fdocpie%2Futest%2F*.py+~%2Fmy_project&help=on&stdopt=on&attachopt=on&attachvalue=on&auto2dashes=on&replace=on
[helloword]: http://docpie.comes.today/try/?doc=Usage%3A+prog+%3Chello%3E&argv=--+--world&help=on&stdopt=on&attachopt=on&attachvalue=on&auto2dashes=on&replace=on
[myscript_py]: http://docpie.comes.today/try/?doc=Usage%3A%5Cn++++myscript.py+config%5Cn++++%24+python+myscript.py+make%5Cn++++%24+sudo+python+myscript.py+make+install&argv=make+install&help=on&stdopt=on&attachopt=on&attachvalue=on&auto2dashes=on&name=myscript.py&replace=on
