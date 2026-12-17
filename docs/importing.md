# Importing Materials, Layers and Masks

<p>
<iframe width="560" height="315" src="https://www.youtube.com/embed/Ron28OL2EkA" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
</p>

PBR Painter's import tools let you reuse your work, so you don't have to recreate the same effect every time. You can import layers, folders, whole materials and masks from other materials. This page covers importing from materials in the current .blend file. Importing from your asset library works the same way, and is explained [here.](./asset_browser.md)

## Importing Layers and Materials

Click **Import** above the layer list and choose the *Import Type*:

- **PBR Painter Layer(s):** Imports layers from another PBR Painter material. Choose the material, then a single layer or all of its layers.
- **PBR Painter Folder:** Imports a folder, with all of its layers, from another PBR Painter material. Choose a single folder or all folders.
- **Principled BSDF Material:** Imports any material as a layer, as long as it feeds into a single Principled BSDF.
- **Image Textures:** Pulls the image textures out of a material and puts them into a standard PBR Painter layer.

You can also choose which *Folder* to import into.

### Layers and folders

Imported layers and folders are copies, so you can change them freely without affecting the original material. Their masks come with them.

### Principled BSDF materials

This imports a material's whole node setup, whatever it contains, as long as everything feeds into a single Principled BSDF. This is because all PBR Painter layers feed into a single Principled BSDF, so the imported material has to follow the same format.

The material is imported as a [custom nodes layer](./layer_types.md#custom-nodes-layers), with all of its nodes and settings (e.g. its metallic and roughness values) copied across. You can then mask it like any other layer.

### Image textures

Many PBR materials in Blender are simply a set of image textures (color, roughness, normal etc.) feeding into a Principled BSDF. Instead of importing all of the nodes, this import finds the image textures in the material and assigns them to the channels of a new standard layer.

The advantage of this over importing the nodes is that you get the full PBR Painter UI for the layer: you can adjust the images, apply color corrections and change the mapping, including PBR Painter's own box mapping, which lets you rotate the textures in X, Y and Z.

### Using an existing material as the background

As an alternative to importing a material, you can start with it. Select the material and click **Setup material for PBR Painter**, then tick *Use Custom Background* (optionally with *Backup Material*). The material is then used as the background of your PBR Painter material, as a custom nodes layer (see [Getting Started](./getting_started.md#setting-up-a-material)).

## Importing Masks

Masks are imported in much the same way. In the *Masks* panel, click **Import a mask** (or the import button next to the mask list). Choose the material and layer to import from, then choose a single mask or the whole mask stack.

When importing a whole stack, you can also tick *Copy stack color ramp* to bring across the color ramp that controls the output of the whole stack (see [Masks](./layer_masks.md#the-mask-stack)).

## Linked Materials

If you select a material that is linked from another .blend file, PBR Painter can't edit it until it's local. Click **Make Material Local** to make the material, and all of its PBR Painter node groups, local to the current file.
