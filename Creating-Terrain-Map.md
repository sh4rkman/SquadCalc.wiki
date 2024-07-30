<p align="center">
    ⬅️
     Previous: <a href="https://github.com/sh4rkman/SquadCalc/wiki/Adding-new-map">Extracting Map & Heightmap</a>
     &nbsp;&nbsp; &bull; &nbsp;&nbsp;
     Next: <a href="https://github.com/sh4rkman/SquadCalc/wiki/Creating-Topographic-Maps">Creating Topographic Map</a>
     ➡️
    <br><br>
</p>



## Introduction 

![ezgif-6-9ac3342223](https://github.com/user-attachments/assets/969bf430-a332-4bb0-9fa8-882697d8cdc8)

Squad minimaps are cruelly lacking in visibility and understanding of the terrain.  
Let's fix that my extracting from the heightmap file a "bumpmap" or "terrainmap" that we will merge into the existing basemap.

You'll need to install QGIS for this guide, head over to https://qgis.org/download/ first.



## Open QGIS and create a new project

Add the SquadSDK heightmap into the project, and open the layer styling Panel : 

![image](https://github.com/user-attachments/assets/019feddb-b3be-43ad-9a84-9efb79f76c66)



## Hillshading the heightmap  

Now switch the styling from `Singleband grey` to `Hillshade`.  

![image](https://github.com/user-attachments/assets/828d3055-066d-471f-8c00-717a4a4d3b03)   


Lets tweak the hillshading a bit :  
* reduce `Z Factor` to a smaller value, usually 0.01/0.02, until it look nice (it's surely possible to deduce the z-factor from the SquadSDK but i do it manually until i'm pleased with the result. If you understand how to match this Z Factor with SquadSDK z-scaling, come tell me)  
* tick `Multidirectional` if you feel the shading looks better when light is coming from every direction
* set zoomed in/out resampling to `Cubic 4x4`
* tick `Early resampling`


![image](https://github.com/user-attachments/assets/c6a4d849-25b4-417e-9223-9aa0adc1d3ab)

## Exporting  

`Project` > `Import/Export` > `Export Map to Image`                 

![image](https://github.com/user-attachments/assets/790a7c3b-0abd-47a8-8878-05174bba9606)

Calculate the coordinates to export by selecting the current layer, and enter a high enough DPI so that the exported image is at least 4096x4096.

![image](https://github.com/user-attachments/assets/9cd0b5c2-b958-4871-8605-384c429cb2ff)

Save as .wepb

![image](https://github.com/user-attachments/assets/2ab56f48-4b55-41b4-a222-ff28490fddc0)

# Blending Minimap & Bumpmap together

Now that we have our bumpmap, jump on your favorite photo editor to merge it into the base minimap. I use paint.net here but feel free to use gimp/ps if you prefere.

Resize the bumpmap to 4096x4096 :

![image](https://github.com/user-attachments/assets/cf001c5b-7a5b-4b1e-a704-dccffb0eadd9)

Now that minimap & bumpmap have the same size we can add them on top of eachothers and use an "overlay" blending mode :

![image](https://github.com/user-attachments/assets/82b7faa2-5544-4d8b-b8e1-e4924f296334)


### Final touch : fixing bridges  

As discussed in the [Deducing Altitude](https://github.com/sh4rkman/SquadCalc/wiki/Deducing-Altitude#sidenote-on-buildings-bridges-and-heightmaps) section, bridges and buildings are not part of the heightmap, thus it can create bumpmap shadow where these assets are located and can give ugly results.  

If you are perfectionist, you can manually spot and erase it : 

![ezgif-2-f9de7517fb](https://github.com/user-attachments/assets/61a0bac7-6bfe-4579-9470-93089dc95c94)

***

Voila.



<p align="center">
    <br><br>
    ⬅️
     Previous: <a href="https://github.com/sh4rkman/SquadCalc/wiki/Adding-new-map">Extracting Map & Heightmap</a>
     &nbsp;&nbsp; &bull; &nbsp;&nbsp;
     Next: <a href="https://github.com/sh4rkman/SquadCalc/wiki/Creating-Topographic-Maps">Creating Topographic Map</a>
     ➡️
</p>