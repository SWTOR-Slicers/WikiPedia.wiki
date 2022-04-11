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

## Finding the materials' names in an imported static object:

This is a section of a Copero building, stored in `resources/art/static/area/cop_copero/arch` as a file named `cop_arch_building_01.gr2`. Once imported through any of our .gr2 importer add-ons, we can see that it is composed of two meshes, one with four materials assigned to it, and the other one with a single one. Each one of those materials covers a non-overlapping set of polygons in the mesh they belong to.

![](https://github.com/SWTOR-Slicers/WikiPedia/blob/main/images/uber_mats_010.jpg)

If we check the materials in the Shader editor, we'll notice that Blender, by default, has filled them with a generic Principled BSDF Shader and Material Output Node. That's useless to us, but the names of the materials are very much useful: we are going to search for those names in the assets extraction folder where SWTOR stores their descriptions, in `resources\art\shaders\materials`.

![](https://github.com/SWTOR-Slicers/WikiPedia/blob/main/images/uber_mats_020.png)

### Locating the materials' information:

Let's go for the "cop_arch_building_trims_01" one. The quickest way to do it is through Windows' File Explorer's instant Search. We just copy the material's name in Blender, from any of the fields in which it appears (the materials, then paste it in the search field, add to the name the `.mat` extension (as there might be other files sharing the name, such as texturemaps, which _not always are_ the ones belonging to this material), and there it is!

![](https://github.com/SWTOR-Slicers/WikiPedia/blob/main/images/uber_mats_030.png)

(If for some reason Windows Search doesn't seem to find it or is taking it too much time, maybe out of some indexing hiccup, we can navigate to `resources\art\shaders\materials` and do the search there, or just locate it following the alphabetical order)

Let's open the .mat file with, say, Notepad. This is what we see: a series of opening and closing tags indicating the types of information they enclose, and the information as such. Let's check the most important ones.

![](https://github.com/SWTOR-Slicers/WikiPedia/blob/main/images/uber_mats_040.png)

### What does it all mean:

* **`Derived`** refers to the type of material it is and, so, which Shader to apply. As expected, it is an Uber material and shader. That said, it's not unusual to find in static objects some other materials, such as "EmissiveOnly" for glass-like bits, `AnimatedUV` for animated screens, etc. We'll see about them later on.

* **`AlphaMode`** refers to how the Uber shader should deal with the transparency channel it will find in one of the texturemaps.
  * `None` means that it must disregard that information completely. 
  * `Test` means that it should do a simplistic check for whether the greyscale values in the transparency channel are above or below a threshold (typically of 0.5 grey) and interpret that value as fully transparent or fully opaque.
  * `Blend`, which behaves like the traditional alpha channel of apps such as Photoshop, allowing for semitransparency.
  * There are other values, such as `EmissiveOnly`, `Full`… As we don't have Blender shaders for those types, we'll have to improvise based on Blender's shader building blocks and what the object's looks in the game suggests.

* **`AlphaTestValue`** is the threshold used when meeting an `AlphaMode` of type `Test`. Yes, we can see that, despite this material being of type 'None', `AlphaTestValue` shows 0.5. That's just because it's the game's overall default value: in this particular case, we can disregard it.

* **`IsTwoSided`** refers to the object's polygons being visible from both sides or only one. We don't need to care for this, as Blender, by default, will show their surface and texture from both sides. But knowing about this is interesting, because it can become very useful while creating complex scenes with this kind of objects.

Now comes the truly vital part:

* **`DiffuseMap`**: the diffuse color texture map. This is the first of the material's texturemaps and, as we can see, it's followed by a filepath:

  `\art\static\area\cop_copero\arch\texture\cop_arch_building_trims_01_d`

  These paths in .mat files are incomplete, in the sense that they lack two things:
  * A `resources` preceding it.
  * A `.dds` image file format extension.
  So, the path is:

  `resources\art\static\area\cop_copero\arch\texture\cop_arch_building_trims_01_d.dds`

  (if for some reason we need a lower resolution version of the texturemap, we only have to put a `.tiny` before the extension, giving us `cop_arch_building_trims_01_d.tiny.dds`)

  If we are using the modern version of our Uber Shader, we'll only need to follow these filepaths inside Blender's file browser dialog windows. If we want to keep copies of these texturemap files aside can simply do File Explorer searches for just the filename with its extension and forget about dealing with the folder paths. Save for a very few specific cases, most asset filenames plus extensions are unique.

  So, that was the `DiffuseMap`. Exactly the same applies to:

* **`RotationMap1`**: a file packed with normal map channels plus opacity map and emissiveness map channels. In this case, the file is:

  `resources\art\static\area\cop_copero\arch\texture\cop_arch_building_trims_01_n.dds`

* **`GlossMap`**: a specular color map and a shininess map.

  `resources\art\static\area\cop_copero\arch\texture\cop_arch_building_trims_01_s.dds`

If you want to know more about these types of texturemaps (they don't behave the way a 3D artist expects but the way a game artist would), there's a gross description here: [A look at SWTOR's 3D materials and their texture files](https://github.com/SWTOR-Slicers/WikiPedia/wiki/swtor-materials-and-texture-files).

The rest of the data in the `.mat` file we largely ignore, either because our SWTOR shaders for Blender don't use them or because they have to do with game asset-type practices that don't make much sense in a fully fledged 3D content creation app such as Blender. So, in general, you can disregard them all.

### Applying the information to the material:

With his data, we can proceed to turn the material into a SWTOR Uber-type one!

1. Back to Blender, we start by selecting and deleting the Principled BSDF Shader (we keep the Material Output, though).

2. Assuming we are working with the latest version of the .gr2 importer add-on, we add an Uber Shader by either pressing shift-a or using the `add` menu, and link it to the Material Output node.

  ![](https://github.com/SWTOR-Slicers/WikiPedia/blob/main/images/uber_mats_050.png)

3. Then we use the data we gathered from the .mat file to set the Uber Shader's options.

  ![](https://github.com/SWTOR-Slicers/WikiPedia/blob/main/images/uber_mats_060.png)

   As we see, the Derived menu option is already set to `Uber` (the Shader can be set to other material types, but it would be very rare to ever need to).

   The Shader's default Alpha Mode is `None`, so, it matches what we need. If the .mat data would have told us to use 'Test', choosing that option in the Shader's menu would produce a Alpha Test Value slider so that we would be able to adjust it if needed:

  ![](https://github.com/SWTOR-Slicers/WikiPedia/blob/main/images/uber_mats_070.png)

   It's not necessary in this particular case.

   As for the texturemaps, by clicking on the folder icon we'll be able to select the files that go into each category.

Once we are done, we get the areas of the object covered by this material already showing their proper looks.

![](https://github.com/SWTOR-Slicers/WikiPedia/blob/main/images/uber_mats_080.jpg)

And from there it's lather, rinse, and repeat for each material. Which is a little terrible thing to contemplate. Which is why we have a couple of tools to do it for us.

## Tools of the trade:

So far we have two. They mostly replicate the manual work we just went through, and both of them can work with the most recent version of our shaders and the legacy ones, but there are a couple of differences making each of them suitable to different styles of organization and work.

* [**SWTOR Material Linker**](https://github.com/zedorcic08/swtor_mat_reader_addon): authored by Silver Ranger ([**zedorcic08**](https://github.com/zedorcic08)), this add-on offers a few distinct features:
  * It allows for having the .mat files and texturemaps involved outside the resources folder's organization, and inside our own arbitrary one. What this means is that, once we have collected both the .mat file and the texturemaps, we can move them somewhere else and get rid of the resources folder if it is filling just too much storage space. This add-on doesn't rely on filepaths: only in the filenames. By giving it a starting position in its preferences, it will scan its contents (nested subfolders included) until finding what we need.

  * As it was born before the existence of the .gr2 importer add-on and its SWTOR-like shaders, it still offers a version based entirely on Blender's Principled BSDF Shader. The results won't be identical to the game's look, but it might still be of interest.

  * It can work on selections of objects or on all the objects in the scene, including hidden ones.

  Aside from the usage guide in the add-on's repository, there is this one created by fellow slicer Crunch: [How to use the SWTOR Materials Reader](https://docs.google.com/document/d/1Sy7wc_jpN_Ill36OUCBFyi_MqQJHQxI2baplP3R4GkE/edit#heading=h.i5eu4nhe0zt0).

* [**ZeroGravitas' SWTOR Tools**](https://github.com/ZeroGravitasIndeed/zg_swtor_tools): "yep, that's me, you are probably wondering… 😛". This add-on is meant to group several disparate tools that I find useful to have. One of them is an Uber materials processor.

  * Its main feature is that it's meant to work within the confines of a resources folder, and so, it takes advantage of knowing its structure and using the .mat file's filepath information to get any needed asset directly, without the need to traverse folders and subfolders. That makes it very quick.

  * Other than that, it adds some conveniences, such as a provisional Principled Shader-based glass-like material for the bits of static objects that contain non-Uber materials meant to look like glass; or the ability to collect collision objects so that they are easy to find and delete.

## Hints & Tips:

### Non-Uber materials in static objects.

Even if the major materials in static objects are typically Uber (I believe I've seen BioWare use a Creature material once, as it adds reflectivity maps), there are a few ones that we have no Shaders built for, yet:

* **`EmissiveOnly`**: several ships' cockpit windows are made of them, and are mostly transparent with a bit of tinted opacity in their edges and corners, using just a single Diffuse Map texture file. They are easy to simulate with a few shader nodes.

* **`AnimatedUV`**: those are used for animated screens and holos, using [texture atlases](https://en.wikipedia.org/wiki/Texture_atlas). Solving those involve either timeline animation, geometry nodes, or code, so, I don't think we'll have a generic solution soon unless someone decides to attack the problem.

* **`NoShadeTextFogged`**: I haven't the faintest idea of what it does, past what the name suggests.

* Etc.

The thing is, there are lots of shaders like these (many of them are known from the time of SWTOR's public beta, as back then the shader code was present as readable text). Probably we won't go beyond the basic ones we have already, save for sharing any recipe that works decently and is easy to do, such as an EmissiveOnly glass.

### Double Sided objects.

As mentioned before, Blender, by default, will treat single-sided objects as if they were double-sided, so, we'll see objects such as non-thick walls (say, the internal compartments of a player character ship) having an outer side, even if they aren't meant to.

But there are cases in which it can be extremely useful to have Blender treat single-sided objects as such. For example, if we need to setup a scene inside a player spaceship, seeing things from outside her rooms is terribly difficult because the outer sides of them are being rendered in the viewport. By setting the material to cull their backfaces, we'll be able to see through ceilings but see the floor and move things inside very easily.

For example, this is the Jedi corvette's interior, sans her outer hull. Trying to place characters and other stuff inside would require us to switch to Viewport Shading mode with X-rays toggled on, which wouldn't be that great to look at. That, or put the camera inside and try to move around without constantly pushing ourselves through some wall that blocks our view.

![](https://github.com/SWTOR-Slicers/WikiPedia/blob/main/images/uber_mats_090.jpg)

Well, this is what we'd see by temporarily activating Backface Culling in their materials. Everything single-sided in nature, when showing their back at us, would become invisible, letting us see through where it counts.

![](https://github.com/SWTOR-Slicers/WikiPedia/blob/main/images/uber_mats_100.jpg)

You can find the Backface Culling switch in the Properties Editor > Material Properties tab > Settings section.

![](https://github.com/SWTOR-Slicers/WikiPedia/blob/main/images/uber_mats_110.png)


### Weapons.

Weapons are a bit of a special case. The handling of the materials is just as we've explained here. It's locating the objects what becomes complicated because some of them are determined in SWTOR's FX system. For that, we have a guide: [Locating weapons' assets](https://github.com/SWTOR-Slicers/WikiPedia/wiki/Locating-weapons'-assets).