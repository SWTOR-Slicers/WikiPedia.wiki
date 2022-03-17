The latest version of the .gr2 importer add-on for Blender brings a new set of SWTOR-compatible shaders and a different way to build materials for SWTOR objects. They are easier and simpler to handle, although there is a certain lack of tinkerability as a trade-off.

As usual, importing a character exported by TORCommunity's Character Designer or its database's 3D viewer will result in a fully assembled and textured object. Even if we limit ourselves to that, understanding how the new SWTOR shaders work will let us do modifications such as changing the colors and other properties of skin, hair, armor, etc. within and beyond what SWTOR does in a fairly simple and intuitive manner. Also, for the time being, there are a few types of objects that can only be imported, assembled and textured manually, and those are far easier to do with these new shaders.

Six Shaders

Just as in previous versions of our SWTOR shaders, we have six types. We are following the game's internal naming conventions. They are:


|Shader name|Application|Description|
|:-:|:-|-|
|Uber|Non-recolorable single mesh objects|Tipically used in single mesh, rigid surface objects such as weapons, vehicles, furniture, buildings, landscape features, etc.|
|Creature|Non-recolorable single mesh objects|Typically used in single mesh animated assets such as non player character humanoids, beasts, robots, etc. It builds upon what the Uber shader provides, adding metal-like reflections, including directionally colored ones such as iridescent fur.|
|Garment|Recolorable armor||
|SkinB|||
|HairC|||
|Eye|||