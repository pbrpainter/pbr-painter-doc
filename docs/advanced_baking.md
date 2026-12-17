# Advanced Baking

<p>
<iframe width="560" height="315" src="https://www.youtube.com/embed/MsO4jEq8otU?si=2wPAHqTspNi-SktH" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
</p>

This page covers the more advanced parts of baking in PBR Painter: custom texture filenames, channel packing and baking from a high poly model. It follows on from the [Baking](./baking.md) page, so I recommend reading that one first. Mesh maps, which are also covered in the video above, are explained [here.](./baking.md#mesh-maps)

## Custom Texture Filenames

By default, baked images are named after the object, followed by the channel and (optionally) the resolution. If you need a different naming convention, for example for a particular game engine, tick **Use custom texture filename** in *General Bake Settings*.

A filename is made up of *name parts*, which are joined together to make the final name. Click **Add Part** and choose its type:

- **Object Name:** The name of the object.
- **Material Name:** The name of the material.
- **Channel Name:** The name of the channel being baked (e.g. *Base Color* or *Roughness*).
- **Resolution:** The resolution of the image.
- **Custom:** Any text you like, which is added wherever you place it.
- **Replace:** Replaces some text in the name with other text (*From* and *To*). For example, if you don't like *Base Color* as the channel name, you can replace it with *Albedo*.

You can also change the **Delimiter**, the character(s) between the parts (an underscore by default), and tick **All lowercase**. The *Example base color filename* shows you what the base color image will be called, and every other channel follows the same convention.

As with the other bake settings, you can **Save config** and **Load config** to reuse your filename setups in other projects.

## Channel Packing

Channel packing lets you pack several channels into the red, green, blue and alpha channels of fewer images. For example, a single image could hold metallic in red, roughness in green and ambient occlusion in blue. This is common in game engines, and saves on the number of images.

To set it up, change *Channel selection* to **Manual** in *Material Exporting*, then tick **Channel packing**. Then click **Add channel-packed image** for each image you want. These aren't real images yet, just instructions telling PBR Painter how to bake each one. For each channel-packed image:

1. Give it a name (e.g. *MetalRough*).
2. Choose its channels. By default, one channel fills the image's *Color*, and you can choose another for its *Alpha* (e.g. Base Color with Ambient Occlusion in the alpha). The *Alpha* can also be *White* or *Black*.
3. Or, tick **Pack individual RGB channels** to choose a channel for each of *Red*, *Green* and *Blue* (e.g. red = Metallic, green = Roughness).

The letters next to each image in the list show which of its channels are in use. When you click **Bake!**, PBR Painter bakes whatever it needs to create these images.

Channel packing also works with **Merge!**. The merged layer uses the right part of each image for each channel. For example, Metallic uses the red channel of the *MetalRough* image, and an ambient occlusion packed into an alpha channel is added to Base Color as its AO texture.

You can **Save config** and **Load config** for channel packing setups too.

Note that some channels from older Blender versions (*Subsurface Color* and *Transmission Roughness*) were removed from the Principled BSDF in Blender 4.0. If a channel-packed image uses one of these in Blender 4.0+, that part of the image is left black, and PBR Painter shows a warning.

## Baking from a High Poly Model

<p>
<iframe width="560" height="315" src="https://www.youtube.com/embed/vm6s-gCbTBM?si=Shrw_2zDiuJMZwrd" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
</p>

You can bake details from a high poly mesh (e.g. sculpted details) onto your low poly model's Normal mesh map. In *Mesh Maps*, under the Normal map, tick **Bake from High Poly** and set:

- **High Poly Obj:** The high poly object to bake from.
- **Align by origin:** Lines up the high poly object with your model by their origins.
- **Use Cage** and **Cage Obj:** Uses a cage object to control the bake, as in Blender's own baking.
- **Extrusion** and **Max Ray Dist:** Blender's usual settings for how far from the low poly surface to look for the high poly surface.

Then bake the Normal mesh map as normal. To use the result as your material's normals, tick *Use as background normals*.

## Multiple Objects and Materials

<p>
<iframe width="560" height="315" src="https://www.youtube.com/embed/Hum1qjMR4vM" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
</p>

When you bake or merge, PBR Painter gives you options for working with more than one object or material:

- **Bake all selected objects to a single material:** With several objects selected, bakes all of them into the same set of images.
- **Merge all materials on model to a single material:** When merging an object that has more than one material, merges all of them into a single material.

Note that both of these only work with materials that use a single Principled BSDF.

While texturing an object with several materials, the *Material Slots* panel in the sidebar lets you quickly switch between them, and *Hide other slots* (next to the image you're painting) hides the faces of the other materials (see [Texture Painting](./texture_painting.md#masking-where-you-paint)).
