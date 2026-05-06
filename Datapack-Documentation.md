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
             └── example.json
         └── dimension_mod_specific/
             └── example.json
         └── dimension_type/
             └── example.json
         └── schematics/
             ├── example_room_1.schem
             ├── example_room_2.schem
             └── example_room_3.schem
```
For dimension creation, it is very similar to how vanilla datapack dimensions are defined, with the same format of Minecraft 1.21.1 of providing a dimension, a dimension type, and a worldgen biome, at the bare minimum.

## Datapack file examples
Because this mod introduces a completely new generation system, there are requirements needed to be specified in order for the mod to recognize the custom dimension and to incorporate the proper schematic spawning mechanics.

### `dimension/example.json`
Provided below is an example that the mod itself uses to define its internal dimension. This format can be used for custom datapack dimensions:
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