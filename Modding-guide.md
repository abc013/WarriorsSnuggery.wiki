_!!! parts of this guide are outdated. This guide was written for Release 2.1. !!!_
# Introduction
Welcome to the modding guide of Warrior’s Snuggery. In here, you will find a brief summary of modding and how to do it. Please notice that most knowledge will come by doing practice, not by reading this guide. That’s why it does not investigate every feature but only the basics.

Furthermore, please note that currently, with every new version modded rules will probably break.

## Quick oversight
Basically the most parts of the game can be changed. The following table depicts the different aspects of the game and where to find their definitions.

| Part | Directory |
|------|-----------|
| Actors | “rules” |
| Weapons | “rules” |
| Particles | “rules” |
| Spells | “rules” |
| Terrain (Map tiles) | “rules” |
| Pieces (Map parts) | “maps/maps” |
| Map | “maps” |
| Images | “misc” |

All text files are built up in one specific way: In the first tab, an ID or name is given. In the second tabs, raw properties are given to the object. In the third tabs that sometimes have to exist in certain properties, exact values are set.

The following examples show...
```
1=
	Sprite=sand
	OverlapHeight=7
	EdgeSprite=sand_edges
	CornerSprite=sand_corners
	Speed=1,1
```
... a tile and ...
```
slime_small=
	AnimatedSprite=
		Name=slime_mini
		Dimensions=4,4
		UseAsPreview=true
		Tick=20
[…]
	Mobility=
		Speed=13
		Acceleration=2
		Deceleration=2
	Health=
		MaxHealth=200
[…]
```
an actor.


Of course, there are different data types and constants, which are listed up [here](https://github.com/abc013/WarriorsSnuggery/wiki/Types-and-Constants). Conditions, which are used for rules as well, are displayed [here](https://github.com/abc013/WarriorsSnuggery/wiki/Conditions).

## [Rules and documentation](https://github.com/abc013/WarriorsSnuggery/wiki/Rules)

## [Testing and Cheats](https://github.com/abc013/WarriorsSnuggery/wiki/Cheat-commands)

## Example

In the following lines, we will look into the "heal" actor of the game. On the left side of the table, the original code is given. On the right side, each line will be explained briefly.
```yaml
heal= 							# The actor is named `heal`.
	AnimatedSprite= 				# heal has an animated sprite.
		Name=crab 				# the animation file is named `crab`.
		Dimensions=24,24 			# each frame is 24 pixels in both height and width.
		Facings=16 				# crab has 16 facings.
		Offset=0,-128,0 			# it is offseted by -128 on the Y-Axis (which means a little bit up).
		UseAsPreview=true 			# This image is used as preview.
	ParticleForce= 					# `heal` applies a force on particles.
		AffectedTypes=firefly 			# Affects only the `firefly` particletype.
		ForceType=FORCE 			# Simple force.
		Strength=-0,5 				# forcefield pushes particles away with a strength of 0,5.
		MaxRange=2048 				# Maximum range of the field.
		MinRange=0 				# Minimum range.
	World= 						# `heal` redefines some basic information.
		CanTrigger=yes 				# it can trigger collectables.
		ShowDamage=yes 				# it displays taken damage.
		Targetable=true 			# it is targetable by the player.
		TargetBoxCorner1=-512,360,0 		# Definition of the first corner.
		TargetBoxCorner2=512,-360,0 		# Definition of the second corner.
		KillForVictory=true 			# You have to kill it in order to win.
	Weapon= 					# `heal` has a weapon.
		Type=lazer 				# the weapontype is called `lazer`.
	Mobility= 					# the actor can move.
		Speed=90 				# its speed is 90 physical units/tick.
	Health= 					# `heal` has hitpoints.
		MaxHealth=1200 				# Maximum hitpoints are 1200.
	Regeneration= 					# Health regeneration.
		Amount=1 				# 1 HP...
		Time=5 					# ... per 5 ticks.
		TimeAfterHit=120 			# in case of damage, it takes 120 ticks (2 seconds) until the regeneration kicks in again.
	Physics= 					# `heal` can collide with other physical objects.
		Shape=Circle 				# It is shaped like a circle
		Size=300,300,200 			# The circle has a radius of 300 physical units and is 200 physical units tall.
	Playable= 					# `heal` is playable.
		Playable=yes 				# It's playable!
		Cost=20 				# It costs 20.
	Spawn= 						# The actor spawns objects...
		Occasion=Damage 			# ... when it gets damaged.
		Probability=0,5 			# Probability is 50% per hit.
		Count=10 				# Spawn 10 of those objects.
		Name=blood 				# The object is called `blood`.
		Type=PARTICLE 				# It is a particletype.
	Spawn= 						# The actor spawns objects...
		Occasion=Tick 				# ... every tick...
		Condition=IsMoving 			# ...if it is moving.
		Count=1 				# Spawn 1 of...
		Name=puff1 				# ... the object called `puff1`.
		Type=PARTICLE 				# `puff1` is a particletype.
		Offset=0,0,-1024 			# It spawns below the actor.
		Tick=3 					# `heal` spawns these particles every third tick.
	Spawn= 						# The actor spawns objects...
		Occasion=Death 				# ... when it dies.
		Condition=!IsFriendly 			# It should not be in the same team as the player.
		Count=1 				# Spawn one of the chosen object.
		Name=gold 				# The name of the object is `gold`.
		Type=ACTOR 				# It is a actortype.
	RevealsShroud= 					# `heal` reveals shroud.
		Range=8 				# It reveals everything in range of 8 (4 tiles).
		Interval=0 				# It influences the shroud every tick.
```