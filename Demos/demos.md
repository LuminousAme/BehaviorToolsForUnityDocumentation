# Behavior Tools For Unity Demos

## Overview

Behavior Tools For Unity comes with a handful of demos to show off a variety of features avaiable to you. Each of the demos makes use of at least one behavior graph that will be listed under it's respective section below.

Some demos have additional regular MonoBehaviour scripts to implement demo specific functionality and/or show how MonoBehaviour scripts and Behavior graphs can be combined. Links to further documentation for these scripts can be found under the section below for the demo each script is used in. 

**Note:** These demos are designed to be relatively simple and easy to understand examples of what can be accomplished with Behavior Graphs and Behavior Tools For Unity to give you a place to start with the tool, far more complex behaviors can be achieved with larger and more complex graphs. 

## Demos List

* [Find And Destroy](#find-and-destroy)
    * [Hunter Behavior Graph](#hunter-behavior-graph)
    * [Scripts](#scripts)
* [Wall Attack](#wall-attack)
    * [Spawn Attackers Behavior Graph](#spawn-attackers-behavior-graph)
    * [Attacker Behavior Graph](#attacker-behavior-graph)
    * [Defender Behavior Graph](#defender-behavior-graph)
* [Racetrack](#racetrack)
    * [Car Behavior Graph](#car-behavior-graph)

## Find And Destroy

![Screenshot of the Find and Destroy Demo Scene with the hunter moving towards a hider on the right side of the mini-maze map](../Resources/FindAndDestroy.png)

Available from the `Assets/BehaviorToolsForUnity/Demos/Find And Destroy` folder, the Find And Destroy demo shows how to use a variety of key capabilities of Behavior Tools For Unity including how to have your agents detect other game objects, how to navigate around a maze-like environment using Nav Meshs, and how to send information from regular MonoBehaviour scripts to your agents' behavior graphs. 

When you open the Find And Destroy scene you'll be greeted by a red capsule agent with a white block face in a small maze-like environment with a nav mesh generated. This red agent is called the Hunter in the hierarchy and it has among others a component called Behavior Agent attached, this is the component that allows the hunter to run the behavior graph supplied in the component. 

Upon running the game you'll find the hunter will move to any point on the ground which you click, turning to face the direction it is moving. 

After a short time green agents called Hiders will begin spawning at random points in the environment, while these hiders do not move, the hunter upon seeing a hider will quickly move to it and destory it, however the hunter will not see a hider that spawns behind it unless it is made to turn around while moving towards either another hider or a location you have clicked. 

### Hunter Behavior Graph

The hunter is controlled by it's own behavior graph called `Hunter Behavior Graph` which can be found in the same `Assets/BehaviorToolsForUnity/Demos/Find And Destroy` folder as the scene. This is the same behavior graph that is referenced in the hunter's behavior agent component. 

Hunter Behavior Graph is split into 3 sections each of which begins with an `On Start` node. 

1. On the left side of the graph you can find the section responsible for ***detecting hiders***

        This section is set to repeat waiting a random amount of time between 0.19 and 0.21 seconds before running each time it repeats, this is more than enough for the hunter to notice hiders in a timely manner while being much more efficient than running all the physics queries the detection requires each frame. 

        The first few actions in this section are responsible for finding all the hiders around the hunter, and setting up the actions below. Meanwhile the actions below the `Repeat` node are responsible for sorting through all the hiders, prioritizing the hiders that are closest to the hunter, but ignoring a hider that isn't in the hunter's line of sight. 

2. On the right side of the graph you can find the section responsible for ***moving the hunter through the environment***

        You'll notice this section is also set to repeat but starts with an abort if node checking if a handful of variables have changed, this is used to ensure that whenever the hunter is given a new thing to move towards it will stop whatever path it is currently on and move to the updated location or target. 

        From there it tries first to navigate to a target which would be any hider identitified by the left object detection section of the graph, the `Nav+ Navigate to Target` node will only succeed when it has gotten within a certain distance threshold of the target that can be adjusted in the inspector. If it does reach the hider it's targetting then it sets the mouse target to it's current position (to prevent the hunter from just running off to the last place that was clicked) and destroys the target, making it null and thus triggering the original abort. 
    
        Meanwhile if there is no target for it to go after the `Nav+ Navigate To Target` action will fail causing the `Try in Order` node above it to move to the other branch where it will move to whatever the last place the user clicked using a `Nav+ Navigate To Location` action. 

3. Finally below the right section on navigating the graph, there is one final small section that does not repeat with a single action
        
        This section simply sets the mouse target to the hunter's current position when the scene first starts, this is just so that the hunter does not run off to some random position right when the scene starts. 

You can read the sticky note comments throughout the demo to read more about how exactly the behavior graph is setup and the why behind each action. 

![Screenshot of the hunter behavior graph with each of the 3 above mentioned sections circled and numbered](../Resources/HunterBehaviorGraph.png)

### Scripts

There are only 2 things in Find And Destroy that are not handled by the hunter's behavior graph: Reading the mouse input to set the mouse target in the behavior graph, and spawning the hiders at random locations in the environment. These are both handled by traditional MonoBehavior scripts which can be found in the `Assets/BehaviorToolsForUnity/Demos/Find And Destroy/Scripts` folder. Below are links to the documentation for both scripts.

1. [Set Mouse Target](Scripts/Find%20And%20Destroy/SetMouseTarget.md) the script responsible for reading mouse input and setting the mouse target for the hunter, this script can be found attached to the hunter alongside the Behavior Agent component. 

2. [Spawn Hiders](Scripts/Find%20And%20Destroy/SpawnHiders.md) the script responsible for spawning hiders on the nav mesh where the hunter can get to them. It is attached to the "Hiders" game object in the inspector. 

## Wall Attack

![Screenshot of the Wall Attack Demo Scene with two large groups of attackers approaching the wall and different defenders shooting at different attacker groups with an attacker at the front of each group being destroyed](../Resources/WallAttack.png)

Available from the `Assets/BehaviorToolsForUnity/Demos/Wall Attack` folder, the Wall Attack demo showcases how you can create a simple but still fairly complete scene using nothing but the nodes and gizmos from Behavior Tools For Unity and a few different behavior graphs, no custom scripts required. 

When you open the Wall Attack scene you'll find a wall lined with blue soldiers called defenders, in front of the wall there are a variety of obstacles with some gaps between them creating paths. You'll notice a navmesh has already been generated around the obstacles and there are additionally two cube shaped gizmos. One red one showing the area where attackers will spawn, and one yellow one showing where the defenders will shoot.

You can find all the environment pieces under the Environment gameobject, the defenders under the Defenders object, and upon being spawned the Attackers are parented to the Attackers object. 

The defenders object also has a child object called Targeting which houses the yellow cubic behavior gizmo, though it is not automatically synced with the defenders as you can only sync one gizmo with one behavior agent, and the defenders are each separate agents. By contrast the Attacker Spawn Object has the red spawn zone gizmo which is synced with the behavior agent attached to itself which is responsible for spawning attackers. 

Upon running the game you'll find that when you click, press space, or press enter an Attacker will spawn in the area covered by the red gizmo (which is behind the main camera), use any of these inputs to spawn as many attackers as you wish.

The attackers will navigate around the obstacles and towards the wall, and upon entering the zone covered by the red gizmo they will be targeted by the defenders who will shoot at whichever attacker they determine to be the closest to them. 

As previously mentioned this scene was created without any custom scripts, however it has 3 separate Behavior Graphs, so let's explore each graph. 

### Spawn Attackers Behavior Graph

Attached to the Spawn Attackers game object the `SpawnAttackersBehaviorGraph` is responsible for ***responding to input from the player, responding to each click, spacebar, or enter key press by spawning a new attacker***, making it a child of the attackers game object, and placing it in a random position based on its attached behavior Gizmo. 

There is only 1 OnStart in this graph which follows a single path from top to bottom. The very first node is a condition guard that ensures the input has been pressed (all 3 inputs are stored as different binding in the same button input in the Wall Attack Inputs input action asset). 

The condition guard succeeds when the input is pressed, which causing the Attacker to be instantiated from a prefab, in the graph inspector with the instantiate node selected you see it's set to spawn at the same location as the spawn attackers object, this is to prevent them from being targeted by a defender the moment they spawn before they can be teleported to their true random spawn position. Finally the newly spawned attacker has the "Attackers" gameobject in the hierarchy set as its parent for organization.

The next 3 sections of the graph save a vector with the agent's current position (the first section), then randomly changes that vector's X component based on the behavior gizmo (the second section), and then similarly randomly change the vector's Z component based on the gizmo (the third section) essentially determining where the new attacker should be spawned. 

The final node of the code simply sets the position of the newly spawned agent teleporting them to the randomly chosen position. 

You can read the sticky notes for more details about how each part works. 

![Screenshot of the Spawn Attackers Graph](../Resources/SpawnAttackersBehaviorGraph.png)

### Attacker Behavior Graph

With the attackers spawned, their own behavior graph the `AttackerBehaviorGraph` which each attacker has its own copy of takes over controlling each individual attacker. 

This graph is split into 3 sections each with its own OnStart node. 

1. First up we have a single node section that does not repeat, this section is simply ***responsible for identifying and storing a reference to the Wall game object*** so that the Attacker knows what it needs to move before, this is done by searching for the first game object with the "Wall" tag, which should only be the wall itself. 

2. Second we have a section ***responsible for updating where the attacker is trying to go each frame***, in particular it updates a position vector in the blackboard using the agent's own X and Y position, but modifying it to have the Wall's Z position. This only works because of how the scene is setup with the Attacker Spawn zone offset from the wall on only the global Z axis, but ensures the agent always tries to move to the part of the wall that is closest to it's own position. It waits a frame before starting so that the first section can identify the wall's transform. 

3. Finally the last section ***moves the agent using the Nav+ Navigate to location node with the vector set in the second section.*** This also waits a frame for the wall to be identified. The node automatically updates where it's trying to move to as the target position changes while the attacker navigates the obstacles in front of the wall.

You can read the sticky notes for more details.

![Screenshot of the Attacker Behavior Graph with the 3 sections described above circled and labeled](../Resources/AttackerBehaviorGraph.png) 

### Defender Behavior Graph 

The final behavior graph for the Wall Attack demo scene is the one that controls the defenders who sit atop the wall `DefenderBehaviorGraph`, each defender has its own copy controlling it.

This graph is also split into 2 sections with the second section having 2 branches. 

1. The first section on the left is ***responsible for detecting attackers who have approached the wall*** and picking the one closest to the agent to target. 

2. The second section is split into 2 branches. 

   The first branch on the left is the one ***that allows the defender to aim it's gun at the target the first section selected***, it uses a condition to ensure a target is selected then rotating a pivot game object called arm to face towards the attacker. 

   meanwhile the second branch on the right  ***that allows the defender to shoot the attacker the first section decided to target***, using a condition to ensure a target has been found first, then waiting a short time before shooting by playing a muzzle flash effect, another short wait, another check that the target still exists (in case another defender shot the same attacker first) before playing an explosion particle effect and destroying the game object. 

As with all other graphs the sticky notes provide more details.

![Screenshot of the Defender Behavior Graph with the 2 sections described above circled and labeled](../Resources/DefenderBehaviorGraph.png)

## Racetrack

![Screenshot of the Racetrack Demo Scene with the car rounding a corner](../Resources/RaceTrack.png)

Available from the `Assets/BehaviorToolsForUnity/Demos/Racetrack` folder The final of the demo scenes is a simple car on a racetrack scene, designed to show how to use the context steering behaviors alongside the patrol node to create a simple steering behavior system where the a car moves along a track. 

Upon running the game you'll find the car begins forward, with the camera parented to it you follow the car as it makes its way around the track repeating infinite loops.

**Note:** The jitteriness of the car around corners comes from the barriers at the edge of the tracks being simple cubes rather than true curved mesh colliders. The car is trying to avoid the barriers so the sudden change in the shape sometimes causes it to take odd turns. 

Its path along the track are defined by the numbered waypoints you can find in the hierarchy, though note the order is not set automatically, they have manually added to the list of waypoints in the car's behavior blackboard (through the behavior agent component attached to the car).

There are no scripts and only a single behavior graph controlling the car here. 

### Car Behavior Graph

The Car behavior graph which allows the car to move along the race track is broken down into 4 segments, with the 3rd having 2 branches.

1. The first section on the left is ***responsible for identifying the barriers on the edge*** of the tracks so that the car can steer to avoid crashing into the edges. 

2. The second section at the top of the middle ***uses the Nav+ Patrol node with apply motion and rotation off, simply extracting the desired velocity towards the next waypoint along the track*** even without a navmesh agent the Nav+ patrol node can still manage all the way points along the track and tell the car what the direction to it's next waypoint is. 

3. The third section at the bottom of the middle is the one ***responsible for actually moving the car using context steering*** 

   The first branch on the left sets the interest and danger lists, these are lists of 8 floats representing the 4 cardinal and diagonal directions that essentially tell the car how much it wants to move in and how much it wants to avoid each direction. It uses the overall desired direction to set the interest list for what directions are desirable, and the barriers detected by the first section for what directions it wishes to avoid.

   The second branch is then able to take these lists and combine them together to get the ideal direction that both avoids crashing into any barriers and moves the agent towards the next waypoint. It also sets the rigidbody velocity for you, using a smooth damp to make the transition less jarring. 

4. The final section is ***responsible for rotating the car so that it faces the same direction as it is moving***, by putting a point just ahead of where the car is in the direction it's moving and rotating the transform to look at that point. 

As with the other demo behavior graphs, the sticky notes contain more information. 

![Screenshot of the car behavior graph with the above sections circled and labeled](../Resources/CarBehaviorGraph.png)