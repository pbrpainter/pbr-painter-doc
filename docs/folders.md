# Folders

<p>
<iframe width="560" height="315" src="https://www.youtube.com/embed/hi6Mux5y3jM" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
</p>

Folders were added in PBR Painter 3, and they're a really useful way of organising your layers into groups. They also let you do more interesting things, like adding masks to a whole group of layers at once, or assigning a group of layers to the same ID map colour. It is recommended that you use folders for almost every material, unless it's very simple with only one or two layers.

## Adding a Folder

Click **Add Folder** (the folder icon above the layer list). Just like a layer, you need to give it a *Folder Name*. You can also tick *Move Existing Layers* to choose any existing layers to move into the new folder straight away.

## Adding Layers to a Folder

With a folder (or a layer inside it) selected, click **Add Layer**. The *Folder* option in the Add Layer window will be set to the current folder by default, but you can choose a different folder, or no folder.

Inside a folder, layers act just like normal layers. You can change their channels, add masks and so on, and the folder itself has no effect on them until you change the folder's settings.

## Folder Settings

Click the folder icon next to a folder to show or hide its layers in the layer list, which keeps the UI tidy when you have many layers. Selecting the folder itself shows the folder's settings:

- **Channel opacity:** Changing the opacity of a channel at the folder level changes it across all the layers inside the folder.
- **Folder opacity:** The opacity slider next to the folder in the layer list fades out everything inside it.
- **Masks:** Masks added to a folder apply to every layer inside it. For example, a gradient mask on a folder masks the color and metallic of one layer and the roughness of another, without needing to add separate masks to each layer. More on masks [here.](./layer_masks.md)
- **ID Maps:** In the same way, a folder can be assigned to an ID map colour, which applies to all of the layers inside it. This is a great way to texture different parts of a model, with each part in its own folder. More on ID maps [here.](./id_maps.md)

You can also hide a whole folder with its eye icon.

## Moving Layers In and Out of Folders

Within a folder, you can move layers up and down with the arrows as normal, but you can't move them directly out of the folder. To move a layer to a different folder, or out of folders altogether, select it and click **Change Folder**.

Moving a folder up or down the layer list moves all of its layers with it.

## Duplicating, Importing and Removing Folders

Generally, anything you can do with a layer you can also do with a folder. **Duplicate Layer/Folder** copies a folder along with all of its layers, and you can import folders from other materials (see [Importing](./importing.md)).

When you remove a folder, you can choose whether to *Remove Folder Layers* as well. If this is ticked, everything inside the folder is deleted. If not, only the folder is removed, and its layers are moved out of it.
