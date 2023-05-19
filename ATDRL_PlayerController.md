Parent: [APlayerController](https://docs.unrealengine.com/5.1/en-US/API/Runtime/Engine/GameFramework/APlayerController/)

***

## Inputs
This is the default Player Controller class for this template. Its main function is handling the player's inputs.

![image](https://user-images.githubusercontent.com/48155922/226852544-5b4b2d7c-e33a-44d1-937e-644c13122cd4.png)

All of which are exposed to blueprints:

![image](https://user-images.githubusercontent.com/48155922/226853061-df48cbd9-cae8-4cd8-b9b5-1f3fce57f2f9.png)

## Spawn Overlapping
This is a NativeBlueprintEvent fired each time the controller character overlaps a PlayersSpawnArea (usually used as checkpoints)

![image](https://user-images.githubusercontent.com/48155922/226853599-2cbde48a-889e-4b46-bfa1-ebe7f482aae0.png)

## Control Rotation Types
You can set different behavior for handling control rotation. By default "UnderMouse" will orient the character to the [cursor's hit trace location](https://docs.unrealengine.com/5.1/en-US/BlueprintAPI/Game/Player/GetHitResultUnderCursorforObject-/) but you can also lock an actor target or a world absolute location.

![image](https://github.com/Klian326/-Public-TopDownRogueLite/assets/48155922/8b2d1247-c791-4249-abe3-51edeaf6e140)

bUseControllerRotationYaw will affect the character's control rotation runtime.

![image](https://github.com/Klian326/-Public-TopDownRogueLite/assets/48155922/d0e91434-efdf-4d2e-9ebc-4e74ad6beb8b)

## Unloaded Cosmetic Parameter

Default cosmetic parameter to use. [Under development]

![image](https://user-images.githubusercontent.com/48155922/226854345-14e380fe-2aa1-462b-bb84-6af887dfac10.png)

## Runtime Variables

![image](https://user-images.githubusercontent.com/48155922/227077188-dee0294c-9908-4d7e-8c0f-a764cc3392bb.png)

* **Blocking Under Mouse**: it's true if the trace under mouse performed during the current tick is true valid
* **Last Valid Hit Under Mouse**: it's the last valid result traced under the mouse
* **Last Valid Start Tag**: it's the latest tag given by overlapping a spawn [Activation Area](https://github.com/Klian326/-Public-TopDownRogueLite/wiki/ATDRL_PlayersSpawn#activation-area)
* **PossessedTDRLCharacter**: currently possessed [ATDRL_Character](https://github.com/Klian326/-Public-TopDownRogueLite/wiki/ATDRL_Character)