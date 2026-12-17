# UDIMs

<p>
<iframe width="560" height="315" src="https://www.youtube.com/embed/HgJnrU6ACUY" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
</p>

UDIMs let you spread your model's UVs across multiple image tiles, each with its own resolution. This means you can give the important parts of your model a high resolution, and the less important parts a lower one. This page explains how to use UDIMs in PBR Painter. It doesn't cover the fundamentals of UDIMs themselves, so if you're new to them, it's worth reading up on how UDIMs work in Blender first.

## Setting Up Your UVs

Before using UDIMs in PBR Painter, your UV map needs to be set up for UDIMs, with the different parts of your model on different tiles. For example, in the UV Editing workspace you could increase the number of tiles in the overlay settings, then select the UV islands of a part (*L*) and move them one tile to the right (*G*, *X*, *1*).

Note that the UDIM convention is to fill tiles along X first, up to 10 tiles, and only then start a new row in Y. PBR Painter follows this convention, so make sure your UV map does too.

Once your UVs are set up, everything else is done from PBR Painter.

## The UDIM Tab

In the main PBR Painter panel, open the **UDIM** tab and tick **Use UDIM workflow**. This is where you set up the UDIM configuration for the material: how many tiles there are, and the resolution of each one. Everything in PBR Painter that creates an image (e.g. painted layers, new image textures and baking) then uses these settings.

### Adding tiles

The easiest way to set up your tiles is with one of these two buttons:

- **Get tile layout from UV map:** Choose your UV map, and PBR Painter adds the right number of tiles automatically, based on where your UVs are.
- **Get tile layout from UDIM image:** Choose an existing UDIM image, and PBR Painter adds the right tiles *and* gives each tile the resolution of that image. This is useful if you already have UDIM images that you want to match.

You can also add and remove tiles manually with the buttons next to the tile list, and you can view the tiles either as a list or as a layout.

### Tile settings

Select a tile to change its settings:

- **Name:** For example *Head*, *Eyes* or *Ears*, to help you remember what's on each tile.
- **Resolution:** The width and height of this tile's images, in pixels. Use the preset buttons, or type the sizes in.

## Working with UDIMs

With your UDIM configuration set up, you can work in PBR Painter as normal, and mostly forget that you're using UDIMs.

- **Painted layers and new images:** When you add a painted layer, or create a new image, you can tick *Use UDIM resolution settings*. PBR Painter then creates a tiled UDIM image, with each tile at the resolution you set. Painting across tiles with different resolutions will show the difference.
- **Importing images:** If you import a UDIM image (including with Multi Import), PBR Painter recognises it and sets it up as a UDIM image automatically.
- **PBR textures:** Image textures that aren't UDIM images (e.g. a 4K brick texture) simply repeat across your UV tiles at their own resolution, regardless of your tile settings.

### Baking with UDIMs

When you bake your material (see [Baking](./baking.md)), you can tick *Use UDIM resolution settings* again. The baked images are then created at the resolutions you set for each tile. This means you can build up a complex material using high resolution PBR textures, then bake the end result to match your UDIM setup.
