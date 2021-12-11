# WIP

This is a quick and dirty provisional guide before we add screencaps and more details.

## Where are the game's animations stored?

The animations are stored at `SWTOR Slicers app's Output Folder\resources\anim`. Of the various folders there, it's the one named `\humanoid` where we can find our player characters' animations (and humanoid NPCs'), with subfolders for each body type. The animation files use the `.jba` extensión.

![](https://github.com/SWTOR-Slicers/WikiPedia/blob/main/images/blender_swtor_animations_05.gif)

Of the animations stored there, the ones that don't seem to work at all (do you want to know what Luke et al. would look like if the trash compactor hadn't been stopped? 😅) are the ones prefixed with an "ad_". Everything else works quite OK, although there are a few animations that result in fairly noticeable distortion: elongated necks and limbs.

## How to apply the animations.

So, adding animations to our characters' skeletons is another of those couple-of-clicks-and-done things:

• We select the skeleton of the character we want to animate (or at least make sure it was the very last thing that was selected before deselecting everything). There's no need to switch to Pose Mode: this works in Object Mode, too. And it doesn't matter if we have several characters with skeletons: the animation will go to that selected or last-selected one.

• Then we use the .jba import to import an animation. It'll be assigned to that skeleton.

![](https://github.com/SWTOR-Slicers/WikiPedia/blob/main/images/blender_swtor_animations_10.gif)

And that's it. The fastest and simplest way to see the length of the applied animation is to bring up a Non-Linear Animation editor panel.

Typically, the character will have turned 180º and will be looking away from the camera. There are animations for things like combat where there are files for each fighter: those animations include all their opposite to an fro movements, so, re-enacting fights is effortless.

## Troubleshooting.

For some reason, skeletons that were imported into oldish projects of mine (a year old or so) dissolved into a puddle of flesh when applying animations that worked on newly imported ones. I don't know the reason (maybe a revision in the .gr2 importer Blender add-on, maybe Blender's own updating), but, if that happens to you, try working on the latest versions of Blender and the add-on, and discard the old skeleton object and import a new one.