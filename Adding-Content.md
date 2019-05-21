The WEdit can be patched to include new materials, mods and liquids.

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

TODO, but basically the same as materials.

## Liquids

TODO, but basically the same as materials with an additional parameter `liquidId`.