Trade offer factories define how a merchant trades should be generated. In JSON they are represented by a JSON Object, for example:
```json
{
  "type": "...",
  "option_1": "value_1",
  "option_2": "value_2"
}
```
With the `type` being one of the following:

## Overview
| Identifier                                 | Basic Overview                                                                                    | Description |
| ------------------------------------------ | ------------------------------------------------------------------------------------------------- | ----------- |
| `minecraft:buy_for_one_emerald`            | `price`x `item` = 1x Emerald                                                                      | This offer type allows players to give the merchant x number of items, in exchange for one emerald. |
| `minecraft:sell_item`                      | `price`x Emerald = `count`x `item`                                                                | This offer type allows players to give the merchant x emeralds for y items. |
| `minecraft:sell_suspicious_stew`           | 1x Emerald = 1x Suspicious Stew (`effect`)                                                        | This offer type allows merchants to sell a suspicous stew with a defined potion effect. |
| `minecraft:process_item`                   | `price`x Emeralds + `second_count`x `item` = `sell_count`x `sell_item`                            | This offer type is intended to transform one item into another at the cost of emeralds. |
| `minecraft:sell_enchanted_tool`            | (`base_price` + Enchantment Scaled Extra)x Emeralds = 1x `item` (Randomly Enchanted)              | This offer type allows players to buy a randomly enchanted tool, with prices scaled by the enchantment levels. |
| `minecraft:type_aware_buy_for_one_emerald` | `count`x `items[VillagerType]`= 1x Emerald                                                        | This offer type allows players to sell an item which is determined by the villager type, in exchange for one emerald. |
| `minecraft:set_potion_holding_item`        | `price`x Emeralds + `second_count`x `arrow` = `sell_count`x `tipped_arrow` (Random Potion Effect) | This offer type is intended for selling tipped arrows. |
| `minecraft:enchant_book`                   | Enchantment Scaled Cost x Emeralds + 1x Book = 1x Enchanted Book (Randomly Enchanted)             | This offer type allows players to buy a randomly enchanted book in exchange for 1x book plus a number of emeralds scaled to the level of the enchantments. |
| `minecraft:sell_map`                       | `price`x Emeralds + 1x Compass = 1x Exploration Map                                               | This offer allows merchants to sell Exploration maps with defined properties. |
| `minecraft:sell_dyed_armor`                | `price`x Emeralds = 1x `item` (Randomly Dyed)                                                     | This offer allows merchants to sell randomly dyed leather armor. |
| `sjvt:sell_item_for_items`                 | `buy_1` + `buy_2` = `sell`                                                                        | This offer type can be used to create just about any custom trade. |
| `sjvt:type_aware_sell_item_for_items`      | `buy_1[VillagerType]` + `buy_2[VillagerType]` = `sell[VillagerType]`                              | Simmilar to above, however gives the ability to dynamically change trade items in regards to villager type. |

## Vanilla Offer Factory Types
These are the offers used by the base game, if you wish to keep things as 'vanilla feeling' as possible, you should probably restrict yourself to these.

***

### `minecraft:buy_for_one_emerald`
**`price`x `item` = 1x Emerald**  
This offer type allows players to give the merchant x number of items, in exchange for one emerald.   
#### Example
```json
{
  "type": "minecraft:buy_for_one_emerald",
  "item": "minecraft:paper",
  "price": 24,
  "max_uses": 16,
  "experience": 2
}
```
#### Options
| Name | Type | Description | Default |
| ---- | ---- | ----------- | ------- |
| `item` | Identifier | The identifier of the input item | - |
| `price` | int | The amount required of `item` | 1 |
| `max_uses` | int | The maximum number of trades until the merchant has to restock | 12 |
| `experience` | int | The experience that the villager will gain per trade | 2 |

***

### `minecraft:sell_item` 
**`price`x Emerald = `count`x `item`**  
This offer type allows players to give the merchant x emeralds for y items.   
#### Example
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
#### Options
| Name | Type | Description | Default |
| ---- | ---- | ----------- | ------- |
| `item` | Identifier | The identifier of the output item | - |
| `count` | int | The amount sold of `item` | 1 |
| `price` | int | The number of emeralds required per trade | 1 |
| `max_uses` | int | The maximum number of trades until the merchant has to restock | 12 |
| `experience` | int | The experience that the villager will gain per trade | 2 |

***

### `minecraft:sell_suspicious_stew` 
**1x Emerald = 1x Suspicious Stew (`effect`)**  
This offer type allows merchants to sell a suspicous stew with a defined potion effect.
#### Example
```json
{
  "type": "minecraft:sell_suspicious_stew",
  "effect": "minecraft:night_vision",
  "duration": 200,
  "experience": 2
}
```
#### Options
| Name | Type | Description | Default |
| ---- | ---- | ----------- | ------- |
| `effect` | Identifier | The identifier of the stew's status effect | - |
| `duration` | int | The duration the effect should last (ticks)  | - |
| `experience` | int | The experience that the villager will gain per trade | 2 |

