<h1>Overview</h1>
This document will cover the breakdown of what the tutorial will look like for the game and what it will cover. This will initially not go into the specifics of what the tutorial will have (i.e. I won’t be listing specific units and a predefined map layout), but as time goes on and things are finalized that information will be added.

<h1>Initial Requirements</h1>
The biggest thing from the get-go for the tutorial is that we should build it to allow us to create and insert more steps into it easily. This is because this project does not have a finalized design at this point regarding gameplay, so we may have more features added. On top of that, as development progresses we may find that certain mechanics don’t work well or we need a mechanic to be added to make the game more interesting, so it is worth creating this tutorial in a way that is easy to customize the order.

We are also going to want to be able to turn off various controls for the player at the start of the tutorial and add controls back to the player as they progress through. This may require a new player controller to manage what the player can and can’t do without needing to add the additional overhead that is required to the main player controller.

For the initial unit, we will want to pick a unit that has both an action and an ability so that they can be demonstrated during the tutorial. It should also be an auxiliary unit so that we can ignore the extra mechanics of the StoneCaster and Golem until toward the end of the tutorial. I will probably pick this initial unit before we actually start developing the tutorial as it is one of the more important choices of the tutorial. <b>Note</b> This may not be the case as we may simply want to introduce a second auxiliary unit to show off unit interactions.

<h1>Steps of the Tutorial</h1>
<i>1) Movement</i> <br/>
This phase of the tutorial will cover basic movement in the game. This movement section will cover three aspects. The first is simply moving over clear terrain, to show how a unit’s maximum move can be calculated. The second will be moving the camera around the screen. We will do this by asking the player to move the camera to be centered over the unit they just moved, which should have moved towards the edge of the screen. The third will be the cost of moving over difficult terrain, which will likely include moving through a forest. These lessons should appear in this order, and should be placed in a way that the player can’t accidentally complete one step before the other. These limitations include not moving the camera until asked by the tutorial and not being able to pass through trees or see the effect trees have on movement until moving the camera to that area.

An additional side note, at this point the player should be able to click the “end turn” action for the unit after they have moved. This will introduce how a unit turn works and, when the turn gets passed to the AI and back, will show how a basic turn can be finished.

<ins>Pipeline:</ins> Move Unit -> Move Camera -> Move Unit Through Terrain

<i>2) Combat</i> <br/>
Now that the player understands how movement works it is time for the player to learn about combat. For this, a target dummy will appear at the end of the movement through the terrain part of the tutorial. Then the player will be walked through how attacking a target works. They will then be told to move towards the target and then attack the target. Note this first attack should be more than one hex away as a ranged attack. Either while or after the attack is resolving, the basics of weapons and damage types will be covered. Once this information has been gone over, the player will be told to move next to the target dummy and attack again. They will then be asked to switch to the melee weapon and attack the dummy, which should then be destroyed.

The basic goals of this section of the tutorial is to teach the player how attacking with a unit works and the options that are available to them while attacking. It should also introduce defeating and thus killing an enemy unit once its health is reduced to 0, a crucial concept. It should also teach the player about attack types and how that can affect the damage a unit receives.

<ins>Section Flow:</ins> Move to Attack -> Attack Unit -> Detail Weapon and Damage Types -> Move Adjacent to Unit -> Destroy Unit

<i>3) Abilities</i> <br/>
This will be a brief section of the tutorial that will explain how abilities work and demonstrate how they can apply during the game. This will be a simple pop up explanation that details the basic rules of abilities, and then forcing the player to learn about that ability. The easiest way I can think to do this would be to use a unit with the flying ability and have them fly over a mountain. Note this likely means that we will want to have mountains surrounding the forest in step 1 so the player is aware that mountains normally stop a unit’s movement.

<ins>Section Flow:</ins> Explain fundamental rules of abilities -> Walk through example of using ability

<i>4) Actions</i> <br/>
This will be a simple version of the tutorial that, similar to the abilities section, will introduce actions and how they work as a part of a unit’s turn. The player has already been introduced slightly to the concept of actions by this point as combat is an action, as is ending the unit’s turn. As such, we simply need to expand on that with slightly more information through a text pop up and or dialog. Then the player will take an action, teaching them how the process works. To demonstrate how actions work, I believe it would be best for another unit to join the first unit. This would let us both demonstrate how an action works, how actions can target friendly units, and how it looks to move more than one unit during the player’s turn.

<b>Note</b> this scene will need to be fleshed out more once we have a better sense of what common actions we want to introduce to every unit. Combat and End Turn are already a part of the game, but we may also want to allow a unit to change what weapon is their active weapon or have a section for casting spells.

<ins>Section Flow:</ins> Describe Action Rules -> Add Second Unit -> Force Second Unit to Use Action -> Force First Unit to Take Advantage of the Second Unit’s Action

<i>5) StoneCasters and Golems</i> <br/>
This section of the tutorial will introduce StoneCasters and Golems to the player. The first thing this section will cover will be a brief overview of the relationship between StoneCasters and Golems. This includes covering what a StoneCaster and a Golem are and how they are connected. This will also cover how control and influence ranges work, and the various stabilities and how those interact with these ranges. To show this off we'll have the player gain control of a StoneCaster and two golems with different stability ratings. We will then have the player move the Golems to different ranges to show what happens when they move outside of various ranges.

Next, we will want to introduce how conferred abilities work. For this we should do something similar to the section above where we force the player to move their controlled golem within various ranges of the StoneCaster so they can compare the effects of the Caster’s conferred abilities. 

For this section, I would give the player control of a StoneCaster with a very obvious conferred ability and two golems, one that is stable and one that is either unstable or independent, depending on what golems are available to the faction we have the player use in the tutorial. I would also force the StoneCaster to stand still at first so that we can force the player to move golems to a specific distance away from the StoneCaster for both phases of this section.

<ins>Section Flow:</ins> Give Player Control of StoneCaster & Golems -> Force player to move golem outside the StoneCasters influence range -> Demonstrate Ability Being Lost Once Leaving Influence Range -> Move Golems Outside of Control Range -> Show the different effects of a Golem leaving the Control Range.

<i>6) Complete a Mission</i> <br/>
This section is to simply let the player get used to all the mechanics against an AI force of weak soldiers. The player will have its StoneCaster, two golems, and two auxiliaries. They will be tasked to defeat all of the enemies, which will likely be at least double the number of units that the player has. Once the player has defeated these enemies, the player will have completed the tutorial.
