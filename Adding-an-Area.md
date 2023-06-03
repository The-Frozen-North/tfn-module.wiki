## Variables
There are a few variables you may want to set on an area:
* `ambush` This is a integer variable. Set this to 1 to enable resting ambushes in the area. Requires at least one `random{TARGET}_spawn{NUMBER}` to function.
* `instance` This is a integer variable. Set this to 1 to enable deletion and recreation of the area.
* `link{NUMBER}` This is a string variable. Links different areas for reset. Example: if you have `link1: goblin0` and `link2: goblin1`, the area will not reset if there are players inside the area with the tag `goblin0` and `goblin1`
* `climate` This is a string variable. Possible values: `moderate, jungle, polar, desert, highland`

Variables names are case-sensitive.

| Variable Name   | Type    | Description |
| --------------- | ------  | ----------- |
| ambush          | Integer |                                                                           |
| link{number}    | String  | Links different areas for reset. Example: if you have `link1: goblin0` and `link2: goblin1`, the area will not reset if there are players inside the area with the tag `goblin0` and `goblin1` |
| climate         | String  | Controls weather for an area. Possible values: `moderate, jungle, polar, desert, highland`|
| cr              | Integer | The challenge rating of an area, influences loot and treasure earned in the area |
| explored        | Integer | If set to 1, map is automatically explored for players and no exploration data is saved |
| horse           | Integer | If set to 1, allows horses to be ridden in the area |
| enter_script    | String  | Script that is applied on the area whenever a player enters |
| refresh_script  | String  | Script that is applied whenever the area refreshes |
| | |
The rest is TODO.