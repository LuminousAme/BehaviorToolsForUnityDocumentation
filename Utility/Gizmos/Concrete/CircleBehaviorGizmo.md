# Behavior Tools For Unity CircleBehaviorGizmo

A behavior gizmo in the shape of a circle centered on the object it is attached to with a radius that can be automatically synced to float variables in an agent's blackboard. 

## Public Variables

|Variable|Type|Summary|
|---|---|---|
|**matchRotation**|bool|Whether the gizmo should be rotated to match the rotation of the object it is attached to|
|**radius**|SyncedBlackboardVariable (float)|The radius of the circle.|
||||

## Methods

|Method|Summary|
|---|---|
|[DrawGizmo](#drawgizmo)|Draws a wire circle with the specified synchronized radius, centered on the game object the script is attached to.|
|||


### DrawGizmo
---
**Declaration**

`protected override void DrawGizmo()`

**Description**

Draws a wire circle with the specified synchronized radius, centered on the game object the script is attached to.