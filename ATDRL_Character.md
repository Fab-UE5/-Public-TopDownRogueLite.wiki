The main character class!
You can use it for both AI and Players, this allow a very wide rage of game mechanics involving possessing characters.

## Inventory
The main inventory is expressed as the action bar. Each item stored in this inventory is present as an actual actor in the scene. Using this setup, this project allow you to have passive effects from those assets while playing.

`Imagine an item which will heal the character each X seconds. You can write this function and setup the timer directly into the item class itself.`

![image](https://user-images.githubusercontent.com/48155922/226803830-bf9799fc-ba47-420a-9a0d-4ce9c96c97d2.png)

Inventory slots can be set and modified, the max amount is 256 since the variable is [uint8](https://docs.unrealengine.com/5.1/en-US/ProgrammingAndScripting/GameplayArchitecture/Properties/).

**Default Weapon Class** is the Main Weapon for a given character. By default the main weapon for this project is “**Fists**”, but you might want something different like in _Fortnite_, where the equivalent would be the [Pickaxe](https://fortnite.fandom.com/wiki/Harvesting_Tools). This weapon can’t be dropped and will disappear with the character after death.