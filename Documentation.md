<html>
<body>
<h1 id="Table of Contents"> Table of Contents </h1>
<hr>

<ul>
<li><a href="#1. Actors">1. Actors</a></li>
<ul>
<li><a href="#Parts">Parts</a></li>
<ul>
<li><a href="#AnimatedSprite">AnimatedSprite</a></li>
<li><a href="#Armor">Armor</a></li>
<li><a href="#Bot">Bot</a></li>
<li><a href="#Collectable">Collectable</a></li>
<li><a href="#Health">Health</a></li>
<li><a href="#Hover">Hover</a></li>
<li><a href="#IdleSound">IdleSound</a></li>
<li><a href="#Light">Light</a></li>
<li><a href="#Mobile">Mobile</a></li>
<li><a href="#Motor">Motor</a></li>
<li><a href="#OpenScreen">OpenScreen</a></li>
<li><a href="#ParticleForce">ParticleForce</a></li>
<li><a href="#Physics">Physics</a></li>
<li><a href="#Playable">Playable</a></li>
<li><a href="#PlayerSwitch">PlayerSwitch</a></li>
<li><a href="#Portal">Portal</a></li>
<li><a href="#Regeneration">Regeneration</a></li>
<li><a href="#RevealsShroud">RevealsShroud</a></li>
<li><a href="#Spawn">Spawn</a></li>
<li><a href="#SpawnParticles">SpawnParticles</a></li>
<li><a href="#Sprite">Sprite</a></li>
<li><a href="#Targetable">Targetable</a></li>
<li><a href="#Weapon">Weapon</a></li>
<li><a href="#World">World</a></li>
</ul>
<li><a href="#SimplePhysics">SimplePhysics</a></li>
<li><a href="#BotBehaviors">BotBehaviors</a></li>
<ul>
<li><a href="#HitAndRun">HitAndRun</a></li>
<li><a href="#Moral">Moral</a></li>
<li><a href="#Moth">Moth</a></li>
<li><a href="#Panic">Panic</a></li>
<li><a href="#Soulless">Soulless</a></li>
</ul>
</ul>
<li><a href="#2. Particles">2. Particles</a></li>
<ul>
<li><a href="#ParticleSpawners">ParticleSpawners</a></li>
<ul>
<li><a href="#Area">Area</a></li>
<li><a href="#Line">Line</a></li>
<li><a href="#List">List</a></li>
<li><a href="#Point">Point</a></li>
</ul>
<li><a href="#Particle">Particle</a></li>
</ul>
<li><a href="#3. Weapons">3. Weapons</a></li>
<ul>
<li><a href="#WeaponType">WeaponType</a></li>
<li><a href="#Projectiles">Projectiles</a></li>
<ul>
<li><a href="#Beam">Beam</a></li>
<li><a href="#Bullet">Bullet</a></li>
<li><a href="#InstantHit">InstantHit</a></li>
<li><a href="#Magic">Magic</a></li>
<li><a href="#Splash">Splash</a></li>
</ul>
<li><a href="#Warheads">Warheads</a></li>
<ul>
<li><a href="#Actor">Actor</a></li>
<li><a href="#Damage">Damage</a></li>
<li><a href="#Force">Force</a></li>
<li><a href="#Particle">Particle</a></li>
<li><a href="#Screenshaker">Screenshaker</a></li>
<li><a href="#Smudge">Smudge</a></li>
<li><a href="#Sound">Sound</a></li>
<li><a href="#Spell">Spell</a></li>
</ul>
</ul>
<li><a href="#4. Terrain">4. Terrain</a></li>
<li><a href="#5. Walls">5. Walls</a></li>
<li><a href="#6. Maps">6. Maps</a></li>
<ul>
<li><a href="#MapType">MapType</a></li>
<li><a href="#NoiseMap">NoiseMap</a></li>
<li><a href="#Generators">Generators</a></li>
<ul>
<li><a href="#Grid">Grid</a></li>
<li><a href="#ImportantPiece">ImportantPiece</a></li>
<li><a href="#Path">Path</a></li>
<li><a href="#Piece">Piece</a></li>
<li><a href="#Terrain">Terrain</a></li>
</ul>
<li><a href="#WeatherEffect">WeatherEffect</a></li>
</ul>
<li><a href="#7. Spells">7. Spells</a></li>
<ul>
<li><a href="#SpellCaster">SpellCaster</a></li>
<li><a href="#Effect">Effect</a></li>
</ul>
<li><a href="#8. Trophies">8. Trophies</a></li>
<li><a href="#9. Sounds">9. Sounds</a></li>
</ul>

<h1 id="1. Actors"> 1. Actors </h1>
<hr>

<h2 id="Parts"> Parts </h2>
<hr>

<h3 id="AnimatedSprite"> AnimatedSprite </h3>
<hr>

This will add a sprite to an actor which will be rendered upon call.<br><br>


<table>

<tr>
<th style="background-color:#DDDDDD;" >Name</td>
<th style="background-color:#DDDDDD;" >Type</td>
<th style="background-color:#DDDDDD;" >Description</td>
<th style="background-color:#DDDDDD;" >Default Value</td>
</tr>

<tr>
<td>Name</td>
<td>PackageFile</td>
<td>Name of the texture file.<br><i style='color: #d22'>This field must be declared.</i></td>
<td>Not given</td>
</tr>

<tr>
<td>Dimensions</td>
<td>MPos</td>
<td>Size of a single frame.<br><i style='color: #d22'>This field must be declared.</i></td>
<td>0, 0</td>
</tr>

<tr>
<td>Facings</td>
<td>Integer</td>
<td>Count of facings that the animation has.</td>
<td>1</td>
</tr>

<tr>
<td>Tick</td>
<td>Integer</td>
<td>Frame rate (Speed of animation).</td>
<td>20</td>
</tr>

<tr>
<td>StartRandom</td>
<td>Boolean</td>
<td>If true, a random start frame of the animation will be picked.</td>
<td>False</td>
</tr>

<tr>
<td>Condition</td>
<td>Condition</td>
<td>Activate only by the following Condition.</td>
<td>Not given</td>
</tr>

<tr>
<td>Offset</td>
<td>CPos</td>
<td>Offset of the sprite.</td>
<td>0, 0, 0</td>
</tr>

<tr>
<td>UseAsPreview</td>
<td>Boolean</td>
<td>Use Sprite as preview in e.g. the editor.</td>
<td>False</td>
</tr>

<tr>
<td>Color</td>
<td>Color</td>
<td>Color to multiply the sprite with.</td>
<td>1, 1, 1, 1</td>
</tr>

<tr>
<td>ColorVariation</td>
<td>Color</td>
<td>Random Color to add to the sprite.<br>Alpha will not be applied.</td>
<td>0, 0, 0, 1</td>
</tr>

<tr>
<td>IgnoreAmbience</td>
<td>Boolean</td>
<td>Determines whether to ignore ambient light.<br>This can be used for 'glow in the dark' effects.</td>
<td>False</td>
</tr>
</table>


<h3 id="Armor"> Armor </h3>
<hr>

This part enables actors to have armor.<br><br>


<table>

<tr>
<th style="background-color:#DDDDDD;" >Name</td>
<th style="background-color:#DDDDDD;" >Type</td>
<th style="background-color:#DDDDDD;" >Description</td>
<th style="background-color:#DDDDDD;" >Default Value</td>
</tr>

<tr>
<td>Name</td>
<td>String</td>
<td>Name of the armor.<br><i style='color: #d22'>This field must be declared.</i></td>
<td>Not given</td>
</tr>
</table>


<h3 id="Bot"> Bot </h3>
<hr>

Attach this to the actor type to activate bot functions.<br><br>


<table>

<tr>
<th style="background-color:#DDDDDD;" >Name</td>
<th style="background-color:#DDDDDD;" >Type</td>
<th style="background-color:#DDDDDD;" >Description</td>
<th style="background-color:#DDDDDD;" >Default Value</td>
</tr>

<tr>
<td>Behavior</td>
<td>BotBehaviorType</td>
<td>Behavior of the bot.<br><i style='color: #d22'>This field must be declared.</i></td>
<td>Not given</td>
</tr>
</table>


<h3 id="Collectable"> Collectable </h3>
<hr>

Attach to an actor to make it trigger an effect when an actor gets near.<br><br>


<table>

<tr>
<th style="background-color:#DDDDDD;" >Name</td>
<th style="background-color:#DDDDDD;" >Type</td>
<th style="background-color:#DDDDDD;" >Description</td>
<th style="background-color:#DDDDDD;" >Default Value</td>
</tr>

<tr>
<td>Type</td>
<td>CollectableType</td>
<td>Available options: NONE, MONEY, HEALTH, MANA, TEXT, KEY, TROPHY, LIFE<br></td>
<td>NONE</td>
</tr>

<tr>
<td>Radius</td>
<td>Integer</td>
<td>Scanradius for triggering.</td>
<td>512</td>
</tr>

<tr>
<td>MultipleActivations</td>
<td>Boolean</td>
<td>Allow multiple activations.</td>
<td>False</td>
</tr>

<tr>
<td>KillsSelf</td>
<td>Boolean</td>
<td>Trigger kills itself upon collection.</td>
<td>False</td>
</tr>

<tr>
<td>Duration</td>
<td>Integer</td>
<td>Time until the trigger can be reactivated again.<br>If set to negative value, the actor has to leave and enter the radius to activate again.</td>
<td>-1</td>
</tr>

<tr>
<td>OnlyByPlayer</td>
<td>Boolean</td>
<td>Activate only by Player.</td>
<td>False</td>
</tr>

<tr>
<td>Condition</td>
<td>Condition</td>
<td>Activate only by the following Condition.</td>
<td>Not given</td>
</tr>

<tr>
<td>ParticleSpawner</td>
<td>ParticleSpawner</td>
<td>Spawn particles when triggered.</td>
<td>Not given</td>
</tr>

<tr>
<td>Sound</td>
<td>SoundType</td>
<td>Play sound when triggered.</td>
<td>Not given</td>
</tr>

<tr>
<td>Value</td>
<td>Integer</td>
<td>Value field for the effect.<br>MONEY: amount of money.<br>MANA: amount of mana.<br>TEXT: display duration of the text.</td>
<td>0</td>
</tr>

<tr>
<td>Text</td>
<td>String[]</td>
<td>Text lines for the effect.<br>Commas are used to separate the lines.<br>TEXT: text that gets displayed.<br>TROPHY: name of the trophy.</td>
<td>Not given</td>
</tr>
</table>


<h3 id="Health"> Health </h3>
<hr>

Attach this to an actor to make it vulnerable and to have health.<br><br>


<table>

<tr>
<th style="background-color:#DDDDDD;" >Name</td>
<th style="background-color:#DDDDDD;" >Type</td>
<th style="background-color:#DDDDDD;" >Description</td>
<th style="background-color:#DDDDDD;" >Default Value</td>
</tr>

<tr>
<td>MaxHealth</td>
<td>Integer</td>
<td>Maximal Health to archive.<br><i style='color: #d22'>This field must be declared.</i></td>
<td>0</td>
</tr>

<tr>
<td>StartHealth</td>
<td>Integer</td>
<td>Health when the actor is spawned.</td>
<td>0</td>
</tr>

<tr>
<td>ImmuneToVampirism</td>
<td>Boolean</td>
<td>Determines whether damage dealt to this actor can be received by another.</td>
<td>True</td>
</tr>
</table>


<h3 id="Hover"> Hover </h3>
<hr>

Allows an actor to hover above the ground.<br><br>


<table>

<tr>
<th style="background-color:#DDDDDD;" >Name</td>
<th style="background-color:#DDDDDD;" >Type</td>
<th style="background-color:#DDDDDD;" >Description</td>
<th style="background-color:#DDDDDD;" >Default Value</td>
</tr>

<tr>
<td>Height</td>
<td>Integer</td>
<td>Default height of the actor.<br><i style='color: #d22'>This field must be declared.</i></td>
<td>0</td>
</tr>

