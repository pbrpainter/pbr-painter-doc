# Texture Painting

<p>
<iframe width="560" height="315" src="https://www.youtube.com/embed/mykGK72F1pE" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
</p>

There are a few different ways to paint in PBR Painter. You can paint a **mask**, to control where a layer appears, or you can paint a **channel**, such as the base color, directly. A [painted layer](./layer_types.md#filled-vs-painted-layers) is simply a quick way of setting up both at once. There is also [multipainting](./multipainting.md), which paints several channels at the same time.

## Painting a Mask

1. Add a layer (filled is fine) and turn on its color, so you can see what's happening.
2. Add an **Image Texture** mask (see [Masks](./layer_masks.md)). The layer will disappear, because the mask has no image yet and is masking the whole layer.
3. Choose an image for the mask. You can select an existing image in Blender, import one from a file, or create a **New** one. For a new image you can set:
    - *Image Name*
    - *Image Color:* the starting colour. Black is usually what you want for a mask, as it hides the layer everywhere except where you paint.
    - *Resolution:* use the preset buttons, or type in the X and Y sizes.
    - *Alpha:* whether the image has an alpha channel. You don't need this for a mask.
    - *32 Bit Float:* uses a higher bit depth. This is especially useful with [layer bumping](./layering_intro.md#layer-bumping), where normals look much smoother with a 32 bit float image.
4. Click **Paint** next to the image. PBR Painter switches to texture paint mode and sets the mask as the image to paint on.
5. Paint with white to reveal the layer, and black to hide it again.

Every channel you turn on for the layer will appear wherever you paint, so you can paint on color, roughness, a layer bump and so on in one go. If layer bumping looks blocky, try lowering the bump strength and distance, increasing the resolution or using a 32 bit float image.

## Painting a Channel

1. Turn on a channel (e.g. Base Color) and change its *Type* to **Image Texture**.
2. Select an existing image, import one, or create a **New** one, as above.
3. Click **Paint** next to the image, then paint with whatever colour you like.

This time you are painting the channel's image itself, rather than where the layer appears. Note that if you paint on an image you imported from a file, PBR Painter will warn you first, as saving would overwrite your original file (see [here](./channel_types.md#painting-on-images)).

## Painted Layers

A painted layer sets all of this up for you: it adds a painted mask locked to the top of the mask stack, turns on Base Color and uses the same image for both. As the painted image starts with an alpha of zero everywhere, the layer only appears where you paint. Use **Erase Alpha** in the brush settings to rub out what you've painted.

## Brush Settings

The brush settings are on the left of the PBR Painter workspace. Many of these are Blender's normal texture painting settings, organised to make them easier to use, but a few are specific to PBR Painter:

- **Radius** and **Strength:** As in Blender. You can change the radius with *F*.
- **Radius Lock:** Either *Viewport*, which keeps the brush the same size on screen (Blender's default), or *Focal Point*, which keeps the brush the same size relative to your focal point as you zoom in and out. This is useful for keeping a constant brush size on the model while zooming.
- **Paint / Erase Alpha:** Switches between painting and erasing alpha. Erasing alpha is particularly useful on painted layers (see above).
- **White / Black:** Quickly switches the brush colour between white and black, which is handy when painting masks.
- **Stroke** and **Falloff:** Blender's normal stroke and falloff settings.

### Brush Texture and Brush Mask

These are also from Blender, but organised in a more intuitive way:

- **Brush Texture:** Paints a texture instead of a solid colour. Add a new texture, then set its type (e.g. *Clouds*). You can change the texture mapping (e.g. *Random* or *3D*), or use an *Image* texture to paint a decal.
- **Brush Mask:** Uses the greyscale values of a texture to mask the brush. For example, with a cloud texture as the brush mask, a blue brush paints blue in a cloudy pattern. This lets you do more realistic and sophisticated painting, and you can build up a library of images to use as brush masks.

## Masking Where You Paint

Whenever you are painting, you will also see these options next to the image:

- **Paint Mask:** Only paints on the faces you selected in edit mode. For example, select some faces in edit mode, turn on *Paint Mask*, then return to painting, and nothing outside those faces will be painted. This is great for isolating part of your model.
- **Hide other slots:** Hides the faces assigned to other material slots, so you only see (and paint) the current material's faces.
- **Show all:** Shows all of the faces again.

The last two are only useful when your object has more than one material slot.

## Stopping Painting

When you are painting a mask, the *Masks* panel shows **Currently painting:** followed by the image name. Click it to stop painting.
