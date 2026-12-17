# ID Maps

<p>
<iframe width="560" height="315" src="https://www.youtube.com/embed/39l3kyHkeJ0?si=Ft6zynSxSYi05mhA" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
</p>

ID Maps provide a valuable way to segment your model using colours. Essentially, an ID Map assigns different colours to different parts of
your model, which is then used to mask your layers in different ways. For example, you could give the eyes of a character one colour and the head another, then assign layers or [folders](./folders.md) to each part, without needing any masks.

## Turning On an ID Map

ID maps are set up per layer (or folder). Select a layer and switch on the **Layer ID Map** panel in the sidebar. There are two ways to make an ID map:

- **Vertex Color:** Colours are assigned to the faces of your mesh using a colour attribute. This is usually the easiest place to start.
- **Image Texture:** Colours come from an image. You can import an existing ID map image, or bake your vertex colours to one (see below). You can also change the image's *Color Space*.

The preview button shows your current ID map in the viewport, which you'll want on while setting things up.

## Creating a Vertex Color ID Map

If the object has no vertex colours yet, click **Create new** to add them. You then need to give each part of your model its own colour. You can hand paint them, but it's usually easier in edit mode:

1. Press *Tab* to go to edit mode, and *3* for face select mode.
2. Select the faces of one part (pressing *L* over a part selects all of its linked faces).
3. Choose a *Paint Color* and click **Fill Selected Faces**.
4. Repeat for every other part, with a different colour each time.

You only need to do this once per model.

## Assigning Layers to Colours

With the ID map previewing, click the colour under the layer's ID map settings, take the eyedropper and click the part of the model you want the layer to apply to. Turn off the preview, and the layer will now only appear on that part of the model.

To assign the layer to more than one part, click **Add ID color** and pick another colour. Use the bin icon next to a colour to remove it.

Each colour has a *Color Tolerance*, which lets it pick up similar colours too. Generally you won't need to change this, as you'll have set the colours exactly, and if you set it too high it will pick up every colour in your ID map.

The ID map is shared by the whole material, so any other layer (or folder) that you turn an ID map on for uses the same map. All you need to do is pick its colour. Assigning a folder to a colour is particularly powerful, as every layer in the folder is then limited to that part of the model.

## Baking to an Image

Once you are happy with a vertex colour ID map, you can click **Bake to image texture** to bake it to an image. Choose the resolution and UV map and click *OK*. The ID map switches to the new image, and gives exactly the same result. You can then save the image to reuse in other materials or projects.
