# Behavior Tools For Unity SensorToolkit 2 Integration: Nodes

A series of nodes that allow for pulsing the sensor, getting information about what a sensor has detected, and using context steering through sensorToolkit 2.

Categories
---
* [Nodes](#nodes)
    * [Detections](#detections)
    * [Raycast Data](#raycast-data)
    * [Steering](#steering)

## Nodes
All these nodes can be found in the category `Action/SensorToolkit`

|Name|Summary|
|---|---|
|**Pulse Sensor**|Manually call Pulse on the provided sensor to have it update what it has detected.|
|||

### Detections
All these nodes can be found in the category `Action/SensorToolkit/Detections`

|Name|Summary|
|---|---|
|**Get Detected**|Set the provided game object list to the list of all game objects detected by the provided sensor. By default this node fails if there are no detected objects however this can be changed in the inspector.|
|**Get Detected By Distance**|Set the provided game object list to the list of all game objects detected by the provided sensor sorted by their distance to the sensor. By default this node fails if there are no detected objects however this can be changed in the inspector.|
|**Get Detected By Distance To Location**|Set the provided game object list to the list of all game objects detected by the provided sensor sorted by their distance to the provided location. By default this node fails if there are no detected objects however this can be changed in the inspector.|
|**Get Nearest**|Set the provided game object variable to whichever object is the nearest to the provided sensor while also being detected by the sensor. By default this node fails if there are no detected objects however this can be changed in the inspector.|
|**Get Nearest To Location**|Sets the provided game object variable to whichever object is the nearest to the provided location while also being detected by the provided sensor. By default this node fails if there are no detected objects however this can be changed in the inspector.|
|**Get Signal Strength**|Sets the provided float variable to the strength of the signal of the provided game object to the provided sensor. Note that only the LOS and LOS 2D Sensor sets a signal strength other than 1. By default this node fails if the provided game object is not detected by the provided sensor however this can be changed in the inspector.|
|**Get Signal Bounds Center**|Sets the provided vector variable to the center of the bounds of the provided target game object’s associated signal as detected by the provided sensor. By default this node fails if the provided game object is not detected by the provided sensor however this can be changed in the inspector.|
|**Get Signal Bounds Size**|Sets the provided vector variable to the size of the bounds of the provided target game object’s associated signal as detected by the provided sensor. By default this node fails if the provided game object is not detected by the provided sensor however this can be changed in the inspector.|
|||

### Raycast Data
All these nodes can be found in the category `Action/SensorToolkit/Raycast Data`

|Name|Summary|
|---|---|
|**Get Ray Hit Point**|Sets the provided vector variable to the point at which a ray casting sensor (RaySensor, ArcSensor, or 2D equivalents) hits the provided target game object. By default this node fails if the provided game object is not hit by the provided sensor. This can be changed in the inspector. There is another option is the inspector to get the obstructing hit specifically if there is one.|
|**Get Ray Hit Normal**|Sets the provided vector variable to the normal on which a ray casting sensor (RaySensor, ArcSensor, or 2D equivalents) hits the provided target game object. By default this node fails if the provided game object is not hit by the provided sensor. This can be changed in the inspector. There is another option is the inspector to get the obstructing hit specifically if there is one.|
|**Get Ray Hit Distance**|Sets the provided float variable to the distance at which a ray casting sensor (RaySensor, ArcSensor, or 2D equivalents) hits the provided target game object. By default this node fails if the provided game object is not hit by the provided sensor. This can be changed in the inspector. There is another option is the inspector to get the obstructing hit specifically if there is one.|
|**Get Ray Hit Distance Fraction**|Sets the provided float variable to the distance fraction at which a ray casting sensor (RaySensor, ArcSensor, or 2D equivalents) hits the provided target game object. By default this node fails if the provided game object is not hit by the provided sensor. This can be changed in the inspector. There is another option is the inspector to get the obstructing hit specifically if there is one.|
|||

### Steering
All these nodes can be found in the category `Action/SensorToolkit/Steering`

|Name|Summary|
|---|---|
|**Set Sensor Seek Location**|Sets the provided steering sensor’s seek target to the provided location. With an option in the inspector for the distance it should try to be from the target (if set high enough it will essentially flee the location instead) by default it’s set to stop at the destination but this can be changed in the inspector.|
|**Set Sensor Seek Target**|Sets the provided steering sensor’s seek target to the provided transform target’s location. With an option in the inspector for the distance it should try to be from the target (if set high enough it will essentially flee the target instead) by default it’s set to stop at the destination but this can be changed in the inspector.|
|**Set Sensor Seek Direction**|Sets the provided steering sensors seek direction to go in the provided direction.|
|**Sensor Wander**|Puts the provided steering sensor into wander mode.|
|**Sensor Stop**|Puts the provided steering sensor into stop mode so it is no longer seeking anything.|
|**Get Sensor Steering Vector**|Sets the provided vector variable to the velocity vector the steering sensor determines it should move with.|
|||