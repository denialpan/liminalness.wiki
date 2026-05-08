# About
This mod has a few simple global configuration values that affect all dimensions that this mod recognize. This configuration page can be found on the Neoforge mod menu:

| Property | Type | Default | Description
| --- | --- | --- | --- |
| Recency window generation | int | `10` | Amount of schematic files to keep in history window. This affects the weight penalty, where many schematics of the same family in the recency video will incur the weight penalty |
| Minimum initial rooms | int | `500` | Minimum amount of rooms expected. This aggressively lets the initial rooms have many connections to expand upon |
| Room steps per tick | int | `10` | Number of rooms to generate per tick. Increase this value to allow the mod to generate the number of rooms faster, reduce this value to prevent CPU load | 
| Teleport range | int | `2560000` | Max radius of blocks from 0, 0 that a player can end up on random teleportation | 
| Chest loot enchantments | boolean | `true` | Random chest loot can spawn with enchantments |
| Chest loot Illegal enchantments | boolean | `true` | Random chest loot can spawn generate illegal enchantment combinations |
| Chest loot # unique items | int | `12` | Number of unique item stacks that can spawn in a generated chest |
| Chest loot # of item per unique | int | `20` | Maximum count rolled for each generated chest item stack |
| Chest loot # of enchantments | int | `5` | Maximum number of enchantments that can be applied to one generated item stack |
| Chest loot enchantment roll chance | int | `20` | Percent chance that a generated item stack will roll enchantments |
| Chest loot blacklist modids | String[] | `""` | Mod ids whose items should be excluded from generated chest loot |

For more in-depth configuration options, refer to [datapack documentation](https://github.com/denialpan/liminalness/wiki/Datapack-Documentation) and [schematic specifics](https://github.com/denialpan/liminalness/wiki/Schematic-Specifics).