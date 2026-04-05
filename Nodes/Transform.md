# Behavior Tools For Unity Transform Nodes

A series of nodes that allow you to access information from a game object's transform component.

**Note**: Many of the nodes in the Action/Transform category are acutally provided by Unity directly through the behavior package. This documentation only includes the nodes that Behavior Tools for Unity adds to the transform category. To see the nodes that came with Unity's Behavior package itself see unity's own documentation: https://docs.unity3d.com/Packages/com.unity.behavior@1.0/manual/node-types.html.

### Nodes
---
All these nodes can be found in the `Action/Transform` category. 

|Name|Summary|
|---|---|
|**Get Position**|Sets the provided vector variable to the position of the provided transform.|
|**Get Rotation**|Sets the provided vector variable to the Euler angles (in degrees) of the provided transform.|
|**Get Scale**|Sets the provided vector variable to the scale of the provided transform. Defaults to local scale but this can be changed in the inspector.|
|**Get Forward**|Sets the provided vector variable to the forward vector of the provided transform.|
|**Get Right**|Sets the provided vector variable to the right vector of the provided transform.|
|**Get Up**|Sets the provided vector to the up vector of the provided transform.|
|**Distance**|Sets the provided variable to the distance between the two provided transforms in world space.|
|**Look At Location**|Rotates the provided agent to look at the provided world space position.|
|**Set Parent**|Set the provided transform’s parent to the provided parent transform. |
|||