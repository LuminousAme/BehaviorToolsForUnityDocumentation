# Behavior Tools For Unity VisibilityCheck2DObjectDetectionAction

An abstract node action class used as parent class for the two 2D visibility check object detection nodes.

## Variables
Note: all the variables here are blackboard variables assignable from the inspector or story of the child class nodes that derive from this class.

Additional Note: Behavior Tools For Unity uses lists of integers in place of layermasks because the Unity behavior package it is build on top does not support making layer masks blackboard variable.

|Variable|Type|Summary|
|---|---|---|
|**@object**|GameObject|The object we are checking if it can be seen.|
|**dir**|Vector2|The direction that we are looking.|
|**maxDistance**|float|The maximum distance the agent can see the object.|
|**minAlignment**|float|Minimum alignment calculated using the dot product (-1 = direction is irrelevant, 0 = 90 degrees in either direction, 1 = 0 degrees must be directly in front).|
|**blockerLayers**|List (int)|Layers that may block the visibility of the object, if left empty it will assumed to be no layers.|
|**maxRays**|int|The maximum numbers of rays to cast to check for visibility.|
||||

## Methods


|Method|Summary|
|---|---|
|[IsVisible](#isvisible)|Checks if the specified object is visible from a given position based on alignment, distance, and obstruction checks.|

### IsVisible
---
**Declaration**

`protected bool IsVisible(Vector2 position)`

**Parameters**

|Parameter|Description|
|---|---|
|position|The position from which visibility is being checked.|

**Returns**

`bool` True if the object is visible; otherwise, false.

**Description**

Checks if the specified object is visible from a given position based on alignment, distance, and obstruction checks.
