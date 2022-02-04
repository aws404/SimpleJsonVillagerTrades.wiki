Trade Offers are defined in data files located at `data/<namespace>/trade_offers/`, the name of files can be any valid resource name (ie. all lower case and no spaces) ending in `.json`.   
For full examples, see the [testmod datapack](https://github.com/aws404/SimpleJsonVillagerTrades/tree/1.18/src/testmod/resources).

## Building a Trade Offer JSON File
First, define the profession that the trades will apply to (or `minecraft:wandering_trader` for Wandering Trader offers).
```json
{
  "profession": "minecraft:cartographer"
}
```
You can then choose if this file will replace existing trades or be additional. For compatability with other packs, this should almost always be `false`.
```json
{
  "profession": "minecraft:cartographer",
  "replace": false
}
```
Now, we can define the level villager/trader levels we want to modify. See [Trade Levels Definitions](./Trade-Levels-Defined) to learn how these relate to the selection of trades.
```json
{
  "profession": "minecraft:cartographer",
  "replace": false,
  "offers": {
    "apprentice": [
    ]
  }
}
```
We can now add [Trade Offer Factories](./Trade-Offer-Factory-Types) to the level. In this example, the villager will take 24x paper in exchange for 1 emerald.

### Full Example 
```json
{
  "profession": "minecraft:cartographer",
  "replace": false,
  "offers": {
    "novice": [
      {
        "type": "minecraft:buy_for_one_emerald",
        "item": "minecraft:paper",
        "price": 24,
        "max_uses": 16,
        "experience": 2
      }
    ]
  }
}
```

## Recomended Max Uses and Experience Values
Here are some recomended values based of the vanilla trades.
- Standard Trade Max Uses: 12
- Common Trade Max Uses: 16
- Rare Trade Max Uses: 3
- Sell XP:
  - Novice: 1
  - Apprentice: 5
  - Journeyman: 10
  - Expert: 15
  - Master: 30
- Buy XP:
  - Novice: 2
  - Apprentice: 10
  - Journeyman: 20
  - Expert: 30
  - Master: 30

