## WARNING: Blender 2.93 introduces an incompatibility with the .gr2 importer add-on. For the time being it's better to either stay on 2.92 or older, or do any SWTOR importing on 2.92 and move the results to 2.93.

Now that we have the character's folder filled with the assets we need (meshes and textures), we can use one of the features of our Blender .gr2 Importer Add-on, which is to read the information in that folder's "paths.json" file to automatically grab its assets, assemble and texture them for us.

![](https://github.com/SWTOR-Slicers/WikiPedia/blob/main/images/extracting/locator-and-populator/autoassembling_10.png)

Make sure of choosing the "paths.json" file instead of the "IMPORT_THIS.json" one. The latter is meant to be imported by TORCommunity.com's Character Designer as a means to reload the character for further modification, instead.