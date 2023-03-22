Parent: [UActorComponent](https://docs.unrealengine.com/5.1/en-US/API/Runtime/Engine/Components/UActorComponent/)

***

This component will handle the sight visualization for the character.
The system will trace the space in front of the character. With the resulting hit collisions, a series of triangles are drawn on a runtime texture. This texture is then used in the [Global PostProcess](https://github.com/Klian326/-Public-TopDownRogueLite/wiki/ATDRL_Character#postprocess) material.

![image](https://user-images.githubusercontent.com/48155922/226841011-41af26d6-b5c1-4774-a639-0c098f03cc20.png)

## Data Structure
The following is a structure parameter used to control the component.

![image](https://user-images.githubusercontent.com/48155922/226839748-72d68970-8631-47fd-976e-de310862306a.png)

* **Trace Channels**: Channels the system should test for sight drawing, defaults are "WorldStatic" and "WorldDynamic"
* **Sight Angle**: Angle to trace relative to the character forward direction.
* **Sub Angles**: SubAngles to trace, increasing this value will increase the trace resolution but it will be more demanding on the CPU
* **MaxDistance**: Max distance to trace
* **Collector**: Collector used to collect parameters about sight and use them in the Global PostProcess material
* **Texture Resolution**: CanvasRenderTarget texture resolution used
* **Canvas**: CanvasRenderTarget used to draw the sight area
* **Area Scale**: Used to tweak the area affected by the Canvas in the real world. In other words, increasing this value will increase the margin around the character, preventing the canvas to be drawn multiple times on screen.
* **Use Hide Actors Based on Class**: Should hide a list of actor classes and make them visible only if they're in the sight cone?
* **Tick Trace for Actors Every**: Time delay between actors visibility traces
* **Trace Body Relative Scale**: When tracing for actors, the system will use the character's capsule as base shape, its size will be multiplied by this value (radius and height)
* **Test Radius Around Owner**: Area to trace around the actor (any direction, used for proximity)
* **Hide Classes**: List of classes to hide and show on sight
* **Trace for Actors Channels**: Channels to trace when the system is looking for hidden classes in the sight cone

![image](https://user-images.githubusercontent.com/48155922/226851890-df78f920-0c9a-4884-aa20-993cff4065d1.png)
