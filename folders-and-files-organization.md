# Basic folder structure

The basic folder for a playful project is:

```
__playful__
py
play
config
```

\_\_playful\_\_ is an empty file, used to indicate to the playful executable the folder should be parsed.

py is a folder for python code. Any python file in this folder with name "*_play.py" will parsed by the playful executable. Any class and function will automatically be added to the vocabulary (i.e. directly usable in playful scripts). For example: [playful_tutorial/py](https://github.com/vincentberenz/playful_tutorial/tree/master/py)

play is a folder for playful scripts. Any file with name ".play" will be parsed by the playful executable, and related playful nodes added to the vocabulary. For example, see the file interaction.play in [playful_tutorial/tutorial9/play](https://github.com/vincentberenz/playful_tutorial/tree/master/tutorial9/play)

# executable

### when running 'playful trail':

* the playful script walks up directories for as long it finds a "\_\_playful\_\_" file. In this tutorial, it goes back up the root of the git folder (\<HOME\>)

* then it goes down back toward the original folder, at each step reading files in "config", "py" and "play" directories. When doing so, it creates vocabulary.

* all the files read by the playful during this process executable are listed when 'playful trail' is called 

### when running 'playful executable' 

* same as above but at the end, playful searches for a 'program' node in any '.play' file in the 'play' directory from which 'playful execute' was called.

### when running 'playful word <something>'

*  same as for trail, but once the list of files has been generated, the playful executable searches for the 'something' word in them, and if found, display the related code and location.

# 'play' folders

* play folders are expected to contains exclusively '.play' files, i.e. files containing playful code. Any other file will be ignored

# 'py' folders

## Playful python

'py' folders are expected to contains python code. If the python file is named '*_play.py', then it will be considered a vocabulary python file, i.e. all the python entities (classes, functions) will be considered as vocabulary that can be used in playful scripts. 

## Python

Python files in 'py' folders which are not named '*_play.py' (but just .py) will not be parsed by the playful executable. But the executable update the python path to makes it simpler to import the code of these files in '_play.py' files. For example, considering this folder structure:

```
a
  -py
  -play
  -config
  -__playful__
  -b
    -py
       - example.py
    -play
    -__playful__
```

it is possible to import code from example.py via:

```
from a.b.py.example import (function name)
```

# config folder

This folder may contain the following files:

* on_start.py : python code that will be called at playful startup
* on_stop.py : pytohn code that will be called at playful exit
* resources.txt : declaration of resources, see tutorial 1
* imports.txt : for importing playful libraries, see tutorial 10
* globals.py : define python variables that will be available through all python code.  For example:

if global.py contains:

```
A = "cheers up"
```

then writing in another python file:

```
A = playful.get_global('A')
playful.console("A value",A)
```

would result in playful to console 'cheers up'.

Note that globals can be any python code, included classes.

A special global variable that the playful executable will recognize is 'PRINT_REPORT'. Setting it to "True" will result in playful to display its console.