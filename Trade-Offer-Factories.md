# Trade Offer Factories
Trade offer factories define what a trade should be. In JSON they are represented by a JSON Object, for example:
```json
{
  "type": "...",
  "option_1": "value_1",
  "option_2": "value_2"
}
```
With the `type` being one of the following:
## Default Offer Types
These are the offers used by the base game, if you wish to keep things as 'vanilla feeling' as possible, you should probably restrict yourself to these.

### `minecraft:buy_for_one_emerald` (`price`x `item` = 1x Emerald)
This offer type allows players to give the merchant x number of items, in exchange for one emerald.   
Example:
```json
{
  "type": "minecraft:buy_for_one_emerald",
  "item": "minecraft:paper",
  "price": 24,
  "max_uses": 16,
  "experience": 2
}
```

### `minecraft:sell_item` (`price`x Emerald = `count`x `item`)
This offer type allows players to give the merchant x emeralds for y items.   
Example:
```json
{
  "type": "minecraft:sell_item",
  "item": "minecraft:bookshelf",
  "price": 9,
  "count": 1,
  "max_uses": 12,
  "experience": 1
}
```

### `minecraft:sell_suspicious_stew` (1x Emerald = 1x Suspicious Stew (`effect`))

### `minecraft:process_item` (`price`x Emeralds + `second_count`x `item` = `sell_count`x `sell_item`)

### `minecraft:sell_enchanted_tool` ((`base_price` + Enchantment Level Extra)x Emeralds = 1x `item` (Randomly Enchanted))

### `minecraft:type_aware_buy_for_one_emerald` (`count`x `map[VillagerType]`= 1x Emerald)
This offer type allows players to sell an item which is determined by the villager type, in exchange for one emerald.   
Example:
```json
{
  "type": "minecraft:type_aware_buy_for_one_emerald",
  "items": {
    "minecraft:desert": "minecraft:cactus",
    "minecraft:jungle": "minecraft:vine",
    "minecraft:plains": "minecraft:grass",
    "minecraft:savanna": "minecraft:dead_bush",
    "minecraft:snow": "minecraft:spruce_sapling",
    "minecraft:swamp": "minecraft:lily_pad",
    "minecraft:taiga": "minecraft:fern"
  },
  "count": 3,
  "max_uses": 10,
  "experience": 2
}
```

### `minecraft:set_potion_holding_item` (`price`x Emeralds + `second_count`x `arrow` = `sell_count`x `tipped_arrow` (Random Potion Effect))

### `minecraft:enchant_book` (Enchantment Scaled Cost x Emeralds + 1x Book = 1x Enchanted Book (Randomly Enchanted))
This offer type allows players to buy a randomly enchanted book in exchange for 1x book plus a number of emeralds scaled to the level of the enchantments.   
Example:
```json
{
  "type": "minecraft:enchant_book",
  "experience": 1
}
```

### `minecraft:sell_map` (`price`x Emeralds + 1x Compass = 1x Exploration Map)
### `minecraft:sell_dyed_armor` (`price`x Emeralds = 1x `item` (Randomly Dyed))

## Extra Offer Types
These are extra offer types built into SJVT to allow for extra functionality.

### `sjvt:sell_item_for_items` (`buy_1` + `buy_2` = `sell`)
This offer type can be used to create just about any custom trade.   
Example:
```json
{
  "type": "sjvt:sell_item_for_items",
  "buy_1": {
    "id": "minecraft:gold_ingot",
    "Count": 3
  },
  "buy_2": {
    "id": "minecraft:netherite_scrap",
    "Count": 3
  },
  "sell": "minecraft:netherite_ingot",
  "max_uses": 10,
  "experience": 2
}
```