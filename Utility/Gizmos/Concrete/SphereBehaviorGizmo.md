# Behavior Tools For Unity SphereBehaviorGizmo

A behavior gizmo in the shape of a sphere centered on the object it is attached to with a radius that can be automatically synced to float variables in an agent's blackboard. 

## Public Variables

|Variable|Type|Summary|
|---|---|---|
|**radius**|SyncedBlackboardVariable (float)|The radius of the sphere.|
||||

## Methods

|Method|Summary|
|---|---|
|[DrawGizmo](#drawgizmo)|Draws a wire sphere with the specified synchronized radius, centered on the game object the script is attached to.|
|||


### DrawGizmo
---
**Declaration**

`protected override void DrawGizmo()`

**Description**

Draws a wire sphere with the specified synchronized radius, centered on the game object the script is attached to.