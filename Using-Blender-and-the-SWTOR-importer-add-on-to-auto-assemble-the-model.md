Now that we have the character's folder filled with the assets we need (meshes and textures), we can use one of the features of our [**Blender .gr2 Importer Add-on**](https://github.com/SWTOR-Slicers/Granny2-Plug-In-Blender-2.8x), which is to read the information in that folder's "paths.json" file to automatically grab its assets, and assemble and texture them for us.

(For those of you who have never used Blender, we recommend you to try at the very least the first four videos of [**Blender Foundation's official YouTube guide to Blender**](https://www.youtube.com/watch?v=MF1qEhBSfq4&list=PLa1F2ddGya_-UvuAqHAksYnB0qL9yWDO6): they are very short (they total some 25 minutes), friendly, to the point, and will give you a feel for the app's user interface and teach you some basic navigation that will let you move the camera around your assembled character)

This add-on's installation follows Blender's usual conventions: download the add-on's .zip file, **DON'T decompress it**, and install it via Edit menu > Preferences > Add-ons > Install. Activate it by clicking on its checkbox (no need to relaunch Blender) and it'll show up in the File menu > Import and Export submenus:

![](https://github.com/SWTOR-Slicers/WikiPedia/blob/main/images/extracting/locator-and-populator/autoassembling_10.png)

## Make sure of choosing the "paths.json" file instead of the "IMPORT_THIS.json" one.

![](https://github.com/SWTOR-Slicers/WikiPedia/blob/main/images/extracting/locator-and-populator/autoassembling_20.png)

(The latter is meant to be imported by TORCommunity.com's Character Designer as a means to reload the character for further modification, instead)

After a few seconds, the character will appear, assembled and textured. They'll show up very tiny, as if a tenth of their "real world" measurements, so, we'll have to zoom in or do a Fit To View to fully appreciate the results. And if the character appears as a textureless, greyscale model, most probably the 3D viewport's shading mode was set to solid mode. To change it to Material Preview mode we click on the Viewport Shading buttons row's second ball from the right.

![](https://github.com/SWTOR-Slicers/WikiPedia/blob/main/images/extracting/locator-and-populator/autoassembling_30.jpg)


### Binding the model to an animating skeleton.

At this time, the .json importer won't bind the assembled model to a posing skeleton. Until that feature is added, we need to do that manually, which is a very easy operation, hardly a few clicks away.

First of all, we'll have to collect the skeleton object. For that, we need to open the "skeleton.json" file (next to where the "paths.json" one was) in a text editor (for example, Windows' Notepad), see the file path written there (it's relative to the EasyMYP extraction's "resources" subfolder's insides), locate the file, and import it with the .gr2 import option. It'll show up as a series of dots around the character (some of them fairly away from them. Don't worry, that's normal).

Once you have it in there, you can follow this guide to attach the character's objects to it: [**Binding a character to a posing skeleton**](https://github.com/SWTOR-Slicers/WikiPedia/wiki/Binding-a-character-to-a-posing-skeleton).