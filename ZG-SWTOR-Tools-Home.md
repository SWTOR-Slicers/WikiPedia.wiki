# ZeroGravitas' SWTOR Tools.

**This Blender Add-on provides with a miscellanea of tools to use on Star Wars: The Old Republic's game assets, including a Materials Processor to auto-texture models. It grows in features as new ideas come up. Quality of code-wise, "this is not a place of honor": It Just (Kinda) Works™.**

(This Add-on relies on previous efforts from fellow slicers, such as the **[.gr2 Importer Addon](ZG-SWTOR-https://github.com/SWTOR-Slicers/Granny2-Plug-In-Blender-2.8x)**, which provides some major functionality in places, and the **[Slicers GUI Tool](ZG-SWTOR-https://github.com/SWTOR-Slicers/Slicers-GUI)**)

---

## Table of contents:

**[Installation, Preferences, and Status Panel ](ZG-SWTOR-Installation-and-Status-Panel)**
- [Installation and Preferences Settings](ZG-SWTOR-Tools-Installation-and-Status-Panel#installation-and-preferences-settings)
- [Status Information Panel](ZG-SWTOR-Tools-Installation-and-Status-Panel#status-information-panel)
---
**[Files Tools](ZG-SWTOR-Files-Tools)**
- [SWTOR Character Assembler](ZG-SWTOR-Files-Tools#swtor-character-assembler)
  - [Requirements](ZG-SWTOR-Files-Tools#requirements)
  - [Features](ZG-SWTOR-Files-Tools#features)
  - [Limitations](ZG-SWTOR-Files-Tools#limitations)
  - [Importing options](ZG-SWTOR-Files-Tools#importing-options)
  - [About multiple importings in a same Blender project](ZG-SWTOR-Files-Tools#about-multiple-importings-in-a-same-blender-project)
---
**[Materials Tools](ZG-SWTOR-Materials-Tools)**
- [Process Named Materials](ZG-SWTOR-Materials-Tools#process-named-materials)
  - [Requirements](ZG-SWTOR-Materials-Tools#requirements)
  - [Introduction](ZG-SWTOR-Materials-Tools#introduction)
  - [Limitations](ZG-SWTOR-Materials-Tools#limitations)
  - [Options](ZG-SWTOR-Materials-Tools#options)
- [Customizable SWTOR Shaders](ZG-SWTOR-Materials-Tools#customizable-swtor-shaders)
  - [Requirements](ZG-SWTOR-Materials-Tools#requirements-1)
  - [Introduction](ZG-SWTOR-Materials-Tools#introduction-1)
  - [Add Custom SWTOR Shaders](ZG-SWTOR-Materials-Tools#add-custom-swtor-shaders)
  - [Convert to Custom SWTOR Shaders](ZG-SWTOR-Materials-Tools#convert-to-custom-swtor-shaders)
    - [About the included custom shaders](ZG-SWTOR-Materials-Tools#about-the-included-custom-shaders)
    - [Custom Shader Extras](ZG-SWTOR-Materials-Tools#custom-shader-extras)
    - [Make them your own](ZG-SWTOR-Materials-Tools#make-them-your-own)
- [Character's Skin Settings "control panel" Nodegroup](ZG-SWTOR-Materials-Tools#characters-skin-settings-control-panel-nodegroup)
  - [Requirements](ZG-SWTOR-Materials-Tools#requirements-2)
    - [In the 3D Viewer](ZG-SWTOR-Materials-Tools#in-the-3d-viewer)
    - [In the Shader Editor](ZG-SWTOR-Materials-Tools#in-the-shader-editor)
- [Deduplicate Scene's Materials and Nodegroups](ZG-SWTOR-Materials-Tools#deduplicate-scenes-materials-and-nodegroups)
- [Set Backface Culling On/Off](ZG-SWTOR-Materials-Tools#set-backface-culling-onoff)
---
**[Objects Tools](ZG-SWTOR-Objects-Tools)**
- [Quickscaler](ZG-SWTOR-Objects-Tools#quickscaler)
- [Merge Double Vertices](ZG-SWTOR-Objects-Tools#merge-double-vertices)
- [Merge Selected Double Vertices](ZG-SWTOR-Objects-Tools#merge-selected-double-vertices)
- [Modifiers Tools](ZG-SWTOR-Objects-Tools#modifiers-tools)
---
**[Miscellaneous Tools](ZG-SWTOR-Miscellaneous-Tools)**
- [Set all .dds to Raw/Packed](ZG-SWTOR-Miscellaneous-Tools#set-all-dds-to-rawpacked)
- [Mask Selected Vertices From Sculpting](ZG-SWTOR-Miscellaneous-Tools#mask-selected-vertices-from-sculpting)
- [Prefix Selected Items](ZG-SWTOR-Miscellaneous-Tools#prefix-selected-items)
- [Simplify](ZG-SWTOR-Miscellaneous-Tools#simplify)
- [Pose Position / Rest Position](ZG-SWTOR-Miscellaneous-Tools#pose-position--rest-position)