<tr>
<td>Hover</td>
<td>Integer</td>
<td>Hovering strength.<br>This will create a hover-effect for flying actors.</td>
<td>0</td>
</tr>

<tr>
<td>HoverSpeed</td>
<td>Integer</td>
<td>Hovering speed.<br>If set lower, the hover frequency decreases.</td>
<td>32</td>
</tr>
</table>


<h3 id="IdleSound"> IdleSound </h3>
<hr>

Plays a sound while the actor is alive.<br><br>


<table>

<tr>
<th style="background-color:#DDDDDD;" >Name</td>
<th style="background-color:#DDDDDD;" >Type</td>
<th style="background-color:#DDDDDD;" >Description</td>
<th style="background-color:#DDDDDD;" >Default Value</td>
</tr>

<tr>
<td>Sound</td>
<td>SoundType</td>
<td>Sound to use.<br><i style='color: #d22'>This field must be declared.</i></td>
<td>Not given</td>
</tr>
</table>


<h3 id="Light"> Light </h3>
<hr>

This will add a light sprite to an actor. This means that the given sprite is rendered as light.<br><br>


<table>

<tr>
<th style="background-color:#DDDDDD;" >Name</td>
<th style="background-color:#DDDDDD;" >Type</td>
<th style="background-color:#DDDDDD;" >Description</td>
<th style="background-color:#DDDDDD;" >Default Value</td>
</tr>

<tr>
<td>Name</td>
<td>PackageFile</td>
<td>Name of the texture file.<br><i style='color: #d22'>This field must be declared.</i></td>
<td>Not given</td>
</tr>

<tr>
<td>Condition</td>
<td>Condition</td>
<td>Activate only by the following Condition.</td>
<td>Not given</td>
</tr>

<tr>
<td>Offset</td>
<td>CPos</td>
<td>Offset of the sprite.</td>
<td>0, 0, 0</td>
</tr>

<tr>
<td>Scale</td>
<td>Float</td>
<td>Scale of the sprite.</td>
<td>1</td>
</tr>

<tr>
<td>Color</td>
<td>Color</td>
<td>Color to multiply the sprite with.</td>
<td>1, 1, 1, 1</td>
</tr>

<tr>
<td>ColorVariation</td>
<td>Color</td>
<td>Random Color to add to the sprite.<br>Alpha will not be applied.</td>
<td>0, 0, 0, 1</td>
</tr>

<tr>
<td>FluctuationStrength</td>
<td>Float</td>
<td>Strength of Light fluctuation. The stronger, the weaker the light can get.</td>
<td>0</td>
</tr>

<tr>
<td>FluctuationStrengthRandomness</td>
<td>Float</td>
<td>Apply randomness to the color strength to get a more natural look.</td>
<td>0</td>
</tr>

<tr>
<td>FluctuationSpeed</td>
<td>Integer</td>
<td>Frequency of the light fluctuation in ticks.</td>
<td>0</td>
</tr>

<tr>
<td>FluctuationSpeedRandomness</td>
<td>Float</td>
<td>Apply random ticks to the Frequency to get a more natural look.</td>
<td>0</td>
</tr>

<tr>
<td>ConsiderWorldAmbient</td>
<td>Boolean</td>
<td>Consider world ambient when lighting.<br>This means that this light ist weaker if world ambient is bright and stronger if the world ambient is dark.</td>
<td>True</td>
</tr>
</table>


<h3 id="Mobile"> Mobile </h3>
<hr>

Attach this to an actor to activate mobility features.<br><br>


<table>

<tr>
<th style="background-color:#DDDDDD;" >Name</td>
<th style="background-color:#DDDDDD;" >Type</td>
<th style="background-color:#DDDDDD;" >Description</td>
<th style="background-color:#DDDDDD;" >Default Value</td>
</tr>

<tr>
<td>Friction</td>
<td>Float</td>
<td>Friction when being on ground.</td>
<td>0.5</td>
</tr>

<tr>
<td>AirFriction</td>
<td>Float</td>
<td>Friction when being in air.</td>
<td>0.05</td>
</tr>

<tr>
<td>CanFly</td>
<td>Boolean</td>
<td>Actor can stay in air.<br>When setting this to true, Gravity will not be used.</td>
<td>False</td>
</tr>

<tr>
<td>Gravity</td>
<td>CPos</td>
<td>Gravity to apply while in air.<br>Gravity will not be applied when CanFly is the to true.</td>
<td>0, 0, -9</td>
</tr>

<tr>
<td>Sound</td>
<td>SoundType</td>
<td>Sound to be played while moving.</td>
<td>Not given</td>
</tr>
</table>


<h3 id="Motor"> Motor </h3>
<hr>

Attach this to an actor to allow self-propelled movement.<br><br>
This part requires the Mobile part to work.<br><br>


<table>

<tr>
<th style="background-color:#DDDDDD;" >Name</td>
<th style="background-color:#DDDDDD;" >Type</td>
<th style="background-color:#DDDDDD;" >Description</td>
<th style="background-color:#DDDDDD;" >Default Value</td>
</tr>

<tr>
<td>Speed</td>
<td>Integer</td>
<td>Speed of the Actor.<br>This is unused currently. Modify Acceleration and Mobile's Friction values instead to regulate speed.</td>
<td>0</td>
</tr>

<tr>
<td>PreparationDelay</td>
<td>Integer</td>
<td>Time it takes to prepare for moving.</td>
<td>0</td>
</tr>

<tr>
<td>CooldownDelay</td>
<td>Integer</td>
<td>Time it takes to cool down before being able to do something else.</td>
<td>0</td>
</tr>

<tr>
<td>Acceleration</td>
<td>Integer</td>
<td>Acceleration of the Actor. If 0, Speed is used.</td>
<td>0</td>
</tr>

<tr>
<td>HeightAcceleration</td>
<td>Integer</td>
<td>Acceleration to use for the vertical axis.</td>
<td>0</td>
</tr>
</table>


<h3 id="OpenScreen"> OpenScreen </h3>
<hr>

Attach to an actor to open a screen when an actor gets near.<br><br>


<table>

<tr>
<th style="background-color:#DDDDDD;" >Name</td>
<th style="background-color:#DDDDDD;" >Type</td>
<th style="background-color:#DDDDDD;" >Description</td>
<th style="background-color:#DDDDDD;" >Default Value</td>
</tr>

<tr>
<td>Type</td>
<td>ScreenType</td>
<td>Available options: NEW_STORY_GAME, NEW_NORMAL_GAME, SPELL_SHOP, ACTOR_SHOP, LIFE_SHOP, TROPHY_COLLECTION, CREDITS<br></td>
<td>TROPHY_COLLECTION</td>
</tr>

<tr>
<td>Radius</td>
<td>Integer</td>
<td>Scanradius for triggering.</td>
<td>512</td>
</tr>

<tr>
<td>Pause</td>
<td>Boolean</td>
<td>Determines whether to pause the game.</td>
<td>True</td>
</tr>

<tr>
<td>OnlyByPlayer</td>
<td>Boolean</td>
<td>Activate only by Player.</td>
<td>False</td>
</tr>

<tr>
<td>Condition</td>
<td>Condition</td>
<td>Activate only by the following Condition.</td>
<td>Not given</td>
</tr>
</table>


<h3 id="ParticleForce"> ParticleForce </h3>
<hr>

<table>

<tr>
<th style="background-color:#DDDDDD;" >Name</td>
<th style="background-color:#DDDDDD;" >Type</td>
<th style="background-color:#DDDDDD;" >Description</td>
<th style="background-color:#DDDDDD;" >Default Value</td>
</tr>

<tr>
<td>AffectedTypes</td>
<td>ParticleType[]</td>
<td>Only affect particles of the types given here.<br>If empty, all will be affected.</td>
<td>Not given</td>
</tr>

<tr>
<td>ForceType</td>
<td>ParticleForceType</td>
<td>Available options: FORCE, TURBULENCE, DRAG, VORTEX<br></td>
<td>FORCE</td>
</tr>

<tr>
<td>Strength</td>
<td>Float</td>
<td>Strength of the force.</td>
<td>1</td>
</tr>

<tr>
<td>UseHeight</td>
<td>Boolean</td>
<td>Also calculate height differences.</td>
<td>True</td>
</tr>

<tr>
<td>MaxRange</td>
<td>Integer</td>
<td>Maximum range of the force.</td>
<td>0</td>
</tr>

<tr>
<td>MinRange</td>
<td>Integer</td>
<td>Minimum range of the force.</td>
<td>0</td>
</tr>

<tr>
<td>AffectRotation</td>
<td>Boolean</td>
<td>Force will also affect rotation.</td>
<td>False</td>
</tr>

<tr>
<td>AffectOnlyWhenPlayer</td>
<td>Boolean</td>
<td>Determines whether the force should only applied if the actor is a player.</td>
<td>False</td>
</tr>
</table>


<h3 id="Physics"> Physics </h3>
<hr>

Attach this to an actor so it can collide with other actors. For further information, please look for SimplePhysics.<br><br>


<table>

<tr>
<th style="background-color:#DDDDDD;" >Name</td>
<th style="background-color:#DDDDDD;" >Type</td>
<th style="background-color:#DDDDDD;" >Description</td>
<th style="background-color:#DDDDDD;" >Default Value</td>
</tr>

<tr>
<td>Type</td>
<td>SimplePhysicsType</td>
<td>Type of physics to use.<br><i style='color: #d22'>This field must be declared.</i></td>
<td>Not given</td>
</tr>
</table>


<h3 id="Playable"> Playable </h3>
<hr>

Attach this to an actor to make it playable by the player.<br><br>


<table>

<tr>
<th style="background-color:#DDDDDD;" >Name</td>
<th style="background-color:#DDDDDD;" >Type</td>
<th style="background-color:#DDDDDD;" >Description</td>
<th style="background-color:#DDDDDD;" >Default Value</td>
</tr>

<tr>
<td>Unlocked</td>
<td>Boolean</td>
<td>When true, this actor is unlocked from the beginning of the Game.</td>
<td>False</td>
</tr>

<tr>
<td>UnlockCost</td>
<td>Integer</td>
<td>Cost to unlock this actor.</td>
<td>0</td>
</tr>

<tr>
<td>Cost</td>
<td>Integer</td>
<td>Cost to change to this actor.</td>
<td>0</td>
</tr>

<tr>
<td>Name</td>
<td>String</td>
<td>Displayed name of the actor.</td>
<td>Not given</td>
</tr>

<tr>
<td>ShortDescription</td>
<td>String[]</td>
<td>Description of the actor as shown in the tooltip ingame.</td>
<td>Not given</td>
</tr>

<tr>
<td>Description</td>
<td>String[]</td>
<td>Description of the actor in the actor shop.</td>
<td>Not given</td>
</tr>

<tr>
<td>PlayerSwitchActor</td>
<td>String</td>
<td>Determines an actor that is used when switching to another actor.<br>When left empty, the switch to the next actor will be instant.</td>
<td></td>
</tr>
</table>


<h3 id="PlayerSwitch"> PlayerSwitch </h3>
<hr>

Determines whether this is an actor used for switching to another actor.<br><br>
Please note that to change actor, the transition actor has to be dead or the switchDuration is completed.<br><br>


<table>

<tr>
<th style="background-color:#DDDDDD;" >Name</td>
<th style="background-color:#DDDDDD;" >Type</td>
<th style="background-color:#DDDDDD;" >Description</td>
<th style="background-color:#DDDDDD;" >Default Value</td>
</tr>

<tr>
<td>SwitchDuration</td>
<td>Integer</td>
<td>Time it takes to switch actor in ticks.</td>
<td>120</td>
</tr>
</table>


<h3 id="Portal"> Portal </h3>
<hr>

Attach to an actor to make it trigger a level transfer when an actor gets near.<br><br>


<table>

<tr>
<th style="background-color:#DDDDDD;" >Name</td>
<th style="background-color:#DDDDDD;" >Type</td>
<th style="background-color:#DDDDDD;" >Description</td>
<th style="background-color:#DDDDDD;" >Default Value</td>
</tr>

