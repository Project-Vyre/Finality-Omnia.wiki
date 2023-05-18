# Version 0.5.7b (1.18.2)
**Notice: Modpack version 0.5.7b is not yet out!**
**The changelog for Version 0.5.7b is starting to grow a bit large, so I have made the decision to move to the GitHub Pages wiki which is far easier to manage. Go here instead: https://project-vyre.github.io/finality-wiki/**

Unfortunately I am thinking about removing a few mods from the modpack for performance reasons, but this might be for the better. This update *will* require a world regeneration as structure mods have been added. 

* Updated the modpack icon with a cube instead of a sphere.
* Fixed typo in one of my assets in FancyMenu
* Someone pointed out to me that Quark's chest variations are not showing up and I looked into this issue. It turns out this is actually intended. By default, Quark disables its chest variations when the Woodworks by TeamAbnormals is installed to avoid overlap, but I have Polymorph to handle conflicting recipes. Honestly speaking, I prefer style of the chests from Woodworks over Quark's variations, so I will not be disabling the Anti-overlap feature built into Quark.

## Documentation Changelog (1.18.2)
All patch notes related to FTB Quests and the Tome of Finality.
### FTB Quests changes
* Moved Wither Storm to the top of the FTB Quests lists to make it more visible as I don't want it to be a *late* endgame mod as it destroys the overworld. I will be adding alternative recipes later on for players who want to acquire the Withered Beacon without having to fight the Wither Storm at all.
* Added subtitle line "This is Create." to line 1 of the `Age of Creation` chapter.
* Added the Sustenance chapter group to meet parity with the Tome of Finality.
* Moved Create's Architect Age chapter to a new chapter group `Architecture and Decor`
  * Added Spice it Up! to this new chapter group to start the decor quests.
* Added a dedicated entry for The Graveyard.
* Changed description lines on `Hi! Welcome to Finality` from:

| Line # | Text |
| --- | --- |
| Line 1 | Ensure your difficulty is on Hard for maximum suffering. |
| Line 2 | Patchouli book granting has been fixed! | 
| Line 3 | If you lose it, it's reclaimable from Emergency Items (broken heart icon) on the right. You can also craft the book with two sticks! |
| Line 4 | Also, take the time now to SET YOUR KEYBINDS, only if you want to." |

to

| Line # | Text |
| --- | --- |
| Line 1 | If you wish to play the modpack on its intended difficulty, set the difficulty to Hard. For obvious reasons, this is optional. |
| Line 2 | The rest of the chapters can be accessed after you click the checkmark here and move your cursor to the left edge of your screen. |
| Line 3 | If you lose the Tome of Finality, it is reclaimable from Emergency Items (broken heart icon) on the right. You can also craft the guidebook with two sticks! |
| Line 4 | Also, take the time now to SET YOUR KEYBINDS, only if you want to." |


### Tome of Finality changes
* Added entry `A Serious Warning` to explain the consequences of the Wither Storm.
* Added entry `Recipe Conflicts` to explain to players what Polymorph does.
* Added new tooltip lines to the Tome of Finality.
* Added a title for a spotlight page featuring the Ring of the Seven Curses to better fit. Also edited some text to make it clearer that it is permanent.
* Added entry `Modified MC Recipes` entry in the Genesis category.
* Added more information into certain entries in the Momentum category.
* Added the Create: Central Kitchen entry in the Sustenance category.
* Added the BIG SANDWICH entry in the Sustenance category.
* Added more text to previously existing Sustenance entries.
* Added Technology category for other tech related entries.

## Core changes (1.18.2)
Changes that actually affect gameplay.

### Config changelog
* Remembered to set the water freezing temp for Hypothermic to 0.5 to match extremely cold environments. The default value of 1.5 simply felt too high of a threshold so any body or stream of water in typical biomes ended up freezing players. Will be synchronizing with the 1.19.2 variant of the modpack soon.

