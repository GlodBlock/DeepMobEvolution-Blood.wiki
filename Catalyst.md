## Structure
`catalyst`: The catalyst item definition. It has three sub values: `id`, `meta`, `NBT`.

`id`: String value. The catalyst item's resource location. 

`meta`: Integer value. Optional (`Default: 0`). The meta data of the catalyst item. 

`NBT`: String value. Optional (`Default: null`). The NBT tag of the catalyst item. If this property leaves empty or null, the catalyst will ignore NBT value.

If you installed `CraftTweaks`, you can use `/ct hand` in game to get these infos.

![image](https://user-images.githubusercontent.com/60341015/224332268-7fe06261-d1c4-447c-b0c7-9be4908f7980.png)

![image](https://user-images.githubusercontent.com/60341015/224332589-1157da7e-c689-4fa1-a9a4-68b075191b67.png)

![image](https://user-images.githubusercontent.com/60341015/224332943-80b3fcc6-e4f0-4fe3-bb80-bd1453ccf8dd.png)

`multiplier`: Double value. The additional multiplier catalyst provided for base output of life essence.

`operations`: Integer value. It is how many operations this catalyst can last.

## Example

Add red wool as catalyst. It provides 8.0x multiplier and lasts 3 operations.
```
{
  "catalyst": {
    "id": "minecraft:wool",
    "meta": 14
  },
  "multiplier": 8.0,
  "operations": 3
}
```