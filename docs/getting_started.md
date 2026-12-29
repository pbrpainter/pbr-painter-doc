# Getting Started

<p>
<iframe width="560" height="315" src="https://www.youtube.com/embed/ntdlvndv1tE" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
</p>

This page covers everything you need to do before you start texturing: installing the addon, loading the PBR Painter workspace and setting up your first material.

## Installation

When you purchase PBR Painter, you will have access to two .zip files that contain the entire addon package. Save them somewhere you can find them later. You don't need to unzip them.

*************

**IMPORTANT:** If you are using Blender 4.2+, install the addon using **pbrpainter-3.4.11.zip**.

For earlier versions of Blender (2.93 to 4.1), you will need to use **__legacy__pbrpainter-3.4.11.zip,** otherwise it will not install.

*************

If you also see two .zip files starting with **EXPERIMENTAL_**, these are the experimental build of the next update, which is not intended for production use. Please check out the [Experimental Build](./testing.md) page before installing them.

Once downloaded, open Blender, then go to Edit -> Preferences -> Add-ons.

For Blender 4.2+, click the dropdown arrow in the top-right corner, then select *Install from Disk*. You can also simply drag the .zip file into Blender. Note that Blender will show that PBR Painter asks for network access. This is only used by the *Check for updates* button in the addon preferences.

For earlier versions of Blender, click the *Install* button directly:
![Screenshot](img/installation.gif)

Navigate to the .zip file, select it and install it. If the addon isn't enabled automatically, tick the checkbox next to PBR Painter to enable it.

## Loading the PBR Painter Workspace

PBR Painter is designed to be used within its own dedicated workspace. The first time you install the addon, open the PBR Painter addon preferences (expand PBR Painter in the add-ons list) and click **Load PBR Painter workspace**. You will now see a *PBR Painter* tab along the top of the Blender window, alongside the other workspaces (Layout, Modeling, Shading etc.). This is the main UI that you will use while working with PBR Painter, and it is explained in detail [here.](./addon_UI.md)

Note that loading the workspace only adds it to the current file. To have the workspace available every time you open Blender, you need to save a new startup file, using File -> Defaults -> Save Startup File. Remember that whatever is in the current file will become your default startup file, so make sure everything else is exactly as you'd like it before saving. Once saved, File -> New will open with the PBR Painter workspace already loaded.

If the addon detects that you are using a workspace from an older version of PBR Painter, it will let you know in the addon preferences, and you can click **Update PBR Painter workspace** to load the latest one.

There are two preferences worth knowing about straight away:

- **Show UI in sidebar:** Off by default. This shows the *entire* PBR Painter UI within the sidebar/N-panel, which is useful if you want to use the addon outside of the PBR Painter workspace.
- **Hide PBR Painter UI in other workspaces:** On by default. This hides the PBR Painter UI from the Properties -> Tools panel in every workspace other than the PBR Painter workspace.

All other preferences are explained [here.](./preferences.md)

## Setting Up a Material

Every PBR Painter material starts in the same way. Select your object, give it a material (or select an existing one), then click **Setup material for PBR Painter** in the PBR Painter panel. You will be given a few options before the material is set up:

- **Set Fake User:** Sets a fake user on the material, the general Blender concept of keeping a material saved even when it isn't assigned to any object. This is recommended to avoid losing your work.
- **Backup current material:** If your material already has nodes set up, this saves a copy of it before PBR Painter makes any changes.
- **Use current material as background:** Uses your existing material as the *background*, which acts as the bottom layer that you then build upon within PBR Painter. This option is only shown if your material uses a Principled BSDF. If it is off, a new Principled BSDF is used as the background.

Click *OK* and the material is ready for you to add layers. Nothing will appear to have changed yet, as there are no layers, but the background is now linked to the PBR Painter UI. This means you can adjust the background's color, roughness and all other settings directly from PBR Painter, without needing to open the shader editor at all.

Note that if the material doesn't use nodes, PBR Painter will turn on *Use Nodes* for you when setting it up.

## Updating to New Versions

For Blender 4.2+, simply install the new version once downloaded, in the normal way (as above).

For earlier Blender versions, if you already have an old version of PBR Painter installed and wish to update to a new version, please follow these steps:

1. Completely uninstall the old version from Blender.
2. Install the new version as per normal.
3. Close and restart Blender to ensure any cached files are cleared.

Your addon preferences are kept when you update, so you won't need to set them up again. Materials made with PBR Painter 1 or 2 will show an **Update material** button when you select them. Clicking this converts the material to work with the new version.
