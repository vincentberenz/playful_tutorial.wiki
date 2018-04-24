In this first tutorial:

* we learn to use the playful executable
* we run a first "hello world" program

Because it is the first tutorial, it introduces many concept and is a little long. 
Most of following tutorials are much shorter.

In the explanation belows, it is assumed the playful executable has been
downloaded and is in the PATH.


# usage of the Playful executable

to see list of files that will be read by the executable, run from the tutorial1 folder, in a terminal:

`playful trail`

to see the code and information related of the word "display", run:

`playful word display`

(useful when you read a playful script and would like to know the meaning/location of the vocabulary it uses)

to execute the playful program (press 'q' to exit):

`playful execute`


# what this does

## when running 'playful trail':

* the playful script walks up directories for as long it finds a "__playful__" file. In this tutorial, it goes back up the root of the git folder ('playful_tutorial')

* then it goes down back toward the original folder, at each step reading files in "config", "py" and "play" directories. When doing so, it creates vocabulary.

* all the files read by the playful during this process executable are listed when 'playful trail' is called 

## when running 'playful executable' 

* same as above but at the end, it reads the file ./play/tutorial1.play file, which has a "program" tree. This program is executed. You will be invited to look at this file soon.


# display

When you execute this tutorial ('playful execute'), you should see in the console that a node called 'display' runs, at something close to 10Hz.

When you called 'playful word display', you were given the information that 'display' was declared in a file 'tutorial_play.py'. The corresponding python code was also displayed

When you called 'playful trail' you could see that this 'tutorial_play.py' is part of the trail, i.e. the list of files used to create vocabulary. This is why playful could understand the meaning of 'display' (i.e. point to the related python code)

Look now at the file [tutorial1.play](https://github.com/vincentberenz/playful_tutorial/blob/master/tutorial1/play/tutorial1.play)
Based on the comments above, you should understand how the playful interpreter could understand the 'display' command
