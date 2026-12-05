SIMRAISER v1.1
By Retch

A native ActRaiser (USA) city-planning hack. No Lua is needed to play.
You build the town; an autonomous Angel fights and guards it.

NEW IN v1.1
Fixed misleading placement errors when the native town building table is full.
Houses, production buildings and bridges share 128 structure slots per town.
The message now says TOWN BUILDING LIMIT REACHED; clear an unwanted structure
to free a slot. Roads, trees and rocks do not use those records.
Bridge messages now distinguish an unsuitable crossing position, an existing
bridge and the building limit. Move along the river until the preview is green.
These are placement messages, not instructions to enter a boss stage.
Action stages remain part of the original adventure.
Existing v1.0 battery saves are compatible. Back up your save and use the
native Progress Log/Continue, not an old emulator save state.

INSTALL
Apply patch_only/simraiser_v1_1.ips to your own clean, unheadered
ActRaiser (USA) ROM (1,048,576 bytes):
CRC32: EAC3358D
SHA-1: E8365852CC20178D42C93CD188A7AE9AF45369D7
The patched ROM expands to 2,097,152 bytes and uses 32 KiB SRAM.
Keep the IPS in patch_only/. Do not put it beside a prepatched ROM with
the same filename: emulator automatic patching can apply it twice.
Use native Progress Log/Continue. Older emulator save states are not a
supported way to change ROM versions. Back up your existing game save.

TOWN CONTROLS
A small SELECT = BUILD hint appears at the bottom right during free town play.
It hides while building or using native menus/dialogue.
Select, or the native menu's Build command: enter/leave Build Mode.
L+R together: backup Build Mode toggle.
D-pad: move the separate cell cursor. L/R: choose an unlocked tool.
A: place the previewed item. Hold A to paint roads or clear terrain.
B: leave Build Mode. X: acknowledge a tool-unlock message.
To clear an occupied home, select DEMOLISH and briefly hold A.
Buildings and decoration have no SP cost. Miracles keep native SP rules.
Native dialogue, menus, miracles and action-stage controls remain active.

BUILDING AND PEOPLE
The camera stays with the planner, and does not follow the Angel.
Place roads, empty homes, native production buildings, bridges, trees
and rocks. Green/red previews show whether the selected item fits.
Road artwork joins neighboring roads and bridge ends; buildings sit beside it.
Logical road access still reaches adjacent homes. Each town starts with the
original road loop around its temple; saved edits to that loop are preserved.
Water and the temple are protected. Bridges require the native regional unlock and crossing.
Destroyed building sites can be rebuilt without a separate bulldoze step.

At the hourglass, available villagers walk from the temple along connected
roads to an empty home. The house fills and population rises on arrival.
The native growth/build sound plays after a successful arrival. Broken
routes, destroyed homes or cancelled trips do not consume growth credits.
The Angel still earns native growth credits by defeating monsters; an
empty home alone does not guarantee immediate settlement.

FOOD AND PROGRESSION
Food buildings are optional for ordinary growth, story events and Act II.
They extend the resident limit and are needed for full population and the
highest Master level. Productive native fields, wheat, windmills, workshops
and livestock pens contribute; bridges and destroyed/stopped fields do not.
Existing residents above a changed limit are retained.
Food-free/full resident limits, respectively:
Fillmore 698/922; Bloodpool 674/890; Kasandora 708/906;
Aitos 570/754; Marahna 410/538; Northwall 490/650.
These are SimRaiser limits, not original-game maximum-population claims.
Native discoveries, offerings, disputes, disasters and quest holds remain.
Connect roads into lair areas and grow your town to seal lairs. Native
rewards raise civilization; newly placed homes use the unlocked tier.
Existing homes retain their tier; clear/rebuild them to use a higher tier.
Food-related optional offerings still need their relevant native targets.

VERIFICATION
Fresh v1.1 placement, bridge, planner, progression, action-entry, Save/Continue,
input ownership and timing checks pass. The following broader campaign
branches were completed on v1.0; their relevant code remains byte-identical.
Tested in Mesen 2.1.1: construction and previews, natural road corners/joins,
six-town starter loops, visible walking residents and native arrival sound,
optional-food story thresholds, bridges/rivers, native menus and offerings,
Angel combat/input, native Save/cold Continue and saved town edits.
Controller runs verified Fillmore lair progression/Act II entry, Kasandora's
food-free population of 708 and Tablet, Northwall Act I/first town/Sun/settlement/save, Aitos
Act II clear/save/reentry, and Death Heim/Tanzra/epilogue/credits/THE END.
Some earlier quests use explicitly seeded prerequisites; stage runs use
earned checkpoint retries. This is not a single uninterrupted six-town
playthrough or a guarantee of perfect defense or every possible layout.
See TESTING.txt in the GitHub repository for exact scope and limitations.
Very dense synthetic layouts can briefly pause at growth cycles.

PATCHED ROM IDENTIFICATION
CRC32: 5AD8CC26
SHA-256: 1251c76669b46dd137d74f0e6ba204846afe8d2273549c66dac6c5211df24068
IPS SHA-256: d516aaf39e5ebe88bf3b2b06899bd6779c78aeb6087c244dbfd18d51b9b4467a

This archive contains only the patch and this README. No game ROM, game
save, emulator state, emulator or gameplay Lua script is included.
