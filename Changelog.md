

# Playtest 1.5pre
## Important Changes
- Added particle force mechanics
- Redesigned spell system
- Improved rendering system
- Improved texture loading technique
- Readded the modding guide
- Added the documentation generator
- Improved map generation technology
## Full list of Changes
- Added a few unimportant actors
- Fixed PieceGenerator only placing pieces in topleft corner
- Increased minimum map bounds to 32
- Set maximum map bounds to 128
- Fixed terrain sometimes showing borders when it shouldn't
- Fixed that levels are skippable by dying and getting back to the menu instantly
- Added palettes in the misc folder
- Rearranged folders in misc
- Shroud is now saved in savegames as well
- Added new ActionText animation
- Added particleSpawners as a way of creating particles
- Fixed some zoom issues
- Fixed editor placement and removal functions
- Added connections in the spell tree panel to show which spells need to be unlocked for the next one
- Updated to .NET Framework 4.7.2
- Fixed tooltip sometimes flowing out of its bounds
- Made tooltip descriptions more useful
- Zooming now works with control + right clicking
- Scrolling through spells works with the mouse wheel

# Playtest 1.4
## Important Changes
- Added mapsave support (without weapons and particles)
- Redesigned default screen
- Readded physical effects
- Added new actor sprite functionality
- Added rule list generator
- Completed tutorial
- Redesigned map generation
- Added shroud
## Full list of Changes
- Changed map folder system a bit: maps now are a file instead of a directory.
- Added Weapon Height, does not yet physically affect the game
- Buffed Weapons (Open for further suggestions!)
- Added new decision menu sections so deleting a save by accident is not possible anymore
- Fixed some physics problems, physical shapes can now be greater than 4096
- Removed mana weapons
- Completed mapsystem, improved map generation (for detailed change, consider opening the modding guide)
- Made Exceptions for failed trait reading better
- Removed possibility of leaving unsupported/not longer available traits in code
- Scaled debug line size from 2.5px down to 1.0px
- Fixed part of the beam weapon rendering
- Fixed crashing of the beam weapon
- Removed "cam to player" button
- Added zoom to the editor, use with the mouse wheel
- Improved text renderings
- Fixed a GL bug related to the shadow shader
- Game should now generate error logs
- Player does not attack when clicking on UI anymore
- Added new traits, see rules list
- Added new loader feature: @INCLUDE <i>filename</i> on top of the content will now load that particular file as well
- Adjusted some shadows
- Spaces in nodes don't crash the NodeLoader anymore
- Added seed to gamesaves
- Added tooltips

# Playtest 1.3
## Important Changes
- completely reworked part (previously called trait) system, only for actors
- removed objects, those are now replaced by actors
- reworked menu system
- added height collision
- friendly fire and suicide is now deactivated
- added old-game pixeling, can be deactivated in the settings
- game can now be started despite of old graphic versions (is probably going to crash)
- lists of things now can be scrolled in order to access more things
- added physical effects, are deactivated right now (they work, but in a way nobody would expect)
## Full list of Changes
- added tutorial
- added new actors
- added new parts
- added custom cursor
- visual improvement of nearly all textures
- improved visual effects (text)
- text can now be colored (input "Color(r|g|b)", values from 0 to 1)
- added death and kill counter
- added score to the death screen
- improved internal code oversight
- separated mana from characters
- added cheats (find them out yourself / modders: contact me)
- added tick to textures: Sprites now can run simultaneously
- improved piece spawn algorithm
- improved exit distance to spawn
- polished circle-box collision
- fixed minor camera problems
- worldspace is now threedimensional (particles and weapons excluded)
- increased amount of possibilites due to part system changes, e.g. multiple SpawnOnDeath parts
- added small infotext that indicates a successful saving
- improved bot behaviour
- added possibility to change keys ingame
- added shadow shader
- improved savegame system

# Playtest 1.2
- added savegames
- improved main menu, now separated in sections 
- bullets now fly up to the end of the range if nothing was hit
- added new objects
- fixed typing ingame while window was not focused
- fixed being able to see map degenerate at edges of window
- fixed not being able to entirely walk to the edge of the map on the top and left side
- debug overlay now renders above everything
- first level is now a friendly, not automatically generated map
- game can now be closed instantly with Alt+F4
- added Modding Guide (Deprecated)
- added Mana
- added Mana weapons, activate with 'e'
- rearranged main menu
- changed a font to more readable stuff
- improved AI behaviour
- improved visual effects (no smudge in water)
- improved visual effects (trees don't spawn a damage note)
- closed major memory leak
- <b>TESTING</b>: added wall getting transparent when behind it.
- <b>TESTING</b>: added unfinished new Weapon type: Beam

# Playtest 1.1
- improved physics performance
- improved physics: circle collision
- added new main map
- added several new objects
- added new character: the shadow runner
- added new pieces
- spawn is generated in the mid of the map
- moved zoom to the right mouse button
- improved UI
- middle mouse button is now for switching characters
- improved map generation algorithm 
- removed bugs
- added new bugs

# Playtest 1.0
- added ingame-editor
- added start and exit points of maps
- improved physics collision
- added new UI graphics
- improved movement in menus
- added possibility to change player