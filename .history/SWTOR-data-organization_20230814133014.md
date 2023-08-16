# How things work.

This is just an overview of the state of SWTOR "slicing" 😛, so that you might get the general idea.

- [How things work.](#how-things-work)
  - [Extracting the game's assets.](#extracting-the-games-assets)
  - [What's easy to do, what's harder?](#whats-easy-to-do-whats-harder)
      - [Recreating Player Characters is automated and super-easy.](#recreating-player-characters-is-automated-and-super-easy)
      - [Rigging and animating is super-easy, too… but there are issues.](#rigging-and-animating-is-super-easy-too-but-there-are-issues)
      - [Weapons and the like mean doing manual work to locate stuff.](#weapons-and-the-like-mean-doing-manual-work-to-locate-stuff)
      - [Recreating game locations is automated and easy, if imperfect.](#recreating-game-locations-is-automated-and-easy-if-imperfect)
  - [Accesing the game's information on how to use the assets.](#accesing-the-games-information-on-how-to-use-the-assets)
    - [Directly accessible, human-readable data.](#directly-accessible-human-readable-data)
    - [Not-human-readable binary data files that require online tools to be usable.](#not-human-readable-binary-data-files-that-require-online-tools-to-be-usable)
    - [A middle ground, in progress.](#a-middle-ground-in-progress)


## Extracting the game's assets.

Out of a SWTOR game's installation, we can extract and read the assets and information necessary to our "slicing" endeavors (reusing the game's 2D and 3D assets for fan art purposes, modding them back into the game or just telling the game to substitute some with some other ones, theorycrafting research…). **We won't be able to do everything *locally* (solely through tools installed on our computers), though: we'll have to use online ones, too**.

## What's easy to do, what's harder?

#### Recreating Player Characters is automated and super-easy.

We just use **TORCommunity.com's Character Designer** (which imitates both SWTOR's Character Creator and Outfitter) to visually build our characters' looks and armor gear, export that as a .zipped folder, and process it with the relevant Blender add-on. **Single click auto-assembling and texturing!**

#### Rigging and animating is super-easy, too… but there are issues.

Applying the game's animating skeletons to game characters is literally a matter of importing the skeleton object, parenting the character's objects to it, you are done.

Applying the game's animations to those skeletons? Select the skeleton, import the animation. That's it.

Caveats:

* The biggest one is that SWTOR 64 bit (Game Update 7.2.1 onwards) broke the importing of skeletons and animations. BUT! One can still use the ones from older SWTOR asset extractions (we keep a downloadable copy of the game files to be able to extract those).

* Physics-based skeleton bones aren't included in those skeleton files, so, things like lekku, capes, long hair, flaps, etc. have to be done manually. Knowing a little about Blender's rigging ways makes it easy-ish, even easy to recycle between models. One can go more advanced and apply some physics to them by using Blender's tools and/or some quite nice free add-ons that are around.

* There are some imperfections in our processes process that lead so some noticeable distortion when applying animations (that one could do to not animate but just find interesting poses), specially to Body Type 1 characters. Stuff like necks becoming this bit too elongated and such. Easily correctable in static poses but a nuisance in animations.

* There is a whole category of animations that don't work and result in bodies becoming a horror movie puddle of flesh: additive animations (that are supposed to work on top of other ones). Luckily, the rest are more than enough stuff to have fun with.

#### Weapons and the like mean doing manual work to locate stuff.

We have almost nothing automated there. It doesn't help that many weapons use SWTOR's FX system to animate bits of them, which is quite difficult to handle. This means that we have to look for information in **Jedipedia's Search** and **File Reader** to locate the requisite objects and materials. Luckily, the models are most often just two or three objects stuck together.

Their texturing is automated to some extent: most of those models use basic materials that one of our Blender add-ons can auto-locate and apply.

#### Recreating game locations is automated and easy, if imperfect.

We choose a location from the ones listed in **Jedipedia's World Viewer**, copy-paste its identifier, and search it in **Jedipedia's File Reader** to get the relevant Area data files. Once exported as zipped .json files (single "room" ones or just the whole area), we process them with another Blender add-on.

The results are around 90%-95% accurate. The issue here is that many objects' position and orientation depend on those of other objects, and we aren't able to cover all types (FX-driven ones, specially). In practice, this means that some minor furniture elements might appear in the wrong place, size, and orientation, or not appear at all.

Terrain patches are most definitely a work in progress: a Windows executable to process them and save them as .obj files, no UVs yet, seaming issues…

Also, auto-texturing (with a different add-on) is imperfect, too, as there are many types of material shaders we haven't recreated yet. Let's say we are 75%-80% there for mostly big architectural and landscape stuff, 95%-100% for spaceship interiors.

Finally, we end up with too many Blender "empties" (invisible utility objects for setting transformation hierarchies, also known as "nulls", "dummies", etc. in other 3D and 2D apps). And importing whole planets, which is something everyone does *just because* 😁, can drive Blender to its knees (there are strategies and importing options to avoid that).

In general, it is good enough for now and there is margin for making it better, but it'll take its time.


## Accesing the game's information on how to use the assets.

Mainly, **we have two kinds of game information elements**: directly human-readable files, and binary files that require online tools to be understood. 

### Directly accessible, human-readable data.

It's in the form of **.xml files spread through the directories of the extracted game assets**. We can just use Notepad or any other text editor to open those files and read what they say: objects' IDs, their meshes' filepaths, material definition IDs that lead to material type information, texturemaps' filepaths, etc.  

Using those is the most basic way to find what assets to use to assemble characters and their armor, if rather laborious (for every model involved, we have to read the info in one file, that leads us to other file, that leads us to yet another file, etc.). Also, it is the easiest to automate by locally installed tools such as **Blender add-ons** and scripts, small apps, etc., as those can read ("parse") that information and do all that file jumping and reading for us.

**Sadly, the information they provide is incomplete:**

* **They don't include an in-game name-to-model-and-material-IDs table we can read** (say, from "Canderous Ordo's Pants" to "leg_pant_[bt]_archetype.gr2" object and "leg_pant_light_ge_mtx46ordo01_u_v01.mat" material files), **which is just crucial**.

* The information about an identified game model (say, a piece of armor which we know the ModelID of) will list all the "attachment" objects (shoulderpads, pouches, spiky thingies, capes and flaps, etc.) that are compatible with its main object, but not which ones to use for a specific in-game variation.

* The situation is a little better regarding which materials definition files are we meant to use, but still it is incomplete in important ways: they list all the base texturemaps and shader settings to use, but any non-fixed data (say, skin and eyes color, a default armor piece's dyes, a character's complexion texturemap, etc) isn't there. For non-animated models it is usually enough, but for characters and armor it most definitely isn't.
  
* And so on and so forth.

### Not-human-readable binary data files that require online tools to be usable.

**They hold the whole game's data! The most fundamental of it all is the relationship between in-game names and internal IDs**. Without them, things are just *very painful* to do, through trial and error. For example, importing our Player Characters in an exact manner would require eyeballing many of their features: which head model, which complexion, which skin color…

* **Some of those tools depend on those sites' internal databases**, built out of that data: from their **search tools** to look for things by in-game names, to **TORC's Character Designer** and both TORC and Jedipedia's **3D Model Viewers**.

* **Others can work directly with the game's files without needing a previous asset extraction, and even directly export individual assets** (an object, a texture, a sound…), but still we have to use their online webpages to do their processing. The most important one is **Jedipedia's File Reader**.

### A middle ground, in progress.

**One of our tools lets us export part of that binary data in human-readable formats (.json and/or .xml files)** to keep around and maybe automate its processing. The results are rather bulky, though, which makes distribution hard (in some cases, Blender add-ons would balloon in size to the hundreds of MBs.). Also, they would require constant regeneration to keep pace with the game's updates.

**The new 64 bit version of SWTOR made things even more difficult, as it broke that exporter tool, so, we are restricted to stuff previous to Game Update 7.2.1.**

Still, we are using a little of that in some tools such as the SWTOR Area Assembler Add-on, and we are looking at other possible uses.

