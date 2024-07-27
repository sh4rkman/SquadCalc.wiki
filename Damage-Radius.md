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

Max Damage is the initial damage at 0 distance.
Distance is the current distance from the damage source.
Falloff is the rate at which damage decreases.