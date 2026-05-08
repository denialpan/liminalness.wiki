# About
To pair with this mod's custom generation system, it is possible to create entirely custom dimensions of varying properties and custom schematics to create a new feel and appearance however you like.

### Example datapack structure
An example datapack is available for download [here](https://github.com/denialpan/liminalness/tree/main/example_datapack).

```
// Quick datapack structure example to customize how schematic files will be read, and to register new schematic files
// these files can be pretty much named anything

<datapack root>/
 ├── pack.png
 ├── pack.mcmeta
 └── data/
     └── example_namespace/
         └── dimension/
             └── example_dimension.json
         └── dimension_custom_dimension/
             └── example_dimension.json
         └── dimension_type/
             └── example_type.json
         └── schematics/
             ├── example_room_1.schem
             ├── example_room_2.schem
             └── example_room_3.schem
         └── worldgen/
             └── biome/
                 └── example_biome.json
```
For dimension creation, it is very similar to how vanilla datapack dimensions are defined, with the same format of Minecraft 1.21.1 of providing a dimension, a dimension type, and a worldgen biome, at the bare minimum.

## Datapack file examples
Because this mod introduces a completely new generation system, there are requirements needed to be specified in order for the mod to recognize the custom dimension and to incorporate the proper schematic spawning mechanics.

### `dimension_custom_dimension/example.json`
Provided below is a format that the mod parses through specifically for the mod, contents that are not used or traditionally found in datapacks. **This must must have the same name as the `.json` in `dimension/`.** This file dictates many custom settings for the dimension and the properties of schematics, with its description and values displayed in the following tables:
```
{
  "player_spawn_generation_y": 128,
  "dimension_min_y": 0,
  "dimension_max_y": 384,
  "fill_space": "minecraft:smooth_sandstone",
  "generation_radius_horizontal": 64,
  "generation_radius_vertical": 16,
  "steps_per_tick": 10,
  "min_rooms": 100,

  "default_weight": 50,
  "default_mirrored_variants": true,
  "default_literal_match": true,
  "default_can_connect_itself_vertically": true,
  "default_can_connect_itself_horizontally": true,
  "default_schematics_dir": "schematics",
  "default_schematic_levels": [1],
  "default_weight_penalty": 0,

  "schematics": [
    {
      "name": "example_room_1.schem",
      "weight": 1,
      "can_connect_itself_vertically": false,
      "can_connect_itself_horizontally": false,
      "levels": [1]
    }
  ]
}
```
| Property | Type | Default | Description |
| --- | --- | --- | --- |
| player_spawn_generation_y | int | `128` | The initial spawn y location that the player will spawn at, as well as the first room |
| dimension_min_y | int | `0` | The fill space y level minimum height. This is not the same as defining the minimum bounds of the dimension |
| dimension_max_y | int | `0` | The fill space y level maximum height. This is not the same as defining the maximum bounds of the dimension |
| fill_space | Minecraft Block Type | `minecraft:air` | The filled space of the dimension that rooms carve into, from `dimension_min_y` to `dimension_max_y` |
| generation_radius_horizontal | int | 64 | Radius of horizontal block distance to detect player location to continue generation from | 
| generation_radius_horizontal | int | 16 | Radius of vertical block distance to detect player location to continue generation from |

***This table only includes the properties of the dimension. For the properties that are for schematics, refer to [here](https://github.com/denialpan/liminalness/wiki/Schematic-Specifics#schematics).***

### `schematics/`
This folder has no configuration on its own, it solely consists of reading schematic `.schem` files during world loading. Individual schematic configuration is available, refer to here.

### `dimension/example_dimension.json`
Provided below is an example that the actual mod itself uses to define its internal dimension. This format can be used for custom datapack dimensions:
```
{
  "type": "example_namespace:example",
  "generator": {
    "type": "liminalness:gen_frontier", // MUST include liminalness:gen_frontier as the generator type
    "biome_source": {
      "type": "minecraft:fixed",
      "biome": "example:example_biome"
    }
  }
}
```
***Note: for the generator type, it must be defined as `liminalness:gen_frontier`, as this is the custom generator that the mod uses to generate the rooms.***

### `dimension_type/example_type.json`
Provided below is an example that the actual mod itself uses to define its internal dimension type. This format can be used for custom datapack dimensions:
```
{
  "has_skylight": true,
  "has_ceiling": false,
  "has_ender_dragon_fight": false,
  "coordinate_scale": 1,
  "has_fixed_time": true,
  "ambient_light": 0,
  "skybox": "none",
  "cardinal_light": "default",
  "ultrawarm": false,
  "natural": false,
  "piglin_safe": false,
  "respawn_anchor_works": false,
  "bed_works": false,
  "has_raids": false,
  "infiniburn": "#minecraft:infiniburn_overworld",
  "min_y": 0,
  "height": 512,
  "logical_height": 384,
  "monster_spawn_light_level": 0,
  "monster_spawn_block_light_limit": 0,
  "effects": "minecraft:the_nether"
}
```
There are no restrictions similar to `dimension/example_dimension.json`, the properties for this json can be collected from a [1.21.1 datapack dimension generator](https://misode.github.io/dimension-type/).

### `worldgen/biome/example_biome.json`
Provided below is an example that the actual mod itself uses to define its internal dimension biome type. This format can be used for custom datapack dimensions:
```
{
  "temperature": 0,
  "downfall": 0,
  "has_precipitation": false,
  "effects": {
    "sky_color": 0,
    "fog_color": 0,
    "water_color": 0,
    "water_fog_color": 0
  },
  "spawners": {},
  "spawn_costs": {},
  "carvers": {},
  "features": []
}
```
There are no restrictions similar to `dimension/example_dimension.json`, the properties for this json can be collected from a [1.21.1 datapack worldgen biome generator](https://misode.github.io/worldgen/biome/).