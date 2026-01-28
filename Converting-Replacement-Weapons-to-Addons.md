# For weapon replacement mods found on gta5-mods.com This process is MUCH more time consuming.
# REQUIREMENTS:
- OpenIV
- This app - https://github.com/rubbertoe98/vWeaponsToolkit
- A premade addon weapon
- A replacement weapon


## Converting the weapon
First off, you'd need to download the app mentioned above and the weapon you'd like to convert. Once you have downloaded both, you will need to run your weapons files and components through vWeaponsToolkit. It is fairly simple to understand and there is even a 'tutorial' video on the github.
Now that your weapon has been converted, you'll see that it's in a weird format. That's because it's formatted to be an addon weapon for fivem. The next step is to rename all of the weapon files that vWeaponsToolkit made. Lets say you were using a carbine rifle- change the part where it says carbine and change them to whatever you want the name of your weapon to be. Make sure it is CONSISTENT. (For some components it gets a bit trickier and I haven't really experimented with yet, such as the name of a suppressor.)

## Preparing your dlcpack
To get a properly formatted DLCPACK and have the proper .metas you'll need to install a premade addon weapon. It does not matter what one. Install the folder containing dlc.rpf through mods/update/x64/dlcpacks
Once it's in there, you're going to need to edit some files.

## Editing .metas and converting the premade dlcpack into your own.
The first step is going to dlc.rpf/x64/models and deleting all of the models and textures in there and replacing them with your own. 
Then dlc.rpf/common/data and drop in the .metas that vWeaponsToolkit made for you. Some of those .metas will need to go in the /ai folder.
Then you need to edit every single .meta in the dlc.rpf. This part is what makes this so time consuming. You'll need to make sure that every mention of a gun actually points to your gun/models. Once you get an idea of what you're dealing with it goes faster, though.

## Editing .metas CONTINUED
Like I said, it'll go faster once you know what you're dealing with. For example if you chose the carbine rifle as your base model for your conversion, you'll know that you have to replace almost every mention of the carbine rifle with the *consistent* name of your new model. You'll also have to change mentions of the weapon you installed as a template for your dlcpack, so any mentions of that will need to be replaced with the name of your new gun. I'm pretty sure the only thing I didn't change was what ammo type is picked up and the <audio/> entry in weapons.meta.

## The last steps are ensuring your dlcpack is named correctly. Rename the folder to whatever you want it to be, and then enter dlc.rpf and edit content.xml and setup2.xml to match names.
From there you just need to install to mods/update/update.rpf/common/data/dlcpacks.xml