<tr>
<td>Type</td>
<td>PortalType</td>
<td>Available options: NEXT_LEVEL, TUTORIAL_LEVEL, MAIN_LEVEL, MAINMENU_LEVEL<br></td>
<td>NEXT_LEVEL</td>
</tr>

<tr>
<td>Radius</td>
<td>Integer</td>
<td>Scanradius for triggering.</td>
<td>512</td>
</tr>

<tr>
<td>Instant</td>
<td>Boolean</td>
<td>Determines whether to skip the win screen and continue immediately.</td>
<td>False</td>
</tr>

<tr>
<td>IncreaseLevel</td>
<td>Boolean</td>
<td>Determines whether to increase the level number.</td>
<td>False</td>
</tr>

<tr>
<td>OnlyByPlayer</td>
<td>Boolean</td>
<td>Activate only by Player.</td>
<td>False</td>
</tr>

<tr>
<td>Condition</td>
<td>Condition</td>
<td>Activate only by the following Condition.</td>
<td>Not given</td>
</tr>
</table>


<h3 id="Regeneration"> Regeneration </h3>
<hr>

Activates health regeneration features.<br><br>
The health rule is required for this.<br><br>


<table>

<tr>
<th style="background-color:#DDDDDD;" >Name</td>
<th style="background-color:#DDDDDD;" >Type</td>
<th style="background-color:#DDDDDD;" >Description</td>
<th style="background-color:#DDDDDD;" >Default Value</td>
</tr>

<tr>
<td>Amount</td>
<td>Integer</td>
<td>Amount of HP the player gets.</td>
<td>0</td>
</tr>

<tr>
<td>Time</td>
<td>Integer</td>
<td>Time between the regeneration steps.</td>
<td>0</td>
</tr>

<tr>
<td>TimeAfterHit</td>
<td>Integer</td>
<td>Time between the regeneration step after a hit.</td>
<td>0</td>
</tr>
</table>


<h3 id="RevealsShroud"> RevealsShroud </h3>
<hr>

Adds a weapon to the object.<br><br>
IMPORTANT NOTE: Currently, shroud is only supported for teams 0-9. If you use higher team values, the game will crash!<br><br>


<table>

<tr>
<th style="background-color:#DDDDDD;" >Name</td>
<th style="background-color:#DDDDDD;" >Type</td>
<th style="background-color:#DDDDDD;" >Description</td>
<th style="background-color:#DDDDDD;" >Default Value</td>
</tr>

<tr>
<td>Range</td>
<td>Integer</td>
<td>Range of revealing shroud.<br>Given in half terrain dimension. (2 = 1 terrain size)</td>
<td>0</td>
</tr>

<tr>
<td>Interval</td>
<td>Integer</td>
<td>Interval in which the game should check for revealled shroud by this actor.</td>
<td>0</td>
</tr>
</table>


<h3 id="Spawn"> Spawn </h3>
<hr>

Spawns objects when the object takes damage.<br><br>
Without the health rule, this rule is useless.<br><br>


<table>

<tr>
<th style="background-color:#DDDDDD;" >Name</td>
<th style="background-color:#DDDDDD;" >Type</td>
<th style="background-color:#DDDDDD;" >Description</td>
<th style="background-color:#DDDDDD;" >Default Value</td>
</tr>

<tr>
<td>Probability</td>
<td>Float</td>
<td>Probability that the object will be spawned.</td>
<td>1</td>
</tr>

<tr>
<td>Count</td>
<td>Integer</td>
<td>Count of spawned objects.</td>
<td>0</td>
</tr>

<tr>
<td>Tick</td>
<td>Integer</td>
<td>Time distance between spawn of the objects in ticks.<br>Used for the TICK occasion.</td>
<td>0</td>
</tr>

<tr>
<td>Name</td>
<td>String</td>
<td>Name of the object.</td>
<td>Not given</td>
</tr>

<tr>
<td>InheritsTeam</td>
<td>Boolean</td>
<td>Object will inherit Team from the dead object.</td>
<td>False</td>
</tr>

<tr>
<td>InheritsBot</td>
<td>Boolean</td>
<td>Object will inherit Bot from the dead object.</td>
<td>False</td>
</tr>

<tr>
<td>Type</td>
<td>SpawnPartTypes</td>
<td>Available options: ACTOR, WEAPON, NONE<br></td>
<td>NONE</td>
</tr>

<tr>
<td>Condition</td>
<td>Condition</td>
<td>Condition to spawn.</td>
<td>Not given</td>
</tr>

<tr>
<td>Occasion</td>
<td>Occasion</td>
<td>Available options: DAMAGE, DEATH, TICK<br></td>
<td>TICK</td>
</tr>

<tr>
<td>Offset</td>
<td>CPos</td>
<td>Offset from the center of idling object where the objects spawn.<br>Z-coordinate will be used for height.</td>
<td>0, 0, 0</td>
</tr>

<tr>
<td>Radius</td>
<td>Integer</td>
<td>Radius in which the objects get spawned randomly.<br>If set to 0, physics radius will be used when possible.</td>
<td>0</td>
</tr>

<tr>
<td>DamageThreshold</td>
<td>Integer</td>
<td>Threshold for damage concerning the DAMAGE occasion.</td>
<td>2</td>
</tr>

<tr>
<td>Sound</td>
<td>SoundType</td>
<td>Sound to play when spawning.</td>
<td>Not given</td>
</tr>

<tr>
<td>AtCenter</td>
<td>Boolean</td>
<td>Spawn object at center of actor, not random.</td>
<td>False</td>
</tr>
</table>


<h3 id="SpawnParticles"> SpawnParticles </h3>
<hr>

Spawns objects when the object takes damage.<br><br>
Without the health rule, this rule is useless.<br><br>


<table>

<tr>
<th style="background-color:#DDDDDD;" >Name</td>
<th style="background-color:#DDDDDD;" >Type</td>
<th style="background-color:#DDDDDD;" >Description</td>
<th style="background-color:#DDDDDD;" >Default Value</td>
</tr>

<tr>
<td>Particles</td>
<td>ParticleSpawner</td>
<td>Particles to emit when spawning.</td>
<td>Not given</td>
</tr>

<tr>
<td>Condition</td>
<td>Condition</td>
<td>Condition to spawn.</td>
<td>Not given</td>
</tr>

<tr>
<td>Occasion</td>
<td>Occasion</td>
<td>Available options: DAMAGE, DEATH, TICK<br></td>
<td>TICK</td>
</tr>

<tr>
<td>DamageThreshold</td>
<td>Integer</td>
<td>Threshold for damage concerning the DAMAGE occasion.</td>
<td>0</td>
</tr>

<tr>
<td>Tick</td>
<td>Integer</td>
<td>Time distance between spawn of the particles in ticks.<br>Used for the TICK occasion.</td>
<td>0</td>
</tr>
</table>


<h3 id="Sprite"> Sprite </h3>
<hr>

This will add a sprite to an actor which will be rendered upon call.<br><br>


<table>

<tr>
<th style="background-color:#DDDDDD;" >Name</td>
<th style="background-color:#DDDDDD;" >Type</td>
<th style="background-color:#DDDDDD;" >Description</td>
<th style="background-color:#DDDDDD;" >Default Value</td>
</tr>

<tr>
<td>Name</td>
<td>PackageFile</td>
<td>Name of the texture file.<br><i style='color: #d22'>This field must be declared.</i></td>
<td>Not given</td>
</tr>

<tr>
<td>Dimensions</td>
<td>MPos</td>
<td>Size of a single frame.<br><i style='color: #d22'>This field must be declared.</i></td>
<td>0, 0</td>
</tr>

<tr>
<td>Facings</td>
<td>Integer</td>
<td>Count of facings that the sprite has.</td>
<td>1</td>
</tr>

<tr>
<td>Condition</td>
<td>Condition</td>
<td>Activate only by the following Condition.</td>
<td>Not given</td>
</tr>

<tr>
<td>Offset</td>
<td>CPos</td>
<td>Offset of the sprite.</td>
<td>0, 0, 0</td>
</tr>

<tr>
<td>Random</td>
<td>Boolean</td>
<td>use a random image in the sprite sequence.</td>
<td>False</td>
</tr>

<tr>
<td>UseAsPreview</td>
<td>Boolean</td>
<td>Use Sprite as preview in e.g. the editor.</td>
<td>False</td>
</tr>

<tr>
<td>Color</td>
<td>Color</td>
<td>Color to multiply the sprite with.</td>
<td>1, 1, 1, 1</td>
</tr>

<tr>
<td>ColorVariation</td>
<td>Color</td>
<td>Random Color to add to the sprite.<br>Alpha will not be applied.</td>
<td>0, 0, 0, 1</td>
</tr>

<tr>
<td>IgnoreAmbience</td>
<td>Boolean</td>
<td>Determines whether to ignore ambient light.<br>This can be used for 'glow in the dark' effects.</td>
<td>False</td>
</tr>
</table>


<h3 id="Targetable"> Targetable </h3>
<hr>

Attach this to the actor type to make it targetable by the player.<br><br>


<table>

<tr>
<th style="background-color:#DDDDDD;" >Name</td>
<th style="background-color:#DDDDDD;" >Type</td>
<th style="background-color:#DDDDDD;" >Description</td>
<th style="background-color:#DDDDDD;" >Default Value</td>
</tr>

<tr>
<td>TargetBoxCorner1</td>
<td>CPos</td>
<td>Up-left-corner of the selection box for possible targets.</td>
<td>-256, 256, 0</td>
</tr>

<tr>
<td>TargetBoxCorner2</td>
<td>CPos</td>
<td>Down-right-corner of the selection box for possible targets.</td>
<td>256, -256, 0</td>
</tr>
</table>


<h3 id="Weapon"> Weapon </h3>
<hr>

Adds a weapon to the object.<br><br>


<table>

<tr>
<th style="background-color:#DDDDDD;" >Name</td>
<th style="background-color:#DDDDDD;" >Type</td>
<th style="background-color:#DDDDDD;" >Description</td>
<th style="background-color:#DDDDDD;" >Default Value</td>
</tr>

<tr>
<td>Type</td>
<td>WeaponType</td>
<td>Name of the weapon.<br><i style='color: #d22'>This field must be declared.</i></td>
<td>Not given</td>
</tr>

<tr>
<td>Offset</td>
<td>CPos</td>
<td>Offset of the shoot point relative to the object's center.<br>Z-Coordinate will be used for height.</td>
<td>0, 0, 0</td>
</tr>

<tr>
<td>AllowMoving</td>
<td>Boolean</td>
<td>Determines whether to allow moving while firing.</td>
<td>False</td>
</tr>
</table>


<h3 id="World"> World </h3>
<hr>

Basic information about the object.<br><br>


<table>

<tr>
<th style="background-color:#DDDDDD;" >Name</td>
<th style="background-color:#DDDDDD;" >Type</td>
<th style="background-color:#DDDDDD;" >Description</td>
<th style="background-color:#DDDDDD;" >Default Value</td>
</tr>

<tr>
<td>ShowDamage</td>
<td>Boolean</td>
<td>When true, the actor will show a damage text.</td>
<td>False</td>
</tr>

<tr>
<td>CanTrigger</td>
<td>Boolean</td>
<td>When true, the actor will be able to trigger other objects.</td>
<td>False</td>
</tr>

<tr>
<td>KillForVictory</td>
<td>Boolean</td>
<td>Determines whether this actor needs to be killed in order to win a match.</td>
<td>False</td>
</tr>

<tr>
<td>Hideable</td>
<td>Boolean</td>
<td>Hides the actor when the cursor/player is behind it so the player can see more.</td>
<td>False</td>
</tr>

<tr>
<td>VisibilityBox</td>
<td>MPos</td>
<td>Size of the visbility box.<br>This is used to determine when to hide the actor after it is out of sight.</td>
<td>512, 512</td>
</tr>

<tr>
<td>VisibilityBoxOffset</td>
<td>CPos</td>
<td>offset of the visibility box.<br>This is used to determine when to hide the actor after it is out of sight.</td>
<td>0, 0, 0</td>
</tr>

