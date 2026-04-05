# Behavior Tools For Unity A* Pathfinding Project Integration: AStarNavBase

An abstract node action class used as a parent for the 3 A* nodes.

## Blackboard Variables
All these variables are blackboard variables assignable in the behavior graph inspector and/or node story.

|Variable|Type|Summary|
|---|---|---|
|**agent**|GameObject|The agent to move.|
|**navigationMode**|Enum (XZ,XY,YZ,AllAxes)|The navigation mode to use when calculating the distance and for navigation on agents without a IAstarAI component.|
|**speed**|float|The target speed for the agent to move at.|
|**distanceThreshold**|float|How close the agent must be to the target location before it stops.|
|**animatorSpeedParam**|string|The parameter name of the animator to set the speed of the agent.|
|**slowDownDistance**|float|The distance the agent must be from the target location before it slows down, only used on agents without a IAstarAI component.|
|**desiredVelocity**|Vector3|[Out Value] The desired velocity A* wishes to apply to the agent.|
|**applyMotion**|bool|Whether to apply the calculated movement to the agent.|
|**applyRotation**|bool|Whether to apply a rotation to the agent towards where it is moving.|
||||

## Protected Variables

|Variable|Type|Summary|
|---|---|---|
|**_aStarPathMover**|IAstarAI|The A* movement interface (could be AIPath, RichAI, or AILerp) component that is associated with the provided agent game object, automatically assigned in the SetupAStarMover function.|
|**_animator**|Animator|The animator component associated with the provided agent game object, not set in this class, ensure it is set inside an override of the Initialize function.|
|**_currentSpeed**|float|The current speed of the agent used to set a float in the agent's animation, automatically set by various functions in this class.|
|**_originalStoppingDistance**|float|Utility variable used to automatically update the state of the A* Path Mover to it's original data when this node has finished with it.|
|**_originalSpeed**|float|Utility variable used to automatically update the state of the A* Path Mover to it's original data when this node has finished with it.|
||||


## Abstract Methods

These methods must be implemented by any child classes of this node. 

|Method|Summary|
|---|---|
|[Initialize](#initialize)|Initializes the necessary components and state for the action.|
|||

## Methods

Does not include private methods. 

|Method|Summary|
|---|---|
|[GetDistance](#GetDistance)|Calculates the distance between the agent's position and the target position, taking into account the specified navigation mode.|
|[UpdateAnimatorSpeed](#updateanimatorspeed)|Updates the speed parameter of the animator based on the current or given speed value.|
|[SimpleMoveTowardsLocation](#simplemovetowardslocation)|Moves the agent towards the target location using it's transform.|
|[UpdateAstarMover](#updateastarmover)|Updates the AStarMover with the latest configuration and state, including motion, rotation, and optionally a new target position.|
|[SetupAStarMover](#setupastarmover)|Configures the AStarMover component of the agent.|
|[OnDeserialize](#ondeserialize)|Handles the deserialization process for the action, ensuring all necessary components are properly retrieved and restored to their original states.|
|OnEnd|Executes the logic needed to clean up resources, reset states, and finalize the action when it has completed or is terminated.|
|||

### Initialize
---
**Declaration**

`protected abstract Status Initialize();`

**Returns**

`Status` the status of the node, such as success, failure, or running

**Description**

Initializes the necessary components and state for the action.

### GetDistance
---
**Declaration**

`protected float GetDistance(Vector3 agentPosition, Vector3 targetPosition)`

**Parameters**

|Parameter|Description|
|---|---|
|agentPosition|The vector3 position of the agent.|
|targetPosition|The vector3 position the agent is navigating to.|

**Returns**

`float` Returns the calculated distance based on the navigation mode and positions provided.

**Description**

Calculates the distance between the agent's position and the target position, taking into account the specified navigation mode.

### UpdateAnimatorSpeed
---
**Declaration**

`protected bool UpdateAnimatorSpeed(float minSpeedThreshold = 0.1f, float explicitSpeed = -1f)`

**Parameters**

|Parameter|Description|
|---|---|
|minSpeedThreshold|The minimum speed threshold below which the speed in the animator is set to zero.|
|explicitSpeed|An optional explicitly provided speed value to be set in the animator. If not provided, speed is determined automatically.|

**Returns**

`bool` Returns true if the animator speed parameter was successfully updated; otherwise, false.

**Description**

Updates the speed parameter of the animator based on the current or given speed value.

### SimpleMoveTowardsLocation
---
**Declaration**

`protected Vector3 SimpleMoveTowardsLocation(Vector3 targetLocation, float distance, float minSpeedRatio = 0.1f)`

**Parameters**

|Parameter|Description|
|---|---|
|targetLocation|The target position towards which the agent should move.|
|distance|The current distance between the agent and the target location.|
|minSpeedRatio|The minimum speed ratio to apply when slowing down the agent as it approaches the target.|

**Returns**

`Vector3` The desired speed the agent wishes to travel at.

**Description**

Moves the agent towards the target location using it's transform.

### UpdateAstarMover
---
**Declaration**

`protected Vector3 UpdateAstarMover(bool updateTarget = false, Vector3 newTarget = new Vector3())`

**Parameters**

|Parameter|Description|
|---|---|
|updateTarget|Indicates whether to update the agent's destination to a new target position.|
|distance|The current distance between the agent and the target location.|
|minSpeedRatio|Specifies the new target position for the AStarMover if updating the destination is required.|

**Returns**

`Vector3` The desired speed the agent wishes to travel at.

**Description**

Updates the AStarMover with the latest configuration and state, including motion, rotation, and optionally a new target position.

### SetupAStarMover
---
**Declaration**

`protected void SetupAStarMover(Vector3 targetPosition)`

**Parameters**

|Parameter|Description|
|---|---|
|targetPosition|The target position for the AStarMover to navigate towards.|

**Description**

Configures the AStarMover component of the agent.

### OnDeserialize
---
**Declaration**

`protected override void OnDeserialize()`

**Description**

Handles the deserialization process for the action, ensuring all necessary components are properly retrieved and restored to their original states.

### OnEnd
---
**Declaration**

`protected override void OnEnd()`

**Description**

Executes the logic needed to clean up resources, reset states, and finalize the action when it has completed or is terminated.