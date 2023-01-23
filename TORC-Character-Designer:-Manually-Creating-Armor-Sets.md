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
* You're familiar with searching for gear on TORCommunity.
* You're familiar with importing existing characters into the Character Designer on TORCommunity.

***
# Getting Started

The very first thing you'll need to do to start this guide, is download a Default Template to modify. This Template .json file is configured to import a BTN Male Character in full Havoc Squad Armor into the Character Designer. The armor used in the template isn't important, however it was chosen for the very specific reason of filling all seven gear slots. It is also an easy to recognize armor, making it quick to identify if your modifications have failed upon importing.

Once you have downloaded the file, open it up in a your preferred text editor and have a quick skim trough the first few sections. Without going into great detail, you should notice the following:
* The first section details basic information, such as class, gender, race, and customization options.
* The second section contains information on `faceGear`, or in simple terms, the Helmet your character wears.
* Ongoing sections are used for the remaining pieces of armor worn by the character (`chestGear`, `bracerGear`, etc).
* The final section contains `GU` (Global Unify) and `Dye` information. In the template Global Unify is configured to `true`, so it is enabled.

With some experience you will be able to overwrite the default species, and customization options in this template with your own. All that entails is replacing everything from Lines 2 to 15 with data from an `IMPORT_THIS.json` file from your own character, using all the data from the line above 	`"faceGear": {`

