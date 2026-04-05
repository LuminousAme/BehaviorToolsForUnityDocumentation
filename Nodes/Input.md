# Behavior Tools For Unity Input Nodes

A series of nodes that allow you to control your agent via Unity’s new input system.

**Note:** your action map has to be initialized at runtime for any of the input actions to work, the easiest way to do this is to add a player input component to your agent and assign the action map you're using even if you don't use the component for anything else. 

### Nodes
---
All these nodes can be found in the `Action/Input` category. 

|Name|Summary|
|---|---|
|**Get Input Action Vector2 Value**|Set the provided vector variable to the result of the provided Input Action’s .ReadValue<Vector2>() function.|
|**Get Input Action Vector3 Value**|Set the provided vector variable to the result of the provided Input Action’s .ReadValue<Vector3>() function.|
|**Get Input Action Float Value**|Set the provided primitive variable to the result of the provided Input Action’s .ReadValue<float>() function.|
|**Get Input Action Int Value**|Set the provided primitive variable to the result of the provided Input Action’s .ReadValue<int>() function.|
|**Get Input Action Enabled**|Set the provided boolean variable to whether or not the input action is enabled.|
|**Get Input Action Waiting**|Set the provided boolean variable to whether or not the input action is waiting for an input from the user.|
|**Get Input Action Started**|Set the provided boolean variable to whether or not the input action has just started getting an input this frame.|
|**Get Input Action Performed**|Set the provided boolean variable to whether or not the input action is being performed by the user this frame.|
|**Get Input Action Canceled**|Set the provided boolean variable to whether or not the input action has been canceled by the user this frame.|
|**Get Input Action Was Pressed This Frame**|Set the provided boolean variable to whether or not the provided input action was pressed this frame.|
|**Get Input Action Was Performed This Frame**|Set the provided boolean variable to whether or not the provided input action was performed this frame. |
|**Enable Input Action**|Enable the provided input action.|
|**Disable Input Action**|Disable the provided input action.|
|||