## Creating a custom race/subrace/racial feature/class/class feature/background feature/spell/feat

Custom content is added simply by creating compendia for each type of items handled, filling them with vanilla Foundry VTT items you create *-items in the foundry meaning - been "entities you link to an actor", not items like a sword of a torch-*, and linking to those compendia in the module settings. If you already have compendia with appropriate items, you can just link to them.

After you created and edited an item to your hearts' content, you need to add the item to the appropriate Custom Compendium. On the module settings you will find a button to select all the appropriate compendia for each item type supported.

The module makes some assumptions to understand how to link and differentiate items apart, for example in the case where default SRD Races/Subraces/Racial Features are all cramped together on a single 'Racial Features (SRD)' compendium.

### Here's a summary of what you need to keep in mind:

- Races are *Feature*-type items with no requirement.

- Subraces are *Feature*-type items with: A) The parent full string as part of the name (e.g. "Metallic Dragonborn" or "Slighty-taller Halfling") and B) the parent race as sole requirement (e.g. requirement "Dragonborn" will make the item a dragonborn subclass).

- Racial Features are *Feature*-type items that have the race/subrace they belong to as their sole requirement (e.g. "High Elf" will make this item an extra, custom feature for High Elves).

- Classes are *Class*-type items with no requirements.

- Class Features are *Feature*-type items with "[class name] [level]" as requirement (e.g. "Warlord 1" will make a feature for a custom class named "Warlord").*

- Background Features are *Feature*-type items that have the "Background" source and a background name as Requirement. All found Background Names will be added to the background selector.

- Spells are *Spell*-type items.*

- Feats are *Feature*-type items.

> \* *Please remember that the tool at the moment only assists in making 1st level characters, so things like class features higher-than-first-level or spells other than cantrips and 1st level spells are ignored by the tool for now.*