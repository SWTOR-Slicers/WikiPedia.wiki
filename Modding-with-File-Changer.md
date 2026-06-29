# Modding SWTOR with the File Changer tool.

**A compilation of guides and techniques by hackbackwards, Phil McKrakin, Cracklord, Sultana, and other fellow Slicers.**

(Thanks to **hackbackwards**' efforts, the old SWTOR File Changer tool is now compatible with current SWTOR 64-bit)

---

- [Introduction.](#introduction)
- [Tools.](#tools)
- [For former users of the SWTOR 32-bit era's File Changer.](#for-former-users-of-the-swtor-32-bit-eras-file-changer)
- [Steps.](#steps)
- [Practical modding example.](#practical-modding-example)
- [Common Issues.](#common-issues)
- [Player Character / NPC Body Type and Gender codes.](#player-character--npc-body-type-and-gender-codes)
- [How to try undoing SWTOR's characters materials' modernization.](#how-to-try-undoing-swtors-characters-materials-modernization)

---


## Introduction.

**SWTOR mods are purely cosmetic and only visible in the PC running the modded game (they are client-side)**.

At their simplest they are about altering the asset references information in the game so that it shows different existing models, textures, animations, etc. in place of the predetermined ones.

Altering the assets themselves (editing textures and meshes) is more complicated:
* Editing textures and putting them back in the game: works to a certain extent.
* Modifying the game's meshes and putting them in the game: only very recently we have managed to have our Blender add-ons' 64-bit .gr2 exporter emit files that work when replacing the originals in SWTOR (which was a solved problem in its 32-bit era, before Game Update 7.2.1). As that is being experimented upon right now, you'll have to check the #modding channel for advice about it.

There seems to be a hit-and-miss aspect to these. We are refining the process to see about guaranteeing success, and we'll add what we learn to this guide.


## Tools.

* **SWTOR File Changer: this is the modding tool app**.  
  **[Download](https://discord.com/channels/751218867258392696/751219834104315966/1372711451264811088)** (our Discord's post link)

* **Jedipedia.net's [SWTOR Database](https://swtor.jedipedia.net/en): helps identify assets to mod**.

* **Jedipedia.net's [File Reader](https://swtor.jedipedia.net/reader)**: **lets you extract game asset files one by one**. It also shows exhaustive information about the game's files and data.

* **ExtracTOR (optional)**: **extracts ALL the game asset files in one go**.  
  **[Download](https://github.com/UltimaKaosXIII/extracTOR/releases/latest)** - **[User guide](https://github.com/SWTOR-Slicers/WikiPedia/wiki/ExtracTOR)**

* **.gr2 Import/Export Add-on for Blender**: **lets you import, modify, and export back SWTOR 3D models**.  
  **[Download .gr2 Add-on](https://github.com/SWTOR-Slicers/Granny2-Plug-In-Blender-2.8x/releases/latest)** - **[Guides](https://github.com/SWTOR-Slicers/Granny2-Plug-In-Blender-2.8x#swtor-granny2-gr2-importexport-add-on-for-blender-28-to-42)**.


## For former users of the SWTOR 32-bit era's File Changer.

* **Settings.txt file follows the same format as before**: you can just copy+paste your old one into this one.

* **Textures will need to be rescaled to the new resolutions**: old files may not necessarily be compatible, best to use with modified files extracted from current game version. 




## Steps.

1. **Find the filename of the original existing model ("OEM") file you want to replace** (by using Jedipedia's **[Database](https://swtor.jedipedia.net/en)**) **and write down its location path, including its extension**.
      
   **We don't need to extract this file.**  

   (You can find the location path in the Details section of the model's Jedipedia page: hovering the cursor over the line without the "Material:" label will show a tooltip with the path)

   ![alt text](images/file_changer_modding_010.png)

2. **Find the filename of the file you want to replace it with** (using Jedipedia's **[Database](https://swtor.jedipedia.net/en)**).

   **We NEED to extract this file, using its location path** in Jedipedia's **[File Reader](https://swtor.jedipedia.net/reader)** (or locating it in an assets extraction produced by ExtracTOR).

    **Move this file inside the 'files' folder, and write down just its filename, including its extension**.

3. **Edit the settings.txt**. The entries will look like this:

    `replace /resources/art/dynamic/creature/model/dino_huttisotope5_a02.gr2 dino_huttisotope5_a03.gr2`

    `replace /resources/art/shaders/materials/dino_huttisotope5_a02_v01.mat dino_huttisotope5_a03_v02.mat`

    **The scheme is:**  
  
    `replace  /[Path to OEM file to be replaced]  [Name of replacing file]`

      **(Use forward slashes "/" in filepaths instead of Windows backslashes)**.

      **.gr2 is the model**. Model files' locations depend on several factors.  
      **.mat is the material** (contains human-editable .xml data describing the texture maps and default shader settings for a material). Material files are **always** located at `resources/art/shaders/materials/`.


4. **Save the .txt file, then open the SWTOR launcher and log in and allow it to download any Updates**. 

5. **Before you hit PLAY, run the File Changer app as ADMINISTRATOR, then click "START CHANGING FILES"**. Once it's done, close the app, then hit PLAY. 

**RECOMMENDED: Keep a separate txt file of the mods you are doing with their entries and a description, should you ever need to figure out which is which**.



## Practical modding example.

**ISO-5R (OEM, to be replaced)**

  **[Info found from Jedipedia](https://swtor.jedipedia.net/en/npc/iso-5r-2)**:
  * dino_huttisotope5_a02 (copy the **file's PATH**)  
  * Material: dino_huttisotope5_a02_v01 (copy the **file's PATH**)  


**GOLDEN FURY (replacing files)**

**[Info found from Jedipedia](https://swtor.jedipedia.net/en/npc/golden-fury-4)**:
  * dino_huttisotope5_a03 (copy the **file's name**)  
  * Material: dino_huttisotope5_a03_v02 (copy the **file's name**)  


`replace /resources/art/dynamic/creature/model/dino_huttisotope5_a02.gr2 dino_huttisotope5_a03.gr2`

`replace /resources/art/shaders/materials/dino_huttisotope5_a02_v01.mat dino_huttisotope5_a03_v02.mat`



## Common Issues.

* **SWTOR's Launcher needs to check all 43gb of assets**: Unavoidable. It is what it is. Its not downloading anything new, just checks the files since they were last modified and sets them back to default. Run File Replacer after this is finished and the PLAY button is clickable.

* **C5 Startup Error**: Seemingly unavoidable. If a mod causes this error, then it cannot be used in that exact way. Sometimes, changing the target file to something else MIGHT be a work around, not always.

    "The C5 errors are because the replaced files cant be in the position they have been replaced in are the cause of errors." (Translated)

    **If you hit Start Changing Files more than once, you might encounter the C5 error**.


* **NEVER USE ALT+F4 within the game when running, ALWAYS QUIT GAME FROM MENU. MAY CAUSE LOGIN ISSUES OTHERWISE**.

* **If "Login Service Unavailable", log out and log back in**. Should fix it. Otherwise, restart system.

* **SOMETIMES, C5 startup errors can sometimes pop up, but then disappear after a log-off**.

* **"MISSING GRANNY" green blobs**: Unavoidable. Model mismatch is too extreme?

* **"MISSING TEXTURE"**: A texture is missing. Ensure replacer file name is correct. If that doesn't fix it, it might just be broken.

* **Invisible body parts or model**: the replacer file cannot be used to replace the OEM file in the way desired. Be sure that the OEM and Replacer armor have the same amount of "pieces" (Jedipedia). If not armor, then the replacement gr2 cannot be used in that way.




## Player Character / NPC Body Type and Gender codes.

At times the object and material references in the game use the **[bt]** and **[gen]** wildcards to cover multiple body type and gender possibilities. The related codes are: 

* **Body Types**:

  **Female BT1: bfa**: body female agile/athletic.  
  **Female BT2: bfn**: body female normal.  
  **Female BT3: bfs**: body female strong.  
  **Female BT4: bfb**: body female big.  

  **Male BT1: bma**: body male agile/athletic.  
  **Male BT2: bmn**: body male normal.  
  **Male BT3: bms**: body male strong.  
  **Male BT4: bmf**: body male fat (**remember, it is male bmf vs. female bfb**).


* **Genders**:
  
  **Female: f**.  
  **Male: m**.  
  **Unisex: u** (if the case happens to exist).


Examples of applying them:

* This jacket model,  
`chest_jacket_[bt]_archetype.gr2`  
   for a male with a body type 2 would be  
`chest_jacket_bmn_archetype.gr2`

* This jacket material,  
`chest_jacket_med_sm_tier_a02c01_[gen].mat`  
   for a female body would be  
`chest_jacket_med_sm_tier_a02c01_f.mat`

---

## How to try undoing SWTOR's characters materials' modernization.

**This method's success depends on having the character's former head object still exist in the current version of the game assets**, as the modernization not only involved texture map updates but the removal of some of the head models, too.

It consists of replacing the current patch's head .mat file with the texture paths for _d, _n, _s, and _h from a version of the .mat file from the pre-modernization patch. This can be done in any text editor, such as NotePad or NotePad++.

Examples:

* Current Day .mat file texture paths for head_human_bmn_caucasian_a02c01.mat
  ```
  <semantic>DiffuseMap</semantic>
      <type>texture</type>
      <value>\art\dynamic\player_character\head\texture\___psd\modernization\head_human_bmn_caucasian_a02c01_d</value>
      <variable>art\dynamic\player_character\head\texture\___psd\modernization\head_human_caucasian_a02c01_m_d</variable>
    </input>
    <input>
      <semantic>RotationMap1</semantic>
      <type>texture</type>
      <value>\art\dynamic\player_character\head\texture\___psd\modernization\head_human_caucasian_a02c01_m_n</value>
      <variable></variable>
    </input>
    <input>
      <semantic>GlossMap</semantic>
      <type>texture</type>
      <value>\art\dynamic\player_character\head\texture\___psd\modernization\head_human_caucasian_a02c01_m_s</value>
      <variable></variable>
    </input>
    <input>
      <semantic>PaletteMap</semantic>
      <type>texture</type>
      <value>\art\dynamic\player_character\head\texture\___psd\modernization\head_human_caucasian_a02c01_m_h</value>
      <variable></variable>
  ```


* Old .mat file texture paths for head_human_bmn_caucasian_a02c01.mat
  ```
      <semantic>DiffuseMap</semantic>
      <type>texture</type>
      <value>\art\dynamic\player_character\head\texture\___psd\head_human_caucasian_a02c01_m_d</value>
      <variable></variable>
    </input>
    <input>
      <semantic>RotationMap1</semantic>
      <type>texture</type>
      <value>\art\dynamic\player_character\head\texture\___psd\head_human_caucasian_a02c01_m_n</value>
      <variable></variable>
    </input>
    <input>
      <semantic>GlossMap</semantic>
      <type>texture</type>
      <value>\art\dynamic\player_character\head\texture\___psd\head_human_caucasian_a01c01_m_s</value>
      <variable></variable>
    </input>
    <input>
      <semantic>PaletteMap</semantic>
      <type>texture</type>
      <value>\art\dynamic\player_character\head\texture\___psd\head_human_caucasian_a02c01_m_h</value>
      <variable></variable>
  ```


  Save after editing.

  File path for replacing would be:

  `/resources/art/shaders/materials/head_human_bmn_caucasian_a02c01.mat`