<tr>
<td>ShowInEditor</td>
<td>Boolean</td>
<td>Adds this actor the the selection list in the editor.</td>
<td>True</td>
</tr>

<tr>
<td>SpawnDelay</td>
<td>Integer</td>
<td>Amount of time to pass until the actor is fully spawned.<br>If you want to have a spawn animation, you need to set this to the desired delay.</td>
<td>0</td>
</tr>

<tr>
<td>DespawnDelay</td>
<td>Integer</td>
<td>Amount of time to pass until the actor is fully disposed.<br>If you want to have a despawn/death animation, you need to set this to the desired delay.</td>
<td>0</td>
</tr>
</table>



<h2 id="SimplePhysics"> SimplePhysics </h2>
<hr>

<table>

<tr>
<th style="background-color:#DDDDDD;" >Name</td>
<th style="background-color:#DDDDDD;" >Type</td>
<th style="background-color:#DDDDDD;" >Description</td>
<th style="background-color:#DDDDDD;" >Default Value</td>
</tr>

<tr>
<td>Shape</td>
<td>Shape</td>
<td>Available options: CIRCLE, RECTANGLE, LINE, NONE<br></td>
<td>CIRCLE</td>
</tr>

<tr>
<td>Boundaries</td>
<td>CPos</td>
<td>Physics radius boundaries.<br>For LINE shape: either X or Y has to be 0.<br>For CIRCLE shape: X and Y must be equal.</td>
<td>0, 0, 0</td>
</tr>

<tr>
<td>Offset</td>
<td>CPos</td>
<td>Offset based of the position of the object the physics are attached to.<br>Z-Coordinate is used for height.</td>
<td>0, 0, 0</td>
</tr>
</table>


<h2 id="BotBehaviors"> BotBehaviors </h2>
<hr>

<h3 id="HitAndRun"> HitAndRun </h3>
<hr>

Type that aims to reproduce a "hit and run" technique.<br><br>



<h3 id="Moral"> Moral </h3>
<hr>

Type uses a moral system to determine its strategy.<br><br>



<h3 id="Moth"> Moth </h3>
<hr>

Type that aims to reproduce moth behavior.<br><br>



<h3 id="Panic"> Panic </h3>
<hr>

Type that aims to reproduce moth behavior.<br><br>



<h3 id="Soulless"> Soulless </h3>
<hr>

Type that shows no self-initialized behavior at all.<br><br>





<h1 id="2. Particles"> 2. Particles </h1>
<hr>

<h2 id="ParticleSpawners"> ParticleSpawners </h2>
<hr>

<h3 id="Area"> Area </h3>
<hr>

Spawns all particles in an defined area.<br><br>


<table>

<tr>
<th style="background-color:#DDDDDD;" >Name</td>
<th style="background-color:#DDDDDD;" >Type</td>
<th style="background-color:#DDDDDD;" >Description</td>
<th style="background-color:#DDDDDD;" >Default Value</td>
</tr>

<tr>
<td>Type</td>
<td>ParticleType</td>
<td>Type of particle to spawn.</td>
<td>Not given</td>
</tr>

<tr>
<td>Count</td>
<td>Integer</td>
<td>Particle count.</td>
<td>1</td>
</tr>

<tr>
<td>Radius</td>
<td>Integer</td>
<td>Radius for spawn area.</td>
<td>0</td>
</tr>

<tr>
<td>AreaType</td>
<td>ParticleAreaSpawnType</td>
<td>Available options: RANDOM, CIRCLE, BOX<br></td>
<td>RANDOM</td>
</tr>

<tr>
<td>Offset</td>
<td>CPos</td>
<td>Offset of the spawning point.</td>
<td>0, 0, 0</td>
</tr>

<tr>
<td>InitialVelocity</td>
<td>CPos</td>
<td>Initial velocity of the particles.</td>
<td>0, 0, 0</td>
</tr>
</table>


<h3 id="Line"> Line </h3>
<hr>

Spawns all particles in a line.<br><br>


<table>

<tr>
<th style="background-color:#DDDDDD;" >Name</td>
<th style="background-color:#DDDDDD;" >Type</td>
<th style="background-color:#DDDDDD;" >Description</td>
<th style="background-color:#DDDDDD;" >Default Value</td>
</tr>

<tr>
<td>Type</td>
<td>ParticleType</td>
<td>Type of particle to spawn.</td>
<td>Not given</td>
</tr>

<tr>
<td>Count</td>
<td>Integer</td>
<td>Particle count.</td>
<td>1</td>
</tr>

<tr>
<td>Radius</td>
<td>Integer</td>
<td>Radius for spawn line.</td>
<td>0</td>
</tr>

<tr>
<td>Angle</td>
<td>Integer</td>
<td>Angle of line in degrees.</td>
<td>0</td>
</tr>

<tr>
<td>Offset</td>
<td>CPos</td>
<td>Offset of the spawning point.</td>
<td>0, 0, 0</td>
</tr>

<tr>
<td>InitialVelocity</td>
<td>CPos</td>
<td>Initial velocity of the particles.</td>
<td>0, 0, 0</td>
</tr>
</table>


<h3 id="List"> List </h3>
<hr>

Contains a list of ParticleSpawners.<br><br>


<table>

<tr>
<th style="background-color:#DDDDDD;" >Name</td>
<th style="background-color:#DDDDDD;" >Type</td>
<th style="background-color:#DDDDDD;" >Description</td>
<th style="background-color:#DDDDDD;" >Default Value</td>
</tr>

<tr>
<td>Spawners</td>
<td>ParticleSpawner[]</td>
<td>List of ParticleSpawners.</td>
<td>Not given</td>
</tr>
</table>


<h3 id="Point"> Point </h3>
<hr>

Spawns all particles at one point.<br><br>


<table>

<tr>
<th style="background-color:#DDDDDD;" >Name</td>
<th style="background-color:#DDDDDD;" >Type</td>
<th style="background-color:#DDDDDD;" >Description</td>
<th style="background-color:#DDDDDD;" >Default Value</td>
</tr>

<tr>
<td>Type</td>
<td>ParticleType</td>
<td>Type of particle to spawn.</td>
<td>Not given</td>
</tr>

<tr>
<td>Count</td>
<td>Integer</td>
<td>Particle count.</td>
<td>1</td>
</tr>

<tr>
<td>Offset</td>
<td>CPos</td>
<td>Offset of the spawning point.</td>
<td>0, 0, 0</td>
</tr>

<tr>
<td>InitialVelocity</td>
<td>CPos</td>
<td>Initial velocity of the particles.</td>
<td>0, 0, 0</td>
</tr>
</table>



<h2 id="Particle"> Particle </h2>
<hr>

<table>

<tr>
<th style="background-color:#DDDDDD;" >Name</td>
<th style="background-color:#DDDDDD;" >Type</td>
<th style="background-color:#DDDDDD;" >Description</td>
<th style="background-color:#DDDDDD;" >Default Value</td>
</tr>

<tr>
<td>Texture</td>
<td>TextureInfo</td>
<td>Texture to use for the particle.<br>The game will crash when both Texture and MeshSize are not defined or zero.</td>
<td>Not given</td>
</tr>

<tr>
<td>Color</td>
<td>Color</td>
<td>Color to use for particle.</td>
<td>1, 1, 1, 1</td>
</tr>

<tr>
<td>ColorVariety</td>
<td>Color</td>
<td>Random color modification.</td>
<td>0, 0, 0, 0</td>
</tr>

<tr>
<td>MeshSize</td>
<td>Integer</td>
<td>Size of the particle when using monocolored particles in pixels.<br>The game will crash when both Texture and MeshSize are not defined or zero.<br>Does not work if Texture is defined.</td>
<td>0</td>
</tr>

<tr>
<td>MeshSizeVariety</td>
<td>Float</td>
<td>Random scale when using monocolored particles.</td>
<td>0</td>
</tr>

<tr>
<td>IsLight</td>
<td>Boolean</td>
<td>Determines whether to render the particle as light.</td>
<td>False</td>
</tr>

<tr>
<td>IgnoreAmbience</td>
<td>Boolean</td>
<td>Determines whether to render the particle without using ambience.<br>This can be used to create 'glow in the dark' effects.</td>
<td>False</td>
</tr>

<tr>
<td>Gravity</td>
<td>Integer</td>
<td>Gravitational force.</td>
<td>2</td>
</tr>

<tr>
<td>RandomVelocity</td>
<td>CPos</td>
<td>Random velocity given at start.</td>
<td>0, 0, 0</td>
</tr>

<tr>
<td>RandomRotation</td>
<td>CPos</td>
<td>Random rotational velocity given at start.</td>
<td>0, 0, 0</td>
</tr>

<tr>
<td>RandomScale</td>
<td>Float</td>
<td>Random scale added to one, given at start.</td>
<td>0</td>
</tr>

<tr>
<td>Duration</td>
<td>Integer</td>
<td>Time in which the particle is alive.</td>
<td>0</td>
</tr>

<tr>
<td>DissolveDuration</td>
<td>Integer</td>
<td>Time in which the particle is dissolving.<br>This time will be added on the time given in Duration.</td>
<td>0</td>
</tr>

<tr>
<td>DissolveScaling</td>
<td>Boolean</td>
<td>Determines whether particles should also scale down during dissolve.</td>
<td>True</td>
</tr>

<tr>
<td>ShowShadow</td>
<td>Boolean</td>
<td>Show shadow of the particle.</td>
<td>False</td>
</tr>

<tr>
<td>StickToGround</td>
<td>Boolean</td>
<td>Stops any rotation or position changes while on ground.</td>
<td>False</td>
</tr>

<tr>
<td>AffectedByObjects</td>
<td>Boolean</td>
<td>Regulates whether force can be applied on the particle from other objects.</td>
<td>False</td>
</tr>
</table>



<h1 id="3. Weapons"> 3. Weapons </h1>
<hr>

<h2 id="WeaponType"> WeaponType </h2>
<hr>

<table>

<tr>
<th style="background-color:#DDDDDD;" >Name</td>
<th style="background-color:#DDDDDD;" >Type</td>
<th style="background-color:#DDDDDD;" >Description</td>
<th style="background-color:#DDDDDD;" >Default Value</td>
</tr>

<tr>
<td>Reload</td>
<td>Integer</td>
<td>Time until the weapon has been reloaded.</td>
<td>0</td>
</tr>

<tr>
<td>PreparationDelay</td>
<td>Integer</td>
<td>Time to wait until the weapon is fired.<br>This parameter has to be set in order to use the StartsAttacking condition.</td>
<td>0</td>
</tr>

<tr>
<td>ShootDuration</td>
<td>Integer</td>
<td>Time it takes to shoot the weapon.<br>This parameter has to be set in order to use the IsAttacking condition.</td>
<td>0</td>
</tr>

<tr>
<td>BurstCount</td>
<td>Integer</td>
<td>Amount of weapons to fire during the attack.</td>
<td>1</td>
</tr>

<tr>
<td>CooldownDelay</td>
<td>Integer</td>
<td>Time to wait after the weapon is fired.<br>This parameter has to be set in order to use the EndsAttacking condition.</td>
<td>0</td>
</tr>

<tr>
<td>MaxRange</td>
<td>Integer</td>
<td>Maximal Range the weapon can travel.</td>
<td>8192</td>
</tr>

<tr>
<td>FireSound</td>
<td>SoundType</td>
<td>Sound to be played on firing.</td>
<td>Not given</td>
</tr>

<tr>
<td>Projectile</td>
<td>IProjectile</td>
<td>Type of the Projectile.</td>
<td>Not given</td>
</tr>

<tr>
<td>Warheads</td>
<td>IWarhead[]</td>
<td>Contains all different kinds of warheads that will impact when the weapon hits the target.</td>
<td>Not given</td>
</tr>

<tr>
<td>ShowShadow</td>
<td>Boolean</td>
<td>Show shadow of the weapon.</td>
<td>True</td>
</tr>
</table>


