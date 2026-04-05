# Behavior Tools For Unity Input Conditions

A series of conditions that allow you to vary the behavior of your agents and control the flow of the graph using the new input system.

**Note:** your action map has to be initialized at runtime for any of the input conditions to work, the easiest way to do this is to add a player input component to your agent and assign the action map you're using even if you don't use the component for anything else. 

### Conditions
---
All of these conditions can be found in the "Input Conditions" category.

|Name|Summary|
|---|---|
|**Input Action Enabled**|The condition is true if the provided input action is enabled.|
|**Input Action Waiting**|The condition is true if the provided input action is waiting for an input from the user.|
|**Input Action Started**|The condition is true if the provided input action has just started getting an input this frame.|
|**Input Action Performed**|The condition is true if the provided input action is being performed by the user in this frame.|
|**Input Action Canceled**|The condition is true if the provided input action has been canceled by the user this frame.|
|**Input Action Was Pressed This Frame**|The condition is true if the provided input action has been pressed this frame.|
|**Input Action Was Performed This Frame**|The condition is true if the provided input action was performed this frame.|
|||