### WARNING: this Add-on isn't yet Blender 4.0-compatible.
---
**The ZeroGravitas (ZG) SWTOR Tools Add-on provides with a miscellanea of tools to use on Star Wars: The Old Republic's game assets, including Character and Game Area importers, and a SWTOR Materials Processor. It grows in features as new ideas come up. Quality of code-wise, "this is not a place of honor": It Just (Kinda) Works™.**

(This Add-on relies on foundational efforts by fellow slicers, such as the **[.gr2 Importer Addon](https://github.com/SWTOR-Slicers/WikiPedia/wiki/ZG-SWTOR-https://github.com/SWTOR-Slicers/Granny2-Plug-In-Blender-2.8x)**, which works under the hood in places, and the **[Slicers GUI Tool](https://github.com/SWTOR-Slicers/WikiPedia/wiki/ZG-SWTOR-https://github.com/SWTOR-Slicers/Slicers-GUI)**, which allows for extracting the game assets we play with)

---

## Table of contents:

[**INSTALLATION AND TOOLS STATUS PANEL**](ZG-SWTOR-Tools-Installation-and-Status-Panel)

- [Add-on installation and Preferences settings.](#add-on-installation-and-preferences-settings)
- [Status Information Panel.](#status-information-panel)


[**AREA TOOLS**](ZG-SWTOR-Area-Tools)

- [Area Assembler.](ZG-SWTOR-Area-Tools.md#area-assembler)
  - [Requirements.](ZG-SWTOR-Area-Tools.md#requirements)
  - [Importing options.](ZG-SWTOR-Area-Tools.md#importing-options)
  - [Options for reducing Blender's lag when importing MASSIVE Areas.](ZG-SWTOR-Area-Tools.md#options-for-reducing-blenders-lag-when-importing-massive-areas)
  - [How to use the Area Assembler tool.](ZG-SWTOR-Area-Tools.md#how-to-use-the-area-assembler-tool)
    - [Locating Area IDs, and Downloading Area .json files.](ZG-SWTOR-Area-Tools.md#locating-area-ids-and-downloading-area-json-files)
    - [Processing the area .json files.](ZG-SWTOR-Area-Tools.md#processing-the-area-json-files)
    - [How Automatic Lighting Works.](ZG-SWTOR-Area-Tools.md#how-automatic-lighting-works)
    - [Adding Terrain.](ZG-SWTOR-Area-Tools.md#adding-terrain)
    - [General information about Objects Types and Empties.](ZG-SWTOR-Area-Tools.md#general-information-about-objects-types-and-empties)
    - [Known Limitations.](ZG-SWTOR-Area-Tools.md#known-limitations)
    - [To Do.](ZG-SWTOR-Area-Tools.md#to-do)
- [Group Areas in SubCollections.](ZG-SWTOR-Area-Tools.md#group-areas-in-subcollections)
- [Enable/Disable All Collections.](ZG-SWTOR-Area-Tools.md#enabledisable-all-collections)


[**CHARACTER TOOLS**](ZG-SWTOR-Character-Tools)

- [Character Assembler.](#character-assembler)
  - [Requirements.](#requirements)
  - [Features.](#features)
  - [Limitations.](#limitations)
  - [Importing options.](#importing-options)
  - [About multiple importings in a same Blender project.](#about-multiple-importings-in-a-same-blender-project)


[**MATERIALS TOOLS**](ZG-SWTOR-Materials-Tools)

- [Process Named Materials.](#process-named-materials)
  - [Requirements.](#requirements)
  - [Introduction.](#introduction)
  - [Limitations.](#limitations)
  - [Options.](#options)
- [Convert to Legacy Materials.](#convert-to-legacy-materials)
  - [Requirements.](#requirements-1)
- [Customizable SWTOR Shaders.](#customizable-swtor-shaders)
  - [Requirements.](#requirements-2)
  - [Introduction.](#introduction-1)
  - [Add Shaders To Project.](#just-add-shaders-to-project)
  - [Convert to Custom SWTOR Shaders.](#convert-to-custom-swtor-shaders)
    - [About the included custom shaders.](#about-the-included-custom-shaders)
    - [Custom Shader Extras.](#custom-shader-extras)
    - [Make them your own.](#make-them-your-own)
- [Character's Skin Settings "control panel" Nodegroup.](#characters-skin-settings-control-panel-nodegroup)
  - [Requirements.](#requirements-3)
    - [In the 3D Viewer.](#in-the-3d-viewer)
    - [In the Shader Editor.](#in-the-shader-editor)
    - [Other Node Tools in the Shader Editor.](#other-node-tools-in-the-shader-editor)
      - [Link Matching Inputs/Outputs.](#link-matching-inputsoutputs)
      - [Copy Matching Inputs/Outputs' values.](#copy-matching-inputsoutputs-values)
- [Deduplicate Scene's Materials and Nodegroups.](#deduplicate-scenes-materials-and-nodegroups)
- [Set all .dds to Non-Color.](#set-all-dds-to-non-color)
  - [Requirements.](#requirements-4)
- [Set Backface Culling On/Off.](#set-backface-culling-onoff)
  - [Requirements.](#requirements-5)


[**OBJECTS TOOLS**](ZG-SWTOR-Objects-Tools)

- [Quickscaler.](#quickscaler)
  - [Requirements.](#requirements)
- [Apply Transformations.](#apply-transformations)
  - [Requirements.](#requirements-1)
- [Merge Double Vertices.](#merge-double-vertices)
  - [Requirements.](#requirements-2)
- [Merge Selected Double Vertices.](#merge-selected-double-vertices)
  - [Requirements.](#requirements-3)
- [Modifiers Tools.](#modifiers-tools)
  - [Requirements.](#requirements-4)



[**POSE AND SCULPT TOOLS**](ZG-SWTOR-Pose-and-Sculpt-Tools)

- [Armatures In Scene's Pose/Rest Position.](#armatures-in-scenes-poserest-position)
  - [Requirements.](#requirements)
- [Mask Selected Vertices From Sculpting.](#mask-selected-vertices-from-sculpting)
  - [Requirements.](#requirements-1)


[**MISCELLANEOUS TOOLS**](ZG-SWTOR-Miscellaneous-Tools)

- [Item Names Prefixer.](#item-names-prefixer)
  - [Requirements.](#requirements)