<h2 id="Projectiles"> Projectiles </h2>
<hr>

<h3 id="Beam"> Beam </h3>
<hr>

<table>

<tr>
<th style="background-color:#DDDDDD;" >Name</td>
<th style="background-color:#DDDDDD;" >Type</td>
<th style="background-color:#DDDDDD;" >Description</td>
<th style="background-color:#DDDDDD;" >Default Value</td>
</tr>

<tr>
<td>Beam</td>
<td>TextureInfo</td>
<td>Texture of the Beam.<br><i style='color: #d22'>This field must be declared.</i></td>
<td>Not given</td>
</tr>

<tr>
<td>BeamStartUp</td>
<td>TextureInfo</td>
<td>Texture of the Beam.<br>This texture will show up when launching the weapon.</td>
<td>Not given</td>
</tr>

<tr>
<td>BeamCooldown</td>
<td>TextureInfo</td>
<td>Texture of the Beam.<br>This texture will show up as cooldown animation.</td>
<td>Not given</td>
</tr>

<tr>
<td>IgnoreAmbience</td>
<td>Boolean</td>
<td>Ignore ambient lighting for the beam.</td>
<td>False</td>
</tr>

<tr>
<td>BeamParticles</td>
<td>ParticleSpawner</td>
<td>Particles that are emitted along the path of the beamweapon.</td>
<td>Not given</td>
</tr>

<tr>
<td>BeamParticleDistance</td>
<td>Integer</td>
<td>Distance between the spawners along the path of the beamweapon.</td>
<td>128</td>
</tr>

<tr>
<td>BeamParticleTick</td>
<td>Integer</td>
<td>Time between particle spawns along the path of the beamweapon.</td>
<td>2</td>
</tr>

<tr>
<td>BeamSound</td>
<td>SoundType</td>
<td>Sound to play while the beam is running. This sound is looping.</td>
<td>Not given</td>
</tr>

<tr>
<td>Inaccuracy</td>
<td>Integer</td>
<td>Inaccuracy of the weapon.</td>
<td>0</td>
</tr>

<tr>
<td>ImpactInterval</td>
<td>Integer</td>
<td>Interval in which the beam will detonate its warhead.<br>Works only if the WeaponFireType is BEAM or DIRECTEDBEAM.</td>
<td>0</td>
</tr>

<tr>
<td>StartupDuration</td>
<td>Integer</td>
<td>Determines how the beam needs to be fired up.</td>
<td>0</td>
</tr>

<tr>
<td>CooldownDuration</td>
<td>Integer</td>
<td>Determines how long the beam stays after ending.</td>
<td>0</td>
</tr>

<tr>
<td>Directed</td>
<td>Boolean</td>
<td>Determines whether the beam target can be moved.</td>
<td>False</td>
</tr>

<tr>
<td>TurnSpeed</td>
<td>Integer</td>
<td>Determines the turn speed of the beam in degrees.</td>
<td>5</td>
</tr>
</table>


<h3 id="Bullet"> Bullet </h3>
<hr>

<table>

<tr>
<th style="background-color:#DDDDDD;" >Name</td>
<th style="background-color:#DDDDDD;" >Type</td>
<th style="background-color:#DDDDDD;" >Description</td>
<th style="background-color:#DDDDDD;" >Default Value</td>
</tr>

<tr>
<td>Texture</td>
<td>TextureInfo</td>
<td>Texture of the Weapon.<br><i style='color: #d22'>This field must be declared.</i></td>
<td>Not given</td>
</tr>

<tr>
<td>IgnoreAmbience</td>
<td>Boolean</td>
<td>Ignore ambient lighting for the texture.</td>
<td>False</td>
</tr>

<tr>
<td>TrailParticles</td>
<td>ParticleSpawner</td>
<td>Particles that are emitted at the weapons travel time.</td>
<td>Not given</td>
</tr>

<tr>
<td>Inaccuracy</td>
<td>Integer</td>
<td>Inaccuracy of the weapon.</td>
<td>0</td>
</tr>

<tr>
<td>OrientateToTarget</td>
<td>Boolean</td>
<td>Weapon always points to the target.</td>
<td>False</td>
</tr>

<tr>
<td>Force</td>
<td>CPos</td>
<td>Force applied to the weapon during flight.</td>
<td>0, 0, 0</td>
</tr>

<tr>
<td>Speed</td>
<td>Integer</td>
<td>Startspeed of the warhead.</td>
<td>32</td>
</tr>

<tr>
<td>MaxSpeed</td>
<td>Integer</td>
<td>Maximum speed of the warhead.<br>If smaller than Speed, this value will be the same as Speed.</td>
<td>128</td>
</tr>

<tr>
<td>FlyToTarget</td>
<td>Boolean</td>
<td>Decides whether the projectile flies till the end of maximum range or only till the target position.</td>
<td>False</td>
</tr>
</table>


<h3 id="InstantHit"> InstantHit </h3>
<hr>

<table>

<tr>
<th style="background-color:#DDDDDD;" >Name</td>
<th style="background-color:#DDDDDD;" >Type</td>
<th style="background-color:#DDDDDD;" >Description</td>
<th style="background-color:#DDDDDD;" >Default Value</td>
</tr>

<tr>
<td>HitChance</td>
<td>Float</td>
<td>Chance of the weapon to hit.</td>
<td>1</td>
</tr>

<tr>
<td>Splash</td>
<td>Boolean</td>
<td>Determines whether only the target should be damaged when hit.</td>
<td>True</td>
</tr>
</table>


<h3 id="Magic"> Magic </h3>
<hr>

<table>

<tr>
<th style="background-color:#DDDDDD;" >Name</td>
<th style="background-color:#DDDDDD;" >Type</td>
<th style="background-color:#DDDDDD;" >Description</td>
<th style="background-color:#DDDDDD;" >Default Value</td>
</tr>

<tr>
<td>Texture</td>
<td>TextureInfo</td>
<td>Texture of the Weapon.<br><i style='color: #d22'>This field must be declared.</i></td>
<td>Not given</td>
</tr>

<tr>
<td>IgnoreAmbience</td>
<td>Boolean</td>
<td>Ignore ambient lighting for the texture.</td>
<td>False</td>
</tr>

<tr>
<td>TrailParticles</td>
<td>ParticleSpawner</td>
<td>Particles that are emitted at the weapons travel time.</td>
<td>Not given</td>
</tr>

<tr>
<td>Inaccuracy</td>
<td>Integer</td>
<td>Inaccuracy of the weapon.</td>
<td>0</td>
</tr>

<tr>
<td>OrientateToTarget</td>
<td>Boolean</td>
<td>Weapon always points to the target.</td>
<td>False</td>
</tr>

<tr>
<td>FollowTarget</td>
<td>Boolean</td>
<td>Weapon follows the target.</td>
<td>False</td>
</tr>

<tr>
<td>Speed</td>
<td>Integer</td>
<td>Speed of the warhead.</td>
<td>32</td>
</tr>

<tr>
<td>TurnSpeed</td>
<td>Integer</td>
<td>Turnspeed of the warhead in degrees.</td>
<td>32</td>
</tr>

<tr>
<td>Turbulence</td>
<td>Integer</td>
<td>Turbulence to build in in degrees.</td>
<td>0</td>
</tr>
</table>


<h3 id="Splash"> Splash </h3>
<hr>

<table>

<tr>
<th style="background-color:#DDDDDD;" >Name</td>
<th style="background-color:#DDDDDD;" >Type</td>
<th style="background-color:#DDDDDD;" >Description</td>
<th style="background-color:#DDDDDD;" >Default Value</td>
</tr>

<tr>
<td>Texture</td>
<td>TextureInfo</td>
<td>Texture of the Weapon.<br><i style='color: #d22'>This field must be declared.</i></td>
<td>Not given</td>
</tr>

<tr>
<td>IgnoreAmbience</td>
<td>Boolean</td>
<td>Ignore ambient lighting for the texture.</td>
<td>False</td>
</tr>

<tr>
<td>TrailParticles</td>
<td>ParticleSpawner</td>
<td>Particles that are emitted at the weapons travel time.</td>
<td>Not given</td>
</tr>

<tr>
<td>Inaccuracy</td>
<td>Integer</td>
<td>Inaccuracy of the weapon.</td>
<td>0</td>
</tr>

<tr>
<td>IgnoreCollisions</td>
<td>Boolean</td>
<td>Don't despawn if collision with another object occurs.</td>
<td>False</td>
</tr>

<tr>
<td>DistanceBasedOnTarget</td>
<td>Boolean</td>
<td>Sets the distance in such a way that all explosions occur between origin and target.</td>
<td>False</td>
</tr>

<tr>
<td>Repetitions</td>
<td>Integer</td>
<td>Maximal number of explosions that are triggered.</td>
<td>0</td>
</tr>

<tr>
<td>RepetitionDelay</td>
<td>Integer</td>
<td>Delay between single explosions.</td>
<td>32</td>
</tr>

<tr>
<td>RepetitionDistance</td>
<td>Integer</td>
<td>Distance between explosions.<br>Can be overriden by DistanceBasedOnTarget.</td>
<td>512</td>
</tr>
</table>



<h2 id="Warheads"> Warheads </h2>
<hr>

<h3 id="Actor"> Actor </h3>
<hr>

<table>

<tr>
<th style="background-color:#DDDDDD;" >Name</td>
<th style="background-color:#DDDDDD;" >Type</td>
<th style="background-color:#DDDDDD;" >Description</td>
<th style="background-color:#DDDDDD;" >Default Value</td>
</tr>

<tr>
<td>Type</td>
<td>String</td>
<td>Actortype that will be spawned.<br><i style='color: #d22'>This field must be declared.</i></td>
<td>Not given</td>
</tr>

<tr>
<td>IsBot</td>
<td>Boolean</td>
<td>Actor is bot.</td>
<td>False</td>
</tr>

<tr>
<td>UseTeam</td>
<td>Boolean</td>
<td>Actor uses the team of its origin.</td>
<td>True</td>
</tr>
</table>


<h3 id="Damage"> Damage </h3>
<hr>

<table>

<tr>
<th style="background-color:#DDDDDD;" >Name</td>
<th style="background-color:#DDDDDD;" >Type</td>
<th style="background-color:#DDDDDD;" >Description</td>
<th style="background-color:#DDDDDD;" >Default Value</td>
</tr>

<tr>
<td>Damage</td>
<td>Integer</td>
<td>Damage to be dealt.<br><i style='color: #d22'>This field must be declared.</i></td>
<td>0</td>
</tr>

<tr>
<td>AgainstWalls</td>
<td>Boolean</td>
<td>Determines whether damage affects only walls.</td>
<td>False</td>
</tr>

<tr>
<td>Falloff</td>
<td>Float[]</td>
<td>Damage percentage at each range step.</td>
<td>1, 1, 0.5, 0.25, 0.125, 0</td>
</tr>

<tr>
<td>RangeSteps</td>
<td>Integer[]</td>
<td>Range steps used for falloff.<br>Defines at which range the falloff points are defined.</td>
<td>0, 256, 512, 1024, 2048, 3096</td>
</tr>

<tr>
<td>ArmorModifiers</td>
<td>Dictionary`2</td>
<td>Modifiers for each armor.<br>The value will be multiplied with the damage.</td>
<td>System.Collections.Generic.Dictionary`2[System.String,System.Single]</td>
</tr>
</table>


<h3 id="Force"> Force </h3>
<hr>

<table>

<tr>
<th style="background-color:#DDDDDD;" >Name</td>
<th style="background-color:#DDDDDD;" >Type</td>
<th style="background-color:#DDDDDD;" >Description</td>
<th style="background-color:#DDDDDD;" >Default Value</td>
</tr>

<tr>
<td>Acceleration</td>
<td>Integer</td>
<td>Detonation will thrust actors away from its origin by the specified acceleration.</td>
<td>0</td>
</tr>

<tr>
<td>HeightAcceleration</td>
<td>Integer</td>
<td>Detonation will thrust actors into the sky by the specified acceleration.</td>
<td>0</td>
</tr>

