# Layer Types

<p>
<iframe width="560" height="315" src="https://www.youtube.com/embed/krhDbO6nSRU?si=ipNtODiB_JI_J7WG" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
</p>

PBR Painter offers three main types of layers, each designed for specific use cases: **Standard**, **Custom Nodes** and **Multipaint**. You choose the type when you click **Add Layer**, along with whether the layer is *Filled* or *Painted*. This page explains each of these in detail. If you are new to layers in PBR Painter, it's worth reading the [introduction to layered texturing](./layering_intro.md) first.

Each layer type has its own icon in the layer list, and its own colour of node group in the shader editor, so you can tell them apart at a glance.

## Standard Layers

Standard layers are the most commonly used layers in PBR Painter, and the default when adding a new layer. They provide most of PBR Painter's functionality, and are designed to be controlled entirely from the PBR Painter UI. Everything you do (turning on channels, changing a channel to a procedural or an image texture etc.) creates a node setup inside the layer's node group, but you never need to look at it.

Each channel of a standard layer can be set to one of a specific number of types, each with its own settings. These are explained [here.](./channel_types.md)

## Custom Nodes Layers

Custom nodes layers allow advanced users to break out of the constraints of the standard layer system and create entirely custom node setups, while still taking advantage of PBR Painter's masking system.

As with a standard layer, you start by turning on the channels you want to use. However, you can't change a channel's settings from the PBR Painter panel. Instead, you build the node setup yourself:

1. In the shader editor, select the layer's green node group and press *Tab* to go inside it.
2. Inside, on the left, is the group input. This brings in all of the channels from the layers underneath.
3. Each channel you turn on goes into a masks node group, which contains all of the masks you add to the layer in PBR Painter. Connect your own nodes into the channels of this masks group (e.g. a noise texture into Base Color).
4. The masks group mixes your nodes with the layers underneath, based on the layer's masks, and sends the result out of the layer as per a normal standard layer.

For example, you could add a noise texture into Base Color, then add a gradient mask in PBR Painter, and your custom material will only be applied to one half of the model. You can also use the inputs from the previous layers in your own node setup if you'd like, for example to build your own masks.

## Multipaint Layers

Multipaint layers are a powerful feature introduced in PBR Painter 3. They let you project multiple channels of a PBR material onto your model at the same time. For example, you could take a brick material, with its base color, roughness, normal and so on, and freely paint it onto your model wherever you want. This is particularly useful for painting complex decals, or for covering up seams in your materials.

Turning on channels and adding masks works the same as for the other layer types. Multipaint is explained in full [here.](./multipainting.md)

## Filled vs. Painted Layers

When adding a standard or custom nodes layer, you can choose for it to be **Filled** or **Painted**:

- **Filled** (default): The layer fills the entire material. You can add masks afterwards to control where it appears.
- **Painted**: The layer is created with a painted mask already set up, so you can start painting it onto your model straight away. When you choose painted, you also choose the *Resolution* of the painted image (using the preset buttons, or by typing in the X and Y sizes), and whether to use a *32 bit float* image. If your material uses UDIMs, you can tick *Use UDIM resolution settings* instead.

On a painted layer, the painted mask is locked at the top of the layer's mask stack, and Base Color is turned on automatically. Note that the painted mask and the Base Color texture use the same image, so you can paint the color and where the layer appears in one go. You can then turn on other channels, add more masks or change the image used by Base Color, as with any other layer.

Technically, you can achieve exactly the same thing with a filled layer, by adding an image texture mask and setting it up for painting. Painted layers are simply there to make this quicker and easier. Painting is explained in more detail [here.](./texture_painting.md)

## Layer Name and Folder

The Add Layer window also lets you name the layer, and choose a folder to put it in. Folders are explained [here.](./folders.md)
