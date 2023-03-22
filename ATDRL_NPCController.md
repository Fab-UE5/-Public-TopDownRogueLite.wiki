Parent: [AAIController](https://docs.unrealengine.com/5.1/en-US/API/Runtime/AIModule/AAIController/)

***

This is the main controller class for AIs, it has a simple setup and it can interact with any Behavior Tree.

# AIController

![image](https://user-images.githubusercontent.com/48155922/227058669-d189bdd2-f483-4af9-840f-05bf9148c054.png)

* **VariablesName**: list of blackboard key names used to control the Behavior Tree for basic game mechanics

`AlertState is a uint8 variable used to identify the AI level of alert, you can use any custom Enum`

![image](https://user-images.githubusercontent.com/48155922/227059613-fcb3894f-c0bc-4457-8534-14208dba35ec.png)

![image](https://user-images.githubusercontent.com/48155922/227060696-aad78e8b-0946-4967-95fe-d470aaff8f06.png)

`MobilityState is a uint8 variable used to identify the AI mobility state, you can use any custom Enum`

![image](https://user-images.githubusercontent.com/48155922/227060797-8f1afbd0-30ca-4779-b67f-153e9142a9db.png)

![image](https://user-images.githubusercontent.com/48155922/227059756-1f4c8821-2084-4ecf-bd56-da625f090206.png)

`PatrolTarget is an Actor Pointer variable used to identify the actor to patrol while waiting for any other state`

![image](https://user-images.githubusercontent.com/48155922/227060859-052c9ddd-16a9-4ed8-8c9b-f4234ffea6c2.png)

`AISplineToolRandomPoints is a bool variable used to notify the system that it should randomly pick points on the assigned AISplineTool instead of following their natural order`

![image](https://user-images.githubusercontent.com/48155922/227060981-c55bbbb0-cd28-4de5-8c8e-dcdd35fe2145.png)

`AlertThreat is an Actor Pointer variable used to identify the actor to attack`

![image](https://user-images.githubusercontent.com/48155922/227061093-50c2b4d7-5457-4173-984a-5f69c3639a9e.png)

* **Animations**: this is a list of animations used in the Behavior Tree to select random montages and decorate the AI actions while IDLE. Each entry is a UAIAnimMontageContainer instance.

![image](https://user-images.githubusercontent.com/48155922/227062226-d9cce703-a448-42f4-b45f-13fe7ade6de7.png)

# AlertLevelTimer

This is a native timer cycle to reduce the value of AlertState on the blackboard.

![image](https://user-images.githubusercontent.com/48155922/227063006-1e4cf16a-3b3e-456b-a923-af435dfbf908.png)

* **Default Time for Each Alarm Level**: time the system will wait for any level before reducing it.

* **Time for Each Alarm Level**: overrides the "Default Time for Each Alarm Level" value. The entry index must follow the Alert Order. For example, index 0 will be chosen while transitioning from Level 1 to Level 0. Index 1 for transitioning from Level 2 to Level 1 and so on...

![image](https://user-images.githubusercontent.com/48155922/227063177-13a4c720-2b06-4825-9f47-710c92278bb7.png)
