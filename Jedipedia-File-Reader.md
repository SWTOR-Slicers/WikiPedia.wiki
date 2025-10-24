# [Jedipedia.net](https://swtor.jedipedia.net/en)'s File Reader
![alt text](images/file_reader_gral_005.png)

![alt text](images/file_reader_gral_010.png)

## Introduction

**[Jedipedia's File Reader](https://swtor.jedipedia.net/reader) is a powerful tool that lets us inspect SWTOR's game data without doing a game assets extraction first. It can preview objects, textures, animations, sounds, etc. and it can export some of those, if a file at a time.**

**It is the primary tool for SWTOR datamining**, as it shows information that goes far beyond just the audiovisual aspects of the game.

**SOME DATA CRUCIAL FOR 3D WORK IS ONLY AVAILABLE THROUGH FILE READER**: Character Creator's sliders-related data, garmenthue IDs used by characters and armor, location data… We will show a few recipes for solving such stuff.

(**Using File Reader doesn't alter the game's files in any manner**: it's safe to use without fear of breaking something. **It works locally in our computers**: once the tool's page has been loaded, everything it does happens in our PCs or Macs without eating Internet quota)


## The importance of nodes:

**File Reader lets us see the game's data as both a hierarchy of files and as a "tree of nodes".**

**Nodes hold information on how each game element relates to the rest, and which files (if any) it uses and how**.

Nodes can describe such things as a weapon's stats, a player character's hair color, a piece of dialogue… and how it relates to other nodes and files: a dialogue's lipsync animation file, the hair color's garmenthue file's ID, an attack ability's animation sequence file…

**Each node has a Global ID (an unique identifier), and a FQN (or Fully Qualified Name) which is the path to where it is located in the node tree.**

**In Jedipedia's searchable database, each result typically shows both the ID and the FQN of the element**, which makes finding its node in File Reader very easy (we can just copypaste any of them to the appropriate File Reader search field).

![alt text](images/file_reader_gral_040.png)

(The actual node tree data is stored in the **swtor_main_global_1.tor** file, which isn't human-readable, and even if it were it is very complex anyway)


## File Reader's user interface:

Its page is divided into a **Navigation Menu** and an **Item Information Area**.

* **Navigation Menu**: where we load .tor game files, to view and select them or their contents in the following tabs:
  
    ![alt text](images/file_reader_gral_020.png)


  * **Archives**: it lets us load the game's .tor files (a compressed format similar to .zip) and lists the ones already loaded. Clicking on them lets us see what files they contain, as a flat list. 
  * **Files**: shows the content of those .tor files, merged into a hierarchy of folders (the same one we see when we extract them with ExtracTOR). Depending on how many .tor files we loaded, this structure of folders will be more or less filled.
  * **Nodes**: lists the game's node tree structure (if we have loaded the **swtor_main_global_1.tor** file).
  
  **Keyboard shortcuts**: 
  * **F1, F2, F3**: Switch between Archives, Files and Nodes.
  * **Ctrl+O**: Open a file (by name) or node (by FQN or ID).

* **Item Information Area**: where a new tab appears every time we select something for inspection, letting us go back and forth between them. Depending on the data to be shown, File Reader will use different tables arrangements and asset previewers. Wherever possible, cross-references to other nodes or files will come with a link.

  ![alt text](images/file_reader_gral_030.png)

  **Keyboard shortcuts**: learning these is imprescindible, as there are no other GUI means to manage this area, and it is easy to end up accumulating dozens of open tabs.
  * **Tab, Shift+Tab**: Switch between open tabs.
  * **Shift+W**: Close current tab, **Alt+W**: Close all tabs.

Many elements in both sections show tooltips when hovering the cursor over them. For example, hovering over a FQN will show the matching ID.

![alt text](images/file_reader_gral_050.png)


## File Reader usage.

### Loading the game's .tor files:

They are typically stored in one of those positions:

- If you're using the Steam version of SWTOR:  
  **``C:\Program Files (x86)\Steam\steamapps\common\Star Wars - The Old Republic\Assets``**.

- If you're using the SWTOR Launcher from the SWTOR website:  
  **``C:\Program Files (x86)\Electronic Arts\BioWare\Star Wars - The Old Republic\Assets``**
  
- You can load any .tor files from anywhere else. Say, the Public Test Server (PTS) ones, a backup from before the recent character modernization, files from the 32-bits era…

  
**.tor files are loaded via the Archives tab's **`Add .tor files`** button. We can add one, several, or all .tor files in one go or in successive steps** (the menu besides the button is only necessary if our SWTOR launcher isn't Steam's, to differentiate live server game files from PTS ones if we happen to be trying the latter).

* **The simplest approach is to just select and load ALL the .tor files**. Knowing what is where beforehand is rather difficult, and also the nodes' info refer to the .tor files' contents for showing models, images, sounds, texts, etc., anyway.

  **Loading all the .tor files can take some 10-20 seconds, but we can start navigating and searching right away without waiting for the loading to complete**. Either the result appears instantly or we have to wait until the relevant file loads and it shows up.

* **Loading a single or a few .tor files can be useful to find in which .tor file some assets are**. There are ways to use the ExtracTOR app to extract from only those .tor files instead of the whole game.


### Navigating through the data:

