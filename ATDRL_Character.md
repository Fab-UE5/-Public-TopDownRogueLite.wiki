Parent: [ACharacter](https://docs.unrealengine.com/5.1/en-US/API/Runtime/Engine/GameFramework/ACharacter/)

***

The main character class!
You can use it for both AI and Players, this allow a very wide rage of game mechanics involving possessing characters.

## Inventory
The main inventory is expressed as the action bar. Each item stored in this inventory is present as an actual actor in the scene. Using this setup, this project allow you to have passive effects from those assets while playing.

`Imagine an item which will heal the character each X seconds. You can write this function and setup the timer directly into the item class itself.`

![image](https://user-images.githubusercontent.com/48155922/226803830-bf9799fc-ba47-420a-9a0d-4ce9c96c97d2.png)

Inventory slots can be set and modified, the max amount is 256 since the variable is [uint8](https://docs.unrealengine.com/5.1/en-US/ProgrammingAndScripting/GameplayArchitecture/Properties/).

**Default Weapon Class** is the Main Weapon for a given character. By default the main weapon for this project is “**Fists**”, but you might want something different like in other notorious games, where the equivalent would be the [Harvesting_Tools](https://fortnite.fandom.com/wiki/Harvesting_Tools). This weapon can’t be dropped and will disappear with the character after death.

**Item Trace Radius** will determinate the area around the target for a pickup interaction.

**Trace for Items Channels** is the list of trace channels to test for items around the player.

![image](https://user-images.githubusercontent.com/48155922/226805517-187be0f7-0c3c-4bf6-a070-ba26f5700f4b.png)

### Functions
![image](https://user-images.githubusercontent.com/48155922/226830677-f5f03d9b-1db2-41ed-b7f0-bf007ed98d88.png)
![image](https://user-images.githubusercontent.com/48155922/226831589-54143f1b-4853-4422-9f93-45cc5ec8df3d.png)

## Abilities
This character natively integrates the [Gameplay Ability System](https://docs.unrealengine.com/5.0/en-US/gameplay-ability-system-for-unreal-engine/)  and uses it for assigning or denying any native input.

![image](https://user-images.githubusercontent.com/48155922/226806037-5af6f5e6-eb74-4527-83eb-7f568229eb93.png)

Abilities are fully exposed to blueprints, the system can easily be expanded or modified. To give an idea of what can be done with this system, there is an ability for each native input of this character. Each Ability has been created using blueprints and custom C++ functions.

![Example Drop](https://user-images.githubusercontent.com/48155922/226807126-876e0920-ae6a-43e6-9cdf-1692b1e865dc.png)

![image](https://user-images.githubusercontent.com/48155922/226818635-61236df6-1e8c-40b9-98e8-f4d8af338efd.png)
 
**Default Attribute Effect** is a [Gameplay Effects](https://docs.unrealengine.com/5.1/en-US/gameplay-attributes-and-gameplay-effects-for-the-gameplay-ability-system-in-unreal-engine/) applied to the character when it spawns. (C++ is required for _Gameplay Attributes_, for this reason it's not used as core system).

## Stun
When the character gets hit, a brief "Stun" effect can be applied as part of the combat system.
The **"Default Damage Knockback"** is a stun effect the character will apply when getting hit.

![image](https://user-images.githubusercontent.com/48155922/226816566-1cee052b-5773-472c-a598-83bd12b85df1.png)

**Time**: Duration of this stun

**Force**: Pushback force (it will use the direction fed into the function)

**StunAnimationLoop**: Will use this animation while it's stunned

**DropWeapon**: Should drop the current weapon (excluding the main weapon) when this stun happen?

![image](https://user-images.githubusercontent.com/48155922/226817122-5891e249-6297-4679-91ae-ebbdf39dba25.png)

**Default Knockback Montages** is a list of montages to randomly use, this will override "StunAnimationLoop"

### Functions
![image](https://user-images.githubusercontent.com/48155922/226831064-01045a09-9a83-495c-b629-fe6979bd2655.png)

## Trace Occlusion

When controlled by a player, the character will trace visibility between the camera and the character. When colliding with a visual component (ie. static mesh) affected by a UTDRL_CameraOcclusionComponent, the visual component will be hidden. When the component traced is not affected by such component, a post process outliner can be used to keep track of the character's silhouette.

![image](https://user-images.githubusercontent.com/48155922/226820378-9fa86297-d1de-432f-93ac-2e6f2657d4d1.png)

**Use Camera Occlusion Trace**: Should enable the system?

**Use Camera Occlusion PostProcess**: Should use the PostProcess outliner?

**Start Forward Offset**: Forward offset from the camera when start tracing for occlusion

**Size Factor**: Size factor of the occlusion box (width and height)

**Trace Channels**: List of channels to trace for occlusion

**PostProcess Avoid**: List of classes to avoid when deciding if the system should enable the PostProcess outliner.

![image](https://user-images.githubusercontent.com/48155922/226828788-ee0d3f60-0bb8-4814-afaf-1e9df61064b7.png)

## PostProcess
The global PostProcess is customizable but in order to work properly, it should follow the example model contained in the plugin folder:

![image](https://user-images.githubusercontent.com/48155922/226829026-b61ed0c0-756f-4163-a86e-bb2f65adbc6d.png)

PostProcess for:
* Outlines
* Sight Mask

![image](https://user-images.githubusercontent.com/48155922/226829447-d8b21f60-1a72-4a7c-9ae8-e56cf64c6aa0.png)

## Health
Currently, the only variable related to the health is the MaxHealth float value. Il will determinate the max health a character can have.
Used to set the Current Health on spawn and place a limit when the character gets healed.

![image](https://user-images.githubusercontent.com/48155922/226830099-f048b643-86b5-4f1e-bffa-1d776ffa5455.png)

### Functions 
![image](https://user-images.githubusercontent.com/48155922/226831334-0ff2cdcc-8e57-4857-af2d-5eb07774d28c.png)
![image](https://user-images.githubusercontent.com/48155922/226831454-c6ba15cf-b982-4fc5-ae6e-00cd10cf97eb.png)


