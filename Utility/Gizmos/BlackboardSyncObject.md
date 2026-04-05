# Behavior Tools For Unity BlackboardSyncObject

An abstract base class used to automatically synchronize the values in gizmos and the blackboard for the behavior agent associated with the gizmo. 

## Public Variables

|Variable|Type|Summary|
|---|---|---|
|**shouldSync**|bool|A flag indicating whether the blackboard variable should synchronize with the behavior graph. When set to true, whenever the variable's value is changed, the agent's blackboard will be updated. If set to false, synchronization is disabled.|
|**variableName**|string|Stores the name of the blackboard variable to synchronize with an agent's behavior graph. This name should match the name of the variable in the blackboard.|
||||

## Abstract Methods

|Method|Summary|
|---|---|
|[Sync](#sync)|Synchronizes the value of a blackboard variable with the agent's behavior graph.|
|[ReverseSync](#reversesync)|Synchronizes in the reverse direction, updating the value in the subclass with the value in the blackboard.|
|||


### Sync
---
**Declaration**

`public abstract void Sync(BehaviorGraphAgent agent)`

**Parameters**

|Parameter|Description|
|---|---|
|agent|The instance of the BehaviorGraphAgent that represents the behavior graph with which the blackboard variable should sync. If the agent is null or syncing is disabled, the method will not perform any operations.|
|||

**Description**

Synchronizes the value of a blackboard variable with the agent's behavior graph.

### ReverseSync
---
**Declaration**

`public abstract void ReverseSync(BehaviorGraphAgent agent)`

**Parameters**

|Parameter|Description|
|---|---|
|agent|The agent to extract the value from.|
|||

**Description**

Synchronizes in the reverse direction, updating the value in the subclass with the value in the blackboard.