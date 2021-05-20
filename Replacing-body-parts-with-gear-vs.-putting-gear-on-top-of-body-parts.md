The way SWTOR handles the clothes of our player characters and several of the NPCs is by swapping their naked or underwear-using body parts with clothed counterparts. Discounting hairs, beards and such, a typical dressable character is divided into the following parts (these are their internal names' prefixes):

* `head_` (head to base of the neck).
* `chest_` (from base of neck to waist and wrists).
* `hand_` (both hands as a single mesh).
* `leg_` (waist to upper calves).
* `boot_` (lower calves to feet, both pairs as a single mesh).

This is so even when a character is showing skin while wearing some skimpy piece of armor: the skin is part of the armor piece's meshes, too. It simply happens that the armor piece, say, a Casual Vandal Jacket, instead of a single material uses two: the armor's one proper, and the character's naked skin one, each assigned to different regions of the mesh. Typically, these material assignments match sets of whole polygons, which is very helpful if one wants to separate them into different objects inside apps like Blender.

So, if we just want to replicate the game's characters, using its same method more than suffices. But if we want to reach beyond that and go full-on Barbie & Ken (deeper implications _very much_ intended), **we need to be able to put the gear on top of the body** parts. That presents a few complications, which are *very easily* solvable.

The possibilities?
* Creating a T-shirt or a tank top by deleting a chest piece's sleeves' polygons.
* Lowering that leg piece's waistline by deleting or deforming the polygons at its top.
* Midriffing a jacket by doing the same to its bottom polys.
* Accentuating a cleavage by deleting a chest piece's bare skin polys and letting the naked body part show (their shapes are actually different).
etc. 

Let's get started.

## They don't wear underwear

