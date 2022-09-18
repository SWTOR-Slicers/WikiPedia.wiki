**The contents of this section aren't needed at all for the normal operation of our tools, so, you can just bypass it.** Still, when things go wrong, a little knowledge of how things work can help immensely.

Lets go to TORCommunity.com's Character Creator and build a Player Character with a certain variety of features: tattoos, horns and hair, armor gear that exposes skin, etc. We export the character as a .zip file and decompress it. The result, previous to processing it with the Slicers GUI tool, is this structure of files and folders.

The one that concerns us most is **`paths.json`**: it lists all the assets' filepaths that Slicers GUI will use to look for them and populate the folders, and the same data will be used by our Blender Add-on to import and assemble them. If some error happens, it's most probably in those filepaths.

