----WORK IN PROGRESS----DO NOT USE-----

# Furiffication: How to do it

These pages will tell you how to furrify your FO4 load order. There are three levels of complexity, but be warned that even the simplest requires you to have and use both FO4Edit and Creation Kit. So get those first and make sure they are running correctly.

Oh, and you have to have a working installation of Furry Fallout (FFO) too, of course.

## Level 1: I want furries! I want them now!

Okay, you just want to furrify your load order. Here's how. 

1. Start up FO4Edit. Select your entire load order up to and including FurryFallout, or FurryFalloutDLC if you have the DLCs. This should be the last non-furry plugin in your load order. If not you probably did something wrong and should review the FFO installation notes.

2. Right-click in the left pane and select "Apply Script...". Pick FFO_Furrifier and let it run. Exit saving the FFOPatch.esp that it created.

3. Launch the Creation Kit. Load "FFOPatch.esp". Select "Actors" in the left pane of the Object Window. Select all NPCs. Click Ctrl-F4 (yes, really). It will ask, "Export face gen data for all selected NPCs?" Tell it yes, it should do what you asked it to do. Wait--it will take a while.

That's it!

* You can speed the process up by installing [F4 Creation Kit Fixes](https://www.nexusmods.com/fallout4/mods/51165?tab=description). If it crashes along the way, note where it left off and start it again from there.

* Creation Kit Fixes will also give you a "Show only active (*) forms" checkbox. Clicking this will eliminate a bunch of non-furry actors.

## Level 2: I want furries, but not your furries! Waaah!

Yeah, ok. It's a little more work but not much, depending on exactly what you want to do. You need to edit a few easy parts of the script before running it. 

FFO_Furrifier.pas in the text editor of your choice and change the following.

`patchFileName := 'FFOPatch.esp' `

If you want to change the name of the generated patch file, edit the string between the quote marks.

`USE_SELECTION = FALSE;`

By default, the script will furrify your whole load order. If you want to just furrify selected NPCs, change FALSE to TRUE.

`TARGET_RACE = ''; `

By default, semi-random races will be chosen for the NPCs. If you want them all to be a certain race, put the race name between quotes. The race name is the internal editor ID of the races, which you can find by scrolling down a bit. Note that case matters.

`GHOUL_RACE = 'FFOSnekdogRace';`

By default, Ghouls (not Feral Ghouls, the regular friendly type) are turned into Nightstalkers. If you want them to be a different race, replace 'FFOSnekdogRace' with the other race name, or replace it with '' to leave them as they are.

Scroll down a bit to see the next section.

	SetClassProb(CLASS_MINUTEMEN, 'FFOLykaiosRace', 30);
	SetClassProb(CLASS_MINUTEMEN, 'FFOFoxRace', 20);
	SetClassProb(CLASS_MINUTEMEN, 'FFOHyenaRace', 10);
	SetClassProb(CLASS_MINUTEMEN, 'FFOLionRace', 30);
	SetClassProb(CLASS_MINUTEMEN, 'FFOTigerRace', 40);
	SetClassProb(CLASS_MINUTEMEN, 'FFOCheetahRace', 20);
	SetClassProb(CLASS_MINUTEMEN, 'FFOHorseRace', 40);
	SetClassProb(CLASS_MINUTEMEN, 'FFODeerRace', 20);
	// SetClassProb(CLASS_BOS, 'FFOHumanRace', 10);
        ... etc ...


This next long section defines the furry races that NPCs will turn into. The line above says that Minutemen have 30 out of X chance of being Lykaios. It's not 30% because it depends on the other races that might be Minutemen. 