<tr>
<td>Falloff</td>
<td>Float[]</td>
<td>Damage percentage at each range step.</td>
<td>1, 1, 0.5, 0.25, 0.125, 0</td>
</tr>

<tr>
<td>RangeSteps</td>
<td>Integer[]</td>
<td>Range steps used for falloff.<br>Defines at which range the falloff points are defined.</td>
<td>0, 256, 512, 1024, 2048, 3096</td>
</tr>
</table>


<h3 id="Particle"> Particle </h3>
<hr>

<table>

<tr>
<th style="background-color:#DDDDDD;" >Name</td>
<th style="background-color:#DDDDDD;" >Type</td>
<th style="background-color:#DDDDDD;" >Description</td>
<th style="background-color:#DDDDDD;" >Default Value</td>
</tr>

<tr>
<td>Spawner</td>
<td>ParticleSpawner</td>
<td>Particlespawner that will be used to spawn the particles.<br><i style='color: #d22'>This field must be declared.</i></td>
<td>Not given</td>
</tr>
</table>


<h3 id="Screenshaker"> Screenshaker </h3>
<hr>

<table>

<tr>
<th style="background-color:#DDDDDD;" >Name</td>
<th style="background-color:#DDDDDD;" >Type</td>
<th style="background-color:#DDDDDD;" >Description</td>
<th style="background-color:#DDDDDD;" >Default Value</td>
</tr>

<tr>
<td>Strength</td>
<td>Integer</td>
<td>Spell to be casted on the actors.</td>
<td>0</td>
</tr>

<tr>
<td>RandomStrength</td>
<td>Integer</td>
<td>Spell to be casted on the actors.</td>
<td>0</td>
</tr>

<tr>
<td>IgnoreDistance</td>
<td>Boolean</td>
<td>Spell to be casted on the actors.</td>
<td>False</td>
</tr>
</table>


<h3 id="Smudge"> Smudge </h3>
<hr>

<table>

<tr>
<th style="background-color:#DDDDDD;" >Name</td>
<th style="background-color:#DDDDDD;" >Type</td>
<th style="background-color:#DDDDDD;" >Description</td>
<th style="background-color:#DDDDDD;" >Default Value</td>
</tr>

<tr>
<td>Texture</td>
<td>TextureInfo</td>
<td>Texture of the Smudge that will be left behind from impact.<br><i style='color: #d22'>This field must be declared.</i></td>
<td>Not given</td>
</tr>

<tr>
<td>DissolveDuration</td>
<td>Integer</td>
<td>How long it will need to dissolve the smudge.</td>
<td>120</td>
</tr>

<tr>
<td>StartDissolve</td>
<td>Boolean</td>
<td>Start dissolving the smudge immediately.</td>
<td>False</td>
</tr>

<tr>
<td>SpawnInAir</td>
<td>Boolean</td>
<td>Also spawn smudge if bullet explodes while flying.</td>
<td>True</td>
</tr>
</table>


<h3 id="Sound"> Sound </h3>
<hr>

<table>

<tr>
<th style="background-color:#DDDDDD;" >Name</td>
<th style="background-color:#DDDDDD;" >Type</td>
<th style="background-color:#DDDDDD;" >Description</td>
<th style="background-color:#DDDDDD;" >Default Value</td>
</tr>

<tr>
<td>Sound</td>
<td>SoundType</td>
<td>Sound to play on impact.<br><i style='color: #d22'>This field must be declared.</i></td>
<td>Not given</td>
</tr>
</table>


<h3 id="Spell"> Spell </h3>
<hr>

<table>

<tr>
<th style="background-color:#DDDDDD;" >Name</td>
<th style="background-color:#DDDDDD;" >Type</td>
<th style="background-color:#DDDDDD;" >Description</td>
<th style="background-color:#DDDDDD;" >Default Value</td>
</tr>

<tr>
<td>Effect</td>
<td>Effect</td>
<td>Effect to be casted on the actors.<br><i style='color: #d22'>This field must be declared.</i></td>
<td>Not given</td>
</tr>

<tr>
<td>IgnoreWalls</td>
<td>Boolean</td>
<td>Ignore walls that are inbetween detonation origin and actor.</td>
<td>False</td>
</tr>

<tr>
<td>Probability</td>
<td>Float</td>
<td>Probability of casting that spell on the actor.</td>
<td>1</td>
</tr>

<tr>
<td>ProbabilityFalloff</td>
<td>Float[]</td>
<td>Damage percentage at each range step.</td>
<td>1, 1, 0.5, 0.25, 0.125, 0</td>
</tr>

<tr>
<td>RangeSteps</td>
<td>Integer[]</td>
<td>Range steps used for falloff.<br>Defines at which range the falloff points are defined.</td>
<td>0, 256, 512, 1024, 2048, 3096</td>
</tr>

<tr>
<td>ArmorModifiers</td>
<td>Dictionary`2</td>
<td>Probabilites for each armor.<br>The higher the value, the more likely it is for the spell to be casted. This value will be multiplied on top of the others.</td>
<td>System.Collections.Generic.Dictionary`2[System.String,System.Single]</td>
</tr>
</table>




<h1 id="4. Terrain"> 4. Terrain </h1>
<hr>

<table>

<tr>
<th style="background-color:#DDDDDD;" >Name</td>
<th style="background-color:#DDDDDD;" >Type</td>
<th style="background-color:#DDDDDD;" >Description</td>
<th style="background-color:#DDDDDD;" >Default Value</td>
</tr>

<tr>
<td>Sprite</td>
<td>PackageFile</td>
<td>Random base texture.<br><i style='color: #d22'>This field must be declared.</i></td>
<td>Not given</td>
</tr>

<tr>
<td>EdgeSprite</td>
<td>PackageFile</td>
<td>Edge of the tile.<br>Vertical Edges are overwritten by VerticalEdgeSprite if given.</td>
<td>Not given</td>
</tr>

<tr>
<td>EdgeSpriteBounds</td>
<td>MPos</td>
<td>Bounds of the edge texture.</td>
<td>0, 0</td>
</tr>

<tr>
<td>VerticalEdgeSprite</td>
<td>PackageFile</td>
<td>Vertical Edge of the tile.</td>
<td>Not given</td>
</tr>

<tr>
<td>VerticalEdgeSpriteBounds</td>
<td>MPos</td>
<td>Bounds of the vertical edge texture.</td>
<td>0, 0</td>
</tr>

<tr>
<td>CornerSprite</td>
<td>PackageFile</td>
<td>Corner of the tile.</td>
<td>Not given</td>
</tr>

<tr>
<td>CornerSpriteBounds</td>
<td>MPos</td>
<td>Bounds of the corner texture.</td>
<td>0, 0</td>
</tr>

<tr>
<td>Overlay</td>
<td>TextureInfo</td>
<td>Overlay to render over the terrain.</td>
<td>Not given</td>
</tr>

<tr>
<td>UnifyOverlayTick</td>
<td>Boolean</td>
<td>Overlay to render over the terrain.</td>
<td>True</td>
</tr>

<tr>
<td>Speed</td>
<td>Float</td>
<td>Speed modifier for actors.</td>
<td>0</td>
</tr>

<tr>
<td>Damage</td>
<td>Integer</td>
<td>Possible damage to actors being on this ground, used every 2 ticks.</td>
<td>0</td>
</tr>

<tr>
<td>OverlapHeight</td>
<td>Integer</td>
<td>Overlap height. The higher the value, the more tiles with smaller numbers will be overlapped.</td>
<td>0</td>
</tr>

<tr>
<td>SpawnSmudge</td>
<td>Boolean</td>
<td>If true, weapons will leave behind smudge on impact.</td>
<td>True</td>
</tr>

<tr>
<td>Particles</td>
<td>ParticleSpawner</td>
<td>Particles to spawn on this terrain.</td>
<td>Not given</td>
</tr>

<tr>
<td>ParticleProbability</td>
<td>Float</td>
<td>Probability to spawn particles each tick.</td>
<td>1</td>
</tr>
</table>



<h1 id="5. Walls"> 5. Walls </h1>
<hr>

<table>

<tr>
<th style="background-color:#DDDDDD;" >Name</td>
<th style="background-color:#DDDDDD;" >Type</td>
<th style="background-color:#DDDDDD;" >Description</td>
<th style="background-color:#DDDDDD;" >Default Value</td>
</tr>

<tr>
<td>Texture</td>
<td>TextureInfo</td>
<td>Texture of the wall.<br><i style='color: #d22'>This field must be declared.</i></td>
<td>Not given</td>
</tr>

<tr>
<td>SlightDamageTexture</td>
<td>TextureInfo</td>
<td>Texture of the wall when slightly damaged.</td>
<td>Not given</td>
</tr>

<tr>
<td>HeavyDamageTexture</td>
<td>TextureInfo</td>
<td>Texture of the wall when heavily damaged.</td>
<td>Not given</td>
</tr>

<tr>
<td>ConsiderWallsNearby</td>
<td>Boolean</td>
<td>This settings determines the texture of the wall by walls that are placed nearby.<br>For this setting, three textures are needed in total: One for nearby walls only at left/top side, one for right/bottom side and a default one.<br>This applies to all damage levels.</td>
<td>False</td>
</tr>

<tr>
<td>IgnoreForNearby</td>
<td>Boolean</td>
<td>Set this to ignore it for the WallsNearby check.</td>
<td>False</td>
</tr>

<tr>
<td>Blocks</td>
<td>Boolean</td>
<td>If yes, this wall will block objects with physics.</td>
<td>True</td>
</tr>

<tr>
<td>Height</td>
<td>Integer</td>
<td>Height of the wall.<br>This will allow players flying above this height to pass the wall and also see behind it.</td>
<td>1024</td>
</tr>

<tr>
<td>BlocksTerrainOverlap</td>
<td>Boolean</td>
<td>Determines whether this walls blocks the visual terrain overlaps.</td>
<td>False</td>
</tr>

<tr>
<td>Health</td>
<td>Integer</td>
<td>Health of the wall.<br>If 0 or negative, the wall is invincible.</td>
<td>0</td>
</tr>

<tr>
<td>WallOnDeath</td>
<td>Int16</td>
<td>Spawns a specific wall when dying.</td>
<td>-1</td>
</tr>

<tr>
<td>DamagePenetration</td>
<td>Float</td>
<td>How much damage of nearby explosions penetrates the wall.</td>
<td>0</td>
</tr>

<tr>
<td>IsOnFloor</td>
<td>Boolean</td>
<td>Wall is only on floor and basically has no height.</td>
<td>False</td>
</tr>

<tr>
<td>IsTransparent</td>
<td>Boolean</td>
<td>Wall is transparent.<br>This is used for checking whether the player can see through this wall.</td>
<td>False</td>
</tr>

<tr>
<td>Armor</td>
<td>String</td>
<td>Specifies the armor that the wall has.</td>
<td>Not given</td>
</tr>

<tr>
<td>DebrisParticles</td>
<td>ParticleType</td>
<td>Specifies damage particles that get emitted every time the damage state changes.<br>Particles only get spawned if the wall Blocks movement.</td>
<td>Not given</td>
</tr>

<tr>
<td>DebrisParticleCount</td>
<td>Integer</td>
<td>Specifies the amount of damage particles.</td>
<td>0</td>
</tr>
</table>



<h1 id="6. Maps"> 6. Maps </h1>
<hr>

<h2 id="MapType"> MapType </h2>
<hr>

These rules contain information about how to generate a map.<br><br>
Apart from static attributes, there are also NoiseMaps and Generators. Those are used to generate unique maps for every level and seed.<br><br>


<table>

<tr>
<th style="background-color:#DDDDDD;" >Name</td>
<th style="background-color:#DDDDDD;" >Type</td>
<th style="background-color:#DDDDDD;" >Description</td>
<th style="background-color:#DDDDDD;" >Default Value</td>
</tr>

<tr>
<td>MissionTypes</td>
<td>MissionType[]</td>
<td>Available options: MAIN_MENU, STORY, STORY_MENU, NORMAL, NORMAL_MENU, TUTORIAL, TUTORIAL_MENU, TEST<br></td>
<td>Not given</td>
</tr>

