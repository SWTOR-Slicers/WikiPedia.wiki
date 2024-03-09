# State of Play March 2024

## New version and guide of the SWTOR Terrain Extractor command line executable.

For converting SWTOR height maps to terrain objects that our Area Assemblers can read. Check the guide **[here](SWTOR-Terrain-Extractor)**.

## Blender 3.6.7 LTS (Long Time Support) is the preferred version to work with for the time being (you can find it in [this list](https://ftp.nluug.nl/pub/graphics/blender//release/Blender3.6/)). Our tools fail on Blender 3.6.8, 3.6.9 and 4.0.

* On 3.6.8 and 3.6.9, our SWTOR Shaders' controls disappear and the models show up as untextured black (even if the nodegroups and the textures are intact). We are investigating the issue.
* For 4.0 we have a beta that doesn't suffer from that, but it doesn't let us add SWTOR Shaders manually (they don't appear in the Shader Editor's Add menu). Remember that even without the beta **you can install 4.0, though**: each major/minor version of Blender (3.5, 3.6, 4.0, etc.) keeps its own preferences and add-ons completely separate, so, they don't interfere with each other. You can prep SWTOR projects on 3.6 and open them on 4.0.

Please stay on Blender 3.6.7 LTS or not much earlier. If you are coming back to playing with Blender (and with our tools, too) after being even just a few months away, please check your installation and update app (and our add-ons) accordingly: much has changed in just last year.

If you need to stay on Blender versions older than 3.1 for third party add-on compatibility issues, we suggest installing 3.6.7 alongside, anyway (Blender lets us have multiple versions at once without issues), to test things against it, and maybe use it as an interchange version.




## Modding tools don't work yet with SWTOR 64 bits.

We've posted a **[Modding Status Report](https://discord.com/channels/751218867258392696/751219834104315966/1172001159586795602)** in the #modding channel. This is going to take quite long, so, please be patient. If you feel you are competent enough to colaborate on coding (serious callers only :slight_smile:) please signal us so and we'll unlock the channel.


## SWTOR 64 bits and our tools and Blender Add-ons

They are almost but not yet fully compatible with files extracted from SWTOR Game Update 7.2.1 (SWTOR 64 bit) onwards:

* **Slicers GUI is usable: it both extracts and locates game assets in any version of SWTOR. As processing ("locating") character data folders is this bit buggy at the moment, we recommend using the [SWTOR Character Assembler Add-on](https://github.com/SWTOR-Slicers/SWTOR-Character-Assembler) or its equivalent in the [ZG SWTOR Tools Add-on](https://github.com/SWTOR-Slicers/ZG-SWTOR-Tools) for this, instead. The guides have been updated to reflect that**  

* **The .gr2 Importer Addon is almost there: it imports objects and skeletons, and applies materials correctly, but the handling of animations from SWTOR 64 bits is yet to be solved.**  
    
  **It can import older SWTOR 32 bits files, though**. If you need these, you could replace the animation files folder with the one extracted from a SWTOR previous to the Game Update (whose files you can download from **[here](https://drive.google.com/drive/folders/1ZkBNz1cK_IXBxBd4OIYL1jRImnnfHXKW?usp=sharing)**. Only the ones with an "anim" in their names are needed). You'll need to use an **[older version of Slicers GUI, 1.11.1](https://github.com/Tormak9970/Slicers-GUI/releases/tag/v1.11.1)**, to do the extraction, though.