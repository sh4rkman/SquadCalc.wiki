<p align="center">
    ⬅️
     Previous: <a href="https://github.com/sh4rkman/SquadCalc/wiki/Deducing-Spread">Deducing Spread</a>
     &nbsp;&nbsp; &bull; &nbsp;&nbsp;
     Next: <a href="https://github.com/sh4rkman/SquadCalc/wiki/Deducing-Time-Of-Flight">Deducing Time of Flight</a>
     ➡️
    <br><br>
    <img src="https://github.com/user-attachments/assets/409714ec-6fe1-43e2-af4b-c03bdb5bb39a">
</p>

## How does spash damage work in Squad

In Unreal Engine, damage falloff is a feature that reduces the damage a weapon or ability deals based on the distance between the source and the target.  

In summary:

1. Damage Falloff : Defines how damage decreases over distance. The bigger it is, the fastest the explosion stops doing damage.
2. Start Distance: The distance at which the damage begins to decrease.
3. End Distance: The distance at which the damage reaches its minimum value (often zero).

## Damage Calculation  

The damage falloff can be calculated using a formula or a curve. Here, let's use a simplified exponential falloff formula to understand the concept:

$`Damage = MaxDamage \times ( \dfrac{EndRadius - Distance}{EndRadius - StartRadius} )^{Falloff} `$ 

Where:
* `MaxDamage` is the initial damage at 0 distance.
* `Distance` is the current distance from the damage source.
* `Falloff` is the rate at which damage decreases.  
* `StartRadius` is where the MaxDamage start decreasing
* `EndRadius` is where the damage stops

Since we're looking for the distance at which we will take X damage, let's turn the formula around :  

$`Distance = EndRadius - ( \dfrac{Damage}{MaxDamage}^{\frac{1}{Falloff}} \times (EndRadius - StartRadius)) `$ 

Most of these values are coming from SquadSDK, you can find them in the `/src/data/weapons.js` file.  


## Application : finding the 25 & 100 damage radius

Let's try this scary formula with regular mortar :  
* explosion Damage: 350
* explosion Start Radius : 0m
* explosion End Radius : 40m  
* damage falloff : 7  

We want to find the distance from impact where the enemy will take 100hp (aka the killzone) :  
  
$`100damageDistance = 40 - ( \dfrac{100}{350}^{\frac{1}{7}} \times 40) `$   
$`100damageDistance  = 6.55m `$  

The mortar will deal 100 damage to anyone in a 6,55 meter radius from the impact !  
We can do the same for let's say 25 damage : 

$`25damageDistance = 40 - ( \dfrac{25}{350}^{\frac{1}{7}} \times 40) `$   
$`25damageDistance = 12.6m `$  

## Nitpicking even further : explosion height  

We're almost here, but if we want to be perfectly accurate about the damage radius, we should take into account the fact that the explosive part of Unreal Engine Explosions are often set to explode above ground to avoid taking no damage when the ground isn't perfectly flat. It means the radius is not exactly on the ground but sometimes 1, 2 or even 10 meters in the air in the case of M121 airburst rounds.  

That means that now that we know the radius of the explosion that will remove 100hp, we need to find the flat 2d distance on the ground where this radius will catch a character size of 180cm.

![image](https://github.com/user-attachments/assets/507e022a-2115-4c11-8963-3f927c9d5f68)

Drawing the problem, we see a classic square triangle where we know two sides, [Pythagoras help](https://en.wikipedia.org/wiki/Pythagorean_theorem) ! 

$` c^2= a^2 + b^2 `$   
$` b = \sqrt{-a^2 + c^2} `$   

Lets switch to the M121 airburst rounds for a practical example : they have a 10m kill radius but they also explode at 10m altitude :  
$`a = 10m - character size `$  
$`a = 10m - 1.8m `$  
$`a = 8.2m `$  

$`c = 100damageRadius = 10m `$

***

$` b = \sqrt{-(8.2^2) + 10^2} `$   
$` b =  5.72m `$  

Huge difference : drawing a 2d map, the kill radius is not 10m anymore now that we take explosion height into account, but 5.7m. For the other rounds the difference is less noticable because they explode closer to the ground but by implementing this quick formula we're now **very** precise and ingame accurate.



<p align="center">
    <br><br>
    ⬅️
     Previous: <a href="https://github.com/sh4rkman/SquadCalc/wiki/Deducing-Spread">Deducing Spread</a>
     &nbsp;&nbsp; &bull; &nbsp;&nbsp;
     Next: <a href="https://github.com/sh4rkman/SquadCalc/wiki/Deducing-Time-Of-Flight">Deducing Time of Flight</a>
     ➡️
</p>

