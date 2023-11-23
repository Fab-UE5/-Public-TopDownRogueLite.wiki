Parent: [AActor](https://docs.unrealengine.com/5.1/en-US/API/Runtime/Engine/GameFramework/AActor/)

***

This is the base class to use for any type of grenade you'd like to implement. 

## GrenadeStaticData

Similarly to other classes (i.e. [ATDRL_Item](https://github.com/Klian326/-Public-TopDownRogueLite/wiki/ATDRL_Item#static-data-structure)) this class implement a set of static information about the grenade class.

![image](https://github.com/Klian326/-Public-TopDownRogueLite/assets/48155922/ef40ab87-f68b-4003-a825-fbbf5e57fb8f)

![Icon_Name](https://github.com/Klian326/UnrealDocResources/assets/48155922/c593a170-f382-41f7-a32d-b4d02c08bcb8) **Name**: Display name for this object

![Icon_Float](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/594a34a8-a22c-41ee-b735-008ad1d199f9) **MaxArchDistance**: Max distance the the player can reach with a parabolic throw. If the cursor's distance from player is greater than this value, a linear throw will be used instead.

![Icon_Float](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/594a34a8-a22c-41ee-b735-008ad1d199f9) **MaxForce**: Max force to apply, this will be scaled by the character's throwing multiplier value

![Icon_SoftPtr](https://github.com/Klian326/UnrealDocResources/assets/48155922/1b6c44c2-a365-4798-a651-f2a3b637801c) **Icon**: Icon used for UI (Soft Pointer)

![Icon_Pointer](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/b0fe1b1f-058f-4395-8100-18552b44ba64) **Preview Mesh**: Grenade preview mesh, used while the character's holding the grenade in its hand

![Icon_Name](https://github.com/Klian326/UnrealDocResources/assets/48155922/c593a170-f382-41f7-a32d-b4d02c08bcb8) **Socket**: The socket this item will be attached to when equipped

![Icon_Float](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/594a34a8-a22c-41ee-b735-008ad1d199f9) **Delay**: Time delay between receiving the input and actually throw this grenade. Used to calibrate animations independently.

**Throw Montage**: Throwing action animation montage.

![Icon_Float](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/594a34a8-a22c-41ee-b735-008ad1d199f9) **Time Adjustment**: Used to anticipate or delay the throwing animation.

![Icon_Float](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/594a34a8-a22c-41ee-b735-008ad1d199f9) **Lifetime**: Time before exploding (start when the grenade is thrown)

![Icon_Class](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/3e55b4b3-1df8-4ecf-b107-a11277ccd3fb) **Persistent Effect**: Class to spawn after the explosion. Used for effects persisting in the game after the main grenade actor exploded and is removed, like fire.

![Icon_Pointer](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/b0fe1b1f-058f-4395-8100-18552b44ba64) **Trail Effect**: Grenade trail effect (Niagara)

![Icon_Pointer](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/b0fe1b1f-058f-4395-8100-18552b44ba64) **Explosion Effect**: Grenade explosion effect (Niagara)

![Icon_Pointer](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/b0fe1b1f-058f-4395-8100-18552b44ba64) **Explosion sound effect**: Grenade explosion sound effect

## Blueprint Examples

![image](https://github.com/Klian326/-Public-TopDownRogueLite/assets/48155922/816260f2-b39d-45d3-bab1-830e4539fc4a)

### Glowstick
![image](https://github.com/Klian326/-Public-TopDownRogueLite/assets/48155922/660eb534-d123-4431-9ac4-515ff842150f)

It's just a ATDRL_GrenadeBase with a light attached to it.

### Grenade Base
![image](https://github.com/Klian326/-Public-TopDownRogueLite/assets/48155922/e40ea667-bcfd-4121-8b7e-8904a264ef63)

Most basic grenade class you can think of. When exploding, it will apply a radial damage and a radial field (used to trigger chaos destructions)

### Molotov
![image](https://github.com/Klian326/-Public-TopDownRogueLite/assets/48155922/f6412174-de43-42a9-8f10-6f5b62159beb)

Very similar to Grenade Base, but this class overrides the explosion timer and triggers the explosion on hit event.
It will also spawn the persistent class "fire"

