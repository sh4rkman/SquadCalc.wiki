<p align="center">
    ⬅️
     Previous: <a href="https://github.com/sh4rkman/SquadCalc/wiki/Deducing-Elevation">Deducing Elevation</a>
     &nbsp;&nbsp; &bull; &nbsp;&nbsp;
     Next: <a href="https://github.com/sh4rkman/SquadCalc/wiki/Deducing-Damage-Radius">Deducing Damage Radius</a>
     ➡️
    <br><br>
</p>

<p align="center">
 <img src="https://github.com/user-attachments/assets/503c364e-d264-4cc1-89fc-004bcee99dab" alt="Licence">
 <br><i>"Stop or I’ll Shoot in Your General Direction"</i>
</p>


## Introduction to Spread

Each weapon has an imprecision, measured in MOA. MOA (Minute of Angle) is a unit of angular measurement used to describe the spread of projectiles in terms of their angular deviation. One MOA is equal to `1/60th` of a degree. Therefore, a weapon with a specification of 60 MOA has the potential to shoot with a deviation of ±1 degree.

Now, we have to understand that the imprecision affect both our bearing and elevation angle : 
* when aiming straight to a target the shots can deviate left and right from my bearing : that's the horizontal spread
* when picking the elevation the shots can deviate from top to bottom and fall too short/too long from the target : that's the vertical spread.
  
