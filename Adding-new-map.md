<p align="center">
    ⬅️
     Previous: <a href="https://github.com/sh4rkman/SquadCalc/wiki/Damage-Radius">Deducing Damage Radius</a>
     &nbsp;&nbsp; &bull; &nbsp;&nbsp;
     Next: <a href="https://github.com/sh4rkman/SquadCalc/wiki/Creating-Terrain-Map">Creating Terrain Map</a>
     ➡️
    <br><br>
</p>

This guide was originally written by Endebert for https://github.com/Endebert/squadmc-maps, it has been slightly adapted for squadcalc.app

***


The following steps will guide you to add the map "Lashkar Valley" to SquadMC.

## Export minimap & heightmap from Squad SDK

### open Squad SDK

### export minimap
![image](https://user-images.githubusercontent.com/9431420/90961022-21bd9c80-e4a6-11ea-82da-935d969a5f94.png)

### load AAS or RAAS layer of target map
![image](https://user-images.githubusercontent.com/9431420/90961057-73662700-e4a6-11ea-9375-ee5b422fe7f9.png)

### export heightmap
![image](https://user-images.githubusercontent.com/9431420/90961104-ccce5600-e4a6-11ea-9da4-efba4f9f8f47.png)

### write down landscape scale
   * it will be needed for a later step

![image](https://user-images.githubusercontent.com/9431420/90961157-36e6fb00-e4a7-11ea-87b7-5be7cb252cf5.png)

### get top left & bottom right landscape borders (usually with custom actors)
![image](https://user-images.githubusercontent.com/9431420/90961227-b1b01600-e4a7-11ea-851a-876dcdd9a535.png)

### get minimap corners (usually entities already exist)
![image](https://user-images.githubusercontent.com/9431420/90961285-13708000-e4a8-11ea-9dbe-46e1bc926db6.png)

![image](https://user-images.githubusercontent.com/9431420/90961289-1cf9e800-e4a8-11ea-9d67-31e1e3c6029d.png)

## Add map entry

Now that we have all necessary information extracted from the Squad SDK, let's add that information to the repository.

### add entry in `/src/js/tests/mapdata.js`

![image](https://user-images.githubusercontent.com/9431420/90961524-f0df6680-e4a9-11ea-8e94-ea27427147fd.png)

## create lashkar.jpg (heightmap)
Right now, the heightmap looks pretty grey:

![heightmap_raw](https://user-images.githubusercontent.com/9431420/90963083-5422c600-e4b5-11ea-8c62-6cdeca1cbcd7.jpg)

What we want to do now is crop the heightmap to the required dimensions, and optimize the contrast.

As we have added all the minimap & heightmap information to the code, we can run a npm script to tell us how to modify the raw heightmap in GIMP, so that it eventually overlaps properly with the minimap.

### execute "npm run mapinfo"
```
Lashkar Valley
    map dimensions: [4334,4334], scale: [1,1,1.5]
    orig heightmap: 4336x4336
scale heightmap to: 4336x4336
set canvas size to: 4334x4334
       with offset: 0x0
```
Now we just follow the steps as described, i.e. change the canvas to 4334x4334 with an offset of 0x0.

### open heightmap in gimp

### crop heightmap according to terminal output

![image](https://user-images.githubusercontent.com/9431420/90961583-369c2f00-e4aa-11ea-890c-d881d004ae2d.png)

### adjust levels
Now the heightmap is cropped correctly, so the next step is optimizing contrast.
Usually the levels of the exported heightmap are very broad, making the image pretty "grey", as only a small part of the greyscale range is relevant to us. We therefore "crop" the initial image levels to the range that we want.

![image](https://user-images.githubusercontent.com/9431420/90961785-83ccd080-e4ab-11ea-92fe-eaacebd1d553.png)

![image](https://user-images.githubusercontent.com/9431420/90961638-a4e0f180-e4aa-11ea-82d3-fce982ab8708.png)

**Important!** Don't forget to add this information to the mapdata object in the repository! This information is very important, so that squadcalc can properly convert the pixel values back to the actual height.

The image should now look like this:

![heightmap_cropped_leveled](https://user-images.githubusercontent.com/9431420/90963182-022e7000-e4b6-11ea-87fe-ee5a4d2bd4d5.jpg)

### convert to rgb
Now that we have optimized the image levels, next is the color range. We could just export the grayscale jpg, but that is kind of a waste of information. You see, if we would export the image in grayscale, we only have one "color" to reflect the height. This means we only have 256 height "units", as each color can go from 0 to 255.
Additionally, each pixel would contain the same information, e.g. gray would be red = 127, green = 127, blue = 127. So we have three times the same information per pixel, which bloats the final file size.
Instead, we will change the image curves so that instead of going from black to white, we go from blue to black to red, while green is always 0. This way we have now doubled the height "units" from 256 to 512!

![image](https://user-images.githubusercontent.com/9431420/90961665-dbb70780-e4aa-11ea-9610-f34641bd8cf4.png)

### set curves

![image](https://user-images.githubusercontent.com/9431420/90961794-9e9f4500-e4ab-11ea-9f0e-b3b3ed574726.png)

![image](https://user-images.githubusercontent.com/9431420/90961813-c68ea880-e4ab-11ea-99f6-5410206e49b4.png)

The image should now look like this:

![heightmap](https://user-images.githubusercontent.com/9431420/90962483-a6151d00-e4b0-11ea-9756-14006cc1445d.jpg)

### save as jpg
   * set subsampling to 4:2:0 in Advanced Options to further reduce file size

![image](https://user-images.githubusercontent.com/9431420/90961730-33ee0980-e4ab-11ea-9c40-9640ef09cbf6.png)

## generate minimap layer tiles
Now that we have the heightmap itself done, we can worry about the actual map layer. For this we have to take the exported minimap, and split it into tiles using a custom GIMP filter.

The filter can be found here: https://gist.github.com/sh4rkman/1f92f95d361c837188a0136cbf84b9b2
Install it in a new folder in your GIMP modules path (usually C:\Program Files\GIMP 2\lib\gimp\2.0\plug-ins\)

### open minimap in GIMP

### execute the "leaflet" filter

![image](https://user-images.githubusercontent.com/9431420/90962568-79153a00-e4b1-11ea-9e65-901c31517441.png)

![image](https://user-images.githubusercontent.com/9431420/90962578-86322900-e4b1-11ea-8dd1-23ebe20c04a2.png)


<p align="center">
    <br><br>
    ⬅️
     Previous: <a href="https://github.com/sh4rkman/SquadCalc/wiki/Damage-Radius">Deducing Damage Radius</a>
     &nbsp;&nbsp; &bull; &nbsp;&nbsp;
     Next: <a href="https://github.com/sh4rkman/SquadCalc/wiki/Creating-Terrain-Map">Creating Terrain Map</a>
     ➡️
</p>