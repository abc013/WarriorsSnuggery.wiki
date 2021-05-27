The command line arguments are mainly for testing purposes.
| argument | description |
|----------|-------------|
| `-no-fullscreen` | overrides the fullscreen setting and starts the game in windowed mode. |
| `-new-settings` | resets the settings. This equals removing the `Settings.yaml` file. |
| `-no-GL-errors` | disables all GL error checks. This may increase FPS but does not generate GL errors anymore. |
| `-editor` | starts the game in editor mode. |
| `-ignore-tech` | unlocks all tech regardless of progress. |
| `-map-type <maptype>` | starts the game with the specific maptype. |
| `-use-piece <piece>` | loads a piece as map type. This argument superseeds the `-map-type` argument. |
| `-no-shroud` | disables shroud checks on all maps. |
| `-enable-cheats` | enables the cheat hotkeys. |
| `-disable-scripts` | disables all map scripts. |
| `-only-load` | exits the game immediately after loading. |

## Running with command line arguments (Windows)

To run command line arguments, open the console and navigate into the Warrior's Snuggery directory. Then, run the program from there with the chosen arguments, e.g.:
```sh
> WarriorsSnuggery.exe -no-fullscreen -editor -map-type plains
```