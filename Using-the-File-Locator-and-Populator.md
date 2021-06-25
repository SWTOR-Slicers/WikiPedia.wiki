**WARNING: this tool's use is no longer necessary, as it's been superseded by the [**Slicers GUI**](https://github.com/SWTOR-Slicers/WikiPedia/wiki/Slicers-GUI-Installation), our all-in-one tool for extractions, conversions, and character data processing**. That said, it could be of interest to anyone dipping their toes in Python programming and SWTOR tools writing. 

The [**File Locator and Populator Tool**](https://github.com/SWTOR-Slicers/File-Locator) is a script written in the Python programming language that reads the information exported by both TORCommunity.com's Character Designer and the database of NPC's 3d viewer and collects all the concerned assets (meshes, textures, and materials information files) from among the ones extracted through [**EasyMYP**](https://github.com/SWTOR-Slicers/WikiPedia/wiki/extracting-game-assets). You can download it from [**here**](https://github.com/SWTOR-Slicers/File-Locator).

As Windows lacks a Python language interpreter by default, you'll probably need to install one. You can get the latest version, for free, from either the [**Microsoft Store**](https://www.microsoft.com/en-us/p/python-39/9p7qfqmjrfp7?cid=msft_web_chart&activetab=pivot:overviewtab) or from the [**Python Software Foundation**](https://python.org/).

If during the installation process a checkbox appears saying "Add Python to PATH" or similar, make sure to tick it: it turns Windows able to launch Python through the command line. For that to make effect **we'll need to reboot Windows after the installation**.

![Step 1.png](https://github.com/SWTOR-Slicers/WikiPedia/blob/main/images/extracting/locator-and-populator/installing_python_10.png)

## Usage Guide

So, the process for using the tool is relatively straightforward. You will need the following things:
* A zip file from the Character designer (make sure to unzip it)
* The File Locator and Populator
* A text editor (I normally use VSCode, but something as simple as notepad will work just fine)

### Step 1
Make sure both folders are unzipped and (for simplicity's sake) on your desktop:

![Step 1.png](https://github.com/SWTOR-Slicers/WikiPedia/blob/main/images/extracting/locator-and-populator/Step_1.png)


### Step 2
Next, you are going to want to open the file locator folder, and open the config.json file:

![Step 2.png](https://github.com/SWTOR-Slicers/WikiPedia/blob/main/images/extracting/locator-and-populator/Step_2.png)


### Step 3
Now that you have opened it, you are going to want to set the path to 2 things:
1. Your asset extraction folder's "resources" subfolder (Haven't extracted the game assets yet? check out [**this guide**](https://github.com/SWTOR-Slicers/WikiPedia/wiki/extracting-game-assets)): the path must end with `\\resources\\`.
2. Your toon folder (it's the folder you downloaded from the character designer).

**The double backslashes as subdirectory separators are required** (they are a peculiarity of the .json format). If you are copy-pasting the folders' paths, make sure to convert every single backslash to double ones. Also, make sure to preserve the final ones, too. Use the following example as a guide:

![Step 3.png](https://github.com/SWTOR-Slicers/WikiPedia/blob/main/images/extracting/locator-and-populator/Step_3.png)


### Step 4
Now that you have done that, make sure to save (ctrl + S), and then run the _run.bat_ file!
![Step 4.png](https://github.com/SWTOR-Slicers/WikiPedia/blob/main/images/extracting/locator-and-populator/Step_4.png)

### Step 5
You should see a popup like this:

![Step 5-1.png](https://github.com/SWTOR-Slicers/WikiPedia/blob/main/images/extracting/locator-and-populator/Step_5_1.png)


give it a few seconds (it's very fast!), and u will see this:
![Step 5-2.png](https://github.com/SWTOR-Slicers/WikiPedia/blob/main/images/extracting/locator-and-populator/Step_5_2.png)


and now your done! go into your toon folder, and under `assets > model > slot` you should find models, and under `assets > material> slot` you should find materials! Happy modeling!

Have more questions? join our [Discord](https://discord.gg/XfHFjSN)

## Next: [Using Blender and the SWTOR importer add-on to auto-assemble the model.](https://github.com/SWTOR-Slicers/WikiPedia/wiki/Using-Blender-and-the-SWTOR-importer-add-on-to-auto-assemble-the-model)