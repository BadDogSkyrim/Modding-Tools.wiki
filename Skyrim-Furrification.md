Furry Skyrim Reborn allows you to define how vanilla races are assigned to furry races. You can assign any vanilla race to any furry race--or not, if you want humans in your game. You can define new races, assign NPCs to them by faction, and make them furry. You can play as a human in a furry world or as a furry in a human world.

# Level 0: Furrify your load order

The simplest thing to do is to furrify your entire load order. FSR ships with a default set of furry NPCs but that just covers vanilla Skyrim, the DLCs, and the creation club mods that ship with the game. If you've added more mods with NPCs they will have problems. Their race will have been furrified but their heads and face tints will not.

1. Delete YASNPCPatch.esp or install without it (the FOMOD has that option).
2. Load xEdit. The latest is 4.1.5o--make sure you have that. Load all plugins.
3. Left panel, right-click, "Apply Script". Choose BDFurrySkyrim_Furrifier.
4. You'll get an options box. Accept the defaults and click OK.
5. The script will run and create a new patch file with furry overrides for all NPCs and all associated assets including armor and schlongs. Enable the plugin.
6. Load up the Creation Kit. Select your new patch as the active plugin. If you're not running [Creation Kit Platform Extended](https://www.nexusmods.com/skyrimspecialedition/mods/71371), now is the time to get it.
7. Select "Actors/Actor" in the left pane. Select "Show only active forms".
8. Select all the actors in the right pane. Ctrl-F4. Confirm.
9. The CK will run for quite a while creating unique heads for every NPC. If it crashes, note where it left off and resume from there. 

That's it!

At step 4 you can choose to furrify just certain NPCs. Select those in the left panel before running the script, if you want to do this.

# Level 1: Reassign races

Maybe you don't like the way I assigned races. Maybe you have your own scheme you want to try.

1. Open BDFurrySkyrim_Preferences.pas in the "Edit Scripts" folder of your xEdit installation.
2. Reassign races as you wish. Take out a whole race assignment if you want that race to stay human. Use "subraces" and factions to set groups of NPCs to a particular furry race. See how Winterhold is handled for an example of that. Details are in the file.
3. Furrify your load order as above.

If you like the old race assignments (Bretons as foxes, High Elves as cheetahs, Orcs as lions), the BDFurrySkyrim_Preferences_Legacy.pas file will do that. Rename it to "BDFurrySkyrim_Preferences.pas" and run as above.

# Level 2: Define new races

You may have other races you want to incorporate. Otters, selachii, deer, whatever is out there, or your own race. They get to play too. 

1. Just reference your new race in the preferences file as above. The race will be used as defined. BUT the furrifier may be stupid about how it assigns tint layers, hair, eyes, or scars. If so:
1. Open BDFurrySkyrimUserRaceDefs.pas in the Edit Scripts folder.
2. Add new lines to the "DefineFurryRacesUser" routine. Look at BDFurrySkyrimRaceDefs.pas for examples.
