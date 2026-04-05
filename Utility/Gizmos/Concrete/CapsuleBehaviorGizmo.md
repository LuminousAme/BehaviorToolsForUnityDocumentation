# Behavior Tools For Unity CapsuleBehaviorGizmo

A behavior gizmo in the shape of a capsule centered on the object it is attached to with a radius and height that can be automatically synced to float variables in an agent's blackboard. 

## Public Variables

|Variable|Type|Summary|
|---|---|---|
|**matchRotation**|bool|Whether the gizmo should be rotated to match the rotation of the object it is attached to|
|**radius**|SyncedBlackboardVariable (float)|The radius of the capsule.|
|**height**|SyncedBlackboardVariable (float)|The height of the capsule.|
||||

## Methods

|Method|Summary|
|---|---|
|[DrawGizmo](#drawgizmo)|Draws a wire capsule with the specified synchronized radius and height, centered on the game object the script is attached to.|
|||


### DrawGizmo
---
**Declaration**

`protected override void DrawGizmo()`

**Description**

Draws a wire capsule with the specified synchronized radius and height, centered on the game object the script is attached to.