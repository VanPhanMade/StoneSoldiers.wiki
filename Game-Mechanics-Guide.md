<h1>Overview</h1>
This document aims to serve as a reference point for all of game mechanics that will be present in the game, organizing them in one location for reference during development until an official design document can be created. Initially, this document will contain a rough overview of each mechanic until specific details can be formalized and are better understood. In an ideal world, when this document is fleshed out we should be able to essentially take entire paragraphs from this document to be used in the official design document.

<h1>Units</h1>
<h2>Overview</h2>
The core elements that players bring into the game itself are units. Units are one or multiple soldiers that the player can control on the battlefield to take ground and attack enemy units. Each unit comes with its own set of stats and abilities, making selecting the correct units for the job is just as crucial as using them properly in the battle itself.

<h2>Unit Types</h2>
There are three main unit types: "StoneCasters", "Golems", and Auxiliary units, each with its own set of mechanics and recruitment rules.

<h3>"StoneCasters"</h3>
"StoneCasters" serve as the commanders of the army, leading a force of "Golems" and living soldiers alike into battle. These units are powerful mages, many of whom are also skilled martial artists, that are capable of creating "Golems" and have been trained for war as the elite commanders. While these units are incredibly powerful, they are also limited, and the death of one "StoneCaster" can result in a large portion of a force falling as the "golems" they controlled cease to function.

<h3>"Golems"</h3>
"Golems" are the masterful creations of "StoneCasters", given a magical core and powered by the "StoneCasters" own mana, these creations are dangerous weapons in the hands of a well-trained caster. More physically powerful than most living creatures and able to receive even more powers from their controller, these creations are fierce opponents that no regular soldiers wants to fight on their own.

<h3>Auxiliaries</h3>
Auxiliaries are the remainder of the armies forces, consisting of regular soldiers of various experience that support the "StoneCasters" and their "golems". These auxiliaries can simply be soldiers trained in anti-"golem" fighting or cavalry who can scout out the enemy's advance and provide information to the main force. These units are generally weaker than the rest of the force, but the proper usage of auxiliary fighters can change the flow of the battle. On top of this, one of the biggest advantages that auxiliaries can provide is cheaper bodies for securing objectives or preventing the enemy from flanking your force, especially since some auxiliary units can bring more than one model into the battle map.

<h2>Army Building</h2>
This section will cover the how players can build a force for battle, either in a campaign or in a one-off battle.

<h3>Nations</h3>
This game will contain various nations, spread out across a world map that have diverse cultures, economies, and military strategies. When playing the game players will need to first pick one of these nations to build their force out of. In the case of one-off battles, each player will pick a nation as they desire, while in the case of a campaign setting the player will pick the campaign they wish to play at the start of the game which will determine the nation that they will be playing as.

<h3>Unit Cost</h3>
Each unit will come with a cost, i.e. the amount of resources it takes to include them in a battle. This is something that is primarily used during a one-off battle where the costs of both forces should be roughly the same to keep the two forces balanced. That said, this will have some campaign influence as it will likely be the cost to recruit the unit to the army in the first place.

<h3>"StoneCasters" and "Golems"</h3>
When building an army for a battle, a player may bring up to 3-4 "StoneCasters" (Dependant on playtesting), only bringing one copy of each "StoneCaster". This means that most "StoneCasters" will have a unique impact on the force and will generally try to feel distinct within the faction's forcelist. Each "StoneCaster" can also have up to 4 "Golems" linked to it, representing that the "StoneCaster" created these "golems" and are serving as their controller. The types of "golems" that a "StoneCaster" can control are determined by it's profile (see unit profiles below).

<h3>Auxiliaries</h3>
Auxiliaries have a much freer recruitment process, not needing to be directly linked to any specific "StoneCaster". Instead, the player can simply recruit up to between 10-15 auxiliary units (dependent on playtesting) that serve as a simple addition to the force. <b>Consideration:</b> there is an interesting opportunity to have auxiliary selection limited by "StoneCaster" selection, further influencing the importance of picking your "StoneCasters".

<h2>Unit Profiles</h2>
Each unit will have a set of statistics that define how that unit can interact with the world and how they resolve in combat. Each unit's profile will list these stats, as well as any special abilities, actions, or spells the unit may possess.

<h3>Core Stats</h3>
Each unit will have the following core stats (TBD/Adjusted):
 - Health: The maximum amount of damage the unit can take before being defeated.
 - Movement: The maximum distance the unit can travel across clear spaces in one turn.
 - Strength: The amount added to the damage of a melee weapon attack.
 - Dexterity: The amount added to the damage of a ranged weapon attack.
 - Mana: The amount of mana the unit has. Is related to casting spells (see spells)
 - Resolve: How likely the unit is to flee from the battlefield when experiencing enemy pressure. Higher resolve is better.
 - Defense: Split into four categories: piercing, slashing, crushing, and magical. Reduces incoming damage from their respective damage type (see damage types)
 - Cost: How expensive it is to include the unit in the army OR recruit them during a campaign.

