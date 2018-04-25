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



## explanations

### when running 'playful trail':

* the playful script walks up directories for as long it finds a "\_\_playful\_\_" file. In this tutorial, it goes back up the root of the git folder ('playful_tutorial')

* then it goes down back toward the original folder, at each step reading files in "config", "py" and "play" directories. When doing so, it creates vocabulary.

* all the files read by the playful during this process executable are listed when 'playful trail' is called 

### when running 'playful executable' 

* same as above but at the end, it reads the file ./play/tutorial1.play file, which has a "program" tree. This program is executed. You will be invited to look at this file soon.


### when runnuing 'playful display'

* When you execute this tutorial ('playful execute'), you should see in the console that a node called 'display' runs, at something close to 10Hz.

* When you called 'playful word display', you were given the information that 'display' was declared in a file 'tutorial_play.py'. The corresponding python code was also displayed

* When you called 'playful trail' you could see that this 'tutorial_play.py' is part of the trail, i.e. the list of files used to create vocabulary. This is why playful could understand the meaning of 'display' (i.e. point to the related python code)