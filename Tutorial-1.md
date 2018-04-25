In this first tutorial:

* we learn to use the playful executable
* we run a first "hello world" program

In the explanation belows, it is assumed the playful executable has been
downloaded and is in the $PATH.

# Usage of the Playful executable

## running the executable

* to see list of files that will be read by the executable, run **from the tutorial1 folder**, in a terminal:

`playful trail`

* to see the code and information related of the word "display", run:

`playful word display`

(useful when you read a playful script and would like to know the meaning/location of the vocabulary it uses)

* to execute the playful program (press 'q' to exit):

`playful execute`

For more information, see the wiki page on folder organization.

# Playful code

The playful code for this tutorial is located in [play/tutorial1.play]
(https://github.com/vincentberenz/playful_tutorial/blob/master/tutorial1/play/tutorial1.play)

```
program:

	display | value="hello world !"
```

This is a 'hello world' playful script.

It has a single leaf node: "display", which runs freely. "display" asks for the "console" resource
and since it is granted to it (it does not compete with other leaf nodes for access), it displays its "value" ('hello world !') to the console.

"display" is part of the 

# Python code

The python python code for "display" is in [playful_tutorial/py/tutorial_play.py](https://github.com/vincentberenz/playful_tutorial/blob/master/py/tutorial_play.py)

```python

import playful,time,math

# This is a playful leaf node. It asks for access to the "console" resource and
# (only when having it) displays its value
class display(playful.Node):

    # allowing the playful script to pass the "value" argument
    def __init__(self,value="no value"):
        self.value = value

    # execution code
    def execute(self):

        # looping for as long the engine does not require this
        # node to stop
        while not self.should_pause():

            # asking to use the "console" resource
            # note: this resource is defined in the "resources.txt" file in
            # the "../config/" folder. Good idea to read this file.
            if self.ask_for_resource("console"):

                # access to resource was granted: displaying "value".
                # the console function prints strings in terminal during runtime.
                # it takes an arbitrary string id as first argument
                # and the string to print as second argument. 

                playful.console(str(id(self)),"\n"+str(self.value)+"\n")

            else :

                # 'ask_for_resource' returned false:
                # access to the "console" resource was revoked, so we should
                # free it

                # removing what this node was displaying (if anything)
                playful.unconsole(str(id(self)))

                # freeing the resource (if taken).
                # not doing so would
                # prevent other nodes to access the resource
                self.release_all_resources()

                # note: code here may be called even if the resource has not
                # been taken by this node or when the node already
                # released the resource. This is fine.
                
            # operating at 10Hz
            self.spin(10)

        # leaving execution of the node,
        # removing what the node was displaying
        # (if anything)
        playful.unconsole(str(id(self)))

        # note: when a node exits, it automatically releases any
        #       resource it was using

```
We hope the comments in the code makes it self explanatory. A few more comments:

* the file is located in a "py" folder. This is required for the playful executable to find it.

* the file is named "something_play.py", this is required for the playful executable to parse it. Any function and node contained by a file named with prefix "_play.py" are made available to the interpreter.

* notice there is a "\_\_playful\_\_" file in the [home directory](https://github.com/vincentberenz/playful_tutorial). This empty file is required _in all playful directories_.

