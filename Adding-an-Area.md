## Variables
There are a few variables you may want to set on an area:
* `int:ambush` Set this to 1 to enable resting ambushes in the area. Requires at least one `random#_spawn#` to function.
* `int:instance` Set this to 1 to enable deletion and recreation of the area.
* `string:link{AREA_TAG}` Links different areas for reset. Example: if you have `link1: goblin0` and `link2: goblin1`, the area will not reset if there are players inside the area with the tag `goblin0` and `goblin1`