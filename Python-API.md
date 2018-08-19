When using Playful, you will develop leaf nodes and evaluation in Python. The playful python module provides an API to interact with the Playful engine and memory. Here is the documentation of this API.

For concrete example of its usage, we invite you to go through the turorial, and more specifically to look at this [source file](https://github.com/vincentberenz/playful_tutorial/blob/master/py/tutorial_play.py).

# Importing the playful module

```python
import playful
```

This import the playful module. Note that this module does not exist in your python path. It is created on the fly by the playful executable.

# playful.Node

Playful leaf nodes must inherit playful.Node. 

```python
class my_node (Playful.Node):
```

Then, the following functions can be called:

## should_pause

```python
while not self.should_pause():
    # ...
```

Return True if the engine considers (based on the logic encoded in the tree) that this node should be running, False otherwise

## ask_for_resource

```python
if self.ask_for_resource('resource_name'):
     # ...
```
Informs the engine that this node desires to acquire the resource, and returns True if the engine grants access to resource, False otherwise.

* the resource must be declared in a 'resources.txt' file in the trail, as in [this file](https://github.com/vincentberenz/playful_tutorial/blob/master/config/resources.txt).
* once a resource granted to a node, the engine will not grant it to any other node until either the function "release_resource" or the function "release_all_resources" is called (see somewhere below)
* once a node asks for a resource, it asks it until it calls the function "stop_asking_for_resource" (see somewhere below) even if the resource was not granted.
* it is not an error to ask again for a resource already asked for, and it is not an error to ask for resource already granted.

## ask_for_resources

```python
if self.ask_for_resources('resource1','resource2'):
     # ...
```

Same as 'ask_for_resource', but allows to ask for several resources at the same time

## release_resource

```python
self.release_resource('resource_name')
```

Informs the engine that this node does not use the specified resource (which is then free to grant it to another node). 

* It is not an error to release a resource not currently granted.
* Releasing a resource does not imply the node stops asking for the resource.

## take_resource

```python
self.take_resource('resource_name')
```
Command the engine to attribute the resource to this node. This overwrite the logic of the playful script (i.e. the logic encoded by the tree could have decided the resource should be attributed to another node), and using this function can be considered an ugly hack.

* This function may returns False, if the resource is currently being held by another node. The resource will be attributed to this node only once this other node releases the resource.
* If two node takes a resource, a undefined behaviour occurs.

## spin

```python
self.spin(10) # 10Hz
```

Can be used to set the running frequency of the node

## get_scheme_id

```
targeting ball: look_at
```

```python
position = playful.memory.get_property_value("position",scheme_id=self.get_scheme_id())
```

(see somewhere below of the documentation of playful.memory).

Each target (e.g. a ball) is attributed an internal scheme_id by the playful engine. If a node targets a scheme (e.g. look_at targets a ball) then the node can get access to the scheme_id of the scheme via get_scheme_id. This can be useful to extract property values of the targeted scheme (e.g. its position). (see somewhere below for the documentation on properties)

# playful.memory

The memory can be used to exchange data between nodes and evaluations.

## set

```python
playful.memory.set(key,value=value)
```

Set a value in the memory. key is a string. value can be anything.

## get_value

```python
value = playful.memory.get_value(key)
```

Returns a deep copy of the object stored in the memory. An exception is thrown if such key does not exist.

## get_timeout

```python
value = playful.memory.get_timeout(key,timeout=2)
```
Returns the value corresponding to the key. Tries for "timeout" seconds if the value is None. Returns None after "timeout" seconds if no value is inserted in the memory under the specified key.

## get_type_id

```python
scheme_ids = playful.memory.get_type_id("ball")
```

Returns a list of scheme_ids. The list is empty if no scheme of the specified type can be found in the memory.

## get_scheme_type

```python
# inside a node
scheme_id = self.get_scheme_id()
type_id = playful.memory.get_scheme_type(scheme_id)
```
Return the type (e.g. "ball") of scheme corresponding to the scheme_id. None if no such scheme_id can be found in the memory

## get_scheme_ids

```python
scheme_ids = playful.memory.get_scheme_ids()
```

Return the list of all scheme_id currently stored in the memory

## exists

```python
exist_or_not = playful.memory.exists(scheme_id)
```

Returns True or False

## get_type_id

```python
# getting scheme_id of schemes of type "ball"
balls_scheme_ids = playful.memory.get_type_id(type_="ball")

# getting all scheme_ids
scheme_ids = playful.memory.get_type_id(type_=None)
```

Returns a list of tuples (scheme_type,scheme_id)


## delete

```python
# inside a node
scheme_id = self.get_scheme_id()
playful.memory.delete(scheme_id)
```
Delete from the memory the scheme corresponding to this scheme_id. This will trigger the shut down followed by the deletion of all playful branches and nodes that target this scheme.

## delete_type

```python
playful.memory.delete_type("ball")
```

Delete from the memory all the schemes of the specified type. This will trigger the shut down followed by the deletion of all playful branches and nodes targeting schemes of this type.

## create

Creating a new scheme:

```python
scheme = playful.create("ball",
                        position=[0,1,0],
                        time_stamp=time.time(),
                        color="BLUE")
```
The code above assumes the type ball has been defined in a playful script:

```
ball : scheme
position, time_stamp, color
```

and that the properties "position", "time_stamp" and "color" have been defined in python, e.g.

```python
class position(playful.Property):

    def fuse(self,value):
        self._value=value

    def similarity(self,value):
        return None
```

See tutorial 6 for more information.

## fuse

The scheme is pushed to the memory. The playful engine will then call the "similarity" functions of all schemes already stored in the memory, and depending on the result, will either store the scheme with a new scheme_id, or fuse the scheme (using the "fuse" functions) with an existing scheme.

```python
scheme = playful.create("ball",
                        position=[0,1,0],
                        time_stamp=time.time(),
                        color="BLUE")
playful.memory.fuse(scheme)
```

See tutorial 6 for more information.

## get_property_value

To retrieve the current value of the property of a scheme:

```python
position = playful.memory.get_property_value("position",scheme_id=scheme_id)
```


# Global

Playful global variable can be used to share configuration data and python class instances between nodes and evaluations. 

## declaring a global variable

Just declare them using python in a "globals.py" file in a config folder:

```
|
 - py
|
 - play
|
 - config
     |
      - globals.py
|
```

For example, in globals.py:

```python
MY_CONFIG = my_config()
```

## retrieving global variables

In any node or evaluation:

```playful
playful.get_global("MY_CONFIG")
```

# Console

The playful console will display information in the terminal at runtime. The playful console is activated only if the global variable (see right above) "PRINT_REPORT" is True. 

## console

In any node or evaluation:

```python
playful.console(message_id, "this is my message")
```
message_id must be a string. This message_id allows to overwrite the message, e.g.

```python
playful.console(message_id, "A")
time.sleep(3)
playful.console(message_id,"B")
```

The console will print "A", and after 3 seconds, "A" will be replaced by "B"

## unconsole

```python
playful.unconsole(message_id)
```

This will remove from the console the message corresponding to message_id.









