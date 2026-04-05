# Behavior Tools For Unity Scene Nodes

A series of nodes used to load, unload, or otherwise affect the loaded scenes.

**Note**: Many of the nodes in the Action/Scene category are acutally provided by Unity directly through the behavior package. This documentation only includes the nodes that Behavior Tools for Unity adds to the Scene category. To see the nodes that came with Unity's Behavior package itself see unity's own documentation: https://docs.unity3d.com/Packages/com.unity.behavior@1.0/manual/node-types.html.

### Nodes
---
All these nodes can be found in the `Action/Scene` category. 

|Name|Summary|
|---|---|
|**Load Scene By Index**|Loads the scene associated with the provided build index.|
|**Unload Scene By Index**|Unloads the scene associated with the provided build index.|
|**Get Is Scene Loaded**|Sets the provided boolean variable to whether the scene specified by the provided string name is loaded.|
|**Get Is Scene Loaded By Index**|Sets the provided boolean variable to whether the scene specified by the provided build index is loaded.|
|**Unload Active Scene**|Unloads whichever scene unity’s scene manager considers the active scene.|
|**Reload Current Scene**|Forcibly reloads the currently active scene.|
|**Reload Scene**|Forcibly reloads the specified scene.|
|**Reload Scene By Index**|Forcibly reloads the specified scene by build index.|
|||