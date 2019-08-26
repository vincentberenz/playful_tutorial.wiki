When using Playful, you will develop leaf nodes and evaluations in Python. The playful python package provides an API to interact with the Playful engine and memory. Here is the documentation of this API.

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
You can provide a constructor, for example:

```python
def __init__(self,a=1,b=2):
    <your code>
```

Note that you should only pass keyword arguments (i.e with a default value). In your playful script, you can then overwrite the default values, for example:

```bash
my_node | a=2 ; b=3
```

You must implement the execute function.

```python
def execute(self):
    <your code>
```python

At runtime, the playful engine will call this function to run the node

The typical structure of the code in an execute function is:

```python
def execute(self)
    
    # running for as long the engine asks for it    
    while not self.should_pause():

        # grabbing a resource, to make sure competing nodes 
        # using the same resource do not run at the same time
        if self.ask_for_resource("resource_name"):

            # get the target object. Valid only if the node is
            # called with the targeting keyword in the playful script 
            target = get_target()

            # <code doing thing>
        
        # resource have been denied ! 
        else :
            # releasing the resource (if the node has it)
            # failing to do so blocks the other nodes waiting 
            # for this resource
            self.release_all_resources()

        # running at 20Hz
        self.spin(20)
```

## should_pause

To be used in the execute function to detect if the engine request the node to pause. Typical usage:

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
Command the engine to attribute the resource to this node. This overwrite the logic of the playful script (i.e. the logic encoded by the tree could have decided the resource should be attributed to another node), and using this function can be considered an hack.

* This function may returns False, if the resource is currently being held by another node. The resource will be attributed to this node only once this other node releases the resource.
* If two node takes a resource, a undefined behaviour occurs.

## spin

```python
self.spin(10) # 10Hz
```

Can be used to set the running frequency of the node

## get_target

Returns a hard copy of the target (may return None at first iteration, or if the target has been deleted from the memory).

For example, in the playful script:

```bash
targeting ball : look_at
```

In the look_at python code:

```python
    ball = get_target()
```

# playful.memory

The memory can be used to exchange data between nodes and evaluations.

## set

```python
playful.memory.set(instance,instance_id=None)
```

If instance is not a string, push to the memory a hard copy of this instance, overwriting any instance with the same instance_id. If instance_id is omitted, the implicit instance_id used will be playful.Memory.DEFAULT_ID.

If instance is a string, then memory can be used as an shared dictionary:

```python
playful.memory.set(key,value)
```

## get

```python
value = playful.memory.get(classname, item_id=None)
```

classname must be a string. Returns a hard copy of the instance of classname associated with the specified item_id (None if no such instance).

if classname is a string but not the class name of any instance stored in memory, then the associated value is returned:

```python
value = playful.memory.get(key)
```

## get_all

Returns a dictionary of deep copies of all the instances of the specified class:

```python
instances = playful.Memory.get_all(classname)
# instances : {item_id:instance}
```

## delete

```python
playful.Memory.delete(classname,item_id)
```

Delete from the memory the instance of classname associated with item_id (if any)

Delete from the memory an instance will trigger the shut down followed by the deletion of all playful branches and nodes that are targeted by this instance.

## setattr

Used to overwrite the value of the attribute of an instance stored in the shared memory:

```python
playful.Memory.set(classname,attr,value,item_id)
```

# Console

The playful console will display information in the terminal at runtime. The playful console is activated only if the global variable "PRINT_REPORT" is True. 
The PRINT_REPORT variable can be defined True (or False) in the globals.py file in config folder.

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

