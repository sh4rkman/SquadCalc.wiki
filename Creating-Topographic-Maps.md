<p align="center">
    ⬅️
     Previous: <a href="https://github.com/sh4rkman/SquadCalc/wiki/Creating-Terrain-Map">Creating Terrain Map</a>
    <br><br>
    <img src="https://github.com/user-attachments/assets/817d8bce-ac3b-45b2-8cf8-2ddfc10cca76">
</p>

Now that we have a nice hill shaded version of the heightmap, let's create a topographic/contours map.


## Creating the contours layer

Duplicate the hillshading layer created previously and rename them to keep track : 

![image](https://github.com/user-attachments/assets/dd19af98-95ab-4d55-99e6-e1196619c6d8)

Edit the newly duplicated "contours" layer styling and select "Contours".  
Now play with the `Contour Interval` until you find the sweet spot between visibility and slope information :  

![image](https://github.com/user-attachments/assets/49eacc24-7bec-4582-938c-2b3c3fac8918)

## Adding some colors

Duplicate another layer and  rename it "color"  

Now in the layer styling panel, select `Singleband pseudocolor`, and in `color ramp` select `Create a new Color Ramp` :

![image](https://github.com/user-attachments/assets/0f14ee4c-7775-4310-ad26-5f76a87393f8)

From here you can select any color ramp of your taste, i personnaly use the catalog `cpt-city` :  

![image](https://github.com/user-attachments/assets/e8c5db4c-3a27-4584-a02e-3501da32b96f)

In `cpt-city > topography` i usually use `nrwc`  

![image](https://github.com/user-attachments/assets/bcaddc2b-0d9d-42f7-8bdf-0a27b95af739)

![image](https://github.com/user-attachments/assets/ca9f834d-b640-4b53-bf77-7557aa4282ff)


## Blending everything 

We now have three layers that we can blend together to make the topographic map of our choice.
I generally choose to mix all three together by applying `blending mode` to `overlay`: 

![image](https://github.com/user-attachments/assets/55281b80-edc5-4690-845a-974b64076395)

Transparency & contrast can be tweeked before exporting at this point.

## Exporting  

`Project` > `Import/Export` > `Export Map to Image` :                

![image](https://github.com/user-attachments/assets/1b5fd69f-15ab-4702-a725-3aee4ac915d7)

Calculate the coordinates to export from any of the current layers, and enter a high enough DPI so that the exported image is at least 4096x4096.

![image](https://github.com/user-attachments/assets/9cd0b5c2-b958-4871-8605-384c429cb2ff)

Save as .wepb.


<p align="center">
    <br><br>
    ⬅️
     Previous: <a href="https://github.com/sh4rkman/SquadCalc/wiki/Creating-Terrain-Map">Creating Terrain Map</a>
</p>