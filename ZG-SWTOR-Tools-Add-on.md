* ### Not compatible with Blender 4.3 yet (it breaks SWTOR material creation)!
* ### NPC import including Creature-type ones works far better now!
* ### Compatible with Game Update 7.6 and higher's Modernized PC/NPC skin textures (requires downloading the [latest .gr2 Importer Add-on](https://github.com/SWTOR-Slicers/Granny2-Plug-In-Blender-2.8x/releases/latest)).


  Depending on which resources folder is selected in the add-on's Preferences (extracted before or after Game Update 7.6), the tool gets the correct classic or modernized results. Check the Character Assembler tool's guide for details.

---

<img src="images/zg_swtor_tools_collapsed.png" align=left>

**The [ZeroGravitas (ZG) SWTOR Tools Add-on](https://github.com/SWTOR-Slicers/ZG-SWTOR-Tools) provides with a miscellanea of tools to use on Star Wars: The Old Republic's game assets, including a game Area Assembler, Player Character and NPC Assembler, and a SWTOR Materials Processor. It grows in features as new ideas come up.**

(Quality of code-wise, "this is not a place of honor": It Just (Kinda) Works™ 😓)

This Add-on relies on foundational efforts by fellow slicers, such as the **[.gr2 Importer Addon](https://github.com/SWTOR-Slicers/WikiPedia/wiki/ZG-SWTOR-https://github.com/SWTOR-Slicers/Granny2-Plug-In-Blender-2.8x)**, which is invoked under the hood in places, and the **[ExtracTOR](https://github.com/SWTOR-Slicers/WikiPedia/wiki/Installing-Slicers-GUI-and-extracting-SWTOR-game-assets)**, **[Slicers GUI](https://github.com/SWTOR-Slicers/WikiPedia/wiki/ZG-SWTOR-https://github.com/SWTOR-Slicers/Slicers-GUI)**, and even ancient **TorMYP/EasyMYP** tools, which allow for extracting the game assets we play with in, to start with, plus game information exported by tools in **[Jedipedia.net](https://https://swtor.jedipedia.net/en)** and **[TORCommunity.com](https://torcommunity.com/)**.

**(WARNING: some of the images and information in this wiki might be slightly out of date, as the Add-on is in a state of constant upgrades and revisions)**

Check the **[changelog at the bottom of this page](#Changelog:)** for bug corrections and new features.

### Table of contents:

---

[**INSTALLATION AND STATUS PANEL**](ZG-SWTOR-Tools-Installation-and-Status-Panel)

- [Add-on installation and Preferences settings.](ZG-SWTOR-Tools-Installation-and-Status-Panel#add-on-installation-and-preferences-settings)
- [Status Information Panel.](ZG-SWTOR-Tools-Installation-and-Status-Panel#status-information-panel)
  - [Requisite elements section.](ZG-SWTOR-Tools-Installation-and-Status-Panel#requisite-elements-section)
  - [.gr2 Importer Add-on section.](ZG-SWTOR-Tools-Installation-and-Status-Panel#gr2-importer-add-on-section)
  - [If Blender is set to a language different to English, set it to English for now.](ZG-SWTOR-Tools-Installation-and-Status-Panel#if-blender-is-set-to-a-language-different-to-english-set-it-to-english-for-now)

---

[**AREA TOOLS**](ZG-SWTOR-Area-Tools)

- [Area Assembler.](ZG-SWTOR-Area-Tools#area-assembler)
  - [Requirements.](ZG-SWTOR-Area-Tools#requirements)
  - [Importing options.](ZG-SWTOR-Area-Tools#importing-options)
  - [Options for reducing Blender's lag when importing MASSIVE Areas.](ZG-SWTOR-Area-Tools#options-for-reducing-blenders-lag-when-importing-massive-areas)
  - [How to use the Area Assembler tool.](ZG-SWTOR-Area-Tools#how-to-use-the-area-assembler-tool)
    - [Locating Area IDs, and Downloading Area .json files.](ZG-SWTOR-Area-Tools#locating-area-ids-and-downloading-area-json-files)
    - [Processing the area .json files.](ZG-SWTOR-Area-Tools#processing-the-area-json-files)
    - [Adding Terrain.](ZG-SWTOR-Area-Tools#adding-terrain)
    - [How Automatic Lighting Works.](ZG-SWTOR-Area-Tools#how-automatic-lighting-works)
    - [General information about Object Types and Empties.](ZG-SWTOR-Area-Tools#general-information-about-object-types-and-empties)
    - [Known Limitations.](ZG-SWTOR-Area-Tools#known-limitations)
    - [To Do.](ZG-SWTOR-Area-Tools#to-do)
- [Enable/Disable Collections.](ZG-SWTOR-Area-Tools#enabledisable-collections)
- [Group Areas in SubCollections.](ZG-SWTOR-Area-Tools#group-areas-in-subcollections)
  - [Options.](ZG-SWTOR-Area-Tools#options)

---

[**CHARACTER TOOLS**](ZG-SWTOR-Character-Tools)

- [Character Assembler.](ZG-SWTOR-Character-Tools#character-assembler)
  - [Requirements.](ZG-SWTOR-Character-Tools#requirements)
  - [Features.](ZG-SWTOR-Character-Tools#features)
  - [Limitations.](ZG-SWTOR-Character-Tools#limitations)
  - [Importing options.](ZG-SWTOR-Character-Tools#importing-options)
  - [About multiple importings in a same Blender project.](ZG-SWTOR-Character-Tools#about-multiple-importings-in-a-same-blender-project)
- [Item Names Prefixer.](ZG-SWTOR-Character-Tools#item-names-prefixer)
  - [Requirements.](ZG-SWTOR-Character-Tools#requirements-1)
- [Merge Physics Bones' Vertex Groups.](ZG-SWTOR-Character-Tools#merge-physics-bones-vertex-groups)
  - [Requirements.](ZG-SWTOR-Character-Tools#requirements-2)
  - [Features.](ZG-SWTOR-Character-Tools#features-1)

---

[**MATERIALS TOOLS**](ZG-SWTOR-Materials-Tools)

- [Set Backface Culling On/Off.](ZG-SWTOR-Materials-Tools#set-backface-culling-onoff)
  - [Requirements.](ZG-SWTOR-Materials-Tools#requirements)
- [Process Named Materials.](ZG-SWTOR-Materials-Tools#process-named-materials)
  - [Requirements.](ZG-SWTOR-Materials-Tools#requirements-1)
  - [Introduction.](ZG-SWTOR-Materials-Tools#introduction)
  - [Limitations.](ZG-SWTOR-Materials-Tools#limitations)
  - [Options.](ZG-SWTOR-Materials-Tools#options)
  - [Shader Editor version.](ZG-SWTOR-Materials-Tools#shader-editor-version)
- [Customizable SWTOR Shaders tools.](ZG-SWTOR-Materials-Tools#customizable-swtor-shaders-tools)
  - [Introduction.](ZG-SWTOR-Materials-Tools#introduction-1)
  - [Convert to Custom Shaders.](ZG-SWTOR-Materials-Tools#convert-to-custom-shaders)
    - [Requirements.](ZG-SWTOR-Materials-Tools#requirements-2)
    - [Options.](ZG-SWTOR-Materials-Tools#options-1)
      - [About the included custom shaders.](ZG-SWTOR-Materials-Tools#about-the-included-custom-shaders)
      - [Custom Shader Extras.](ZG-SWTOR-Materials-Tools#custom-shader-extras)
      - [Make them your own.](ZG-SWTOR-Materials-Tools#make-them-your-own)
  - [Apply values to multiple Custom Shaders.](ZG-SWTOR-Materials-Tools#apply-values-to-multiple-custom-shaders)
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

---

[**OBJECTS TOOLS**](ZG-SWTOR-Objects-Tools)

- [Interactions with the new .gr2 Importer Add-on.](ZG-SWTOR-Objects-Tools#interactions-with-the-new-gr2-importer-add-on)
  - [The .gr2 Importer's new features.](ZG-SWTOR-Objects-Tools#the-gr2-importers-new-features)
  - [How they affect the ZG SWTOR Object Tools.](ZG-SWTOR-Objects-Tools#how-they-affect-the-zg-swtor-object-tools)
- [Quickscaler.](ZG-SWTOR-Objects-Tools#quickscaler)
  - [Requirements.](ZG-SWTOR-Objects-Tools#requirements)
  - [Features.](ZG-SWTOR-Objects-Tools#features)
- [Merge Double Vertices.](ZG-SWTOR-Objects-Tools#merge-double-vertices)
- [Modifiers Tools.](ZG-SWTOR-Objects-Tools#modifiers-tools)
  - [Requirements.](ZG-SWTOR-Objects-Tools#requirements-1)
- [Set Objects' Custom Properties Manually.](ZG-SWTOR-Objects-Tools#set-objects-custom-properties-manually)
  - [Requirements.](ZG-SWTOR-Objects-Tools#requirements-2)

---

[**POSE AND SCULPT TOOLS**](ZG-SWTOR-Pose-and-Sculpt-Tools)

- [Armatures In Scene's Pose/Rest Position.](ZG-SWTOR-Pose-and-Sculpt-Tools#armatures-in-scenes-poserest-position)
  - [Requirements.](ZG-SWTOR-Pose-and-Sculpt-Tools#requirements)
- [Clear Bones' Translations.](ZG-SWTOR-Pose-and-Sculpt-Tools#clear-bones-translations)
  - [Requirements.](ZG-SWTOR-Pose-and-Sculpt-Tools#requirements-1)
- [Mask Selected Vertices From Sculpting.](ZG-SWTOR-Pose-and-Sculpt-Tools#mask-selected-vertices-from-sculpting)
  - [Requirements.](ZG-SWTOR-Pose-and-Sculpt-Tools#requirements-2)

---

[**BAKING TOOLS**](ZG-SWTOR-Baking-Tools)

- [Convert to Legacy Materials.](ZG-SWTOR-Baking-Tools#convert-to-legacy-materials)
  - [Requirements.](ZG-SWTOR-Baking-Tools#requirements)
- [Correct Twi'lek Head's UVs.](ZG-SWTOR-Baking-Tools#correct-twilek-heads-uvs)
- [Export Baked Textures.](ZG-SWTOR-Baking-Tools#export-baked-textures)

---

## Changelog:

2024-07:

* Compatibility with Blender 4.0.x (depends on the .gr2 Importer Add-on's own compatibility).
* The Add-on interacts with the .gr2 Importer Add-on's new features, exposing some of them in the Status Panel. Several Objects Tools use them (see Object Tools page's prologue).
* Area Assembler:
  * Corrects a bug in its instancer code (responsible for duplicating already imported objects to speed up assembling): now **more objects ought to land in their correct places** instead of ending up floating around at random.
  * **Terrains no longer show fissures thanks to an improved SWTOR Terrain Extractor. Please download it and regenerate your terrains with it**.
  * **NEW: It assembles 64-bit SpeedTrees** now, filling a Tython or a Dromund Kaas with trees.
  * **Makes sure whole imported areas are consistently placed relative to the scene's origin**. In theory, merging partial Area Assemblies into a final scene wwith everything fitting correctly ought to be possible.
* Group Areas in Subcollections: works far better and easier now.
* Character Assembler (in combination with improvements in the .gr2 Importer Add-on):
  * Solves an issue with NPCs' skin areas showing armor material instead of skin.
  * **NEW: it applies DirectionMaps to hair and fur**.
  * Corrects an issue with Twi'lek eyes' UVs that kept them from baking correctly.
  * **NEW: it can separate the eyes into a different object**, which some third party rigging systems prefer.
  * **NEW: it can make each eye a separate object**, adjusting their origins so that we can control them with both bones and conventional rotations at the same time.
* **NEW: Merge Physics Bones' Vertex Groups**: helps with Cloth Physics applications.
* **NEW: Set Objects' Properties Manually**: for management of .gr2 object properties (expected to be seldom used).
* **NEW: Clear bone Translations**: to solve imported animations and poses' distorted limbs.
* **NEW: Correct Twi'lek eyes' UVs.**: same as in the Character Assembler, but applicable to already imported models.