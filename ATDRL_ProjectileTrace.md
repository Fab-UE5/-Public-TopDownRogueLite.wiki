Parent: [ATDRL_ProjectileBase](https://github.com/Klian326/-Public-TopDownRogueLite/wiki/ATDRL_ProjectileBase)

***
The projectile will trace each Tick and the trace distance is determined by the time passed between two ticks. You modify the actor's tick directly if you need to save performance, otherwise the only thing you'll need to tweak is the projectile speed!
Mathematically, if your projectile is travelling 1m/s (1mm/ms) and your frame time is 8.33 (120fps) then you'll need to multiply the speed by the time past, 1 mm/ ̶m̶s̶ * 8.33 ̶m̶s̶ = 8.33mm is the distance traced between two frames.

image.png

![image](https://user-images.githubusercontent.com/48155922/227108014-eade2981-7776-4dfd-b19e-e5594d92e387.png)

* **Trace Radius**: Collision radius for this projectile (always a sphere)
* **Trace Speed**: Travelling speed for this projectile (will determinate trace length each tick, faster = longer)
* **Bullet Trail**: Bullet Trial Niagara VFX
* **Trace Channels**: Channels this projectile should trace against