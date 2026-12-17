# Introduction to Layered Texturing

PBR Painter uses a layer-based system to allow you to build complex and realistic materials. This system uses Blender's shader nodes under-the-hood, generating complex node setups automatically. However, the general concepts are intuitive and easy to grasp. This documentation explains these concepts, both generally and specific to PBR Painter, to help you understand and utilise the layering system effectively.

The documentation below is intended to get your started with layered texturing, both generally and specific to PBR Painter. Along with the videos, it provides a solid foundation for using PBR Painter. However, it is strongly recommended that you also check out the [hands on tutorials](./hands_on_tutorials.md), which show how to actually apply these concepts to texture your models. 

## General Concepts of Layered Texturing

The video below provides an introduction to layered texturing in PBR Painter and is a great starting point if you are new to the concept:

<p>
<iframe width="560" height="315" src="https://www.youtube.com/embed/3fmQITzS4Hk?si=QKCeV2xSWBnNh35V" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
</p>

Layered texturing is a powerful technique in 3D material creation that allows you to build up complex materials by stacking and blending multiple layers. Each layer can control specific aspects of a material, such as the base material, coatings, imperfections, peeling materials, and more. By separating these properties into layers, you can work on each aspect independently, providing greater flexibility and control.

For example, a base layer might define an underlying metallic material, while additional layers can add details like dirt, scratches, rust or peeling paint. Masks can be applied to layers to control where and how they affect the material, enabling precise customization (more on masks [here.](./layer_masks.md))

### Layer Modes: Filled vs. Painted

Each layer in PBR Painter can be set to one of two modes:

- **Filled Layers**: These layers apply their effects uniformly across the entire material. They are ideal for creating base layers or global effects. Masks can then be added later for further refinement.

- **Painted Layers**: Painted layers include a built-in painted mask that allows you to paint directly onto the material. This is useful as a quick and streamlined workflow for adding localised details or custom hand-painted effects. 

More on the different layer types [here.](./layer_types.md)

## Adding Layers and Channels

