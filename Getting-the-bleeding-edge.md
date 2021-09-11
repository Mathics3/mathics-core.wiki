# Getting the bleeding Edge

## The easy way

If you don't want to learn git or the command line, the easiest way is to use GitHub's git client for your operating system ([Mac](http://mac.github.com/); [Windows](http://windows.github.com/)), and just clone mathics/Mathics (there is a button at the top of https://github.com/mathics/Mathics that says "Clone in Mac" or "Clone in Windows" depending on your platform). You can then run or install Mathics from the directory it downloads.

On Linux, you will need to use the command line.

## Using the command line

This guide is specifically for Linux and Mac OS X.  On Windows, you can do the same thing using msysgit.

Basically, if you have never used git before, you need to just install it either from your operating system's package manager (for Mac OS X, fink is recommended), or from http://git-scm.com/ and run

```bash
git clone git://github.com/mathics/Mathics.git
```

in whatever directory you want to put it.

# Required Libraries
In addition to the Mathics source code you'll also require two other other libraries python-dev and libsqlite3-dev.

For Ubuntu the command to install them is
```bash
apt-get install python-dev libsqlite3-dev python-setuptools
```

# Running Mathics
In the directory containing the Mathics source code run

```bash
cd Mathics
python mathics/main.py
```

or you can install it using

```bash
make install
```

Assuming everything worked Mathics should be installed for your system. You can now launch the command line program

```bash
mathics
```

or start the server with
```bash
mathicsserver
```

and navigate to [http://localhost:8000](http://localhost:8000) with your favourite web browser.
