# How SquadCalc Find the Heights of Weapon and Target

Now that we found the distance and the angle between weapon and target, we can already calculate the elevation angle to hit the target. But what if the target is up a 30 meters hill ? The distance we have is stricly on 2 dimensions, we have no information about the third dimension : height (or altitude, call it what you want).

## How It Works

SquadCalc uses Squad SDK's heightmap to figure out the height of the weapon and target positions on a map. The SquadCalc heightmap is a special version colored with a blue-to-red gradient, where the colors show different heights. 

See ["Adding a new map"](https://github.com/sh4rkman/SquadCalc/wiki/Adding-new-map) for more info on how to extract and color heightmaps.

![image](https://github.com/user-attachments/assets/d002f394-71a9-4ab2-98aa-f38c0280e6ca)  
_raw SDK heightmap_  

![image](https://github.com/user-attachments/assets/cb0a2fee-18bc-4686-a702-7c6f0e59ddb6)  
_SquadCalc colored heightmap_

## Steps to Determine Height

1. Load the Heightmap: 

We start by loading the heightmap image into a hidden html canvas. This image uses colors to represent heights – blue for lower areas and red for higher areas.

2. Read Pixel Values: 

We pick the pixel at the weapon and target positions on the heightmap and read the RGB (Red, Green, Blue) values of those pixels.

3. Calculate Height:

The height at each point is determined from the RGB values:
Red Channel: Indicates height. Higher red values mean greater heights.
Blue Channel: Indicates depth. Higher blue values mean lower areas.

Moreover, each map has a z-scaling value set in squad's SDK, from there we can deduce the height of each pixel of the heightmap : 

```javascript

/**
* Calculate height for a given color and map z-scaling
*/
getHeight(color, mapZScaling){
    return (255 + color[0] - color[2]) * mapZScaling;
}


PositionA = RGB(200, 0, 55);
PositionB = RGB(70, 0, 2);
getHeight(PositionA); // = 36m
getHeight(PositionB); // = 11m
HeightDiff = getHeight(PositionB) - getHeight(PositionA); // = 25m !
```


<p align="center">
    <br>
    ⬅️
     Previous: <a href="https://github.com/sh4rkman/SquadCalc/wiki/Deducing-distance-and-bearing">Deducing Distance & Bearing</a>
     &nbsp;&nbsp; &bull; &nbsp;&nbsp;
     Next: <a href="https://github.com/sh4rkman/SquadCalc/wiki/Deducing-Elevation">Deducing Elevation</a>
     ➡️
</p>