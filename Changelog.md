### v2.3
* Migrated to tML v2023.6.25.32 - 1.4.4.9
* Localization overhaul (due to tModLoader update)
* Provided more server configs for tweaking Autogen Values
* Made tome crafting easier by greatly reducing and scaling number of Orbs needed per tier/recipe

### v2.2
* Fixed language file - Item names and tooltips should now be loaded on first launch
* Amount toggling - You can now toggle between materializing 1, 10, or 100 of an item!
* No more ugly combat text - Spawning items will now use vanilla Terraria methods

### v2.1
* Autogen Values - Server Config
  * Material items can now have MP values (fixed values for now)
  * Can also set if these items will not reward MP when dematerialized (but still cost MP when materializing)
* Tomes of Creation will now have specific categories (Weapons, Armor, Accessories, Materials, Consumables)
  * These are still experimental and may change over time
* New config options related to the above updates (Server & Client)
* UI Changes
  * MP values now have numeric formatting
  * 'Replace List With Tome Contents' Client Config
    * If On, the whole panel will now have a pale yellow background
    * If Off, the item slots will instead have the pale yellow background

### v2.0.1
* Fixed issue with being unable to hold down right click to continuously materialize an item

### v2.0
* Migrated to tML 1.4
* Added Tomes of Creation and corresponding WorldGen
* Changed mod icon

### v1.4.1
* Removed debug text when unloaded mod items are trying to be put in the materialization grid
* Added mechanic to try converting old materialization list into the new one
* Fixed mod icon

### v1.4
* Materialization knowledge now supports mod changes
* Functional UI changes
  * Items in the materialization grid can be now held down with right click to materialize continuously
  * Inventory items can shift-clicked to automatically transfer into the dematerialization slot
* Minor mod icon update

### v1.3.2
* Fixed item spawning issue
  * Due to the code on how the item is spawned, item name is now thrown as "combat text"

### v1.3.1
* Fixed multiplayer materialization issue

### v1.3
* UI overhaul
  * Added textbox for searching via item name
  * UI operation changed
* Adjusted UI size and style
  * Added UI mod configs
  * Auto dematerialize
  * Materialize needs locking

### v1.2
* Changed Materialization Staff into tiered Material Checks
  * Tiers are starting from Hallowed to Luminite
* Adjusted Materialization and Dematerialization Rates
* Added sound when materializing and dematerializing items
* Changed Icon

### v1.1
* Migrated to tModLoader v0.11.5

### v1.0
* Initial release