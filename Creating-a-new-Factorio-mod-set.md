## Setup

1. Clone the repository, e.g. `git clone https://github.com/factoriolab/factoriolab.git`
1. Install [NodeJS](https://nodejs.org/en/)
1. Install dependencies, using `npm ci`
1. Set up the mod set you want to build inside Factorio, and please ensure settings are reset to defaults

## Modifying FactorioLab
1. Determine an id (abbreviation) to use for your mod set, e.g. `abc`, and create a corresponding folder inside `src\data` like `src\data\abc` to house your data
1. Copy a `defaults.json` file (e.g. `src\data\2.0\defaults.json`) into this new folder. If necessary, make updates to this file so that the defaults are appropriate for this new mod set.
1. In `src\data\index.ts`, add an entry to the `mods` array with your new mod id, a friendly name, and specify `game: Game.Factorio`. Please place the entry in alphabetical order by the friendly name.
1. Add the id to the end of the `hash` string array at the bottom of the file. This is used by the application to zip into a short url that can be shared more easily.

## Building the data
1. With the game closed, run `npm run factorio-dump` to dump all required information from the game
1. Ensure `factorio.exe` exits, as the last command in the script will continue to generate icons after the script itself exits
1. Run `npm run factorio-build abc`, replacing `abc` with your new mod id, to build the data files in `src\data`.

## Using the data
To use the set locally, run `npm run start` and open a browser at `http://localhost:4200`