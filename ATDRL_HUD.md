Parent: [AHUD](https://docs.unrealengine.com/5.1/en-US/API/Runtime/Engine/GameFramework/AHUD/)

***

This class is used to handle local player's HUD.
It has 5 fundamental Native Blueprint Events

## Create in Game UI
This event fires when the player's HUD should be generated.

![image](https://user-images.githubusercontent.com/48155922/226859120-65d3878e-9c49-463f-b520-278cecb19279.png)

## UI Updates

### Set Slots Amount
Fires when the number of inventory slots is modified.

### Select Slot UI
Fires when the selected slot is changed

### Refresh Icons
Fires when one or multiple inventory entries are modified and will refresh each icon

### Refresh Ammo Slot
Fires when a firearm changes its ammo count (ie. when it fires or reloads)

![image](https://user-images.githubusercontent.com/48155922/226859031-3c6a9862-56ce-43fe-8a74-4f861b3d6579.png)

## Widget Blueprints
There is no restriction on Widget classes, you can build your own starting from examples contained in the plugin, or adapt existing ones.