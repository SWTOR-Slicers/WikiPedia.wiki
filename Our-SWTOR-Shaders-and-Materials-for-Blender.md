To recreate SWTOR's materials, we have at this moment three sets of Blender Shaders. They are:

* The older, now "Legacy" SWTOR Shaders:

  Those are the first ones DarthAtroxa crafted and released as an add-on. Their characteristics are:
  * **They are Diffuse/Glossy or Principled Shaders-based, thus allowing for Blender's standard Texture Baking methods**.
  * That and other things make them not quite fully faithful to the game's shading ways and, so, to its look, though.
  * They are conventional Nodegroups, with texturemaps connecting to them, and with immediately accessible innards. That makes them fairly easily modifiable, either by altering their inputs (say, interposing other nodes between the texturemap nodes and the Shader's inputs) or by altering the Shaders themselves (although that requires being conscious about doing changes in Nodegroups being used by several Materials vs. creating specific duplicates).
  * Applying them manually is a little prone to error: they are created by the relevant Add-on as Materials templates of sorts, which we have to duplicate and rename to apply them to the game's objects. It is easy to forget to do the duplicating and accidentally modify and apply the template or some other object's material, instead.
    **The template Materials and the Shaders are created and added to a project the moment a SWTOR object is imported into Blender**.

* The current, modern SWTOR Shaders:

  Here, DarthAtroxa followed SWTOR's original shader code more closely, and also added some aesthetic judgements in order to match the game's look.
  * They reproduce the Glossiness from first principles instead of taking advantage of Glossy or Principled shaders, "pasting" it on top of the Diffuse. That **makes baking textures difficult**, as explained in our [Baking Guide](https://github.com/SWTOR-Slicers/WikiPedia/wiki/Baking-the-models-to-export-them-to-other-apps).
  * On the other hand, they are far more faithful to the game's looks (amongst other things, they are able to use DirectionMaps for hair, fur and certain metallic objects).
  * The Shaders' Nodegroups present a more compact and comprehensible user interface, driven by the Add-on, which is easier on the novice.

* A "dumb", customizable version of the modern SWTOR Shaders