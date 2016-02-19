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

    ```python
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
    print(docpie(__doc__), name='myscript.py')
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

However, `docopt` is light-weight and has been tested by many users.

[#71]: http://docpie.comes.today/try/?doc=Usage%3A%0D%0A++++pie.py+%5B-f+LEVEL%5D+%5B--%5D+%3Citems%3E...%0D%0A%0D%0ATest+for+docopt+issue+%2371+in+docpie%0D%0Awhen+%60auto2dashes%60+is+off%2C+%60-f+--+1+2+%60+should+fail.&argv=-f+--+1+2&help=on&stdopt=on&attachopt=on&attachvalue=on
[#282]: http://docpie.comes.today/try/?doc=Usage%3A%0D%0A++selenium_prob_launcher.py+%5B-v%5D%0D%0A%0D%0AOptions%3A%0D%0A++-v%2C+--verbose%0D%0A%0D%0AExample%3A%0D%0A++blabla+alalal%0D%0A%0D%0ATest+for+docopt+issue+%23282+in+docpie&help=on&stdopt=on&attachopt=on&attachvalue=on&auto2dashes=on
[#130]: http://docpie.comes.today/try/?doc=Usage%3A%0D%0A++check_snmp+storage+(-h+%7C+--help)%0D%0A++check_snmp+storage+-w+%3Cwarning%3E+-c+%3Ccritical%3E%0D%0A++++++-H+%3Chost-address%3E+-t+%3Ctimeout%3E%0D%0A++++++(--v2c+-C+%3Ccommunity%3E+%7C+-l+%3Clogin%3E+-x+%3Cpasswd%3E+-X+%3Cprivpass%3E+-L+%3Cprotocols%3E)%0D%0A%0D%0AOptions%3A%0D%0A++-h%2C+--help%0D%0A++++++++Show+this+help+message+and+exit.%0D%0A++-H+%3Chost-address%3E%2C+--host%3D%3Chost-address%3E%0D%0A++++++++Set+the+address+of+the+host.%0D%0A++-t+%3Ctimeout%3E%2C+--timeout%3D%3Ctimeout%3E%0D%0A++++++++Set+the+timeout%2C+in+seconds%2C+of+the+SNMP+request.%0D%0A++--v2c%0D%0A++++++++Use+SNMP+V2c+instead+of+SNMP+V3.%0D%0A++-C+%3Ccommunity%3E%2C+--community%3D%3Ccommunity%3E%0D%0A++++++++Set+the+community+password+for+SNMP+V2c.%0D%0A++-l+%3Clogin%3E%2C+--login%3D%3Clogin%3E%0D%0A++++++++Set+the+login+for+SNMP+V3.%0D%0A++-x+%3Cpasswd%3E%2C+--passwd%3D%3Cpasswd%3E%0D%0A++++++++Set+the+auth+password+for+SNMP+V3.%0D%0A++-X+%3Cprivpass%3E%2C+--privpass%3D%3Cprivpass%3E%0D%0A++++++++Set+the+priv+password+for+SNMP+V3.%0D%0A++-L+%3Cprotocols%3E%2C+--protocols%3D%3Cprotocols%3E%0D%0A++++++++Set+the+auth+and+priv+protocols+for+SNMP+V3.+The+authorised%0D%0A++++++++values+are%3A+%22md5%2Cdes%22+%22md5%2Caes%22+%22sha%2Cdes%22+and+%22sha%2Caes%22.%0D%0A++-w+%3Cwarning%3E%2C+--warning%3D%3Cwarning%3E%0D%0A++++++++With+-w+80%2C+the+ckeck+raises+a+warning+if+one+local%0D%0A++++++++files+system+at+least+is+full+at+more+than+80%25.%0D%0A++-c+%3Ccritical%3E%2C+--critical%3D%3Ccritical%3E%0D%0A++++++++With+-c+90%2C+the+ckeck+raises+a+critical+if+one+local%0D%0A++++++++files+system+at+least+is+full+at+more+than+90%25.%0D%0A%0D%0ATest+for+docopt+issue+%23130+in+docpie&argv=storage+-w+80+-c+90+-H+127.0.0.1+-t+300+--v2c+-C+pwd&help=on&stdopt=on&attachopt=on&attachvalue=on&auto2dashes=on
[#275]: http://docpie.comes.today/try/?doc=usage%3A%0D%0A++script+foo+%3Cbar%3E+%5B-v+...%5D+%5Boptions%5D%0D%0A%0D%0AOptions%3A%0D%0A++-v...++++++++++++++++++increase+verbosity%0D%0A%0D%0ATest+for+docopt+issue+%23275+in+docpie&argv=foo+asd+-vvv&help=on&stdopt=on&attachopt=on&attachvalue=on&auto2dashes=on
[#209]: http://docpie.comes.today/try/?doc=usage%3A+git+%5B--version%5D+%5B--exec-path%3D%3Cpath%3E%5D+%5B--html-path%5D%0D%0A+++++++++++%5B-p%7C--paginate%7C--no-pager%5D+%5B--no-replace-objects%5D%0D%0A+++++++++++%5B--bare%5D+%5B--git-dir%3D%3Cpath%3E%5D+%5B--work-tree%3D%3Cpath%3E%5D%0D%0A+++++++++++%5B-c%3Cname%3E%3D%3Cvalue%3E%5D+%5B--help%5D%0D%0A+++++++++++%3Ccommand%3E+%5B%3Cargs%3E...%5D%0D%0A%0D%0Aoptions%3A%0D%0A+++-p%2C+--paginate%0D%0A+++-h%2C+--help%0D%0A%0D%0AThe+most+commonly+used+git+commands+are%3A%0D%0A+++add++++++++Add+file+contents+to+the+index%0D%0A+++branch+++++List%2C+create%2C+or+delete+branches%0D%0A+++checkout+++Checkout+a+branch+or+paths+to+the+working+tree%0D%0A+++clone++++++Clone+a+repository+into+a+new+directory%0D%0A+++commit+++++Record+changes+to+the+repository%0D%0A+++push+++++++Update+remote+refs+along+with+associated+objects%0D%0A+++remote+++++Manage+set+of+tracked+repositories%0D%0A%0D%0ASee+%27git+help+%3Ccommand%3E%27+for+more+information+on+a+specific+command.%0D%0A%0D%0ATest+docopt+issue+%23209+in+docpie&argv=checkout+.&help=on&stdopt=on&attachopt=on&attachvalue=on&auto2dashes=on&optionsfirst=on
[my_copy]: http://docpie.comes.today/try/?doc=My+copy+script%0D%0A%0D%0AUsage%3A%0D%0A++cp.py+%5Boptions%5D+%3Csource_file%3E+%3Ctarget_file%3E%0D%0A++cp.py+%5Boptions%5D+%3Csource_file%3E...+%3Ctarget_directory%3E%0D%0A%0D%0AOptions%3A%0D%0A++-h+-%3F+--help++++print+this+screen%0D%0A++--version+++++++print+the+version+of+this+script%0D%0A++-v+--verbose++++print+more+information+while++running&argv=.%2Fdocpie%2F*.py+.%2Fdocpie%2Futest%2F*.py+~%2Fmy_project&help=on&stdopt=on&attachopt=on&attachvalue=on&auto2dashes=on
[helloword]: http://docpie.comes.today/try/?doc=Usage%3A+prog+%3Chello%3E&argv=--+--world&help=on&stdopt=on&attachopt=on&attachvalue=on&auto2dashes=on
[myscript_py]: http://docpie.comes.today/try/?doc=Usage%3A%0D%0A++++myscript.py+config%0D%0A++++%24+python+myscript.py+make%0D%0A++++%24+sudo+python+myscript.py+make+install&argv=make+install&help=on&stdopt=on&attachopt=on&attachvalue=on&auto2dashes=on&name=myscript.py
