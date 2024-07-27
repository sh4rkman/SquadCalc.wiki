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
* Max Damage is the initial damage at 0 distance.
* Distance is the current distance from the damage source.
* Falloff is the rate at which damage decreases.  

Since we're looking for the distance at which we will take X damage, let's turn the formula around :  

$`Distance = EndRadius - ( \dfrac{Damage}{MaxDamage}^{\frac{1}{Falloff}} \times (EndRadius - StartRadius)) `$ 

Most of these values are coming from SquadSDK, you can find them in the `/src/data/weapons.js` files.  


## Application : finding the 25 & 100 damage radius

Let's try this scary formula with regular mortar :  
* explosion Damage: 350
* explosion Start Radius : 0m
* explosion End Radius : 40m  
* damage falloff : 7  

We want to find the distance from impact where the enemy will take 100hp (aka the killzone) :  

$`Distance = 40 - ( \dfrac{100}{350}^{\frac{1}{7}} \times 40) `$   
$`Distance = 6.55m `$  

The mortar will deal 100 damage to anyone in a 6,55 meter radius from the impact !  
We can do the same for let's say 25 damage : 

$`Distance = 40 - ( \dfrac{25}{350}^{\frac{1}{7}} \times 40) `$   
$`Distance = 12.6m `$  

## Nitpicking even further : explosion height  

We're almost here, but if we want to be perfectly accurate about the damage radius, we should take into account the fact that the explosive part of Unreal Explosion can be param

 
