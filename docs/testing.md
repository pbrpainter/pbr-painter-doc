# Experimental Build

*************

**EXPERIMENTAL:** The experimental build is an unfinished version of PBR Painter and is **not** intended for production use. It may contain bugs that could break your materials or cause you to lose work, so please only use it on **copies** of your files, and keep using the current release (v3.4.11) for your real projects.

Note that materials made or changed with the experimental build may not work in v3.4. If you open one in v3.4.11 (or later), PBR Painter will warn you.

*************

## What Is the Experimental Build?

The experimental build is an early version of the next PBR Painter update, v3.5.0, and the current experimental build is **v3.5.0 alpha 9**.

I'm making it available so that you can try out the new features before they're released, and let me know about any bugs you find or any feedback you have along the way. This really helps to make sure that v3.5.0 is as solid as possible when it comes out. It isn't intended for your actual work though, so for that please keep using the current release.

Experimental builds are released in stages: first alphas, then betas and finally release candidates. Each new build replaces the previous one, and the release of v3.5.0 will replace them all.

## Where to Get It

If you own PBR Painter, the experimental build is available alongside the current release, wherever you purchased the addon:

<a href="https://superhivemarket.com/products/pbr-painter">Superhive (formerly Blender Market)</a>
<br/><a href="https://gumroad.com/l/pbrpainter">Gumroad</a>

The experimental build's .zip files start with **EXPERIMENTAL_**, so you can easily tell them apart from the current release. If you are using Blender 4.2+, install **EXPERIMENTAL_pbrpainter-3.5.0-alpha.9.zip**. For earlier versions of Blender (2.93 to 4.1), you will need to use **EXPERIMENTAL___legacy__pbrpainter-3.5.0-alpha.9.zip**. It installs in exactly the same way as the release (see [Getting Started](./getting_started.md)), replacing the version you have installed. To go back to the current release at any time, simply install v3.4.11 again.

Note that *Check for updates* only looks for releases, so it won't tell you when a new experimental build is available. Instead, check back on this page.