Once your material is set up (see [Getting Started](./getting_started.md#setting-up-a-material)), click **Add Layer** above the layer list to add a new layer. When you first add a layer, it won't change anything, because none of its channels are turned on yet.

Channels are the different inputs of your material, the same ones you would see on a Principled BSDF: color, metallic, roughness, normal and so on. Each channel can be turned on and off individually for each layer, by clicking the cross next to the channel name. When you turn a channel on, it starts with the value from the layers underneath (or from the background), and you can then change it. The less common channels (e.g. coat, sheen or subsurface) can be turned on in the **Other Channels** panel, below the layer settings.

One thing that is very important to remember in PBR Painter is that **a channel that isn't turned on is taken from the layers underneath**. For example, if your top layer only has color turned on, its metallic will be whatever the layers below it have, or the background's metallic if none of them do. If you want a layer to cover up the metallic underneath, you need to turn metallic on for that layer.

Channels and their different types (e.g. constant values, image textures and procedurals) are explained in more detail [here.](./channel_types.md)

### Refreshing the Material

Depending on your *Auto-refresh materials* preference (see [here](./preferences.md#general-preferences)), the material may not update straight away after a change. If so, a **Refresh Material** button will appear in the panel, and you can click it whenever you want to update the material. Next to it is an *Auto Refresh* toggle, which turns auto-refreshing on or off for that particular material.

## Layer Blending

You can blend layers in all sorts of unique ways, with or without masks. Entire layers, or individual channels, can be blended with underlying layers using various blending modes.

- **Opacity**: The slider next to each layer in the layer list controls the overall opacity of that layer. Setting it to zero effectively removes the layer, letting the layers underneath come through. Each channel also has its own *Opacity*, so you can, for example, fade out a layer's color while keeping its metallic at full strength.

- **Blend**: Each channel has a *Blend* dropdown that controls how it is combined with the layers underneath. The default is *Mix*, which simply mixes based on the opacity and masks, but you can choose all of the usual blend modes, such as *Multiply*, *Add* or *Overlay*. For example, with *Multiply*, the layer's color is multiplied by the color underneath.

### Combining Normals

Normals add bumps and surface detail to your material, and they are blended differently from the other channels. By default, a layer's normals simply replace the normals underneath (based on opacity and masks). Often you will want to stack them instead, so that the end result has the bumps from both layers.

Lowering the opacity gets you part of the way there, but it isn't accurate. Instead, tick **Combine Normals** on the layer's normal channel. PBR Painter then uses a more mathematically correct node setup to combine the normals across layers. It's fairly complex, but it's all done for you. You may need to reduce the normal strength afterwards, as combining two strong normal maps can look quite extreme.

With Combine Normals turned on you also get **Underlying Normal Strength**, which controls how strongly the normals underneath come through wherever this layer is. Combined with masks, this lets you dull (or enhance) the underlying normals only in certain areas.

### Layer Bumping

PBR Painter includes streamlined layer bumping, which allows you to offset an entire layer's surface to create raised or recessed effects. This is particularly useful for adding details like engravings or embossed patterns.

To use it, tick **Layer Bump** on the layer's normal channel. The bump follows the layer's masks (so the layer needs at least one mask), and you can control it with *Layer Bump Distance* and *Layer Bump Strength*. Tick **Invert Layer Bump** to push the layer into the surface instead of out of it.

## Mapping

Every layer has its own *Mapping* settings, which control how its image textures and procedurals are placed on your model:

- **UV:** Uses your model's UV map. You can choose which *UV Map* to use, and adjust the scale, location and rotation.
- **Box (PBR Painter):** Projects the textures from all sides of the model, so you don't need UVs. This allows rotation in X, Y and Z, and the *Seam blend* setting softens the seams where the projections meet.
- **Box (Blender):** Blender's simpler built-in box mapping, also with *Seam blend*.
- **GizMap Decal:** Decal mapping using the separate GizMap addon (v1.3+). This lets you place a layer like a decal, and **Add depth mask** adds a mask that limits how far through the model the decal is projected, so it doesn't also appear on the other side.

Note that image texture masks can be linked to the layer's mapping, so they move and scale with it (see [Masks](./layer_masks.md)).

## Organising Layers

- **Hiding layers:** Click the eye icon next to a layer to hide it without removing it.
- **Moving layers:** Use the arrows to the right of the layer list to move the selected layer up or down the stack. Layers higher in the list sit on top of the layers below.
- **Folders:** Layers can be grouped into folders, which can have their own masks. See [Folders](./folders.md).
- **Duplicating layers:** **Duplicate Layer/Folder** makes a copy of the selected layer or folder.
- **Removing layers:** When you click **Remove Layer**, you can tick *Store deleted layer* to keep a copy of it. Stored layers appear in the **Deleted Layers** panel, where you can restore them later, or delete them for good.

## Practical Workflow in PBR Painter

To create a material in PBR Painter, follow these general steps:

1. **Set Up the Material**:  
   Begin by setting up your material in PBR Painter. You can choose to use an existing material as a background or start with a new one.

2. **Add Layers**:  
   Add layers to define different aspects of your material. For example, start with a base metallic material, then add layers for details like scratches, dirt, or metallic highlights.

3. **Apply Masks**:  
   Use masks to control where each layer is applied. Experiment with procedural masks, painted masks, or a combination of both.

4. **Adjust Blending**:  
   Fine-tune the blending modes and opacity settings for each layer to achieve the desired look.

5. **Preview and Refine**:  
   Use PBR Painter's real-time preview capabilities to see how your material looks and make adjustments as needed.

## Conclusion

The layering system in PBR Painter is a powerful tool for creating complex and realistic materials. By understanding the general concepts of layered texturing and the specific features of PBR Painter, you can unlock the full potential of this system and create stunning 3D materials with ease. Experiment with different layer types, masks, and blending modes to discover the possibilities and refine your workflow.
