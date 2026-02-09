# Ruleset Files

Rulesets are specified in `.json` files. A number of default rulesets ship with the mod download, but additional custom rulesets can be added by creating new ruleset files in the Modding Folder. The default location for this folder is `<LLB install location>/ModdingFolder/TourneyMod/rulesets-custom/`.
The mod automatically loads all default and custom rulesets on startup, displaying a list of them in ModMenu. ModMenu will also show a preview of the currently selected ruleset and all its properties.

To see an example for formatting a ruleset file, see [`rulesets-default/`](https://github.com/avgduck/TourneyMod/tree/master/rulesets-default) in the repository.

Rulesets require the following information:

## Identifiers

### `id`

This is the code by which your ruleset can be selected in the mod's config or in ModMenu. This is case sensitive and is based on the name of your ruleset file (e.g. `all_stages.json` creates ruleset with id `all_stages`).

### `name`

This is the full name of your ruleset. It is currently only shown in the ruleset list/preview in ModMenu.

## Stages

Stages are specified by their id in the LLB game code. The mod will automatically lay out the stages specified in each list, separating neutral and counterpick stages into 2 groups. Take care to not include duplicate stage entries. The order in each list will change the order that the stages are displayed on screen. The valid stage ids are:

3D stages:
* `"OUTSKIRTS"` - Outskirts
* `"SEWERS"` - The Sewers (Sewers)
* `"JUNKTOWN"` - Scrap Desert (Desert)
* `"CONSTRUCTION"` - New Rise District (Elevator)
* `"FACTORY"` - Workbot Factory (Factory)
* `"SUBWAY"` - The Subways (Subway)
* `"STADIUM"` - Paradise Field (Stadium)
* `"STREETS"` - Central Streets (Streets)
* `"POOL"` - Abandoned Pool (Pool)
* `"ROOM21"` - Room21

2D stages:
* `"OUTSKIRTS_2D"` - Outskirts (Retro Outskirts)
* `"POOL_2D"` - Abandoned Pool (Retro Pool)
* `"SEWERS_2D"` - The Sewers (Retro Sewers)
* `"ROOM21_2D"` - Room 21 (Retro Room21)
* `"STREETS_2D"` - City Streets (Retro Streets)
* `"SUBWAY_2D"` - Hammer Express (Retro Train)
* `"FACTORY_2D"` - Workbot Factory (Retro Factory)

### `stagesNeutral`

A list of the stages that can be selected during any game.

### `stagesCounterpick`

A list of stages that are locked in game 1. These will appear grouped separately from the neutral stages and will be banned automatically with a special indicator for game 1 of a set.

## Ban Rules

### `banAmounts`

A 2D array specifying a list of ban amounts in each game of the set. For each game, the list of ban amounts specifies the amount of bans a player should get before switching to the next player. Once the bans run out, the next player enters pick mode.

*Note: If the array is completely empty, the ruleset will be in forced free pick mode (like with default ruleset `all_stages`).*

Some examples of ban amount lists include:

* `[0]` - The first player picks.
* `[3]` - The first player bans 3, then the second player picks.
* `[1, 2, 1]` - The first player bans 1, then the second player bans 2, then the first player bans 1, then the second player picks.

The ban amount list used corresponds to the current game being played in the set. If the current game number is greater than the number of lists provided, the last ban amount list will be used.

### `game1FirstTeam`

The team who starts the order on game 1. This can be either `"RED"` or `"BLUE"`.

### `laterGamesFirstTeam`

The team who starts the order after game 1. This can be either `"WINNER"` or `"LOSER"`, referring to the winner/loser of the previous game.

### `dsrMode`

Whether DSR is used, which prevents players from picking a stage they have previously won on. This can be one of the following:

* `"OFF"` - DSR is not used: no restrictions on stage picks
* `"FULL_SET"` - DSR is used: players can't pick a stage they have won on at all this set
* `"LAST_WIN"` - DSR is used: players can't pick the last stage they won on

### `randomStageMode`

Whether a random stage select button should be enabled, and what behavior it should have. Random stage select will always bypass bans, including counterpick and DSR auto-bans. This can be one of the following:

* `"OFF"` - Random stage select disabled: button will not appear
* `"ANY_3D"` - Random stage select enabled: selects from all 3D stages, disregarding ruleset specified stages
* `"ANY_2D"` - Random stage select enabled: selects from all 2D stages, disregarding ruleset specified stages
* `"BOTH"` - Random stage select enabled: 2 separate buttons appear, one with behavior `"ANY_3D"` and one with behavior `"ANY_2D"`
* `"ANY"` - Random stage select enabled: selects from all 3D *and* 2D stages, disregarding ruleset specified stages
* `"ANY_LEGAL"` - Random stage select enabled: selects from all specified neutral and counterpick stages

### `winnerCharacterLock`

Whether the winning team of the previous set should be blocked from changing their characters or not. Can be either `true` or `false`.

*Note: If the ruleset is used in crew battle mode, this setting will be forced on.*

## Game Options

Rulesets optionally support setting/locking the game options used for the ruleset by specifying a `gameOptions` object. If one exists, the options menu will be inaccessible in the lobby. This is especially useful for bringing the vanilla "competitive" rules to local doubles mode, which otherwise uses the vanilla "teams" rules by default.

`gameOptions` contains the following required fields:

### `stocks`

The number of stocks each player should have. Must be greater than 0.

### `timeInfinite`

Whether the time limit should be used. If set to infinite, the timer will count up like in training mode.

### `time`

The time to use if not infinite. Must be greater than 0.

### `energy`

How many bars you need to activate special. Must be greater than 0.

### `hpFactor`

How much HP each player should have. This can be one of the following:

* `"OFF"` - HP is not used
* `"HP_50"` - 50% HP
* `"HP_75"` - 75% HP
* `"HP_100"` - 100% HP
* `"HP_125"` - 125% HP
* `"HP_150"` - 150% HP
* `"HP_175"` - 175% HP
* `"HP_200"` - 200% HP

### `minBallSpeed`

The minimum ball speed. Must be greater than 0.

### `ballType`

The type of ball used. This can be one of the following:

* `"REGULAR"`
* `"BEACH"`
* `"BIG"`
* `"GRAVITY"`

### `powerupSelection`

What powerups should be available during the game. This can be one of the following:

* `"OFF"` - No powerups
* `"RANDOM_ANGLE"` - Rugby powerup
* `"PHANTOM"` - Phantom powerup
* `"SHOCK"` - Remote powerup
* `"HEAL"` - Heal powerup
* `"INVISIBLE"` - Invisible powerup
* `"ULTRA_SHOT"` - Overcharge powerup
* `"MULTIBALL"` - Multiball powerup
* `"WARP"` - Warp powerup
* `"ALL_BUT_HEAL"` - Every powerup except for Heal
* `"ALL"` - Every powerup including Heal