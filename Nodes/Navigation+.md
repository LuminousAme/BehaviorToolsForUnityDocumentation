# Behavior Tools For Unity Navigation+ Nodes

A series of nodes that allow for agents to navigate through both 2D and 3D scenes.

**Note**: Unity provides it's own navigation nodes through the behaviour graph the documentation for which you can see [here](https://docs.unity3d.com/Packages/com.unity.behavior@1.0/manual/node-types.html) however unity's own navigation nodes do not handle movement on any-axis other than XZ. Do not dynamically update the speed on the navMeshAgent if you have a blackboard variable that is changing from another script, nor any way to just get a desired velocity (to use in for example context steering) 

The Navigation+ nodes from behavior tools for Unity aims to provide alternate nodes for navigation that solve for those additional use cases, in addition to adding new navigation options like context steering. 

Categories
---
* [Navigation+](#navgiation)

## Navgiation+ 
The following nodes can all be found in `Action/Navigation+` and aim to provide alternatives to the nodes found in `Action/Navigation` that are suitable for more use cases than the original navigation nodes allow.

|Name|Summary|
|---|---|
|**Navigate+ To Location**|Navigates agent to the specified location using NavMeshAgent if one is present on the agent gameobject or its children. Options are available in the inspector to instead only receive a desired direction from this node or to change the navigation mode.|
|**Navigate+ To Target**|Navigates agent to the location of the specified target using NavMeshAgent if one is present on the agent gameobject or its children. Options are available in the inspector to instead only receive a desired direction from this node or to change the navigation mode.|
|**Patrol+**|Navigates agent between a series of specified waypoints, going from one waypoint to another using NavMeshAgent if one is present on the agent gameObject or its children. Options are available in the inspector to instead only receive a desired direction from this node or to change the navigation mode.|
|||

## Context Steering
The following nodes can all be found in `Action/Navigation+/Context Steering`

|Name|Summary|
|---|---|
|**Get Danger List**|Set the provided float list of size 8 to the scaled danger values around the agent using the provided obstacles list.|
|**Get Interest List**|Set the provided float list of size 8 to the scaled interest values around the agent using the provided desired direction vector.|
|**Get Wander Interest List**|Set the provided float list of size 8 to the scaled interest values around the agent using wander logic with a random desired direction with an angle that varies over time using open simplex noise and a home position it seeks if it gets too far like the wander steering behavior node.|
|**Context Steering Solver**|Applies the size 8 float interest and danger lists to actually move the agent towards the desired direction while avoiding any danger or obstacles.|
|||