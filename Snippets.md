## NPC creatures: finding their animation files (by C-3PO).
Applying animations to NPC creatures can get difficult at times: many species of creatures share common animation files with simplistic directory names such as "cat" or "dog", or the name of one of several species compatible with it, such as "rancor".

As there is no correspondence data among the `.xml` files we can find through a simple desktop search, we need to use Jedipedia's File Reader to locate it inside SWTOR's hierarchical node structure.

Let's try the case of a K'lor Slug:

We look at the NPC node, `npc.location.korriban.mob.klorslug.klorslug_broodling`, where we can see the char spec is set to `klorslug` (we could also look at the NPP node, `npp.creature.klorslug.larva) or chrSpecPrototype` but that shouldn't be necessary).

Once we know the character's spec, we open `/resources/art/dynamic/spec/klorslug.dat` and then look inside `AnimBodyType` or `AnimNetworkFolder`. The former simply tells us the name of the animation category, while the latter gives us its directory path relative to the `resources` folder.

![](https://github.com/SWTOR-Slicers/WikiPedia/blob/main/images/locating_npc_creature_animations_030.png)

## Lightsaber crystal colors: finding the colors to apply to the blades:

Through Jedipedia's File Reader, in the **Nodes tab**, we can find all the color cristals' nodes inside the `itm.mod.color_crystal` sub-tree. For example, in `itm.mod.color_crystal.all.base` we can find the simpler ones, such as black, blue, orange, etc; or in `itm.mod.color_crystal.att_crit` there are more exotic ones such as Black Orange Striated.

Inside each crystal color node there is a `itmDyeSlotId` field, listing a number.

We can search for that number inside the `itmAppearanceColorsPrototype` node. This node is directly at the root of the nodetree (somewhere below all the folders listed in the Nodes tab). Each color definition comes preceded by the number, and holds RGBA values (only showing the ones different to zero) in the 0-1 range.