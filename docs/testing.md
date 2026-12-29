# Experimental Build

*************

**EXPERIMENTAL:** The experimental build is unfinished and is **not** intended for production use. It may contain bugs that could break your materials or lose your work. Only use it on **copies** of your files, and keep using the current release (v3.4.11) for your real projects.

Materials made or changed with the experimental build may not work in v3.4. PBR Painter v3.4.11 and later will warn you when you open one.

*************

## What Is the Experimental Build?

The experimental build is an early version of the next PBR Painter update, v3.5.0. The current experimental build is **v3.5.0 alpha 9**.

It's there so you can try out the new features before they're released, and let me know about any bugs you find or any feedback you have. This helps make sure v3.5.0 is as solid as possible when it comes out. It isn't for your actual work: for that, please keep using the current release.

Experimental builds come out in stages: alphas first, then betas, then release candidates. Each one replaces the last, and the release of v3.5.0 replaces them all.

## Where to Get It

If you own PBR Painter, the experimental build is available alongside the current release, wherever you purchased the addon:

<a href="https://superhivemarket.com/products/pbr-painter">Superhive (formerly Blender Market)</a>
<br/><a href="https://gumroad.com/l/pbrpainter">Gumroad</a>

Its two .zip files start with **EXPERIMENTAL_**, so you can tell them apart from the release. If you are using Blender 4.2+, install **EXPERIMENTAL_pbrpainter-3.5.0-alpha.9.zip**. For earlier versions of Blender (2.93 to 4.1), use **EXPERIMENTAL___legacy__pbrpainter-3.5.0-alpha.9.zip**. It installs in the same way as the release (see [Getting Started](./getting_started.md)) and replaces the version you have installed. To go back, install the current release (v3.4.11) again.

*Check for updates* only looks for releases, so it won't tell you about a new experimental build: check this page instead.

The rest of this documentation describes the current release, v3.4.11. Pages for the new features will follow with the release of v3.5.0.

## Reporting Problems

If something doesn't work as expected, or you have any feedback, please let me know in the <a href="https://discord.gg/8PZq9x2fvB">PBR Painter Discord server</a> or at support@pbrpainter.com. It helps a lot if you include your Blender version, the experimental build you're using (e.g. alpha 9), what you did and what happened. If you can share a file that shows the problem, even better.

## A Quick Look at the New Features

### Anchors

![The Masks panel with an anchor mask](img/anchor_masks.png)

1. An anchor mask in the Masks panel, here on the Paint layer.
2. Its Anchor Settings: the layer it reads (Rust), and what it reads from it: the layer's whole mask stack, one of its masks, or one of its channels.

![The layer stack and the Anchors panel](img/anchors_panel.png)

1. A layer that anchors read shows the anchor icon. Click it to see which anchors read it.
2. The Anchors panel lists every anchor in the material. Click one to select its layer and the anchor.

### Bevel

![A Normal channel set to Bevel](img/bevel.png)

1. Enable the Normal channel and select it.
2. Set its Type to Bevel.
3. Set the Bevel Radius and Samples. Bevel only shows in Cycles: click Bake Bevel to see it in Eevee too.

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
