## NPC creatures: finding their animation files (by C-3PO).
Applying animations to NPCs can get difficult simply because it's not easy to know which are the appropriate ones: many species of creatures share common animation files with simplistic directory names such as "cat" or "dog", or the name of one of several species compatible with it, such as "rancor".

As there is no correspondence data among the `.xml` files we can use to solve this with a simple desktop search, we need to use Jedipedia's File Reader to locate it inside SWTOR's hierarchical node structure.

Let's try the case of a K'lor Slug larva:

We look at the NPC node, `npc.location.korriban.mob.klorslug.klorslug_broodling`, where we can see the char spec is set to `klorslug` (we could also look at the NPP node, `npp.creature.klorslug.larva) or chrSpecPrototype` but that shouldn't be necessary).

Once we know the character's spec, we open `/resources/art/dynamic/spec/klorslug.dat` and then look inside `AnimBodyType` or `AnimNetworkFolder`. The former simply tells us the name of the animation subfolder, while the latter gives us its directory path relative to the `resources` folder.

![](https://github.com/SWTOR-Slicers/WikiPedia/blob/main/images/locating_npc_creature_animations_030.png)