# Behavior Tools For Unity A* Pathfinding Project Integration

This is the documentation for the Behavior Tools For Unity Integration with the A* Pathfinding Project: [Website Link](https://arongranberg.com/astar/), or [Asset Store Link For Pro Version](https://assetstore.unity.com/packages/tools/behavior-ai/a-pathfinding-project-pro-87744). 

This integration is meant to provide nodes which act as variants of the 3 main Navigation+ nodes that use the A* Pathing Project instead of Unity’s built in NavMeshs to offer both full 2D pathfinding support as well as the other improved features of the A* Pathfinding Project (both Free and Pro versions) for both 2 and 3D games. 

The one major note for this is that as Behavior Graph does **not** run on the Unity ECS it cannot directly integrate with the Follower Entity component that the A* Pathfinding project recommends in its getting started guide. Instead you must use one of the following with your agent: [AIPath](https://arongranberg.com/astar/docs/aipath.html), [AILerp](https://arongranberg.com/astar/docs/ailerp.html), or [RichAI](https://arongranberg.com/astar/docs/richai.html), all of which additionally require a [Seeker](https://arongranberg.com/astar/docs/seeker.html) to be attached alongside them, though it isn’t a problem if these pathfinding components are on a child object of the agent.

## Nodes 

The nodes of this integration allow for agents to navigate through both 2D and 3D scenes using the A* Pathfinding Project. These nodes also integrate well with the Steering Behavior and Context Steering Subsections of Navigation+. 

[Click here to read more about these nodes.](Astar/Nodes.md)

## Utility

This integration contains one utility class [AStarNavBase:](Astar/Utility/AStarNavBase.md) an abstract node action class used as a parent for the 3 A* navigation nodes. 