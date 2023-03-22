Parent: [ATDRL_Weapon](https://github.com/Klian326/-Public-TopDownRogueLite/wiki/ATDRL_Weapon)

***

# Melee Static Data Structure

The Melee Static Data Structure contains all the important information about the Melee Weapon itself during the game.

![image](https://user-images.githubusercontent.com/48155922/226874830-16cc0da3-07a7-42b7-b047-aaa130fcbfa0.png)

* **AnimMontages**: AnimMontage to play, based on the character's movement direction. If there are multiple entries for the same direction, one will be selected randomly.
* **Damage**: Base damage to apply when hit
* **Delay**: Time to wait before start tracing after the animation started playing
* **TimeWindow**: Attack duration (will modify the animation play rate to fit this value + delay)
* **Countdown**: Time to wait before another melee attack can be performed
* **Loudness**: Noise loudness when attacking (but not hitting)
* **Hit Loudness**: Noise loudness when the attack hit something
* **Noise Tag**: Noise tag when attacking (used for AI perception)
* **Hit Noise Tag**: Noise tag when the attack hit something (used for AI perception)
* **Damage Type**: Damage Type to apply
* **Hit VFXs**: Hit Effects data table to use for this melee weapon when hit something. The list is based on [Physical Materials](https://docs.unrealengine.com/5.1/en-US/physical-materials-in-unreal-engine/#:~:text=Physical%20Materials%20are%20used%20to,applied%20to%20all%20physics%20objects.) and it's fully customizable.
* **Use Tag Filter**: it's used to filter trace bodies when melee weapon involves multiple bodies attached to different limbs of the character mesh. For example, when attacking with "Fists" you'd want to filter which hand is used for that particular attack. This allow that kind of filtering.

### Hit VFXs Data Table
![image](https://user-images.githubusercontent.com/48155922/226878013-11688a81-3e24-4ebb-8cad-d2bb2c01fd0b.png)

# Damage Bodies
These are Shape components used for melee attack tracing. You'll need to register them to be effective!

![image](https://user-images.githubusercontent.com/48155922/226883251-218bba0b-a2c2-40a4-b2a2-f52e04dd007d.png)

Supported shapes are:

* Box
* Sphere
* Capsule

![image](https://user-images.githubusercontent.com/48155922/226882671-b41b950e-a4c9-412d-bff0-eeb8fca3c7d7.png)

### Damage Body Attach Socket
You can set a custom socket/bone the collision component will be attached to, once it's equipped, by simply adding a tag to the component with the name of the socket in it.

![image](https://user-images.githubusercontent.com/48155922/226883781-9a01819f-38e8-4b3b-be65-d5094a308fb3.png)

![image](https://user-images.githubusercontent.com/48155922/226884645-3c370634-9f07-4f41-bb13-d3ede2ef1055.png)

### Primary Action - Attack
All the logics for the melee attack system are handle through C++ scripting, so you'll just need to handle the start and stop attack functions.

![image](https://user-images.githubusercontent.com/48155922/227025473-53056200-c61b-4605-9e2d-1a22e2cda8cf.png)

By default, in this template the Primary Action will trigger the main melee attack, while the Secondary and R actions are free and can be used to introduce new mechanics.

![image](https://user-images.githubusercontent.com/48155922/227026628-e7c08ef4-62d8-48a9-acfb-6dd65e9606aa.png)

## TraceFilter

 When multiple bodies are traced, but you want to filter them based on the animation playing ([ATDRL_Fists](https://github.com/Klian326/-Public-TopDownRogueLite/wiki/ATDRL_Fists) is an example) you can use [UTDRL_AUData_MeleeTraceFilter](https://github.com/Klian326/-Public-TopDownRogueLite/wiki/UTDRL_AUData_MeleeTraceFilter)