# Behavior Tools For Unity: Demos/Find And Destroy/Scripts: SetMouseTarget

The script responsible for reading mouse input and setting the mouse target for the hunter, this script can be found attached to the hunter alongside the Behavior Agent component. 

## Serialized Variables

The following variables are serialized and thus assignable in the inspector. 

|Variable|Type|Summary|
|---|---|---|
|**ground**|GameObject|The ground to ensure that the area the player has clicked on is a valid spot on the ground that the agent can walk on.|
||||

## Private Variables

The following variables are private and thus not accessible to other scripts or the inspector but still important for making this script work.

|Variable|Type|Summary|
|---|---|---|
|**_agent**|BehaviorGraphAgent|The behavior graph agent for the hunter, retrived in Start this is used to pass the position the player has pressed on to the behavior graph.|
|**_camera**|Camera|The main camera for the scene, retrived in Start, this is used to rayCast from where the player has clicked on the screen out to a real position in the world.|

## Methods

|Method|Summary|
|---|---|
|[Start](#start)|The start method, runs once when the hunter is created, retrives values for the private variables.|
|[Update](#update)|The update method, runs each frame, checks if the user has tried to click, and calls the function to try to set the mouse target if they have.|
|[LeftMouseClicked](#leftmouseclicked)|A simple static function that returns true if the user has a mouse, and if they have attempted to left click this frame, but false otherwise.|
|[TrySetMouseTarget](#trysetmousetarget)|The main function for this script, converts the mouse's screen position into a world position by ray casting from the camera, checks if the ray hit the ground and sets the mouse target in the behavior agent component to the location on the ground if it did.|
|||

### Start
---
**Declaration**

`private void Start()`

**Description**

The start method, runs once when the hunter is created, retrives values for the private variables.

### Update
---
**Declaration**

`private void Update()`

**Description**

The update method, runs each frame, checks if the user has tried to click, and calls the function to try to set the mouse target if they have.

### LeftMouseClicked
---
**Declaration**

`private static bool LeftMouseClicked()`

**Returns**

`bool` true if the user is using a mouse and has left clicked this frame, false otherwise.

**Description**

A simple static function that returns true if the user has a mouse, and if they have attempted to left click this frame, but false otherwise.

### TrySetMouseTarget
---
**Declaration**

`private void TrySetMouseTarget()`

**Description**

The main function for this script, converts the mouse's screen position into a world position by ray casting from the camera, checks if the ray hit the ground and sets the mouse target in the behavior agent component to the location on the ground if it did.
