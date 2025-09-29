809pm 9/28/2025 

```
import bpy

#def give_child_a_parent():
    
    
def child_parent_chain(choose):
   
    child_ = bpy.data.objects.get(choose["name"])
    parent_ = bpy.data.objects.get(choose["parent"])

    #check if both objects exist
    if child_ and parent_:
        child_.parent = parent_
 
    
#def make_child_an_orphan():
    



deparenter_ = ["Cube.003","Cube.002"]

parenter_ = [{"name": ""}]

#better input. less user friendly as you have to select the child and then the parent. One pair at a time.
parenter_chain = [{"name": "Cube.003", "parent": "Cube.002"},{"name": "Cube.002", "parent": "Cube.001"},{"name": "Cube.001", "parent": ""}]


for obj in parenter_chain:
    
    child_parent_chain(obj)
```
#807pm The code is a little better. No index error. but cube.002 keeps snapping elsewhere.



```
Tried to get objects to keep transform:
if child_ and parent_:
        child_.parent = parent_
        child_.keep_transform = True  <-- problematic code here
```


Went to ChatGPT for help:

Include this:
child.matrix_parent_inverse = parent.matrix_world.inverted() ensures the child keeps its current world-space transform instead of snapping.