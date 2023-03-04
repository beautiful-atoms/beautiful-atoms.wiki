

New updates from Blender 3.4

## Node
The Transfer Attribute node has been removed and split into multiple more specific nodes. So, node `GeometryNodeAttributeTransfer` needs to be replaced by node `GeometryNodeInputIndex`

##  Python API
On Group sockets, please see https://developer.blender.org/T103150

The following code will break.
``` python
GroupInput = modifier.node_group.nodes[0]
# add new output sockets
for att in default_GroupInput:
    GroupInput.outputs.new(type=att[1], name=att[0])
```

For the socket, the identifier is also updated.
```
>>> [i.identifier for i in bpy.data.node_groups['Geometry Nodes'].nodes['Sample Index'].inputs]
['Geometry', 'Value_Float', 'Value_Int', 'Value_Vector', 'Value_Color', 'Value_Bool', 'Index']
```