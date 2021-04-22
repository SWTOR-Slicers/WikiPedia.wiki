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

As SWTOR's objects have their vertices's coordinates set in a range from 0 to 1, even four decimals can be too coarse. That default value could lead to the merging of vertices that are simply close, such as the ones of the head's teeth, lips and tongue.

![](https://github.com/SWTOR-Slicers/WikiPedia/blob/main/images/assembling/blender/tips-and-tricks/merge-by-distance/blender_merge_by_distance_100.jpg)

What we want is to merge vertices that are truly coincidental. As we don't have so specific a tool, the solution is to add decimals to this one's settings. Luckily, we have a way to check how many we need before committing: if you click or type in the Merge Distance field and then press **`Tab`**, Blender will preview and also produce a report of the result in numerical terms:

![](https://github.com/SWTOR-Slicers/WikiPedia/blob/main/images/assembling/blender/tips-and-tricks/merge-by-distance/blender_merge_by_distance_90.jpg)

The trick to check that the Merging Distance is so small that is only getting the coincidental vertices is to add zeros to the figure and tab to check the results until they don't change any more.

![](https://github.com/SWTOR-Slicers/WikiPedia/blob/main/images/assembling/blender/tips-and-tricks/merge-by-distance/blender_merge_by_distance_120.jpg)

![](https://github.com/SWTOR-Slicers/WikiPedia/blob/main/images/assembling/blender/tips-and-tricks/merge-by-distance/blender_merge_by_distance_130.jpg)
