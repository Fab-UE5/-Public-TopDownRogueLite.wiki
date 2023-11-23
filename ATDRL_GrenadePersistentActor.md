Parent: [AActor](https://docs.unrealengine.com/5.1/en-US/API/Runtime/Engine/GameFramework/AActor/)

***

World persistent actor, spawned after the explosion (i.e. Fire)

## Fire Example (Blueprint)
### Blueprint Variables (*except LifeTime)
![image](https://github.com/Klian326/-Public-TopDownRogueLite/assets/48155922/413372ff-342c-4fd5-8b18-f074abe920d8)
### Particle Data
Thanks to the Niagara System it is possible to gather many different data about the ongoing simulation, and use them into your blueprint. In this case, it's been used a callback function to expose the position of each individual particle.

![image](https://github.com/Klian326/-Public-TopDownRogueLite/assets/48155922/cf49bac7-1449-47cc-9af1-5294724e93ec)

Data is exposed to blueprints by the "Receive Particle Data" event, which will fire accordingly to the value you set for "Delay Between Data Exports" parameter (Niagara System)

![image](https://github.com/Klian326/-Public-TopDownRogueLite/assets/48155922/8228b7a6-57f7-42e0-b563-8feade6f3fdd)

Each data point is analyzed and the actual location is extrapolated (Trace for particle Damage blueprint function).

![image](https://github.com/Klian326/-Public-TopDownRogueLite/assets/48155922/756338a1-d3bd-416c-a343-9a2c90b2501f)

### Damage

Finally, each position is used to apply a radial damage.

![image](https://github.com/Klian326/-Public-TopDownRogueLite/assets/48155922/950a6775-fead-4773-904b-f3dae95cef49)
