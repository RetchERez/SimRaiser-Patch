# SimRaiser v1.1
By Retch

Build your own ActRaiser towns while an autonomous Angel patrols and fights.
A native SNES ROM hack for **ActRaiser (USA)**. No gameplay Lua is required.

[**Download v1.1 - IPS + README**](https://github.com/RetchERez/SimRaiser-Patch/releases/tag/v1.1) | [Installation and full controls](README.txt) | [Testing scope](TESTING.txt) | [Bug report](BUG_REPORT.txt)

![Connected roads, green house preview, placement and a villager moving in](media/simraiser_v1_1_building_10s.gif)

*10 seconds, native 256x224, 10 fps. Actual v1.1 gameplay: build a connected road, place an empty house, then watch a villager arrive.*

- Free placement of roads, empty homes, native production buildings, unlocked bridges, trees and rocks.
- Independent cell cursor and camera; green/red placement previews.
- Natural road junctions and the original temple road loop.
- Villagers walk into connected vacant homes at the hourglass, with the native arrival sound.
- Food supports larger populations; ordinary progression does not require food placement.
- Native miracles, offerings, story events and action stages remain in the game.

A small **SELECT = BUILD** hint at the bottom right shows how to start. It hides during Build Mode, menus and dialogue.

## New in v1.1

Full towns now report **TOWN BUILDING LIMIT REACHED**, instead of incorrectly requesting clear ground or a river crossing. Houses, production buildings and bridges share the native limit of 128 structures per town. Clear an unwanted structure to free a slot; roads, trees and rocks use separate layers.

Bridge feedback distinguishes unsuitable crossing positions and existing bridges. Move along the river until the preview turns green. These placement messages do not instruct you to fight a boss; native action stages remain part of the adventure.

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
| ![Connected road](media/screenshots/02_connected_road.png?v=1.1) | ![Green house preview](media/screenshots/03_green_house_preview.png?v=1.1) |
| **New empty home** | **Settled home** |
| ![Empty house](media/screenshots/04_new_empty_home.png?v=1.1) | ![Occupied house](media/screenshots/05_settled_home.png?v=1.1) |
| **Aitos** | **Northwall** |
| ![Aitos town](media/screenshots/06_aitos_town.png?v=1.1) | ![Northwall town under attack](media/screenshots/07_northwall_town.png?v=1.1) |

[All seven fresh native-size screenshots and GIF](https://github.com/RetchERez/SimRaiser-Patch/releases/download/v1.1/simraiser_v1_1_media.zip)

## Installation

Apply `patch_only/simraiser_v1_1.ips` to your own clean, unheadered ActRaiser (USA): **CRC32 EAC3358D**. Apply it to a clean ROM, not over v1.0. Keep the IPS in `patch_only/` so an emulator does not automatically apply it to an already patched ROM. Existing v1.0 battery saves are compatible through native Progress Log/Continue; back up your save. Do not carry emulator states between ROM versions.

The patch archive contains exactly the IPS and README.txt. No commercial ROM or game save is distributed.

## Testing

v1.1 passes 39 staging gates with fresh Mesen placement/recovery, bridge, planner, food/progression, Save/Continue, action-entry, NMI ownership and preview/DMA timing checks. All seven screenshots and the GIF are newly captured from v1.1. Historical v1.0 campaign branches and the ending retain their original hashes; their relevant code is byte-identical. Some diagnostic prerequisites are seeded. This is bounded emulator coverage, not one uninterrupted six-town playthrough or a promise of zero bugs or perfect Angel defense. See [TESTING.txt](TESTING.txt) for counts, overlap and limitations.

## Forum text

Ready-to-copy BBCode: [Romhacking.net](forum_posts/romhacking_net_bbcode.txt) | [Retro Game Talk](forum_posts/retrogametalk_bbcode.txt).

[Three-picture reply to the player report](forum_posts/player_reply_v1_1_bbcode.txt).
