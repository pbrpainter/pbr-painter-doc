# Overview of the Main UI

<p>
<iframe width="560" height="315" src="https://www.youtube.com/embed/qHOG9rhVO8I?si=D2EXNvogoYZ8XnH6" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
</p>

This page goes through where everything is in the PBR Painter workspace. It doesn't go into detail about each feature, as these are covered in their own pages, but it should help you find your way around.

## The Main PBR Painter Panel

The panel on the right-hand side is the main PBR Painter panel, and this is where you'll spend most of your time. Along the top are three tabs:

- **Layers:** Where you add and manage your layers and change their settings (channels, images, blend modes etc.).
- **UDIM:** Where you work with UDIM tiles, if your model uses them. This is explained [here.](./udims.md)
- **Baking:** Everything to do with baking, including baking your layers, exporting your material and creating mesh maps. This is explained [here.](./baking.md)

### The Layers Tab

At the top of the Layers tab is the layer list, with a row of buttons above it:

- **Background Layer:** Adjusts the background of your material (see [Getting Started](./getting_started.md#setting-up-a-material)).
- **Add Layer** and **Add Folder:** Add a new layer or folder.
- **Change Folder:** Moves the selected layer into a folder, or out of one.
- **Duplicate Layer/Folder:** Makes a copy of the selected layer or folder.
- **Import:** Imports a material, layer or folder from another material in the file (see [Importing](./importing.md)).
- **Remove Layer:** Removes the selected layer.

The arrows on the right of the list move the selected layer up and down the stack, and the **...** button opens *More Tools* (see below).

Below the list are two more buttons: **Multi Import**, which sets up a layer from a whole set of PBR textures at once (see [here](./channel_types.md#multi-import)), and **Save Images**, which saves all of the images you have changed.

Everything below the layer list belongs to the selected layer: its channels, blend modes, mapping and so on. This changes depending on the type of layer you have selected, and is explained in the [layering](./layering_intro.md) and [channel](./channel_types.md) pages.

Below the layer settings are two more panels:

- **Other Channels:** Turns on any channels for the selected layer other than the main ones (e.g. coat, sheen or subsurface).
- **Deleted Layers:** Layers that you removed with *Store deleted layer* ticked. From here you can restore them, or delete them for good.

If you select a material that is linked from another .blend file, a **Make Material Local** button will also appear. This makes the material, and all of its PBR Painter node groups, local to the current file so that you can edit it.

### More Tools

The **...** button next to the layer list opens a small window with a few extra tools:

- **View Mode:** Choose to view the full *Material*, or a *Single Channel* (e.g. only the roughness) in the viewport. When viewing a single channel, you can choose to preview the active channel or a specific one.
- **Clean up:** Buttons to delete all unused data blocks from the file, which can help to keep file sizes down after a lot of experimenting. Note that this deletes *everything* in the file that isn't being used, not just PBR Painter data, so use it with care.

## The Asset Browser and Shader Editor

Along the bottom of the workspace is the asset browser (Blender 3.0+). This is where your saved PBR Painter materials, layers and masks will appear as you build up your material library. How to set this up is explained [here.](./asset_browser.md)

In earlier versions of Blender, where there is no asset browser, this area shows the shader editor instead, which is where the nodes for all of your layers are created.

## The Left-Hand Side

- **Image editor (bottom left):** Blender's standard image editor, useful for viewing the images you are painting on.
- **Brush settings (above the image editor):** All of the settings you'll need while texture painting, such as the brush, brush texture, brush mask, stroke and falloff. These are explained [here.](./texture_painting.md)
- **Outliner (top):** Blender's standard outliner.

## The Sidebar

The sidebar (N-panel) in the 3D viewport has a *PBR Painter* tab, and what appears in it depends on what you have selected:

- **Masks:** The masks for the selected layer (see [Masks](./layer_masks.md)).
- **Material Slots:** The materials assigned to your model, so that you can quickly switch between them.
- **Layer ID Map:** Adds an ID map to the selected layer (see [ID Maps](./id_maps.md)).

## The PBR Painter Pie Menu

PBR Painter also has a pie menu, which you can open in the 3D viewport with **Shift + Alt + Right Click**. You can choose which tools appear in it by clicking **+/-** in the pie menu itself. The available tools are Add Layer, Remove Layer, Duplicate Layer, Add Mask, Remove Mask, Duplicate Mask, Import Multiple Textures, Refresh Material, Background Layer and More Tools.

## Customising the Workspace

You can customise the workspace however you like, for example by moving the sidebar panels around or completely rearranging the layout. Just remember to save your startup file afterwards (File -> Defaults -> Save Startup File), otherwise you will lose your changes the next time you open Blender.
