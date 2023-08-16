Out of a SWTOR game's installation, we can extract and read the assets and information necessary to our "slicing" endeavors (reusing the game's 2D and 3D assets for fan art purposes, modding them back into the game or just telling the game to substitute some with some other ones, theorycrafting research…).

Mainly, we have two routes for that: directly human-readable files, and binary files that require online tools to be understood. 

* **Directly accessible, human-readable(ish) data, in the form of .xml files** spread through the directories of a game assets extraction. We can just use Notepad or any other text editor to open those files and read what they say: objects' IDs, their meshes' filepaths, material definition IDs that lead to material type information, their texturemaps' filepaths, etc.  
  
  Using those was the simplest way to find what assets to use to assemble characters and their armor, if rather laborious (we have to read the info in one file, that leads us to other file, that leads us to yet another file, etc.). Also, it is the simplest means to automate things through Blender add-ons, as they can read ("parse") that information and do all that file jumping and reading for us.

  **Sadly, the information they provide is incomplete:**

  * They don't include an in-game name-to-model-and-material-IDs table we can read, which is just too crucial.

  * The information about an identified game model (say, a piece of armor of which we know the ModelID) will list all the "attachment" objects (shoulderpads, pouches, spiky thingies, capes and flaps, etc.) that can be added to its main object, but not which ones to use for a specific in-game variation.
  
  * The situation is a little better regarding which materials definition files are we meant to use, but still it is incomplete in important ways: they list all the base texturemaps and shader settings to use, but any non-fixed data (say, skin and eyes color, a default armor piece's dyes, a character's complexion texturemap, etc) isn't there. For non-animated models it is usually enough, but for characters and armor it most definitely isn't.
  
  * And so on and so forth.

* **Not-human-readable binary data files that require tools to make them usable**, such as the ones in **jedipedia.net** and **TORCommunity.com**.

  **They hold the whole game's data! Without them, things are just *very painful* to do, through trial and error**. For example, importing our Player Characters in an exact manner would require eyeballing many of their features: which head model, which complexion, which skin color…
  
  * **Some of those tools depend on those sites' internal databases**, built out of that data.
  
  * **Others can work directly with the game's files in an *as is* basis** (without needing a previous asset extraction), **and even directly export individual assets** (an object, a texture, a sound…), but still we have to use those online webpages.
  
  , with different degrees of complexity: from simple name-to-ID information to the absolute, most abtruse nitty-gritty.
  
  **Also, the access to such data makes tools like TORC's Character Designer and both TORC and Jedipedia's 3D Model Viewers possible.**
  
  * **The most fundamental of it all is the relationship between in-game names and their internal IDs**. Those websites have organized all that data into searchable databases that let us, say, search for a piece or armor or a companion's name and get out of that 