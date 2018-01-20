> Documentation written for WEdit version: [v1.3.3](https://github.com/Silverfeelin/Starbound-WEdit/releases)

WEdit is a standalone `dash` tech mod. This means that there are no other requirements to use the mod.  

### Recommended Mods

There are some recommended mods that add to WEdit, but WEdit will function as expected without them. It is highly recommended to install these mods.

Mod | Functionality
--- | ---
[Quickbar](https://github.com/Silverfeelin/Starbound-Quickbar-Mini/releases) | With this mod you can tweak several WEdit settings through the Quickbar interface.
[Remote Interfaces](https://github.com/Mehgugs/Starbound-RemoteInterfaces/releases) | This mod allows you to utilize the [[Compact Interface]]. **Used by WEdit version 1.3.2 and higher**.
[Item Interfaces](https://github.com/Silverfeelin/Starbound-ItemInterfaces/releases) | This mod allows you to utilize the [[Compact Interface]]. **Used by WEdit version 1.3.1 and lower**.

### Installation

Note that any other dash tech mods will most likely cause conflicts. You can choose to disable other mods to use WEdit, or you can manually resolve the issue by [making WEdit use a different tech](https://github.com/Silverfeelin/Starbound-WEdit/wiki/Using-a-different-Tech).

* [Download](https://github.com/Silverfeelin/Starbound-WEdit/releases) the release for the current version of Starbound.
* Place the `WEdit.pak` file in your mods folder. Overwrite the existing file if necessary.
  *  e.g. `D:\Steam\steamapps\common\Starbound\mods\WEdit.pak`.
* Activate and equip the `dash` tech on your character.
  * See [Activating dash](#activating-dash).
* Bind `WEdit Toggle Noclip` in the game controls menu. In `/debug`, it will show *Press 'g'* regardless of your choice.
  * The actual bind used is `PlayerTechAction2`. Other mods that use this bind may cause conflicts.

#### Activating dash

By default, WEdit will notify you if you don't have the dash tech equipped.

![](https://raw.githubusercontent.com/Silverfeelin/Starbound-WEdit/master/readme/techLoader.png)

You can automatically equip the dash tech by selecting <kbd>Equip</kbd> in this interface. Note that this unlocks the tech if you do not already own it!  
Pressing <kbd>Dismiss</kbd> will hide the interface until you warp or restart the game, and pressing <kbd>Ignore</kbd> will hide it forever (for your current character).  

If you ignored the notification and don't have the dash tech unlocked, you can follow the below steps to unlock and equip the tech:

* Use `/enabletech dash`. This requires `/admin` mode to be enabled.
* Use `/spawnitem techconsole` with your cursor pointed near your character. This also requires `/admin` mode to be enabled.
* Place the tech console down.
* Equip the dash tech from the tech console.
* *Disable `/admin`.*

### The mod is all set up!
Next: [[Usage]]