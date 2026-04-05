# Behavior Tools For Unity Object Detection Nodes

A series of nodes that allow you to detect and filter out a variety of other objects of interest in the scene.

Categories
---
* [Physics3D](#physics3d)
* [Physics2D](#physics2d)
* [Filtering](#filtering)


## Physics3D 

3D Physics Object Detection Nodes.

**Note**: The cast all and overlaps nodes may also detect the agent itself unless you set up the correct layers or ignore layers, however you can also filter the agent out with the [filtering](#filtering) nodes.

|Name|Summary|
|---|---|
|**RayCast**|Casts a ray in the desired direction setting the provided game object variable to the first object it detects. By default the node fails if no object is detected but this can be changed in the inspector.|
|**RayCastAll**|Casts a ray in the desired direction setting the provided game object list to the list of all objects it detects. By default the node fails if no objects are detected but this can be changed in the inspector.|
|**SphereCast**|Casts a sphere along the desired direction setting the provided game object variable to the first object it detects. By default the node fails if no object is detected but this can be changed in the inspector.|
|**SphereCastAll**|Casts a sphere along the desired direction setting the provided game object list to the list of all objects it detects. By default the node fails if no objects are detected but this can be changed in the inspector.|
|**BoxCast**|Casts a box along the desired direction setting the provided game object variable to the first object it detects. By default the node fails if no objects are detected but this can be changed in the inspector.|
|**BoxCastAll**|Casts a box along the desired direction setting the provided game object list to the list of all objects it detects. By default the node fails if no objects are detected but this can be changed in the inspector.|
|**CapsuleCast**|Casts a capsule along the desired direction setting the provided game object variable to the first object it detects. By default the node fails if no objects are detected but this can be changed in the inspector.|
|**CapsuleCastAll**|Casts a capsule along the desired direction setting the provided game object list to the list of all objects it detects. By default the node fails if no objects are detected but this can be changed in the inspector.|
|**OverlapSphere**|Detects all colliders within the provided sphere and sets the provided game object list to the list of all objects it detects. By default this node fails if no objects are detected but this can be changed in the inspector.|
|**OverlapCapsule**|Detects all colliders within the provided capsule and sets the provided game object list to the list of all objects it detects. By default this node fails if no objects are detected but this can be changed in the inspector.|
|**OverlapBox**|Detects all colliders within the provided box and sets the provided game object list to the list of all objects it detects. By default this node fails if no objects are detected but this can be changed in the inspector.|
|**Agent Visibility Check 3D**|Uses a combination of the dot product and ray casts to determine if the provided game object is visible from the location of the provided agent looking towards the provided direction. Fails if the object is not visible.|
|**Location Visibility Check 3D**|Uses a combination of the dot product and ray casts to determine if the provided game object is visible from the provided location looking towards the provided direction. Fails if the object is not visible.|
|||

## Physics2D

2D Physics Object Detetction Nodes.

**Note**: The cast all and overlaps nodes may also detect the agent itself unless you set up the correct layers or ignore layers, however you can also filter the agent out with the [filtering](#filtering) nodes.

|Name|Summary|
|---|---|
|**RayCast2D**|Casts a ray in the desired direction setting the provided game object variable to the first object it detects. By default the node fails if no object is detected but this can be changed in the inspector.|
|**RayCastAll2D**|Casts a ray in the desired direction setting the provided game object list to the list of all objects it detects. By default the node fails if no objects are detected but this can be changed in the inspector.|
|**CircleCast2D**|Casts a circle along the desired direction setting the provided game object variable to the first object it detects. By default the node fails if no object is detected but this can be changed in the inspector.|
|**CircleCastAll2D**|Casts a circle along the desired direction setting the provided game object list to the list of all objects it detects. By default the node fails if no objects are detected but this can be changed in the inspector.|
|**BoxCast2D**|Casts a box along the desired direction setting the provided game object variable to the first object it detects. By default the node fails if no objects are detected but this can be changed in the inspector.|
|**BoxCastAll2D**|Casts a box along the desired direction setting the provided game object list to the list of all objects it detects. By default the node fails if no objects are detected but this can be changed in the inspector.|
|**CapsuleCast2D**|Casts a capsule along the desired direction setting the provided game object variable to the first object it detects. By default the node fails if no objects are detected but this can be changed in the inspector.|
|**CapsuleCastAll2D**|Casts a capsule along the desired direction setting the provided game object list to the list of all objects it detects. By default the node fails if no objects are detected but this can be changed in the inspector.|
|**Overlap Circle2D**|Detects all colliders within the provided circle and sets the provided game object list to the list of all objects it detects. By default this node fails if no objects are detected but this can be changed in the inspector.|
|**Overlap Capsule2D**|Detects all colliders within the provided capsule and sets the provided game object list to the list of all objects it detects. By default this node fails if no objects are detected but this can be changed in the inspector.|
|**Overlap Box2D**|Detects all colliders within the provided box and sets the provided game object list to the list of all objects it detects. By default this node fails if no objects are detected but this can be changed in the inspector.|
|**Agent Visibility Check 2D**|Uses a combination of the dot product and ray casts to determine if the provided game object is visible from the location of the provided agent looking at the provided direction.|
|**Location Visibility Check 2D**|Uses a combination of the dot product and ray casts to determine if the provided game object is visible from the provided location looking towards the provided direction.|
|||

## Filtering

Nodes to help filter from lists of game objects intended to help pick out specific game objects detected by the Object Detection Physics3D or Physics2D nodes.

|Name|Summary|
|---|---|
|**Get Closest To Agent From List**|Sets the provided game object variable to the closest game object to the provided agent from the provided list of game objects.|
|**Get Closest To Location From List**|Sets the provided game object variable to the closest game object to the provided location from the provided list of game objects.|
|**Remove GameObject From List**|Removes the provided game object variable from the provided list of game objects if it is present within it.|
|**Add GameObject To List**|Adds the provided game object variable to the provided list of game objects if it was not already present within it.|
|**Get GameObject From List By Index**|Sets the provided game object variable to the game object at the provided index in the provided list.|
|**Clear GameObject List**|Clears the provided list of game objects.|
|||