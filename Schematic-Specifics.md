# About
Datapacks can include custom schematic files, each with their varying properties. There are some specifics required for schematics to be properly recognized and to have property connections to other schematics during generation, however, none are very restrictive on their own, and the freedom to create schematics is fairly unhindered when creating any design.

## Structural Requirements
In order for schematic files to properly generate and connect to other schematic files, connection points in the form of rectangular planes need to be created. These are fairly simple, however the combination and properties can allow for a near infinite amount of unique combinations to occur.
### Connection Planes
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
- Minimum schematic size is `3x3x3`, as the minimum connection plane size is a 1x1 stained glass block
- Schematics can have multiple connections on the same facing plane, so long as they are not connected, it will be seen as its own individual rectangular shape.
- You do not need to create rotated versions of your builds, the mod automatically does this in every 4 cardinal directions for each individual schematic.
  - Automatic vertical rotation is not supported, as some block entities cannot be rotated vertically, like a vertical furnace.