# User Facing Terminology
## Map Type
One of the maps (in the image sense) you can see ingame, such as Aerial or Topography. The term map is ambiguous, as it has multiple meanings both in the game and in programming, making its usage difficult in both contexts, so, Map Type was chosen.

## Layer
The main component of Map Types. Each Map Type is composed of one or multiple layers that are superimposed at the time they are drawn on screen. Layers generate these images as you explore the world and save them to disk as needed.

## Overlay
Overlays are like layers in that they are stacked on each other. These are laid on top of the map after every Layer has already been applied, but instead of being defined per map type, all overlays are available in all map types by definition. Also, the pixels from Overlays, if any, are calculated at runtime instead of saved on disk.

## Marker
An object that can be attached to a layer or overlay that renders on top of the map. Entity markers and waypoints are one example.


# Technical Terms

## LayerRegionTile (LRT)
A single map image, that saves to disk as PNG. Blaze Map divides images (tiles) per Layer and per Region, thus the name, Layer Region Tile.

This is an engine class that is responsible for loading, updating, and saving these images.

## RegionPos
The same way Minecraft has BlockPos and ChunkPos to represent the coordinates of a block or chunk, we have RegionPos to represent the coordinates of a chunk. This class is part of the Blaze Map API and is used for almost everything.