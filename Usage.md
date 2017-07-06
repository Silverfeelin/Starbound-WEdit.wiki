**If you haven't done so already, please follow the [Installation](https://github.com/Silverfeelin/Starbound-WEdit/wiki/Installation) section before moving on.**

> It is recommended to have `/debug` on at all times while using WEdit. Although WEdit will function fine without enabling the debug mode, vital information can only be seen with this mode enabled.  
> If `/debug` does not work for you, manually set `allowAdminCommandsFromAnyone` to true in your `/Starbound/storage/starbound.config`.

To use any of the features WEdit offers, you must first obtain all WEdit Tools.  
Both to obtain *and* use any of the tools, the `dash` tech must be active on your character, so make sure you have the this tech equipped.

| Dash Tech Equipped |
|---|
| ![](http://i.imgur.com/gXj0e4U.png) |

#### Obtaining the Tools

* Craft the `WE_ItemBox` from your crafting menu (<kbd>C</kbd> by default).
  * You can also use the below command, if you're unable to craft the item.
  * If you can't paste the command, your copy probably ends with a line break character. Line breaks prevent pasting in chat, so make sure you've only copied the actual command!

```
/spawnitem triangliumore 1 '{"itemTags":[], "radioMessagesOnPickup":[], "learnBlueprintsOnPickup":[], "twoHanded":true, "shortdescription":"WE_ItemBox", "category":"^orange;WEdit: Item Box", "description":"^yellow;^yellow;Primary Fire: Spawn Tools.^reset;", "inventoryIcon":"/objects/floran/chestfloran1/chestfloran1icon.png"}'
```

* Use the crafted or spawned item box outside of your inventory.
  * This will give you a bunch of items. If your inventory is full, the items will be dropped on the ground.

#### Using the Tools

By holding one of the WEdit tools, you can access the corresponding feature. The usage of each feature is described in the [Features](https://github.com/Silverfeelin/Starbound-WEdit/wiki/Features) section. Generally, the left and right mouse buttons (primary fire and alt fire) are used to activate the tools.

You can also toggle the built-in noclip mode by pressing your second tech action key (<kbd>G</kbd> by default).

### You're all set!
Next: [[Features]]