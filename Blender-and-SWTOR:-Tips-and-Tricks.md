# (WIP)

* Merging duplicate vertices to facilitate the use of Modifiers.

    Some of the tips and tricks shown in this section involve the application of Modifiers: reversible, adjustable, stackable operations such as Displace, Solidify or Subdivision Surface (even a parented armature is handled as a Modifier). The problem is that, upon application, it's easy to see problems in the results: pieces floating away from the clothes' edges, weird holes, etc.

    For some technical reasons, SWTOR's objects' single meshes contain separate groups of polygons whose edges match each other and Blender's Modifiers interpret as separate surfaces. The result is those artifacts. 

    The solution is to apply an **`Edit Mode > Mesh > Merge By Distance`** operation on the meshes. The results won't affect any of the objects' properties (UVs, vertex groups, weight maps, etc.) that could affect animation or texturing, and will solve those Modifiers problems.

   

* Replacing body parts with gear vs. putting gear on top of body parts.

* Using the Subdivision Modifier to smooth out models' edges.

* Eevee vs. Cycles.

* Scaling models x10 to reach "real world" sizes.

* The trouble with Twi'lek.

* Going beyond SWTOR's materials' features.

* Rendering in layers for easy further manipulation in art apps.