# About
Datapacks can include custom schematic files, each with their varying properties. There are some specifics required for schematics to be properly recognized and to have property connections to other schematics during generation, however, none are very restrictive on their own, and the freedom to create schematics is fairly unhindered when creating any design.

## Builders can contribute!
As of August 8, 2026, builders are able to contribute directly to the mod before the initial release. If you wish to create your own build and have it incorporated officially in the mod, join the [discord](https://discord.com/invite/SMPYEU8uEY) and share your builds.

## Structural Requirements
In order for schematic files to properly generate and connect to other schematic files, connection points in the form of rectangular planes need to be created. These are fairly simple, however the combination and properties can allow for a near infinite amount of unique combinations to occur.
### Connection planes
These are 2d rectangular planes that are "openings" for other schematics to recognize. These planes come with three distinct properties: width, height, and stained glass pattern. For these connection planes, they follow these restrictions:
- All vanilla stained glass are explicitly registered as connection plane block types
  - This also means that you cannot use vanilla stained glass in the wall boundaries or corners of your builds, as they will be automatically be replaced with air. They can exist within the centers of schematics however for decorative purposes.
- Connection planes must consist only of rectangles, no odd shapes.
- Connection planes must be at the wall boundaries of the schematic.
- Connection planes must sit only on one side of the bounds of schematic. Therefore, it cannot be on a corner or edge, only faces.
- Connection planes must be same width, height, and logical stained glass pattern
  - i.e. a patterned stained glass plane of `width * height` will only connect to another same patterned stained glass plane of same `width * height`
  - i.e. a lime stained glass connection plane plane of `width * height` will NOT connect to another lime stained glass connection plane of different `width * height`
  - i.e. a lime stained glass connection plane plane of `width * height` will NOT connect to blue stained glass connection plane of same `width * height`
### Schematics
While schematics can come in nearly any size to contain anything, there are some requirements and important information here as well
- Minimum schematic size is `3x3x3` blocks, as the minimum connection plane size is a 1x1 stained glass block
- Schematics can have multiple connections on the same facing plane, so long as they are not connected, it will be seen as its own individual rectangular shape.
- You do not need to create rotated versions of your builds, the mod automatically does this in every 4 cardinal directions for each individual schematic.
  - Automatic vertical rotation is not supported, as some block entities cannot be rotated vertically, like a vertical furnace.

There is additional support to customize the properties of schematics themselves, such as their spawning rate, connection possibilities, variant types, etc. This is done in the file located at `data/<namespace>/dimension_custom_configuration/`. The following contains only the properties and table descriptions that pertain to schematics, for global dimension configuration values, refer to [datapack documentation](https://github.com/denialpan/liminalness/wiki/Datapack-Documentation):
```
{
// assume dimension properties exist above here

"default_weight": 50,
  "default_mirrored_variants": true,
  "default_literal_match": true,
  "default_can_connect_itself_vertically": true,
  "default_can_connect_itself_horizontally": true,
  "default_schematic_levels": [1],
  "default_weight_penalty": 0,

  "schematics": [
    {
      "name": "ddd_backrooms_level_1_hall_intersection_1.schem",
      "weight": 1,
      "can_connect_itself_vertically": false,
      "can_connect_itself_horizontally": false,
      "levels": [1]
    },
  ]
}
```
| Property | Type | Default | Description |
| --- | --- | --- | --- |
| default_weight | int | `50` | This is the weighted value out of total weights given for schematics. This effectively is the chance rate at which a schematic would generate |
| default_mirrored_variants | boolean  | `true` | Whether mirrored variants of the schematic would generate automatically |
| default_literal_match | boolean | `true` | Whether the connection planes must canonically match. For example, the connection planes opposite facing into each other line up. If set to `false`, then as long as the connection plane contains the same width, height, and stained glass pattern, then it will be considered a valid connection |
| default_can_connect_itself_vertically | boolean | `true` | Whether a schematic and its rotated variants can connect to itself vertically |
| default_can_connect_itself_horizontally | boolean | `true` | Whether a schematic and its rotated variants can connect to itself horizontally |
| default_schematic_levels | int array | `[1]` | The valid levels that a schematic can connect to. This helps in creating a leveling system, as well as aid in creating infinitely many unique connections. For example, shematics with a level of [1, 2, 3] allow connections from other schematics of levels any of 1, 2, or 3. However, a schematic level of only [1, 2] will not connect to a schematic level of [3, 4] |
| default_weight_penalty | int | `0` | The weight penalty incurred when this schematic and its variants generate. This aids in preventing a schematic with many connections to dominate generation. For example, if a schematic has a starting `"weight": 50"` with `"weight_penalty": 5`, then every time this schematic generates, its effective weight will be reduced to `"weight": 45` temporarily, reducing its next chance to generate out of the collective weight pool |

***This table includes the values and descriptions for default schematic values. To add explicit overrides to individual schematic files, remove the `default_` prefix from the property name.*** ***This table only includes the properties of the dimension. For the properties that are for dimension, refer to [here](https://github.com/denialpan/liminalness/wiki/Datapack-Documentation#dimension_custom_dimensionexamplejson).***

### Designing your build
There are no design restrictions for this section, however, similar as before, there are information that is good to know in the building process.
- Use only vanilla blocks for Minecraft 1.21.1, as this mod is intended for this version and vanilla gameplay.
  - Custom content is theoretically possible, as the mod pulls its contents from the item registry after the game loads, but by default, this mod will not include external mod dependencies to load those contents properly. If custom content is found but the game does not have the mod, they will simply be replaced to `minecraft:air` blocks.
- Limit schematic sizes to `30x30x30` blocks.
  - This is not a strict requirement, just a recommendation. Be aware that the larger the schematic, the more that the mod has to write each block, including carving out `minecraft:air` blocks for traversable areas.
  - If you wish to create large builds or points of interest, divide your build into smaller schematic parts, then create unique one-time-use connection points.
- Blocks of `minecraft:air` should be used as traversable areas.
  - It is recommended that walls, ceilings, and ground should be flush all around the schematic boundaries when facing outwards. If your schematic contains blocks of `minecraft:air` from outwards sides of your primary build, those air blocks will still be written outside and cause gaps.
### Placeholder blocks
Because this mod is purely vanilla, there are some blocks reserved by the mod. As mentioned before, stained glass blocks are used for connection points, but there are also some other mod mechanics that require other placeholder blocks to give some meaningful gameplay. The choice of these placeholder blocks were best chosen for their inability to be naturally obtained in the game. ***Since this mod introduces no new content beyond the vanilla game, only one true vanilla block is currently unusable.***
- All vanilla stained glass are reserved for connection points and its patterns. If they are placed alongside the boundaries of the schematic, they will be removed on generation.
- Orange wool will be replaced with a chest when generated with completely random contents inside. This include external mod items!
  - Normal chests work just fine, and its contents can be manually specified and saved in schematics.
- End portal frames serve as a random teleportation to either another dimension, if available, or the overworld.
- Structure and jigsaw blocks serve as direct teleportations back to the overworld.
### Testing and sharing
Once you are done with your builds, save each one individually as `.schem` files. The mod currently supports both the formats that 1.21.1 WorldEdit and Axiom creates, apparently their formats differ slightly. There are no restrictions in how you name your schematic files, but here are some basic tips to avoid confusion with others.
- Prefix each schematic with your ign to prevent conflicts with other files.
- After your ign, use a few words or numbers to describe the schematic, separated with underscores.
  - i.e. `ddd_backrooms_hall_1.schem`, to indicate a simple hallway, variant 1
  - i.e. `ddd_backrooms_loot_2.schem`, to indicate a loot room, variant 2
- Place your schematics into your datapack folder under `data/<example_namespace>/schematics/`. For the entirety of the datapack structure, refer to [datapack documentation](https://github.com/denialpan/liminalness/wiki/Datapack-Documentation).
- To test ingame, create and load your [datapack](https://github.com/denialpan/liminalness/wiki/Datapack-Documentation) into the world, then execute the command `/liminalness debug <datapack_namespace>:<dimension_name>` to teleport to your dimension. 