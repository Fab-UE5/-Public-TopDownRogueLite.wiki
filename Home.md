# General

Here you can find all the necessary to start using Top Down Rogue Lite Plugin.

`Objective`: The introduction of a clean and optimized new template for Unreal. The idea is to get a fully functional tech demo which can be further developed into many different kind of games, sharing the same core mechanics. Compatibility with other Marketplace assets is a focal point.

`Target audience`: Small/Medium team, even talented solo developers.

# Bugs

[![Icon_Bug_01](https://user-images.githubusercontent.com/48155922/229072505-3684499b-0dbf-4d4b-a654-753979213d7a.png)](https://github.com/Klian326/-Public-TopDownRogueLite/wiki/0.-Known-issues-and-how-to-solve-them)

# Discussion

[![Discord](https://user-images.githubusercontent.com/48155922/229132365-25a106e6-1f63-49c0-a3b6-a9c1bd7f051b.png)](https://discord.gg/DQRFRJMvQJ) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [![Forum](https://user-images.githubusercontent.com/48155922/227110262-94489314-6875-46b9-a678-62396116603b.png)](https://forums.unrealengine.com/t/wip-top-down-rogue-lite-plugin/787639)

***

# Default Gameplay Tags

Initial Config file needed for GAS: [DefaultGameplayTags.ini v0.2.0](https://github.com/Klian326/-Public-TopDownRogueLite/releases/tag/GAS_Tags_v0.2.0)

# C++ Projects


`Add this to YourProject.Build.cs (project folder): `

		PrivateIncludePaths.AddRange(
		new string[] {
			"../Plugins/TopDownRogueLite",

			"../Plugins/TopDownRogueLite/Source/TopDownRogueLite/Public",
			"../Plugins/TopDownRogueLite/Source/TopDownRogueLite/Public/Types",
			"../Plugins/TopDownRogueLite/Source/TopDownRogueLite/Public/HUD",
			"../Plugins/TopDownRogueLite/Source/TopDownRogueLite/Public/Player",
			"../Plugins/TopDownRogueLite/Source/TopDownRogueLite/Public/Items",
			"../Plugins/TopDownRogueLite/Source/TopDownRogueLite/Public/Projectile",
			"../Plugins/TopDownRogueLite/Source/TopDownRogueLite/Public/AI",
			"../Plugins/TopDownRogueLite/Source/TopDownRogueLite/Public/Nodes",
			"../Plugins/TopDownRogueLite/Source/TopDownRogueLite/Public/GAS",
			"../Plugins/TopDownRogueLite/Source/TopDownRogueLite/Public/Gameplay",

			"../Plugins/TopDownRogueLite/Source/TopDownRogueLite/Public/Progressbar", // New v0.2.0!
			"../Plugins/TopDownRogueLite/Source/TopDownRogueLite/Public/GrenadePouch", // New v0.2.0!
		});	

***

`Add this to YourProject.Build.cs (UE installation plugin folder) : `

`In your build.cs add "using System.IO;" after "using UnrealBuildTool;"`

        string EnginePath = Path.GetFullPath(Target.RelativeEnginePath);

        PrivateIncludePaths.AddRange(
        new string[] {
        Path.Combine(EnginePath, "Plugins/Marketplace/TopDownRogueLite"),

        Path.Combine(EnginePath, "Plugins/Marketplace/TopDownRogueLite/Source/TopDownRogueLite/Public"),
        Path.Combine(EnginePath, "Plugins/Marketplace/TopDownRogueLite/Source/TopDownRogueLite/Public/Types"),
        Path.Combine(EnginePath, "Plugins/Marketplace/TopDownRogueLite/Source/TopDownRogueLite/Public/HUD"),
        Path.Combine(EnginePath, "Plugins/Marketplace/TopDownRogueLite/Source/TopDownRogueLite/Public/Player"),
        Path.Combine(EnginePath, "Plugins/Marketplace/TopDownRogueLite/Source/TopDownRogueLite/Public/Items"),
        Path.Combine(EnginePath, "Plugins/Marketplace/TopDownRogueLite/Source/TopDownRogueLite/Public/Projectile"),
        Path.Combine(EnginePath, "Plugins/Marketplace/TopDownRogueLite/Source/TopDownRogueLite/Public/AI"),
        Path.Combine(EnginePath, "Plugins/Marketplace/TopDownRogueLite/Source/TopDownRogueLite/Public/Nodes"),
        Path.Combine(EnginePath, "Plugins/Marketplace/TopDownRogueLite/Source/TopDownRogueLite/Public/GAS"),
        Path.Combine(EnginePath, "Plugins/Marketplace/TopDownRogueLite/Source/TopDownRogueLite/Public/Gameplay"),

        Path.Combine(EnginePath, "Plugins/Marketplace/TopDownRogueLite/Source/TopDownRogueLite/Public/Progressbar"), // New v0.2.0!
        Path.Combine(EnginePath, "Plugins/Marketplace/TopDownRogueLite/Source/TopDownRogueLite/Public/GrenadePouch"), // New v0.2.0!
    });

***
# Class

## Character
* [ATDRL_Character](https://github.com/Klian326/-Public-TopDownRogueLite/wiki/ATDRL_Character)
* [UTDRL_CharacterMovementComponent](https://github.com/Klian326/-Public-TopDownRogueLite/wiki/UTDRL_CharacterMovementComponent)

## Player
* [UTDRL_LineOfSightComponent](https://github.com/Klian326/-Public-TopDownRogueLite/wiki/UTDRL_LineOfSightComponent)
* [ATDRL_PlayerController](https://github.com/Klian326/-Public-TopDownRogueLite/wiki/ATDRL_PlayerController)
* [ATDRL_PlayerState](https://github.com/Klian326/-Public-TopDownRogueLite/wiki/ATDRL_PlayerState)

## HUD
* [ATDRL_HUD](https://github.com/Klian326/-Public-TopDownRogueLite/wiki/ATDRL_HUD)
* [UTDRL_UserWidget](https://github.com/Klian326/-Public-TopDownRogueLite/wiki/UTDRL_UserWidget)

## Items
* [ATDRL_Item](https://github.com/Klian326/-Public-TopDownRogueLite/wiki/ATDRL_Item)
* [ATDRL_Weapon](https://github.com/Klian326/-Public-TopDownRogueLite/wiki/ATDRL_Weapon)
* [ATDRL_Melee](https://github.com/Klian326/-Public-TopDownRogueLite/wiki/ATDRL_Melee)
* [ATDRL_Fists](https://github.com/Klian326/-Public-TopDownRogueLite/wiki/ATDRL_Fists)
* [ATDRL_Firearm](https://github.com/Klian326/-Public-TopDownRogueLite/wiki/ATDRL_Firearm)
* [UTDRL_AUData_MeleeTraceFilter](https://github.com/Klian326/-Public-TopDownRogueLite/wiki/UTDRL_AUData_MeleeTraceFilter)

## AI
* [ATDRL_NPCController](https://github.com/Klian326/-Public-TopDownRogueLite/wiki/ATDRL_NPCController)
* [ATDRL_AISplineTool](https://github.com/Klian326/-Public-TopDownRogueLite/wiki/ATDRL_AISplineTool)
* [UTDRL_BFL_AI](https://github.com/Klian326/-Public-TopDownRogueLite/wiki/UTDRL_BFL_AI)

## Game
* [ATDRL_GameModeBase](https://github.com/Klian326/-Public-TopDownRogueLite/wiki/ATDRL_GameModeBase)
* [ATDRL_GameStateBase](https://github.com/Klian326/-Public-TopDownRogueLite/wiki/ATDRL_GameStateBase)
* [ATDRL_PlayersSpawn](https://github.com/Klian326/-Public-TopDownRogueLite/wiki/ATDRL_PlayersSpawn)
* [ATDRL_NPCSpawn](https://github.com/Klian326/-Public-TopDownRogueLite/wiki/ATDRL_NPCSpawn)
* [ATDRL_PhysicsDoor](https://github.com/Klian326/-Public-TopDownRogueLite/wiki/ATDRL_PhysicsDoor)
* [ATDRL_Ammo](https://github.com/Klian326/-Public-TopDownRogueLite/wiki/ATDRL_Ammo)
* [UTDRL_CameraOcclusionComponent](https://github.com/Klian326/-Public-TopDownRogueLite/wiki/UTDRL_CameraOcclusionComponent)
* [UTDRL_BFL_Global](https://github.com/Klian326/-Public-TopDownRogueLite/wiki/UTDRL_BFL_Global)

## GAS
* [UTDRL_GASAttributeSet](https://github.com/Klian326/-Public-TopDownRogueLite/wiki/UTDRL_GASAttributeSet)
* [UTDRL_GASGameplayAbility](https://github.com/Klian326/-Public-TopDownRogueLite/wiki/UTDRL_GASGameplayAbility)

## Projectiles
* [ATDRL_ProjectileBase](https://github.com/Klian326/-Public-TopDownRogueLite/wiki/ATDRL_ProjectileBase)
* [ATDRL_ProjectileTrace](https://github.com/Klian326/-Public-TopDownRogueLite/wiki/ATDRL_ProjectileTrace)
* [ATDRL_ProjectilePhysics](https://github.com/Klian326/-Public-TopDownRogueLite/wiki/ATDRL_ProjectilePhysics)