### Recipes changelog
* For some reason I put the Beacon recipe to be exclusive to ExtendedCrafting's crafting tables. The recipe can now be used on regular crafting tables.
* Fixed Create: Stuff & Additions recipes for the following items. Interestingly there were a few typos from the mod's jar file directly. The items `minecraft:copper_nugget` and `create:crushed_brass_ore` were listed as outcomes, but neither **actually exist**. 
  * Steam Engine 
  * Heat Engine
  * Hydraulic Engine
* Added alternative recipes to acquire the Withered Nether Star, Tainted Flesh Blocks and Tainted Glass.

### Item removals
* Waystones related items
  * Removed and hid Warp Plates
  * Removed and hid Warp Dust
  * Removed and hid Attuned Shards

### Mod additions
Several new mod additions, and three carried over from the 1.19.2 modpack variant.
* Added Hypothermic by MuffinsQw
  * Just carrying this over from the 1.19.2 variant of the modpack.
* Added SereneSeasons, a Glitchfiend mod.
  * This was supposed to be added to both variants of the modpack, but now it's here.
* Added Decorative Blocks
  * Just carrying this over from the 1.19.2 variant of the modpack.
* Added Create Enchantment Industries
  * Apparently forgot to add this one over from the 1.19.2 variant as well.
* Added Create Deco
  * Carried over from the 1.19.2 variant of the modpack.
* Added Better Third Person 
  * Another QoL mod that I forgot to add... *sigh*
