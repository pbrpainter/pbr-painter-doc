# Masks

<p>
<iframe width="560" height="315" src="https://www.youtube.com/embed/1PHuyK2MxGE?si=zeGzXg7wJCsSWLd6" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
</p>

Masks are a critical component of any layer based texturing system. Masks let you choose where on the model your layers should appear, which can be achieved in
numerous ways, including using procedural effects, texture painting, image textures and much more. Masks can be procedural (e.g., noise, gradients) or painted, and multiple masks can be combined for different effects. There is also a built-in (and expanding) library of *Smart Masks* which can be used to create instant complex effects, like peeling paint, rust, puddles, condensation and more.

For example:

- A procedural noise mask can create a weathered effect by applying a layer only to certain areas of the material.
- A painted mask allows you to manually define areas where a layer should be visible.

Masks can also be previewed and adjusted in real-time, making it easy to refine your material.

## How Masks Work

Masks belong to layers (or [folders](./folders.md)), so the masks you see in the sidebar are the masks for the selected layer. A mask is a greyscale image: the layer appears where the mask is white, and the layers underneath (or the background) come through where it is black, with grey areas in between. A single mask masks all of the layer's channels at once.

To add a mask, select a layer and click **Add a new mask** in the *Masks* panel of the sidebar. Choose the mask type and click *OK*. Click **Preview Mask** to see the selected mask in the viewport, which makes it much easier to see what it's doing.

## Mask Types

- **Smart Mask:** Preset masks designed to achieve a specific effect: *Cracks*, *Scratches*, *Grunge (AO)*, *Edge Wear (Cycles)*, *Rust (AO)*, *Chipped Paint (Cycles)*, *Puddles* and *Condensation*. This library is growing, so there may be more by the time you read this.
- **Image Texture:** Uses an image as a mask, either one you import or a new one that you paint (see [Texture Painting](./texture_painting.md)).
- **Geometric:** Based on the geometry of your mesh: *Pointiness*, *Bevel*, *Normal Direction*, *Displacement Threshold* and *Position Threshold*.
- **Procedural:** Based on procedural textures: *Noise*, *Voronoi*, *Wave* and *Brick*.
- **Gradient:** A gradient across your model.
- **Ambient Occlusion:** Masks the crevices of your model. You can also tick *Generate AO from normals* to include the detail from your normal maps.
- **Layer:** Uses the mask stack of another layer in the same material, so the two layers always line up.
- **Node Group:** Uses your own node group as a mask, in the same way as a [node group channel.](./channel_types.md#node-group)

Note that masks marked *(Cycles)* only work properly in Cycles, and masks marked *(AO)* need ambient occlusion, which Eevee doesn't use by default. You can still use them in Eevee by baking them (see [below](#baking-and-merging-masks)).

### Using baked mesh maps

When adding a mask, you'll see the option *Use baked mesh map(s) where possible*. Many masks use information about your mesh, such as its curvature or ambient occlusion. In the *Baking* tab you can bake this information to images in advance (called mesh maps, see [Baking](./baking.md#mesh-maps)). Using them helps with performance, and makes some of these masks work in Eevee.

## Mask Settings

Selecting a mask shows its settings in the sidebar, in up to three sections:

1. **The mask's own settings:** These depend on the mask type. For example, for a procedural noise mask you can change the noise type, scale, detail and so on, exactly as you would on a noise node in Blender.
2. **Color ramps:** Every mask has two color ramps. The first applies to this mask only. Dragging the black and white sliders lets you control how much of the mask is black or white, and you can add extra points to create more complex patterns. Click *Invert* to flip every point of the color ramp. The second color ramp applies to the whole mask stack (see below).
3. **Mapping:** Controls the mask's scale, location and rotation, and whether it uses *Object* or *UV* coordinates.

### Image texture masks

Image texture masks have their own *Mapping* options, which are the same as the layer mapping options (*UV*, *Box (PBR Painter)* and *Box (Blender)*, with *Seam blend* for box mapping). Tick **Link to PBR texture mapping** to use the layer's mapping instead, so the mask stays lined up with the layer's image textures. This is really useful when a PBR material comes with its own opacity image.

## The Mask Stack

The masking system is itself a layered system. Just as you stack layers, you can stack as many masks as you like on a layer, and they are combined to give a single overall mask. Click **Preview Stack** to see the combined result.

Each mask (other than the bottom one) has a *Blend* mode and *Fac*, which control how it combines with the masks below it. With *Mix*, a fac of 0 shows only the masks below, and a fac of 1 shows only this mask. You can use all of the same blend modes as for layers, such as *Multiply*.

The second color ramp on each mask controls the final output of the whole stack. This lets you fine-tune the combined masks to give a very specific result. For example, a noise mask mixed with a gradient, with the stack's color ramp tightened, can apply a layer as a noisy pattern on only one side of your model.

## Managing Masks

The buttons next to the mask list let you:

- **Add** a new mask.
- **Duplicate** the selected mask. The copy is independent of the original.
- **Import** a mask from another layer or another PBR Painter material. Choose the material, the layer and the mask to import, or import the whole stack.
- **Merge** the visible masks into one image (see below).
- **Remove** the selected mask.
- **Move** the selected mask up or down the stack.

You can also hide a mask, which has the same effect as setting its opacity to zero.

## Baking and Merging Masks

Masks are generated by nodes on the fly, which can be slow with many masks, and some masks only work in Cycles. Baking a mask to an image solves both problems.

- **Bake to image texture:** Bakes the selected mask to an image. Choose the resolution and margin (the margin around your UV islands, which you can generally leave as it is), and click *OK*. A new image texture mask is added with the result, and the original mask is hidden. If you're happy with the result, you can delete the original. If not, you can tweak it and bake again.
- **Merge Visible Masks:** Does the same thing for the whole stack: everything visible is baked into a single image mask, and the original masks are hidden. This is great once you've finished your masks and want a single, efficient image that captures them all.

For example, a *Rust (AO)* or *Edge Wear (Cycles)* smart mask will look different in Eevee than in Cycles. Once baked, it looks the same in both.
