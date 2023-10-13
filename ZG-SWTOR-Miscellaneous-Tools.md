
Minor tools. Some of them SWTOR-specific, some simply a few already existing Blender tools that are a little too buried inside their panels and would be nice to have more at hand.

---

- [Set all .dds to Raw/Packed](#set-all-dds-to-rawpacked)
  - [Requirements](#requirements)
- [Mask Selected Vertices From Sculpting](#mask-selected-vertices-from-sculpting)
  - [Requirements](#requirements-1)
- [Prefix Selected Items](#prefix-selected-items)
  - [Requirements](#requirements-2)
- [Simplify](#simplify)
  - [Requirements](#requirements-3)
- [Pose Position / Rest Position](#pose-position--rest-position)
  - [Requirements](#requirements-4)

---

![Alt text](images/zg_swtor_tools_misc_tools.png)

---

## Set all .dds to Raw/Packed
![](images/zg_swtor_tools_200.png)

### Requirements
* It acts on all the images of a scene, so, it doesn't require a selection of objects.

It sets all images in the blender project whose names use the .dds extension (as the case is in SWTOR's texturemap images) to `Color Space: Raw`, and `Alpha: Channel Packed`, which are the settings our SWTOR shaders expect in order to work properly.


(It's typical to set some texturemap images, such as complexion maps, to sRGB because that makes them appear a little bit darker, something that this tool would revert. Such trick should be no longer necessary by using the new customizable shaders' extra Complexion Gamma settings).

---

## Mask Selected Vertices From Sculpting
![](images/zg_swtor_tools_204.png)


### Requirements
* An active selection of vertices set while in Edit Mode.

This is a tool that maybe doesn't need to exist, as Blender might offer a better way to do it already. Still… The way it works is based on the fact that if you do a selection of vertices while in Edit Mode, that selection persists after switching to sculpt mode. What this tool does is inverse-mask those vertices so that they are protected from any sculpting tool's brushstrokes.

![Alt text](images/zg_swtor_tools_205.jpg)

The motivation behind this was to be able to deform characters' objects (say, *swole up* a Body Type 2 to a BT 2.5 of sorts, or change their facial features) without affecting crucial areas such as the torso-to-head neck or other body parts' matching vertices, or the eyelids and mouth's edges. By quickly selecting the relevant vertices in Edit Mode (even maybe saving them as a vertex group for easy recall), we can quickly protect or unprotect them at the press of a button while in Sculpt Mode.

---

## Prefix Selected Items
![](images/zg_swtor_tools_210.png)

### Requirements
* A selection of objects in the 3D View and/or the Outliner.

Adds a prefix to all selected Objects **and Collections** (obviously, Collections can only be selected via the Outliner). It's able to prefix too the Materials in an object and the Skeleton datablocks inside Skeleton Objects without needing to expressly select them, which is the usual chore when using Blender's own batch-renamer.

Other than that, it can prefix most kinds of objects: curves, lights, etc., although it won't do anything about their datablocks (light definitions, for example).

This tool's reason to exist is to quickly rename characters imported through the .gr2 Importer Addon's .json import, or through this very Addon's Character Assembler tool (which uses the former underneath), so that one can import more character objects without producing naming conflicts at the object and materials level.

I'm considering affecting light datablocks, though, in case we want to add lights to a character (say, thin area lights for fake interactive lightsaber light on Eevee) before moving on to a new set of imported items. Maybe I'll add checkboxes for those and others in a next release.

---

## Simplify
![](images/zg_swtor_tools_210.png)

### Requirements
* None.

Already available in the Properties Editor > Render Properties > Simplify section, this tool lets us temporarily switch a few common and somewhat costly options, such as Subdivision Modifiers' levels, number of particles, etc., to lower values, at the scene level. For example, we can disable subdivision while animating a character, which will make its meshes react to our posing far faster.

As this is the kind of tool that would maybe make more sense as a Quick Favorites or a keyboard shortcut, it'll possibly disappear in a next release.

---

## Pose Position / Rest Position
![](images/zg_swtor_tools_220.png)

### Requirements
* the presence of armatures in the scene.

It shows the Pose Position and Rest Position buttons of all the skeletons in the scene **without the need to select them**, letting us quickly alternate between those two states.
