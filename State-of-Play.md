# State of Play November 2025

## New:

* ## Blender 5.0 breaks our materials. Stay on 4.5 or earlier.
  
  Also, we have seen cases in which our materials' lack of control on the type of transparency on Blender 4.x conflicts with Broadsword's characters modernization: the female PCs use opacity masks in the skin material to detail their eyelashes, which sometimes leads to their heads becoming transparent. It can be solved by bypassing the transparency nodes in the SkinB shader, but that is a nuisance.

  It works in Blender 3.6, though. We are looking at redoing the transparency calculations so that it fully works in 4.2 and 4.5.

---

## General:

* ## Modding is mostly back!!!.

   Fellow slicer @hackbackwards single-handedly ported the File Changer to 64-bit. We don't have all previous possibilities (we can't modify objects's meshes) but what there is is quite usable.


* ## Compatibility with SWTOR animation files (.jba).

  **We are compatible with old SWTOR 32-bit animations from before Game Update 7.2.1** (it doesn't matter whether they are applied to skeletons from a 32-bit or 64-bit asset extraction). **You can grab them [here](https://drive.google.com/drive/folders/1hItkqGGX2ut9FMslTrxQV5GahbHYqT7F)**, already extracted and ready to be used.
  
  (They are an old 32 asset extraction's `resources\anim` folder. Place them somewhere outside your current 'resources' folder to avoid accidental overwriting when updating your usual extracted assets stash with new Game Update stuff)

   **SWTOR 64 bits animations are yet to be solved** (if ever: it's a tough one).
