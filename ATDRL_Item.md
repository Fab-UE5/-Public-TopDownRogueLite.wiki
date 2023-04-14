Parent: [AActor](https://docs.unrealengine.com/5.1/en-US/API/Runtime/Engine/GameFramework/AActor/)

***

Base class for any Item.

# Static Data Structure
The Static Data Structure contains all the important information about the Item itself during the game.

![image](https://user-images.githubusercontent.com/48155922/226868336-bf753760-86f9-4937-beb3-e28d0cce61f6.png)

* **Name**: Display name for this object
* **Rarity**: Simple way to classify items
* **Icon**: Icon used for UI
* **Socket**: The socket this item will be attached to when equipped
* **Layer Anim Instance**: The layer animation Intance to link when this item is equipped.
* **Always Equip on Pickup**: Always equip this actor immediately when picked up, even if no inventory slot is selected
* **Skeletal Mesh**: When this parameter is set, a Skeletal Mesh component will be used instead of the default Static Mesh on equip
* **AnimBlueprint**: AnimBlueprint to assign to the item's skeletal mesh component (if any)
* **GASData**: List of abilities to add/remove when performing certain actions

# Static Item

You can set a ATDRL_Item as Static Item.

![image](https://user-images.githubusercontent.com/48155922/232169449-e9f8e909-9ad6-4a74-a2dc-8f36d2fc367a.png)

When an Item is set to Static it can't be picked up, it will fire the "Interacted" event instead! This is mainly intended for switches and static interactables!

![image](https://user-images.githubusercontent.com/48155922/230206959-175d9386-7dab-459a-9912-c90e30fe9e8b.png)

# Native Blueprint Events

These events are fired when a character interacts with an item

### Interacted
When the item is a Static Item and it's being interacted

![image](https://user-images.githubusercontent.com/48155922/232169400-b53f287c-8c50-45ae-948e-41ad1db997a0.png)

### Picked Up
When the item is being picked up

![image](https://user-images.githubusercontent.com/48155922/226865795-3ada31c6-378b-47f4-8c16-8098f0881036.png)

### Dropped
When the item is being dropped

![image](https://user-images.githubusercontent.com/48155922/226865908-278cdce5-7189-43ed-b2c4-ad690d4a88e9.png)

### Equipped
When the item is equipped

![image](https://user-images.githubusercontent.com/48155922/226865960-5d6c7e4b-c81a-432d-8507-a3dbc2804cd4.png)

### Holstered
When the item is unequipped or holstered

![image](https://user-images.githubusercontent.com/48155922/226866027-30620690-ff4d-47e4-bd39-9666a6cdfe24.png)

# Actions
These are the main 3 input action for any item.

### Primary Action
The primary action this actor will perform when receive the input

![image](https://user-images.githubusercontent.com/48155922/226866421-24813676-4cc0-434a-b69c-7abf473712c2.png)

### Secondary Action
The secondary action this actor will perform when receive the input

![image](https://user-images.githubusercontent.com/48155922/226866553-7daa942e-4d5b-4c70-af42-7ce75808450c.png)

### RAction
The third action this actor will perform when receive the input (intended for reloading firearms)

![image](https://user-images.githubusercontent.com/48155922/226866590-129ca476-75b7-4f02-81d9-9b977b94fa0c.png)

# Delegates

![image](https://user-images.githubusercontent.com/48155922/230188219-df35201d-f0a3-4c7d-a8c4-10096e8c65d5.png)

- OnInteract
- OnPickup
- OnDrop
- OnEquip
- OnHolster