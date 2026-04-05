# Behavior Tools For Unity VisibilityCheck2DBehaviorGizmo

A behavior gizmo in the shape of a 2D visibility check area with a direction, distance, and minAlignment that can be automatically synced with vector2, and float blackboard variables respectively.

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
|[DrawGizmo](#drawgizmo)|Draws a 2D wire visibility check area with the specified synchronized values, centered on the game object the script is attached to.|
|[OnValidate](#onvalidate)|Verifies that the minAlignment value is valid, and calls the existing OnValidate to sync the values.|
|||


### DrawGizmo
---
**Declaration**

`protected override void DrawGizmo()`

**Description**

Draws a 2D wire visibility check area with the specified synchronized values, centered on the game object the script is attached to.

### OnValidate
---
**Declaration**

`pprotected new void OnValidate()`

**Description**

Verifies that the minAlignment value is valid, and calls the existing OnValidate to sync the values.