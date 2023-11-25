Township (name panding)
- Town Hall
    - Main Managing Building
    - Reflects the rough level of the town
- Lumber Camp
    - Woodcutting
- Mine
    - Mining
- Kitchen
    - Cooking
    - Communal Cook Pot
        - Gives bonuses to certain buildings/skills
- Docks
    - Fishing
- Farm
    - Farming
- Smith
    - Smithing
- Crafter
    - Crafting
- Fletcher
    - Fletching
- Treasure Hunter
    - Treasure Hunting
- Alchemist
    - Alchemy
- Summoner
    - Summoning
- Enchanter
    - Enchanting
- Gunsmithing
    - Gunsmithing
- Tinkerer's Hut
    - Tinkering
- Housing



Storage:
- Armory
    - Stores weapons, tools, and equipment
    - Stores equipment presets that can be swapped between
- Storage House
    - Stores resources obtained from Woodcutting, Mining, Fishing etc.


Combat:
- Melee
- Ranged
- Magic
- Gunmanship
- Hunting
- Dungeoneering


Skills
- Woodcutting
    - Obtain Logs
- Mining
    - Obtain Ore and Gems
- Cooking
    - Cook food
- Fishing
    - Obtain Fish
- Farming
    - Obtain plants and herbs
- Smithing
    - Smith bars and equipment
- Crafting
    - Craft various stuff
- Fletching
    - Fletch arrows/bolts and bows/crossbows
- Treasure Hunting
    - Obtain treasure
- Apothecary
    - Create potions
- Alchemy
    - Create alchemical compounds
- Summoning
    - Summon helpers
- Enchanting
    - Enchant gear
- Gunsmithing
    - Make guns and ammo
- Tinkering
    - Make small tools and utilities


Resource Generation
- Woodcutting
- Mining
- Fishing
- Farming
- Treasure Hunting


Resource Processing
- Cooking
- Smithing
- Crafting
- Flecthing
- Alchemy
- Gunsmithing
- Tinkering


Buffs
- Apothecary
- Alchemy
- Summoning
- Enchanting



Ages
- Stone Age
- Metal Age
- Industrial Age
- Modern Age
- Cyber Age



Separation of UI from Logic

System currently:
Element Class directly uses services and builds the UI


Ideal system:
A service or other type of system is used to manage the UI for elements. These objects use the services and construct a configuration model
An element class is provided with the configuration model. It builds the UI and delegates information down the chain to sub-elements. Alternatively, factories can be provided to create those as well.
Events are used through the configuration object to allow the element class to relay events to the source object.


Element