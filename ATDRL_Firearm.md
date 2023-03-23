Parent: [ATDRL_Melee](https://github.com/Klian326/-Public-TopDownRogueLite/wiki/ATDRL_Melee)

***

The firearm class is derived from the melee class, so your weapon can easily be an hybrid melee/firearm weapon.

# Firearm Static Data Structure

The Firearm Static Data Structure contains all the important information about the Melee Weapon itself during the game.

The main functionality of this class is spawning instances derived from the ATDRL_ProjectileBase, which will handle the damage event.

![image](https://user-images.githubusercontent.com/48155922/227043661-d8eba1aa-69d7-4452-acfb-61e584bce478.png)

* **AnimMontages**: AnimMontages to play for different actions (Primary, Secondary and Reload)
* **Projectile Class**: Projectile class to spawn (must derive from ATDRL_ProjectileBase)
* **Fire Rate**: Fire rate of this weapon. Fire rate means bullets/time, therefore increasing this value will slow down the weapon
* **Fire Delay**: Time to wait before spawning the bullet, after pulling the trigger
* **Burst**: Number of projectile sequentially spawned when fire. Can't be stopped, unless the magazine is empty. Set its value to 1 is the equivalent to a semi-auto weapon. Set its value to 0 is the equivalent to a full-auto weapon.
* **Max Ammo**: Max amount of ammo in the "bag"
* **Magazine Size**: Max amount of ammo in the magazine
* **Reload Time**: Time needed to reload this weapon
* **Loudness**: Noise loudness when firing (but not hitting, check the projectile class for that)
* **Noise Tag**: Noise tag when attacking (used for AI perception)
* **Ammo Tag**: Tag used to pair ammo pickup (see ATDRL_Ammo)

## Runtime variables

![image](https://user-images.githubusercontent.com/48155922/227049591-b633d402-1e9e-41be-a5d9-e7c7e85ab67d.png)

* **Ammunition**: Ammunition contained in the inventory [runtime]. Limited by "Max Ammo" (Firearm Static Data).
* **Magazine Ammunition**: Ammunition contained in the firearm's magazine [runtime]. Limited by "Magazine Size" (Firearm Static Data).

These variables are shown in the default HUD example ([Refresh Ammo Slot](https://github.com/Klian326/-Public-TopDownRogueLite/wiki/ATDRL_HUD#refresh-ammo-slot)):

![image](https://user-images.githubusercontent.com/48155922/227050382-5bea7ea2-99ca-47b2-8dde-8faadd89555e.png)

## Primary Action

By default, in this template the Primary Action will trigger the main fire cycle, depending on the firearm's setting (Full auto, Semi auto or Burst).

![image](https://user-images.githubusercontent.com/48155922/227095504-319185e4-dabf-429e-86d6-443350c475f9.png)

## Secondary Action

By default, in this template the Secondary Action will trigger the main melee attack.

![image](https://user-images.githubusercontent.com/48155922/227095557-d501d7e2-665e-4647-a102-33c18699da9b.png)

## RAction

By default, in this template the R Action will trigger the reload event.

![image](https://user-images.githubusercontent.com/48155922/227095622-bad765c9-97f1-4325-8488-e6fc17aaaacc.png)
