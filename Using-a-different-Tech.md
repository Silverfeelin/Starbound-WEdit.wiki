> Documentation written for WEdit version: [v1.3.3](https://github.com/Silverfeelin/Starbound-WEdit/releases)

If you have other `dash` tech mods, you might want to consider using a different tech for WEdit. This allows you to use the mods together without any conflicts.

* Unpack `WEdit.pak`.
* Remove `/tech/dash/dash.lua` from the unpacked mod.
* Copy a different tech script from unpacked assets for the current version of the game.
* Place the copied tech script in the unpacked WEdit folder. Make sure the file name and directories match up with those of the game assets
  * I.e. `/assets/tech/jump/multijump.lua` to `/unpackedWEdit/tech/jump/multijump.lua`.
* Open the new tech script in a text editor of your choice.
* Start a new line following the line `function init()`, and place the code below on this new line.
  * For WEdit versions older than **v1.3.2.2**, please use `require "/scripts/weditController.lua"` instead.
```lua
require "/scripts/wedit/controller.lua"
```
* Save the file.
* Delete the original packed mod.
* (Optional) Repack the unpacked and updated mod.
* (Optional) Enable the new tech using `/enabletech <techname>` in singleplayer. Activate the tech through a tech console, obtainable by using the command `/spawnitem techconsole`.

Note that WEdit does not detect which tech runs WEdit. As such, the notification to equip the dash tech may still appear. You can ignore this notification by selecting <kbd>Ignore</kbd>.