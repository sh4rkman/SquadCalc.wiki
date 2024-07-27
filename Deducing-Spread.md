## Introduction to MOA

Each weapon has an imprecision, measured in MOA. MOA (Minute of Angle) is a unit of angular measurement used to describe the spread of projectiles in terms of their angular deviation. One MOA is equal to 1/60th of a degree. Therefore, a weapon with a specification of 60 MOA has the potential to shoot with a deviation of ±1 degree.

Now, we have to understand that the imprecision affect both our bearing and elevation angle : 
* when aiming straight to a target the shots can deviate left and right from my bearing : that's the horizontal spread
* when picking the elevation the shots can deviate from top to bottom and fall too short/too long from the target : that's the vertical spread.

Both this spreads results in an ellipse arround the target where shots can theoretically fall.

![image](https://github.com/user-attachments/assets/503c364e-d264-4cc1-89fc-004bcee99dab)  
_"Stop or I’ll Shoot in Your General Direction"_ - UB-32

There is two main parameters that affect the size of the final elipse : MOA and weapon velocity. For a weapon with the same MOA, a higher velocity results in covering more meters with the same angle variation, thus increasing the spread.


## Horizontal Spread

**WIP**

## Vertical spread

Vertical spread is the easiest to calculate : once we know that we need X elevation to hit a target we can simply ±MOA to that elevation and calculate the top to bottom radius the shots can possibly spread.

![image](https://github.com/user-attachments/assets/c537e50f-3387-4b40-a385-edca3194e16d)


Let's take our last example again : we found that to hit the target located in `{x: 1000m, y: 1000m}` from our weapon located in `{x: 400m, y: 800m}` with regular mortar we need to set the elevation to 1.305rad (1329mil) to cover the 632m between target and mortar. We just need to add the mortar's MOA to that angle and calculate the distance shots will reach at ±MOA :  

```
MOA = (MOA/2) / 60 // convert MOA in degrees
MOA = (MOA * Math.PI) / 180 // convert MOA in radians
minVerticalSpread = 1.305 - MOA
maxVerticalSpread = 1.305 + MOA
``` 

Regular mortars have a MOA of 50, which gives that when shooting at 1.305rad (1329mil) shots will actually be shot between :  
```
minVerticalSpread = 1.305 - 50MOA = 1.305 - 0.007 = 1,298 rad (1322mil)
maxVerticalSpread = 1.305 + 50MOA = 1.305 + 0.007 = 1.312 rad (1336mil)
``` 

Then we can reverse the formula previous used to find the angle to reach coordinates and use the [range of a projectile](https://en.wikipedia.org/wiki/Range_of_a_projectile) formula : 

$` distance = \frac{v^2 \times \sin{2θ}} {gravity}  `$

Where : 
* `distance` is how far from the weapon shots will fall
* `v` is the weapon velocity
* `θ` the angle we find with the deviation
* `gravity = 9.78`

$` minVerticalSpread = \frac{110^2 \times \sin{2 \times 1,298 }} {9.78} = 650,7m `$  
$` maxVerticalSpread = \frac{110^2 \times \sin{2 \times 1.312 }} {9.78} = 605,1m `$  

That's it. When shooting at a target located at 632m, shots will spread `+18m` and `-27m`, resulting in a overall 45 meters of vertical spread.
The numbers used here in this demonstration are roughly rounded and the results is not exactly the reality of what you will find in squadcalc, but you get the idea. 


<p align="center">
    <br><br>
    ⬅️
     Previous: <a href="https://github.com/sh4rkman/SquadCalc/wiki/Deducing-Elevation">Deducing Elevation</a>
     &nbsp;&nbsp; &bull; &nbsp;&nbsp;
     Next: <a href="">Deducing Damage Radius</a>
     ➡️
</p>
