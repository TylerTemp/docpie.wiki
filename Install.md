## prepare `pip`

If you're using python 2.7.9+ or 3.4+，you might have already installed `pip`. You can read [here](http://pip.readthedocs.org/en/stable/installing/) to install pip by yourself.

## pip

Open your terminal (on Windows it's `cmd`, on Linux/Mac it's `terminal`) and run:

install release version

```bash
pip install -U docpie
```

install dev/nightly version:

```bash
pip install -U git+git://github.com/TylerTemp/docpie.git
```

## Install from source code

You can download the source code from [GitHub](https://github.com/TylerTemp/docpie) and install offline (dev/nightly version only):

1.  click the `Download ZIP` on [GitHub](https://github.com/TylerTemp/docpie)
2.  decompressed the file you got
3.  open your `terminal`/`cmd` and run `python /path/to/docpie/setup.py` (replace the `/path/to/docpie` to the folder that you decompressed)

## wheel

You can also download the `.whl` file from [PyPi](https://pypi.python.org/pypi/docpie), and install by

```bash
pip install -U wheel
pip install -U /path/to/docpie-xxx-py2.py3-none-any.whl
```