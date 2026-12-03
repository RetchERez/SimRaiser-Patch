# SimRaiser v1.0
By Retch

Build your own ActRaiser towns while an autonomous Angel patrols and fights.
A native SNES ROM hack for **ActRaiser (USA)**. No gameplay Lua is required.

[**Download v1.0 — IPS + README**](https://github.com/RetchERez/SimRaiser-Patch/releases/tag/v1.0) · [Installation and full controls](README.txt) · [Testing scope](TESTING.txt)

![Connected roads, green house preview, placement and a villager moving in](media/simraiser_v1_0_building_10s.gif)

*10 seconds, 256×224, 10 fps. Actual release-ROM gameplay: build a road, place an empty house, then watch a villager arrive.*

- Free placement of roads, empty homes, native production buildings, unlocked bridges, trees and rocks.
- Independent cell cursor and camera; green/red placement previews.
- Natural road junctions and the original temple road loop.
- Villagers walk into connected vacant homes at the hourglass, with the native arrival sound.
- Food supports larger populations; ordinary progression does not require food placement.
- Native miracles, offerings, story events and action stages remain in the game.

| Build controls | Action |
|---|---|
| Select / native Build menu | Enter or leave Build Mode |
| D-pad | Move cursor |
| L / R | Choose an unlocked tool |
| A | Place; hold to paint roads |
| B | Leave Build Mode |

Occupied-home demolition requires a short hold. Construction has no SP cost; miracles keep their native SP rules.

## Screenshots

| Connected roads | Valid house preview |
|---|---|
| ![Connected road](media/screenshots/02_connected_road.png) | ![Green house preview](media/screenshots/03_green_house_preview.png) |
| **New empty home** | **Settled home** |
| ![Empty house](media/screenshots/04_new_empty_home.png) | ![Occupied house](media/screenshots/05_settled_home.png) |
| **Aitos** | **Northwall** |
| ![Aitos town](media/screenshots/06_aitos_town.png) | ![Northwall town under attack](media/screenshots/07_northwall_town.png) |

[All seven native-size screenshots and GIF](https://github.com/RetchERez/SimRaiser-Patch/releases/download/v1.0/simraiser_v1_0_media.zip)

## Installation

Apply `patch_only/simraiser_v1_0.ips` to your own clean, unheadered ActRaiser (USA): **CRC32 EAC3358D**. Keep the IPS in `patch_only/` so an emulator does not automatically apply it to an already patched ROM. Use native Progress Log/Continue when changing builds; back up your save.

The patch archive contains exactly the IPS and README.txt. No commercial ROM or game save is distributed.

## Testing

Mesen checks cover building, previews, roads, native residents and sound, optional-food progression, stories, saves, action controls and an ending using native resources and earned checkpoint retries. Final packaging passes 50 explicit release gates. Some diagnostic prerequisites are seeded; this is not one uninterrupted six-town playthrough or a promise of perfect Angel defense. Native attacks and disasters can still destroy homes. See [TESTING.txt](TESTING.txt) for exact coverage and limits.

## Forum text

Ready-to-copy BBCode: [Romhacking.net](forum_posts/romhacking_net_bbcode.txt) · [Retro Game Talk](forum_posts/retrogametalk_bbcode.txt).
