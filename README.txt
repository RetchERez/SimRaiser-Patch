SIMRAISER v1.3
By Retch

Build the town. Let the Angel defend it.

CHOOSE ONE EDITION
Standard: keeps the original action stages.
  patch_only/simraiser_v1_3_standard.ips
Sim Only: replaces action-stage entry with Purify Land.
  patch_only/simraiser_v1_3_sim_only.ips

Apply ONE patch to a clean ROM. These are separate complete patches.
Do not stack them, and do not patch over an older SimRaiser ROM.

INSTALL
Use your own clean, unheadered ActRaiser (USA), 1,048,576 bytes.
Base CRC32: EAC3358D
Base SHA-1: E8365852CC20178D42C93CD188A7AE9AF45369D7
Apply your chosen IPS with an IPS patcher, then open the patched ROM.
No gameplay Lua is needed. Keep IPS files inside patch_only/, away from the
patched ROM, to prevent an emulator automatically applying a patch twice.
The release ZIP contains README.txt and two IPS files. No ROM is distributed.

WHAT v1.3 FIXES
Miracle/item targeting now follows your controlled target instead of leaving
the camera at the temple. During targeting, D-pad moves, B confirms and Y
cancels. Casting or canceling restores the independent town-building cursor.
The camera does not follow the autonomous Angel during ordinary town play.
Wind and earthquake remain town-wide miracles without a location picker.

Northwall's northwest and eastern lairs sit on protected terrain. A connected
road can reach the northwest lair along its east edge and the eastern lair
along its south edge. You still need ten residents. Earn bridge technology in
Northwall before crossing the river toward the eastern lair.

BUILDING
SELECT opens or closes Build Mode. The native menu also offers Build.
D-pad: move cursor. L/R: select unlocked tool. A: place. B: leave Build Mode.
Hold A and move to paint roads. To clear an occupied home, select the clearing
tool and briefly hold A. X acknowledges an unlock notice. X/Y do not build.
Green preview: valid. Red preview: blocked. Watch the short bottom message.
Buildings are free; miracles retain native SP costs. Houses start empty.
Native villagers arrive along temple-connected roads at the hourglass, and
population increases on arrival with the native sound. Food extends capacity;
it is optional for ordinary progression but necessary for full development.
All four lairs sealed allows peaceful growth without monster-earned credits.
Native story holds, connected roads and housing capacity still apply.

BUILDINGS n/128 counts houses, production buildings and bridges. Roads, trees,
rocks and the temple do not use these slots. Level-3 homes hold eight people;
older homes keep their tier until rebuilt. Clear ruins by building over them.
Rivers and the temple remain protected; bridges need their native unlock.
The starting temple has its surrounding road loop.

SIM ONLY
Choose Purify Land in the Sky Palace where you normally choose Fight. The
normal level and story eligibility checks still apply. Act I opens its town
with the native introduction. Act II requires the normal lair/story request.
Only that region's clear is awarded. Technology and offerings still unlock
through town events; Purify does not solve town problems for you.
The sixth Act II clear raises Death Heim and starts the Palace announcement.
Purifying Death Heim starts the full native
six-town farewell tour, followed by credits and the native completion unlock
when the normal valid-save condition is met. No action stages are played.

Sim Only removes action difficulty and action-score rewards. It does not grant
fake score or growth credits. The Angel still earns credits while lairs are
open; peaceful growth takes over after all four lairs are sealed. Population
caps, SP costs and native town/story gates are unchanged. Action-only rewards
remain native offerings but are less useful in this edition. This is a town-
focused alternative, not a claim of identical campaign balance.

SAVES AND UPDATING
Back up your battery save first. Existing v1.0/v1.1/v1.2 native battery saves
are compatible. Use Progress Log, then Continue on the new ROM. If its name
changes, copy/import the battery save under the matching new name. Avoid
carrying emulator save states between versions or editions. Back up before
switching editions: a Sim Only purification saves the selected Act as cleared.
If you tested a private draft and all six Act II stages are cleared but Death Heim
is still hidden, load a Progress Log from before the last Act II and finish
that purification on this build.

TESTING
Both final binaries passed fresh Mesen miracle, native quest/item, placement,
food/progression, growth/arrival, timing and native save checks. Standard keeps
action entry/controls. Sim Only additionally passed all 12 regional clears,
level/story/final prerequisites, native Save/cold Continue/reentry after all
12 milestones, a real new-game first-house growth/save, and the complete native
farewell/credits and completion unlock. Tests include explicitly prepared
states and isolated routine fixtures, not two uninterrupted fresh campaigns.
A new Sim Only campaign reached credits through all six regions on earned
progress. The tests also grew all six towns to their caps on both editions
and retained those results on reload. Detailed coverage is in TESTING.txt
and SIM_ONLY_ANALYSIS.txt in the optional media kit.

PATCHED ROM IDENTIFIERS
Standard CRC32: C45B21EA
SHA-256: 4080257da26bb28f74ed0c5203a4fb52ad8ccb1845294c3f870a830b33b2b4fb
Sim Only CRC32: 0DCD6C8E
SHA-256: adab16d7dbbbbcabffa4af54f3e49c78f90115524e52d6dbca9bffba4286df6c

Special thanks to kaine23 for being supportive and finding bugs.
