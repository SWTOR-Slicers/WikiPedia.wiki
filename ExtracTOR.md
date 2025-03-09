# ExtracTOR (WIP)

## ExtracTOR, by [UltimaKaosXIII](https://github.com/UltimaKaosXIII), is a new Windows app that extracts SWTOR's resources (2D, 3D, audio, etc.) from its game files.

![image](https://github.com/user-attachments/assets/77b55f63-5d02-4bf4-9851-b46cdf364be9)

### The latest release can be found [HERE](https://github.com/UltimaKaosXIII/ExtracTOR/releases)<br>(requires installing Microsoft's [.net 8](https://dotnet.microsoft.com/en-us/download/dotnet/thank-you/runtime-desktop-8.0.11-windows-x64-installer) first)

---

**Extracting the game assets is an operation that doesn't alter SWTOR's files in any manner**: this tool just reads their contents and copies them, uncompressed, to our HDDs or SSDs. It's very similar to decompressing a .zip file.

---

  - [The latest release can be found HERE(requires installing Microsoft's .net 8 first)](#the-latest-release-can-be-found-hererequires-installing-microsofts-net-8-first)
  - [If you were a Slicers GUI user: why this new extraction tool?](#if-you-were-a-slicers-gui-user-why-this-new-extraction-tool)
- [The first time you run ExtracTOR:](#the-first-time-you-run-extractor)
- [Using ExtracTOR:](#using-extractor)
  - [1. Choose the Assets Folder:](#1-choose-the-assets-folder)
  - [2. Choose the Output Folder:](#2-choose-the-output-folder)
  - [3. Choose a Radio Button option:](#3-choose-a-radio-button-option)
  - [4. Press the Check Hash List button:](#4-press-the-check-hash-list-button)
  - [5. …Or just press the Download Hash List button anyway:](#5-or-just-press-the-download-hash-list-button-anyway)
  - [6. Press the Extract button:](#6-press-the-extract-button)


---

### If you were a Slicers GUI user: why this new extraction tool?
Because Slicers GUI has, for a long while, been unstable.

There have been multiple instances of people needing help to install and configure Slicers GUI. This ExtracTOR aims to simplify that.
We have also had problems getting the most recent PTS (7.6 #4) files extracted with Slicers GUI, so out of frustration and desperation to update his [Terrain ExtracTOR](https://github.com/UltimaKaosXIII/STE2), UltimaKaosXIII built this one.

ExtracTOR is somewhat early in development, and testing isn't that exhaustive yet, but so far everything seems to be working. As usual in these cases, exercise some caution.

**NOTICE**: This tool **DOES connect to the internet** to get the latest hash list information from jedipedia and **ONLY to get the latest hash list information from Jedipedia**.


**So, ExtracTOR's pros are:**

 * **No install/uninstall process required**: it's a self-contained executable, and launching it is all there is to it (although it'll place some three auxiliary files in the same folder the app is in, so, we recommend putting it inside a folder to keep things tidy). Updating ExtracTOR is as simple as downloading the most recent version and overwriting the previous one.  
* **Very simple to use**: you just tell it where the game files are and where you want it to place the results of the extraction. No need to think about things such as SWTOR's language settings or extraction presets.
* **It can download the latest hash file (list of known SWTOR resources) by itself**: it can also use any that is manually placed in the same directory.
  
  (You can also download them manually from **[Jedipedia's File names page](https://swtor.jedipedia.net/en/file-names)**: get the one in the "All" row)
 * **Less error-prone**: by virtue of its simplicity (we used to have tons of mystery issues with Slicers GUI, in addition to the known bugs).
 * **It takes advantage of multiple processor cores**: on an Intel i7 13700 (with NVMMe drives) it can do a full extraction in less than two minutes. Slicers GUI had similar or somewhat inferior performance.
 * **It handles both current SWTOR 64-bit game files and old 32-bit ones in a single app**: the latter is less likely to be needed, as we have their useful bits stashed away, but still is something of use for exploring resources previous to Broadsword's graphic renovations of the game.

**On the other hand:**
* **It always does a full extraction (90-100 GB)**: that's the price of its simplicity. That said, **there are ways to reduce that size**, by temporarily setting aside some of the game's files to avoid extracting from them, and/or by deleting extracted assets that aren't useful to our goals afterwards (audio, GUI graphics, areas' files if you only want characters or viceversa, etc.).


------------------------------------------------------------------

## The first time you run ExtracTOR:
You'll probably get the typical message about Protecting your PC. It's fine. Click More Info, and then click Run Anyway.

![](images/slicers_gui_install_060.png)

![](images/slicers_gui_install_070.png)

Expect to see a message saying it can't find a hash list.

![image](https://github.com/user-attachments/assets/c61b08e7-827b-4b98-8250-491e0a8b5463)

This is fine, too: simply click OK, and then, in the app's main panel, click either the "Check Hash List" button or the "Download Hash List" button. That will make the app download the latest **``hashes_filename.txt``** file hosted by **Jedipedia.net** in its **[File names page](https://swtor.jedipedia.net/en/file-names)**.

(If for some reason these buttons don't work, you can manually download it by going to that page and clicking the download link in its table's **"All"** row, then placing the downloaded file next to the app).

**This file holds the latest list of SWTOR game assets known so far**. As as a big text file it isn't very efficient, ExtracTOR converts it on the fly into a **``hashes.bin``** binary file. 

**As long as you have a ``hashes_filename.txt`` or a ``hashes.bin`` file in the same folder as ExtracTOR, the app will be able to work even with no internet connection**.


## Using ExtracTOR:

![image](https://github.com/user-attachments/assets/b114acd1-061e-4700-8d3d-25b4734a3c54)

### 1. Choose the Assets Folder:
This is where SWTOR stores the game's assets, as a series of **``.tor``** files.
- If you're using the SWTOR Launcher from the SWTOR website, that's usually something like:
  
  **``C:\Program Files (x86)\Electronic Arts\BioWare\Star Wars - The Old Republic\Assets``**
  
- If you're using the Steam version of SWTOR, that's usually something like:
  
  **``C:\Program Files (x86)\Steam\steamapps\common\Star Wars - The Old Republic\Assets``**.
		
(If you installed SWTOR in a different drive, change the "C" to the right drive letter)
	
### 2. Choose the Output Folder:
This is where you want the extracted files to go (they'll be placed in a subfolder inside this one).

![image](https://github.com/user-attachments/assets/d564f7df-7a34-47a8-ab91-c36e90f9aa3d)

### 3. Choose a Radio Button option:

* **Live (normally this is the one): tells ExtracTOR that you want to extract files from the normal, playable version of the game**.
		
* **PTS**: tells ExtracTOR that you want to extract files from the **Public Test Server** version.

* **Beta**: tells ExtracTOR that you want to extract files from **old betas** versions.
 
### 4. Press the Check Hash List button:
Checks that you have the latest hash file (compares the **``hashes.bin``** date and the Jedipedia hash list date). If there is a newer one in Jedipedia.net, it will prompt you to press the Download Hash List button.
	
### 5. …Or just press the Download Hash List button anyway:  

Skips the date check and downloads the most recent Jedipedia hash list.
		
### 6. Press the Extract button:
Performs the game assets' files extraction (that is, it extracts the files from the .tor archives if they exist in the hash list).

**When a extraction finishes, a message box will pop up letting you know that the extraction is complete and where you can find your extracted files.**

![image](https://github.com/user-attachments/assets/febd2d97-5a72-452b-b724-77c832697f82)

The game's assets are held in a folder named **``resources``**. Depending on the radio button that was pressed (Live, PTS, or Beta), this **``resources``** folder will appear directly inside the selected **Output Folder** or deeper inside a ``pts`` or a ``beta`` one.

(As this way of organizing things keeps each extraction type's results separate from each other, you can do them all inside the same Output Folder)

It works like this:

 - Using **Live (the normal game, the most typical option)**:

   The extracted files will be placed into the folder you've selected in the "Output Folder" text box.
   For example, my Live extraction is placed in: "E:\swtor\extract\" and all the game's Live files are placed in the "resources" folder inside  

    ![image](https://github.com/user-attachments/assets/613b7874-7cb2-4652-a2c2-45e31eb619e5)

 - Using **PTS** (the Public Test Server game):

   The extracted files will be placed in a "pts" folder INSIDE the folder you've selected in the "Output Folder" text box.
   For example, my PTS extraction is placed in: "E:\swtor\extract\" and all the games PTS files are placed in the "resources" folder inside the "pts" folder.

    ![image](https://github.com/user-attachments/assets/b9520001-9814-49ec-abe0-abce1430da63)

 - Using **Beta** (old betas of the game):

   The extracted files will be placed into a "beta" folder INSIDE the folder you've selected in the "Output Folder" text box.
   For example, my Beta extraction is placed in "C:\" and all the games Beta files are placed in the "resources" folder inside the "beta" folder.

    ![image](https://github.com/user-attachments/assets/b5a43a74-7b78-4514-bdf4-cf01673f4cf3)