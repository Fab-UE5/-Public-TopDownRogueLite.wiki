Parent: [UBlueprintFunctionLibrary](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Engine/Kismet/UBlueprintFunctionLibrary/)

***

## Gameplay

![image](https://user-images.githubusercontent.com/48155922/227101099-8ba99640-05c0-4293-9a01-ceb739320f9f.png)

* **Get All Player Spawn**: Returns all the [ATDRL_PlayersSpawn](https://github.com/Klian326/-Public-TopDownRogueLite/wiki/ATDRL_PlayersSpawn) in the current game
* **Get Game Mode (TDRL)**: Returns the [ATDRL_GameModeBase](https://github.com/Klian326/-Public-TopDownRogueLite/wiki/ATDRL_GameModeBase)
* **Get Game State (TDRL)**: Returns the [ATDRL_GameStateBase](https://github.com/Klian326/-Public-TopDownRogueLite/wiki/ATDRL_GameStateBase)
* **Get Player Character (TDRL)**: Returns the local player [ATDRL_Character](https://github.com/Klian326/-Public-TopDownRogueLite/wiki/ATDRL_Character)
* **Is Valid Stun**: Returns true if a given [Stun Parameter](https://github.com/Klian326/-Public-TopDownRogueLite/wiki/ATDRL_Character#stun) is valid and can be applied

## HUD

![image](https://user-images.githubusercontent.com/48155922/227101179-5a794677-195f-4543-9469-d8014dfd3be0.png)

* **GetPlayerHUD(TDRL)**: Returns the current [ATDRL_HUD](https://github.com/Klian326/-Public-TopDownRogueLite/wiki/ATDRL_HUD) actor for the local player

## Skeletal Merge

![image](https://user-images.githubusercontent.com/48155922/227101262-335c6785-ac15-43b4-b989-6f70b46024c5.png)

* **CosmeticParameterToMergeParameter**: Converts a simplified CosmeticStructureParameter into a FMergeSkeletalMeshesParameters (used for "MergeSkeletalMeshes")
* **MergeSkeletalMeshes**: Merges Skeletal Meshes runtime. Morph target is not supported after merging

## Utility

![image](https://user-images.githubusercontent.com/48155922/227101324-d3a06f97-e30a-440d-8584-59d91e9b52eb.png)

* **ApplyCustomProperties**: Apply custom properties to any actor. Specify the name of the property and its value in the list. Supports: bool, int, float, byte, name, string and vector3D
* **SetActorHiddenInGameWithAttached**: Set an actor hidden in game and propagates the effect to attached actors

## VFXs

![image](https://user-images.githubusercontent.com/48155922/227102472-c4a4ae3a-25c8-40aa-9780-4fbc37e40c2d.png)

* **SpawnStatusVFXs**: Spawn status VFXs (usually on character)
* **SpawnVisualEffectsFromHit**: Spawn VFXs given an hit and a list of PhysMaterials/Effects
