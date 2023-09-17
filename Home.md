----WORK IN PROGRESS----DO NOT USE-----

# Furiffication: How to do it

These pages will tell you how to furrify your FO4 load order. There are three levels of complexity, but be warned that even the simplest requires you to have and use both FO4Edit and Creation Kit. So get those first and make sure they are running correctly.

Oh, and you have to have a working installation of Furry Fallout (FFO) too, of course.

## Level 1: I want furries! I want them now!

Okay, you just want to furrify your load order. Here's how. 

1. Start up FO4Edit. Select your entire load order up to and including FurryFallout, and FurryFalloutDLC if you have the DLCs. These should be the last non-furry plugins in your load order. If not you probably did something wrong and should review the FFO installation notes.

2. Right-click in the left pane and select "Apply Script...". Pick FFO_Furrifier and let it run. Exit saving the FFOPatch.esp that it created.

3. Launch the Creation Kit. Load "FFOPatch.esp". Select "Actors" in the left pane of the Object Window. Select all NPCs. Click Ctrl-F4 (yes, really). It will ask, "Export face gen data for all selected NPCs?" Tell it yes, it should do what you asked it to do. Wait--it will take a while.

4. If you use Mod Organizer, I'm assuming you know what you're doing. You probably want to run both xEdit and CK through MO, and you'll have to check that the generated files were put somewhere useful.

5. If you use Vortex everything happens in the game folder, which is fine unless you're switching between furry and non-furry profiles. And why would you do that?

That's it!

* You can speed the process up by installing [F4 Creation Kit Fixes](https://www.nexusmods.com/fallout4/mods/51165?tab=description). If it crashes along the way, note where it left off and start it again from there.

* Creation Kit Fixes will also give you a "Show only active (*) forms" checkbox. Clicking this will eliminate a bunch of non-furry actors.

## Level 2: I want furries, but not your furries! Waaah!

Yeah, ok, I got you. It's a little more work but not much, depending on exactly what you want to do. You need to edit a few easy parts of the script before running it. 

FFO_Furrifier.pas in the text editor of your choice and change the following.

`patchFileName := 'FFOPatch.esp' `

If you want to change the name of the generated patch file, edit the string between the quote marks.

`USE_SELECTION = FALSE;`

By default, the script will furrify your whole load order. If you want to just furrify selected NPCs, change FALSE to TRUE.

FO4 got really lazy when it came to generic NPCs--settlers, raiders, and so forth. You get about 5 faces and that's it. When furrifying your entire load order this script will generate extra NPC faces and put them in the lists so you have more variety. It won't do that if you're just furrifying selected NPCs.

`TARGET_RACE = ''; `

By default, semi-random races will be chosen for the NPCs. If you want them all to be a certain race, put the race name between quotes. The race name is the internal editor ID of the races, which you can find by scrolling down a bit. Note that case matters.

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

This next long section defines the furry races that NPCs will turn into. By default, non-combatants (settlers, city people, Institute) are more likely to be prey animals and fighters, good or bad, are more likely to be predators or horses. But you can change that.

The line above says that tigers and horses have an equal chance of being Minutemen; foxes are half as likely, and hyenas are half as likely as foxes. You don't have to make sure the numbers add up to 100, but if this is too confusing just make sure they do and you can treat them as percentages.

The two slashes starting the last line mean that it will be ignored. Take the two slashes out and some of the Minutemen will stay human. If you want all the Minutemen to be human (or any other race) set all the other numbers to 0 or take their lines out entirely. There are classes for all the major factions--Railroad, Brotherhood of Steel, raiders of different types, and so forth. 

There are also classes to keep related NPCs together--Piper and Nat, the Cabots, and Deacon's different instances. For consistency the rest of the companions have classes as well. By default there's a companion of each race.

    SetClassProb(CLASS_GHOUL, 'FFOSnekdogRace', 100);

By default, Ghouls (not Feral Ghouls, the regular friendly type) are turned into Nightstalkers (snekdogs). If you want them to be a different race, as with any other class, replace 'FFOSnekdogRace' with the other race name, or set it to 0 or take out the line to leave ghouls as they are.

All ghouls have to be turned into one furry race because of headgear.

    AssignNPCRace('MamaMurphy', 'FFOLionRace'); // Her hat is tailored to the lioness head
    AssignNPCRace('DLC04Mason', 'FFOHorseRace'); // I just like him this way

Individual NPCs can be assigned races. Add as many lines here as you like. You need the NPC's editor ID, not the name you see in the game. 

## Level 3: But what about myyyy furries? I have furries too!

If you made a furry race and want to include it in Furry Fallout, your furries can play too. You just have to provide a little information, is all. Keep scrolling down the script.

    SkinLayerTranslation('Blaze Narrow', TL_MUZZLE);
    SkinLayerTranslation('Blaze Wide', TL_MUZZLE);
    SkinLayerTranslation('Cap', TL_FOREHEAD);

Skin tint layers have names which indicate how they're used. These lines tell the furrifier how they are used. Horses, for example can have wide or narrow blazes on their noses so both those options translate to the MUZZLE option in the furrifier. 

The furrifier will pick 0 or 1 option for each layer, so only one MUZZLE option, one MASK option, and so forth. All layers except the skin tint are usually set up with the first color being no color so you can turn the option off in character customization, so the furrifier won't pick the first option if it's trying to set a color.

    raceInfo[RacenameIndex('FFOHorseRace'), MALE].tintProbability[TL_MUZZLE] := 60;
    raceInfo[RacenameIndex('FFOHorseRace'), FEMALE].tintProbability[TL_MUZZLE] := 60;

Not all NPCs need all the tint layers. Not all horses have blazes. So you can set the probability for each tint layer. Here, 60% of male and female horses will have blazes. (MALECHILD and FEMALECHILD are also options if you provide child races.)

By default everything is set to 100% so if you don't tailor the probabilities NPCs will get every layer.

    AddChildRace('FFOCheetahRace', 'FFOCheetahChildRace');

If you provided children, you have to tell the furrifier which adult race the children go with.

Headparts are chosen randomly, one of each type.

