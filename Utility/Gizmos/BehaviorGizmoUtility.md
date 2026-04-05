# Behavior Tools For Unity BehaviorGizmoUtility

A static utility class for rendering some of the behavior gizmos. 

## Methods

|Method|Summary|
|---|---|
|[DrawWireCircle](#drawwirecircle)|Draws a wire circle centered at the specified position with the given radius and default orientation (drawn on the XY plane).|
|[DrawWireCircle](#drawwirecircle-1)|Draws a wire circle centered at the specified position with the specified radius, oriented using the forward and up vectors.|
|[DrawWireRectangle](#drawwirerectangle)|Draws a wire rectangle centered at the specified position with the given size and default orientation (drawn on the XY plane).|
|[DrawWireRectangle](#drawwirerectangle-1)|Draws a wire rectangle centered at the specified position with the given size, oriented using the forward and up vectors.|
|[DrawWireArc](#drawwirearc)|Draws a wire arc between two points around a given center with the specified radius and segments.|
|[DrawWireSemiCircleFromPoints](#drawwiresemicirclefrompoints)|Draws a wireframe semicircle using three specified points and a given segment count.|
|[DrawWireCapsule](#drawwirecapsule)|Draws a wireframe representation of a capsule shape at the specified position, radius, and height.|
|[DrawWireCapsule2D](#drawwirecapsule2d)|Draws a wireframe 2D capsule at the specified position with the given radius and height, and default orientation (drawn on the XY Plane).|
|[DrawWireCapsule2D](#drawwirecapsule2d-1)|Draws a 2D wireframe capsule at the given position, radius, and height, oriented using the specified forward and up vectors.|
|[DrawWireVisibility2D](#drawwirevisibility2d)|Draws a 2D wireframe visibility cone originating from the specified position, extending in the specified direction, with a given distance, alignment constraints (field of view), and normal|
|[DrawWireVisibility](#drawwirevisibility)|Draws a wire representation of a visibility cone or sphere at the specified position and direction. If the alignment goes negative (more than 90 degrees), the method will instead draw a sphere representing visibility and draw the excluded cone as the non-visible area.|
|||


### DrawWireCircle
---
**Declaration**

`public static void DrawWireCircle(Vector3 position, float radius, int segments = 32) `

**Parameters**

|Parameter|Description|
|---|---|
|position|The position of the circle.|
|radius|The radius of the circle.|
|segments|How many line segments are used to draw the circle, the more segments the more circular it will appear.|
|||

**Description**

Draws a wire circle centered at the specified position with the given radius and default orientation (drawn on the XY plane).


### DrawWireCircle
---
**Declaration**

`public static void DrawWireCircle(Vector3 position, float radius, Vector3 normal, Vector3 up, int segments = 32)`

**Parameters**

|Parameter|Description|
|---|---|
|position|The position of the circle.|
|radius|The radius of the circle.|
|normal|The direction the circle will be visible from.|
|up|The direction to calculate as the positive y-axis of the circle.|
|segments|How many line segments are used to draw the circle, the more segments the more circular it will appear.|
|||

**Description**

Draws a wire circle centered at the specified position with the specified radius, oriented using the forward and up vectors.

### DrawWireRectangle
---
**Declaration**

`public static void DrawWireRectangle(Vector3 position, Vector2 size) `

**Parameters**

|Parameter|Description|
|---|---|
|position|The position of the rectangle's center.|
|size|The size of the rectangle, defined by its width and height.|
|||

**Description**

Draws a wire rectangle centered at the specified position with the given size and default orientation (drawn on the XY plane).

### DrawWireRectangle
---
**Declaration**

`public static void DrawWireRectangle(Vector3 position, Vector2 size, Vector3 normal, Vector3 up)`

**Parameters**

|Parameter|Description|
|---|---|
|position|The position of the rectangle's center.|
|size|The width and height of the rectangle.|
|normal|The direction the rectangle will be visible from.|
|up|The direction used to calculate the positive y-axis of the rectangle.|
|||

**Description**

Draws a wire rectangle centered at the specified position with the given size, oriented using the forward and up vectors.

### DrawWireArc
---
**Declaration**

`public static void DrawWireArc(Vector3 point1, Vector3 point2, Vector3 center, Vector3 normal, float radius, int segments = 32)`

**Parameters**

|Parameter|Description|
|---|---|
|point1|The starting point of the arc.|
|point2|The ending point of the arc.|
|center|The center point around which the arc is drawn.|
|normal|The normal vector defining the plane in which the arc is drawn.|
|radius|The radius of the arc.|
|segments|The number of line segments used to draw the arc, the more segments, the smoother the arc will appear.|
|||

**Description**

Draws a wire arc between two points around a given center with the specified radius and segments.

### DrawWireSemiCircleFromPoints
---
**Declaration**

`public static void DrawWireSemiCircleFromPoints(Vector3 start, Vector3 mid, Vector3 end, int segments = 16)`

**Parameters**

|Parameter|Description|
|---|---|
|start|The starting point of the semicircle.|
|mid|The midpoint of the semicircle arc.|
|end|The ending point of the semicircle.|
|segments|The number of segments used to draw the semicircle. Defaults to 16.|
|||

**Description**

Draws a wireframe semicircle using three specified points and a given segment count.

### DrawWireCapsule
---
**Declaration**

`public static void DrawWireCapsule(Vector3 position, float radius, float height, int segments = 32)`

**Parameters**

|Parameter|Description|
|---|---|
|position|The center position of the capsule.|
|radius|The radius of the capsule.|
|height|The height of the capsule, including its cylindrical middle section and spherical ends.|
|segments|The number of segments used to draw the circular portions of the capsule. Defaults to 32.|
|||

**Description**

Draws a wireframe representation of a capsule shape at the specified position, radius, and height.

### DrawWireCapsule2D
---
**Declaration**

`DrawWireCapsule2D(Vector3 position, float radius, float height, int segments = 32)`

**Parameters**

|Parameter|Description|
|---|---|
|position|The center position of the capsule.|
|radius|The radius of the capsule.|
|height|The height of the capsule, including its rounded ends.|
|segments|The number of line segments used to draw the rounded ends; higher values result in smoother curves.|
|||

**Description**

Draws a wireframe 2D capsule at the specified position with the given radius and height, and default orientation (drawn on the XY Plane).

### DrawWireCapsule2D
---
**Declaration**

`DrawWireCapsule2D(Vector3 position, float radius, float height, int segments = 32)`

**Parameters**

|Parameter|Description|
|---|---|
|position|The central position of the capsule.|
|radius|The radius of the capsule.|
|height|The total height of the capsule, including the rounded ends and middle segment.|
|normal|The direction the capsule will be visible from.|
|up|The vector that determines the positive y-axis of the capsule.|
|segments|The number of line segments used to draw the rounded ends; higher values result in smoother curves.|
|||

**Description**

Draws a 2D wireframe capsule at the given position, radius, and height, oriented using the specified forward and up vectors.

### DrawWireVisibility2D
---
**Declaration**

`public static void DrawWireVisibility2D(Vector3 position, Vector3 direction, float distance, float minAlignment, Vector3 normal, int segments = 32)`

**Parameters**

|Parameter|Description|
|---|---|
|position|The origin position of the visibility cone.|
|direction|The direction in which the cone extends.|
|distance|The length of the cone measured from the origin.|
|minAlignment|The minimum alignment angle (dot product) defining the width of the cone.|
|normal|The direction the cone is visible from.|
|segments|The number of segments used to draw the arc forming the cone, affecting its smoothness.|
|||

**Description**

Draws a 2D wireframe visibility cone originating from the specified position, extending in the specified direction, with a given distance, alignment constraints (field of view), and normal.

### DrawWireVisibility
---
**Declaration**

`public static void DrawWireVisibility(Vector3 position, Vector3 direction, float distance, float minAlignment, int segments = 32)`

**Parameters**

|Parameter|Description|
|---|---|
|position|The starting position of the visibility marker.|
|direction|The direction the visibility cone is oriented towards.|
|distance|The distance or radius of the visibility area.|
|minAlignment|The minimum alignment value (dot product) that determines the cone's angle of visibility.|
|segments|The number of line segments used to draw arcs or circles, affecting the smoothness of the visualization.|
|||

**Description**

Draws a wire representation of a visibility cone or sphere at the specified position and direction. If the alignment goes negative (more than 90 degrees), the method will instead draw a sphere representing visibility and draw the excluded cone as the non-visible area.