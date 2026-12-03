SIMRAISER v1.0
By Retch

A native ActRaiser (USA) city-planning hack. No Lua is needed to play.
You build the town; an autonomous Angel fights and guards it.

INSTALL
Apply patch_only/simraiser_v1_0.ips to your own clean, unheadered
ActRaiser (USA) ROM (1,048,576 bytes):
CRC32: EAC3358D
SHA-1: E8365852CC20178D42C93CD188A7AE9AF45369D7
The patched ROM expands to 2,097,152 bytes and uses 32 KiB SRAM.
Keep the IPS in patch_only/. Do not put it beside a prepatched ROM with
the same filename: emulator automatic patching can apply it twice.
Use native Progress Log/Continue. Older emulator save states are not a
supported way to change ROM versions. Back up your existing game save.

TOWN CONTROLS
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
Roads connect to neighboring roads and structures. Water and the temple
are protected. Bridges require the native regional unlock and crossing.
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
Fillmore 698/922; Bloodpool 674/890; Kasandora 706/906;
Aitos 570/754; Marahna 410/538; Northwall 490/650.
These are SimRaiser limits, not original-game maximum-population claims.
Native discoveries, offerings, disputes, disasters and quest holds remain.
Connect roads into lair areas and grow your town to seal lairs. Native
rewards raise civilization; newly placed homes use the unlocked tier.
Existing homes retain their tier; clear/rebuild them to use a higher tier.
Food-related optional offerings still need their relevant native targets.

VERIFICATION
Tested in Mesen 2.1.1 using controller-driven runs and isolated diagnostics:
visible settlement and sound in all six towns; food-free Fillmore growth,
lair rewards, bridge discovery and Act II entry; native story/offerings;
road/bridge routes and cancellation; Save/Continue and older save payloads;
controls, previews, HUD, Angel behavior and action-stage entry/controls.
Some diagnostics set up prerequisites explicitly. This is not a claim of
a complete unassisted six-town campaign or a verified ending playthrough.
Extremely dense synthetic road/town layouts can briefly pause at growth
cycles (about one second in the largest stress fixture).

PATCHED ROM IDENTIFICATION
CRC32: 6ACCAE7A
SHA-256: d8b58640331fbc82ecdb409658ff29ebebde97aa938f2ba2551bd9bec1188c93
IPS SHA-256: 6b45fdebee68ab0e710865ae7590388385b60107190828c1f565ee12c7824085

This archive contains only the patch and this README. No game ROM, game
save, emulator state, emulator or gameplay Lua script is included.
