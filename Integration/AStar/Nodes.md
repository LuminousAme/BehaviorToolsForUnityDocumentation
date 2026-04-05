# Behavior Tools For Unity A* Pathfinding Project Integration: Nodes

A series of nodes that allow for agents to navigate through both 2D and 3D scenes using the A* Pathfinding Project. These nodes also integrate well with the Steering Behavior and Context Steering Subsections of Navigation+.

### Nodes
---
All these nodes can be found in the `Action/A*` category. 

|Name|Summary|
|---|---|
|**A\* Navigate To Location**|Navigates agent to the specified location using an AIPath, AILerp, or RichAI component if one is present on the agent game object or its children. Options are available in the inspector to instead only receive a desired direction from this node or to change the navigation mode.|
|**A\* Navigate To Target**|Navigates agent to the location of the specified target using an AIPath, AILerp, or RichAI component if one is present on the agent game object or its children. Options are available in the inspector to instead only receive a desired direction from this node or to change the navigation mode.|
|**A\* Patrol**|Navigates agent between a series of specified waypoints, going from one waypoint to another using an AIPath, AILerp, or RichAI component if one is present on the agent game object or its children. Options are available in the inspector to instead only receive a desired direction from this node or to change the navigation mode.|
|||