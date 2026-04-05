# Behavior Tools For Unity SteeringBehaviorAction

An abstract node action class used as a parent for the steering behavior nodes.

## Blackboard Variables
All these variables are blackboard variables assignable in the behavior graph inspector and/or node story.

|Variable|Type|Summary|
|---|---|---|
|**variable**|object(Vector type)|[out value] The variable to store the steering in.|
|**agent**|GameObject|The agent to steer.|
|**existingVelocityMode**|enum(Rigidbody, Rigidbody2D, NavMeshAgent, Manual)|How to get the agent's current velocity.|
|**velocity**|Vector3|The agent's current velocity, used if Existing Velocity Mode is Manual Velocity or the agent is missing the component to extract the velocity from.|
|**speed**|float|The speed for the desired direction.|
|**addToVariable**|bool|Whether to add the steering to the variable or overwrite it.|
||||

## Methods

|Method|Summary|
|---|---|
|[SetSteering](#setsteering)|Sets the steering vector and updates the associated variable with the resulting value. The method can either add the calculated steering to the existing value or overwrite it, depending on the value of the addToVariable property.|
|[GetExistingVelocity](#getexistingvelocity)|Retrieves the existing velocity of an agent based on the specified mode. The velocity can be obtained from a Rigidbody, Rigidbody2D, NavMeshAgent, or manually provided velocity value.|
|||

### SetSteering
---
**Declaration**

`protected void SetSteering(Vector3 steering)`

**Parameters**

|Parameter|Description|
|---|---|
|steering|The steering value to be modified or set in the variable.|

**Description**

Sets the steering vector and updates the associated variable with the resulting value. The method can either add the calculated steering to the existing value or overwrite it, depending on the value of the addToVariable property.

### GetExistingVelocity
---
**Declaration**

`protected Vector3 GetExistingVelocity()`

**Returns**

`Vector3` Returns the current velocity of the agent determined by the selected mode or the manually assigned velocity if the required component is not present.

**Description**

Retrieves the existing velocity of an agent based on the specified mode. The velocity can be obtained from a Rigidbody, Rigidbody2D, NavMeshAgent, or manually provided velocity value.