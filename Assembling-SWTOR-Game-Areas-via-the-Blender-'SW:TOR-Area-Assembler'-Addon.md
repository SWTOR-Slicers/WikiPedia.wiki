# Warning: This guide assumes you are using 32bit SWTOR assets extracted from prior to SWTOR Game Update 7.2.1. Whilst in the future the usage of 64bit assets will become mainstream, currently all instructions are written with the legacy assets in mind. This message will be removed when our migration to 64bit asset usage is complete.
***

This guide will focus on finding and assembling in game areas extracted from SWTOR via Jedipedia's 'File Reader' app which allows us to export assembly instructions in a .json format for the SW:TOR Area Assembler Blender Addon to read when importing .gr2 objects. Included in this guide will be how to find area IDs, how to download the required .json files, and the features and limitions of the addon written by ZeroGravitas and Crunch.

Pleaste note: Just because this guide as been written in a way that makes sense to me, does not mean it will you. Please reach out via the Slicer's Discord if something is confusing, wrong, or could be worded better.

***

### Tools Required:
* A Full [Slicers GUI](https://github.com/SWTOR-Slicers/Slicers-GUI)
* GR2/SWTOR Importer Plugin ([Current](https://github.com/SWTOR-Slicers/Granny2-Plug-In-Blender-2.8x)
* Area Assembler Plugin ([Current Version](https://github.com/SWTOR-Slicers/SWTOR-Area-Assembler/releases))
* [Blender](https://www.blender.org/) Software
* Access to [Jedipedia's World Viewer](https://swtor.jedipedia.net/viewer)
* Access to [Jedipedia's File Reader](https://swtor.jedipedia.net/reader)

### Assumptions:
* You have a Full and up-to-date Extract of SWTOR from the GUI Slicer tool.
* You're already familiar with importing GR2 files and Blender's coordinate system.
* [You're capable of applying Shaders and Textures to objects in Blender.](https://github.com/SWTOR-Slicers/WikiPedia/wiki/Assigning-materials-and-textures-to-environmental-and-arquitectural-elements,-furniture,-props,-ships,-vehicles-and-weapons)

***
# Locating Area IDs, and Downloading Area JSONs

The first step of importing an area is knowing what area you want to import. For the sake of this tutorial we're going to be focusing on the Sith Warrior's 'Fury' player ship. The steps for this area will apply to all other areas as well.

1. Navigate to [Jedipedia's World Viewer](https://swtor.jedipedia.net/viewer) and located from the `Player ships` category the `Fury (Sith Warrior)` entry. Simply click on this to populate the `AreaID` in the textbox below the `1. Choose an area` heading as seen below. Copy this Area ID to the clipboard or a text document for use in the next step. We're not done with the World Viewer!

<p align="center"><img src="https://github.com/SWTOR-Slicers/WikiPedia/blob/main/images/export_area_data_010.png" alt="AreaID Image Here"><br></p>

2. Navigate to [Jedipedia's File Reader](https://swtor.jedipedia.net/reader) and click the `Add Assets` button, then navigate to your `Assets` Directory and select all the `.tor` files within this folder and open them. Loading can take between 10-60 seconds, so perfect time to check your phone.
   - Steam Install Location: `C:\Program Files (86)\Steam\steamapps\common\Star Wars – The Old Republic\Assets`
   - SWTOR Launcher Install Location: `C:\Program Files (x86)\Electronic Arts\BioWare\Star Wars - The Old Republic\Assets`

<p align="center"><img src="https://github.com/SWTOR-Slicers/WikiPedia/blob/main/images/export_area_data_020.png"><br></p>

3. Once all the `.tor` files have loaded into the File Reader, switch to the 'Files' tab on the top left, and then in the input search box paste or type in the `AreaID` we found earlier. In this case, the `AreaID` is `4611686051284477081`. Doing that will narrow the displayed files to a handful all relating to the `spc_ps_sith_warrior` area, these are the `.dat` files, commonly referred to as `area.dats`.

<p align="center"><img src="https://github.com/SWTOR-Slicers/WikiPedia/blob/main/images/export_area_data_030.png"><br></p>

4. Whilst you could go through each individual `area.dat` and download them all, in most cases it's quicker and easier to import a whole area unless you know you'll only need a certain section, and are willing to spend the time working out which `area.dat` is the one you require. For this tutorial, we will be importing the entire Sith Warrior's Fury. Continently, the `.dat` file of any area is called `area.dat`, and will encapsulate all subareas such as `ps_sith_exterior.dat`, `ps_sith_int_backkaracks.dat`, `ps_sith_int_captain_room.dat`, etc.

***
# Configuring the Area Assembler Addon

***
# Using the Area Assembler Addon