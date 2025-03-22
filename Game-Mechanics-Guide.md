<h1>Overview</h1>
This document aims to serve as a reference point for all of game mechanics that will be present in the game, organizing them in one location for reference during development until an official design document can be created. Initially this document will contain a rough overview of each mechanic until specific details can be formalized and are better understood. In an ideal world, when this document is fleshed out we should be able to essentially take entire paragraphs from this document to be used in the official design document.

<h1>Battle Maps</h1>
<h2>Overview</h2>
The vast majority of the game is played on battle maps that represent the terrain the player's are fighting on and defines where units can be placed in the game and what bonuses or penalties they receive while in various terrain.

<h2>Core Mechanics</h2>
<h3>Hexagonal Grid System</h3>
The battle map is composed of a grid of hexagons that enable movement along three axis along the plane as opposed to the usual two that is available with a square grid system. This system is used to measure distances along the battle map, important for determining how far a unit can move along the map, and for defining destinct elements of the terrain that can impact movement and combat.

<h3>Hex Terrain</h3>
Individual hexes will be assigned a terrain type, ranging from a clear field to a dense forest to an impassible mountain. The terrain these tiles are assigned defines how quickly a unit can move through them, potential defensive and offensive bonus a unit may receive by standing in them, and may block line of sight between two tiles.

<h3>Obstacles and Features</h3>
Resting on top of or even in-between certain tiles will be obstacles and features that will add an extra effect on top of the terrain effects of the tiles. This could include further slowing down a unit as it has to move over a waist-high wall or it could provide an extra defensive benefit to a unit standing on the tile the feature is on.

<h3></h3>

<h1>Battle Mechanics</h1>
<h2>Overview</h2>
This section will cover the mechanics of the game that take place during a battle, whether that be a battle between two living players or the player playing a game against the AI.

<h2>Core Mechanics</h2>
<h3>Turn-Based Combat</h3>
Players will take turns activating their units on the battle map, moving them around the map to achieve the best position on the map and attacking enemy units to remove them from the map. Each player will be given the opportunity to move and take an action with each of their units before ending their turn, allowing the next player to repeat the process.

<h3>Individual Unit Turns</h3>
Each unit will have two steps to their turn, moving followed by taking an action. Each unit must complete both of these steps in order, with the option to skip each step, and different units will move differently and may have access to different actions than other units.

<h3>Movement</h3>
At the start of a unit's turn it is able to move, traveling along a set number of clear hexes on the battle map, depending on its movement statistics. This movement step is how a unit is able to traverse the battle map and approach enemy units to fight them. The distance along the battle map they can travel is dependent on their movement statistic and the tiles they are trying to cross, with terrain types and any obstacles/features that are present on those tiles reducing or, occasionally, increasing the number of tiles the unit can traverse.

<h3>Actions</h3>
At the end of the unit's movement step, the unit must take one of the actions that is available to it. Every unit will have access to a small selection of actions, including making use of an item, attacking an enemy unit, and waiting. Once a unit has finished all steps of its action its turn ends and, if the player has any remaining units to active, the controlling player can pick another unit to activate.

<h3>Combat</h3>
The most common way to win a battle against an opponent is to defeat the enemy in combat. During a unit's action step, they may choose to make a combat action, in which case they will target an enemy unit with one of the weapons they possess and deal damage to that unit. The amount of damage dealt is determined by the stats of the attacking unit and the unit being attacked, in addition to the stats of weapon being used in the attack and any other effects including terrain and bonuses applied to either unit.

<h2>Objectives</h2>
Not every battle is simply a game of defeating the enemy force in direct combat. Sometimes other objectives are more important, such as securing a defensive position or gathering necessary supplies from the local environment. In the campaign, the objective of the mission will be pre-determined by the mission itself, but in multiplayer battles the players will select what objectives they want to play with.