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
### `minecraft:buy_for_one_emerald` (`price`x `item` = 1x Emerald)
### `minecraft:sell_item` (`price`x Emerald = `count`x `item`)
### `minecraft:sell_suspicious_stew` (1x Emerald = 1x Suspicious Stew (`effect`))
### `minecraft:process_item` (`price`x Emeralds + `second_count`x `item` = `sell_count`x `sell_item`)
### `minecraft:sell_enchanted_tool` ((`base_price` + Enchantment Level Extra)x Emeralds = 1x `item` (Randomly Enchanted))
### `minecraft:type_aware_buy_for_one_emerald` (`count`x `map[VillagerType]`= 1x Emerald)
### `minecraft:set_potion_holding_item` (`price`x Emeralds + `second_count`x `arrow` = `sell_count`x `tipped_arrow` (Random Potion Effect))
### `minecraft:enchant_book` (Enchantment Scaled Cost x Emeralds + 1x Book = 1x Enchanted Book (Randomly Enchanted))
### `minecraft:sell_map` (`price`x Emeralds + 1x Compass = 1x Exploration Map)
### `minecraft:sell_dyed_armor` (`price`x Emeralds = 1x `item` (Randomly Dyed))