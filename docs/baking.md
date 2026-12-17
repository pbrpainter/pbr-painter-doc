# Baking

<p>
<iframe width="560" height="315" src="https://www.youtube.com/embed/lnGBSeE_eEk?si=Qulrp13oraTlKqqv" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
</p>

PBR Painter offers a comprehensive baking system, allowing you to take your complex, multilayer materials and turn them
into a set of textures. This page covers the basics: exporting your material as a set of textures, merging layers, baking masks and baking mesh maps. The more advanced features, such as custom filenames, channel packing and baking from a high poly model, are explained in [Advanced Baking.](./advanced_baking.md)

Everything to do with baking is in the **Baking** tab of the main PBR Painter panel, which has three sections: *General Bake Settings*, *Mesh Maps* and *Material Exporting*.

## Configurations and Baker Source

At the top of the Baking tab you can **Save config** to save all of your current bake settings, then choose and **Load config** later. Configurations are saved in the addon preferences, so they are available in all of your projects. This is really useful if you use the same baking workflow over and over again, for example for a particular game engine.

The *Baker source* controls where the bake settings are stored: *Scene* (default), where the same settings are used for every material in the scene, or *Material*, where each material has its own settings.

## General Bake Settings

- **Normal format:** *OpenGL* (default) or *DirectX*, depending on where you'll use the textures.
- **Bake displacement to normals:** Only shown if a layer uses displacement. Bakes the displacement into the normal map.
- **Overwrite existing textures:** Overwrites any textures previously baked for the material, rather than creating new ones.
- **Include resolution in filename:** Adds the resolution (e.g. *4K*) to the end of each baked image's name.
- **Use custom texture filename:** Lets you set exactly how baked images are named (see [Advanced Baking](./advanced_baking.md#custom-texture-filenames)).
- **Save textures externally:** Saves the baked images to a folder, rather than keeping them only in Blender. If your addon preferences are set to save images externally (see [here](./preferences.md#image-saving-preferences)) and the .blend file is saved, you can tick *Use addon preferences* to use those settings. Otherwise, choose a *Directory* and the image format settings here.

Note that baked images are not affected by the scene's color management settings (e.g. exposure or look), so the baked colors always match your material.

## Exporting Your Material

When you're happy with your material, open *Material Exporting*:

- **Resolution:** Use the preset buttons, or type in the X and Y sizes. If your material uses [UDIMs](./udims.md), you can tick *Use UDIM resolution settings* instead.
- **Margin:** How far the baked pixels extend past the edges of your UV islands. You can generally leave this at the default (16 pixels).
- **Bake Samples:** You can usually leave this at 1. Increase it if your material uses ambient occlusion or bevel nodes, which need more samples to bake without noise.
- **UV Map:** Which UV map to bake to, if your mesh has more than one.
- **Create exportable material:** Creates a new material with the baked images, set up in the standard way for Blender materials (image textures feeding into a Principled BSDF). This is the material you would use to export your model to other programs. You can choose to create a new material, or update an existing exportable material, and turn on a fake user so it isn't lost when you close Blender.
- **Channel selection:** *Automatic* (default) finds every channel used by your layers and bakes them all. *Manual* lets you choose exactly which channels to bake, and also gives you the option of channel packing (see [Advanced Baking](./advanced_baking.md#channel-packing)).

Then click **Bake!**. PBR Painter bakes each channel in turn, then sets up the exportable material if you asked for one. By default, each image is named after the object, followed by the channel and the resolution (e.g. *Cube Base Color 4K*), and merged images also end in *(merged)*.

If you have more than one object selected, you can tick *Bake all selected objects to a single material*, which bakes all of them into the same set of images.

## Merging Layers

Merging works like baking, but instead of creating a separate material, it bakes all of your visible layers into a single layer. Click **Merge!** in *Material Exporting* (the settings are the same as for baking). You can tick *Backup current material* to keep a copy of the material as it was before merging.

The result is a single *Merged Layers* layer, with the baked images as image textures in each channel. This is really useful when you're working with many layers, as merging reduces the computational load of rendering the material. Merging also works with channel packing.

If the object has more than one material, you can also tick *Merge all materials on model to a single material*.

## Baking Masks

Masks can be baked to images too, either one at a time with **Bake to image texture**, or all at once with **Merge Visible Masks**. This is explained [here.](./layer_masks.md#baking-and-merging-masks) As with material exporting, increase the bake samples for masks that use ambient occlusion or bevel nodes.

## Mesh Maps

Mesh maps are shown in the video on the [Advanced Baking](./advanced_baking.md) page. They are images that describe different properties of your mesh: *Position*, *Normal*, *Bevel*, *True Normal*, *Tangent*, *Pointiness* and *Ambient Occlusion*. You can bake any of these in advance, and PBR Painter will use them instead of generating the same information with nodes. This speeds things up, and also means that masks which would normally need Cycles (e.g. pointiness or ambient occlusion) also work in Eevee.

To bake mesh maps, open *Mesh Maps*, set the resolution, margin, samples and UV map, tick the maps you want, and click **Bake selected mesh maps!**. Some maps have their own settings, such as the *Bevel Samples* and radius for Bevel, or the *Distance*, *AO Samples* and *Local AO* for Ambient Occlusion. You can also import an existing image as a mesh map, using the folder icon next to it.

You can preview each mesh map in the viewport. Before baking, some maps can only be previewed in Cycles, but once baked they can be previewed in Eevee as well.

At the moment, mesh maps are mainly used by masks. When adding a mask, *Use baked mesh map(s) where possible* (on by default) uses any baked mesh maps instead of nodes. If you bake a mesh map later, any existing masks with this ticked are updated to use it automatically.

The Normal mesh map has two more options: *Use as background normals*, which uses it as the normals of your material's background, and *Bake from High Poly*, which is explained in [Advanced Baking.](./advanced_baking.md#baking-from-a-high-poly-model)
