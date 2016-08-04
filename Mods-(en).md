# BugFix

* forever pregnancy
* >0 years old at birth
* AI syntax-error from NPC.
* Guard-House work syntax error
* transport experience calculation error
* Pannier wrong drain
* Dwarf statistics, one function was declare twice.

# ChangeGameSettings
Change some game settings:
### MAX_AGE 
Changes the max age of the dwarfs
* Type: int
* Standard-Game-Value: 24
* Numbers between: 12-999

### POP_SOLL
![Grafic of dwarf population](http://wiggles.ruka.at/forum/download/file.php?id=44)
Moves the population border. That means you can set how much dwarf you can have at the same time. (You move the graph from 0,6 up or down)
* Type: int
* Standard-Game-Value: 22
* Numbers between: 18-99

### MIN_EXP
Changes the beginning experience maximum of dwarfs. (the value will multiply with 100) Attention: The value must not be greater than MAX_EXP!
* Typ: int
* Standard-Game-Value: 1 (is 100 in game)
* Numbers between: 1-999

### MAX_EXP
Changes the experience maximum of dwarfs. (the value will multiply with 100) Attention: The value must not be smaller than MIN_EXP!
* Typ: int
* Standard-Game-Value: 2 (is 200 in game)
* Numbers between: 1-999

# CommandF9
Changes the F9 command. Idea from Abys ([wiggles.ruka.at](http://wiggles.ruka.at/forum/viewtopic.php?f=9&t=188)). 

### TOOLS
If is checked, do not drop tools.
* Typ: bool
* Values can be: True, False

### WEAPONS
If is checked, do not drop weapons or shields.
* Typ: bool
* Values can be: True, False

### MOVEMENT
If is checked, do not drop Reithamster or Hoverboard.
* Typ: bool
* Values can be: True, False

### TRANSPORT
If is checked, do not drop Holzkiepe or Grosse_Holzkiepe (or Schubkarren).
* Typ: bool
* Values can be: True, False

### MULTIPLE_ITEMS
If is checked, a dwarf drops all (TOOLS, WEAPONS, MOVEMENT, TRANSPORT)-items except of one.
* Typ: bool
* Values can be: True, False

### LOWER_ITEMS
If is checked, a dwarf drops all lower or unsusable items (WEAPONS, MOVEMENT, TRANSPORT). 

Example 1: Inventory 1 Reithamster, 1 Hoverboard > Reithamster will dropped

Example 2: Inventory 1 Keule, 1 Sword; Dwarf Weapon Exp 0 > Sword will dropped

Example 3: Inventory 1 Keule, 1 Sword; Dwarf Weapon Exp 10 > Keule will dropped

* Type: bool
* Values can be: True, False

# DroppingResources
Change dropping chance and let resources drop in dependence to your civilization level.

### CIV_DROPS
Drop better items with a better civilization level while digging. This works for PvP (worked before), sandbox and  campaign.
* Type: bool
* Values can be: True, False

### DROP_CHANCE
Drop chance while digging (percent)
* Type: int
* Standard-Game-Value: 4 (4%)
* Numbers between: 1-100

# Lagerverbesserung (better storage)
* you can store separate: Stone, Cole, Iron, Gold, Crystal, Mushroom hat and Mushroom trunk
* you can store: Weapons, Tools (also Pannier), Potions, rings
* more storage (9 per space, previously 3; and top shelf) - customizable

# Powertrank (power potion)
* Add a new Item, producible in brewery.
* Mood +0.5, Nutrition +0.05, Alertness +0.5

# Produktionsstatistik (production statistics)
Extended production statistics ([from zed2000](http://wiggles.ruka.at/forum/viewtopic.php?f=10&t=167#p786))

# Randlos (Rimless)
Removes the black frame from the Game.

# RareResources
You can produce rare resources.
* Stonemason: 9 Stone > 1 Iron Ore
* Smeltery: 9 Fungus stem > 1 Coal
* Smeltery: 9 Iron Ore > 1 Gold Ore
* Furnace: 6 Stone > 1 Iron Ore
* Furnace: 6 Fungus stem > 1 Coal
* Steam Hammer: 6 Iron Ore > 1 Gold Ore
* Steam Hammer: 6 Coal > 1 Crystal Ore

# Schubkarre (Barrow)
* adds a hand barrow that adds 6 Slots to Dwarf inventory (additional to pannier)
* no animation

# Steintür (stone door)
* adds a door of stone (Hitpoints: 5; comparison: Wood: 3, Iron: 7)
* produced in Stonemason (1x Fungus stem, 3x Stone) 

# SwitcherGeneratorDungeon
Ideas from ([Abys aka iGilga](https://wiggles.ruka.at/forum/viewtopic.php?f=9&t=188&p=1194&hilit=caves#p1194)) and ([Virgi](https://wiggles.ruka.at/forum/viewtopic.php?f=9&t=227#p1238)). It adds in the F1 menu a game manager where you can
* switch cave generation on and off
* switch forest cave generation on and off
* switch sulphur cave generation on and off
* switch crystal cave generation on and off
* switch lava cave generation on and off


# Zwergenstatistik (Dwarf statistics)
* Extended Dwarf statistics (sortable, more submenues)
* [short description (german)](http://wiggles.ruka.at/forum/viewtopic.php?f=10&t=163#p789)
