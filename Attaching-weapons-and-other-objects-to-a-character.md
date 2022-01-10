Once again, thanks to the .gr2 Importer Add-on's ability to handle SWTOR's skeletons and related properties, getting a weapon correctly auto-positioned and angled in the hands or the holsters of our characters is a matter of three or four clicks.

Our Player Characters' (and NPCs') skeletons, aside from the bones needed to pose them, come with a few extra ones floating around the character for things like attaching nameplates, cameras for cutscenes, jetboots… and, of course, for placing weapons, both wielded or holstered.

The beauty of it is that, by applying Blender's Object Constraints to a weapon, we can have the position and rotation of those bones be transferred to the weapon, leaving it pointing towards where it should without needing to adjust it manually! We can also set an option that will let us further adjust them, such as moving a saber hilt a little outwards to keep it from poking through a piece of armor, or stowing a couple of vibroswords on a character's back in a "X" arrangement instead of vertically.

So, let's suppose we have a character parented to a skeleton. Let's import a saber hilt (for example, the Rakghoul Event one). While at it, let's import one of the game's blade objects, too. We can align it and parent it to the hilt.

We don't need to move the saber around (and it doesn't matter if we do in this simpler version of the method): we can leave it lying on the floor.

With the hilt selected, we go to the **`Properties Editor panel`** > **`Object Constraints Properties`** tab. There, we click on the **`Add Object Constraint`** menu and select in the second column to the left (Transform) the **`Copy Transforms`** option.

A Constraint is added to the saber object, but nothing will happen until we tell it what to constraint it to. In the **Target** menu we have to select the skeleton object (bmnnew_skeleton in this example), and in the Bone menu we have to select from which bone we want to transfer position, rotation, and scaling information (that is, all the "transforms") to the weapon (in order not to have to scroll through the long list of bones composing the skeleton, we can type words like "weapon" or "socket" to reduce the list to the actually useful stuff).

The moment we do, the saber will jump to that bone and angle itself correctly! And, when posing or animating the character, the saber will follow.

What are the bones that are meant for this?

LeftWeapon
RightWeapon
socket_bfg_right
socket_saber_left
socket_saber_right
socket_pistol_left
socket_pistol_right
socket_staff_back_right
socket_weapon_back_left
socket_weapon_back_right
socket_weapon_back_left_upper