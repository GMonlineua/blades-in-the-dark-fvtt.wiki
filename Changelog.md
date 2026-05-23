# Changelog

## Beta Version 0.9
* Compatibility with Foundry V13
* Update linked items' name in containers
* Update rolls
  * Refactor with using class instead of function
  * Hide push for resist
  * Propose count harm when roll
  * Roll summary
* Add Ukrainian translation
* Handle using alias / real name for Scoundrels and NPCs 
* Increase crew sheet width for better UI
* Update file structure and remove unnecessary files
* Merge faction relationships functions into one

## Beta Version 0.8
* Update Ukrainian translation
* Updated lang file logic
* Added a window listing all actors for import, replacing individual confirmations.
* Added uses tracking for abilities and upgrades
* Roll's fixes:
  * Check maximum stress from sheet data, automatically add stress, and indicate when trauma is gained.
  * Added a warning when Push Yourself for dice and Devil's Bargain are used in the same roll.
  * Show Effect/Position when rolling Gather Information.

### Sheets
* Added Clocks to the Scoundrel sheet
* Added Cohort tracking to the Scoundrel sheet
* Show level of life on the Scoundrel's sheet
* Hid editing controls for documents (actors or items) in locked compendiums.
* Added settings to Actors

### Claim map
* Updated data structure (store rows/columns in actor data, claim type)
* Added default names localization (Lair, Prison, Turf)
* Added up/down arrows to the map
* Added a button for creating Claims on the Crew sheet

### Compendiums
* Added Factions to the compendium
* Added custom compendium banners
* Added uses to Abilities in the compendium
* Fixed bandoliers
* Fixed default items: classified the 2nd pistol as common, Spirit Bane charm as special, and added electroplasm vials for the Whisper.

## Beta Version 0.7

* Fix clocks in faction sheet
* Roll button in sheet header
* Fix claims map / prison claims map check function

### Compendiums

* Add all crew's types
* Add all claims
* Add all prison claims

### Prison claims map

* Add prison claims map in crew sheet
* Add 'load default' button
* Interact with the prison map as if it were a common claims map

## Beta Version 0.6

* Change push yourself for effect to "push for effect"
* Ability to roll vice without actor
* Show tier in factions list
* Auto scale text area height in faction sheet
* Remove text from header button in clock sheet
* Get info for linked actors when open sheets
* Goals clocks in faction and crew sheet
* Add Ukrainian translation

### Claims map

* Claims map in Crew Type
* Claims map in Crew sheet
* Claims add, move, delete, replace

## Beta Version 0.5

* Get needed info from uuid instead of copy it from container (for example when add Playbook to Scoundrel)
* Check if user have editing permission when adding links
* Resolve links to actors in compendium
* Fix name of new items
* Get dice when roll tier or cohort
* Special and common upgrades
* Fix hold

### Clocks

* Create actor data model
* Create sheet template
* Change image depends on clock progress
* Link token to image

### Links to actors

* Updated the function of adding links to actors
* **Crew:** Scoundrels as members, Factions as enemies and allies, Clocks as long-term projects
* **Faction:** Factions as enemies and allies, Clocks as long-term projects

### Cohorts

* Update ui/ux
* Roll dice

## Beta Version 0.4

* Change {{select}} to {{selectOptions}} because of {{select}} end of life
* Add alias (aka) for NPC sheet
* Update faction sheet for better user experience
* Add Assassins' claims to compendium

#### Documentation

Create wiki with changelog, roadmap and data structure

### Data Models and Data Structure

* Remove contacts (item type)
* Links to NPC in Scoundrels, Crews and Factions sheet
* All actors and items describe in data models instead of template json
* Update sheets for working with data models
* Crew Type can contain links to cohorts
* Change actions and attributes logic

### Update rolls

* Rewrite roll function for better use default options
* Fix suffer trauma for actors who don't have stress (for example npc)
* Automatic addition of experience to an attribute during a desperate roll

### Scoundrel sheet

* Drives and Belives in Scoundrel sheet
* Update template
* Checkbox for items with 0 load

## Beta Version 0.3

* Update contacts
* Description length
* Upgrading outdated functions

#### Data Model

* Change faction and npc template to data model for easier future support

### Factions

* Tier
* Hold
* Status
* Goals
* Lair or HQ
* Notable Assets
* Quirks
* Turf (Claims)
* NPCs (items or actors)
* Allies (only input)
* Enemies (only input)
* Situation

#### Limited sheet

* Checkbox for each value. If you mark it value will be visible for players with limited access to this sheet.

## Beta Version 0.2

* Rollable tier (crew)
* Cohorts as item in crew sheet and crew type
* Contacts coma in crew sheet
* Change crew header grid and add ability to set a profile picture
* Contacts: choose type, not input. Description > Summary
* Margin between rows in links
* Show secrets only for owner and GM
* Update hunting grounds
* Show in chat portraits, not tokens
* Fix number of xp and stress boxes

### Rolls

* Fix gather information roll logic
* Add effect to fortune and action roll
* Auto add stress after pushing

### Claims

* Claims as item in crew sheet
* Claims as link in crew type sheet

## Alpha Version 0.1

First official version