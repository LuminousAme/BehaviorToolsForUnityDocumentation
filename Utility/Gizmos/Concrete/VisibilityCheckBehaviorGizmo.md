# Behavior Tools For Unity VisibilityCheckBehaviorGizmo

A behavior gizmo in the shape of a visibility check area with a direction, distance, and minAlignment that can be automatically synced with vector3, and float blackboard variables respectively. 

**Note:** If the minimum alignment is less than 0 (more than 90 degree sight visible) it will instead render a sphere with the distance the agent can see to, while rendering a cone for the **excluded** area. For positive alignments it will just render the cone of what is visible.

## Public Variables

|Variable|Type|Summary|
|---|---|---|
|**matchRotation**|bool|Whether the gizmo should be rotated to match the rotation of the object it is attached to|
|**direction**|SyncedBlackboardVariable (Vector2)|The direction the agent is looking.|
|**distance**|SyncedBlackboardVariable (float)|How far the agent can see.|
|**minAlignment**|SyncedBlackboardVariable (float)|The dot product for the field of view, 1 is perfectly aligned, -1 is doesn't have to be aligned at all, 0 is 90 degrees or less|
||||

## Methods

|Method|Summary|
|---|---|
|[DrawGizmo](#drawgizmo)|Draws a wire visibility check area with the specified synchronized values, centered on the game object the script is attached to.|
|[OnValidate](#onvalidate)|Verifies that the minAlignment value is valid, and calls the existing OnValidate to sync the values.|
|||


### DrawGizmo
---
**Declaration**

`protected override void DrawGizmo()`

**Description**

Draws a wire visibility check area with the specified synchronized values, centered on the game object the script is attached to.

### OnValidate
---
**Declaration**

`pprotected new void OnValidate()`

**Description**

Verifies that the minAlignment value is valid, and calls the existing OnValidate to sync the values.