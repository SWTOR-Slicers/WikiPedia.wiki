Binding an imported SWTOR character to a posing skeleton or "armature" is the simplest thing, a ten seconds or less-long operation!

1. Select all the character's objects.
2. Select the skeleton last.
3. Parent the objects to the skeleton with the 

The [**.gr2 import/export add-on**](https://github.com/SWTOR-Slicers/Granny2-Plug-In-Blender-2.8x) for Blender has two fantastic features:

* It's able to import SWTOR's skeletons.

* When importing models, it preserves the rigging information (vertex groups and weights) they contain.

That makes binding models to posing skeletons a simple, 

## Skeletons in the closet.

If we rely on TORCommunity.com's tools (its player Character Designer or its database of NPCs), we won't need to search for the skeletons manually: they export the skeletons' name and path as a "skeleton.json" file, which the File Locator and Populator will collect for us.

Still, it's interesting to know where things are.

The game's skeletons are stored in `resources > art > dynamic > spec` as .gr2 object files. There we can find skeletons for all the diverse types of characters in the game (humanoids, big arm-little legs bipeds, cuadrupeds, etc.), mechanical contraptions (doors, elevator platforms, ships' moving parts, etc.), and other types of objects.

Humanoid skeletons are easy: they use the game's body type conventions:

* Female Body Type 1: `bfanew_skeleton.gr2`
* Female Body Type 2: `bfbnew_skeleton.gr2`
* Female Body Type 3: `bfnnew_skeleton.gr2`
* Female Body Type 4: `bfsnew_skeleton.gr2`

* Male Body Type 1: `bmanew_skeleton.gr2`
* Male Body Type 2: `bmfnew_skeleton.gr2`
* Male Body Type 3: `bmnnew_skeleton.gr2`
* Male Body Type 4: `bmsnew_skeleton.gr2`

Creature skeletons demand a bit of extra effort, as creatures of a same type reuse common skeletons and their names are a bit ambiguous ("cat_skeleton.gr2", "bull_skeleton.gr2", etc…).

## Binding the objects to the skeleton.

Let's suppose we have Lord Scourge, a Body Type 3 NPC. We have loaded the objects 