***

### `minecraft:process_item` 
**`price`x Emeralds + `second_count`x `item` = `sell_count`x `sell_item`**  
This offer type is intended to transform one item into another at the cost of emeralds.  
#### Example
```json
{
  "type": "minecraft:process_item",
  "price": 1,
  "item": "minecraft:gravel",
  "second_count": 10,
  "sell_item":"minecraft:flint",
  "sell_count": 10
}
```
#### Options
| Name | Type | Description | Default |
| ---- | ---- | ----------- | ------- |
| `item` | Identifier | The identifier of the second input item | - |
| `second_count` | int | The amount required of `item` | 1 |
| `price` | int | The number of emeralds required per trade | 1 |
| `sell_item` | Identifier | The identifier of the output item | - |
| `sell_count` | int | The output amount of `sell_item` | 1 |
| `max_uses` | int | The maximum number of trades until the merchant has to restock | 12 |
| `experience` | int | The experience that the villager will gain per trade | 2 |

***

### `minecraft:sell_enchanted_tool` 
**(`base_price` + Enchantment Scaled Extra)x Emeralds = 1x `item` (Randomly Enchanted)**  
This offer type allows players to buy a randomly enchanted tool, with prices scaled by the enchantment levels.
#### Example
```json
{
  "type": "minecraft:sell_enchanted_tool",
  "item": "minecraft:iron_shovel",
  "base_price": 10,
  "max_uses": 12,
  "experience": 2
}
```
#### Options
| Name | Type | Description | Default |
| ---- | ---- | ----------- | ------- |
| `item` | Identifier | The identifier of the tool | - |
| `base_price` | int | The minimum number of emeralds per trade (this number is further scaled up by the enchantement levels)  | - |
| `max_uses` | int | The maximum number of trades until the merchant has to restock | 12 |
| `experience` | int | The experience that the villager will gain per trade | 2 |
| `price_multiplier` | float | The mulitplier used to scale high-demand extra cost | 0.05 |

***

### `minecraft:type_aware_buy_for_one_emerald` 
**`count`x `items[VillagerType]`= 1x Emerald**  
This offer type allows players to sell an item which is determined by the villager type, in exchange for one emerald.   
#### Example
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
#### Options
| Name | Type | Description | Default |
| ---- | ---- | ----------- | ------- |
| `items` | VillagerTypeMap (Identifier) | A map of villager types to item identifiers | - |
| `count` | int | The number of the selected input item required for the trade | 1 |
| `max_uses` | int | The maximum number of trades until the merchant has to restock | 12 |
| `experience` | int | The experience that the villager will gain per trade | 2 |

***

### `minecraft:set_potion_holding_item` 
**`price`x Emeralds + `second_count`x `arrow` = `sell_count`x `tipped_arrow` (Random Potion Effect)**  
This offer type is intended for selling tipped arrows.
#### Example
```json
{
  "type": "minecraft:set_potion_holding_item",
  "second_count": 6,
  "price": 10
}
```
#### Options
| Name | Type | Description | Default |
| ---- | ---- | ----------- | ------- |
| `arrow` | Identifier | The input item's identifier | `minecraft:arrow` |
| `second_count` | int | The number of `arrow` required for the trade | 1 |
| `tipped_arrow` | Identifier | The output (potion holding) item's identifier | `minecraft:tipped_arrow` |
| `sell_count` | int | The number of `tipped_arrow` outputed from the trade | `second_count` |
| `price` | int | The number of emeralds required per trade | 1 |
| `max_uses` | int | The maximum number of trades until the merchant has to restock | 12 |
| `experience` | int | The experience that the villager will gain per trade | 2 |

***

### `minecraft:enchant_book` 
**Enchantment Scaled Cost x Emeralds + 1x Book = 1x Enchanted Book (Randomly Enchanted)**  
This offer type allows players to buy a randomly enchanted book in exchange for 1x book plus a number of emeralds scaled to the level of the enchantments.   
#### Example
```json
{
  "type": "minecraft:enchant_book",
  "experience": 1
}
```
#### Options
| Name | Type | Description | Default |
| ---- | ---- | ----------- | ------- |
| `experience` | int | The experience that the villager will gain per trade | 2 |

***

### `minecraft:sell_map` 
**`price`x Emeralds + 1x Compass = 1x Exploration Map**  
This offer allows merchants to sell Exploration maps with defined properties.  
#### Example
```json
{
  "type": "minecraft:sell_map",
  "price": 10,
  "feature": "minecraft:mineshaft",
  "icon": "blue_marker",
  "max_uses": 1,
  "experience": 10
}
```
#### Options
| Name | Type | Description | Default |
| ---- | ---- | ----------- | ------- |
| `price` | int | The number of emeralds required per trade | 1 |
| `feature` | Identifier | The ID of the feature the map should point to | `minecraft:mansion` |
| `icon` | MapIcon | The map icon type to display at the feature | `MANSION` |
| `max_uses` | int | The maximum number of trades until the merchant has to restock | 12 |
| `experience` | int | The experience that the villager will gain per trade | 2 |

