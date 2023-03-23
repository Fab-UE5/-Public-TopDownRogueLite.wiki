Parent: [UActorComponent](https://docs.unrealengine.com/5.1/en-US/API/Runtime/Engine/Components/UActorComponent/)

***

# General

This component will interact with the Character's [Trace Occlusion System](https://github.com/Klian326/-Public-TopDownRogueLite/wiki/ATDRL_Character#trace-occlusion), hiding and unhiding components when occluding visibility.

You can directly assign this component to an [AStaticMeshActor](https://docs.unrealengine.com/5.1/en-US/API/Runtime/Engine/Engine/AStaticMeshActor/) and it will automatically affect the root mesh component.

![image](https://user-images.githubusercontent.com/48155922/227099658-1609d415-96c3-4129-88fb-57778757e11c.png)

You can also use blueprints to set one or multiple components.

![image](https://user-images.githubusercontent.com/48155922/227099905-e6a48158-876b-4d49-99aa-6388f6cbdfd8.png)

![image](https://user-images.githubusercontent.com/48155922/227099933-d960ce43-10e9-449f-b544-3e74530f7f25.png)

## Variables

* **Restore Timer**: time needed in order to restore visibility, after the occlusion is no longer happening.

![image](https://user-images.githubusercontent.com/48155922/227100613-3682e39d-0d8c-4e23-be3a-26308e9dde0b.png)

