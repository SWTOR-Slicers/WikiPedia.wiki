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
* [You're familar with SWTOR's body type names (BFN, BMS, etc).](https://github.com/SWTOR-Slicers/WikiPedia/wiki/Replacing-body-parts-with-gear-vs.-putting-gear-on-top-of-body-parts#wear-no-underwear)
* You're already familiar with importing GR2 files into Blender.
* [You're capable of applying Shaders and Textures to objects in Blender.](https://github.com/SWTOR-Slicers/WikiPedia/wiki/Assigning-materials-and-textures-to-environmental-and-arquitectural-elements,-furniture,-props,-ships,-vehicles-and-weapons)

***
# The PSC Node and Index IDs
1. It is recommended to open a word processor to take notes as you go, as you will be copying and searching a lot throughout this guide. Excel, Wordpad or Notepad are all perfectly suitable. This guide also assumes you have a character customization already created from within SWTOR. For the duration of this guide, we will be using the example below, however you can use your own character.

<p align="center">![manual_cha_export_slider_001](https://github.com/SWTOR-Slicers/WikiPedia/assets/101841425/09e38fa6-54dc-4aa1-8916-9fe221d3e2ba)<br></p>

You may also want to start your note taking by creating a layout similar to this table, with three columns for `Field Name`, `Slider Value`, and `Index ID` as headings. `Head Index ID` will be required regardless of class, gender or race so ensure that is your first row. The other rows will be created/filled in as you follow this section of the guide, as they may be different depending on your class, genders and races.

<p align="center">
<table>
<thead>
  <tr>
    <th>Field Name</th>
    <th>Slider Value</th>
    <th>Index ID Value</th>
    <th>Model ID Value</th>
    <th>Material ID Value</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>Head Index ID</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>Nothing yet...</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>Nothing yet...</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
</tbody>
</table>
</p>

2. Navigate to [Jedipedia's File Reader](https://swtor.jedipedia.net/reader) (the link is available at the top left corner of the World Viewer page, too) and click the `Add Assets` button, then navigate to your SWTOR game files' `Assets` Directory and select all the `.tor` files within this folder, then open them. Loading can take between 10-60 seconds (there are progress indicators), so perfect time to check your phone.
   - Steam Install Location: `C:\Program Files (86)\Steam\steamapps\common\Star Wars – The Old Republic\Assets`
   - SWTOR Launcher Install Location: `C:\Program Files (x86)\Electronic Arts\BioWare\Star Wars - The Old Republic\Assets`

<p align="center"><img src="images/export_area_data_020.png"><br></p>

3. <p>Once all the `.tor` files have loaded into the File Reader, switch to the 'Nodes' tab on the top left, and then, in the input search box `psc.` and navigate to the correct class, gender and then select the race for your character. Please note it can take a few seconds for the node to fully load.
<br>
In this case, the character example is a Bounty Hunter, Female, Human. If you're familiar with the nodes you can also type the full node path into the search box, for example. `pcs.bounty_hunter.female.human`.

<p align="center"><img src="images/under_construction_000.png"><br></p>

4. When the psc node loads press `Ctrl + F` and do a search for your characters appropriate body type. For the example used in this guide we'll be searching for `bfn`. Two results will be found, you want to navigate to the section that has a number of entries below the body type ranging from 1 up and not the section that mentions `appPcsSkeletonDisplayList`.

These are the Head IDs, and are critical for every step after this. Compare the In Game Head Slider value to the Field Name column in this table, and take note of the Value associated with it. For our example, the head Field name is `16` and the value (Head Index ID) is `1184`. Write this down and clearly label it as `Head Index ID: 1184` or whatever your ID may be.

<p align="center"><img src="images/under_construction_000.png"><br></p>

5. Using the `Head Index ID` we just found, perform another search until you come to the section that has Field Names of `appSlotAge`, `appSlotComplexion`, etc. These are the other sliders that make up your characters unique look. Each category makes up one of the sliders, as different classes and races have slightly different sliders, we're not going to go through them all, but the principles are the same, and most names are self explanatory. Please note the one obvious exception to the 'names just make sense' rule is appSlotAge, which is actually the characters scars.

For every category under your Head Index ID (`1184`), go through and record the Field name, and the appropriate index value for each category. After you've gone through the list you should end up with notes or a table that looks like this:

<p align="center">
<table>
<thead>
  <tr>
    <th>Field Name</th>
    <th>Slider Value</th>
    <th>Index ID Value</th>
    <th>Model ID</th>
    <th>Material Index</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>bfn (Head Index ID)</td>
    <td>16</td>
    <td>1184</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>appSlotAge</td>
    <td>12</td>
    <td>1204</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>appSlotComplexion</td>
    <td>12</td>
    <td>1222</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>appSlotEyeColor</td>
    <td>2</td>
    <td>1070</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>appSlotFacePaint</td>
    <td>7</td>
    <td>1119</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>appSlotHair</td>
    <td>67</td>
    <td>5419</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>appSlotHairColor</td>
    <td>16</td>
    <td>5375</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>appSlotSkinColor</td>
    <td>20</td>
    <td>1108</td>
    <td></td>
    <td></td>
  </tr>
</tbody>
</table>
</p>

6. Congratulations, you now know all the Index IDs required for your character. The next section of the guide will explain how to locate them.
***
# Understanding Index IDs and Locating Model and Material IDs
1. This section will involve a lot more searching, and copy-pasting in the `psc` node we've been exploring. To start we're going to locate the head Model and Material IDs To do this, press `Ctrl + F` and search for the `Head Index ID` we found earlier, for the character example of this guide it is `1184`. Record the values for `appAppearanceSlotModelID` and `appAppearanceSlotMaterialIndex` in your notes, `1000970` and `1583915` respectively.

2. You will need to repeat Step 1 of this section for every Index ID Value you've found for each respective category. Not every Index ID Value will have an associated `appAppearanceSlotMaterialIndex`, in which case you can leave that blank in your notes. Some categories will have a field called `appAppearanceSlotType` which will give you an indication that you've found the right section, although not all do so use this as an aid not a requirement only. 

3. When you have completed finding all the required Model IDs and Material Index values, your notes should look like this:
<p align="center">
<p align="center">
<table>
<thead>
  <tr>
    <th>Field Name</th>
    <th>Slider Value</th>
    <th>Index ID Value</th>
    <th>Model ID</th>
    <th>Material Index</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>bfn (Head Index ID)</td>
    <td>16</td>
    <td>1184</td>
    <td>1000970</td>
    <td>1583915</td>
  </tr>
  <tr>
    <td>appSlotAge</td>
    <td>12</td>
    <td>1204</td>
    <td>1003688</td>
    <td></td>
  </tr>
  <tr>
    <td>appSlotComplexion</td>
    <td>12</td>
    <td>1222</td>
    <td>1415003</td>
    <td></td>
  </tr>
  <tr>
    <td>appSlotEyeColor</td>
    <td>2</td>
    <td>1070</td>
    <td>1001083</td>
    <td></td>
  </tr>
  <tr>
    <td>appSlotFacePaint</td>
    <td>7</td>
    <td>1119</td>
    <td>1003494</td>
    <td></td>
  </tr>
  <tr>
    <td>appSlotHair</td>
    <td>67</td>
    <td>5419</td>
    <td>3053962</td>
    <td>3053940</td>
  </tr>
  <tr>
    <td>appSlotHairColor</td>
    <td>16</td>
    <td>5375</td>
    <td>1721482</td>
    <td></td>
  </tr>
  <tr>
    <td>appSlotSkinColor</td>
    <td>20</td>
    <td>1108</td>
    <td>1001053</td>
    <td></td>
  </tr>
</tbody>
</table>
</p>
4. Congratulations, the easy part is over and we're done with the `pcs` node. You can close it using `Shift + W` and move onto the next section of the guide.

***
# Understanding Index IDs and Index.xml Files
Each of the Categories/Field Names we found above will have an associated `index.xml` file. These `xml` files are human readable instructions for the game which denote things such as `.mat.`, `gr2` and color `xml` files.

There is no right or wrong way to go about this section when it comes to taking notes vs finding the files immediately. This guide will assume you're noting down the files found throughout the various `index.xml` files and locating `.gr2` and `.mat` files at the end. However if you would prefer to locate the files as you go, it is recommended to open up a second copy of the File Reader in a new Browser Window so you can move between them without closing your `index.xml` search that is covered in Step 1 of this section.

1. Back on Jedipedia's File Reader switch to the 'Files' tab on the top left, and then, in the input search box type `index.xml`. Allow it a second to load, and then have a quick read through the various options below the `dynamic` category. To start, we'll find your characters head, so navigate to `Dynamic > Head > index.xml` and select that file. Index files can be large, so allow them a few seconds to load.

2. When the index file loads press `Ctrl + F` and do a search for your characters Head Model ID. For the example used in this guide we found the value of `1000970` so we'll look for that. The Model ID should appear only once in the correct `index.xml` file, and in this case is associated with a `BaseFile` of `head_human_bfn_asian_a02.gr2`.

3. As this asset has multiple material options, we're going to refer to the `Material Index` value we found to find which `.mat` file is correct. The head used in this guide has a `Material Index` of `1583915`, so if we look for that we'll find the correct `.mat` file is `head_human_asian_a02c01_f.mat`

