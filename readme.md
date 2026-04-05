# Behavior Tools For Unity Documentation

![Behavior Tools For Unity Logo](Resources/BehaviorToolsLogo.png)

## What is Behavior Tools For Unity?

Behavior Tools for Unity is a collection of ready-to-use visual scripting nodes for designing and running all the logic your game's NPC, enemies and other behavior AI needs using behavior trees. It features full support for 2D and 3D games. 

It is built on top of the free-to-use [Behavior package](https://docs.unity3d.com/Packages/com.unity.behavior@1.0/manual/index.html) available in Unity 6 but expands upon it considerably with 200 new action nodes (not including integrations with other Asset Store Tools, or any of the 40+ action nodes that already come with the unity Behavior package) from things as simple as basic math operations to things as complex as context steering, detecting other objects in the scene (such as the player or obstacles), and more as well as a variety of other tools to simplify developing your NPC behaviors. 

Focus on deciding how your NPCs think and designing behavior graphs, starting as high level or getting as granular as you like and trust that Behavior Tools has nodes and actions prepared for you! 

## How to Install

1. Using Unity 6000.0.67f or higher create a new project, using the 3D Universal Render Pipeline template. 

2. Open the Packpage manager (Window->Package Manager from the top bar of the Unity Editor) and on the left side select "Unity Registry". 

3. Search or scroll through and find the Behavior Package, click on it in the list, and then the button that says Install. This will install the underlying system Behavior Tools is built on top of. 

4. After installing Behavior return to the package manager and on the left hand side select "My Assets". 

5. Find Behavior Tools For Unity in the list click on it, and then click the button that says download, and then when it is complete the import button. 

6. Finally open a demo scene of your choice and press play. 

## Contents

The entire asset is contained within the BehaviorToolsForUnity Folder inside of your assets folder. Within that folder you'll find 5 more sub-folders. 

![Image showing the 5 folders within BehaviorToolsForUnity](Resources/FolderStructure.png)

**Demos** contains each of the demo scenes that come with the asset showing off various behaviours as well as the associated Behavior Graphs where those behaviors have been designed and which are used to run them. You can read more about the demos in the [demos documentation file](Demos/demos.md).

**Documentation** is where you are now, it includes all of the documentation explaining what is available in Behavior Tools For Unity and how to use it, such as what nodes are available or how the utility functions work. 

**Integrations** contains .unitypackage files for each of the [integrations with other unity tools](#integrations) you can extract these files to access the integrations but ensure you have the associated tools installed first.

**Runtime** contains all of the code included with Behavior tools for Unity, every node, every utility function, and component that can be added to your NPCs is implemented in this folder and its various subfolders. 

**Vendor** contains a free open-source (MIT Liscened, with liscene information and notice included in the relevant file) script for generating open simplex noise which is used by some of the wandering related nodes in the Navigation+ node category. 

## Integrations 

Behavior tools for Unity offers seamless integration with the following popular tools from the Unity Asset Store. 

In order to access any of the following integration ensure first that you have installed the tool you are integrating with and then go the `Assets/BehaviorToolsForUnity/Integrations` folder and extract the .unitypackage file for the tool you wish to integrate with. 

1. [A* Pathfinding Project](https://arongranberg.com/astar/) through the included AStar integration unity package and the nodes contained within. [(Unity Asset Store Link)](https://assetstore.unity.com/packages/tools/behavior-ai/a-pathfinding-project-pro-87744)

    See the A* Integration Documentation [here](Integration/Astar.md).

2. [SensorToolkit 2](https://www.micosmo.com/sensortoolkit2/) through the included SensorToolkit integration unity package and the nodes contained within. [(Unity Asset Store Link)](https://assetstore.unity.com/packages/tools/behavior-ai/sensortoolkit-2-205336)

    See the SensorToolkit 2 Integration Documentation [here](Integration/SensorToolkit.md)

3. [Feel](https://feel.moremountains.com/) through the included Feel integration unity package and the nodes contained within. [(Unity Asset Store Link)](https://assetstore.unity.com/packages/tools/particles-effects/feel-183370)

    See the Feel Integration Documentation [here](Integration/Feel.md)

## Nodes

The node libraries are the core of Behavior Tools For Unity. You design your AI and NPC behaviors by connecting different types of nodes from branching nodes, control flow nodes, and most importantly action nodes inside of a behavior graph. While Unity provides a handful of nodes free with the behavior package Behavior Tools For Unity expands this collection extensively. 

The following libraries of behavior graph nodes are included in Behavior Tools For Unity, click on any library link below to visit its specific documentation and see what nodes are included. 

1. [**Animation:**](Nodes/Animation.md) A series of nodes for interacting with unity’s animator component.

2. [**Boolean:**](Nodes/Boolean.md) A series of nodes to perform basic boolean operations.

3. [**Camera:**](Nodes/Camera.md) A series of nodes that allow your agent to interact with cameras.

4. [**GameObject:**](Nodes/GameObject.md) A series of nodes for interacting with game objects.

5. [**Input:**](Nodes/Input.md) A series of nodes that allow you to control your agent via Unity’s new input system.

6. [**Math:**](Nodes/Math.md) a variety of low level nodes that allow your npcs to perform granular mathematical calculations using either primitives (ints, floats, and doubles) or Vectors (2D, 3D, and even 4D vectors all support for various nodes) 

7. [**Navigation+:**](Nodes/Navigation+.md) A series of nodes that allow for agents to navigate through both 2D and 3D scenes.

8. [**Object Detection:**](Nodes/ObjectDetection.md) A series of nodes that allow you to detect and filter out a variety of other objects of interest in the scene.

9. [**Physics:**](Nodes/Physics.md) A series of nodes to interact with rigidbody and rigidbody2D components.

10. [**Random:**](Nodes/Random.md) A series of nodes to act as random generation for numbers and other data. 

11. [**Resource:**](Nodes/Resource.md) A series of nodes that allow you to interact with other resources in the project or scene.

12. [**Scene:**](Nodes/Scene.md) A series of nodes used to load, unload, or otherwise affect the loaded scenes.

13. [**Shader:**](Nodes/Shader.md) A series of nodes for interacting with shader properties.

14. [**Transform:**](Nodes/Transform.md) some additional nodes to access information from the transform component of any given gameobject.

## Conditions

The condition libraries are a series of conditional operations that Behavior Tools For Unity adds. They can be used alongside the built-in Conditional Guard or Conditional Branch nodes ([see Unity's own documentation here](https://docs.unity3d.com/Packages/com.unity.behavior@1.0/manual/conditional-node.html#conditional-branch)) to create behaviors that vary depending on wheter each condition is or isn't true.

The following condition libraries are included with Behavior Tools For Unity, click on any library link below to visit it's specific documentation.

1. [**GameObject:**](Conditions/GameObject.md) conidtions related to the state of a game object.

2. [**Input**](Conditions/Input.md) conditions related to the new input system.

3. [**Object Filtering:**](Conditions/ObjectFiltering.md) conditions to related to filtering objects such as detecting wheter a particular value is in a particular list.

4. [**Random:**](Conditions/Random.md) conditions related to random chance. 

5. [**Scene:**](Conditions/Scene.md) conditions related to the state of a scene such as wheter or not a specific scene is loaded. 

6. [**Variable:**](Conditions/Variable.md) conditions related to blackboard variable values.

## Behavior Gizmos

The behavior gizmos classes are simple script components you can add to game objects in your scene that can automatically update any blackboard variables in your agents to match the variables of the gizmo itself. Simply assign the agent you want to udpate, and the name of the variable you want each value to sync with in the gizmo in the inspector. 

The following are all the behavior gizmos currently available and links to their scripting API documentation. They can all be found in the Utility/Gizmos/Concrete folder. 

3D
- [Direction](Utility/Gizmos/Concrete/DirectionBehaviorGizmo.md)
- [Sphere](Utility/Gizmos/Concrete/SphereBehaviorGizmo.md)
- [Cube](Utility/Gizmos/Concrete/CubeBehaviorGizmo.md)
- [Capsule](Utility/Gizmos/Concrete/CapsuleBehaviorGizmo.md)
- [VisibilityCheck](Utility/Gizmos/Concrete/VisibilityCheckBehaviorGizmo.md)

2D
- [Circle](Utility/Gizmos/Concrete/CircleBehaviorGizmo.md)
- [Rectangle](Utility/Gizmos/Concrete/RectangleBehaviorGizmo.md)
- [Capsule2D](Utility/Gizmos/Concrete/Capsule2DBehaviorGizmo.md)
- [VisibilityCheck2D](Utility/Gizmos/Concrete/VisibilityCheck2DBehaviorGizmo.md)

## Utility

The Utility classes and functions are a variety of tools to simplify the creation and execution of the user-facing sections of Behavior Tools For Unity. You do not have to worry about the utilities if you only care about using Behavior Tools to design AI behaviors in Behavior Graph however if you are curious about how some of the systems are built under the hood or wish to build some of your own custom nodes and tools using the Behavior Tools for Unity utility classes you can access them from the documentation links below. 

1. [**BlackboardSyncObject:**](Utility/Gizmos/BlackboardSyncObject.md) An abstract base class used to automatically synchronize the values in gizmos and the blackboard for the behavior agent associated with the gizmo. Can be found in the Gizmos subfolder.

2. [**Math Utility:**](Utility/MathUtility.md) the utility class used to simplify data validation and error checking within the Math node library. 

3. [**ObjectDetectionPhysicsAction:**](Utility/ObjectDetectionPhysicsAction.md) An abstract node action class used as a parent class for most of the Object Detection Physics3D and Physics2D nodes to capture common variables and functionality they all use such as the layers to detect on, whether or not detected objects should have a specific tag, and the agent transform to use as the origin of the detection.

4. [**NavPlusBase:**](Utility/NavPlusBase.md) An abstract node action class used as a parent for the 3 base Navigation+ nodes. 

5. [**SteeringBehaviorAction:**](Utility/SteeringBehaviorAction.md) An abstract node action class used as a parent for the steering behavior nodes.

6. [**SyncedBlackboardVariable:**](Utility/Gizmos/SyncedBlackboardVariable.md) A generic class used for specific values that are synchronized between gizmos and behavior graph blackboards, inherits from BlackboardSyncObject. Can be found in the Gizmos subfolder.

7. [**VisibilityCheckObjectDetectionAction:**](Utility/VisibilityCheckObjectDetectionAction.md) An abstract node action class used as parent class for the two 3D visibility check object detection nodes.

8. [**VisibilityCheck2DObjectDetectionAction:**](Utility/VisibilityCheck2DObjectDetectionAction.md) An abstract node action class used as parent class for the two 2D visibility check object detection nodes.

9. [**OpenSimplexNoise:**](Utility/OpenSimplexNoise.md) A simple static class to get open simplex noise values, with options to set the seed and frequency of the noise, it also lazily initializes the noise generator so it won’t take up space in memory if it isn’t used.  

10. [**BehaviorGizmoUtility:**](Utility/Gizmos/BehaviorGizmoUtility.md) A static utility class for rendering some of the behavior gizmos. 

11. [**BehaviorGizmo:**](Utility/Gizmos/BehaviorGizmo.md) The abstract base class for all concrete behavior gizmos, uses relfection to automatically sync any SyncedBlackboardVariables in it's child classes. 