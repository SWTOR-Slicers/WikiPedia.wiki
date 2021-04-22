Some of the tips and tricks shown in this section involve the application of Modifiers: reversible, adjustable, stackable operations such as Displace, Solidify or Subdivision Surface (even a parented armature is handled as a Modifier). The problem is that, upon application, it's easy to see problems in the results: pieces floating away from the clothes' edges, weird holes, etc.

![](https://github.com/SWTOR-Slicers/WikiPedia/blob/main/images/assembling/blender/tips-and-tricks/merge-by-distance/blender_merge_by_distance_010.jpg)
![](https://github.com/SWTOR-Slicers/WikiPedia/blob/main/images/assembling/blender/tips-and-tricks/merge-by-distance/blender_merge_by_distance_020.jpg)

For some technical reasons, SWTOR's objects' single meshes contain separate groups of polygons whose edges match each other, and Blender's Modifiers interpret them as separate surfaces. The result is those artifacts.

The solution is to apply an Edit Mode > Mesh > Merge By Distance operation on the meshes. The results won't affect any of the objects' properties (UVs, vertex groups, weight maps, etc.) that could affect animation or texturing, and will solve those Modifiers problems.

The steps are the following ones:

1. While in Object Mode, select the object you want to use and switch to Edit Mode. Once there, select all the polygons (**`a`** shortcut).

![](https://github.com/SWTOR-Slicers/WikiPedia/blob/main/images/assembling/blender/tips-and-tricks/merge-by-distance/blender_merge_by_distance_030.jpg)

2. Use the Merge By Distance tool (Mesh menu). **Important: don't confirm the operation just yet, because we need to adjust a setting.**

![](https://github.com/SWTOR-Slicers/WikiPedia/blob/main/images/assembling/blender/tips-and-tricks/merge-by-distance/blender_merge_by_distance_040.jpg)

That setting is the Merge Distance. By default, it is too big: "just" 0.0001. 

![](https://github.com/SWTOR-Slicers/WikiPedia/blob/main/images/assembling/blender/tips-and-tricks/merge-by-distance/blender_merge_by_distance_050.jpg)

As SWTOR's objects have their vertices' coordinates set in a range from 0 to 1, even four decimals can be too coarse. That default value could lead to the merging of vertices that are simply close. This is an example of the problem when merging by distance in a character's head: parts of the teeth, lips and tongue get fused, which shows when attempting to pose them.

![](https://github.com/SWTOR-Slicers/WikiPedia/blob/main/images/assembling/blender/tips-and-tricks/merge-by-distance/blender_merge_by_distance_100.jpg)

What we want is to merge vertices that are truly coincidental. As we don't have so specific a tool, the solution is to add decimals to this one's settings. Luckily, we have a way to check how many we need before committing: if you click or type in the Merge Distance field and then press **`Tab`**, Blender will preview and also produce a report of the result in numerical terms:

![](https://github.com/SWTOR-Slicers/WikiPedia/blob/main/images/assembling/blender/tips-and-tricks/merge-by-distance/blender_merge_by_distance_090.jpg)

The trick to check that the Merging Distance is so small that is only getting the coincidental vertices is to add zeros to the figure and tab to check the results until they don't change any more.

![](https://github.com/SWTOR-Slicers/WikiPedia/blob/main/images/assembling/blender/tips-and-tricks/merge-by-distance/blender_merge_by_distance_120.jpg)

![](https://github.com/SWTOR-Slicers/WikiPedia/blob/main/images/assembling/blender/tips-and-tricks/merge-by-distance/blender_merge_by_distance_130.jpg)

The count isn't getting any lower. It's safe to commit now.

If we'd had the modifiers applied, we could see them working as expected already, no holes or other weird artifacts.

![](https://github.com/SWTOR-Slicers/WikiPedia/blob/main/images/assembling/blender/tips-and-tricks/merge-by-distance/blender_merge_by_distance_070.jpg)

So, we can leave **`Edit Mode`** and treat other objects if needed.

![](https://github.com/SWTOR-Slicers/WikiPedia/blob/main/images/assembling/blender/tips-and-tricks/merge-by-distance/blender_merge_by_distance_080.jpg)

Applied to a head object, we would see that everything is working OK, too:

![](https://github.com/SWTOR-Slicers/WikiPedia/blob/main/images/assembling/blender/tips-and-tricks/merge-by-distance/blender_merge_by_distance_140.jpg)
