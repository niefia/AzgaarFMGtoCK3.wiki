_Note: This converter is still very early in development so do not proceed if you want a complete experience_
# Prerequisites

* [Crusader Kings III](https://www.paradoxinteractive.com/games/crusader-kings-iii/about)
* [Java](https://www.java.com/en/download/manual.jsp) and [JDK](https://www.oracle.com/uk/java/technologies/downloads/#jdk19-windows) for [Map Filler tool](https://forum.paradoxplaza.com/forum/threads/tool-map-filler-for-ck3.1425283/)

# **Step 1: Converting**

 This guide will go over how to convert, run and package an Azgaar world to Crusader Kings III mod.

### Azgaar Map Generion
Firstly, go to https://azgaar.github.io/Fantasy-Map-Generator/ and generate a world. For the best result after conversion, it is recommended that you have the point number set to 100k when generating the map to be used. Points number is essentially the level of detail the world is generated in. **Please do not generate submaps, they are not yet supported**

![image](https://user-images.githubusercontent.com/16963894/224680353-86c64524-c7db-40c8-93e5-0d5d0cead8c0.png).

[For an overview of the conversion rules, check out this page](https://github.com/niefia/AzgaarFMGtoCK3/wiki/Conversion-rules-reference)


### Azgaar Map Export
To run the converter we will need to export two files from Azgaar.
You will find the export options by going to the Layers tab of the visible menu and looking at the bottom. Once you have navigated here you can export 
these files:
* "Export to GeoJSON" 'cells' option. It will download the GeoJSON of the cells parameters.
* "Export to JSON" 'full'

### CK3 Tools/Map Filler 

Download the latest "CK3 Tools ZIP" from this website. https://forum.paradoxplaza.com/forum/threads/tool-map-filler-for-ck3.1425283/
Extract the downloaded CK3 Tools into any folder, and have this folder name ready to copy.
Also, make sure you have JDK installed - this is used by the Map filler tool and if it fails to run your world will be just one giant province ruled by a duke from the canaries. https://www.oracle.com/in/java/technologies/downloads/

### Program Setup
Download the [latest version of the Converter](https://github.com/niefia/AzgaarFMGtoCK3/releases) into any directory, extract it, and then run. Windows may come up with a warning since the .exe is not signed this can be ignored

At this stage make sure your Azgaar Json, and Azgaar Cells Geojson are in the C:\Users\USERNAME\Documents\Paradox Interactive\Crusader Kings III\mod
folder, with them being renamed to **input.json** and **input.geojson** respectively. 
 **tcs.zip** downloaded with the converter must also be placed in this directory.
**_Note: Don't place any of the files inside a subfolder, the tool will create a subfolder for you. Just place them in the mod folder_**
![example mod folder](https://user-images.githubusercontent.com/99533148/221406405-c5330eff-74d1-4da8-afeb-33a69424f2c0.png)


You can now run the converter. When the program opens you need to input the following info:

* Scaling Method: Auto (recommended) or Manual Scaling
* Scaling Factor (Manual Scaling only): A number by which the scale of your map is determined. This determines how large your world will be in CK3. Set this to whatever you like. Values between 30-100 are usually ideal depending on the map size and parameters.
* CK3 Mod Directory: This will usually be C:\Users\USERNAME\Documents\Paradox Interactive\Crusader Kings III\mod - **Do not change the final \mod to your mod name, this is your CK3 Mod directory where all mods are placed, the converter will generate a subfolder for your mod with mod name**
* Mod Name: Name of your mod
* Map Filler Directory: The file you extracted the Map Filler tool to, should contain the CK3Tools.jar
* CK3 Directory:CK3 install directory is found by Steam>CK3>Properties>Local Files>Browse
* Character Generation: Enter yes to generate characters, this will generate kingdom-tier characters, or no, and play on a shattered world-type map.


The conversion is fairly fast at this time, so if it hangs (takes more than 15 minutes to run) something went wrong. Please consult the [FAQ](https://github.com/niefia/AzgaarFMGtoCK3/wiki/FAQ) and the log.txt in the folder where you placed the converter.


Once the generator is complete your map now exists as a heightmap and a province map in the **map_data** folder, biomes in the **gfx/map/terrain folder**, Religions in **common/religion** folder.
The Province Mapping is stored in **_mapFiller/provinceDef.xlsx**

**Example**
![ouputfolder](https://user-images.githubusercontent.com/99533148/221426200-2f1efe17-c33d-4147-9f03-1ab85af14c7f.png)

### Generator Output 

Now open CK3 launcher, and add the mod to a new playset, and launch. Check your mod's map. You should see that provinces are states and while the game does function it will be missing a heightmap at this step. The next step is to repack the heightmap so that it shows up in game.

# **Step 2: Map Editor**
[CK3 Map Modding Wiki](https://ck3.paradoxwikis.com/Map_modding) is a useful resource for this step

### Repacking
Open CK3 in map editor mode with -mapeditor in [launch options](https://ck3.paradoxwikis.com/Map_modding#Getting_Started) (enable your mod). It is normal to see a blank map at this stage, so the next step is to [Repack](https://ck3.paradoxwikis.com/Map_modding#Repacking) it in order to actually make the heightmap work. When repacking, the new map is outputted to a different folder, and you will need to copy from that to get the new height map.

![repack](https://user-images.githubusercontent.com/99533148/221377695-2492c964-e1cf-441c-aeda-1fa1557144a6.png)

### Auto-nudging
**Note: Auto-nudging is a notoriously unreliable feature within the CK3 map editor, so issues are likely with this step.**

The Map editor mode also has an [auto nudge](https://ck3.paradoxwikis.com/Map_modding#Auto_nudge) tool which is used for generating map object data (Cities, Castles, Troops appearing on Map) the map object data when generated will be in the **Documents/Paradox Interactive/Crusader Kings 3/generated** folder and must be placed in **(MOD FOLDER)/gfx/map_object_data**
This step can be skipped if you just want to test that everything is working as intended.

![image](https://user-images.githubusercontent.com/16963894/225840103-c8ecbc38-baa6-41b0-861a-bebd091e601b.png)