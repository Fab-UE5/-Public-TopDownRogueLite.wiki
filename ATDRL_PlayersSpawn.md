Parent: [AActor](https://docs.unrealengine.com/5.1/en-US/API/Runtime/Engine/GameFramework/AActor/)

***

This is the main class handling players spawn and respawn. 

**[Note]** _Since the end goal is a Rogue Lite template, when you die you’ll drop all your weapons/items and you’ll restart with a fresh new character._

## Variables

![image](https://user-images.githubusercontent.com/48155922/227075339-851556df-762b-4912-8c6c-668846fcfc6a.png)

* **Player Start Tag**: used to determinate which respawn to use on spawn and respawn.

[Level Start Spawn](https://github.com/Klian326/-Public-TopDownRogueLite/wiki/ATDRL_GameModeBase#level-start-spawn)

* **Spawns Number**: Number of APlayerStat actors to place for this spawn
* **Initial Grid Size**: Distance between each APlayerStart actor and the others

![image](https://user-images.githubusercontent.com/48155922/227075753-3f207dcc-bd0f-4ddc-a713-28287faf4831.png)

## Activation Area
This is a collision component used for triggering the progressive respawn system.

When a character possessed by a [ATDRL_PlayerController](https://github.com/Klian326/-Public-TopDownRogueLite/wiki/ATDRL_PlayerController) overlaps this area, the [Players Spawn Area Overlapping](https://github.com/Klian326/-Public-TopDownRogueLite/wiki/ATDRL_PlayerController#spawn-overlapping) Blueprint Native Event is fired.

The latest overlapped spawn tag is store as PlayerController's ["Last Valid Start Tag"](https://github.com/Klian326/-Public-TopDownRogueLite/wiki/ATDRL_PlayerController#runtime-variables) parameter.