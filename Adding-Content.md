WEdit can be patched to include new materials, mods and liquids. This'll allow you to access content from other mods more easily.

> Note that tools such as the [color picker](https://github.com/Silverfeelin/Starbound-WEdit/wiki/Features#color-picker) and [stamp](https://github.com/Silverfeelin/Starbound-WEdit/wiki/Features#stamp) will work without having to patch the WEdit files.

**Quick Navigation**
* [Materials](#materials)
* [Mods](#mods)
* [Liquids](#liquids)

## Materials

`/interface/wedit/materialPicker/materials.json.patch`
```json
[
  {
    "op": "add",
    "path": "/-",
    "value": { "name": "materialName", "buttonImage": "materialName.png" }
  }
]
```

* The `materialName` must be a valid material identifier.
* The `materialName.png` file must exist in `/interface/wedit/materialPicker/materials`.
  * [View templates](https://github.com/Silverfeelin/Starbound-WEdit/tree/master/interface/wedit/materialPicker/materials).

## Mods

`/interface/wedit/matmodPicker/matmods.json.patch`
```json
[
  {
    "op": "add",
    "path": "/-",
    "value": { "name": "matmodName", "buttonImage": "matmodName.png" }
  }
]
```

* The `matmodName` must be a valid matmod identifier.
* The `matmodName.png` file must exist in `/interface/wedit/matmodPicker/mods`.
  * [View templates](https://github.com/Silverfeelin/Starbound-WEdit/tree/master/interface/wedit/matmodPicker/mods).

## Liquids

`/interface/wedit/matmodPicker/matmods.json.patch`
```json
[
  {
    "op": "add",
    "path": "/-",
    "value": { "name": "liquidName", "liquidId": 999, "buttonImage": "liquidName.png" }
  }
]
```

* The `liquidName` must be a valid liquid name.
* The `liquidId` (`999`) must be a valid liquid identifier.
* The `liquidName.png` file must exist in `/interface/wedit/matmodPicker/mods`.
  * [View templates](https://github.com/Silverfeelin/Starbound-WEdit/tree/master/interface/wedit/liquidPicker/liquids).
