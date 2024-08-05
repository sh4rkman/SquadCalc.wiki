<p align="center">
    ⬅️
     Previous: <a href="https://github.com/sh4rkman/SquadCalc/wiki/Deducing-Damage-Radius">Deducing Damage Radius</a>
     &nbsp;&nbsp; &bull; &nbsp;&nbsp;
     Next: <a href="https://github.com/sh4rkman/SquadCalc/wiki/Adding-new-map">Extracting Map & Heightmap</a>
     ➡️
    <br><br>
    <img src="https://github.com/user-attachments/assets/ba539eb2-8d60-43c9-a8b2-e9f702279566">
</p>

![image]()


It can be interesting to know how many seconds our shots will take to hit the target, let's find out.

## Formula 

Again, if we know the weapon velocity and the angle that we're shooting, [there's a formula](https://en.wikipedia.org/wiki/Projectile_motion#Time_of_flight_or_total_time_of_the_whole_journey) for that : 

$`t = \dfrac{ v \times \sinθ + \sqrt{ (v \times  \sinθ)^2 + 2gy} } {gravity}`$ 

Where:
* `t` is the time of flight _(s)_
* `v` is our weapon muzzle velocity _(m/s)_
* `θ` is the angle we're shooting our weapon _(rad)_
* `y` is height difference between weapon and target _(m)_
* `gravity = 9.78`

## Application

Let's try this formula with our previous firing solution :  
* v = 110m/s
* θ ≃ 1327 mil ≃ 1.305 rad
* y = heightDifference = 0

$`t = \dfrac{ 110 \times \sin(1.305) + \sqrt{ (110 \times  \sin(1.305)^2} } {9.78} ≃ 21.7`$  

That's it : our shells will need **21.7s** to travel from weapon to target.


<p align="center">
    <br><br>
    ⬅️
     Previous: <a href="https://github.com/sh4rkman/SquadCalc/wiki/Deducing-Damage-Radius">Deducing Damage Radius</a>
     &nbsp;&nbsp; &bull; &nbsp;&nbsp;
     Next: <a href="https://github.com/sh4rkman/SquadCalc/wiki/Adding-new-map">Extracting Map & Heightmap</a>
     ➡️
</p>