<tr>
<td>AvailableObjectives</td>
<td>ObjectiveType[]</td>
<td>Available options: NONE, FIND_EXIT, KILL_ENEMIES, SURVIVE_WAVES<br></td>
<td>NONE</td>
</tr>

<tr>
<td>Level</td>
<td>Integer</td>
<td>Single level where this map must be generated.</td>
<td>-1</td>
</tr>

<tr>
<td>FromLevel</td>
<td>Integer</td>
<td>Level from which this map can be selected to get generated.</td>
<td>0</td>
</tr>

<tr>
<td>ToLevel</td>
<td>Integer</td>
<td>Level until this map can be selected to get generated.</td>
<td>2147483647</td>
</tr>

<tr>
<td>OverridePiece</td>
<td>PackageFile</td>
<td>Piece that has to be generated on the map at the coordinates 0,0.</td>
<td>Not given</td>
</tr>

<tr>
<td>CustomSize</td>
<td>MPos</td>
<td>Custom size for the map.</td>
<td>0, 0</td>
</tr>

<tr>
<td>SpawnPoint</td>
<td>CPos</td>
<td>Spawn point of the player.<br>If left at (0, 0, 0), the center of the map or a generated spawnpoint will be used.</td>
<td>0, 0, 0</td>
</tr>

<tr>
<td>AllowWeapons</td>
<td>Boolean</td>
<td>Allows the use of weapons on the map.</td>
<td>True</td>
</tr>

<tr>
<td>RevealMap</td>
<td>Boolean</td>
<td>Reveals the whole map.</td>
<td>False</td>
</tr>

<tr>
<td>Ambient</td>
<td>Color</td>
<td>Ambient color of the map.<br>Note: lowering this factor to below a quarter of strength will get weird results with lights.</td>
<td>1, 1, 1, 1</td>
</tr>

<tr>
<td>AmbientVariance</td>
<td>Float</td>
<td>Varying ambient color of the map that will be randomized and added upon the normal Ambient.<br>Note: lowering this factor to below a quarter of strength will get weird results with lights.</td>
<td>0</td>
</tr>

<tr>
<td>AmbientColorVariance</td>
<td>Color</td>
<td>Varying ambient color of the map that will be randomized per-channel and added upon the normal Ambient.<br>Note: lowering this factor to below a quarter of strength will get weird results with lights.</td>
<td>0, 0, 0, 1</td>
</tr>

<tr>
<td>Wall</td>
<td>Integer</td>
<td>Wall type to use when surrounding the map with walls.</td>
<td>0</td>
</tr>

<tr>
<td>WorldBorder</td>
<td>Integer</td>
<td>Amount of terrain cells to use for a world border.<br>This border can't be accessed and fades out into black visually.</td>
<td>0</td>
</tr>

<tr>
<td>Generators</td>
<td>IMapGeneratorInfo[]</td>
<td>Generators that determine how the map should look like<br>The generators are used in the order in which they are written, which means from top to bottom.</td>
<td>Not given</td>
</tr>

<tr>
<td>NoiseMaps</td>
<td>NoiseMapInfo[]</td>
<td>Noises that are referenced by the generators.</td>
<td>Not given</td>
</tr>

<tr>
<td>PatrolPlacers</td>
<td>PatrolPlacerInfo[]</td>
<td>Patrol generators used for generating enemies and waves.</td>
<td>Not given</td>
</tr>

<tr>
<td>WeatherEffects</td>
<td>WeatherEffect[]</td>
<td>Weather effects to use on this map.</td>
<td>Not given</td>
</tr>

<tr>
<td>MissionScript</td>
<td>PackageFile</td>
<td>Determines the file of a script that will be executed during the game.<br>Ending of the filename must be '.cs'.</td>
<td>Not given</td>
</tr>

<tr>
<td>Music</td>
<td>PackageFile</td>
<td>Song looping while being in the level.<br>If left empty, music will cycle.</td>
<td>Not given</td>
</tr>

<tr>
<td>IntenseMusic</td>
<td>PackageFile</td>
<td>Battle song looping while being low life or in combat.<br>If left empty, there will be no battle music and normal music keeps playing.<br>Warning: do not choose the same song as battle song again. This will crash the game.</td>
<td>Not given</td>
</tr>
</table>


<h2 id="NoiseMap"> NoiseMap </h2>
<hr>

This object is designed to give information about noise that will be used by various generators.<br><br>


<table>

<tr>
<th style="background-color:#DDDDDD;" >Name</td>
<th style="background-color:#DDDDDD;" >Type</td>
<th style="background-color:#DDDDDD;" >Description</td>
<th style="background-color:#DDDDDD;" >Default Value</td>
</tr>

<tr>
<td>ID</td>
<td>Integer</td>
<td>Unique ID that belongs to this noise.</td>
<td>-1</td>
</tr>

<tr>
<td>NoiseType</td>
<td>NoiseType</td>
<td>Type of noise to use.<br>Available options: NONE, NOISE, CLOUDS, MAZE<br></td>
<td>NONE</td>
</tr>

<tr>
<td>Strength</td>
<td>Integer</td>
<td>Strength of the noise [CLOUDS].<br>Percentage of generating additional pathways from 0 to 100 [MAZE].</td>
<td>4</td>
</tr>

<tr>
<td>Scale</td>
<td>Float</td>
<td>Scale of the noise [NOISE, CLOUDS].<br>Scale of the maze pathways [MAZE].</td>
<td>1</td>
</tr>

<tr>
<td>Intensity</td>
<td>Float</td>
<td>Intensity parameter.</td>
<td>0</td>
</tr>

<tr>
<td>Contrast</td>
<td>Float</td>
<td>Contrast parameter.</td>
<td>1</td>
</tr>
</table>


<h2 id="Generators"> Generators </h2>
<hr>

<h3 id="Grid"> Grid </h3>
<hr>

Generator used for generating grid-based towns or structures.<br><br>


<table>

<tr>
<th style="background-color:#DDDDDD;" >Name</td>
<th style="background-color:#DDDDDD;" >Type</td>
<th style="background-color:#DDDDDD;" >Description</td>
<th style="background-color:#DDDDDD;" >Default Value</td>
</tr>

<tr>
<td>CellSize</td>
<td>Integer</td>
<td>Size of the Cells in the grid.<br>Must be a multiplex of GridSize.</td>
<td>4</td>
</tr>

<tr>
<td>LineSize</td>
<td>Integer</td>
<td>Size of the edges of the grid.</td>
<td>2</td>
</tr>

<tr>
<td>MinimumDimensions</td>
<td>Integer</td>
<td>Minimum dimensions of the grid in tiles.</td>
<td>16</td>
</tr>

<tr>
<td>MaximumDimensions</td>
<td>Integer</td>
<td>Maximum dimensions of the grid in tiles.</td>
<td>48</td>
</tr>

<tr>
<td>FillMap</td>
<td>Boolean</td>
<td>Dimensions fit the map dimensions.</td>
<td>False</td>
</tr>

<tr>
<td>PathGeneratorID</td>
<td>Integer</td>
<td>Sets the Generator used for generating roads.<br>Does not generate any roads when the ID is incorrect.</td>
<td>0</td>
</tr>

<tr>
<td>Pieces</td>
<td>GridPiece[]</td>
<td>List of various pieces to spawn with their size respectively.</td>
<td>Not given</td>
</tr>
</table>


<h3 id="ImportantPiece"> ImportantPiece </h3>
<hr>

Generator used to generate pieces that must be on the map.<br><br>


<table>

<tr>
<th style="background-color:#DDDDDD;" >Name</td>
<th style="background-color:#DDDDDD;" >Type</td>
<th style="background-color:#DDDDDD;" >Description</td>
<th style="background-color:#DDDDDD;" >Default Value</td>
</tr>

<tr>
<td>NoiseMapID</td>
<td>Integer</td>
<td>NoiseMap that influences the placement of the piece. There will always be a little chance (10%) to ensure that the piece is placed.<br>This setting only influences 'EXIT' and 'KEY' position modes.</td>
<td>-1</td>
</tr>

<tr>
<td>Pieces</td>
<td>PackageFile[]</td>
<td>Pieces of which one is chosen to be spawned.</td>
<td>Not given</td>
</tr>

<tr>
<td>Position</td>
<td>MPos</td>
<td>Sets where to spawn the piece. This option only works if PositionType is set to 'POSITION'.</td>
<td>0, 0</td>
</tr>

<tr>
<td>PositionType</td>
<td>PositionType</td>
<td>Available options: POSITION, SPAWN, EXIT, KEY<br></td>
<td>POSITION</td>
</tr>

<tr>
<td>SpawnOnObjectives</td>
<td>ObjectiveType[]</td>
<td>Available options: NONE, FIND_EXIT, KILL_ENEMIES, SURVIVE_WAVES<br></td>
<td>NONE</td>
</tr>

<tr>
<td>IsWaypoint</td>
<td>Boolean</td>
<td>Allows this piece to be a waypoint as well. This means that any PathGenerator will take the piece under consideration for pathing.</td>
<td>False</td>
</tr>

<tr>
<td>DenyPatrols</td>
<td>Boolean</td>
<td>Denies spawning patrols where the piece is situated.</td>
<td>True</td>
</tr>
</table>


<h3 id="Path"> Path </h3>
<hr>

Generator used for making paths.<br><br>


<table>

<tr>
<th style="background-color:#DDDDDD;" >Name</td>
<th style="background-color:#DDDDDD;" >Type</td>
<th style="background-color:#DDDDDD;" >Description</td>
<th style="background-color:#DDDDDD;" >Default Value</td>
</tr>

<tr>
<td>NoiseMapID</td>
<td>Integer</td>
<td>ID for the noisemap.<br>Set to a negative value to not use one.</td>
<td>-1</td>
</tr>

<tr>
<td>Width</td>
<td>Integer</td>
<td>Width of the path.</td>
<td>2</td>
</tr>

<tr>
<td>Types</td>
<td>Positive Integer[]</td>
<td>Terrain to use as roadtiles.</td>
<td>0</td>
</tr>

<tr>
<td>MaxCount</td>
<td>Integer</td>
<td>Maximum count of paths.</td>
<td>5</td>
</tr>

<tr>
<td>MinCount</td>
<td>Integer</td>
<td>Minimum count of paths.</td>
<td>1</td>
</tr>

<tr>
<td>Ruinous</td>
<td>Float</td>
<td>Defines to what percentage the road should be overgrown.</td>
<td>0.1</td>
</tr>

<tr>
<td>RuinousFalloff</td>
<td>Float[]</td>
<td>Defines to what percentage the road should be overgrown.<br>The first value will be used in the mid, the last at the edges of the map. Those in between will be used on linear scale.</td>
<td>0, 0, 0.1, 0.2, 0.3, 0.8</td>
</tr>

<tr>
<td>Curvy</td>
<td>Boolean</td>
<td>If true, the road will not go as straight line but a curvy one.</td>
<td>True</td>
</tr>
</table>


<h3 id="Piece"> Piece </h3>
<hr>

Generator used to randomly spread pieces across the map.<br><br>
It is not guaranteed that the MinimumCount can be fullfilled.<br><br>


<table>

<tr>
<th style="background-color:#DDDDDD;" >Name</td>
<th style="background-color:#DDDDDD;" >Type</td>
<th style="background-color:#DDDDDD;" >Description</td>
<th style="background-color:#DDDDDD;" >Default Value</td>
</tr>

<tr>
<td>NoiseMapID</td>
<td>Integer</td>
<td>NoiseMap used to find a spot where the piece is generated.</td>
<td>-1</td>
</tr>

<tr>
<td>NoiseMapLimit</td>
<td>Float</td>
<td>All numbers above this limit in the NoiseMap can be used for placing a piece.</td>
<td>0</td>
</tr>

<tr>
<td>Pieces</td>
<td>PackageFile[]</td>
<td>Pieces to possibly spawn.</td>
<td>Not given</td>
</tr>

