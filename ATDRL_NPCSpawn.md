Parent: [AActor](https://docs.unrealengine.com/5.1/en-US/API/Runtime/Engine/GameFramework/AActor/)

***

This class is used to place NPCs in the map and trigger their spawn with an [ATriggerVolume](https://docs.unrealengine.com/5.1/en-US/API/Runtime/Engine/Engine/ATriggerVolume/) or [ATDRL_SpawnVolume](https://github.com/Klian326/-Public-TopDownRogueLite/wiki/ATDRL_SpawnVolume).

# Variables

![image](https://user-images.githubusercontent.com/48155922/227082070-72634b6c-edcc-4b9f-b881-12163c070e85.png)

* **Spawn Class**: [ATDRL_Character](https://github.com/Klian326/-Public-TopDownRogueLite/wiki/ATDRL_Character) class to spawn and possess
* **AIController Class**: [ATDRL_PlayerController](https://github.com/Klian326/-Public-TopDownRogueLite/wiki/ATDRL_PlayerController) class to spawn
* **Spawn Inventory**: List of [ATDRL_Item](https://github.com/Klian326/-Public-TopDownRogueLite/wiki/ATDRL_Item) in this character's inventory on spawn
* **Spawn in Sight Area**: It is spawning in an area where [UTDRL_LineOfSightComponent](https://github.com/Klian326/-Public-TopDownRogueLite/wiki/UTDRL_LineOfSightComponent) is enabled, therefore will spawn invisible and the rest will be handled by the sight component.

# Triggers

![image](https://user-images.githubusercontent.com/48155922/227082257-03e655d0-ad60-4144-ba56-3df3831484f2.png)

* **Triggers**: [ATriggerVolume](https://docs.unrealengine.com/5.1/en-US/API/Runtime/Engine/Engine/ATriggerVolume/) used to trigger this NPC's spawn
* **Disable Despawn**: When the player leaves any of the volumes contained in the Triggers list, a timer will start and at the end of it, the NPC will be despawned, but it will still be able to respawn if the player comes back to its area
* **Despawn Delay**: Time to wait before despawning the NPC

## Selection buttons
Group and manage ATDRL_NPCSpawn thanks to these selector buttons.

![image](https://user-images.githubusercontent.com/48155922/228812806-ec6e99ec-0ec4-440b-9916-339c0dd5d165.png)

# AI

![image](https://user-images.githubusercontent.com/48155922/227083050-f40dd05d-2a45-4a5d-a8fd-542bd4200234.png)

* **AIBehavior**: [Behavior Tree](https://docs.unrealengine.com/5.1/en-US/behavior-tree-in-unreal-engine---overview/) to use
* **AIBlackboard**: [Blackboard](https://docs.unrealengine.com/5.1/en-US/BlueprintAPI/AI/Components/Blackboard/) to use

## Patrol

![image](https://user-images.githubusercontent.com/48155922/227082627-ff847bed-62e6-4c07-b318-8d9f171de4b6.png)

* **Patrol Target**: Actor to patrol. Can be any actor in the scene, but [ATDRL_AISplineTool](https://github.com/Klian326/-Public-TopDownRogueLite/wiki/ATDRL_AISplineTool) adds a simple way to manage the patrolling state
* **UseAISplineToolRandomPoints**: When using [ATDRL_AISplineTool](https://github.com/Klian326/-Public-TopDownRogueLite/wiki/ATDRL_AISplineTool) as patrol target, should this AI pick random points on it (true) or follow its natural order (false)?

# Stencil

![image](https://user-images.githubusercontent.com/48155922/227083202-b64773b0-4b0f-4bfc-8e6d-02ac3f1cf207.png)

* **Stencil Value**: Stencil value (uint8) to apply to the skeletal mesh (used with GlobalPostProcess).

# Cosmetic

![image](https://user-images.githubusercontent.com/48155922/227083520-cbd668b6-eb6f-41bd-8d1f-f6e9b160f34e.png)

* **Meshes**: List of meshes to merge
* **Skeleton**: Skeleton asset to apply after merging (will use index 0 of Meshes list if null)
* **Physics Asset**: Physics Asset to apply after merging (will use index 0 of Meshes list if null)
* **Shadow Physics Asset**: Physics Asset for Capsule Shadows to apply after merging (will use index 0 of Meshes list if null)

# Custom Properties

![image](https://user-images.githubusercontent.com/48155922/227084137-541cb88f-63f4-4f3d-b1c4-e95cbd3fa2e8.png)

* **Character Custom Properties**: List of custom properties to apply to the spawned character
* **Controller Custom Properties**: List of custom properties to apply to the spawned aicontroller

![image](https://user-images.githubusercontent.com/48155922/227084283-3afe0e1a-cd77-4a13-9993-ec9964960904.png)

## Supported types 
* **bool**
* **int32**
* **float**
* **byte**
* **name**
* **string**
* **vector3D**

# Native Blueprint Events

![image](https://user-images.githubusercontent.com/48155922/228846141-5ed3f2cd-db85-448e-a07c-a5cb19869d18.png)

**NPCSpawned**: Fires when the NPC is spawned.

**NPCDespawned**: Fires when the NPC is despawned but not dead.

**NPCDied**: Fires when the NPC dies.

# Restore function

You can script your game to restore spawn points when their characters have been killed with a simple blueprint node.

![image](https://user-images.githubusercontent.com/48155922/228849142-ebdcedca-0c62-4519-84fa-314edee8cb18.png)