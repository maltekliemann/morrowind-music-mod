# Morrowind Music Mod

Morrowind Music Mod is a low-tech approach to enabling location- and weather-based music in Morrowind. This was written more than 20 years ago and last tested 2015 with the original Morrowind. Made specifically to play a selection of the music of Daggerfall in Morrowind.

The cool thing about this mod is that you're getting a curated selection of tracks from Daggerfall to play (see below). If you're looking to do something similar with other tracks, consider using [OpenMW](https://openmw.org/) with [DynamicMusic](https://github.com/eMOElein/DynamicMusic) instead of building on our solution.

## Install

MMM requires Tribunal and Bloodmoon.

1. In "Data Files/Music" rename the folders "Battle" and "Explore" to "Battle-old" and "Explore-old". 
2. Create a folder called "daggerfall" in "Data Files/Music" 
3. Download the complete Elder Scrolls II: Daggerfall soundtrack from UESP (http://www.uesp.net): http://images.uesp.net/d/df/Dfmusics2.zip
4. Extract the files in the folder "Data Files/Music/daggerfall"
5. Convert all MIDI files to WAV files using a synthesizer such as Timidity++ for Windows (if you want to go the extra mile, remove the trailing upbeat from tracks like folk2)
6. Install the Morrowind Code Patch (see http://www.nexusmods.com/morrowind/, for instance) and run it with the "Streammusic / master volume fix" option
7. Copy the dfm2015.esp into the "Data Files" folder
8. Run Morrowind with dfm2015.esp loaded

## Uninstall

1. Rename "Battle-old" and "Explore-old" to "Battle" and "Explore".
2. Delete the folder "daggerfall" and the dfm2015.esp
3. Uninstall the Morrowind Code Patch if you like

## Known Issues

The mod uses scripts on the door to the Odjange cave and some doors in the Palace in Mournhold to avoid the "Scripted doors break cellchanged function" bug, see http://www.uesp.net/wiki/Morrowind:Engine_bugs. This might cause collisions with other mods, although this is unlikely.

## Track Choices

The mod check on every frame what location you are in and what the weather is and sets a global `state` which determines which track plays:

```
if ( getpccell "Ald-ruhn, Cienne Sintieve: Alchemist" )
    set state to 13
  return
elseif ( getpccell "Balmora, Nalcarya of White Haven: Fine Alchemist" )
    set state to 13
  return
elseif ( getpccell "Vivec, Andilu Drothan: Alchemist" )
    set state to 13
  return
elseif ( getpccell "Vivec, Aurane Frernis: Apothecary" )
    set state to 13
  return
elseif ( getpccell "Vivec, Hlaalu Alchemist" )
    set state to 13
  return
  // etc. etc.
```

The location/state/track map is this:

```
location/weather				state	files
tavern							1		tavern, fm_sqr_2
shop							2		g_shop
bookseller						3		folk2
mages guild						4		gmage3, magic_2
clothier						5		folk1
gouvenor's hall, vivec's palace	6		gpalac
redoran							7		06
temple 							8		fm_swim, 21
telvanni						9		18
imperial fort, ghostgate		11		15
general interior				12		16, 23
alchemist						13		folk3
dwemer							14		01, 05, d3
ancestral tomb					15		d2, d6, d7
daedra							16		dungeon, d5, d10
cave, canals					17		dungeon5, dungeon7, d4, d7
hlaalu							18		FSNEAK2
chapels							19		fneut, fgood
imperial fort 					20		GDAY_D
morag tong						21		sneaking2
dunmer							22		02, 12
ebonheart						23		17
dagoth ur						24		09, 30
wolverine hall					25		GDAY_D
vivec							27		20, 22
puzzle canal, canal works		28		16
mournhold						29		03
nord							0		29
lake fjalding					-1		swimming

clear(#0)						30		sunnyday, fm_swim, swimming
cloudy(#1)						31		gsunny2, snowing
foggy(#2)						32		gruins
overcast(#3)					33		08, overcast
ruin(#4)						34		raining, fsnow_b
thunder(#5)						35		raining, fsnow_b
ash(#6)							36		gcurse
blight(#7)						37		gbad
snow(#8)						38		???
blizzard(#9)					39		???
```
