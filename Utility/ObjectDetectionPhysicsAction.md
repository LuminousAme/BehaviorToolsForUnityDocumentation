# Behavior Tools For Unity ObjectDetectionPhysicsAction

An abstract node action class used as a parent class for all the Object Detection Physics3D and Physics2D nodes to capture common variables and functionality they all use such as the layers to detect on, whether or not detected objects should have a specific tag, and the agent transform to use as the origin of the detection.

## Variables
Note: all the variables here are blackboard variables assignable from the inspector or story of the child class nodes that derive from this class.

Additional Note: Behavior Tools For Unity uses lists of integers in place of layermasks because the Unity behavior package it is build on top does not support making layer masks blackboard variable.

|Variable|Type|Summary|
|---|---|---|
|**agent**|Transform|The agent or transform that the detection originates from.|
|**layers**|List (int)|The layers to detect objects in. If left empty, all layers will be used.|
|**ignoreLayers**|List (int)|The layers to ignore when detecting objects. If left empty, no layers will be ignored. Ignore layers take precedence over layers.|
|**useTag**|bool|Whether to use the tag to detect objects with. If left unchecked, objects will be detected regardless of tag.|
|**tag**|string|The tag that all detected objects must have.|
|**failIfNothingDettected**|bool|Whether to fail if nothing is detected.|
|**returnedObjectType**|enum (Collider or Rigidbody)|Whether to return the collider or rigidbody (if there is one) of the detected object.|
||||

## Methods
Note: private methods used by OnStart to process layer list variables into a layermask are not included. 

|Method|Summary|
|---|---|
|[OnStart](#onstart)|Called when the action starts. Determines whether object detection is successful based on the agent's position, configured layers, and other parameters.|
|[CheckTag](#checktag)|Checks if the specified GameObject matches the configured tag. Used to validate if a detected object matches the tag variable.|
|[Detect](#detect)|Performs object detection based on the provided position and layer mask. This method must be overridden in derived classes to implement specific detection logic.|
|||

### OnStart
---
**Declaration**

`protected override Status OnStart()`

**Returns**

`Status` Returns Status.Success if object detection is successful, and Status.Failure otherwise.

**Description**

Called when the action starts. Determines whether object detection is successful based on the agent's position, configured layers, and other parameters.

### CheckTag
---
**Declaration**

`protected bool CheckTag(GameObject obj)`

**Parameters**

|Parameter|Description|
|---|---|
|obj|The GameObject to check against the tag.|

**Returns**

`bool` True if the tag check is disabled or the GameObject matches the specified tag; otherwise, false.

**Description**

Checks if the specified GameObject matches the configured tag. Used to validate if a detected object matches the tag variable.

### Detect
---
**Declaration**

`protected abstract bool Detect(Vector3 position, LayerMask mask)`

**Parameters**

|Parameter|Description|
|---|---|
|position|The source position for starting the detection.|
|mask|The LayerMask used to filter objects detected during the process. Determined using the list variables and some private methods called in OnStart().|

**Returns**

`bool` True if the detection is successful, otherwise false.

**Description**

Performs object detection based on the provided position and layer mask. This method must be overridden in derived classes to implement specific detection logic.