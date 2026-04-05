# Behavior Tools For Unity Math Utility

The utility class used to simplify data validation and error checking within the Math node library.

## Methods

|Method|Summary|
|---|---|
|[IsPrimitiveType](#isprimitivetype)|Determines whether the provided object is a primitive numerical type (int, float, or double).|
|[IsVectorType](#isvectortype)|Determines whether the provided object is a Unity vector type (Vector2, Vector2Int, Vector3, Vector3Int, or Vector4).|
|[ReturnCorrectVectorType](#returncorrectvectortype)|Returns the appropriate vector type based on the provided variable and the given vector value.|
|[GetEightDirections](#geteightdirections)|Returns a list of eight normalized directions in a 2D space, representing cardinal and intercardinal points.|
|||


### IsPrimitiveType
---
**Declaration**

`public static bool IsPrimitiveType(object variable)`

**Parameters**

|Parameter|Description|
|---|---|
|variable|the object to check the type of.|

**Returns**

`bool` True if the object is a primitive numerical type; otherwise, false.

**Description**

Determines whether the provided object is a primitive numerical type (int, float, or double).

### IsVectorType
---
**Declaration**

`public static bool IsVectorType(object variable)`

**Parameters**

|Parameter|Description|
|---|---|
|variable|the object to check the type of.|

**Returns**

`bool` True if the object is a Unity vector type; otherwise, false.

**Description**

Determines whether the provided object is a Unity vector type (Vector2, Vector2Int, Vector3, Vector3Int, or Vector4).

### ReturnCorrectVectorType
---
**Declaration**

`public static object ReturnCorrectVectorType(object variable, Vector4 value)`

**Parameters**

|Parameter|Description|
|---|---|
|variable|The object used to determine the vector type to return.|
|value|The input value used to construct or cast the resultant vector.|

**Returns**

`object` An object representing the correctly cast or constructed vector type based on the type of the variable parameter.

**Description**

Returns the appropriate vector type based on the provided variable and the given vector value.

### GetEightDirections
---
**Declaration**

`public static List<Vector2> GetEightDirections()`


**Returns**

`List<Vector2>` A list of eight normalized 2D vectors corresponding to up, up-left, left, down-left, down, down-right, right, and up-right directions.

**Description**

Returns a list of eight normalized directions in a 2D space, representing cardinal and intercardinal points.