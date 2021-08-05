For a very long while, Noesis, the popular game assets converter tool, was the only tool many of us had for converting SWTOR's .gr2 3D models (a custom variation of the "granny" format) to more common ones such as .obj.

Nowadays, things have improved dramatically, to the point that we can completely disregard Noesis as a conversion tool. BUT!!! It can still be useful for a few purposes:

* To browse through the folders of our SWTOR assets extraction to locate 3D objects by examining them with its 3D viewer… in their fully textured look (in some cases).

* To convert a SWTOR object's packed texture files (texture files that store in their RGBA channels unrelated information such as opacity, glow, and normals for efficiency sake) to more conventional ones (separate opacity, glow and normal map texture files, etc.).

* And, finally, to batch-convert SWTOR's 3D objects to other formats, although that's not recommended because of some inherent problems (those could be solved by overhauling Noesis' SWTOR script, but it's doubtful it'll be done any soon).

### Noesis.

Noesis is a tool created and supported by videogame programmer and designer [Rich Whitehouse](https://www.richwhitehouse.com). It's meant to be a Swiss Army knife of videogame asset formats conversion and preview, covering images, 3D models, and even animations. It's extensible through both native extension modules and Python scripts.

And there exists a SWTOR models script for it.

The version of Noesis stored in its creator's website lacks the SWTOR script. We host in this Github [**a repository of Noesis**](https://github.com/SWTOR-Slicers/NOESIS) that includes such script.

### Installation.

To download it, we go there, click on the green **`Code`** button and choose the **`Download Zip`** menu option.

|![](https://github.com/SWTOR-Slicers/WikiPedia/blob/main/images/extracting/noesis/noesis_010.png)|
|-

Now, we open the downloaded <NOESIS-Master.zip> file: inside, there is a <NOESIS-Master> folder. **Don't drag'n'drop that to your Desktop yet!** Open it instead and… inside you'll find the NOESIS folder that _actually_ contains the app and its files 😛.

This is, by the way, the actual app: it doesn't require an installation step, so, we can drag this NOESIS folder wherever we want to.

![](https://github.com/SWTOR-Slicers/WikiPedia/blob/main/images/extracting/noesis/noesis_020.png)

To launch the app we double-click the Noesis.exe file. We better do this right now to see if our Windows OS has all the necessary resources to run Noesis: this app depends on a couple of programming libraries that might or might not be in our computers depending 

![](https://github.com/SWTOR-Slicers/WikiPedia/blob/main/images/extracting/noesis/noesis_025.png)