***

### `minecraft:sell_dyed_armor` 
**`price`x Emeralds = 1x `item` (Randomly Dyed)**  
This offer allows merchants to sell randomly dyed leather armor.
#### Example
```json
{
  "type": "minecraft:sell_dyed_armor",
  "item": "minecraft:leather_helmet",
  "price": 16,
  "max_uses": 2,
  "experience": 12
}
```
#### Options
| Name | Type | Description | Default |
| ---- | ---- | ----------- | ------- |
| `item` | Identifier | The identifier of the leather armor to sell | - |
| `price` | int | The number of emeralds required per trade | 1 |
| `max_uses` | int | The maximum number of trades until the merchant has to restock | 12 |
| `experience` | int | The experience that the villager will gain per trade | 2 |

***

## Extra Offer Types
These are extra offer types built into SJVT to allow for extra functionality.

### `sjvt:sell_item_for_items` 
**`buy_1` + `buy_2` = `sell`**  
This offer type can be used to create just about any custom trade. The items are either paresed as a regular item is a string or parsed as NBT and loaded as a stack is an object. (Note: that this means if no `Count` is defined, `0` is assumed)   
#### Example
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
  "experience": 8
}
```
#### Options
| Name | Type | Description | Default |
| ---- | ---- | ----------- | ------- |
| `buy_1` | Identifier/Item NBT | The first input item | - |
| `buy_2` | Identifier/Item NBT | The second input item | `minecraft:air` |
| `sell` | Identifier/Item NBT | The output item | - |
| `max_uses` | int | The maximum number of trades until the merchant has to restock | 12 |
| `experience` | int | The experience that the villager will gain per trade | 2 |

***

### `sjvt:type_aware_sell_item_for_items` 
**`buy_1[VillagerType]` + `buy_2[VillagerType]` = `sell[VillagerType]`**  
Simmilar to above, however gives the ability to dynamically change trade items in regards to villager type.
#### Example
```json
{
  "type": "sjvt:type_aware_sell_item_for_items",
  "buy_1": {
    "default": "minecraft:grass",
    "minecraft:desert": "minecraft:cactus",
    "minecraft:jungle": "minecraft:vine",
    "minecraft:savanna": "minecraft:dead_bush",
    "minecraft:snow": "minecraft:spruce_sapling",
    "minecraft:swamp": "minecraft:lily_pad",
    "minecraft:taiga": "minecraft:fern"
  },
  "buy_2": {
    "default": "minecraft:emerald",
    "minecraft:desert": "minecraft:gold_ingot"
  },
  "sell": {
    "default": {
      "id": "minecraft:grass",
      "Count": 1,
      "tag": {
        "display": {
          "Name": "{\"text\":\"Plains Grass\"}"
        }
      }
    },
    "minecraft:desert": {
      "id": "minecraft:cactus",
      "Count": 1,
      "tag": {
        "display": {
          "Name": "{\"text\":\"Desert Cactus\"}"
        }
      }
    },
    "minecraft:jungle": {
      "id": "minecraft:vine",
      "Count": 1,
      "tag": {
        "display": {
          "Name": "{\"text\":\"Jungle Vines\"}"
        }
      }
    },
    "minecraft:savanna": {
      "id": "minecraft:dead_bush",
      "Count": 1,
      "tag": {
        "display": {
          "Name": "{\"text\":\"Savanna Bush\"}"
        }
      }
    },
    "minecraft:snow": {
      "id": "minecraft:spruce_sapling",
      "Count": 1,
      "tag": {
        "display": {
          "Name": "{\"text\":\"Snowy Sapling\"}"
        }
      }
    },
    "minecraft:swamp": {
      "id": "minecraft:lily_pad",
      "Count": 1,
      "tag": {
        "display": {
          "Name": "{\"text\":\"Swampy Lily Pad\"}"
        }
      }
    },
    "minecraft:taiga": {
      "id": "minecraft:fern",
      "Count": 1,
      "tag": {
        "display": {
          "Name": "{\"text\":\"Taiga Fern\"}"
        }
      }
    }
  },
  "max_uses": 10,
  "experience": 2
}
```
#### Options
| Name | Type | Description | Default |
| ---- | ---- | ----------- | ------- |
| `buy_1` | VillagerTypeMap (Identifier/Item NBT) | A map of villager types to the first input items | - |
| `buy_2` | VillagerTypeMap (Identifier/Item NBT) | A map of villager types to the second input items | `minecraft:air` |
| `sell` | VillagerTypeMap (Identifier/Item NBT) | A map of villager types to output items | - |
| `max_uses` | int | The maximum number of trades until the merchant has to restock | 12 |
| `experience` | int | The experience that the villager will gain per trade | 2 |