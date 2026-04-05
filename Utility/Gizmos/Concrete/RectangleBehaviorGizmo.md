# Behavior Tools For Unity RectangleBehaviorGizmo

A behavior gizmo in the shape of a rectnagle centered on the object it is attached to with a size that can be automatically synced to vector2 variables in an agent's blackboard. 

## Public Variables

|Variable|Type|Summary|
|---|---|---|
|**matchRotation**|bool|Whether the gizmo should be rotated to match the rotation of the object it is attached to|
|**size**|SyncedBlackboardVariable (vector2)|The size (width and height) of the rectangle.|
||||

## Methods

|Method|Summary|
|---|---|
|[DrawGizmo](#drawgizmo)|Draws a wire rectangle with the specified synchronized size, centered on the game object the script is attached to.|
|||


### DrawGizmo
---
**Declaration**

`protected override void DrawGizmo()`

**Description**

Draws a wire rectangle with the specified synchronized size, centered on the game object the script is attached to.