When using Playful, you will develop leaf nodes and evaluation in Python. The playful python module provides an API to interact with the Playful engine and memory. Here is the documentation of this API.

For concrete example of its usage, we invite you to go through the turorial, and more specifically to look at this [source file](https://github.com/vincentberenz/playful_tutorial/blob/master/py/tutorial_play.py).

# Importing the playful module

```python
import playful
```

This import the playful module. Note that this module does not exist in your python path. It is created on the fly by the playful executable.

# playful.Node

Playful leaf nodes must inherit playful.Node. Then, the following functions can be called:

## playful.Node.should_pause

```python
while not self.should_pause():
    # ...
```

Return True if the engine considers (based on the logic encoded in the tree) that this node should be running, False otherwise

## playful.Node.ask_for_resource

```python
if self.ask_for_resource('resource_name'):
     # ...
```
Informs the engine that this node desires to acquire the resource, and returns True if the engine grants access to resource, False otherwise.

* the resource must be declared in a 'resources.txt' file in the trail, as in [this file](https://github.com/vincentberenz/playful_tutorial/blob/master/config/resources.txt).
* once a resource granted to a node, the engine will not grant it to any other node until either the function "release_resource" or the function "release_all_resources" is called (see somewhere below)
* once a node asks for a resource, it asks it until it calls the function "stop_asking_for_resource" (see somewhere below) even if the resource was not granted.
* it is not an error to ask again for a resource already asked for, and it is not an error to ask for resource already granted.

## playful.Node.ask_for_resources

```python
if self.ask_for_resources('resource1','resource2'):
     # ...
```

Same as 'ask_for_resource', but allows to ask for several resources at the same time

## playful.Node.release_resource

```python
self.release_resource('resource_name')
```

Informs the engine that this node does not use the specified resource (which is then free to grant it to another node). 

* It is not an error to release a resource not currently granted.
* Releasing a resource does not imply the node stops asking for the resource.







