# Overview of the extraction process (WIP)

There are basically three methods to get the game's 3D objects you are interested in:

1. Searching for the parts you are interested in in websites such as [Jedipedia.net](https://swtor.jedipedia.net/) or [TorCommunity.com](https://torcommunity.com/)'s databases, annotating the models and materials' references, and then locating and extracting them with EasyMYP and, if needed, converting them to common 3D and 2D formats through Noesis. Or even just browsing around the results of an extraction with Noesis' model viewer to see what looks cool.

    The advantage is that, once you know your way around that, this is probably the most efficient way to build your player characters and their gear. 

2. Using ripping tools like Ninja Ripper to take a "3D snapshot" of all the assets present in a given scene of the game while it's running (such as, for example, the ones showing up while you are at the Characters Selection screen), then loading the resulting files into a 3D app to isolate the parts you are interested in.

    The advantage of this method is that you don't need to know anything about the game's naming and organization conventions: everything in the scene is thrown inside a folder. The relative disadvantage is that, obviously, you can't capture the armor gear your character doesn't own yet, or environmental stuff from places you don't have access to yet.

    What this method won't do is save you from having to deal with the "non-standard" way Bioware deals with texture map files: things like storing glow and opacity maps inside normal maps (we'll explain those later: it's not an obstacle, just a bother, fairly easy to deal with). It won't get you the character posed the way you see it in the game when you capture it, either: it'll appear in a neutral "A-Pose" (like a "T-Pose" but with the arms lowered at an angle). And the scene's objects and textures will have a simple numbered name scheme, so any further tidying up will be rather tedious.

    Interestingly enough, Ninja Ripper can rip 3D models from web browsers, too, and there are a few websites with 3D visors for SWTOR objects such as creatures, bosses, armor, weapons…

3. Looking for preassembled models posted in sites such as deviantart.com or Steam's forums. They usually are in XNALara format, a popular game characters posing and staging app, which might suffice for producing the artwork you need. There is an excellent importer/exporter for 3D apps like Blender if one wants to go beyond that. There are also Garry's Mod, Valve's Source Filmmaker and other apps.

All of these methods are useful. The first one is the most flexible and the one we are going to focus on most, as knowing what is what and where it is allows you to experiment. Say, use a body type 3's skin relief map (its normal map) on a body type 1 model to make them shredded 😀 , combine or edit hair styles, use armor sets that you don't own yet, etc.
