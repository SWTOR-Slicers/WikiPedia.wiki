<h4 align="center">This Guide is still under development but is considered to be in a useable state.
<br>
Incomplete sections are marked with an exlimation mark (!) before their importance level.

***


This guide will provide a basic rundown on how to find the relevant gr2 objects and textures for your in-game character model.

***

### Tools Required:
* GR2/SWTOR Importer Plugin ([Current](https://github.com/SWTOR-Slicers/Granny2-Plug-In-Blender-2.8x) or [Legacy](https://github.com/SWTOR-Slicers/Granny2-Plug-In-Blender-2.8x/releases/tag/v.3.0))
* [Blender](https://www.blender.org/) Software
* Access to [Jedipedia's File Reader](https://swtor.jedipedia.net/reader)

### Assumptions:
* You're already familiar with importing GR2 files into Blender.
* [You're capable of applying Shaders and Textures to objects in Blender.](https://github.com/SWTOR-Slicers/WikiPedia/wiki/Assigning-materials-and-textures-to-environmental-and-arquitectural-elements,-furniture,-props,-ships,-vehicles-and-weapons)

***
The PSC Node
1. This guide assumes you have a character customization already created from within SWTOR. For the duration of this guide, we will be using the following example:

<p align="center"><img src="images/under_construction_000.png"><br></p>

2. Navigate to [Jedipedia's File Reader](https://swtor.jedipedia.net/reader) (the link is available at the top left corner of the World Viewer page, too) and click the `Add Assets` button, then navigate to your SWTOR game files' `Assets` Directory and select all the `.tor` files within this folder, then open them. Loading can take between 10-60 seconds (there are progress indicators), so perfect time to check your phone.
   - Steam Install Location: `C:\Program Files (86)\Steam\steamapps\common\Star Wars – The Old Republic\Assets`
   - SWTOR Launcher Install Location: `C:\Program Files (x86)\Electronic Arts\BioWare\Star Wars - The Old Republic\Assets`

<p align="center"><img src="images/export_area_data_020.png"><br></p>

3. Once all the `.tor` files have loaded into the File Reader, switch to the 'Nodes' tab on the top left, and then, in the input search box `psc.` and navigate to the correct class, gender and then race for your character. In this case, the character example is a Bounty Hunter, Female, Human. If you're familiar with the nodes you can also type the full node path into the search box, for example. `pcs.bounty_hunter.female.human`.

<p align="center"><img src="images/under_construction_000.png"><br></p>