# Behavior Tools For Unity Math Nodes

A series of nodes that perform a variety of mathematical operations. 

Categories
---
* [Primitive](#primitive)
    * [Basic](#basic)
    * [Exponential](#exponential)
    * [Interpolation](#interpolation)
    * [Other](#other)
    * [Round](#rounding)
    * [Trigonometry](#trigonometry)
* [Vector](#vector)
    * [Basic](#basic-1)
    * [Components](#components)
    * [Length](#length)
    * [Interpolation](#interpolation-1)
    * [Other](#other-1)


## Primitive

The nodes for math operations using primitive data types (int, float, and double). 

**Note:** While many of these nodes work for ints and doubles they are cast to floats in the process.

### ***Basic***
---
All these nodes can be found in the category `Action/Math/Primitive/Basic`

|Name|Summary|
|---|---|
|**Add**|Sets the provided variable to the result of adding the two provided values together.|
|**Divide**|Sets the provided variable to the result of dividing the first provided value by the second.|
|**Multiply**|Sets the provided variable to the result of multiplying the two provided values together.|
|**Subtract**|Sets the provided variable to the result of subtracting the second provided value from the first.|
|||

### ***Exponential***
---
All these nodes can be found in the category `Action/Math/Primitive/Exponential`

|Name|Summary|
|---|---|
|**Exponential**|Sets the provided variable to the result of e to the power of the provided value.|
|**Ln**|Sets the provided variable to the result of the natural logarithm (Base e) of the provided value.|
|**Log**|Sets the provided variable to the result of the logarithm of the second provided value with a base of the first.|
|**Log10**|Sets the provided variable to the result of the base-10 logarithm of the provided value.|
|**Power**|Sets the provided variable to the result of the first value to the power of the second.|
|**Square Root**|Sets the provided variable to the square root of the provided value.|
|||

### ***Interpolation***
---
All these nodes can be found in the category `Action/Math/Primitive/Interpolation`

|Name|Summary|
|---|---|
|**Inverse Lerp**|Sets the provided variable to decimal form percentage between the first and second provided values where you can find the third.|
|**Lerp**|Sets the provided variable to the result of linear interpolation between the first and second provided value by a factor of the third.|
|**Lerp Angle**|Sets the provided variable to the result of linear interpolation finding the shortest path between the first and second provided angle values (in degrees) by a factor of the third.|
|**Smooth Damp**|Sets the provided variable based on the smooth damp algorithm that gradually moves the current value towards the target.|
|**Smooth Damp Angle**|Sets the provided variable based on the smooth damp algorithm that gradually moves the current angle towards the target angle.|
|**Smooth Step**|Sets the provided variable to the result of smooth step interpolation between the first and second provided value by a factor of the third.|
|**Remap Range**|Sets the provided variable to the result of remapping the provided variable from the range defined by the provided old min and max to the range defined by the provided new min and max.|
|||

### ***Other***
---
All these nodes can be found in the category `Action/Math/Primitive/Other`

|Name|Summary|
|---|---|
|**Absolute Value**|Sets the provided variable to the absolute value of the provided value.|
|**Clamp**|Clamps the provided variable within the two provided values.|
|**Delta Angle**|Sets the provided variable to the shortest difference between the two provided angle values (in degrees).|
|**Max**|Sets the provided variable to the maximum between the two provided values.|
|**Min**|Sets the provided variable to the minimum between the two provided values.|
|**Modulo**|Sets the provided variable to the remainder of the first provided value divided by the second.|
|**Negate**|Sets the provided variable to the inverse of itself.|
|**Perlin Noise**|Sets the provided variable to Perlin noise with the provided values as inputs.|
|**Perlin Noise 1D**|Sets the provided variable to Perlin noise with the provided value as its input.|
|**Reciprocal**|Sets the provided variable to the result of 1 divided by the provided value.|
|**Sign**|Sets the provided variable to the sign of the provided value.|
|||

### ***Rounding***
---
All these nodes can be found in the category `Action/Math/Primitive/Rounding`

|Name|Summary|
|---|---|
|**Ceil**|Sets the provided variable to the provided value rounded up to the nearest whole number.|
|**Floor**|Sets the provided variable to the provided value rounded down to the nearest whole number.|
|**Round**|Sets the provided variable to the provided value rounded to the nearest whole number.|
|||

### ***Trigonometry***
---
All these nodes can be found in the category `Action/Math/Primitive/Trigonometry`

|Name|Summary|
|---|---|
|**ACosine**|Sets the provided variable to the arc cosine of the provided value.|
|**ASine**|Sets the provided variable to the arc sine of the provided value.|
|**ATangent2**|Sets the provided variable to the arc tangent with the first provided value of y or opposite and the second provided value of x or adjacent.|
|**ATangent**|Sets the provided variable to the arc tangent of the provided value.|
|**Cosine**|Sets the provided variable to the cosine of the provided value.|
|**Deg2Rad**|Sets the provided variable to the provided value converted from degrees to radians.|
|**Rad2Deg**|Sets the provided variable to the value converted from radians to degrees.|
|**Sine**|Sets the provided variable to the sine of the provided value.|
|**Tangent**|Sets the provided variable to the tangent of the provided value.|
|||

## Vector

The nodes for math operations using vector types (Vector2, Vector3, and Vector4). 

**Note:** Most of the nodes have the data cast up to Vector4, however a handful such as SmoothDamp don't exist for vector4 and are cast to vector3 instead. 

### ***Basic***
---
All these nodes can be found in the category `Action/Math/Vector/Basic`

|Name|Summary|
|---|---|
|**Add**|Sets the provided variable to the result of adding the two provided values together.|
|**Divide**|Sets the provided variable to the result of dividing the first provided value by the second.|
|**Multiply**|Sets the provided variable to the result of multiplying the two provided values together.|
|**Subtract**|Sets the provided variable to the result of subtracting the second provided value from the first.|
|||

### ***Components***

|Name|Summary|
|---|---|
|**Get X Value**|Sets the provided variable to the x of the provided vector value.|
|**Get Y Value**|Sets the provided variable to the y of the provided vector value.|
|**Get Z Value**|Sets the provided variable to the z of the provided vector value.|
|**Get W Value**|Sets the provided variable to the w of the provided vector value.|
|**Set X Value**|Sets the provided vector variable’s x component to the provided value.|
|**Set Y Value**|Sets the provided vector variable’s y component to the provided value.|
|**Set Z Value**|Sets the provided vector variable’s z component to the provided value.|
|**Set W Value**|Sets the provided vector variable’s w component to the provided value.|
|||

### ***Length***
---
All these nodes can be found in the category `Action/Math/Vector/Length`

|Name|Summary|
|---|---|
|**Clamp Length**|Clamps the provided vector variable’s length to the provided value.|
|**Length**|Sets the provided variable to the length of the provided value.|
|**Normalize**|Sets the provided vector variable to the normalized form of itself.|
|**Normalized**|Sets the provided vector variable to the normalized form of the provided value.|
|**Set Length**|Sets the provided vector variable’s length to the provided value.|
|||

### ***Interpolation***
---
All these nodes can be found in the category `Action/Math/Vector/Interpolation`

|Name|Summary|
|---|---|
|**Lerp**|Sets the provided variable to the result of linear interpolation between the first and second provided value by a factor of the third.|
|**Smooth Damp**|Sets the provided variable based on the smooth damp algorithm that gradually moves the current value towards the target.|
|**Smooth Step**|Sets the provided variable to the result of smooth step interpolation between the first and second provided value by a factor of the third.|
|||

### ***Other***
---
All these nodes can be found in the category `Action/Math/Vector/Other`

|Name|Summary|
|---|---|
|**Get Vector Angle**|Sets the provided variable to the unsigned angle (in degrees) between the two provided vector values.|
|**Negate**|Sets the provided vector variable to the inverse of itself.|
|**Get Vector Signed Angle**|Sets the provided variable to the signed (shortest distance) angle (in degrees) between the two provided vector values around the provided axis vector.|
|**Dot**|Sets the provided variable to the dot product of the two provided vector values.|
|**Rotate Vector 2D**|Sets the provided variable to the provided 2D vector rotated by the provided angle around the Z axis.|
|**Rotate Vector 3D**|Sets the provided variable to the provided 3D vector rotated by the provided Euler angles.|
|||