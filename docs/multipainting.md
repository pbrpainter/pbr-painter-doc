# Multipainting

<p>
<iframe width="560" height="315" src="https://www.youtube.com/embed/M9lVxz35EXs" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
</p>

Multipainting was added in PBR Painter 3, and it's a real highlight of the addon, because it's something you simply can't do in Blender on its own. Multipainting lets you paint multiple channels at the same time, by projecting a PBR material onto your model. This means you can paint decals that have multiple channels (color, roughness, normal etc.), or paint over the seams in your UV mapped PBR textures.

## Multipaint Layers

Multipainting is done with a **Multipaint** layer, which you choose as the *Layer Type* when adding a layer (see [Layer Types](./layer_types.md)). Whenever you want to multipaint, add a new multipaint layer.

The layer shows the multipaint keybinding at the top of its settings: **Ctrl + Shift + Left Click**, used in texture paint mode.

### How a multipaint layer works

When you turn on a channel on a multipaint layer, it is set to *Image Texture*, and it has two images:

- **Target Image:** The image you paint onto. Create a new one or import one, as for any other image texture.
- **Brush Image:** The image you paint *with*. This is one of the textures of the PBR material you want to paint (e.g. its base color), which is projected onto the target image.

Each channel has its own target image and brush image, so painting projects every channel of the PBR material at once.

## Setting Up with Multi Import

You can set up each channel by hand, but almost always you'll want to use **Multi Import**:

1. Add a multipaint layer.
2. Click **Multi Import**.
3. Tick *Create Target Image Textures* and choose the resolution of the target images you'll be painting onto (e.g. 2K).
4. Select all of the images of the PBR material you want to paint, and click *Import*.

PBR Painter then turns on the right channels, creates an empty target image for each one, loads each texture as its brush image and sets up the brush ready to paint.

As with any image texture, if a target image was imported from a file, PBR Painter shows the paint warning before you paint on it, so you don't overwrite the original file (see [here](./channel_types.md#painting-on-images)).

## Painting

The brush texture is set to *Stencil* mapping by default, so line it up on your model where you want to paint (you can change the mapping to something else, such as *Random*, if you'd prefer). Then hold **Ctrl + Shift** and **Left Click** to paint.

While you are painting, only one channel is painted. When you let go of the mouse, PBR Painter goes back and paints all of the other channels in the same place. This keeps painting smooth within the limitations of Blender's texture painting, by doing the extra work after the stroke rather than during it. You can check the result by switching the *View Mode* to a single channel (in *More Tools*, see [here](./addon_UI.md#more-tools)), where you'll see the roughness, normals and so on painted in the same spot.

### Primary channel

The *Primary channel* dropdown chooses which channel is painted first, while you're painting. It's set to Base Color by default, but you can change it, for example to Normal if you want to see the normals as you paint.

### Erasing, blurring and smearing

To remove painted areas, use **Erase Alpha** in the brush settings and paint with Ctrl + Shift + Left Click as before. PBR Painter turns off the brush texture while erasing, as you don't normally need it, and turns it back on when you return to painting. You can also blur, soften and smear in the same way, and every channel is affected at once.

Note that there may be a very slight delay (a fraction of a second) at the start of each stroke. It helps to hold the brush still for a split second at the start of each stroke, then move smoothly after that.

## Painting Decals

Many decals come with an opacity image, alongside their other channels. If you include it when using Multi Import, PBR Painter recognises it (using the *Opacity* texture tags in the [addon preferences](./preferences.md#texture-tags)) and adds it as a mask that is also part of the multipainting. The mask becomes the primary channel, so as you paint, the view switches to the mask, and when you let go the other channels are applied wherever the mask was painted. Use the channels' *Multiplier* settings to fine-tune the result.

As with any layer, tick **Layer Bump** on the normal channel to bump the painted areas out of the surface, which often suits decals.

### Covering up channels with constant values

Remember that a channel that isn't turned on is taken from the layers underneath. For example, if you paint a non-metallic decal onto a metal, the decal will also be metallic. To fix this, turn on Metallic on the multipaint layer and set its type to **Constant**, with a metallic of zero. A constant channel on a multipaint layer has a *Mask channel* setting, which chooses which painted image controls where the constant value is applied.

## Covering Seams

Multipainting is also great for hiding the seams in UV mapped materials:

1. Add a standard layer with your base material (e.g. a fabric), using Multi Import.
2. Add a multipaint layer on top of it, and Multi Import the same textures. You may want to put both layers in a [folder](./folders.md).
3. Set the brush to roughly the same scale as the underlying texture, line it up, and paint over the seams.
4. Clean up the edges with Erase Alpha. A brush mask (e.g. a random cloud texture) with a lower strength helps the painted areas blend into the base material.

Checking a single channel, such as the normals, can help you spot any areas that need more work. This works particularly well with displacement in Cycles, where the seams can be hidden completely.
