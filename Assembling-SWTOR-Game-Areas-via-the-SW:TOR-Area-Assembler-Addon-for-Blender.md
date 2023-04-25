# Warning: This guide assumes you are using 32bit SWTOR assets extracted from prior to SWTOR Game Update 7.2.1. Whilst in the future the usage of 64bit assets will become mainstream, currently all instructions are written with the legacy assets in mind. This message will be removed when our migration to 64bit asset usage is complete.
***

This guide will focus on finding and assembling in-game areas extracted from SWTOR via Jedipedia's 'File Reader' app, which allows us to export assembly instructions in a .json format for the SW:TOR Area Assembler Blender Addon to read and import .gr2 objects with. Included in this guide will be how to find area IDs, how to download the required .json files, and the features and limitations of the addon written by ZeroGravitas and Crunch.

Please note: Just because this guide as been written in a way that makes sense to me, does not mean it will to you. Please reach out via the Slicer's Discord if something is confusing, wrong, or could be worded better.

***

### Tools Required:
* A Full [Slicers GUI](https://github.com/SWTOR-Slicers/Slicers-GUI) Extraction (a 'Static' preset-based one might work, too, but that hasn't been thoroughly verified yet).
* GR2/SWTOR Importer addon for Blender ([Current Version](https://github.com/SWTOR-Slicers/Granny2-Plug-In-Blender-2.8x)).
* Area Assembler addon for Blender ([Current Version](https://github.com/SWTOR-Slicers/SWTOR-Area-Assembler/releases)).
* The free [Blender](https://www.blender.org/) 3D Software.
* Access to [Jedipedia's World Viewer](https://swtor.jedipedia.net/viewer).
* Access to [Jedipedia's File Reader](https://swtor.jedipedia.net/reader).

### Assumptions:
* You have a Full and up-to-date Extract of SWTOR from the GUI Slicer tool.
* You're already familiar with importing GR2 files and Blender's coordinate system.
* [You're capable of applying Shaders and Textures to objects in Blender](https://github.com/SWTOR-Slicers/WikiPedia/wiki/Assigning-materials-and-textures-to-environmental-and-arquitectural-elements,-furniture,-props,-ships,-vehicles-and-weapons), be it manually or through some of our other Blender addons.

***
# Locating Area IDs, and Downloading Area JSONs

The first step of importing an area is knowing what area you want to import. For the sake of this tutorial we're going to be focusing on the Sith Warrior's 'Fury' player ship. The steps for this area will apply to all other areas as well.

1. Navigate to [Jedipedia's World Viewer](https://swtor.jedipedia.net/viewer) and locate in the `Player ships` category the `Fury (Sith Warrior)` entry. Simply click on this to populate the `AreaID` in the textbox below the `1. Choose an area` heading as seen below. Copy this Area ID to the clipboard or a text document for use in the next step. We're not done with the World Viewer!

<p align="center"><img src="https://github.com/SWTOR-Slicers/WikiPedia/blob/main/images/export_area_data_010.png" alt="AreaID Image Here"><br></p>

2. Navigate to [Jedipedia's File Reader](https://swtor.jedipedia.net/reader) (the link is available at the top left corner of the World Viewer page, too) and click the `Add Assets` button, then navigate to your SWTOR game files' `Assets` Directory and select all the `.tor` files within this folder, then open them. Loading can take between 10-60 seconds (there are progress indicators), so perfect time to check your phone.
   - Steam Install Location: `C:\Program Files (86)\Steam\steamapps\common\Star Wars – The Old Republic\Assets`
   - SWTOR Launcher Install Location: `C:\Program Files (x86)\Electronic Arts\BioWare\Star Wars - The Old Republic\Assets`

<p align="center"><img src="https://github.com/SWTOR-Slicers/WikiPedia/blob/main/images/export_area_data_020.png"><br></p>

3. Once all the `.tor` files have loaded into the File Reader, switch to the 'Files' tab on the top left, and then, in the input search box, paste or type in the `AreaID` we found earlier. In this case, the `AreaID` is `4611686051284477081`. Doing that will narrow the displayed files to a handful, all relating to the `spc_ps_sith_warrior` area: these are the `.dat` files, commonly referred to as `area.dats`.

<p align="center"><img src="https://github.com/SWTOR-Slicers/WikiPedia/blob/main/images/export_area_data_030.png"><br></p>

4. Whilst you could go through each individual `area.dat` and download them all, in most cases it's quicker and easier to import a whole area unless you know you'll only need a certain section, and are willing to spend the time working out which `area.dat` is the one you require. For this tutorial, we will be importing the entire Sith Warrior's Fury. Continently, the `.dat` file of any area is called `area.dat`, and will encapsulate all subareas such as `ps_sith_exterior.dat`, `ps_sith_int_barracks.dat`, `ps_sith_int_captain_room.dat`, etc.

5. Select `area.dat` from the search list and scroll down until you see a heading labeled `Assets` with a large button labeled `Extract as zipped JSON`. Download and save the ZIP file generated by this button to somewhere easily accessable, and unzip the included directory which contains the `.json` files we'll require for the final step in Blender.

<p align="center"><img src="https://github.com/SWTOR-Slicers/WikiPedia/blob/main/images/export_area_data_050.png"><br></p>

6. Congratulations, you've completed your first steps. Continue onto the next section to download and install the SWTOR Area Assembler Plugin.

***
# Configuring the Area Assembler Addon
It is recommended to use the latest version of Blender which is Blender 3.5, however the following instructions should remain accurate for older, and newer Blender releases.

1. Download the latest version of the Area Assembler Plugin by clicking [here](https://github.com/SWTOR-Slicers/SWTOR-Area-Assembler/releases) which is packed in a ZIP Folder and does not require extraction prior to use, as Blender will handle that automatically when we load the Addon. Make sure to save this to an easy to locate location such as your Desktop or Download folder.

<p align="center"><img src="https://github.com/SWTOR-Slicers/WikiPedia/blob/main/images/under_construction_000.png"><br></p>

2. Open Blender and Select from the top Menu Bar `Edit > Preferences... > Add-ons > Install...` which will open a file import navigation window. From this window locate the `SWTOR Area Assembler` zip file that we downloaded in the step above (**NOT** the `Area.dat` ZIP we downloaded in the previous section), select it, and then click `Install Add-on`.

<p align="center"><img src="https://github.com/SWTOR-Slicers/WikiPedia/blob/main/images/under_construction_000.png"><br></p>

3. After a second or two Blender will reload the Add-on's list, and present you with the newly installed Addon. Click in the empty checkbox to enable the Addon, but stay on the page as you will need to populate some information. If Blender doesn't automatically show you the `SWTOR: Area Assembler Addon` as the only result and instead you see the full list of Addons, use the search bar on the top right of the Preferences window to narrow your results until you find it (type, for example, 'sw', and it should pop up immediately).

<p align="center"><img src="https://github.com/SWTOR-Slicers/WikiPedia/blob/main/images/under_construction_000.png"><br></p>

4. After enabling the Addon and expanding its information box by pressing the small down arrow, you will see a `Preferences` section with a text input box labeled `SWTOR Resources`. In this field you will need to enter the full path to your Slicers GUI or similar SWTOR extraction tool, up to and including the `resources` folder you ought to find in there. It should be something like `C:\Users\YOU\Documents\resources` or whatever path you specified when doing your extraction in [this guide](https://github.com/SWTOR-Slicers/WikiPedia/wiki/Installing-Slicers-GUI-and-extracting-SWTOR-game-assets).

<p align="center"><img src="https://github.com/SWTOR-Slicers/WikiPedia/blob/main/images/under_construction_000.png"><br></p>

5. Once you've set your path, you can close the Preferences Window. It shouldn't be necessary to close and relaunch Blender. Still, doing so will ensure the add-on is correctly installed, which can be validated by going to `File > Import > SWTOR (area .json)`.

<p align="center"><img src="https://github.com/SWTOR-Slicers/WikiPedia/blob/main/images/under_construction_000.png"><br></p>

6. If the option to import `area.json` files is now in your import menu, congratulations, you're done with another section and can proceed to the final one!

***
# Using the Area Assembler Addon

1. The very first step of importing an area is remembering where you downloaded the `Area.zip` file to, once you've located it, extract its entire contents so the containing .json files are accessible in their own directory. If you downloaded a `Area.json` file directly, then you can skip this step as there's nothing to unzip.

2. Moving back to Blender, navigate to `Window > Toggle System Console` for Windows Users. This step is technically optional, but highly recommended so you can see your imports progress when we begin, and will also provide some useful debugging and status information as it goes. Opening the system console will open a black text-based window which can be repositioned and resized where ever you want.

<p align="center"><img src="https://github.com/SWTOR-Slicers/WikiPedia/blob/main/images/under_construction_000.png"><br></p>

3. Once you've opened (or not) the System Console, navigate to `File > Import > SWTOR (area .json)` and this time select the `SWTOR (area .json)` option, which will open a navigation window. Whilst here, take note of the import options on the right hand side, which will allow you toggle on/off various quality of life features which have been added. Hovering over the item name with your cursor will display a tool tip giving a brief explanation of its purpose. For now, leave the defaults set.

<p align="center"><img src="https://github.com/SWTOR-Slicers/WikiPedia/blob/main/images/under_construction_000.png"><br></p>

4. Navigate to where ever your `area.json` files have been saved, which will be in the directory you created when unzipping the `area.zip` file in Step 1 of this section. Here you can select as many, or as few of the `.json` files as you like. The importer will process whatever you tell it to, however the more files you import, the longer the process will take. For this guide, we will select everything by pressing `A`, or manually highlight all the displayed `.json` files used by the Sith Warrior's Fury. With these files selected, click the `Import Area .json` button, and wait.

<p align="center"><img src="https://github.com/SWTOR-Slicers/WikiPedia/blob/main/images/under_construction_000.png"><br></p>

5. Continue waiting. If you opened the system console you'll likely be able to see a flurry of activity as it sets about importing and processing each .gr2 file. If you didn't open the system console, your Blender has likely gone 'non-responsive' and 'frozen'. Don't be alarmed, its still working in the background. If importing takes more than 10-20 minutes you may want to consider starting again, however - This time open your Blender System Console as per Step 2 in this Section.

6. When the Addon has finished processing the files, you should see the untextured model of the Fury, ready for you to apply your own Uber Shaders. This process is outside of the scope of this guide, however for a quick and easy solution, please refer to ZeroGravitas' [ZG SWTOR Tools](https://github.com/SWTOR-Slicers/ZG-SWTOR-Tools/) which has a one-click materials application process.

7. Congratulations, you've assembled your first area. Now go forth, recreate the game in Blender and enjoy your lag!