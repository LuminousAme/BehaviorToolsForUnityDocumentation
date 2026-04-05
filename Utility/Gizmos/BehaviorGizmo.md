# Behavior Tools For Unity BehaviorGizmo

An abstract base class for all the gizmos that automatically sync variables with a behavior agent’s blackboard, this class automatically handles the syncing of all SyncedBlackboard variables in its subclasses using reflection. 

## Public Variables

|Variable|Type|Summary|
|---|---|---|
|**agent**|BehaviorGraphAgent|The agent whose blackboard the gizmo should synchronize with|
|**color**|Color|The color of the gizmo|
|**drawOnSelectedOnly**|bool|whether the gizmo should only be drawn when the object is selected (true), or always (false)|
|**syncWhileGameRunning**|bool|whether the gizmo should sync while the game is running|
||||

## Abstract Methods

|Method|Summary|
|---|---|
|[DrawGizmo](#drawgizmo)|Draws the gizmo, implemented in derived classes.|
|||

## Protected Methods

|Method|Summary|
|---|---|
|[OnDrawGizmos](#ondrawgizmos)|Automatically invoked by Unity to draw gizmos in the scene view regardless of whether the object is selected. Ensures the gizmo is drawn only if drawOnSelectedOnly is false.|
|[OnDrawGizmosSelected](#ondrawgizmosselected)|Called by Unity when the object is selected in the scene view, draws the gizmo if the object is selected.|
|[OnValidate](#onvalidate)|Called by Unity when the script is loaded or a value is changed in the inspector. Synchronizes all fields of type 'BlackboardSyncObject' with the equivalent variables in the assigned agent.|
|[Update](#update)|Called by Unity each time the editor updates. Synchronizes the values from the agent's blackboard into the synchronized fields in the subclass.|
|||


### DrawGizmo
---
**Declaration**

`protected abstract void DrawGizmo()`

**Description**

Draws the gizmo, implemented in derived classes.

### OnDrawGizmos
---
**Declaration**

`protected void OnDrawGizmos()`

**Description**

Automatically invoked by Unity to draw gizmos in the scene view regardless of whether the object is selected. Ensures the gizmo is drawn only if drawOnSelectedOnly is false.

### OnDrawGizmosSelected
---
**Declaration**

`protected void OnDrawGizmosSelected()`

**Description**

Called by Unity when the object is selected in the scene view, draws the gizmo if the object is selected.

### OnValidate
---
**Declaration**

`protected void OnValidate()`

**Description**

Called by Unity when the script is loaded or a value is changed in the inspector. Synchronizes all fields of type 'BlackboardSyncObject' with the equivalent variables in the assigned agent.

### Update
---
**Declaration**

`protected void Update()`

**Description**

Called by Unity each time the editor updates. Synchronizes the values from the agent's blackboard into the synchronized fields in the subclass.