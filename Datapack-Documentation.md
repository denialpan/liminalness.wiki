# About
To pair with this mod's custom generation system, it is possible to create entirely custom dimensions of varying properties and custom schematics to create a new feel and appearance however you like.

### Example datapack structure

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
         └── dimension_mod_specific/
             └── example_specifics.json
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