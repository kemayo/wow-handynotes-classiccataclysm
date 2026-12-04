# Changelog

## Changed in v13

* Updated for 12.1.7
* Twilight Highlands: give Julak-Doom a route
* Removed Forever compatibility, use [my WoW Forever plugin instead](https://www.curseforge.com/wow/addons/handynotes-wow-forever)
* Bring in systems improvements from [my Midnight plugin](https://www.curseforge.com/wow/addons/handynotes-midnight-treasures), notably:
    * Achievement rewards now show your progress
    * Requirement text shows "or" groups as alternatives
    * Translation support for the map button menu, options, and loot tooltips
    * Performance improvements when refreshing maps
    * Avoid a secret error when checking for vehicle status
    * Don't duplicate some tooltip lines when showing certain types of related point

## Changed in v12

* Fixed some Forever compatibility checks after the project ID changed in the latest build

## Changed in v11

* Fix the world map button's position when running in Forever
* Bring in systems improvements from [my Midnight plugin](https://www.curseforge.com/wow/addons/handynotes-midnight-treasures), notably:
    * Rares dropping mounts, toys or pets could show as less notable than they should
    * Routes for related points were drawn once per related point
    * Points did not refresh when an addon restriction lifted
    * Waypoints for related points could be sorted wrongly or error

## Changed in v10

* Adjust TOC to work with the Forever beta (NOTE: no *data* adjustments have been made yet)
* Fix locations for Clutchmother Zavas, Tsu'zee, Lord Hel'nurath
* On retail: show the Dire Maul entrances
* Bring in systems improvements from [my Midnight plugin](https://www.curseforge.com/wow/addons/handynotes-midnight-treasures), notably:
    * Avoid a secret taint issue with the comparison tooltip for a mob with no loot
    * Cope with INVTYPE_NON_EQUIP_IGNORE gear in tooltips

## Changed in v9

* Bring in systems improvements from [my Midnight plugin](https://www.curseforge.com/wow/addons/handynotes-midnight-treasures), notably:
    * When Blizzard's own map pin already shows extra content, the plugin now attaches its tooltip below instead of showing nothing

## Changed in v8

* Bring in systems improvements from [my Midnight plugin](https://www.curseforge.com/wow/addons/handynotes-midnight-treasures), notably:
    * Timed world-event points show their timing in tooltips, and glow on the map while active or about to start
    * Cosmetic set loot wasn't properly counting as knowable, so points could vanish too early
    * Shared loot now respects the "this character only" setting
    * Try to avoid widget-related taint when inserting on world map pins

## Changed in v7

* Updated for 12.1.0
* Bring in systems improvements from [my Midnight plugin](https://www.curseforge.com/wow/addons/handynotes-midnight-treasures)

## Changed in v6

* Bring in systems improvements from [my Midnight plugin](https://www.curseforge.com/wow/addons/handynotes-midnight-treasures), notably:
    * Turning on "Transmog exact items" didn't take effect until you reloaded

## Changed in v5

* Bring in systems improvements from [my Midnight plugin](https://www.curseforge.com/wow/addons/handynotes-midnight-treasures), notably:
    * Points you can't reach yet because of your level or your covenant now show as inaccessible with an explanation, rather than being hidden outright
    * Fixed an error that happened every time you entered a dungeon
    * Points that only appear while you have a particular buff vanished the moment you entered combat
    * Creature names could stay stuck at "Unknown" for the rest of the session
    * Fixed errors when checking points of interest, both across zones and on maps that have none
    * Routes to nearby and related points could corrupt the route of the point they belong to
    * Tooltips no longer list requirements that have nothing useful to say
    * Hovering a treasure could show none of its routes, or draw them to points that aren't shown
    * Treasures could stay visible after you'd collected everything, if one of the items had an appearance the game can't track

## Changed in v4

* Updated for 2.5.6
* Bring in systems improvements from [my Midnight plugin](https://www.curseforge.com/wow/addons/handynotes-midnight-treasures)

## Changed in v3

* Don't show the flight masters on the minimap, the game already does that.
* Bring in systems improvements from [my Midnight plugin](https://www.curseforge.com/wow/addons/handynotes-midnight-treasures)

## Changed in v2

* Updated for 12.0.7, 5.5.4
* Added flight masters
* Bring in systems improvements from [my Midnight plugin](https://www.curseforge.com/wow/addons/handynotes-midnight-treasures)

## Changed in v1

* Initial release, so that's a bit of a philosophical question really.
* This has rares.
