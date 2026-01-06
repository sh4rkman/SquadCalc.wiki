<p align="center">
    ⬅️
     Previous: <a href="https://github.com/sh4rkman/SquadCalc/wiki/Deducing-distance-and-bearing">Deducing Distance & Bearing</a>
     &nbsp;&nbsp; &bull; &nbsp;&nbsp;
     Next: <a href="https://github.com/sh4rkman/SquadCalc/wiki/Deducing-Elevation">Deducing Elevation</a>
     ➡️
    <br><br>
    <img src="https://github.com/user-attachments/assets/3c3d371a-b7cb-4b41-b30d-51c13566cb4c">
</p>


Now that we found the distance and the angle between weapon and target, we can already calculate the elevation angle to hit the target. But what if the target is up a 30 meters hill ? The distance we have is stricly on 2 dimensions, we have no information about the third dimension : height (or altitude, call it what you want).

## How It Works

SquadCalc uses Squad SDK's heightmap to figure out the height of the weapon and target positions on a map. The SquadCalc heightmap is a special version colored with a blue-to-red gradient, where the colors show different heights. 

See [Adding a new map](https://github.com/sh4rkman/SquadCalc/wiki/Adding-new-map) for more info on how to extract and color heightmaps.

<p align="center">
    <img src="https://github.com/user-attachments/assets/034232e9-2a4f-4a6e-afd9-2b261b73944a">
    <img src="https://github.com/user-attachments/assets/d1466fa6-304c-4e1c-a5ce-9a324bbe0931">
    <br> default SDK heightmap vs squadcalc colored one
</p>


## Steps to Determine Height

> Note: since mid-2024, the following method is done server side, squadcalc now just receive a `heightmap.json` file with pre-calculated heights for each pixel. This avoid the heightmap canvas getting blocked by some browsers [anti-fingerprinting securities](https://en.wikipedia.org/wiki/Canvas_fingerprinting), and allow faster calculations when reading hundreds of heights directly from memory.  

<br>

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
* @param{RGB} Color
*/
getHeight(color){
    return (255 + color[0] - color[2]) * mapZScaling;
}

PositionA = RGB(200, 0, 55);
PositionB = RGB(70, 0, 2);

getHeight(PositionA); // = 36m
getHeight(PositionB); // = 11m

HeightDiff = getHeight(PositionB) - getHeight(PositionA); // = 25m !
```

## Sidenote on buildings, bridges and heightmaps  

The Squad (and probably every Unreal Engine games) heightmaps are only a reflection of the terrain. Buildings, bridges and other game assets are not part of it. That means that if you build you weapon on the top of a building (you shouldn't) SquadCalc have no idea that your weapon have some altitude and will think you are on the ground.  

If you still want to place your weapon on a bridge/building (again, you shouldn't) you can tell squadcalc about it and manually add height to it, just click any weapon :  

![image](https://github.com/user-attachments/assets/c16d1dcc-e81c-42ca-89ac-c58c9523e526)



<p align="center">
    <br><br>
    ⬅️
     Previous: <a href="https://github.com/sh4rkman/SquadCalc/wiki/Deducing-distance-and-bearing">Deducing Distance & Bearing</a>
     &nbsp;&nbsp; &bull; &nbsp;&nbsp;
     Next: <a href="https://github.com/sh4rkman/SquadCalc/wiki/Deducing-Elevation">Deducing Elevation</a>
     ➡️
</p>