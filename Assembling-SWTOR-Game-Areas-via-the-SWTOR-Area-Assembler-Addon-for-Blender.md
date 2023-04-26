# Warning: This guide assumes you are using 32bit SWTOR assets extracted from prior to SWTOR Game Update 7.2.1. Whilst in the future the usage of 64bit assets will become mainstream, currently all instructions are written with the legacy assets in mind. This message will be removed when our migration to 64bit asset usage is complete.
***

This guide will focus on finding and assembling in-game areas extracted from SWTOR via Jedipedia's 'File Reader' app, which allows us to export assembly instructions in a .json format for the SW:TOR Area Assembler Blender Addon to read and import .gr2 objects with. Included in this guide will be how to find area IDs, how to download the required .json files, and the features and limitations of the addon written by ZeroGravitas and Crunch.

Please note: Just because this guide as been written in a way that makes sense to me, does not mean it will to you. Please reach out via the Slicer's Discord if something is confusing, wrong, or could be worded better.

***

### Tools Required:
* A Full [Slicers GUI](https://github.com/SWTOR-Slicers/Slicers-GUI) Extraction (a 'Static' preset-based one might work, too, but that hasn't been thoroughly verified yet).
* The free [Blender](https://www.blender.org/) 3D Software.
* GR2/SWTOR Importer addon for Blender ([Current Version](https://github.com/SWTOR-Slicers/Granny2-Plug-In-Blender-2.8x)).
* Area Assembler addon for Blender ([Current Version](https://github.com/SWTOR-Slicers/SWTOR-Area-Assembler/releases)).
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

6. Congratulations, you've completed your first steps. Continue onto the next section to download and install the SWTOR Area Assembler Addon.

***
# Configuring the Area Assembler Addon
It is recommended to use the latest version of Blender which is Blender 3.5, however the following instructions should remain accurate for older, and newer Blender releases.

1. Download the latest version of the Area Assembler Addon by clicking [here](https://github.com/SWTOR-Slicers/SWTOR-Area-Assembler/releases) which is packed in a ZIP Folder and does not require extraction prior to use, as Blender will handle that automatically when we load the Addon. Make sure to save this to an easy to locate location such as your Desktop or Download folder.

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

    The progress of the importing that the console shows goes through these stages:

    1. A fairly quick one where all the .json files' information is being gathered.
    2. The actual importing of the objects with some additional diagnostic data: imports, duplications, discardings…
    3. A parenting pass where child objects are parented to parent objects, inheriting their positions, rotations and sizes accordingly. Some failure warnings are expected here, as the area data doesn't include certain animated objects that would act as parents. See the [Known Limitations](https://github.com/SWTOR-Slicers/WikiPedia/wiki/Assembling-SWTOR-Game-Areas-via-the-SWTOR-Area-Assembler-Addon-for-Blender#known-limitations) and [To Do](https://github.com/SWTOR-Slicers/WikiPedia/wiki/Assembling-SWTOR-Game-Areas-via-the-SWTOR-Area-Assembler-Addon-for-Blender#to-do) sections at the end of this guide.
    4. A final object renaming pass.

6. When the Addon has finished processing the files, you should see the untextured model of the Fury, ready for you to apply your own Uber Shaders. This process is outside of the scope of this guide, however for a quick and easy solution, please refer to ZeroGravitas' [ZG SWTOR Tools](https://github.com/SWTOR-Slicers/ZG-SWTOR-Tools/) which has a one-click materials application process.

7. Congratulations, you've assembled your first area. Now go forth, recreate the game in Blender and enjoy your lag!

# The results

After importing, the areas' objects are organized in Collections. For each area (.json file), we get this Collection hierarchy:

    Area name

        Area name - Lights

        Area name - Terrains (if any)

        Area name - Objects

### About the lights:

The area data exported in the .json files contains references to light sources' positions and rotations, but nothing else about them (so far). As that information might be useful when lighting the locations in Blender, the addon produces generic point lights out of that data as a reference (this can be disabled via the importing options'checkboxes).

At this moment, things are set so that all the lights in a "room" (a .json file) share settings (light data block) such as type, intensity, color, etc., so, changing them for a light will change them for all the lights in the room. They can always be individualized by using the Object > Relations > Make Single User > Object + Data > Selected Object (or All if you need that) option.

### About the terrains:

We have preliminary support for processing heightmap-based terrain objects reference data. It imports terrain objects exported as .obj files by a tool still in development.

### About the objects:

Similar to the case of lights, many objects are linked duplicates sharing mesh data blocks, as that accelerates importing a whole lot. We are looking at the possibility of making them unlinked and see how that affects importing speed and Blender's responsiveness afterwwards. Meanwhile, any linked duplicate can be turned into a fully independent object through the usual means.

To facilitate debugging, the objects have some Custom Properties keeping some data from the .json files such as object ID, parent's object ID, the name of the .json file it came from, and some positional data that Jedipedia pre-calculated to check against.

# Importing options:

* **Skip dbo Objects** (default=on): Don't import design blockout (DBO) objects such as blockers, portals, etc.

    Those are game engine objects, invisible during gameplay, used by the level designers to set barriers to movement, mob spawning points, etc. Normally, such objects are just a nuisance for the purpose of assembling a game location in Blender, so, the default setting is on.

    However: we aren't fully sure yet about whether some of those objects determine the position, rotation and/or scale values of any visible objects in the scene (that is, they act as their parent objects) or not. Because of that, at the moment we are replacing them with Blender's Empties, which are a nuisance of their own but at least they aren't rendered in the scene. Once we determine they are safe to remove, we'll have this setting do so.

* **Create Scene Lights (default=on)**: automatically create basic scene lighting based on in-game lighting nodes (if their numbers exceed 100, they will be set as excluded from view for Blender responsiveness reasons).

* **Apply Final Rotation (default=on)**: disable to skip final rotation. All objects will need to be rotated in the X Axis 90 Degrees by the user.

    This is more of a diagnostic tool than anything else. Due to Blender's Z-is-up coordinate system being at odds with SWTOR's Y-is-up one, which is a source of complications when using SWTOR objects transformation data and chaining those transformations when parenting objects, we delay the final 90º rotation to the very last moment. Un-ticking this checkbox will bypass that rotation.

* **Apply Scene Scale (default=off)**: automatically scale the entire scene after import by 10x to better match Blender Units.

    SWTOR uses decameters as coordinates, so, objects are internally sized as their real world size divided by 10. As many advanced operations in Blender (physics simulations, automatic weighting, etc.) depend on objects having real world sizes, this option will resize the imported areas x10 for us if we need it.

* **Merge Multi-Objects (default=off)**: joins single .gr2 file-originated multi-meshes into single objects.

    Some of SWTOR's .gr2 objects contain several meshes at once. For example, there is an open crate object that has a separate lid and several tools spreaded around it, plus some invisible blocking object to keep a player from walking across it. These are the objects that slow down the importing process the most, despite some attempts at optimizing it. Then again, those are great objects for kitbashing if we keep their sub-meshes separate.

    Still, if one doesn't care for that, this option would just merge the sub-meshes into a single object, easier to pick and move around in Blender. This might marginally speed up the importing process if there are duplicates of this object listed in the .json files.

### Specific options for importing massive location data that can bring Blender's responsiveness to its knees.

After importing massive amounts of objects, such as a whole planet's set of .json area files, it's typical that Blender's responsiveness to operations such as a Select All or to launch a material processing on such a selection lags terribly. We are talking half minutes or worse just to respond to our cursor hovering over a button if this button has to do a check for a selection of objects before making itself clickable. Even just moving through an Outliner overloaded with thousands of objects will lag considerably.

The following options mitigate or fully eliminate that problem by hiding the objects in two manners that keep Blender from getting choked, and give us a chance to save the project and organize things a little before unhiding them.

* **Hide Objects After Importing (default=off)**: imported Area objects are hidden ('eye' icon off in Outliner, 'h' shortcut) to keep Blender more responsive when having massive amounts of objects per individual Collections.

    **Recommended for dealing with single .json files weighting in the MegaByte range**.

    Lag could persist, as the Outliner still has to list the objects, but it should be fairly tolerable.

* **Exclude Collections After Importing (default=off)**: imported per area (per .json file) Collections are excluded from the Viewport (checkbox in Outliner off, 'e' shortcut') to keep Blender fully responsive and be able to manage them without any lag at all.

    **Recommended when importing a massive number of areas, such as whole worlds**.

    Excluded Collections won't list their objects in the Outliner, as usual, which immediately alleviates the Outliner's workload and makes Blender brisky. The idea is to activate the specific area collection or collections we want to tinker with and deactivate them to move on to others instead of having it all active and crush poor Blender and our patience.

Excluding Collections resets the hide/show state of the Collections' contents. That means that if we enable both options the Hide Objects After Importing one won't produce any effect.


## Known Limitations: 

Jedipedia.net's .json files lack some object data, such as MAG-type ones (those are objects that use SWTOR's facial animation system instead of armatures to be animated, such as, say, windmills, or others that one wouldn't expect to be so, such as player spaceship holoprojectors, some chairs, etc. Until Jedipedia.net's .json export provides that information, we'll have to look for those objects by other means.

## To Do:
* Addon-side:
  * See if any standard Python module such as NumPy can be applied somehow to accelerate processing the accumulated area data.
  * Check the implications of making duplicates of imported objects unlinked.
  * imported objects may have Bone Bounds properties. Their duplicates don't. Investigate (it might have to do with armature-driven elements such as doors).
  * See if we can entirely disregard the Empties replacing DBOs.
  * Maybe transplant a materials processor from other addons, with little area-oriented utilities such as a emisive values changer, some Collection management, etc.

* Jedipedia-side:
  * Export richer data, such as MAGs' references.

* Materials-processing addons:
  * There are lots of little materials that we need to cover: animated holograms, vegetation, glass and water…

## Extras:

An old list from a Xentax forum thread post with extensions that match some of the ones inside the data we read from the .json files. Could be useful.
(See: https://forum.xentax.com/viewtopic.php?p=62258&hilit=engine#p62258 and https://forum.xentax.com/viewtopic.php?p=64104#p64104 )



File extension: .amk
Description: /engine/actionmark.amk.

File extension: .bil
Description: /engine/billboard.bil.

File extension: .bon
Description: /engine/bonetracker.bon.

File extension: .box
Description: /engine/genericbox.box.

File extension: .cam
Description: /engine/placeablecamera.cam.

File extension: .cdr
Description: /engine/cover/cover_dirty_region.cdr.

File extension: .cvr
Description: /engine/cover_point.cvr.

File extension: .ext
Description: /engine/projector.ext.

File extension: .fla
Description: /engine/flare.fla.

File extension: .fol
Description: /engine/follower.fol.

File extension: .fxp
Description: /engine/fxplaceable.fxp.

File extension: .hms
Description: /engine/heightmap.hms.

File extension: .lit
Description: /engine/light.lit.

File extension: .mir
Description: /engine/mirror.mir.

File extension: .osg
Description: In sectors XML: <CollisionFileName>data3D/sector_1011.osg</CollisionFileName>.

File extension: .p
Description: /engine/portal.p.

File extension: .phy
Description: /engine/physics.phy.

File extension: .phj
Description: /engine/physicsjoint.phj.

File extension: .rbd
Description: /engine/roombound.rbd.

File extension: .rgn
Description: /engine/region.rgn.

File extension: .sfq
Description: /engine/sf_gfx_quad.sfq.

File extension: .spn_activator
Description: /engine/spawnactivator.spn_activator.

File extension: .spn_c
Description: /engine/spawn_creature.spn_c.

File extension: .spn_crf
Description: /engine/spawn_crefac.spn_crf.

File extension: .spn_grp
Description: /engine/spawn_group.spn_grp.

File extension: .spn_lst
Description: /engine/spawn_list.spn_lst.

File extension: .spn_med
Description: /engine/spawn_medcenter.spn_med.

File extension: .spn_mov
Description: /engine/move_point.spn_mov.

File extension: .spn_p
Description: /engine/spawn_placeable.spn_p.

File extension: .spn_pt
Description: /engine/spawn_point.spn_pt.

File extension: .spn_rez
Description: /engine/spawn_rezpoint.spn_rez.

File extension: .spn_rly
Description: /engine/rally_point.spn_rly.

File extension: .spn_veh
Description: /engine/spawn_vehicle.spn_veh.

File extension: .stg
Description: /engine/stginstance.stg.

File extension: .trg
Description: /engine/trigger.trg.

File extension: .wtr
Description: /engine/basewater.wtr.

File extension: .wws
Description: /engine/wwiseaudio.wws.

File extension: .zzp
Description: /engine/zap.zzp.
