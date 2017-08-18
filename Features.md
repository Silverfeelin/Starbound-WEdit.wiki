To use any of the features described below, you must hold the corresponding item.  
See the [Usage](https://github.com/Silverfeelin/Starbound-WEdit#usage) instructions for more information on this matter.

#### Quick Navigation:
* [Selection Tool](#selection-tool)
* [Layer Tool](#layer-tool)
* [Color Picker](#color-picker)
* [Paint Bucket](#paint-bucket)
* [Eraser](#eraser)
* [Replace Tool](#replace-tool)
* [Pencil](#pencil)
* [Dye Tool](#dye-tool)
* [Block Pinner](#block-pinner)
* [Block](#block)
* [Stamp](#stamp)
* [Flip Tool](#flip-tool)
* [Schematic Maker](#schematic-maker)
* [Schematic](#schematic)
* [Modifier](#modifier)
* [MatMod Remover](#matmod-remover)
* [MatMod Pinner](#matmod-pinner)
* [MatMod](#matmod)
* [Ruler](#ruler)
* [Hydrator](#hydrator)
* [Dehydrator](#dehydrator)
* [Undo Tool](#undo-tool)
* [All In One Tool](#all-in-one-tool)

#### Selection Tool
This tool allows you to select an area, which is used by the following tools: [Paint Bucket](#paint-bucket), [Eraser](#eraser), [Replace Tool](#replace-tool), [Stamp](#stamp), [Hydrator](#hydrator), [Dehydrator](#dehydrator).

* Hold the left mouse button down and drag the cursor to select an area. Release the mouse button to confirm your selection.
* Press the right mouse button to remove the current selection.

![Selection Tool](https://raw.githubusercontent.com/Silverfeelin/Starbound-WEdit/master/readme/selection-icon.png "Selection Tool")  
[Back to Top](#)

#### Layer Tool
This tool allows you to select either the foreground or background layer in the world, which is used by the following tools: [Replace Tool](#replace-tool), [Modifier](#modifier), [Ruler](#ruler).

* Press the left mouse button to select the foreground layer.
* Press the right mouse button to select the background layer.

![Layer Tool](https://raw.githubusercontent.com/Silverfeelin/Starbound-WEdit/master/readme/layer-icon.png "Layer Tool")  
[Back to Top](#)

#### Color Picker
This tool allows you to select your active block, which is used by the following tools: [Paint Bucket](#paint-bucket), [Replace Tool](#replace-tool), [Pencil](#pencil), [Ruler](#ruler).

* Press the left mouse button while hovering over a block in the foreground to select it.
* Press the right mouse button while hovering over a block in the background to select it.

![Color Picker](https://raw.githubusercontent.com/Silverfeelin/Starbound-WEdit/master/readme/colorpicker-icon.png "Color Picker")  
[Back to Top](#)

#### Paint Bucket
This tool allows you to fill an empty space in your current selection.  
Requires selections made with the [Selection Tool](#selection-tool) and the [Color Picker](#color-picker).

* Press the left mouse button to fill empty space in the foreground.
* Press the right mouse button to fill empty space in the background.

![Paint Bucket](https://raw.githubusercontent.com/Silverfeelin/Starbound-WEdit/master/readme/paintbucket-icon.png "Paint Bucket")  
[Back to Top](#)

#### Eraser
This tool allows you to remove all blocks in your current selection.  
Requires selections made with the [Selection Tool](#selection-tool) and the [Color Picker](#color-picker).

* Press the left mouse button to erase blocks in the foreground.
* Press the right mouse button to erase blocks in the background.

![Eraser](https://raw.githubusercontent.com/Silverfeelin/Starbound-WEdit/master/readme/eraser-icon.png "Eraser")  
[Back to Top](#)

#### Replace Tool
This tool allows you to replace a specific or all blocks in your current selection with a new one.
Requires selections made with the [Selection Tool](#selection-tool), [Layer Tool](#layer-tool) and the [Color Picker](#color-picker).

* Press the left mouse button to replace all blocks matching the one you're currently hovering over.
* Press the right mouse button to replace all blocks.

![Replace Tool](https://raw.githubusercontent.com/Silverfeelin/Starbound-WEdit/master/readme/replace-icon.png "Replace Tool")  
[Back to Top](#)

#### Pencil
This tool allows you to freely draw. Existing blocks will be replaced when you draw over them.  
Requires a selection made with the [Color Picker](#color-picker).

* Hold the left mouse button down to draw in the foreground.
* Hold the right mouse button down to draw in the background.

![Pencil](https://raw.githubusercontent.com/Silverfeelin/Starbound-WEdit/master/readme/pencil-icon.png "Pencil")  
[Back to Top](#)

#### Dye Tool
This tool allows you to set tile colors. The tool makes use of the pencil brush  (see [Settings Interface](https://github.com/Silverfeelin/Starbound-WEdit/wiki/Settings-Interface)).

You can select the color using the Dye Picker interface, which requires [ItemInterfaces](https://github.com/Silverfeelin/Starbound-ItemInterfaces) to be installed.

This tool is not part of the [Compact Interface](https://github.com/Silverfeelin/Starbound-WEdit/wiki/Compact-Interface).

* Hold the left mouse button down to paint tiles in the foreground.
* Hold the right mouse button down to paint tiles in the background.
* Hold shift and press the left or right mouse button to open the Dye Picker interface.

![Dye](https://raw.githubusercontent.com/Silverfeelin/Starbound-WEdit/master/readme/dye-icon.png "Dye")  
[Back to Top](#)

#### Block Pinner
This tool allows you to create an item dedicated to drawing a single block. Not hovering over a block while selecting gives you an item that erases blocks.

* Press the left mouse button while hovering over a block in the foreground to select it.
* Press the right mouse button while hovering over a block in the background to select it.

![Block Pinner](https://raw.githubusercontent.com/Silverfeelin/Starbound-WEdit/master/readme/blockpinner-icon.png "Block Pinner")  
[Back to Top](#)

#### Block
This tool, generated by the [Block Pinner](#block-pinner), functions as a [Pencil](#pencil) for the selected block.

* Hold the left mouse button down to draw the block in the foreground.
* Hold the right mouse button down to draw the block in the background.

![Block](https://raw.githubusercontent.com/Silverfeelin/Starbound-WEdit/master/readme/block-icon.png "Block")  
[Back to Top](#)

#### Stamp
This tool allows you to copy all blocks, objects, liquids and matmods in your current selection. After that, you can paste the copied area elsewhere.  
Requires a selection made with the [Selection Tool](#selection-tool).

* Press the left mouse button to create a copy of your current selection.
* Press the right mouse button to paste the copy. The bottom left corner of your current selection is used to determine the paste area.

![Stamp](https://raw.githubusercontent.com/Silverfeelin/Starbound-WEdit/master/readme/stamp-icon.png "Stamp")  
[Back to Top](#)

#### Flip Tool
This tool allows you to flip the copy made by the [Stamp](#stamp) horizontally or vertically. Everything in the copy will be flipped.

Keep in mind that flipping the copy vertically can can issues with objects, material mods and liquids.

* Press the left mouse button to flip the copy horizontally.
* Press the right mouse button to flip the copy vertically.

![Flip Tool](https://raw.githubusercontent.com/Silverfeelin/Starbound-WEdit/master/readme/flip-icon.png "Flip Tool")  
[Back to Top](#)

#### Schematic Maker
This tool allows you to create a schematic item for the current selection. The copy is identical to a copy made using the [Stamp](#stamp), but will be bound to a new item that will be given to you.  
Requires a selection made with the [Selection Tool](#selection-tool).

* Press the left mouse button to create a schematic for the current selection.

![Schematic Maker](https://raw.githubusercontent.com/Silverfeelin/Starbound-WEdit/master/readme/schematicmaker-icon.png "Schematic Maker")  
[Back to Top](#)

#### Schematic
This tool allows you to create a schematic item for the current selection. The copy is identical to a copy made using the [Stamp](#stamp), but will be bound to a new item that will be given to you. 
Requires a selection made with the [Selection Tool](#selection-tool).

* Press the left mouse button to paste the schematic. The bottom left corner of your current selection is used to determine the paste area.
* Press the right mouse button to delete the schematic from the script's storage. Note that this can **not** be undone!

![Schematic](https://raw.githubusercontent.com/Silverfeelin/Starbound-WEdit/master/readme/schematic-icon.png "Schematic")  
[Back to Top](#)

#### Modifier
This tool allows you to apply matmods to blocks. Matmods are modifications to blocks, such as grass or minerals.  
Requires a selection made with the [Layer Tool](#layer-tool).

* Hold the left mouse button down to apply the matmod to blocks you're hovering over.
* Press the right mouse button to scroll through the list of available matmods.

![Modifier](https://raw.githubusercontent.com/Silverfeelin/Starbound-WEdit/master/readme/modifier-icon.png "Modifier")  
[Back to Top](#)

#### MatMod Remover
This tool allows you to remove matmods from blocks. Matmods are modifications to blocks, such as grass or minerals. As some matmods can not be removed without breaking the block, some blocks will be broken and replaced.

* Hold the left mouse button down to remove matmods from blocks you're hovering over in the foreground.
* Hold the right mouse button down to remove matmods from blocks you're hovering over in the background.

![MatMod Remover](https://raw.githubusercontent.com/Silverfeelin/Starbound-WEdit/80bd519a4a81cbe21593f3dadbcca7d253c28364/readme/modremover-icon.png "MatMod Remover")  
[Back to Top](#)

#### MatMod Pinner
This tool allows you to create an item dedicated to applying a single material mod.

* Press the left mouse button while hovering over a material mod in the foreground to select it.
* Press the right mouse button while hovering over a material mod in the background to select it.

![MatMod Pinner](https://raw.githubusercontent.com/Silverfeelin/Starbound-WEdit/master/readme/modpinner-icon.png "MatMod Pinner")  
[Back to Top](#)

#### MatMod
This tool, generated by the [MatMod Pinner](#matmod-pinner), functions as a [Modifier](#modifier) for the selected Material Mod.

* Hold the left mouse button down to apply the material mod to blocks you're hovering over in the foreground.
* Hold the right mouse button down to apply the material mod to blocks you're hovering over in the background.

![MatMod](https://raw.githubusercontent.com/Silverfeelin/Starbound-WEdit/master/readme/mod-icon.png "MatMod")  
[Back to Top](#)

#### Ruler
This tool allows you to draw straight lines between two points.  
Requires selections made with the [Layer Tool](#layer-tool) and the [Color Picker](#color-picker).

* Press and hold the left mouse button down to make a selection.
* Press the right mouse button to fill the selection.

![Ruler](https://raw.githubusercontent.com/Silverfeelin/Starbound-WEdit/master/readme/ruler-icon.png "Ruler")  
[Back to Top](#)

#### Hydrator
This tool allows you to fill your current selection with a liquid.  
Requires a selection made with the [Selection Tool](#selection-tool).

* Press the left mouse button to fill the selection.
* Press the right mouse button to scroll through the available liquids.

![Hydrator](https://raw.githubusercontent.com/Silverfeelin/Starbound-WEdit/master/readme/hydrator-icon.png "Hydrator")  
[Back to Top](#)

#### Dehydrator
This tool allows you to drain all liquids in your current selection.  
Requires a selection made with the [Selection Tool](#selection-tool).

* Press the left mouse button to drain the selection.

![Dehydrator](https://raw.githubusercontent.com/Silverfeelin/Starbound-WEdit/master/readme/dehydrator-icon.png "Dehydrator")  
[Back to Top](#)

#### Undo Tool
This tool allows you to undo any action from the following tools: [Paint Bucket](#paint-bucket), [Eraser](#eraser), [Replace Tool](#replace-tool), [Stamp](#stamp).

* Press the left mouse button to undo the last step in your undo history.
* Press the right mouse button to remove the last step in your undo history, and thus go back a step.

![Undo Tool](https://raw.githubusercontent.com/Silverfeelin/Starbound-WEdit/master/readme/undo-icon.png "Undo Tool")  
[Back to Top](#)

#### All In One Tool
This tool allows you to do just about anything. By selecting an action in the [[Compact Interface]], this tool will behave as the selected tool. The interface must remain open while using this tool.

![All In One Tool](https://raw.githubusercontent.com/Silverfeelin/Starbound-WEdit/master/readme/allinone.png "All In One")

[Back to Top](#)
