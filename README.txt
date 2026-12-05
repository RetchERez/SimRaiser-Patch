SIMRAISER v1.2
By Retch

A native ActRaiser (USA) town-planning hack. You place the town while the
Angel patrols and fights. Original action stages remain. No gameplay Lua.

NEW IN v1.2
Completed towns keep filling homes after all four lairs are sealed, even
when leftover growth credits run out. Before sealing, the normal credit
requirement remains. Roads, story holds and population/food caps still apply.

BUILDINGS n/128 shows used native building slots in the existing two-row
Build HUD. /128 stays right-aligned; the label moves left at 10 and 100.
Houses (including empty homes), production and bridges count. Roads, trees,
rocks and the temple do not use these slots. Clear a building to free one.

INSTALL
Apply patch_only/simraiser_v1_2.ips to your own clean unheadered ActRaiser
(USA) ROM, 1,048,576 bytes. CRC32 EAC3358D.
Base SHA-1: E8365852CC20178D42C93CD188A7AE9AF45369D7
Apply to a clean ROM, not over another SimRaiser version.
The patched ROM is 2,097,152 bytes with 32 KiB SRAM. Keep the IPS inside
patch_only/ so your emulator does not automatically apply it twice.

SAVES
Existing v1.0/v1.1 battery saves are compatible. Back up the save, then use
native Progress Log and Continue. If the ROM filename changes, copy/rename
the battery save to match the new ROM basename or use the emulator's save
import option. Do not migrate emulator save states between ROM versions.

CONTROLS
SELECT or the native Build menu: enter/leave Build Mode.
L+R together: backup toggle. D-pad: move the separate cell cursor/camera.
L/R: choose an unlocked tool. A: place. Hold A to paint roads or clear.
B: leave Build Mode. X: acknowledge an unlock notice.
Occupied homes require a short A hold to confirm clearing.
SELECT = BUILD appears during free town play. Native menus/dialogue retain
their normal controls. Building is free; miracles keep native SP costs.

BUILDING AND PEOPLE
Place roads, empty homes, native production buildings, unlocked bridges,
trees and rocks. Green/red previews show valid/blocked footprints. Production
buildings need all four cells of a 2x2 area clear. Roads join other roads and
bridge ends; homes sit beside them. Each temple has its original road loop.
Saved edits to that loop remain yours. Ruins can be rebuilt directly.
Rivers and the temple are protected. Bridges require the native unlock and
a suitable crossing; move along the river until the preview turns green.

New homes start empty. At the hourglass, villagers walk from the temple over
connected roads and fill homes on arrival, with the original growth sound.
Disconnected houses remain empty. Native story holds still stop growth.
Food is optional for ordinary progression, and needed for full population.
Level-3 homes hold eight residents. Existing homes retain their tier until
you clear/rebuild them. The town does not place buildings automatically.

Food-free/full population caps:
Fillmore 698/922; Bloodpool 674/890; Kasandora 708/906;
Aitos 570/754; Marahna 410/538; Northwall 490/650.
These are SimRaiser caps, not original-game maximum-population claims.
Lairs seal at population 10 or more when a temple-connected road reaches
their area. An occupied home beside a lair is not required.

TESTING
All six towns reach their caps in Mesen through twelve actual families each,
then retain population/buildings/roads after native Save/cold Continue and
reentry. Prepared late-game layouts supply the initial conditions; growth,
walking, sound and clocks run normally without ongoing resource/population
injections. This is not six new campaigns from population two.
Counter transitions, food/progression, native menus, action entry, NMI,
Save/Continue and preview timing pass fresh regressions. Details, exact scope
and limitations are in TESTING.txt on GitHub. No zero-bug/perfect-defense claim.

PATCHED ROM IDENTIFICATION
CRC32: 63EF45A9
SHA-256: d48e734b1d5ad8b54dff7bed7ec08859a358d384a4e04fb0c42b79d194ee337b
IPS SHA-256: 6a069ce9923ee0608cf0b33c054698daf069faa7503ec8b7be45ef14d4d35afd

This ZIP contains only the patch and this README. No game ROM, save,
emulator state, emulator or gameplay Lua is distributed.
