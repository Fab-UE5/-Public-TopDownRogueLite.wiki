Parent: [UActorComponent](https://docs.unrealengine.com/5.3/en-US/API/Runtime/Engine/Components/UActorComponent/)

***

This is the main component used to manage grenades for each character.

## Variables
![image](https://github.com/Klian326/-Public-TopDownRogueLite/assets/48155922/5d517580-8a28-4b2a-a4d1-0828c1bd4315)

![Icon_Int32](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/48ccc5d3-6c60-497e-b918-bb7d90c59fcc) **Limit on Classes**: Limits the amount of different classes the character can carry

![Icon_Array_Struct](https://github.com/Klian326/UnrealDocResources/assets/48155922/e4580ed5-4507-4262-bc9a-7b46f49c633a) **Pouch Limits**: List of classes and the relative carrying limit

## Functions

![image](https://github.com/Klian326/-Public-TopDownRogueLite/assets/48155922/7421bc2d-d19f-4840-af79-0d93ff51f010)

v͟o͟i͟d͟ **Add Grenade to Pouch List**: Add specified class and amount to this grenade pouch, any excess will be removed from the game (use in combination with CanAddGrenadeByClass if you want to manage any excess)

![Icon_Bool](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/e01833b4-e61e-46cc-925f-050b7dc798e7) **Can Add Grenade by Class**: Perform a series of checks based on the user's preferences to determine if a given class can be added, will return excess and which slot index would be used

![Icon_Int32](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/48ccc5d3-6c60-497e-b918-bb7d90c59fcc) **Get Amount Grenades of Class**: Return the amount of grenades for a specified class, will return 0 even if the class can't be found

![Icon_Int32](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/48ccc5d3-6c60-497e-b918-bb7d90c59fcc) **Get Grenade Available Slots Count**: Return the amount of slots that can be occupied by picking up new grenade classes (-1 when no limit)

![Icon_Array_Int](https://github.com/Klian326/UnrealDocResources/assets/48155922/26cac3aa-897c-4525-ab07-dbf1ae0dad06) **Get Grenade Pouch Amounts**: Return the list of quantities for each class found in this pouch

![Icon_Array_Class](https://github.com/Klian326/UnrealDocResources/assets/48155922/6a9fcce8-5a2d-427f-a78a-ca2229904371) **Get Grenade Pouch Classes**: Return the list of classes found in this pouch

![Icon_Int32](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/48ccc5d3-6c60-497e-b918-bb7d90c59fcc) **Get Grenade Pouch Limit by Class**: Return the max amount of grenades the character can carry for a given class

![Icon_Array_Struct](https://github.com/Klian326/UnrealDocResources/assets/48155922/e4580ed5-4507-4262-bc9a-7b46f49c633a) **Get Grenade Pouch List**: Return the list of grenades in this pouch, includes available amount for each class

![Icon_Int32](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/48ccc5d3-6c60-497e-b918-bb7d90c59fcc) **Get Grenade Slots Count**: Return the amount of slots currently occupied by grenades (-1 is none)

![Icon_Int32](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/48ccc5d3-6c60-497e-b918-bb7d90c59fcc) **Get Grenade Slots Index by Class**: Return the grenade slot index, if found. Otherwise will return -1

![Icon_Int32](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/48ccc5d3-6c60-497e-b918-bb7d90c59fcc) **Get Grenade Total Count**: Return the total count of grenades in this grenade pouch

![Icon_Bool](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/e01833b4-e61e-46cc-925f-050b7dc798e7) **Has Any Grenade of Class**: Return true if the specified class can be found in this pouch

v͟o͟i͟d͟ **Remove Grenades from Pouch**: Will remove a certan amount of grenades from this pouch, by the specified amount

## Blueprint Examples

![image](https://github.com/Klian326/-Public-TopDownRogueLite/assets/48155922/680ace56-9123-4271-b6bb-e5a36c314a31)

![image](https://github.com/Klian326/-Public-TopDownRogueLite/assets/48155922/c4a2f2f0-ae63-4bf4-9188-88d42b14b03b)

![image](https://github.com/Klian326/-Public-TopDownRogueLite/assets/48155922/19b5f241-1fa8-4be6-b48c-9eba88210a31)

