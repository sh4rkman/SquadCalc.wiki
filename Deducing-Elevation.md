# How SquadCalc find weapon's elevation to hit a target

Now that we know the distance, and the height difference between weapon and target, we can jump into [Projectile Motion calculations](https://en.wikipedia.org/wiki/Projectile_motion).  
Lets focus on the "Angle θ required to hit a (x, y) coordinate".

### Angle θ required to hit coordinate (x, y)


$`θ = \arctan{( \dfrac{v^2 + \sqrt{ v^4 - g  \times (g  \times x² + 2  \times y  \times v²) }}{g \times x} )} `$

where  : 
* g is the ingame gravity
* v is the weapon velocity, wich we can find in the SDK
* x the distances between weapon and target (previously discussed [here](https://github.com/sh4rkman/SquadCalc/wiki/Deducing-distance-and-bearing#finding-distance))  
* y the height difference between weapon and target (previously discussed [here](https://github.com/sh4rkman/SquadCalc/wiki/Deducing-Altitude#steps-to-determine-height))  

***

### Example

For our previous example, we found that weapon and target are 632.46m from each others, let's simplify and say there is no height difference :
* x = 632.46
* y = 0

Using the gravity (9.78) and velocity (110m/s) found in the SDK for regular mortars we now have : 

$`θ = \arctan{( \dfrac{110^2 + \sqrt{ 110^4 - 9.78 \times (9.78 \times 632.46^2 + 2 \times 0 \times 110^2)}}{9.78 \times 632.46} )} `$  

$`θ = 1.305 radians = 1329.262 mil`$

<p align="center">
    <br>
    ⬅️
     Previous: <a href="https://github.com/sh4rkman/SquadCalc/wiki/Deducing-Altitude">Deducing Altitude</a>.
</p>