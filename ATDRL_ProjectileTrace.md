Parent: [ATDRL_ProjectileBase](https://github.com/Klian326/-Public-TopDownRogueLite/wiki/ATDRL_ProjectileBase)

***
The projectile will trace each Tick and the distance traced is determined by the time passed between two ticks. You modify the actor's tick directly if you need to save performance, otherwise the only thing you'll need to tweak is the projectile speed!

![image](https://user-images.githubusercontent.com/48155922/229904962-86bf6a53-466a-439f-964d-46b415ff730b.png)

Mathematically, if your projectile is travelling 1m/s (1mm/ms) and your frame time is 8.33ms (120fps) then you'll need to multiply the speed by the time past:

`1 mm/ms * 8.33m̶s = 8.33mm `

8.33mm is the distance traced between two frames.

![image](https://user-images.githubusercontent.com/48155922/227108014-eade2981-7776-4dfd-b19e-e5594d92e387.png)

* **Trace Radius**: Collision radius for this projectile (always a sphere)
* **Trace Speed**: Travelling speed for this projectile (will determinate trace length each tick, faster = longer)
* **Bullet Trail**: Bullet Trial Niagara VFX
* **Trace Channels**: Channels this projectile should trace against

### Niagara trail effects exposed for parameters customizations
![image](https://user-images.githubusercontent.com/48155922/230240098-b31a908d-4fda-4560-8c09-bf91a70d7398.png)