The rest of this documentation describes the current release (v3.4.11). The new features will be fully documented with the release of v3.5.0, but in the meantime, the [section below](#the-new-features) explains how to use them.

## Reporting Problems

If something doesn't work as expected, or you have any feedback at all, please let me know in the <a href="https://discord.gg/8PZq9x2fvB">PBR Painter Discord server</a>, which has two channels just for the experimental build: **#experimental-discussion** for any discussion or feedback about the new features, and **#experimental-bug-reports** for any bugs you find. You can also email me at support@pbrpainter.com. When reporting a bug, it helps a lot if you include your Blender version, the experimental build you're using (e.g. alpha 9), what you did and what happened. If you can share a file that shows the problem, even better!

## The New Features

This section explains the main new features in v3.5.0 step by step, so that you can try them out for yourself. Everything that's new is listed at the [bottom of this page](#whats-new).

### Anchors

Anchors are the biggest new feature in v3.5.0. Essentially, an anchor lets a layer use a mask, the whole mask stack or a channel of another layer below it, so you only need to set something up once. Every layer that anchors to it then follows it automatically, and if you change the original (e.g. tweak one of its masks or paint on it), every anchor updates along with it.

For example, you might have a rust layer with a carefully tuned mask stack, and want a layer of dirt to sit in exactly the same places. Rather than rebuilding the same masks on the dirt layer (and keeping the two in step every time you change one of them), you can simply add an anchor mask to the dirt layer that reads the rust layer's mask stack.

There are two kinds of anchors:

- **Anchor masks:** Masks that read from another layer, which are added in the *Masks* panel like any other mask.
- **Anchor channels:** Channels that read from another layer, using the new *Anchor* channel type.

Note that an anchor can only read a layer that is **below** it in the layer stack (or below its folder). This is because PBR Painter builds your material from the bottom of the layer stack up, so a layer can only use what has already been built underneath it.

#### Adding an Anchor Mask

To add an anchor mask, follow these steps:

1. **Select the Layer**:  
   Select the layer you want to mask. In the screenshots below, this is the *Paint* layer, which reads the *Rust* layer underneath it.
2. **Add the Mask**:  
   In the *Masks* panel, click *Add a new mask*, then set the *Mask type* to **Anchor** (1).
3. **Choose What It Reads**:  
   Choose the *Layer* to read, and what to read from it (2), then click *OK*.

![The Add Mask window, with the Anchor mask type selected](img/anchor_add_mask.png)

There are three things an anchor mask can read from a layer:

- **Mask Stack:** The layer's whole mask stack, exactly as it masks that layer (after its *Mask Stack Color Ramp*). This is the most common choice, and keeps the two layers perfectly lined up.
- **Mask:** Just one of the layer's masks (after that mask's own color ramp), which you choose from the *Mask* dropdown.
- **Channel:** One of the layer's channels, as a greyscale value. For example, reading a layer's roughness lets you mask another layer wherever that layer is rough. The options for this are the same as for anchor channels (see [below](#anchor-channels)).

The new anchor mask is then added to the mask list with the anchor icon (1), and is named after what it reads (here, *Rust Mask Stack*). You can change what it reads at any time in its *Anchor Settings* (2).

![The Masks panel with an anchor mask selected](img/anchor_masks.png)

An anchor mask works just like any other mask in the mask stack, so you can blend it with the masks below it (using *Blend* and *Blend Fac*), hide it, preview it with *Preview Mask* or bake it to an image texture. The only difference is that it reads the other mask exactly as it is, ignoring its own color ramp. To use its color ramp, open *Color Ramps* and tick *Use* next to *Selected Mask Color Ramp*. This is really useful for inverting the mask: tick *Use*, then click *Invert*, and the layer will appear everywhere the other layer *doesn't*. For example, you could add a layer of paint that covers everything except where the rust is.

Anchor masks also replace the *Layer* mask type, which is now deprecated, as anchor masks do the same thing and much more. Materials that already use a Layer mask will continue to work as before.

#### Anchor Channels

Anchor channels work in the same way, but for a channel rather than a mask. This lets a channel take its value from another layer, so you could, for example, give a layer exactly the same roughness as the layer below it, or use another layer's mask stack to drive a channel (e.g. making a layer rougher wherever the rust is). To set up an anchor channel:

1. **Enable the Channel**:  
   Select the layer, then enable the channel and select it (1). In this example, it's the *Roughness* channel of the *Paint* layer.
2. **Set the Channel Type**:  
   Set the channel's *Type* to **Anchor** (2).
3. **Choose What It Reads**:  
   In the *Anchor Settings*, choose the *Layer* to read and what to read from it (3), in exactly the same way as for anchor masks.

![An anchor channel reading the roughness of another layer](img/anchor_channel.png)

When an anchor reads a channel, there are two extra options, which control which value of the channel it reads:

- **This Layer Only:** Only that layer's own value for the channel, before its masks and opacity are applied, and without any of the layers below it.
- **Stack Up to Here:** The channel as that layer outputs it, meaning that layer on top of every layer below it, with all of their masks and opacity applied.

Tick *Use Color Ramp* to put whatever the channel reads through a color ramp, so you can remap it however you like. For example, a Base Color anchor channel reading a mask can turn it into a gradient of colors.

Note that normals are treated a little differently, as a normal is a direction rather than a color or a value. A normal can only be read by a Normal channel, and it goes straight in, without a color ramp (the same goes for the Height (Displacement) and Tangent channels).

#### Seeing Which Anchors Read a Layer

When anchors read a layer, it's important to know about them, so that you don't accidentally change or remove something that another layer depends on. Any layer that anchors read shows the anchor icon next to its opacity in the layer list (1). In the screenshot below, the *Rust* layer shows the icon because the *Paint* layer's anchor mask reads it.

Below the layer list, the new *Anchors* panel (2) lists every anchor in the material, which is great for getting an overview of how your layers depend on each other. Each anchor has two lines: the first shows the layer and the anchor (here, the *Paint* layer's mask *Rust Mask Stack*), and the second shows what it reads (the *Rust* layer's mask stack). Click the arrow at the end of the first line to select the layer and the anchor, or the arrow at the end of the second line to select the layer it reads. If an anchor doesn't work, the panel tells you why in red underneath it, e.g. *The layer it reads is above this layer: move it below*.

![The layer list and the Anchors panel](img/anchors_panel.png)

For a quicker view, click a layer's anchor icon. This lists every layer with anchors that read it (1), with its anchor masks and channels underneath (2). Clicking an anchor selects its layer and the anchor, and previews it, so you can quickly see exactly what it's doing. If an anchor doesn't work, it has a warning icon after its name.

![The list that opens when you click the anchor icon](img/anchor_popover.png)

#### When an Anchor Stops Working

Because an anchor depends on another layer, some changes can stop it from working, such as moving the layer it reads above it, removing the layer it reads, or switching off the channel it reads. When this happens, PBR Painter shows an *Anchors stopped working* message, telling you which anchors have stopped and why. These anchors are then left out (an anchor mask is left out of the mask stack, and an anchor channel acts as if it's switched off), so nothing else in your material breaks. As soon as the problem is fixed, e.g. by moving the layer back below, restoring it from *Deleted Layers* or switching the channel back on, they will start working again automatically. Until then, the *Anchors* panel shows why each one doesn't work.

On the other hand, renaming layers and moving them around doesn't affect anchors at all, as long as each anchor stays above the layer it reads. Anchors also work with [folders](./folders.md): an anchor can read a whole folder (its mask stack or its channels), and layers inside a folder can read layers below them, either in the same folder or below the folder. If you duplicate a folder, any anchors inside the copy read the copies of the layers in it, rather than the originals.

### Bevel

Bevel is a new *Type* for the Normal channel, which rounds off the hard edges of your mesh in the normals, without changing the geometry. In real life, very few objects have perfectly sharp edges, and even a small rounded edge catching the light can make a big difference to how realistic your model looks. This is particularly useful for hard-surface models, such as crates, machinery or furniture. Essentially, it gives you the look of a bevel modifier, but only in the shading, so your mesh stays exactly as it is.

To add a bevel, follow these steps:

1. **Enable the Normal Channel**:  
   Select the layer, then enable its *Normal* channel and select it (1).
2. **Set the Channel Type**:  
   Set the channel's *Type* to **Bevel** (2).
3. **Adjust the Bevel**:  
   Set the *Bevel Radius* (3), which controls how far the rounding reaches in from each edge, and the number of *Samples*. More samples give a smoother result, but take longer to render.

![A Normal channel set to Bevel](img/bevel.png)

The bevel works like any other Normal channel, so where the layer appears, it replaces the normals of the layers below it, unless you tick *Combine Normals* to combine them.

Blender's bevel only works in Cycles, so in Eevee you'll see a note saying *Bevel only shows in Cycles, until you bake it*. To see it in Eevee too, click **Bake Bevel**, which bakes the bevel to an image texture, using the image size and UV map set in the *Baking* tab. If the baked bevel looks noisy, increase the *Bake Samples* next to the button (this is the same setting as in the *Baking* tab). Once it's baked, PBR Painter uses the baked image instead, and a *Use Baked Bevel* option appears, so you can switch back to the live bevel at any time. If you change the bevel's settings after baking, click *Bake Bevel Again* to update the image. Note that Bake Bevel doesn't work with UDIM tiles yet.

### Faster Editing

Editing and updating materials is now much, much faster, **up to 90x faster** in my tests. Previously, almost every change (enabling a channel, hiding or moving a layer, changing the mapping etc.) rebuilt large parts of the material's node setup, sometimes many times over for a single change. Now each change updates the layer stack just once, and only changes the node links that actually need to change. There's nothing you need to do to use it, it just works.

For example, comparing v3.4.11 with the experimental build on a material with 40 layers:

- **Refresh Material:** With auto-refresh off (the default in Eevee), the first Refresh Material after building the layer stack went from 19 seconds to 0.2 seconds (90x faster), and refreshing it again after that went from 1.4 seconds to 0.03 seconds (over 40x faster).
- **Enabling a channel:** Went from 0.65 seconds to 0.03 seconds (24x faster).
- **Changing the mapping type:** 16x faster.
- **Hiding, moving or removing a layer:** Around 8x faster.

The bigger the material, the bigger the difference, and layers inside [folders](./folders.md) benefit even more (e.g. changing the mapping type of a layer inside a folder is 26x faster). Note that these timings are for PBR Painter's own updates. Eevee may still pause briefly to compile shaders after some changes, but that's Blender itself rather than PBR Painter. If anything feels slower than before, please let me know!

### Other Changes to Try

There are also a couple of smaller changes that are worth trying out:

- **Normal preview:** When you preview a Normal channel, you can now choose how it's shown. *Normal Map* (the default) shows the normal map that baking would give you, using the bake's UV map and normal format (OpenGL or DirectX), while *World Space* shows the old view, which is the direction each normal points in the scene.
- **Alpha for baked masks:** When baking a mask, merging masks or baking an ID map, there's a new *Alpha* option, which gives the baked image an alpha channel, so that anything that isn't baked stays transparent.

## What's New

Everything new in v3.5.0 alpha 9, compared to the current release (v3.4.11):

- Added anchors: anchor masks and anchor channels use a mask or channel of another layer below (or of a whole folder), so one mask or texture can drive several layers. The new Anchors panel lists every anchor in the material
- Added Bevel to the Normal channel, which rounds off hard edges without changing the geometry (Cycles), and Bake Bevel to use it in Eevee too
- Normal channels now preview as the baked normal map would look (OpenGL or DirectX); the old view is the World Space option
- Added an Alpha option to mask, merged mask and ID map baking, so what isn't baked stays transparent
- Much faster editing, especially on large layer stacks and with folders: each change now updates the layer stack once, and only the node links that need to change
- Faster Refresh Material, and faster editing while the material isn't auto-refreshing
- The Layer mask type is now deprecated: anchor masks do the same and more (materials using it still work)
- Restored layers now go back where they were in the layer stack, inside their folder
- Long messages in panels and windows now wrap to fit, instead of being cut off
- New layers, masks and channels use Blender's current nodes (Mix, and Separate and Combine Color) in place of the legacy ones, which Blender is phasing out. They look the same, and existing materials keep their nodes
- Fixed mesh maps baked to a UV map other than the object's render UV map coming out wrong (bake mesh maps from before 3.5 again to fix them)
- Fixed undo taking several steps to undo a single change, and sometimes stopping at a half-made layer
- Several minor bug fixes
