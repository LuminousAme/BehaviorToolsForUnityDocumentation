# Behavior Tools For Unity CubeBehaviorGizmo

A behavior gizmo in the shape of a cube centered on the object it is attached to with a half extends that can be automatically synced to vector3 variables in an agent's blackboard. 

## Public Variables

|Variable|Type|Summary|
|---|---|---|
|**matchRotation**|bool|Whether the gizmo should be rotated to match the rotation of the object it is attached to|
|**halfExtends**|SyncedBlackboardVariable (Vector3)|The halfExtends of the cube, half of it's size on each axis.|
||||

## Methods

|Method|Summary|
|---|---|
|[DrawGizmo](#drawgizmo)|Draws wire a cube with the specified synchronized halfExtends, centered on the game object the script is attached to.|
|||


### DrawGizmo
---
**Declaration**

`protected override void DrawGizmo()`

**Description**

Draws a wire cube with the specified synchronized halfExtends, centered on the game object the script is attached to