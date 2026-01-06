<p align="center">
    ⬅️
     Previous: <a href="https://github.com/sh4rkman/SquadCalc/wiki/Deducing-Altitude">Deducing Altitude</a>
     &nbsp;&nbsp; &bull; &nbsp;&nbsp;
     Next: <a href="https://github.com/sh4rkman/SquadCalc/wiki/Deducing-Spread">Deducing Spread</a>
     ➡️
    <br><br>
    <img src="https://github.com/user-attachments/assets/753e7015-d9b0-4df9-9ec6-f8956a6509c0">
    <br><br>
</p>



Now that we know the distance, and the height difference between weapon and target, we can jump into [Projectile Motion calculations](https://en.wikipedia.org/wiki/Projectile_motion). Lets focus on the "Angle θ required to hit a (x, y) coordinate".



## Formula

[From Wikipedia](https://en.wikipedia.org/wiki/Projectile_motion#Angle_%CE%B8_required_to_hit_coordinate_(x,_y)), to hit a target at range x and altitude y when fired from (0,0) and with initial speed v the required angle(s) of launch θ are:   

$`θ = \arctan{( \dfrac{v^2 + \sqrt{ v^4 - g  \times (g  \times x² + 2  \times y  \times v²) }}{g \times x} )} `$

where  : 
* `g` is the ingame gravity (9.78)
* `v` is the weapon velocity, which we can find in the SDK
* `x` the distances between weapon and target _(previously discussed [here](https://github.com/sh4rkman/SquadCalc/wiki/Deducing-distance-and-bearing#finding-distance))_  
* `y` the height difference between weapon and target _(previously discussed [here](https://github.com/sh4rkman/SquadCalc/wiki/Deducing-Altitude#steps-to-determine-height))_  

> Note about the gravity value use by squadcalc :  
The SquadSDK gravity is in reality set to `9.8`, but i found out over hours of testing that using 9.78 is way more precise. If you find out why, reach me out!

## Application

For our previous example, we found that weapon and target are 632.46m from each others, let's simplify and say there is no height difference :
* x = 632.46
* y = 0

Using the gravity (9.78) and velocity (110m/s) found in the SDK for regular mortars we now have : 

$`θ = \arctan{( \dfrac{110^2 + \sqrt{ 110^4 - 9.78 \times (9.78 \times 632.46^2 + 2 \times 0 \times 110^2)}}{9.78 \times 632.46} )} `$   

$`θ = \arctan{( \dfrac{110^2 + \sqrt{ 110^4 - 9.78 \times (9.78 \times 632.46^2})}{9.78 \times 632.46} )} `$  

$`θ ≃ 1.305 rad ≃ 1327 mil ≃ 74.8° `$   

That's our weapon elevation !

***

## High / Low angles

For every weapon and target solution, there is two firing solutions available : 
1. a "high" angle, between 45° and 90°
2. a "low" angle, between 0° and 45°

Some weapons in Squad are locked ingame into a high angle, regular mortars for example can only shoot from 45° to 88.8°. But most vehicles can also be tilted or can already by default shoot at low angles.

![image](https://github.com/user-attachments/assets/74aa7636-eda9-4350-9fe0-f3b6d8f00c33)  
_same initial velocity, two firing solutions._


The wikipedia article isn't clear about it but the formula it gives only results in high angles, when in fact there is two formulas : 

$`θ_{high} = \arctan{( \dfrac{v^2 + \sqrt{ v^4 - g  \times (g  \times x² + 2  \times y  \times v²) }}{g \times x} )} ≃ 1.305 rad ≃ 1327 mil ≃ 74.8° `$  

and  

$`θ_{low} = \arctan{( \dfrac{v^2 - \sqrt{ v^4 - g  \times (g  \times x² + 2  \times y  \times v²) }}{g \times x} )} ≃ 0.2683 rad ≃ 273 mil ≃ 15.3° `$  


We now have the ability to calculate firing solution for high angles (regular mortars, m121) but also for weapons with more direct fire (UB32, GRAD).
We can now even choose what angle we want to shoot a weapon !


<p align="center">
    <br><br>
    ⬅️
     Previous: <a href="https://github.com/sh4rkman/SquadCalc/wiki/Deducing-Altitude">Deducing Altitude</a>
     &nbsp;&nbsp; &bull; &nbsp;&nbsp;
     Next: <a href="https://github.com/sh4rkman/SquadCalc/wiki/Deducing-Spread">Deducing Spread</a>
     ➡️
</p>