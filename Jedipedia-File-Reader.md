# Jedipedia.net's File Reader

![alt text](images/file_reader_gral_010.png)

## Introduction

**File Reader is a powerful tool that lets us inspect SWTOR's game data without doing a game assets extraction first. It can preview objects, textures, animations, sounds, etc. and it can export some of those data types (a file at a time, though).**

**It is the primary tool for SWTOR datamining**, as it shows information that goes far beyond just the audiovisual aspects of the game.

**Some data crucial for 3D work is ONLY available through File Reader**: Character Creator's sliders-related data, garmenthue IDs used by characters and armor, area data… In this section of the wiki we will show a few recipes for solving such stuff.

**Using File Reader doesn't alter the game's files in any manner**: it's safe to use without fear of breaking something. **It works locally in our computers**: once the tool's page has been loaded, everything it does happens in our PCs or Macs without eating Internet quota.


## The importance of nodes:

**File Reader lets us see the game's data as both files and as a tree of nodes: each node describes a game element such as a character, a dialogue, a weapon's stats… and how it relates to other nodes and files: an armor set's default dyes, an attack ability's animation…**

(The actual Node tree data is stored in the **global.tor** file, which isn't human-readable, and is very complex anyway, hence this tool)

**Each node has a Global ID (an unique identifier), and a FQN (or Fully Qualified Name) which is the path in the node tree where it is located**.

**In Jedipedia's searchable database, each result typically shows both the ID and the FQN of the found element, which makes finding its node in File Reader very easy** (we can just copypaste any of them to the appropriate File Reader search field).

![alt text](images/file_reader_gral_040.png)

## File Reader's user interface:


Its page is divided into a **Navigation Menu** and an **Item Information Area**.

* **Navigation Menu**: where we load .tor game files, to view and select them or their contents as:
  
    ![alt text](images/file_reader_gral_020.png)


  * **Archives**: the .tor files we have loaded. Clicking on them lets us see what files they contain as a flat list. 
  * **Files**: shows the accumulated content of the .tor files we have loaded in the Archives tab, organized in a hierarchy of directories just as if we would have extracted them with tools like ExtracTOR.
  * **Nodes**: lists the game's node tree structure (if we have loaded the global.tor file at the very least).
  
  **Keyboard shortcuts**: 
  * **F1, F2, F3**: Switch between Archives, Files and Nodes.
  * **Ctrl+O**: Open a file (by name) or node (by FQN or ID).

* **Item Information Area**: where a new tab appears every time we select something for inspection, letting us go back and forth between them. Depending on the data to be shown, File Reader will use different tables arrangements and asset previewers. Wherever possible, cross-references to other nodes or files will come with a link.

  ![alt text](images/file_reader_gral_030.png)

    (When we first load the File Reader page, the Item Information Area shows a tab with a little usage guide: where the .tor files are in our PCs, the keyboard shortcuts, and a list of known game file types)

  **Keyboard shortcuts**: learning these is imprescindible, as there are no other GUI means to manage this area, and it is easy to end up accumulating dozens of open tabs.
  * **Tab, Shift+Tab**: Switch between open tabs.
  * **Shift+W**: Close current tab, **Alt+W**: Close all tabs.

Many elements in both sections show tooltips when hovering the cursor over them. For example, hovering over a FQN will show the matching ID.

![alt text](images/file_reader_gral_050.png)


## File Reader usage.

### Loading the game files:

**.tor files are loaded via the Archives tab's `Add .tor files` button. We can add one, several, or all .tor files in one go or in successive steps** (the menu besides the button is only necessary if our SWTOR launcher isn't Steam's, to differentiate live server game files from PTS ones if we happen to be trying the latter).

* **The simplest approach is to just select and load ALL the .tor files**. Knowing what is where beforehand is rather difficult, and also the nodes' info refer to the .tor files' contents for showing models, images, sounds, texts, etc., anyway.

  **Loading all the .tor files can take some 10-20 seconds, but we can start navigating and searching right away without waiting for the loading to complete**. Either the result appears instantly or we have to wait until the relevant file loads and it shows up.

* **Loading a single or a few .tor files can be useful to find in which .tor file some assets are**. There are ways to use the ExtracTOR app to extract from only those .tor files instead of the whole game.

If we keep old sets of .tor files (for example, from before the characters modernization, or from the 32-bits era), we can load those and explore them.

### Navigating through the data:

