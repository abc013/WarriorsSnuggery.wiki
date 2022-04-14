_!!! parts of this guide may be outdated. This guide was written for Release 2.7. !!!_

_!!! references are made to [[Documentation]]. That page is always up to date. For releases, have a look at [[Rules]] to see how you can generate a Documentation for your specific version of Warrior's Snuggery. !!!_
# Introduction
Welcome to the modding guide of Warrior’s Snuggery. In here, you will find a brief summary of modding and how to do it. Please notice that most knowledge will come by doing practice, not by reading this guide. That’s why it does not investigate every feature but only the basics.

Furthermore, please note that currently, with every new version mods will probably break.

## Mods vs. the core game
Warrior's Snuggery uses all the content located in the folder `core` by default. You can consider that folder as required, always active "mod". All other mods (also called packages) are located in the `mods` folder. In there, you can find three example mods to look into and understand how they work.

But let's start from the beginning.
## Quick oversight
Basically every part of the game (apart from UI) can be modded. This includes Actors, Walls, Weapons, Particles, Spells, the Spelltree, Terrain, Pieces and Maps.
Okay, that's a long list. Let's just sort all those names a bit.
* Everything starts with *Terrain*. Terrain in Warrior's Snuggery is made of rectangular tiles.
* *Walls* can be put in between those rectangular tiles, blocking movement or sight.
* *Actors* are objects that live on the terrain and basically are everything from trees over money to the playable characters. They are not tiled in some way and can be placed freely.
* *Pieces* are prebuild rectangular structures that consist of Terrain, Walls and Actors (you can create one using the editor).
* They come in use while generating *Maps*. Maps are randomly generated worlds where pieces can also be put on.
* *Weapons* are of course the things that keep the action going. They behave like Actors regarding speed and positioning, but otherwise have nothing in common.
* *Particles* are only of aesthetic nature. They come in handy for creating neat effects.
* Finally *Spells* are used to affect certain properties of an actor. The *Spelltree* consists of all the spells the player can buy and cast.

## Rule files
Okay, now that we have all of the types together, where are those rules defined and how can you change them? Rules are defined in rule files. They are simple text files that can be edited with whatever you like.

All text files are built up in a specific way: On the first level of indentation, an ID or name is given. In the second one, properties are given to the object. In the third row, properties for that properties are set. For some rules, this can go on and on quite a while. (For more information, visit [[Rules]])

Confused? Let's look at some examples.
These lines define a tile:
```
1=
	Sprite=sand
	OverlapHeight=7
	EdgeSprite=sand_edges
	EdgeSpriteBounds=24,6
	CornerSprite=sand_corners
	CornerSpriteBounds=6,6
	Speed=1.1
```
As you can see, the first line is the `ID` for the tile (Sidenote: `ID`s only exist for Walls and Terrain. For all other types, strings may also be used). If you go ingame, you might find out that this specific tile is the sand tile (use the editor for that). While it looks complicated on first glance, I recommend taking a glance at the [[Documentation]] to get a clear oversight. Furthermore, the documentation gives you all the rules that you can use to modify the tile. For example, you can change sand to damage all actors that are on a sand tile! (take that, Anakin!)


Also, you may have noticed that there are different data types and constants, which are listed up [here](https://github.com/abc013/WarriorsSnuggery/wiki/Types-and-Constants). Conditions, which are used for rules as well, are displayed [here](https://github.com/abc013/WarriorsSnuggery/wiki/Conditions).


Okay, shall we have another example?
```
ninja_star=
	Reload=40
	MaxRange=15360
	PreparationDelay=10
	CooldownDelay=10
	Projectile=Bullet
		Texture=ninja_star
			Size=5,5
			Tick=2
		Speed=128
		MaxSpeed=128
		Inaccuracy=128
	Warheads=
		Damage=
			Damage=30
			Falloff=1.0, 0.1, 0.0
			RangeSteps=0, 512, 736
			ArmorModifiers=
				stone=0.5
				none=2
				magic=0.2
```
Okay, now that one looks different and a lot more complex. As you may have noticed, we are looking at a weapon right now (yes, that's right, that's a weapon). And what do we see there: A `Reload` value, as well as preparation and cooldown delays. If you think the player isn't strong enough yet, just go ahead and tune them down a bit... to something like `1` tick.

So, let's talk about the hierarchic structure here for a second. How do you know when you can set "subrules" in those rules? Again, have a look into the [[Documentation]]! For example, if you look up `Projectile`, you might find that the type is different. And if you look for that type, you can find all the rules that can be used to modify the Projectile! `Warheads` is a list of Warheads (obviously), which means you can go ahead and just add one warhead after another *and* modify each one of them to your liking! (If you are lazy, you can also just copy existing warheads)

A final one, and with less hierarchy.
```
shadowrunner_playable=
	Inherits=shadowrunner
	+World=
		ShowInEditor=false
	+Health=
		+MaxHealth=1300
		+StartHealth=900
	Playable=
		Cost=5
		Name=Shadow Runner
		InternalName=Shadow_Runner
		Description=Keeps lurking in the shadows.
		UnlockCost=150
		PlayerSwitchActor=playerswitch
```
You may be thinking, "Oh, that one looks different! There are strange '+' symbols in front of some rules." and "I can't find `Inherits` in the Documentation!", both of which are absolutely correct! `Inherits` tells the rule parser to get *all the rules* from an actor called `shadowrunner` (go ahead and search for it in the core game rules!) The `+` means that rules from before are overriden. For example, `shadowrunner` also declares `Health`. However, we want our player to feel super strong against those enemies (because otherwise they might feel insignificant)! This is why we need to override `Health` and their attributes `MaxHealth` and `StartHealth`. The Part `Playable` is used to tell the game that this actor can be chosen and played ingame by the player.


Okay, that's enough. Before we go and create our very own first mod though, we need to talk about your time managment.
## Testing and Cheats
Testing can be quite painful. Always having to restart the application, create a new game, then hopefully find what you are looking for. Chances are that you are wasting minutes of your precious life just for testing out your own rules.


Life gets easier by using [Cheats](https://github.com/abc013/WarriorsSnuggery/wiki/Cheat-commands), the ingame `Developer Mode` (in the Settings) and [[Command Line Arguments]]. All of those tools together with the editor should improve your workflow and safe some time (that you can then invest into more modding)!


For rules, sometimes the game log (located in `logs`) might give you the right trace. It warns you about strange `Inherits`, Overrides (`+`) or Removals (`-`)!
## Creating your own Mod
Okay, now that everything is explained, we are ready to create your own, personal, ground-breaking mod! Sadly, this part of the guide gets outdated a lot, which is why this part is a bit short. But I hope it helps nonetheless.


First, I would advise to copy one of the example mods and rename their folder and their names (located in `Rules.yaml`). Please also watch out that the mod name is replaced in all rule files. That is because the game needs to know where specific files are, which is why the package name is used to clearly identify e.g. images or sounds (Scroll down in [[Rules]] to get to know more about that).

`Rules.yaml` contains all the information a mod requires. It also states all the rule files and where to find them. Inspire yourself by looking into the `core`s `Rules.yaml`, where all of the possible categories are listed up with their respective rule files.

Now, you can begin. You don't have any limits. Go ahead and wildly write rules together, but always test before you wrote too much! Debugging can get tricky sometimes (for the lazy ones, you can also just copy rules together and try them out). You can always take a look at the [[Documentation]] for a tiny piece of information about the rules you are touching.


This was our Journey for now. I know that this guide is a bit too packed and small to cover all the details and this has to be improved, but *sigh*... time.