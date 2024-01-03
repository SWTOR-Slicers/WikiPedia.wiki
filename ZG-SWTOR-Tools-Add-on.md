### WARNING: this Add-on isn't yet Blender 4.0-compatible.
---
**The [ZeroGravitas (ZG) SWTOR Tools Add-on](https://github.com/SWTOR-Slicers/ZG-SWTOR-Tools) provides with a miscellanea of tools to use on Star Wars: The Old Republic's game assets, including Character and game Area Assemblers, and a SWTOR Materials Processor. It grows in features as new ideas come up.**

(Quality of code-wise, "this is not a place of honor": It Just (Kinda) Works™ 😓)

This Add-on relies on foundational efforts by fellow slicers, such as the **[.gr2 Importer Addon](https://github.com/SWTOR-Slicers/WikiPedia/wiki/ZG-SWTOR-https://github.com/SWTOR-Slicers/Granny2-Plug-In-Blender-2.8x)**, which works under the hood in places, and the **[Slicers GUI Tool](https://github.com/SWTOR-Slicers/WikiPedia/wiki/ZG-SWTOR-https://github.com/SWTOR-Slicers/Slicers-GUI)**, which allows for extracting the game assets we play with.

---

### Table of contents:

[**INSTALLATION AND TOOLS STATUS PANEL**](ZG-SWTOR-Tools-Installation-and-Status-Panel)

- [Add-on installation and Preferences settings.](ZG-SWTOR-Tools-Installation-and-Status-Panel#add-on-installation-and-preferences-settings)
- [Status Information Panel.](ZG-SWTOR-Tools-Installation-and-Status-Panel#status-information-panel)


[**AREA TOOLS**](ZG-SWTOR-Area-Tools)

- [Area Assembler.](ZG-SWTOR-Area-Tools#area-assembler)
  - [Requirements.](ZG-SWTOR-Area-Tools#requirements)
  - [Importing options.](ZG-SWTOR-Area-Tools#importing-options)
  - [Options for reducing Blender's lag when importing MASSIVE Areas.](ZG-SWTOR-Area-Tools#options-for-reducing-blenders-lag-when-importing-massive-areas)
  - [How to use the Area Assembler tool.](ZG-SWTOR-Area-Tools#how-to-use-the-area-assembler-tool)
    - [Locating Area IDs, and Downloading Area .json files.](ZG-SWTOR-Area-Tools#locating-area-ids-and-downloading-area-json-files)
    - [Processing the area .json files.](ZG-SWTOR-Area-Tools#processing-the-area-json-files)
    - [How Automatic Lighting Works.](ZG-SWTOR-Area-Tools#how-automatic-lighting-works)
    - [Adding Terrain.](ZG-SWTOR-Area-Tools#adding-terrain)
    - [General information about Objects Types and Empties.](ZG-SWTOR-Area-Tools#general-information-about-objects-types-and-empties)
    - [Known Limitations.](ZG-SWTOR-Area-Tools#known-limitations)
    - [To Do.](ZG-SWTOR-Area-Tools#to-do)
- [Group Areas in SubCollections.](ZG-SWTOR-Area-Tools#group-areas-in-subcollections)
- [Enable/Disable All Collections.](ZG-SWTOR-Area-Tools#enabledisable-all-collections)


[**CHARACTER TOOLS**](ZG-SWTOR-Character-Tools)

- [Character Assembler.](ZG-SWTOR-Character-Tools#character-assembler)
  - [Requirements.](ZG-SWTOR-Character-Tools#requirements)
  - [Features.](ZG-SWTOR-Character-Tools#features)
  - [Limitations.](ZG-SWTOR-Character-Tools#limitations)
  - [Importing options.](ZG-SWTOR-Character-Tools#importing-options)
  - [About multiple importings in a same Blender project.](ZG-SWTOR-Character-Tools#about-multiple-importings-in-a-same-blender-project)


[**MATERIALS TOOLS**](ZG-SWTOR-Materials-Tools)

- [Process Named Materials.](ZG-SWTOR-Materials-Tools#process-named-materials)
  - [Requirements.](ZG-SWTOR-Materials-Tools#requirements)
  - [Introduction.](ZG-SWTOR-Materials-Tools#introduction)
  - [Limitations.](ZG-SWTOR-Materials-Tools#limitations)
  - [Options.](ZG-SWTOR-Materials-Tools#options)
- [Convert to Legacy Materials.](ZG-SWTOR-Materials-Tools#convert-to-legacy-materials)
  - [Requirements.](ZG-SWTOR-Materials-Tools#requirements-1)
- [Customizable SWTOR Shaders.](ZG-SWTOR-Materials-Tools#customizable-swtor-shaders)
  - [Requirements.](ZG-SWTOR-Materials-Tools#requirements-2)
  - [Introduction.](ZG-SWTOR-Materials-Tools#introduction-1)
  - [Add Shaders To Project.](ZG-SWTOR-Materials-Tools#just-add-shaders-to-project)
  - [Convert to Custom SWTOR Shaders.](ZG-SWTOR-Materials-Tools#convert-to-custom-swtor-shaders)
    - [About the included custom shaders.](ZG-SWTOR-Materials-Tools#about-the-included-custom-shaders)
    - [Custom Shader Extras.](ZG-SWTOR-Materials-Tools#custom-shader-extras)
    - [Make them your own.](ZG-SWTOR-Materials-Tools#make-them-your-own)
- [Character's Skin Settings "control panel" Nodegroup.](ZG-SWTOR-Materials-Tools#characters-skin-settings-control-panel-nodegroup)
  - [Requirements.](ZG-SWTOR-Materials-Tools#requirements-3)
    - [In the 3D Viewer.](ZG-SWTOR-Materials-Tools#in-the-3d-viewer)
    - [In the Shader Editor.](ZG-SWTOR-Materials-Tools#in-the-shader-editor)
    - [Other Node Tools in the Shader Editor.](ZG-SWTOR-Materials-Tools#other-node-tools-in-the-shader-editor)
      - [Link Matching Inputs/Outputs.](ZG-SWTOR-Materials-Tools#link-matching-inputsoutputs)
      - [Copy Matching Inputs/Outputs' values.](ZG-SWTOR-Materials-Tools#copy-matching-inputsoutputs-values)
- [Deduplicate Scene's Materials and Nodegroups.](ZG-SWTOR-Materials-Tools#deduplicate-scenes-materials-and-nodegroups)
- [Set all .dds to Non-Color.](ZG-SWTOR-Materials-Tools#set-all-dds-to-non-color)
  - [Requirements.](ZG-SWTOR-Materials-Tools#requirements-4)
- [Set Backface Culling On/Off.](ZG-SWTOR-Materials-Tools#set-backface-culling-onoff)
  - [Requirements.](ZG-SWTOR-Materials-Tools#requirements-5)


[**OBJECTS TOOLS**](ZG-SWTOR-Objects-Tools)

- [Quickscaler.](ZG-SWTOR-Objects-Tools#quickscaler)
  - [Requirements.](ZG-SWTOR-Objects-Tools#requirements)
- [Apply Transformations.](ZG-SWTOR-Objects-Tools#apply-transformations)
  - [Requirements.](ZG-SWTOR-Objects-Tools#requirements-1)
- [Merge Double Vertices.](ZG-SWTOR-Objects-Tools#merge-double-vertices)
  - [Requirements.](ZG-SWTOR-Objects-Tools#requirements-2)
- [Merge Selected Double Vertices.](ZG-SWTOR-Objects-Tools#merge-selected-double-vertices)
  - [Requirements.](ZG-SWTOR-Objects-Tools#requirements-3)
- [Modifiers Tools.](ZG-SWTOR-Objects-Tools#modifiers-tools)
  - [Requirements.](ZG-SWTOR-Objects-Tools#requirements-4)



[**POSE AND SCULPT TOOLS**](ZG-SWTOR-Pose-and-Sculpt-Tools)

- [Armatures In Scene's Pose/Rest Position.](ZG-SWTOR-Pose-and-Sculpt-Tools#armatures-in-scenes-poserest-position)
  - [Requirements.](ZG-SWTOR-Pose-and-Sculpt-Tools#requirements)
- [Mask Selected Vertices From Sculpting.](ZG-SWTOR-Pose-and-Sculpt-Tools#mask-selected-vertices-from-sculpting)
  - [Requirements.](ZG-SWTOR-Pose-and-Sculpt-Tools#requirements-1)


[**MISCELLANEOUS TOOLS**](ZG-SWTOR-Miscellaneous-Tools)

- [Item Names Prefixer.](ZG-SWTOR-Miscellaneous-Tools#item-names-prefixer)
  - [Requirements.](ZG-SWTOR-Miscellaneous-Tools#requirements)

---

<img src="images/zg_swtor_tools_collapsed.png" align=left> <img src="images/zg_swtor_tools_expanded.png">