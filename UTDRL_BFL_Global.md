Parent: [UBlueprintFunctionLibrary](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Engine/Kismet/UBlueprintFunctionLibrary/)

***

## Gameplay

![image](https://user-images.githubusercontent.com/48155922/227101099-8ba99640-05c0-4293-9a01-ceb739320f9f.png)

* **Get All Player Spawn**: Returns all the [ATDRL_PlayersSpawn](https://github.com/Klian326/-Public-TopDownRogueLite/wiki/ATDRL_PlayersSpawn) in the current game

![image](https://user-images.githubusercontent.com/48155922/227103647-c4387692-ba04-460f-885a-1313c4babe45.png)

* **Get Game Mode (TDRL)**: Returns the [ATDRL_GameModeBase](https://github.com/Klian326/-Public-TopDownRogueLite/wiki/ATDRL_GameModeBase)

![image](https://user-images.githubusercontent.com/48155922/227103704-7e046a96-ca7c-4cfe-9945-87fa6048faee.png)

* **Get Game State (TDRL)**: Returns the [ATDRL_GameStateBase](https://github.com/Klian326/-Public-TopDownRogueLite/wiki/ATDRL_GameStateBase)

![image](https://user-images.githubusercontent.com/48155922/227103757-02c7b85b-5e73-484b-aeca-3573e471705e.png)

* **Get Player Character (TDRL)**: Returns the local player [ATDRL_Character](https://github.com/Klian326/-Public-TopDownRogueLite/wiki/ATDRL_Character)

![image](https://user-images.githubusercontent.com/48155922/227103818-0d4ab5b6-52bb-4f0d-8d1f-0ea834ec4855.png)

* **Is Valid Stun**: Returns true if a given [Stun Parameter](https://github.com/Klian326/-Public-TopDownRogueLite/wiki/ATDRL_Character#stun) is valid and can be applied

![image](https://user-images.githubusercontent.com/48155922/227103851-81f649e3-49d2-4685-be78-e8c62b780b53.png)

## HUD

![image](https://user-images.githubusercontent.com/48155922/227101179-5a794677-195f-4543-9469-d8014dfd3be0.png)

* **GetPlayerHUD(TDRL)**: Returns the current [ATDRL_HUD](https://github.com/Klian326/-Public-TopDownRogueLite/wiki/ATDRL_HUD) actor for the local player

![image](https://user-images.githubusercontent.com/48155922/227103897-c93883e5-1b42-40ac-ba05-05f2a90adf1f.png)

## Skeletal Merge

![image](https://user-images.githubusercontent.com/48155922/227101262-335c6785-ac15-43b4-b989-6f70b46024c5.png)

* **CosmeticParameterToMergeParameter**: Converts a simplified CosmeticStructureParameter into a FMergeSkeletalMeshesParameters (used for "MergeSkeletalMeshes")

![image](https://user-images.githubusercontent.com/48155922/227103968-cf568b4f-9a7d-45a4-8fce-12ee5ff7fca4.png)

* **MergeSkeletalMeshes**: Merges Skeletal Meshes runtime. Morph target is not supported after merging

![image](https://user-images.githubusercontent.com/48155922/227104037-c0e826fc-3c13-4165-8700-2cf0605f87e7.png)

## Utility

![image](https://user-images.githubusercontent.com/48155922/227101324-d3a06f97-e30a-440d-8584-59d91e9b52eb.png)

* **ApplyCustomProperties**: Apply custom properties to any actor. Specify the name of the property and its value in the list. Supports: bool, int, float, byte, name, string and vector3D

![image](https://user-images.githubusercontent.com/48155922/227104107-44c58e0c-5834-4bf8-b899-bca5be4caf87.png)

* **SetActorHiddenInGameWithAttached**: Set an actor hidden in game and propagates the effect to attached actors

![image](https://user-images.githubusercontent.com/48155922/227104154-5a6a9069-37d1-44cb-afc9-1e5af2bfabaa.png)

## VFXs

![image](https://user-images.githubusercontent.com/48155922/227102472-c4a4ae3a-25c8-40aa-9780-4fbc37e40c2d.png)

* **SpawnStatusVFXs**: Spawn status VFXs (usually on character)

![image](https://user-images.githubusercontent.com/48155922/227104206-85266ee2-26ff-4ce0-a0db-5b431c9c61fa.png)

* **SpawnVisualEffectsFromHit**: Spawn VFXs given an hit and a list of PhysMaterials/Effects

![image](https://user-images.githubusercontent.com/48155922/227104294-44afde22-6788-472d-adfa-2f7c85c8fc19.png)
