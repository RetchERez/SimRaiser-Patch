# SimRaiser v1.2
By Retch

Build your own ActRaiser towns while the Angel patrols and fights.
A native SNES hack for **ActRaiser (USA)**. No gameplay Lua is required.

[**Download v1.2 - IPS and README**](https://github.com/RetchERez/SimRaiser-Patch/releases/download/v1.2/simraiser_v1_2_release.zip) | [Installation and controls](README.txt) | [Testing](TESTING.txt) | [Bug report](BUG_REPORT.txt)

![Actual road placement, empty house and walking arrival](media/simraiser_v1_2_building_10s.gif)

*Ten seconds, native 256x224, 10 fps. Place a connected road and empty home, then watch a villager move in.*

## New in v1.2

- **Completed towns keep growing.** Once all four lairs are sealed, homes can keep filling even when leftover growth credits run out. Connected roads, empty homes, food capacity and native story conditions still matter.
- **BUILDINGS n/128** shows used building slots in the existing two-row Build HUD. The label shifts at 10 and 100 while `/128` stays at the same right edge.
- **All six population caps verified in Mesen**, including native walking villagers, arrival sound, three further hourglasses without overflow, native Save/cold Continue/reentry and restored building counts.

| Town | Verified population | Buildings used |
|---|---:|---:|
| Fillmore | 922 | 123/128 |
| Bloodpool | 890 | 125/128 |
| Kasandora | 906 | 119/128 |
| Aitos | 754 | 98/128 |
| Marahna | 538 | 72/128 |
| Northwall | 650 | 90/128 |

Each prepared late-game layout admitted twelve real families and kept an additional home empty at the cap. The initial conditions are disclosed in [TESTING.txt](TESTING.txt); these are not six new campaigns grown from population two. [See all six native maximum-town screenshots](media/max_population).

## Build your town

- Place free roads, empty homes, native production buildings, unlocked bridges, trees and rocks.
- Move a separate cell cursor and camera, with green/red placement previews.
- Build natural road corners and junctions. The original temple road loop is present.
- Watch villagers walk into connected empty homes at the hourglass, with the native arrival sound.
- Add food to support larger populations. Ordinary progression does not require food placement.
- Rebuild ruins directly. Native miracles, offerings, story events and action stages remain.

Houses, production buildings and bridges share the native 128-building limit. Roads, trees, rocks and the temple do not use those slots. Clear an unwanted building to make room. Water and the temple remain protected. Bridges need their normal unlock and suitable crossing positions.

A small **SELECT = BUILD** hint appears during free town play.

| Build controls | Action |
|---|---|
| SELECT / native Build menu | Enter or leave Build Mode |
| D-pad | Move cursor and camera |
| L / R | Choose an unlocked tool |
| A | Place; hold to paint roads |
| B | Leave Build Mode |

Occupied homes require a short hold to confirm clearing. Miracles keep their native SP costs. Existing homes retain their tier until rebuilt.

## Fresh native screenshots

| Connected road | Green house preview |
|---|---|
| ![Connected road](media/screenshots/02_connected_road.png) | ![Valid house preview](media/screenshots/03_green_house_preview.png) |
| **Empty home** | **Resident moved in** |
| ![New empty home](media/screenshots/04_new_empty_home.png) | ![Occupied home](media/screenshots/05_settled_home.png) |
| **Aitos at 754** | **Northwall at 650** |
| ![Aitos maximum](media/screenshots/06_aitos_town.png) | ![Northwall maximum](media/screenshots/07_northwall_town.png) |

[Download the optional media and forum kit: all screenshots, GIF, BBCode and detailed notes](https://github.com/RetchERez/SimRaiser-Patch/releases/download/v1.2/simraiser_v1_2_media.zip).

## Install and update

Apply `patch_only/simraiser_v1_2.ips` to your own clean, unheadered ActRaiser (USA), **CRC32 EAC3358D**. Apply to a clean ROM, not over an older hack. Keep the IPS in `patch_only/` to avoid accidental double patching.

Existing v1.0/v1.1 battery saves are compatible. Back up the save and use native Progress Log/Continue. If the ROM filename changes, copy/import the battery save under the new basename. Do not migrate emulator save states between ROM versions.

The patch ZIP contains only IPS and README.txt. No ROM, game save, emulator or gameplay Lua is distributed. Source remains private.

## Verification and forum text

56 staging gates pass, including counter boundaries, maximum population and save continuity, growth/arrival rules, planner controls, food/progression, native action entry, input/preview ownership, timing and an identical portable rebuild. This is bounded emulator coverage, not a promise of zero bugs or perfect Angel defense. Details and setup are in [TESTING.txt](TESTING.txt).

Ready-to-copy BBCode: [Romhacking.net](forum_posts/romhacking_net_bbcode.txt) | [RetroGameTalk](forum_posts/retrogametalk_bbcode.txt).
