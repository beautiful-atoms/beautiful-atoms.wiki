

New Python API since Blender 3.4,

On Group sockets, please see https://developer.blender.org/T103150

The following code will break.
``` python
GroupInput = modifier.node_group.nodes[0]
# add new output sockets
for att in default_GroupInput:
    GroupInput.outputs.new(type=att[1], name=att[0])
```
