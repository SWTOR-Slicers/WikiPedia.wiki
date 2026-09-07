# Jedipedia.net's File Reader WIP

---

- [Introduction.](#introduction)
- [Nodes as the most complete source of information.](#nodes-as-the-most-complete-source-of-information)
- [File Reader's user interface.](#file-readers-user-interface)
- [Loading the game's .tor files:](#loading-the-games-tor-files)
- [Navigating the Item Information Area.](#navigating-the-item-information-area)
- [Exporting files.](#exporting-files)
  - [Saving nodes and assets as their original files.](#saving-nodes-and-assets-as-their-original-files)
  - [Saving node information as JSON files.](#saving-node-information-as-json-files)
- [Ways to use this tool.](#ways-to-use-this-tool)

---

## Introduction.

**[Jedipedia's File Reader](https://swtor.jedipedia.net/reader) is a powerful tool that lets us inspect SWTOR's game data without needing to do an assets extraction. It can preview objects, textures, animations, sounds, etc. and it can export some of those, if a file at a time.**

**It is the primary tool for SWTOR datamining, as it shows information that goes far beyond just the audiovisual aspects of the game**.

**SOME DATA CRUCIAL FOR 3D WORK IS ONLY AVAILABLE THROUGH FILE READER**: Character Creator's sliders-related data, garmenthue IDs used by characters and armor, location data… We will show a few recipes for solving such stuff.

![alt text](images/file_reader_gral_010.png)

**Using File Reader doesn't alter the game's files in any manner**: it is safe to use without fear of breaking something. **It works locally in our computers**: once the tool's page has been loaded, everything it does happens in our PCs or Macs without eating Internet quota.






## Nodes as the most complete source of information.

**File Reader lets us see the game's data as both a hierarchy of files and as a "node tree".**

**Nodes hold information on how each logical game element relates to the rest, and which files (if any) it uses and how**.

Nodes can describe such things as a weapon's stats, a player character's hair color reference, a dialogue's tree… and how it relates to other nodes and files: a dialogue's lipsync animation file, the hair color's garmenthue file, an attack ability's animation sequence file…

**The node tree organizes game information in a way that makes sense to the developers and the game's engine**.

For example, the information about our player character looks' options, that the Character Creator exposes in the game, is stored in the node tree's **`pcs`** branch, which forks into classes, each of which forks into genders, each of which holds the nodes for all the available species (e.g.: pcs -> bounty_hunter -> female -> chiss node).

**Each node has**:
* A **Global ID** (**GUID**, "Globally Unique Identifier") which is just a long number (e.g: 16141092652040033155).
* And a **FQN** ("Fully Qualified Name") **which is the path to where the node is located in the node tree** (e.g.: **`pcs.bounty_hunter.female.chiss`**).

**In Jedipedia's database, many search results show both the GUID and the FQN in their pages**, which makes finding their nodes in File Reader very easy (we can just copypaste any of them to the appropriate File Reader search field). See this armor chest piece's example:

![alt text](images/file_reader_gral_040.png)

(The actual node tree data is stored in the **swtor_main_global_1.tor** file, which isn't human-readable, and even if it were it is very complex. that's why File Reader)





## File Reader's user interface.

We can access File Reader from **[Jedipedia.net](https://swtor.jedipedia.net/en)**'s top menu or by a **[direct link](https://swtor.jedipedia.net/reader)**.

![alt text](images/file_reader_gral_005.png)

Its page is divided into a **Navigation Menu** (left panel) and an **Item Information Area** (right panel).

![alt text](images/file_reader_gral_015.png)

* **Navigation Menu**: where we load .tor game files, and view their content by selecting it in the following tabs:
  
    ![alt text](images/file_reader_gral_020.png)


  * **Archives tab**: it lets us load the game's .tor files (a compressed format similar to .zip) and lists the ones already loaded. Clicking on them lets us see their content as a flat list of files in the Item Information Area. 
  * **Files tab**: merges the content of the .tor files into a common hierarchy of folders (the same one we see when we extract them with **[ExtracTOR](ExtracTOR.md)**). Depending on how many .tor files we have loaded, this structure of folders will be more or less filled.
  * **Nodes tab**: shows the game's node tree (only if the **swtor_main_global_1.tor** file has been loaded in the Archives tab).
  
  **Keyboard shortcuts**: 
  * **F1, F2, F3**: Switch between Archives, Files and Nodes.
  * **Ctrl+O**: Open a file (by name) or node (by FQN or ID).



* **Item Information Area**: where a new tab appears every time we select something for inspection, letting us go back and forth between them. **Depending on the data to be shown, File Reader will use different tables arrangements and asset previewers**.

  ![alt text](images/file_reader_gral_030.png)

  **Keyboard shortcuts (learning the Close Tab ones at the very least is imprescindible**, as there are no other means to do it, and it is easy to end up accumulating dozens of open tabs).
  * **Tab, Shift+Tab**: Switch between open tabs.
  * **Shift+W**: Close current tab, **Alt+W**: Close all tabs.

Many elements in both sections show tooltips when hovering the cursor over them. For example, hovering over a FQN will show the matching GUID.

![alt text](images/file_reader_gral_050.png)







## Loading the game's .tor files:

They are typically stored in one of those positions:

- If you're using the Steam version of SWTOR:  
  **``C:\Program Files (x86)\Steam\steamapps\common\Star Wars - The Old Republic\Assets``**.

- If you're using the SWTOR Launcher from the SWTOR website:  
  **``C:\Program Files (x86)\Electronic Arts\BioWare\Star Wars - The Old Republic\Assets``**
  
- **You can load any .tor files from anywhere else**: from a Public Test Server (PTS) install, from a backup before the recent character modernization, from an old copy of the 32-bits versions… It doesn't even have to be a whole set.

**To load them, we use the Archives tab's `Add .tor files` button**. It lets us add one, several, or all .tor files, in one go or in successive ones.

![alt text](images/file_reader_gral_060.png)

* **The simplest approach is to just LOAD ALL OF THEM AT ONCE**, as knowing which file has what can be rather difficult.

  **That could take from 4 to 20 seconds depending on our computer's speed, but we don't need to wait until it finishes: we can start navigating and searching right away**. Either the result appears instantly or it takes it a bit to show up.

* **Loading a single or a few .tor files can be useful to find which .tor files hold certain assets** (and there are ways to use the ExtracTOR app on only those .tor files).

(The menu besides the button is only needed when we want to load Public Test Server files and aren't using Steam's launcher).





## Navigating the Item Information Area.

* In this area, many references to other elements come with a little yellow link icon. Clicking it will open the referenced element, typically in a new tab.

    ![alt text](images/file_reader_gral_080.png)

* File Reader, whenever possible, will show previews of images, models, animations, sounds, conversations, etc.

    ![alt text](images/file_reader_gral_070.png)


## Exporting files.

File Reader lets us save individual asset files (models, textures, sounds, etc.), which might be more practical than doing a full asset extraction with ExtracTOR for small jobs that just require one or a few more files.

It also lets us export node data as JSON files, individual ones or whole node tree branches and sub-branches.

### Saving nodes and assets as their original files.

We can save the inspected element's data as a file, using the top right corner **`Extract`** link.

![alt text](images/file_reader_gral_090.png)

* If the element is an actual game asset file (an image, a 3D object, an index.xml file, etc.), the result is the same kind of file we would get if we had done an assets extraction with the ExtracTOR app.

* If we are inspecting a node, the result of exporting it won't typically be human-readable.

* **Also, if the file or node lists sub-elements that File Reader can preview, it might give us options to save them directly**. For example, sounds that it can save in formats such as .ogg (Windows and many audio players understand it) or .wem (a popular game audio format).

### Saving node information as JSON files.

File reader lets us export a node's information as a JSON file, to facilitate further analysis and to process them with our own tools. There are two means:

* **Single nodes**: while inspecting a selected node in Item Information Area, by using the **`Download: JSON`** link at top right corner.
  
  ![alt text](images/file_reader_gral_092.png)

* **Whole node tree branches**: in the Navigation Menu's Nodes Tab, by right-clicking on any branch or sub-branch of the node tree and selecting **`Download JSON as ZIP`** in the emerging contextual menu.  
  
  ![alt text](images/file_reader_gral_093.png)

  Depending on how many nodes the branch or sub-branch has, File Reader will take its time gathering the nodes, converting them to JSON files, and compressing them as a single .zip. As there is no visible feedback, we have to wait until a standard file dialog window appears letting us select where to download it. We can do other things while we wait, even launch more JSON exports.

Something to take into account about these JSON files is that their data will show objects' names as their numerical IDs instead of their developer-friendly ones ("4611686029591500087" instead of "spnMaxLivePerGroupSize"). A quick and dirty way to identify what's what is, while in the Item information Area, by twirling the **Toggle Field ID Column** widget to show a **Field ID column**, making them easy to copy-paste.
  
  ![alt text](images/file_reader_gral_100.png)
  
  ![alt text](images/file_reader_gral_110.png)

The same numerical IDs issue applies to the objects' values, too (enumerated data types, labels, text string references, etc.).

A main source of information for these relationships is the **`client.gom`** file, which can be found in the **Files Tab** at **`systemgenerated/client.gom`** (it's faster to just type "client.gom" in its search field). Things get more convoluted from there on 😅😓.


## Ways to use this tool.

Oftentimes we'll start by looking for something in Jedipedia's Database Search using its in-game name (say, "Casual Vandal Jacket"). If the results don't give us directly what we need, we'll copy the FQN ("itm.mtx.armor.season4.sexy_v08.chest") or GUID ("16141170170017167441") and move on to File Reader, loading the game files and then pasting the FQN or the GUID to the appropriate search field.

In other cases, when we know the name of a file we need, we'll just type or copypaste it in one of File Reader's search fields. We might need to fill a Body Type or Gender wildcard (or just omit them and let show all the variants in the search results).

File Reader will show so much data that the results can feel overwhelming: too many strange labels and cross-links, specially when dealing with nodes. But we don't need to know everything, and typically we'll be doing the same things over and over and they'll quickly become second nature. Using the web browser's in-page text search helps highlight the labels we need to check.

We'll show some use cases and list a few of the most useful node tree branches and labels in the pages following this guide.