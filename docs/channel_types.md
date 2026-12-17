# Introduction to Channels 

<p>
<iframe width="560" height="315" src="https://www.youtube.com/embed/5AvdFg7Jrm4" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
</p>

Channels are the different inputs of your material, such as color, metallic, roughness and normal. Each layer has its own set of channels, which can be turned on and off individually (see [here](./layering_intro.md#adding-layers-and-channels) for how channels stack across layers). Once a channel is turned on, its *Type* dropdown controls where its value comes from. This page explains each of the channel types and their settings.

The channel types are:

- **Constant**
- **Image Texture**
- **Procedural**
- **Link to Masks**
- **Random**
- **Node Group**

Note that channels on multipaint layers can only be *Constant* or *Image Texture* (see [Multipainting](./multipainting.md)).

## Constant

The default type for all channels. As the name suggests, this applies a constant value (e.g. a single color, or a single metallic value) across the whole layer. You can still use masks to control where the layer appears, but the value itself doesn't change.

## Image Texture

This adds an image texture to the channel. You can create a **New** image (for example to paint on), or **Import** an image from a file. By default, the image is UV mapped onto your model, but you can change this in the layer's *Mapping* settings (see below).

Next to the image, you can choose which output to use: the full *Color*, or just the *R*, *G*, *B* or *Alpha* channel (converted to greyscale). You can also change the image's *Color space*, *Interpolation* and *Extension*.

### Adjusting the image

There are several ways to adjust an image, and you can use any combination of them to get your final result:

- **Use AO Texture** (Base Color only): Adds an ambient occlusion image, which is multiplied over the base color by default. You can change the *AO Blend* mode and the *AO Strength*.
- **Adjust HSV:** Adds hue, saturation and value controls.
- **Adjust RGB curves:** Adds an RGB curves node, so you can adjust the curves of the image (e.g. making it more red).
- **Use Color Ramp:** Takes the greyscale value of the image and maps it through a color ramp. This gives you full control over how the image maps to your final values.

### Normal maps and bump maps

On the Normal channel, tick **Bump map** if your image is a bump (greyscale height) map rather than a normal map. Tick **Invert** to invert the normals.

### Painting on images

You can paint directly onto a channel's image (see [Texture Painting](./texture_painting.md)). If you try to paint on an image that you imported from a file, PBR Painter will show a paint warning, because saving would overwrite your original file. You can choose to:

- **Pack image:** Packs the image into the .blend file, so it's saved independently of the original file.
- **Make copy:** Makes a copy of the image with a new file path.
- **Do nothing:** Paints on the original image. You will be warned that you risk overwriting the original file.

### Mapping

The mapping is set for the whole layer, so all of a layer's image textures (and procedurals) stay lined up. By default this is *UV*, but you can change it to *Box* mapping, which projects the image onto your model from different directions. *Seam blend* blends these projections together. All of the mapping options are explained [here.](./layering_intro.md#mapping)

### Multi Import

Setting up each channel one at a time can be slow, especially if you have a large library of PBR textures. Instead, click **Multi Import** (below the layer list) and select all of the images for a material at once. PBR Painter will turn on the right channels, set them to Image Texture and assign each image based on its filename. For example, *wood_basecolor.png* goes into Base Color, *wood_roughness.png* into Roughness and *wood_normal.png* into Normal. It will also pick up ambient occlusion and height images.

A few things to note:

- The names that PBR Painter looks for (e.g. *albedo*, *diffuse* or *base_color*) are called *texture tags*, and you can add your own in the [addon preferences.](./preferences.md#texture-tags)
- A *gloss* or *glossiness* image is imported into Roughness and inverted automatically, as glossiness is the opposite of roughness.
- A *bump* image is imported into Normal with *Bump map* ticked.
- Height images can look extreme at first, so you may need to reduce the displacement scale, or not use the height image at all.

If your PBR material also comes with an opacity (or alpha) image, include it too. PBR Painter adds it as an *Image Texture* mask, with *Link to PBR texture mapping* ticked, so the mask stays lined up with the layer's textures (see [Masks](./layer_masks.md#image-texture-masks)).

## Procedural

Uses a procedural texture for the channel. You can choose the procedural type (*Noise*, *Voronoi*, *Wave* or *Brick*) and change all of its settings, and optionally use a color ramp.

## Link to Masks

Links the channel to the output of the layer's mask stack. For example, with a procedural noise mask on the layer, linking the base color to the masks and adding a color ramp lets you map the white areas of the mask to one color and the black areas to another. You can do the same with any channel, which is great for effects where a channel follows the masking.

There are two extra settings:

- **Multiplier:** Increases the strength of the mask for this channel.
- **Ignore Mask:** Uses the mask stack to set the channel's value, but doesn't mask the layer with it. In other words, the channel follows the mask, but the layer covers everything.

## Random

Creates a random greyscale value for every object that uses the material, so each copy of an object gets a different value. Add a color ramp to turn this into a random color from a gradient. This works with any channel, and is a really useful way of adding variation when you have many copies of the same object.

## Node Group

Uses your own node group for the channel. This is useful if you have a node setup that you use often that isn't available in PBR Painter.

1. Create the node group in the shader editor (select the nodes and press *Ctrl + G*), and connect up its output. You can then delete it from the shader editor, as the node group itself stays in the file.
2. Set the channel to *Node Group* and click **Load node group**, then select your node group.
3. Choose the *Output socket* to use for the channel.

The node group's inputs then appear in the PBR Painter panel under *Node group inputs*, so you can change them from there (e.g. a noise scale and detail).

This is another way to add your own nodes to a layer, alongside [custom nodes layers](./layer_types.md#custom-nodes-layers). The difference is that a node group only replaces a single channel, so you can still use all of the other channels and masking in the normal way.