![image](https://github.com/user-attachments/assets/0b9fc11a-9ddc-49ae-bdba-bd5dd71dac89)


Both this spreads results in an ellipse arround the target where shots can theoretically fall.

There is two main parameters that affect the size of the final elipse : MOA and weapon velocity. For a weapon with the same MOA, a higher velocity results in covering more meters with the same angle variation, thus increasing the spread.


## Vertical spread

Vertical spread is the easiest to calculate : once we know that we need X elevation to hit a target we can simply ±MOA to that elevation and calculate the top to bottom radius the shots can possibly spread.

![image](https://github.com/user-attachments/assets/75e9c230-5e58-4b8a-87ef-6fb6596e8e2e)


### Finding the angles of spread

Let's take our last example again : we found that to hit the target located in `{x: 1000m, y: 1000m}` from our weapon located in `{x: 400m, y: 800m}` with regular mortar we need to set the elevation to 1.305rad (1327mil) to cover the 632m between target and mortar. We just need to add the mortar's MOA to that angle and calculate the distance shots will reach at +MOA/2 and -MOA/2. 

Regular mortars have a MOA of 50, which gives that when shooting at 1.305rad (1327mil) shots will actually be shot between :  

Lets convert our current MOA to radian first:   
$` moa = ((50/60) \times \pi ) / 180 ≃ 0.0145444 rad `$   

Now ± half this MOA to our current elevation:  
$` minVerticalSpreadAngle =  elevation - moa/2 = 1.305 - 0.00727 ≃ 1.298 rad (1322mil) `$   
$` maxVerticalSpreadAngle =  elevation + moa/2 = 1.305 + 0.00727 ≃ 1.312 rad (1336mil) `$   

We know now that when shooting at 1327mil, shots will actually spread like we were shooting between 1322-1336mil.  

### Finding the spread distance in meters  

OK but what does this angles actually mean on the ground ?  
We can reverse the formula previously used to find the angle to reach coordinates and use the [range of a projectile](https://en.wikipedia.org/wiki/Range_of_a_projectile) formula :  

$` distance = \frac{v^2 \times \sin{(2θ)}} {g}  `$  

Where : 
* `distance` is how far from the weapon shots will fall _(m)_
* `v` is the weapon velocity _(m/s)_
* `θ` the angle we find with the deviation _(rad)_
* `g` is the gravity (9.78)

$` minVerticalSpread = \frac{110^2 \times \sin{(2 \times 1.298) }} {9.78} ≃ 647.04m`$  
$` maxVerticalSpread = \frac{110^2 \times \sin{(2 \times 1.312) }} {9.78} ≃ 616.09m `$  
$` totalVerticalSpread = 647.04 - 616.09 ≃ 30.9m `$  

That's it. When shooting at a target located at 632m, shots will spread `+15m` and `-16m`, resulting in a overall **30.9m** of vertical spread.

## Horizontal Spread

### What are we looking for

Finding the horizontal spread is a bit tougher than vertical spread.  
We want to find the arc length where the projectile can fall when aiming at the bearing ±MOA.  

<p align="center">
 <img src="https://github.com/user-attachments/assets/280c082b-1c79-4315-9b3b-5d52011550ab" alt="Licence">
 <br>Red: distance in 2d from weapon to target  
 <br>Green: Same distance ±MOA  
 <br>Black: The horizontal dispersion we're trying to calculate
</p>

### Deducing the arc

There's a formula that can find the [length of an arc](https://www.wikihow.com/Find-Arc-Length) if you know the radius and the angle :  

![image](https://github.com/user-attachments/assets/88a0adb5-9356-46c9-bbaf-2ac3f36c2a83)


$` arclength= \frac{θ}{360} \times  2 \pi r `$   

Where : 
* `r` is the radius (distance between weapon and target)
* `θ` the arc angle (the MOA in our case)

But we have a problem : it's tempting to think `r` is the distance in 2d between the weapon in target, but let's not forget that to reach the 632 meters between them, the shell will in fact make a long path in the air on the z plan, making the projectile path a lot more than 632m.  

![image](https://github.com/user-attachments/assets/ee25734c-ec96-40ba-af97-b05bdcb58e76)  
_we're looking for the green distance, not the red one!_

### Finding the path length of the trajectory

We first need to calculate the Path Length of the Trajectory, and again [there's a formula for this](https://en.wikipedia.org/wiki/Projectile_motion#Total_Path_Length_of_the_Trajectory) :  

$` L =  \frac{v^2}{g} \times (\sin(θ) + \cos^2(θ) \times \tanh^{-1}(\sin(θ) )`$   

Where :
* `L` is the length of the projectile path _(m)_
* `v` is the weapon velocity _(m/s)_
* `θ` the angle of launch _(rad)_
* `gravity = 9.78`

Applying our previous example of regular mortars with 110m/s velocity and 1.305rad (1327mil) elevation we now have : 

$` L =  \frac{110^2}{9.78} \times (\sin(1.305) + \cos^2(1.305) \times \tanh^{-1}(\sin(1.305) ) ≃ 1365.6`$   

To travel the 635m to the target, the projectile will have a path of **1366m** !  

### Back to the arc

Let's return to calculating the length of the arc of horizontal dispersion now :  

$` arclength = \frac{θ}{360} \times 2 \pi r `$   
$` arclength = \frac{50/60}{360} \times 2 \pi \times 1365.6 `$   
$` arclength ≃ 19.9 `$   

That's our Horizontal dispersion : **19.9m** !

## Drawing the final ellipse

Now that we know the vertical & Horizontal dispersion, we can finally draw the spread ellipse around the target :  
* Vertical Spread = 30.9m  
* Horizontal Spread = 19.9m

![image](https://github.com/user-attachments/assets/44bdfbc0-1666-4f57-ac5d-e0de83cc25b4)


## Sidenotes on Spread & how it is tied to distance 

<p align="center">
 <img src="https://github.com/user-attachments/assets/172b2f86-0e46-4e0c-9fb6-608b614ebc19" alt="Licence">
 <img src="https://github.com/user-attachments/assets/b061cc54-9987-49df-9efb-f5a5cc2e6d06" alt="Licence">
 <img src="https://github.com/user-attachments/assets/c1bc5084-df1b-4e5c-92c8-23b7a67e5f69" alt="Licence">
 <br><i>Spreads comes in all shapes and sizes</i>
</p>



### Horizontal Spread

As we saw previously, the horizontal spread is tied to the length of the projectile path, that means : 
* for weapon shooting at high angles (45-90°) the horizontal spread barely change since the projectile always have a long path.
* for weapon shooting at low angles (0-45°) the horizontal spread is higher the further the target is.

![image](https://github.com/user-attachments/assets/6e96b35e-891f-4e1e-87c0-11840dfd090a)

### Vertical Spread

Vertical on the other hand is very linear : the closer you are to 45°, the less vertical spread your shots will have. At high range, the ratio degree-distance covered because very small, considerably reducing the effect of spread. (a 20mil deviation is less than one meter when shooting at max range, when it can represent 10m at close range!)  

That means that sometimes shooting at very long range (45°) vertical spread will be null :  
 

<p align="center">
 <img src="https://github.com/user-attachments/assets/8dcec88f-f9e9-4c8f-9af0-f83ce6bcb035" alt="Licence">
 <br>At 45.6° shots are almost spreading in a straight line, that's less than 1m vertical spread!
</p>


<p align="center">
    <br><br>
    ⬅️
     Previous: <a href="https://github.com/sh4rkman/SquadCalc/wiki/Deducing-Elevation">Deducing Elevation</a>
     &nbsp;&nbsp; &bull; &nbsp;&nbsp;
     Next: <a href="https://github.com/sh4rkman/SquadCalc/wiki/Deducing-Damage-Radius">Deducing Damage Radius</a>
     ➡️
</p>
