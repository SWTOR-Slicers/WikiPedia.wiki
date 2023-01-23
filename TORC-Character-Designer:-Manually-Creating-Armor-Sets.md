<h4 align="center">This Guide is still under development but is considered to be in a useable state.
<br>
Incomplete sections are marked with an exlimation mark (!) before their importance level.

***


This guide has been created as a short term solution to the ongoing outage with the Character Designer as a result of TORCommunity's recent system issues. This is by no means a perfect solution to creating armored characters for importing into Blender, but it is currently the most user friendly available.



***

### Tools Required:
* Access to [TORCommunity](https://torcommunity.com/)
* A text editor capable of reading .json files (Notepad++ is recommended, but Notepad is acceptable).

### Assumptions:
* You are familiar with searching for gear on TORCommunity.
* You are familiar with importing existing characters into the Character Designer on TORCommunity.
* You have already created a custom character in the Character Designer on TORCommunity.

***
# Getting Started

The very first thing you'll need to do to start this guide, is download a Default Template to modify. This Template .json file is configured to import a BTN Male Character in full Havoc Squad Armor into the Character Designer. The armor used in the template isn't important, however it was chosen for the very specific reason of filling all seven gear slots. It is also an easy to recognize armor, making it quick to identify if your modifications have failed upon importing.

# Understanding The Template, and IMPORT_THIS.json Files

Once you have downloaded the file, open it up in a your preferred text editor and have a quick skim trough the first few sections. Without going into great detail, you should notice the following:
* The first section details basic information, such as class, gender, race, and customization options.
* The second section contains information on `faceGear`, or in simple terms, the Helmet your character wears.
* Ongoing sections are used for the remaining pieces of armor worn by the character (`chestGear`, `bracerGear`, etc).
* The final section contains `GU` (Global Unify) and `Dye` information. In the template Global Unify is configured to `true`, so it is enabled.

# Modifying the Template for YOUR Character Customizations

With some careful consideration you will be able to overwrite the default species, and customization options in this template with your own. All that entails is replacing everything from Lines 2 to 15 (From `tClass` to `corruptionLvl`) with data from an `IMPORT_THIS.json` file from your own character, using all the data from the lines `tClass` to `corruptionLvl`. This includes those options.

This is a relatively simple step that involves basic copy and paste skills, although it is worth saving your template here and manually importing the character into the Character Designer. After a few seconds, a character in full Havoc Squad armor should load, and when you remove the helmet by clicking on it's icon, you should see your characters face.

If that worked, congratulations, you did it, and your character is now a proud member of Havoc Squad. We'll fix that egregious conscription of your character by the Republic in the next section. If it didn't work however, redownload the template and try again. If you encounter issues ask on Discord.

# Modifying the Template to Change Armors

Things get a little more time confusing and involved here. The high level overview of it is, as the search function of the Character Designer doesn't currently work, but it loads armors without issue from existing files, we need to update the Template file you've created to trick it into loading what we want.

The only part of each gear piece you'll need to concern yourself with is the `ippPath` lines. These are what the Character Designer reads to import the assets and assemble the character. As not every character uses a Helmet, this Guide is going to skip straight to the Chest piece, but the steps are the same.
