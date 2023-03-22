The main character class!
You can use it for both AI and Players, this allow a very wide rage of game mechanics involving possessing characters.

## Inventory
The main inventory is expressed as the action bar. Each item stored in this inventory is present as an actual actor in the scene. Using this setup, this project allow you to have passive effects from those assets while playing.

`Imagine an item which will heal the character each X seconds. You can write this function and setup the timer directly into the item class itself.`

![image](https://user-images.githubusercontent.com/48155922/226803830-bf9799fc-ba47-420a-9a0d-4ce9c96c97d2.png)

Inventory slots can be set and modified, the max amount is 256 since the variable is [uint8](https://docs.unrealengine.com/5.1/en-US/ProgrammingAndScripting/GameplayArchitecture/Properties/).

**Default Weapon Class** is the Main Weapon for a given character. By default the main weapon for this project is “**Fists**”, but you might want something different like in _Fortnite_, where the equivalent would be the [Pickaxe](https://fortnite.fandom.com/wiki/Harvesting_Tools). This weapon can’t be dropped and will disappear with the character after death.

**Item Trace Radius** will determinate the area around the target for a pickup interaction.

**Trace for Items Channels** is the list of trace channels to test for items around the player.

![image](https://user-images.githubusercontent.com/48155922/226805517-187be0f7-0c3c-4bf6-a070-ba26f5700f4b.png)

## Abilities
This character natively integrates the [Gameplay Ability System](https://docs.unrealengine.com/5.0/en-US/gameplay-ability-system-for-unreal-engine/)  and uses it for assigning or denying any native input.

![image](https://user-images.githubusercontent.com/48155922/226806037-5af6f5e6-eb74-4527-83eb-7f568229eb93.png)

Abilities are fully exposed to blueprints, the system can easily be expanded or modified. To give an idea of what can be done with this system, there is an ability for each native input of this character. Each Ability has been created using blueprints and custom C++ functions.

![Example Drop](https://user-images.githubusercontent.com/48155922/226807126-876e0920-ae6a-43e6-9cdf-1692b1e865dc.png)
 
**Default Attribute Effect** is a [Gameplay Effects](https://docs.unrealengine.com/5.1/en-US/gameplay-attributes-and-gameplay-effects-for-the-gameplay-ability-system-in-unreal-engine/) applied to the character when it spawns. (C++ is required for _Gameplay Attributes_, for this reason it's not used as core system).

## Movements
The native movement component for this character is UTDRL_CharacterMovementComponent with two main new features:
An alternative walking speed and a dash action.

![image](https://user-images.githubusercontent.com/48155922/226810698-1d31b01b-bdbc-4e22-a1b7-6fd9dfb91e22.png)

### Alternative Walking
Switching from Speed A to Speed B is replicated through flags, therefore it's correctly replicated without lag. 

![image](https://user-images.githubusercontent.com/48155922/226811486-ba54e0b8-76ef-43b9-a7a4-ebfedbd2d988.png)


### Dash Action

**MaxDash**: The character can perform multiple dashes before waiting for recharge. Each time the character uses a dash, the recharge timer will restart.

**Dash Ground Test Channels**: When dashing, the system will trace the ground to correctly rotate direction accordingly with the ground slope. This is the list of collision channels to trace.

**Dash Speed**: Movement speed while dashing.

**Dash Acceleration**: Movement acceleration while dashing.

**Dash Length**: How long should dash? (in ms)

**Dash Countown**: Time needed before dash is recharge.

**Dash Force**: Force to apply to any physics simulated actor in front to the character while dashing.

**Trace for Actors Push Channels**: This is the list of collision channels to trace in front of the character while dashing.

**Dash Effects**: Visual and Sound effects to spawn when dashing.

![image](https://user-images.githubusercontent.com/48155922/226811634-18c26808-4f85-432e-afd9-c30fe4fe3124.png)

