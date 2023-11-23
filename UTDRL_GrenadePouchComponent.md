Parent: [UActorComponent](https://docs.unrealengine.com/5.3/en-US/API/Runtime/Engine/Components/UActorComponent/)

***

This is the main component used to manage grenades for each character.

## Variables
![image](https://github.com/Klian326/-Public-TopDownRogueLite/assets/48155922/5d517580-8a28-4b2a-a4d1-0828c1bd4315)

![Icon_Int32](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/48ccc5d3-6c60-497e-b918-bb7d90c59fcc) **Limit on Classes**: Limits the amount of different classes the character can carry

![Icon_Array_Struct](https://github.com/Klian326/UnrealDocResources/assets/48155922/e4580ed5-4507-4262-bc9a-7b46f49c633a) **Pouch Limits**: List of classes and the relative carrying limit

## Functions

![image](https://github.com/Klian326/-Public-TopDownRogueLite/assets/48155922/7421bc2d-d19f-4840-af79-0d93ff51f010)

**Add Grenade to Pouch List**: Add specified class and amount to this grenade pouch, any excess will be removed from the game (use in combination with CanAddGrenadeByClass if you want to manage any excess)

**Can Add Grenade by Class**: Perform a series of checks based on the user's preferences to determine if a given class can be added, will return excess and which slot index would be used

**Get Amount Grenades of Class**: Return the amount of grenades for a specified class, will return 0 even if the class can't be found

**Get Grenade Available Slots Count**: Return the amount of slots that can be occupied by picking up new grenade classes (-1 when no limit)

**Get Grenade Pouch Amounts**: Return the list of quantities for each class found in this pouch

**Get Grenade Pouch Classes**: Return the list of classes found in this pouch

**Get Grenade Pouch Limit by Class**: Return the max amount of grenades the character can carry for a given class

**Get Grenade Pouch List**: Return the list of grenades in this pouch, includes available amount for each class

**Get Grenade Slots Count**: Return the amount of slots currently occupied by grenades (-1 is none)

**Get Grenade Slots Index by Class**: Return the grenade slot index, if found. Otherwise will return -1

**Get Grenade Total Count**: Return the total count of grenades in this grenade pouch

**Has Any Grenade of Class**: Return true if the specified class can be found in this pouch

**Remove Grenades from Pouch**: Will remove a certan amount of grenades from this pouch, by the specified amount