<p align="center">
    ⬅️
     Previous: <a href="https://github.com/sh4rkman/SquadCalc/wiki/">Home</a>
     &nbsp;&nbsp; &bull; &nbsp;&nbsp;
     Next: <a href="https://github.com/sh4rkman/SquadCalc/wiki/Deducing-Altitude">Deducing Altitude</a>
     ➡️
    <br><br>
</p>

# Finding distance

When placing a weapon and a target on the map, squadmaps already know their x:y positions in meters on the map, therefore we can deduce the distance between those two points as follow :

![image](https://github.com/user-attachments/assets/52c61a83-72e6-4a77-82bf-ad56bf47c907)  
_https://en.wikipedia.org/wiki/Euclidean_distance_


Suppose you want to find the distance between :
* Mortar : (x: 400m, y: 800m)
* Target : (x: 1000m, y: 1000m)

$`Δx = x2 − x1 = 1000m − 400m = 600m`$   
$`Δy = x2 − x1 = 1000m − 800m = 200m `$  
$`d = \sqrt{(600)²+(200)²} = \sqrt{400 000} = 632.46m`$ 

That target is precisely located 632.5m from the mortar.  
_(and not 650m like the Squad leader marker you spent the last 2 minutes requesting is telling you.)_

<br>

# Finding Bearing

To find the angle between two points on a flat plane, given their coordinates, you can use the arctangent function (often denoted as atan2). This function computes the angle of the line connecting the two points with respect to the positive x-axis.

![image](https://github.com/user-attachments/assets/141994f4-a502-4615-8ec2-f83d04f0a6af)


The angle 𝜃 from P1 to P2 is calculated as follows:  
$`θ=atan2(Δy,Δx)`$

In the same example seen before, we got :  
$`θ = atan2(Δy,Δx)`$  
$`θ = atan2(1000m - 800m, 1000m - 600m)`$  
$`θ = atan2(200m, 600m)`$  
$`θ = 0.3218 rad = 18.43°`$

<p align="center">
    <br><br>
    ⬅️
     Previous: <a href="https://github.com/sh4rkman/SquadCalc/wiki/">Home</a>
     &nbsp;&nbsp; &bull; &nbsp;&nbsp;
     Next: <a href="https://github.com/sh4rkman/SquadCalc/wiki/Deducing-Altitude">Deducing Altitude</a>
     ➡️
</p>


