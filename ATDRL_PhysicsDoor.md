Parent: Parent: [AActor](https://docs.unrealengine.com/5.1/en-US/API/Runtime/Engine/GameFramework/AActor/)

***

![image](https://user-images.githubusercontent.com/48155922/227092143-5b682d39-a2f7-45ba-8518-bb92ba554b8a.png)

Physically simulated (and replicated) doors. They’re optimized and won’t simulate physics unless a specified actor class (you can set a list of classes) is overlapping this actor’s trigger volume. They can be locked/unlocked runtime.

## Variables 

![image](https://user-images.githubusercontent.com/48155922/227092032-11a80d84-2363-4c9a-9953-527a1b8ae557.png)

* **Start Locked**: this door should start locked
* **Activation Classes**: class filter for the Activation Area
* **Collision Profile Name Open**: collision profile name to apply when the door is open
* **NavClass Open**: NavClass to use on the NavMesh  when open
* **Collision Profile Name Close**: collision profile name to apply when the door is close
* **NavClass Close**: NavClass to use on the NavMesh  when close

## Functions

![image](https://user-images.githubusercontent.com/48155922/227094677-5a0d83d1-4ad2-41db-bd5a-462be320019d.png)

