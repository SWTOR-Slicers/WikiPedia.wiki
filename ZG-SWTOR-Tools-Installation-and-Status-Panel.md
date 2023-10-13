---

- [Installation and Preferences Settings](#installation-and-preferences-settings)
- [Status Information Panel](#status-information-panel)

---

## Installation and Preferences Settings

**This Add-on assumes a Blender 3.x series version**. Several of its tools ought to work in older versions of Blender, but compatibility might be spotty. **Remember that we can have several versions of Blender installed without any trouble**, as Blender keeps each version's preferences and add-ons isolated from each other.

The installation of the ZG SWTOR Tools Add-on in Blender is quite simple:

1. [**Download the Add-on's "zg_swtors_tool.zip" file from this link**](https://github.com/SWTOR-Slicers/ZG-SWTOR-Tools/raw/main/zg_swtor_tools.zip). Don't unZip it: it's used as such .zip.
2. [**Download the "custom_swtor_shaders.blend.zip" file from this link**](https://github.com/SWTOR-Slicers/ZG-SWTOR-Tools/raw/main/custom_swtor_shaders.blend.zip). **This file is only necessary if we intend to use the Customizable SWTOR Shaders and their related tools**. UnZip this one and keep the resulting Blender file somewhere in handy.
3. In Blender, go to `Edit menu > Preferences option > Add-ons tab > Install… button`.
4. Select the Add-on in the file dialog box and click on the `Install Add-on button`.
5. The Add-on will appear in the Add-ons list with its checkbox un-ticked. Tick it to enable the Add-on.
6. Twirl the arrow preceding the check-box to reveal some information and, most importantly, **the Add-on's Preference settings**. Filling those is crucial for some of the tools to work correctly. They are:

	![](images/zg_swtor_tools_010.png)
	* **Path of a "resources" folder**: some of the Add-on's features depend on looking for information and game assets inside a SWTOR assets extraction (typically produced by apps such as SWTOR Slicers or EasyMYP). In the case of a SWTOR Slicers extraction, the "resources" folder is inside the folder set as that app's Output Folder.
	
		Click on the folder icon to produce a file browser dialog window where to locate the "resources" folder, or type or copy its path inside the folderpath field.
		
	* **Path to a Custom Shaders .blend file (if any)**: only required by a couple of tools that allow us to replace the current .gr2 Add-on's modern SWTOR shaders with customizable ones held in one Blender file, meant for us to experiment with and improve upon. 

		Click on the file icon to produce a file browser dialog window where to select such a Blender project file (the one linked in the second step of the installation instructions, or any user-modified variant), or type or copy its path inside the filepath field.
        
The Add-on's tools will appear in the 3D Viewport's Sidebar ('n' key), in the "ZG SWTOR" tab (plus a few specific tools in the Shader Editor's Sidebar, too).

![](images/zg_swtor_tools_020.png)

 

## Status Information Panel

![Alt text](images/zg_swtor_tools_023.png)

As some of the tools rely on having other resources at hand (set in either this Addon's Preferences or in Blender itself), this panel shows if they effectively are so:

* 'resources' Folder: this refers to the folder containing the game assets extracted from SWTOR via the Slicers GUI app (it typically is inside the folder designated as Output Folder in that app) or the old EasyMYP.
* Custom Shaders: it refers to the .blend file holding customizable versions of the current modern SWTOR shaders that you can download alongside this Addon.
* .gr2 Addon: meaning Darth Atroxa's .gr2 Importer Addon, which exists in two versions:
  * The current Modern version, which is compatible with both 32 and 64 bit versions of SWTOR and its assets.
  * The Legacy version, only compatible with SWTOR 32 bit, which provides with legacy versions of out SWTOR shaders. As their use has become complicated by the release of SWTOR 64 bit, we are considering some new way to use them (their main usefulness comes from their baking-friendly character). Watch this space.

Any specific tool that needs any of those resources will color itself red when they aren't present. Hover the cursor over them to produce helping tooltips showing what their requirements are.

![Alt text](images/zg_swtor_tools_025.png)




















