# About
This mod has a few simple global configuration values that affect all dimensions that this mod recognize. This configuration page can be found on the Neoforge mod menu:

| Property | Type | Default | Description
| --- | --- | --- | --- |
| Recency window generation | int | `10` | Amount of schematic files to keep in history window. This affects the weight penalty, where many schematics of the same family in the recency video will incur the weight penalty |
| Minimum initial rooms | int | `500` | Minimum amount of rooms expected. This aggressively lets the initial rooms have many connections to expand upon |
| Room steps per tick | int | `10` | Number of rooms to generate per tick. Increase this value to allow the mod to generate the number of rooms faster, reduce this value to prevent CPU load | 
| Teleport range | int | `2560000` | Max radius of blocks from 0, 0 that a player can end up on random teleportation | 

For more in-depth configuration options, refer to [datapack documentation](https://github.com/denialpan/liminalness/wiki/Datapack-Documentation) and [schematic specifics](https://github.com/denialpan/liminalness/wiki/Schematic-Specifics).