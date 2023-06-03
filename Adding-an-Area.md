## Variables
There are a few variables you may want to set on an area:
* `ambush` This is a integer variable. Set this to 1 to enable resting ambushes in the area. Requires at least one `random{TARGET}_spawn{NUMBER}` to function.
* `instance` This is a integer variable. Set this to 1 to enable deletion and recreation of the area.
* `link{NUMBER}` This is a string variable. Links different areas for reset. Example: if you have `link1: goblin0` and `link2: goblin1`, the area will not reset if there are players inside the area with the tag `goblin0` and `goblin1`
* `climate` This is a string variable. Possible values: `moderate, jungle, polar, desert, highland`

| Variable Name | Description                                                               |
| ------------- | ------------------------------------------------------------------------- |
| ambush        | Title                                                                     |
| Paragraph     | Text        |

The rest is TODO.