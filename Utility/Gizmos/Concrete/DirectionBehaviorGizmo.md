# Behavior Tools For Unity DirectionBehaviorGizmo

A behavior gizmo in the shape of a line coming out of the object it is attached to, with a distance and direction that can be automatically synced to vector3 and float variables respectively in an agent's blackboard. 

## Public Variables

|Variable|Type|Summary|
|---|---|---|
|**direction**|SyncedBlackboardVariable (Vector3)|The direction to draw (this is normalized before being rendered).|
|**distance**|SyncedBlackboardVariable (float)|How far to draw the line along the direction.|
||||

## Methods

|Method|Summary|
|---|---|
|[DrawGizmo](#drawgizmo)|Draws a line in the specified direction and with the specified distance.|
|||


### DrawGizmo
---
**Declaration**

`protected override void DrawGizmo()`

**Description**

Draws a line in the specified direction and with the specified distance.