<h3>StoneCaster Stats</h3>
StoneCasters have the additional following stats (TBD/Adjusted):
 - Influence Range: The maximum distance (in hexes) away that the StoneCaster's conferred abilities affect their controlled golems (see conferred abilities)
 - Control Range: The maximum distance (in hexes) away that the StoneCaster's controlled golems can be without being affected by their stability (see golem stability)
 - Max Golem Control: The maximum "Golem complexity" this StoneCaster can control in total (see golem stats)
 - Max Golem Complexity: The maximum "Golem complexity" any golem this StoneCaster controls can have (see golem stats)
 - Allowed Golems: A list of golems this StoneCaster is allowed to control

StoneCasters also have a list of conferred abilities that, while their controlled golems are within their influence range, those golems are granted the effects of those abilities. This is how two StoneCasters can have the same golems but have those golems have different behaviors (See abilities and actions)
 
<h3>Golem Stats</h3>
Golems also have a couple of stats unique to them:
 - Stability: There are three stability ratings: Independant, Stable, Unstable. Independant golems are able to go outside of their controlling StoneCaster's control range, although with a slight penalty. If a stable golem moves outside their controlling StoneCaster's control range, the golem becomes inert and is unable to be activated until the controlling StoneCaster moves close enough to get the golem back into their control range. If an unstable golem moves outside their controlling StoneCaster's control range, then the golem immediately dies.
 - Golem Complexity: The complexity and size of the golem, which affects which StoneCasters can control this golem and how many copies of this golem they are able to control in total.

<h3>Abilities</h3>
Abilities are passive effects that the unit always has running in the background. While there may be some conditions that must be met to trigger the passive ability, these will automatically trigger when these effects are met. These abilities will often define how a unit approaches a situation, as they are always affected by these effects.

<h3>Actions</h3>
Unlike abilities, actions are active effects that must be selected during the action step of a unit to make use of them. Fighting an enemy unit is an action common to all units, as is ending the unit's turn, but many units will have access to actions unique to them that must be selected in place of these other common actions. Once a unit has selected an action it will carry out the effects of that action, whether that will be healing an friendly unit, ralling friendly units, or an enhanced combat option, such as attacking and then moving away.

<h3>Spells</h3>
Some units are capable of casting spells, mostly StoneCaster's but also an occasional auxiliary unit. These spells are very similar to actions, however, they have a mana cost associated with them, which is deducted from the caster's mana stat. A unit must have enough mana to cast the spell and must be able to declare a valid target. I will expand this more as I develop a better understanding of how this system will work.

<h3>Weapons</h3>
Units are equipped with weapons that impacts how they are able to deal damage to enemy units. These weapons determine the range, amount of damage, and type of damage that the unit deals while attacking an enemy unit. Weapons can also have abilities and actions that can affect their useage within a battle. This will be fleshed out more as we figure out more of the details for weapon options for units.

<h1>Battle Maps</h1>
<h2>Overview</h2>
The vast majority of the game is played on battle maps that represent the terrain the players are fighting on and defines where units can be placed in the game and what bonuses or penalties they receive while in various terrain.

<h2>Core Mechanics</h2>
<h3>Hexagonal Grid System</h3>
The battle map is composed of a grid of hexagons that enable movement along three axis along the plane as opposed to the usual two that is available with a square grid system. This system is used to measure distances along the battle map, important for determining how far a unit can move along the map, and for defining distinct elements of the terrain that can impact movement and combat.

<h3>Hex Terrain</h3>
Individual hexes will be assigned a terrain type, ranging from a clear field to a dense forest to an impassible mountain. The terrain these tiles are assigned defines how quickly a unit can move through them, potential defensive and offensive bonus a unit may receive by standing in them, and may block line of sight between two tiles.

<h3>Obstacles and Features</h3>
Resting on top of or even in-between certain tiles will be obstacles and features that will add an extra effect on top of the terrain effects of the tiles. This could include further slowing down a unit as it has to move over a waist-high wall or it could provide an extra defensive benefit to a unit standing on the tile the feature is on.

<h3>Elevation</h3>
Elevation will be a factor in this game, allowing players to take even more advantage of their environment against their opponent. While I am currently unsure of the exact effects this will have, I plan to have traversing and fighting over varied terrain elevations to have a meaningful impact on the outcome of a battle.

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