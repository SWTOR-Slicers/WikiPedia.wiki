***

#### WARNING: there is an incompatibility between the SWTOR .gr2 Importer Add-on and Blender's recent 3.0 release. Old projects work OK but new object imports produce incorrectly built Materials.


Blender has changed the Principled BSDF shader's Subsurface Scattering algorithm defaults from "Christensen-Burley" to "Random Walk" (see the second menu in such shader node). That introduces a few new parameters in the shader that change their previous order and break the way the nodegroup's internal wiring worked. We need to solve that for it to work again, while making sure that it keeps on being compatible with 2.8 and 2.9.

Again, there is no problem with importing meshes or assembling characters in Blender 2.9 and opening the resulting project in Blender 3.0: Blender keeps the old SSS setting so everything works OK.

**As soon as we update the add-on we'll announce it in these pages and in the Slicers GUI Discord server.**

***

## Welcome to the SWTOR Slicers wiki!

This is where we pool all the knowledge we are gathering on SWTOR's data and how to use it, be it to discover what BioWare is cooking (datamining), to enhance our SWTOR experience by changing the game's looks (modding), and to make art out of the game's assets or immortalize our player characters through other 3D apps or even 3D-printing (extracting)!

We realize the information and guides we present here might be a little overwhelming. It's getting far, _far_ better: the Slicers gang is building simpler, easier tools that keep all the drudgery down to a minimum. Still, it's good to know what's what and where it is, because it allows for interesting experimentation.

There's much to add to this guide yet. We'll be filling the holes and updating its content as new tools and methods arise, so, keep an eye on it. Also, we encourage you to join our [**Discord Server**](https://discord.gg/XfHFjSN), where you will be able to interact with fellow hobbyists in a direct manner, find help if you get stuck, and even contribute if you feel like it.

### Now, if your main interest is recreating your player characters in [Blender](https://blender.org/), the popular, free 3D app, or use it as an intermediate step to bring them to other apps, we can direct you straight to [this guide on how to do it in the most automated, hassle free way so far](https://github.com/SWTOR-Slicers/WikiPedia/wiki/locating-swtor-characters-assets-automatically).

***

Change Log:

3 Dic, 2021
*  **Added warnings of an incompatibility between the .gr2 Importer Add-on and Blender 3.0**. It's a relatively minor one, which could be solved rather quickly.

10 Nov, 2021
* **Added a "Highlights" section at the beginning** to make some of the most sought after topics more visible. Still, the wiki's index and structure seems to need a less orderly and more to-the-point structure 🤔.

*  **Added Kunitsa's texture upscaling guide**.

19 Aug, 2021
*  **Updated the screencaps of the Slicer GUI** to reflect the additions to its UI. **Added mentions to the Alien Heads Mod in its installation guide** to help newcomers led there by that mod's instructions.

8 Jul, 2021
*  The **Slicers GUI** tool seems to work well enough to promote it as a replacement to EasyMYP for game asset extractiions, so, the wiki pages have been updated to reflect that.

27 Jun, 2021
*  **The .gr2 Import/Export add-on is now compatible with Blender 2.93**. All compatibility warnings in the wiki have been retired.