<tr>
<td>MaxBounds</td>
<td>MPos</td>
<td>maximum bounds for finer piecespawning.<br>If set to zero, size will be determined automatically.</td>
<td>0, 0</td>
</tr>

<tr>
<td>ShiftStep</td>
<td>Integer</td>
<td>Searches for more spawning opportunities by shifting.<br>The lower the value, the finer the search.</td>
<td>2</td>
</tr>

<tr>
<td>MinimumCount</td>
<td>Integer</td>
<td>Minimum count of pieces on the map per 32x32 field.</td>
<td>1</td>
</tr>

<tr>
<td>MaximumCount</td>
<td>Integer</td>
<td>Maximum count of pieces on the map per 32x32 field.</td>
<td>4</td>
</tr>

<tr>
<td>DenyPatrols</td>
<td>Boolean</td>
<td>Denies spawning patrols where the piece is situated.</td>
<td>False</td>
</tr>
</table>


<h3 id="Terrain"> Terrain </h3>
<hr>

Generator used for generating random flocks of terrain or actors on the map.<br><br>


<table>

<tr>
<th style="background-color:#DDDDDD;" >Name</td>
<th style="background-color:#DDDDDD;" >Type</td>
<th style="background-color:#DDDDDD;" >Description</td>
<th style="background-color:#DDDDDD;" >Default Value</td>
</tr>

<tr>
<td>NoiseMapID</td>
<td>Integer</td>
<td>ID for the noisemap.<br>Set to a negative value to not use one.</td>
<td>-1</td>
</tr>

<tr>
<td>RangeSteps</td>
<td>Float[]</td>
<td>Range steps used for the ProbabilitySteps.<br>Defines at which range the probability points are defined.<br>The range goes from 0.0 to 1.0.</td>
<td>1</td>
</tr>

<tr>
<td>ProbabilitySteps</td>
<td>Float[]</td>
<td>Terrain override percentage at each range step.</td>
<td>1</td>
</tr>

<tr>
<td>Terrain</td>
<td>Positive Integer[]</td>
<td>Terrain to use.</td>
<td>0</td>
</tr>

<tr>
<td>SpawnPieces</td>
<td>Boolean</td>
<td>Allows spawning of pieces.</td>
<td>True</td>
</tr>

<tr>
<td>SpawnActors</td>
<td>ActorProbabilityInfo[]</td>
<td>Information about the actors to be spawned on that terrain.</td>
<td>Not given</td>
</tr>

<tr>
<td>DenyPatrols</td>
<td>Boolean</td>
<td>Denies spawning of patrols on the specified terrain.</td>
<td>False</td>
</tr>

<tr>
<td>Border</td>
<td>Integer</td>
<td>Border thickness.</td>
<td>0</td>
</tr>

<tr>
<td>BorderTerrain</td>
<td>Positive Integer[]</td>
<td>Terrain to use for borders.</td>
<td>Not given</td>
</tr>
</table>



<h2 id="WeatherEffect"> WeatherEffect </h2>
<hr>

<table>

<tr>
<th style="background-color:#DDDDDD;" >Name</td>
<th style="background-color:#DDDDDD;" >Type</td>
<th style="background-color:#DDDDDD;" >Description</td>
<th style="background-color:#DDDDDD;" >Default Value</td>
</tr>

<tr>
<td>Type</td>
<td>WeatherEffectType</td>
<td>Available options: SNOW, RAIN<br></td>
<td>SNOW</td>
</tr>

<tr>
<td>Particles</td>
<td>Integer</td>
<td>Total particle count.</td>
<td>800</td>
</tr>

<tr>
<td>Color</td>
<td>Color</td>
<td>Color of the particles.</td>
<td>1, 1, 1, 1</td>
</tr>

<tr>
<td>ColorVariety</td>
<td>Color</td>
<td>Color variation of the particles.</td>
<td>0, 0, 0, 0</td>
</tr>

<tr>
<td>Size</td>
<td>Integer</td>
<td>Size of the particles.</td>
<td>64</td>
</tr>

<tr>
<td>RandomSize</td>
<td>Integer</td>
<td>Size variation of the particles.</td>
<td>0</td>
</tr>

<tr>
<td>Length</td>
<td>Integer</td>
<td>Length of the particles.<br>Only applied when using RAIN.</td>
<td>196</td>
</tr>

<tr>
<td>RandomLength</td>
<td>Integer</td>
<td>Length variation of the particles.<br>Only applied when using RAIN.</td>
<td>0</td>
</tr>

<tr>
<td>Velocity</td>
<td>CPos</td>
<td>Velocity of the particles.</td>
<td>0, 0, 0</td>
</tr>

<tr>
<td>RandomVelocity</td>
<td>CPos</td>
<td>Random velocity on top of the velocity of the particles.</td>
<td>0, 0, 0</td>
</tr>

<tr>
<td>WindVariation</td>
<td>CPos</td>
<td>Random wind speed. This affects all particles at once.</td>
<td>0, 0, 0</td>
</tr>

<tr>
<td>WindChangeSpeed</td>
<td>Float</td>
<td>Determines how fast the wind direction will be changing.</td>
<td>0.001</td>
</tr>
</table>



<h1 id="7. Spells"> 7. Spells </h1>
<hr>

<h2 id="SpellCaster"> SpellCaster </h2>
<hr>

<table>

<tr>
<th style="background-color:#DDDDDD;" >Name</td>
<th style="background-color:#DDDDDD;" >Type</td>
<th style="background-color:#DDDDDD;" >Description</td>
<th style="background-color:#DDDDDD;" >Default Value</td>
</tr>

<tr>
<td>Name</td>
<td>String</td>
<td>Name of the spellcaster.</td>
<td>Not given</td>
</tr>

<tr>
<td>Before</td>
<td>String[]</td>
<td>Spells that have to be unlocked before this one can be unlocked.</td>
<td>Not given</td>
</tr>

<tr>
<td>Position</td>
<td>MPos</td>
<td>Graphical position in the spelltree.<br><i style='color: #d22'>This field must be declared.</i></td>
<td>0, 0</td>
</tr>

<tr>
<td>Cost</td>
<td>Integer</td>
<td>Determines the amount of money which has to be spent in order to buy this spell.</td>
<td>0</td>
</tr>

<tr>
<td>ManaCost</td>
<td>Integer</td>
<td>Determines how much mana is used up by casting this spell.</td>
<td>0</td>
</tr>

<tr>
<td>Unlocked</td>
<td>Boolean</td>
<td>If true, the spell is unlocked from the beginning.</td>
<td>False</td>
</tr>

<tr>
<td>Description</td>
<td>String</td>
<td>Description of the spell. Shown in the spell tree window.</td>
<td></td>
</tr>

<tr>
<td>Cooldown</td>
<td>Integer</td>
<td>Cooldown of the spell.</td>
<td>0</td>
</tr>

<tr>
<td>Effects</td>
<td>Effect[]</td>
<td>Effects to cast on activation.<br><i style='color: #d22'>This field must be declared.</i></td>
<td>Not given</td>
</tr>

<tr>
<td>Icon</td>
<td>TextureInfo</td>
<td>Icon of the spell.<br><i style='color: #d22'>This field must be declared.</i></td>
<td>Not given</td>
</tr>
</table>


<h2 id="Effect"> Effect </h2>
<hr>

<table>

<tr>
<th style="background-color:#DDDDDD;" >Name</td>
<th style="background-color:#DDDDDD;" >Type</td>
<th style="background-color:#DDDDDD;" >Description</td>
<th style="background-color:#DDDDDD;" >Default Value</td>
</tr>

<tr>
<td>Activation</td>
<td>EffectActivationType</td>
<td>Available options: INSTANT, ON_MOVE, ON_ATTACK, ON_DAMAGE<br></td>
<td>INSTANT</td>
</tr>

<tr>
<td>MaxSleepDuration</td>
<td>Integer</td>
<td>Maximal time the effect can endure sleeping (in other words: is waiting for activation)<br>0 means infinite sleeping time.</td>
<td>0</td>
</tr>

<tr>
<td>Type</td>
<td>EffectType</td>
<td>Available options: NONE, RANGE, INACCURACY, DAMAGE, DAMAGERANGE, COOLDOWN, HEALTH, VAMPIRISM, MANA, SPEED, SHIELD, STUN, INVISIBILITY<br></td>
<td>NONE</td>
</tr>

<tr>
<td>Value</td>
<td>Float</td>
<td>Strength/Intensity of the effect.<br>Value effect depends on the effect type.</td>
<td>1</td>
</tr>

<tr>
<td>Duration</td>
<td>Integer</td>
<td>Duration of the effect.</td>
<td>0</td>
</tr>

<tr>
<td>Particles</td>
<td>ParticleSpawner</td>
<td>Spawns particles while the effect is active.</td>
<td>Not given</td>
</tr>

<tr>
<td>ParticleTick</td>
<td>Integer</td>
<td>Frequency of spawning Particles.</td>
<td>1</td>
</tr>

<tr>
<td>Sound</td>
<td>SoundType</td>
<td>Sound while the effect is active.</td>
<td>Not given</td>
</tr>

<tr>
<td>StartSound</td>
<td>SoundType</td>
<td>Play sound when the effect gets casted.</td>
<td>Not given</td>
</tr>
</table>



<h1 id="8. Trophies"> 8. Trophies </h1>
<hr>

Trophies are little collectibles hidden in levels.<br><br>


<table>

<tr>
<th style="background-color:#DDDDDD;" >Name</td>
<th style="background-color:#DDDDDD;" >Type</td>
<th style="background-color:#DDDDDD;" >Description</td>
<th style="background-color:#DDDDDD;" >Default Value</td>
</tr>

<tr>
<td>Name</td>
<td>String</td>
<td>Name of the Trophy.<br><i style='color: #d22'>This field must be declared.</i></td>
<td>Not given</td>
</tr>

<tr>
<td>Description</td>
<td>String</td>
<td>Description, e.g. what was achieved to get it.<br><i style='color: #d22'>This field must be declared.</i></td>
<td>Not given</td>
</tr>

<tr>
<td>Image</td>
<td>TextureInfo</td>
<td>Image for display.<br><i style='color: #d22'>This field must be declared.</i></td>
<td>Not given</td>
</tr>

<tr>
<td>MaxManaIncrease</td>
<td>Integer</td>
<td>Increases maximal mana value for the player.</td>
<td>0</td>
</tr>

<tr>
<td>MaxLifesIncrease</td>
<td>Integer</td>
<td>Increases the max lifes for the player.</td>
<td>0</td>
</tr>

<tr>
<td>ConditionName</td>
<td>String</td>
<td>Gives a condition with the following name when collected.</td>
<td>Not given</td>
</tr>
</table>



<h1 id="9. Sounds"> 9. Sounds </h1>
<hr>

Needed to play sound on specific events.<br><br>


<table>

<tr>
<th style="background-color:#DDDDDD;" >Name</td>
<th style="background-color:#DDDDDD;" >Type</td>
<th style="background-color:#DDDDDD;" >Description</td>
<th style="background-color:#DDDDDD;" >Default Value</td>
</tr>

<tr>
<td>Volume</td>
<td>Float</td>
<td>Basic volume in percent.</td>
<td>1</td>
</tr>

<tr>
<td>RandomVolume</td>
<td>Float</td>
<td>Maximum random volume in percent.</td>
<td>0</td>
</tr>

<tr>
<td>Pitch</td>
<td>Float</td>
<td>Pitch in percent from 0.5 to 1.5.</td>
<td>1</td>
</tr>

<tr>
<td>RandomPitch</td>
<td>Float</td>
<td>Maximum random pitch in percent.</td>
<td>0</td>
</tr>

<tr>
<td>Name</td>
<td>PackageFile</td>
<td>Name of the audio file.</td>
<td>Not given</td>
</tr>
</table>



<hr>
<p>Warrior's Snuggery - Rule Documentation. Generated for (Release) 2.7 at 09/19/2022 16:07:22.</p>
</body>
</html>
