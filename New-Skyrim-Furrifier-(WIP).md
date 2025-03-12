I'm planning a new scheme for furrifying Skyrim. My idea is to follow the FO4 furrifier's method and allow any furry race to be assigned to any vanilla race, including races that aren't mine. This is a WIP--right now I'm just collecting notes on how I plan it to work.

# General Scheme

* The furrifier is an xEdit script designed to be run against your entire load order.

* There will be one file where you can make any changes you like to the furrifier's behavior, including providing whatever information is needed to enable a new furry race.

# Races

* Any vanilla race can be assigned to any furry race. The furry race has to be in the load order. This will cost a load order slot. Tradeoffs.

* There will be two pseudo-races: ReachmenRace and SkaalRace. They can be assigned a furry race like any other. NPCs will be assigned to them automatically. 

* The ElderRace can be assigned like any other race. Generally, elders are Nords so that's the best default.

* Specific NPCs can be assigned specific races. Some NPCs with Imperial names are given the Nord race, so you can fix that if you want. A few Elders are not Nords, so you can change their race assignments.

* Races are furrified by having the visual aspects of the furry race copied to the vanilla race: Head parts, tints, etc. Stats and perks are NOT changed.

* The isBeastRace keyword is assigned to the furrified race, if defined on the furry race.

# Headparts

* Headparts define the races they are enabled for through formlists. When a race is furrified, the vanilla race is REMOVED from every headpart formlist it is on and is ADDED to any headpart formlist the furry race is on. That way a Nord's human eyes are no longer valid for Lykaios Nords, but a Lykaios's furry eyes are valid.

* Headparts may be furrified by defining a direct equivalent: Human amber eye => Lykaios brown eye. The vanilla headpart can map to multiple furry headparts.

* Headparts may also be furrified through label matching (this is primarily for hair). Each vanilla hair has a set of labels defining the characteristics of the hair. NPCs also get a set of labels characterizing the NPC. New furry hair can be assigned a matching set of labels. The furrifier will find the furry head part with the best match to the NPC and the NPC's current hair. Currently defined labels are listed below. Some labels are incompatible with others, e.g. you can't be MILITARY and also MESSY. One of the two will be chosen over the other, if both are defined.

# NPCs

* NPCs keep their race unless explicitly changed. Their headparts and tints are changed to those of the furry race. 

* Headparts and tints are reassigned pseudo-randomly, when there are choices. The assignment is done by hashing the editor ID and using the result as the "random" number. This way the furrifier gives the same appearance every time it's run (as long as the number of choices doesn't change). It also gives the same results when a single NPC has multiple NPC records (usually for when the NPC dies).

* When an NPC has multiple records, there's a way to tell the furrifier. This is done for vanilla records in the furrifier, but it can be extended to NPCs from mods.

* Tints are chosen randomly. Each tint layer defines a set of tint colors for that layer. If the first color has an alpha value of 0, that tint layer is treated as optional; otherwise it's required. The furrifier will select a color for every required layer and up to 3 optional layers. (Limited to keep NPCs from being too fancy.)

* Most tint layers can only be defined once ("Skin Tone", "Cheek Color"). A few can have multiple definitions ("Paint", "Dirt", "". The "" layer name is used for special layers that should not be generally assigned, such as Blackblood tattoos). For these layers, chargen provides a slider to choose which one you want. When a race provides more face tint layers than Skyrim allows for, some can be added as "Dirt" layers just so the user can access them. The furrifier allows these layers to be defined as tint layers so they can be used in furrification.

# Armor

Furry races do not use the "RNAM - Armor Race" mechanism.

# Headpart labels

BOLD
BRAIDS
BUZZ
DREADS
ELABORATE
FEATHERS
FUNKY
LONG
MANE
MATURE
MESSY
MILITARY
MOHAWK
NEAT
NOBLE
SHORT
TIEDBACK
YOUNG
