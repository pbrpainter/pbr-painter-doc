# Using the Asset Browser

<p>
<iframe width="560" height="315" src="https://www.youtube.com/embed/ideMD9HgDRw?si=e6H3YQXfVzrE33xo" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
</p>

The asset browser is a powerful tool, which was released as part of Blender 3.0. The asset browser, generally speaking,
allows you to save and reuse your Blender assets in different projects, meaning you don't have to redo the same work
over and over again, thereby saving precious time and energy.

The asset browser is perfectly suited to be used with PBR Painter, as you can import materials, layers, folders and masks directly from it into your current material. This lets you build up your own library of PBR Painter materials, and mix and match them in new materials. However, the setup is not intuitive, so this page explains exactly how to set it up.

## Setting Up Your PBR Painter Library

1. Go to Edit -> Preferences -> Add-ons, and expand PBR Painter.
2. Choose an **Assets Directory**. This is the folder where your PBR Painter assets will be saved. Note that the asset browser also finds assets in any subfolders of this directory.
3. PBR Painter creates an asset library called *PBR Painter* for this folder in Blender's preferences (under File Paths), if one doesn't exist already.

In the asset browser along the bottom of the PBR Painter workspace, select the *PBR Painter* library from the dropdown if it isn't selected already. You can click refresh to update the library at any time.

## Adding Materials to Your Library

To add materials to the library, they need to be saved in a .blend file inside your assets directory:

1. Create a new file (File -> New -> General) and save it inside your assets directory (e.g. as *PBR Painter Assets.blend*).
2. Create a PBR Painter material in this file, and give it a sensible name.
3. Right click the material (in the material slots or anywhere else you can select it) and click **Mark as Asset**. It will now appear in the asset browser. You can also organise your assets into catalogs within the asset browser.
4. Save the .blend file.

Any material marked as an asset in that file will now be available in the asset browser whenever you use Blender.

## Importing from Your Library

In any file, right click a material in the asset browser and choose **PBR Painter -> Import Material**. This gives you the same import options as the *Import* button in the PBR Painter panel (see [Importing](./importing.md)):

- For a **PBR Painter material**, you can import its layers or folders. For example, you could import just the moss layer from a mossy bricks material, along with its masks, into a concrete material.
- For a standard **Principled BSDF material**, you can import all of its nodes, or just its image textures.

You don't need to drag the material onto your model first, as everything goes straight from your assets into a layer in PBR Painter.
