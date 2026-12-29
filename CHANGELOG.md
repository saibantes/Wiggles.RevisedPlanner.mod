# Changelog
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](http://keepachangelog.com/en/1.0.0/).

## [unreleased]
### Fixes
- properly handle production material when some of it is blacklisted

## [v0.4.0] - 2026-12-14
### Fixes
- don't reduce item counter by 2 on finished production
- don't consume energy when inventing (this is consistent with the unmodded game)
- minor fixes for work-related walking
  - don't walk to the front and then back when continuing work at the same place again
  - added German and English translations for newsticker when a gnome doesn't find their destination
  - show said newsticker when a gnome fails to find the path three times (instead of just twice), as was intended
### Removed
- all the debugging console commands (customcommands.tcl)
### Compatibility
- Needs DigglesModManager 1.4 or later. The config.json declares it (`modManagerVersion`), DigglesModManager 1.5 or later checks it.
- The dependency on BugFix requires version 1.6 or later (DigglesModManager 1.5 or later warns about an older version).

## [v0.3.0] - 2026-11-29
Requires the BugFix mod v1.6 or newer (the removed bugfixes are part of it).

### Added
- The BugFix mod is declared as required dependency in the config file: the DigglesModManager (since version 1.4)
  activates it together with this mod and applies it first. Older versions of the DigglesModManager ignore it.
- The CommandF9 mod is declared as not fully compatible in the config file: the DigglesModManager (since version 1.4)
  warns when both mods are activated, because both change the F9 key. Older versions of the DigglesModManager ignore it.

### Removed
- removed the remaining bugfixes, which are part of the BugFix mod now. This mod no longer conflicts with the BugFix mod
  (the order of both mods in the DigglesModManager does not matter anymore):
- walk_near_item with configurable distance and its usage for putting down items
- spare-time goal, double sleep quality mood loss, food leftovers and hospital fixes
- reservation flag and disappointment value set only locally on direct check-in at a spare-time place
- production fixes of the hospital (patient died/invalid) and of the bed animation in the brothel

## [v0.2.1] - 2026-11-25
### Fixes
- Fixed repairing of buildings.
- Certain production buildings now consume energy, just like with the original scheduler.
- When material is delivered to a building, the selected production item is marked with a blue bar.
- When production is going on, the selected item has a green progress bar below it.
- Position when taking a box from storage and putting it down (still as a box) was wrong.

## [v0.2] - 2024-07-09
### Changes
- Improved autoprod:
  - Multiple brothels should be assigned to different genders.
  - Improved unpacking (if path was blocked).
  - Improved handling of harvesting when the path was blocked.
  - Lower priority of hospital if no one is injured.
  - Implemented border stone function: Carry nearby material home.
  - Fixed and improved detection of multiple different dig-sites.
  - Improved priority of mushroom harvesting.
  - Fixed handling of failure to pick up material.
  - Fixed locking of assigned material.
- Improved searching for brothel: Check gender.
- Show additional icons to indicate current plan for spare-time.
- Gnomes now prefer living rooms ("homes") with higher quality.
- Gnomes won't go to the hospital if they are dying of old age.
- Added a newsticker for when a gnome can't find a path multiple times.

### Removed
- removed multiple bugfixes, because they were ported to BugFix mod:
  - Fixed a bug where the barkeeper would get stuck when four orders are pending at the same time.
  - Fixed a bug where the first position of bowlers would become unusable in certain situations.
  - Fixed that other bowling guests can cheer or boo at the current bowler.
  - Fixed a bug where gnomes could no longer use the disco and would leave immediately after arriving.
  - Workaround for when the bowling alley is stuck because the gnome registered as current bowler has left somehow.
  - Fixed a bug in the lava world where Fenris isn't found in his lair.

## [v0.1] - 2022-04-22
### Added
- Due to technical limitations, the new scheduler for work is a completely new implementation, independent of the original one. Therefore I can't give a list of changes - it is just different.
- Increased search range for a hospital from 40 units to 160 units.
- Reduced the late-game needs for quality and variety of spare-time activities: At high "civilization states" the gnome's requirements were impossible to satisfy, resulting in significant mood losses.
- Young gnomes should not become unsatisfied with the quality of baths/kitchens/beds/etc just because they had not yet the chance to visit those places.
- Completely changed the way gnomes judge the food variety (because the old method sucks).
- Changed the priorities for searching for spare-time activities (because the old method sucks).
- The barkeeper now starts their first task immediately after arriving, instead of idling around for ten seconds first.
- F9 now drops only material items if the gnome has at least one such item in inventory. Otherwise, everything is dropped (like before).
- Increased the range at which food items are considered to be in the kitchen from 7 to 10 (all three kitchens, but not the fire place).
- Fixed a bug where the barkeeper would get stuck when four orders are pending at the same time.
- Fixed a bug where the first position of bowlers would become unusable in certain situations.
- Fixed that other bowling guests can cheer or boo at the current bowler.
- Fixed that if many items are already on the ground, a gnome might fail to put down another item.
- Fixed what looks like a typo and should affect how gnomes decide they are done with their current spare-time activity.
- Reduced the mood loss from bad sleep quality (insufficient beds) by half. The same code was in here twice, so it seems this was not intentional (and thus I consider it a bug).
- Fixed a bug where gnomes could no longer use the disco and would leave immediately after arriving.
- Fixed a bug where the hospital would no longer work after a patient died.
- Workaround for when the bowling alley is stuck because the gnome registered as current bowler has left somehow.
- Partially fixed the animation at the hospital where the patient should lay in bed: Now they are laying, but hovering a bit above the bed ...
- Fixed a bug in the lava world where Fenris isn't found in his lair.


