Parent: [AActor](https://docs.unrealengine.com/5.1/en-US/API/Runtime/Engine/GameFramework/AActor/)

***

# General

This class will refill the character's weapon with ammo.

The weapon must be equipped in order to be refilled.

The event is triggered by overlapping the collision area.

![image](https://user-images.githubusercontent.com/48155922/227098986-a2bf414d-aabc-4e2f-a60b-e4dedf4b6cbe.png)

## Refill

It has 3 ways to refill the equipped weapon:

* **Percentage**: will refill a certain %, based on the Max Ammo the weapon can carry (excluding the magazine)
* **Exact**: will refill an exact amount of bullets limited to the Max Ammo the weapon can carry
* **Full**: will entirely refill the weapon based on the Max Ammo the weapon can carry

***

![image](https://user-images.githubusercontent.com/48155922/227098260-a2b90323-1f2e-40f4-a7e9-da534a7494ee.png)

![image](https://user-images.githubusercontent.com/48155922/227098834-d7442ab1-72c4-445d-8432-a455e94e8349.png)

![image](https://user-images.githubusercontent.com/48155922/227098858-17414103-0df8-4a01-8147-666d9417fcda.png)

***

* **AmmoTag**: used to pair the ATDRL_Ammo with any [ATDRL_Firearm](https://github.com/Klian326/-Public-TopDownRogueLite/wiki/ATDRL_Firearm). You won't pickup these ammo unless the weapon matches this tag.

![image](https://user-images.githubusercontent.com/48155922/227099217-d7790193-5258-4465-b9bc-6be00216d086.png)

* **Refill Method**: which method should be used as described above
* **Refill Percentage**: % to refill
* **Refill Exact**: exact amount of bullets to refill