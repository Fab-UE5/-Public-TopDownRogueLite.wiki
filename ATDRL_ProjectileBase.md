Parent: [AActor](https://docs.unrealengine.com/5.1/en-US/API/Runtime/Engine/GameFramework/AActor/)

***

This is the base class for any projectile used by [ATDRL_Firearm](https://github.com/Klian326/-Public-TopDownRogueLite/wiki/ATDRL_Firearm).

# Projectile Static Data Structure

![image](https://user-images.githubusercontent.com/48155922/227107158-99495b85-ab0f-4e50-a0a3-e691a4857969.png)

* **Instances**: Number of instances or traces to spawn
* **Trajectory Variance**: Trajectory variance between instances (randomized direction)
* **Lifetime**: Max time this projectile can operate before being destroyed
* **Damage**: Base damage to apply when hit something
* **Hit Loudness**: Noise loudness when this projectile hit something
* **Hit Noise Tag**: Noise tag for AIPerception management
* **Damage Type**: Damage type to apply
* **Hit VFXs**: Hit VFXs list to use on Hit

### Projectile sound effect and Muzzle VFX
![image](https://user-images.githubusercontent.com/48155922/230240248-bfb97f30-56f3-4c7b-94b6-d7235b0d653a.png)