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

**Nodes hold information on how each logical game element relates to the rest, and which files (if any) it uses and how**.

Nodes can describe such things as a weapon's stats, a player character's hair color, a piece of dialogue… and how it relates to other nodes and files: a dialogue's lipsync animation file, the hair color's garmenthue file's ID, an attack ability's animation sequence file…

**Each node has a Global ID (an unique identifier), and a FQN (or Fully Qualified Name) which is the path to where it is located in the node tree.**

**In Jedipedia's searchable database, each result typically shows both the ID and the FQN of the element**, which makes finding its node in File Reader very easy (we can just copypaste any of them to the appropriate File Reader search field).

![alt text](images/file_reader_gral_040.png)

(The actual node tree data is stored in the **swtor_main_global_1.tor** file, which isn't human-readable, and even if it were it is very complex)


## File Reader's user interface:

Its page is divided into a **Navigation Menu** and an **Item Information Area**.

* **Navigation Menu**: where we load .tor game files, to view and select them or their contents in the following tabs:
  
    ![alt text](images/file_reader_gral_020.png)


  * **Archives**: it lets us load the game's .tor files (a compressed format similar to .zip) and lists the ones already loaded. Clicking on them lets us see what files they contain, as a flat list. 
  * **Files**: shows the content of those .tor files, merged into a hierarchy of folders (the same one we see when we extract them with **[ExtracTOR](ExtracTOR.md)**). Depending on how many .tor files we loaded, this structure of folders will be more or less filled.
  * **Nodes**: lists the game's node tree structure (if we have loaded the **swtor_main_global_1.tor** file).
  
  **Its keyboard shortcuts**: 
  * **F1, F2, F3**: Switch between Archives, Files and Nodes.
  * **Ctrl+O**: Open a file (by name) or node (by FQN or ID).

* **Item Information Area**: where a new tab appears every time we select something for inspection, letting us go back and forth between them. Depending on the data to be shown, File Reader will use different tables arrangements and asset previewers. Wherever possible, cross-references to other nodes or files will come with a link.

  ![alt text](images/file_reader_gral_030.png)

  **Its keyboard shortcuts (learning the Close Tab ones is imprescindible**, as there are no other means to do it, and it is easy to end up accumulating dozens of open tabs).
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
  
- **You can load any .tor files from anywhere else**: from the Public Test Server (PTS), from a backup before the recent character modernization, from a backup of the old 32-bits versions…

![alt text](images/file_reader_gral_060.png)

**To load them, we use the Archives tab's `Add .tor files` button**. We can add one, several, or all .tor files, in one go or in successive ones.

* **The simplest approach is to just LOAD ALL OF THEM AT ONCE**, as knowing which file has what can be rather difficult.

  **That can take some 4 to 20 seconds depending on our computer's speeds, but we don't need to wait: we can start navigating and searching right away**. Either the result appears instantly or it takes it a bit to show up.

* **Loading a single or a few .tor files can be useful to find which .tor files hold certain assets** (and there are ways to use the ExtracTOR app on only those .tor file).

(The menu besides the button is only of use when our SWTOR launcher isn't Steam's and we want to load Public Test Server files).

### Navigating through the data:

File Reader shows so much data that the results can feel overwhelming: too many strange labels and cross-links, specially when dealing with nodes. But we don't need to know everything, and typically we'll be doing mostly the same things every time and they'll quickly become second nature.

#### Some common elements

In the Item Information Area, most elements that are references to other elements come with a little yellow Link icon. Clicking it will open that element, typically in a new tab.

![alt text](images/file_reader_gral_080.png)

Also, there is always an option to save the element's data as a file. If we are inspecting an actual file (of an image, a 3D object, etc.), the result is the same kinds of files we get when we do an assets extraction with ExtracTOR, which can save us from having to do one when we only need a few specific files. If we are inspecting a node, the result of exporting it will typically not be human-readable.

Also, if the file or node has sub-elementss that File Reader can preview, it can give us options to save them directly. For example, sounds that it can save in formats such as Ogg Vorbis (Windows and many audio players understand it) or WEM (a popular game audio format).

![alt text](images/file_reader_gral_090.png)

File Reader, whenever possible, will show previews of images, models, animations, sounds, conversations, etc.

![alt text](images/file_reader_gral_070.png)