* Added Boat Break Fix by ElocinDev
* Added [Twigs](https://www.curseforge.com/minecraft/mc-mods/twigs)
  * Re-adding this.
* Added ItemZoom
  * Having a GUI scale of 2 has its own issues.
* Re-added Server Performance - Smooth Chunk by someaddon
* Added Create: Central Kitchen
* Added Some Assembly Required
* Added Molten Vents
* Added Molten Geodes
* Added Aileron
* Added Elytra Bounce
* Added Etched
  * Thank you to Juni Knytt from the Create Discord server for showing me these mods ^-^
* Added Variant Crafting Tables [Forge] by Kitteh6660
  * At the suggestion of Jacqueline Vile
* Added Colossal Chests by kroeser
* Added EnergeticcSheep by kroeser
* Added Atmospheric by TeamAbnormals
* Added Picke Tweaks by BlakeBr0
* Added [Wormhole (Portals) by SuperMartijn642](https://www.curseforge.com/minecraft/mc-mods/wormhole-portals)
* Added [Connected Glass by SuperMartijn642](https://www.curseforge.com/minecraft/mc-mods/connected-glass)

### Mod updates
* Updated Integrated Dungeons and Structures by CraisinLord to version `idas_forge-1.6.4+1.18.2.jar`. His changelog can be read below. However, this also means that I have to update the config pack soooo yeah... You can regenerate your world in case there are Interated Dungeons / Structures that have been affected by this.
  * Fixed an issue with the structure set to avoid list not working, therefore fixing all issues with structure collision
  * Fixed a typo in the Sunken Ship advancement
  * Added lore books by Mothrin to the Witch's Treestump
  * Added lore books by Hisakid to the Haunted Manor
  * Make sure to update the config pack if you're using!
* Updated Cyclops Core by kroeser to `CyclopsCore-1.18.2-1.17.3`

### Removed mods
These two mods were removed as my FPS dropped considerably after installing these optimization mods on the 1.19.2 variant. Out of curiosity, I also removed the same three mods on the 1.18.2 variant. Surprisingly, FPS went back to tolerable levels.
* Removed Better FPS - Render Distance
* Removed Dynamic View
* Removed Sons of Sins
  * May make a return at some point, but for now it is being removed because of the loud sounds, will make adjustments in the resourcepack to fix this in another update.

***

# Version 0.5.6b (1.18.2) 
**This update has been released, but there may still be issues that we haven't caught yet. Please let us know.**

After play testing on the multiplayer server, the Ars Nouveau Tier 1 spell book recipe did not function with Twilight Forest's Steeleaf shovel, pickaxe, axe and sword for unknown reasons despite working previously. **(Edit: At that time I was using CraftTweaker to handle all the modpack recipes, which would explain why the Steeleaf tool recipe worked previously before switching over to KubeJS. Just remembered this while developing the 1.19.2 variant on 5.14.23 2:30 AM EST)** I did not write the recipe script to respect any NBT tags or detect enchantments, so the recipe *should* have been valid. Also replaced `Simple Discord Rich Presence` by Sunekaer with `Simple Discord RPC` by hyperionsa 

This update is NOT game breaking, so there is no need to create a new world.

## Recipe Changes
### Ars Nouveau recipe changes
  * Spell Book Tier 1 has been reverted back to iron tools, but still requires entry to the Twilight Forest. However, players will now also have to get into Blue Skies to obtain an iron equivalent ore called Charoite.
  * Spell Book Tier 2 remains mostly unchanged, but the precision mechanism at the end has been removed and replaced with a blaze cake.
  * Spell Book Tier 3 still requires ProjectE's dark matter (which is *much* easier to obtain in my modpack if you dedicate a Create coal manufacturing factory) but Crystaltine Ingots have been removed. Now requires 2 Dark Matter orbs and 3 of Create's precision mechanisms. The requirement for the Enhanced Ender Catalyst, Wilden Tribute and Minecraft's Undying Totem remains the same.

## FTB Quests changes
* Added the Architect Age
* Added some quests (they are currently placeholders) into the Botania chapter.
* Added some names to some quests.
## Other changes
* Carry On block blacklist additions:
  * Blacklisted Shetiphian's ender chests and ender tanks from being picked up with Carry On to prevent their appearance from changing as they reverted back to their pre-upgrade texture but still kept their functionality.
  * Blacklisted Refined Storage blocks from being picked up by Carry On due to previously causing a crash in a previous playthrough.
* Corrected FTB Quests progression on the Ring of the Seven Curses. 
  * Now relies on the Advancement built into the Enigmatic Legacy mod instead.
* Updated the following mods:
  * Create Crafts & Additions `createaddition-forge-1.18.2-20230507a`
    * Fixed crash when using some non-English system languages.
    * Fixed Energy Condition crash.
    * General Improvements
  * Spark
    * This is a backported version of spark v1.10.x for Minecraft 1.18.2.
  * Unusual End `UnusualEnd1.18.2_V1.4.1.jar`
    * Added 2 Advancements
    * Tweaked a bit the advancements progression
    * Added 2 new vanilla wandering traders trades (Void Totem + Firefly Bucket)
    * Changed the mod icon and author name (Sweetygamer2 -> Sweetygamer)
* Removed the following mods:
  * Inventory Sorter by cpw
    * This actually doesn't add much to the game as the majority of players are aware of how to use the functions provided by the mod. Quark is better at presenting its sorting function visually.

***

# Version 0.5.5b (1.18.2)
Some fixes, additions and removals. I will also be taking the time to rewrite my recipes in KubeJS. Restylizing all the tips from the Tips mod might have to wait for now, but I have added more to the Patchouli guidebook for the modpack.

### Client 0.5.5b [Last updated 5.5.23 7:22 PM EST]
* The mod developers have fixed the issue on their end. ~~DO NOT UPDATE ARCHITECT'S PALETTE! Anything higher than `Architects-Palette-1.18.2-1.2.0.jar` will crash the modpack due to incompatibility with **Every Compat (Wood Good)**!~~
* DO NOT CLICK ANY POTION EFFECTS IN THE INVENTORY GUI! It will crash the game! It is not caused by me.
* This is embarrassing to mention, but I was half asleep while implementing Avaritia's recipes, but you should be able to fully progress through it now.
  * Forgot what I was typing here but I'll remember... hopefully?
* Made a custom texture for the Akashic Tome and Morph Tool.
* Customized Inventory HUD+ to now show what ring and charm the player may be wearing.
* Added FTB Quests documentation for the Akashic Tome, Morph Tool and the Tempad.
* Added a new chapter to FTB Quests to group Travel Anchors, Waystones and Storage Management into.
* Implemented modpack icon, fresh from the Blender Cycles rendering engine.
* Implemented a Changelog button on the Main Menu.
* Added the following mods:
  * Akashic Tome
  * Morph-o-Tool
  * Nature's Compass
  * Login Protection
  * Dynamic View
  * Better Fps
  * Inventory Totem
* Removed the following mods:
  * Chisels & Bits
  * Ender Crop
  * Create: Ore Excavation
* Updated the following mods:
  * Architect's Palette
  * Aquaculture 2
  * Carry On, I would still err on the side of caution however. Developer patch notes below:
    * Fixed crash for other players when certain entities were carried
    * Added more entries to the default blacklist.
    * Carry On no longer sends entity attack events on pickup
    * Fixed crash bug
  * Create Crafts & Additions
  * Crafting Tweaks
  * Dimensional Dungeons
  * Drippy Loading Screen
  * Every Compat (Wood Good)
    * _Bumped Architect's palette version._
  * FancyMenu
  * Farmer's Delight
  * Grimoire of Gaia 4
  * Ice and Fire: Dragons (numerous fixes from smbom_xela, thanks so much!)
  * Inventory HUD+
  * Mantle (Tinker's Construct lib)
  * Occultism
  * Sophisticated Core
  * Sophisticated Storage
  * Sophisticated Backpacks
  * Supplementaries
    * Fixed memory leak
  * The Graveyard
    * The developers have added boss music! [Check it out here!](https://youtu.be/QizeNcMKeZI)
  * Placebo
  * Stalwart Dungeons
  * Waystones

### Server 0.5.5b
* Changed Better Compatibility Checker version to 0.5.5b

***

# Version 0.5.4b (1.18.2)
This is not exactly a minor patch as some major modifications were finally achieved for removing Avaritia's default recipes and updating the Tome of Finality.

### Client 0.5.4b
* FancyMenu and DrippyLoading screen updated.
* Applied customizations to tooltips. Please let me know if it looks bad!
* Updated Patchouli book, again.
* Updated some FTB Quest entries, also added the Tome of Finality and FTB Quest book to Emergency Items, just in case.
* Finally managed to remove and disable Avaritia's default recipes with the help of both CraftTweaker and KubeJS. Please use ExtendedCrafting and Create for progression into Avaritia.
* KubeJS has been added.
* DO NOT UPDATE ARCHITECT'S PALETTE! Anything higher than `Architects-Palette-1.18.2-1.2.0.jar` will crash the modpack!
* Creatified the vanilla compass recipe and disabled the quartz_clock recipe for the vanilla clock, will re-add at some point.

### Server 0.5.4se_b
* Synchronized Patchouli
* Added KubeJS with removal scripts.

***

# Version 0.5.3b (1.18.2)
This version of the modpack is not going to be accessible on CF as the modpack and server pack were not uploaded correctly and resulted in file hash conflicts despite additional changes.

### Client 0.5.3b
* Fixed Auudio loading music files in loading world screen, music should only play on the main menu now.
* Fixed ESSENTIAL conflicting with Simple Discord Rich Presence.
* 0.5.3b Re-released again because I forgot to change a config file for FancyMenu

### Server 0.5.3se_b
* Changed Better Compatibility Checker version to 0.5.3b

***

# Version 0.5.2a (1.18.2)
### Client 0.5.2a 
* Corrected Electron Tube singularity recipe.

### Server 0.5.2se_a
* Changed Better Compatibility Checker version to 0.5.2a