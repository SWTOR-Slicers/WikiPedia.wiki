The **SWTOR Terrain Extractor** is a Windows **command line executable** tool that converts SWTOR heightmaps to .obj format models. It is the result of UltimaKaosXIII's ongoing research on how the heightmaps are encoded, and as such it is a provisional tool until we get a better understanding of that data.

**This guide is about how to use this tool to convert all the terrain maps in the game so that our Area Assemblers can automatically import them. It's something that hardly takes one or two minutes in a modern PC with SSD storage, and we only need to do it every time a Game Update adds new locations to SWTOR**.

**WARNING: the results of the conversion take about 8.3 GB. Check that you have enough storage space in the drive where your assets extraction resides, as they can't be moved elsewhere unless as part of a whole ``resources`` folder**.

---

- [Installation.](#installation)
- [How to use it.](#how-to-use-it)
- [Terrains and the Area Assembler tools.](#terrains-and-the-area-assembler-tools)
- [Limitations.](#limitations)

---

## Installation.

Go to the tool's Github repository's **[Releases page](https://github.com/UltimaKaosXIII/STE2/releases)** and check its first, most recent post (STE2 Beta 2.2 as of this moment). **DISREGARD THE RELEASE'S INSTRUCTIONS** (they aren't relevant to our use case) and go directly to the bottom of the post: there is a **Releases section** listing the downloadable files available (if it isn't showing its contents, click on the "Assets" line).

|![alt text](images/terrain_extractor_005.png)|
-|

There are two versions of the tool:

* **STEAreaAssemblerVersion.exe: DOWNLOAD THIS FILE ONLY**.
  
* **STEConsole.exe**: **DO NOT USE THIS ONE** unless you are comfortable dealing with changing cmd.exe's working directory and setting command options. It's mostly interesting for converting individual areas. It requires downloading the **areaids.txt** file, too, to know how to give the results game-like names instead of ID numbers.

Keep the downloaded STEAreaAssemblerVersion.exe file anywhere you want.

![alt text](images/terrain_extractor_010.png)

## How to use it.

1. Double-click the downloaded executable file. If Windows throws a warning about not knowing where this executable comes from and blocks its launch, click on the More Information link to bypass the block and launch it anyway.
   
    ![alt text](images/terrain_extractor_020.png) ![alt text](images/terrain_extractor_030.png)

    A command line window (from the cmd.exe application) will appear:

    ![alt text](images/terrain_extractor_040.png)


2. Enter the location of your SWTOR assets extraction's **``resources\world``** folder, without any enclosing quotes (using File Explorer's "copy as path" contextual menu option on that folder could surround the path with quotes when pasting it. Delete them if it does).

    For example, mine is at ``D:\3D SWTOR\SWTOR ASSETS\SWTOR EXTRACTION 64\resources\world``.

    ![alt text](images/terrain_extractor_050.png)

3. Press **``Enter``**. Before proceeding, the tool will ask for a final confirmation:

    ![alt text](images/terrain_extractor_060.png)


4. Pressing **``y``** ("yes") will launch the conversion. It only takes about one minute in a modern PC with decently fast NVMe storage drives.

    ![alt text](images/terrain_extractor_070.png)

5. When the tool is finished, it'll auto-close the command line window.
   
And that's it: we are done 🙂.


(Alternatively, you could launch Windows' **cmd.exe** application, drop STEAreaAssemblerVersion.exe inside its window to auto-type its filepath, press **Enter**, and do the same steps. The only advantage is that cmd.exe won't auto-close, so, you will be able to see the tool showing a notice of having finished its task. It's bulletproof enough not to need to, though)

## Terrains and the Area Assembler tools.

The converted heightmaps are stored in a new folder placed at **``resources\world\heightmaps``**, as .obj files. **The Area Assemblers will automatically detect them, with no need for user intervention**. We'll be able to see them import the terrain objects through Blender's console.

## Limitations.
At the moment, the converted heightmaps have the following issues:
* **No UV coordinates** for correctly mapping textures.
* **They aren't seamlessly contiguous**: one can often see fissures where the terrain objects meet with each other. Luckily, oftentimes they are fairly unnoticeable, but they can be very blatant at times.
  
    ![alt text](images/terrain_extractor_080.jpg) ![alt text](images/terrain_extractor_090.jpg)
