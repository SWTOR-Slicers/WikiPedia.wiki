In this guide we'll show you how to find the materials and texturemaps of SWTOR models such as mountains, buildings, ships, vehicles, etc, and their interiors, their furniture and other props, and weapons, too (even if the latter are a bit of a special case deserving its own guide). They are all stored in our game assets extraction's `resources\art\static` folder.

Those models are characterized by their use of the simplest SWTOR material type, named Uber. Uber only needs three types of texturemap files and a few settings, whose data can very easily be found among our assets extraction files and read with any text editor.

Which makes it the easiest to automate, by the way: we have a couple of add-ons that are able to do that at the click of a button. Still, we'll show you how the process works, because that can help you understand SWTOR's ways, solve any unexpected trouble, and even encourage you to try building your own tools.

### Overview:

The short version of it is:

1. When you import a SWTOR .gr2 object into Blender, it comes with one or several empty materials, as in just groups of polygons in the object that are assigned a material name. Blender fills those materials with a default Principled BSDF Shader, useless to us.

2. Those materials' names happen to match the names of the `.mat` files stored in `resources\art\shaders\materials`. `.mat` files are human-readable `.xml`-type files that one can open with any text editor such as Notepad, where one can find:
    * The type of shader they use: almost always "Uber" for static objects.
    * Some very basic material attributes such as type of transparency if any, double-sidedness, etc.
    * And, most importantly, which texturemaps to use and their filepaths relative to `resources\art\`.

3. Knowing that data, we can delete Blender's default Principled Shader from those materials, add one of our Uber shaders (produced by either the modern or the legacy version of our **SWTOR .gr2 importer add-on**), apply the texturemaps, done!

    …Or use any of the automated **Uber material processing add-ons** we have, because manually solving all of a player character spaceship's hundredsome materials is mindnumbing stuff (we have some unsung heroes in the Slicers server regarding that).

Let's try an example.

### Finding the materials' names in an imported static object:

