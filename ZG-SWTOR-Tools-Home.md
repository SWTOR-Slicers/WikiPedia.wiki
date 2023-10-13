# ZeroGravitas' SWTOR Tools.](https://github.com/SWTOR-Slicers/WikiPedia/wiki/ZG-SWTOR-

**This Blender Add-on provides with a miscellanea of tools to use on Star Wars: The Old Republic's game assets, including a Materials Processor to auto-texture models. It grows in features as new ideas come up. Quality of code-wise, "this is not a place of honor": It Just (Kinda) Works™.**

(This Add-on relies on previous efforts from fellow slicers, such as the **[.gr2 Importer Addon](https://github.com/SWTOR-Slicers/WikiPedia/wiki/ZG-SWTOR-https://github.com/SWTOR-Slicers/Granny2-Plug-In-Blender-2.8x)**, which provides some major functionality in places, and the **[Slicers GUI Tool](https://github.com/SWTOR-Slicers/WikiPedia/wiki/ZG-SWTOR-https://github.com/SWTOR-Slicers/Slicers-GUI)**)

---

## Table of contents:

**[Installation, Preferences, and Status Panel ](https://github.com/SWTOR-Slicers/WikiPedia/wiki/ZG-SWTOR-Installation-and-Status-Panel)**
- [Installation and Preferences Settings](https://github.com/SWTOR-Slicers/WikiPedia/wiki/ZG-SWTOR-Tools-Installation-and-Status-Panel#installation-and-preferences-settings)
- [Status Information Panel](https://github.com/SWTOR-Slicers/WikiPedia/wiki/ZG-SWTOR-Tools-Installation-and-Status-Panel#status-information-panel)
---
**[Files Tools](https://github.com/SWTOR-Slicers/WikiPedia/wiki/ZG-SWTOR-Files-Tools)**
- [SWTOR Character Assembler](https://github.com/SWTOR-Slicers/WikiPedia/wiki/ZG-SWTOR-Files-Tools#swtor-character-assembler)
  - [Requirements](https://github.com/SWTOR-Slicers/WikiPedia/wiki/ZG-SWTOR-Files-Tools#requirements)
  - [Features](https://github.com/SWTOR-Slicers/WikiPedia/wiki/ZG-SWTOR-Files-Tools#features)
  - [Limitations](https://github.com/SWTOR-Slicers/WikiPedia/wiki/ZG-SWTOR-Files-Tools#limitations)
  - [Importing options](https://github.com/SWTOR-Slicers/WikiPedia/wiki/ZG-SWTOR-Files-Tools#importing-options)
  - [About multiple importings in a same Blender project](https://github.com/SWTOR-Slicers/WikiPedia/wiki/ZG-SWTOR-Files-Tools#about-multiple-importings-in-a-same-blender-project)
---
**[Materials Tools](https://github.com/SWTOR-Slicers/WikiPedia/wiki/ZG-SWTOR-Materials-Tools)**
- [Process Named Materials](https://github.com/SWTOR-Slicers/WikiPedia/wiki/ZG-SWTOR-Materials-Tools#process-named-materials)
  - [Requirements](https://github.com/SWTOR-Slicers/WikiPedia/wiki/ZG-SWTOR-Materials-Tools#requirements)
  - [Introduction](https://github.com/SWTOR-Slicers/WikiPedia/wiki/ZG-SWTOR-Materials-Tools#introduction)
  - [Limitations](https://github.com/SWTOR-Slicers/WikiPedia/wiki/ZG-SWTOR-Materials-Tools#limitations)
  - [Options](https://github.com/SWTOR-Slicers/WikiPedia/wiki/ZG-SWTOR-Materials-Tools#options)
- [Customizable SWTOR Shaders](https://github.com/SWTOR-Slicers/WikiPedia/wiki/ZG-SWTOR-Materials-Tools#customizable-swtor-shaders)
  - [Requirements](https://github.com/SWTOR-Slicers/WikiPedia/wiki/ZG-SWTOR-Materials-Tools#requirements-1)
  - [Introduction](https://github.com/SWTOR-Slicers/WikiPedia/wiki/ZG-SWTOR-Materials-Tools#introduction-1)
  - [Add Custom SWTOR Shaders](https://github.com/SWTOR-Slicers/WikiPedia/wiki/ZG-SWTOR-Materials-Tools#add-custom-swtor-shaders)
  - [Convert to Custom SWTOR Shaders](https://github.com/SWTOR-Slicers/WikiPedia/wiki/ZG-SWTOR-Materials-Tools#convert-to-custom-swtor-shaders)
    - [About the included custom shaders](https://github.com/SWTOR-Slicers/WikiPedia/wiki/ZG-SWTOR-Materials-Tools#about-the-included-custom-shaders)
    - [Custom Shader Extras](https://github.com/SWTOR-Slicers/WikiPedia/wiki/ZG-SWTOR-Materials-Tools#custom-shader-extras)
    - [Make them your own](https://github.com/SWTOR-Slicers/WikiPedia/wiki/ZG-SWTOR-Materials-Tools#make-them-your-own)
- [Character's Skin Settings "control panel" Nodegroup](https://github.com/SWTOR-Slicers/WikiPedia/wiki/ZG-SWTOR-Materials-Tools#characters-skin-settings-control-panel-nodegroup)
  - [Requirements](https://github.com/SWTOR-Slicers/WikiPedia/wiki/ZG-SWTOR-Materials-Tools#requirements-2)
    - [In the 3D Viewer](https://github.com/SWTOR-Slicers/WikiPedia/wiki/ZG-SWTOR-Materials-Tools#in-the-3d-viewer)
    - [In the Shader Editor](https://github.com/SWTOR-Slicers/WikiPedia/wiki/ZG-SWTOR-Materials-Tools#in-the-shader-editor)
- [Deduplicate Scene's Materials and Nodegroups](https://github.com/SWTOR-Slicers/WikiPedia/wiki/ZG-SWTOR-Materials-Tools#deduplicate-scenes-materials-and-nodegroups)
- [Set Backface Culling On/Off](https://github.com/SWTOR-Slicers/WikiPedia/wiki/ZG-SWTOR-Materials-Tools#set-backface-culling-onoff)
---
**[Objects Tools](https://github.com/SWTOR-Slicers/WikiPedia/wiki/ZG-SWTOR-Objects-Tools)**
- [Quickscaler](https://github.com/SWTOR-Slicers/WikiPedia/wiki/ZG-SWTOR-Objects-Tools#quickscaler)
- [Merge Double Vertices](https://github.com/SWTOR-Slicers/WikiPedia/wiki/ZG-SWTOR-Objects-Tools#merge-double-vertices)
- [Merge Selected Double Vertices](https://github.com/SWTOR-Slicers/WikiPedia/wiki/ZG-SWTOR-Objects-Tools#merge-selected-double-vertices)
- [Modifiers Tools](https://github.com/SWTOR-Slicers/WikiPedia/wiki/ZG-SWTOR-Objects-Tools#modifiers-tools)
---
**[Miscellaneous Tools](https://github.com/SWTOR-Slicers/WikiPedia/wiki/ZG-SWTOR-Miscellaneous-Tools)**
- [Set all .dds to Raw/Packed](https://github.com/SWTOR-Slicers/WikiPedia/wiki/ZG-SWTOR-Miscellaneous-Tools#set-all-dds-to-rawpacked)
- [Mask Selected Vertices From Sculpting](https://github.com/SWTOR-Slicers/WikiPedia/wiki/ZG-SWTOR-Miscellaneous-Tools#mask-selected-vertices-from-sculpting)
- [Prefix Selected Items](https://github.com/SWTOR-Slicers/WikiPedia/wiki/ZG-SWTOR-Miscellaneous-Tools#prefix-selected-items)
- [Simplify](https://github.com/SWTOR-Slicers/WikiPedia/wiki/ZG-SWTOR-Miscellaneous-Tools#simplify)
- [Pose Position / Rest Position](https://github.com/SWTOR-Slicers/WikiPedia/wiki/ZG-SWTOR-Miscellaneous-Tools#pose-position--rest-position)