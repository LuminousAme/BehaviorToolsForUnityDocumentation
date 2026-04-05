# Behavior Tools For Unity SyncedBlackbaordVariable

A generic class used for specific values that are synchronized between gizmos and behavior graph blackboards, inherits from BlackboardSyncObject. 

## Public Variables

|Variable|Type|Summary|
|---|---|---|
|**value**|T|Represents the value of a synchronized blackboard variable. This variable holds data of a generic type and is used in conjunction with a behavior graph to dynamically share information between gizmos and the behavior graph.|
||||

## Methods

|Method|Summary|
|---|---|
|[Sync](#sync)|Synchronizes the value of the blackboard variable with the agent's behavior graph.|
|[ReverseSync](#reversesync)|Synchronizes in the reverse direction, updating the value in the subclass with the value in the blackboard using reflection to extract the correct overridden value if there is one, or the default value if there isn't.|
|||


### Sync
---
**Declaration**

`public abstract void Sync(BehaviorGraphAgent agent)`

**Parameters**

|Parameter|Description|
|---|---|
|agent|The BehaviorGraphAgent instance to synchronize with. If the agent is null or syncing is disabled, the method does nothing.|
|||

**Description**

Synchronizes the value of the blackboard variable with the agent's behavior graph.

### Sync
---
**Declaration**

`public abstract void Sync(BehaviorGraphAgent agent)`

**Parameters**

|Parameter|Description|
|---|---|
|agent|The BehaviorGraphAgent instance to synchronize with. If the agent is null or syncing is disabled, the method does nothing.|
|||

**Description**

Synchronizes the value of the blackboard variable with the agent's behavior graph.

### ReverseSync
---
**Declaration**

`public void ReverseSync(BehaviorGraphAgent agent)`

**Parameters**

|Parameter|Description|
|---|---|
|agent|The agent to extract the value from.|
|||

**Description**

Synchronizes in the reverse direction, updating the value in the subclass with the value in the blackboard using reflection to extract the correct overridden value if there is one, or the default value if there isn't.