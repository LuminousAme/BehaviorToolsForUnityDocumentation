# Behavior Tools For Unity OpenSimplexNoise

A simple static class to get open simplex noise values, with options to set the seed and frequency of the noise, it also lazily initializes the noise generator so it won’t take up space in memory if it isn’t used.  

## Methods
**Note:** Private methods and variables not included in this documentation.

|Method|Summary|
|---|---|
|[GetNoise](#getnoise)|Generates 2D OpenSimplex noise at the specified position using the current noise settings.|
|[SetSeed](#setseed)|Sets the seed value for generating OpenSimplex noise.|
|[SetFrequency](#setfrequency)|Sets the frequency used for generating OpenSimplex noise.|
|||


### GetNoise
---
**Declaration**

`public static float GetNoise(Vector2 position)`

**Parameters**

|Parameter|Type|Description|
|---|---|---|
|position|Vector2|The 2D position for which the noise value will be generated.|

**Returns**

`float` The generated noise value, bounded between -1 and 1.

**Description**

Generates 2D OpenSimplex noise at the specified position using the current noise settings.

### SetSeed
---
**Declaration**

`public static void SetSeed(int seed)`

**Parameters**

|Parameter|Type|Description|
|---|---|---|
|seed|int|The seed value to initialize the noise generator.|

**Description**

Sets the seed value for generating OpenSimplex noise.

### SetFrequency
---
**Declaration**

`public static void SetFrequency(float frequency)`

**Parameters**

|Parameter|Type|Description|
|---|---|---|
|frequency|float|The frequency value to be set for the noise generator.|

**Description**

Sets the frequency used for generating OpenSimplex noise.