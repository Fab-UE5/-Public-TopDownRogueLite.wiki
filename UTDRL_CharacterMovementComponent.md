Parent: [UCharacterMovementComponent](https://docs.unrealengine.com/5.1/en-US/API/Runtime/Engine/GameFramework/UCharacterMovementComponent/)

***

## Movements
This is the native movement component for [ATDRL_Character](https://github.com/Klian326/-Public-TopDownRogueLite/wiki/ATDRL_Character) with two main new features:
An alternative walking speed and a dash action.

![image](https://user-images.githubusercontent.com/48155922/226810698-1d31b01b-bdbc-4e22-a1b7-6fd9dfb91e22.png)

### Alternative Walking
Switching from Speed A to Speed B is replicated through flags, therefore it's correctly replicated without lag. 

![image](https://user-images.githubusercontent.com/48155922/226811486-ba54e0b8-76ef-43b9-a7a4-ebfedbd2d988.png)


### Dash Action

**MaxDash**: The character can perform multiple dashes before waiting for recharge. Each time the character uses a dash, the recharge timer will restart.

**Dash Ground Test Channels**: When dashing, the system will trace the ground to correctly rotate direction accordingly with the ground slope. This is the list of collision channels to trace.

**Dash Speed**: Movement speed while dashing.

**Dash Acceleration**: Movement acceleration while dashing.

**Dash Length**: How long should dash? (in sec)

**Dash Countown**: Time needed before dash is recharge.

**Dash Force**: Force to apply to any physics simulated actor in front to the character while dashing.

**Trace for Actors Push Channels**: This is the list of collision channels to trace in front of the character while dashing.

**Dash Effects**: Visual and Sound effects to spawn when dashing.

![image](https://user-images.githubusercontent.com/48155922/226811634-18c26808-4f85-432e-afd9-c30fe4fe3124.png)