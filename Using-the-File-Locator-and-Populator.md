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
1. Your asset extraction folder (haven't done that? check out [this](https://github.com/SWTOR-Slicers/WikiPedia/wiki/extracting-game-assets) guide).
2. Your toon folder (its the folder you downloaded from the character designer).

The double backslashes as subdirectory separators are necessary (they are a peculiarity of the .json format). If you are copy-pasting the folders' routes, be careful to convert any single backslash to double ones. Also, make sure to preserve the final ones, as shown in the following example:

![Step 3.png](https://github.com/SWTOR-Slicers/WikiPedia/blob/main/images/extracting/locator-and-populator/Step_3.png)


### Step 4
Now that you have done that, make sure to save (ctrl + S), and then run the _run.bat_ file!
![Step 4.png](https://github.com/SWTOR-Slicers/WikiPedia/blob/main/images/extracting/locator-and-populator/Step_4.png)

### Step 5
You should see a popup like this:

![Step 5-1.png](https://github.com/SWTOR-Slicers/WikiPedia/blob/main/images/extracting/locator-and-populator/Step_5_1.png)


give it a few seconds, and u will see this:
![Step 5-2.png](https://github.com/SWTOR-Slicers/WikiPedia/blob/main/images/extracting/locator-and-populator/Step_5_2.png)


and now your done! go into your toon folder, and under assets -> model -> slot you should find models, and under assets -> material-> slot you should find materials! Happy modeling!

Have more questions? join our [Discord](https://discord.gg/XfHFjSN)