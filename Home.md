![BlazeMap_Logo](https://github.com/user-attachments/assets/3768e154-5e04-4ce2-8d2d-3d6aa14de6c4)

Blaze Map is an open-source map mod for Minecraft. Using a layered approach it is possible to provide players with a lot more information, and allow them to switch bits and pieces on and off on the fly to focus on what's important. This system runs on top of an extremely powerful and versatile cartography engine, coupled with a comprehensive API that allows other mods to contribute to and manipulate the maps and associated objects.

***

| Table of Contents                             |
| --------------------------------------------- |
| [The Basics](#the-basics)                     |
| [For Players](#for-players)                   |
| [For Modpack Creators](#for-modpack-creators) |
| [Technical Principles](#technical-principles) |
| [For Addon Developers](#for-addon-developers) |
| [For Contributors](#for-contributors)         |

# The Basics
This section focuses on the general information that is relevant to every kind of user.

It assumes you have knowledge of [The Basic Minecraft Concepts](The-Basic-Minecraft-Concepts)

## Layered Approach
Instead of rendering a single image per map type, Blaze Map keeps multiple layers, each with very specific information. This allows us to give users buttons to enable and disable layers on the fly, adding or removing their images and any associated markers instantly.

For example, for the Topography map, these are the 3 layers for one specific [Region](The-Basic-Minecraft-Concepts#region) in one of our test worlds:

![Base layers](https://github.com/user-attachments/assets/a16714f0-334a-4898-9b66-46d529d658d4)
_(Note: these layers have transparent backgrounds that have been set to white to make the image more perceptible in dark backgrounds)_

From left to right:
- Topography layer: encodes the altitude of solid ground (ignores vegetation, trees, and water) into a color.
- Topography isolines: each line marks a place where the ground raises or lowers a set amount of blocks. Spaced out lines mean the terrain is fairly flat, while many lines packed together indicate a very steep surface.
- Water depth: darker blue means deeper water.

These layers are then superimposed on the fly, to generate the actual map the player sees:

![Layering](https://github.com/user-attachments/assets/76304852-0261-49ba-8729-86d7671f3951)

Which the player finally sees on their screen like this:

![Result](https://github.com/user-attachments/assets/38b53278-605c-485e-bae1-6cfaecc7a9ae)



# For Players
This section focuses on gameplay features

# For Modpack Creators
This section focuses on configuration and extensibility

# Technical Principles
Core technical information important for both addon developers and contributors. If you are a player or a pack creator your journey probably ends here, but if you do have technical minecraft and/or programming knowledge and are curious to know how Blaze Map works inside, be our guest and continue reading 🙂

## Structure

Internally Blaze Map is divided in 3 parts:
- The engine, which does all the heavy lifting.
  - Detect [Chunk](The-Basic-Minecraft-Concepts#chunk) changes
  - Collect data from changed [Chunks](The-Basic-Minecraft-Concepts#chunk) and manage collected data (called Master Data, aka MD)
  - Produce imagery and send notifications from new or changed MD
- The features, (almost entirely) decoupled from the engine, that communicate with it mostly via API
  - GUIs (fullscreen map, minimap, waypoint management)
  - Default maps (Aerial, Topography, Nether) and layers (Block Color, Terrain Slope, Topography, Topographic isolines, Water Depth)
  - Default waypoint storage, default map overlays, default marker renderer
- The API, which provides decoupled ways to interact with both the engine and the features

# For Addon Developers
This section describes the API

# For Contributors
This section describes the inner workings of the engine are other mechanically dense systems