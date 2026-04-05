# Behavior Tools For Unity: Demos/Find And Destroy/Scripts: Spawn Hiders

The script responsible for spawning hiders on the nav mesh where the hunter can get to them. It is attached to the "Hiders" game object in the inspector.

## Serialized Variables

The following variables are serialized and thus assignable in the inspector. 

|Variable|Type|Summary|
|---|---|---|
|**hiderPrefab**|GameObject|The prefab for the hider that is spawned in at random positions on the navmesh.|
|**minSpawnTime**|float|The minimum amount of time in seconds before the next hider is spawned.|
|**maxSpawnTime**|float|The maximum amount of time in seconds before the next hider is spawned.|
|**maxDistanceFromOrigin**|float|The maximum distance from the origin that it will try to spawn a hider.|
|**searchRadius**|float|The area around the initial random position that the nav mesh will look for a valid position to spawn on.|
|**continueSpawning**|bool|Wheter or not it should continue spawning, only really exists to give users the option to stop spawning hiders after a while if they want.|
||||

## Methods

|Method|Summary|
|---|---|
|[Start](#start)|The start method, runs once when the object is created, used to start the corountine that spawns hiders at random intervals.|
|[SpawnHidersCoroutine](#spawnhiderscoroutine)|The corountine that waits a random amount of time based on the serialized variables before spawning a hider.|
|[TrySpawnHider](#tryspawnhider)|The function that will actually try to spawn a hider at a random location, returns wheter it succeeded in spawning one or not, the SpawnHidersCorountine uses a while loop to call this function until it succeeds.|
|||

### Start
---
**Declaration**

`private void Start()`

**Description**

The start method, runs once when the object is created, used to start the corountine that spawns hiders at random intervals.

### SpawnHidersCoroutine
---
**Declaration**

`private IEnumerator SpawnHidersCoroutine()`

**Returns**

`IEnumerator` to allow the function to be run as a corountine, and implement the behavior of waiting for a random amount of time. 

**Description**

The corountine that waits a random amount of time based on the serialized variables before spawning a hider.

### TrySpawnHider
---
**Declaration**

`private bool TrySpawnHider()`

**Returns**

`bool` true if it succeeded at spawning a hider, false if it failed (due to the randomly generated position not having a valid point on the nav mesh for the hider to appear). 

**Description**

The function that will actually try to spawn a hider at a random location, returns wheter it succeeded in spawning one or not, the SpawnHidersCorountine uses a while loop to call this function until it succeeds.