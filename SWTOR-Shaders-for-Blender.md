The latest version of the .gr2 importer add-on for Blender brings a new set of SWTOR-compatible shaders and a different way to build materials for SWTOR objects. They are easier and simpler to handle, although there is a certain lack of tinkerability as a trade-off.

As usual, importing a character exported by TORCommunity's Character Designer or its database's 3D viewer will result in a fully assembled and textured object. Even if we limit ourselves to that, understanding how the new SWTOR shaders work will let us do modifications such as changing the colors and other properties of skin, hair, armor, etc. within and beyond what SWTOR does in a fairly simple and intuitive manner. Also, for the time being, there are a few types of objects that can only be imported, assembled and textured manually, and those are far easier to do with these new shaders.

## Six Shaders.

Just as in previous versions of our SWTOR shaders, we have six types. We are following the game's internal naming conventions. They are:


|Name|Application|Description|
|:-:|:-|-|
|Uber|Non-recolorable single objects|Tipically used in single mesh objects such as weapons, vehicles, furniture, buildings, landscape features, etc.|
|Creature|Non-recolorable single object characters|Typically used in single mesh animated objects such as non-player character humanoids, beasts, robots, etc. It builds upon what the Uber shader provides, adding metal-like reflections, including directionally colored ones such as iridescent fur.|
|Garment|Recolorable armor and dress parts|Typically used in armor gear and dresses to produce multiple variants out of the same objects. It allows for a fixed base color, plus up to two recolorable (dyeable) regions.|
|SkinB|Recolorable skin|Multiple Object Characters' skins|Used for all non-single object Player and Non-Player characters' skins.
|HairC|Recolorable hair|Used for hair, facial hair objects, and generally all other objects applied to a character's head, such as jewelry, cyborg implants, Togruta montrals… (not Twi'lek lekku nor Nautolan tentacles, though: those are part of the head object). |
|Eye|Recolorable eyes||

(SWTOR has many other shaders, but with these as a foundation plus Blender's own features most things are possible, even beyond what the game engine does)

## User interface.