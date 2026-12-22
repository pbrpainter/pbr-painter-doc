# Changelog
_Please note that by purchasing PBR Painter you will have access to every update that is released, for no extra cost._

The below shows the _major_ changes made to the addon over previous versions. Note that not all _minor_ changes are mentioned.

- __v3.4.11:__
	- Added a warning when a material was saved with a newer version of PBR Painter (parts of it may not work), with links to update
	- Fixed several masking bugs (a mask no longer applying after hiding another mask, other layers' masks getting mixed up after baking a mesh map, Position Threshold masks with a Position mesh map, and an error importing an opacity mask from Multi Import into a layer with no image texture)
	- Fixed normal maps baked to a UV map other than the object's render UV map coming out wrong, and the bake leaving that UV map active
	- Fixed several bugs restoring folders from Deleted Layers (their layers coming back in reverse order, and folders with the same name as another folder), and a restored GizMap Decal layer losing its decal's placement
	- Fixed the Rust, Chipped Paint, Puddles and Condensation smart masks not working in Blender 2.93 to 3.3
	- Fixed a layer's masks no longer working in a material made in Blender 2.93 to 3.3, after opening it in Blender 3.4 or later and refreshing it or changing a mask
	- Fixed the ID Map panel in Blender 5.3 missing its paint color, Fill Selected Faces and ID colors for vertex color ID maps, until Vertex Paint had been used in the file

- __v3.4.10:__
	- Fixed normal maps shading wrongly on layers that use a UV map other than the object's render UV map (in existing files, choose the layer's UV map again)
	- Fixed the exportable material showing its textures wrongly when they were baked to a UV map other than the object's render UV map
	- Fixed a crash when duplicating layers or folders
	- Fixed auto-refresh and painting with Eevee in Blender 4.2 to 4.5
	- Fixed layers, masks or normal maps disappearing until Refresh Material after some changes, while the material isn't auto-refreshing
	- Fixed Refresh Material switching painting from a channel to the layer's mask
	- Fixed the material no longer updating when a layer's node group has been deleted from the file (the layer list now says to remove that layer)
	- Fixed the backup material made by Merge Visible or Update Material changing along with the original material
	- Fixed PBR Painter still saying an update is available after updating it
	- Several minor bug fixes

- __v3.4.9:__
	- Port to Blender 5.3 (maintaining compatibility with earlier Blender versions)
	- Added option to organize saved images into a subfolder named after the blend file
	- Added the paint warning to multipaint layers, so saved image files aren't painted over
	- Added a warning when merging layers if any channels used by the material aren't selected for baking (they would be lost)
	- Fixed several multipainting bugs, mostly in Blender 4.3+ (setting brush images, each channel painting with its own image, images painting black or tinted, and images going missing after reopening)
	- Fixed the brush settings in Blender 4.3+ (they now use Blender's brush asset selector)
	- Fixed several baking and merging bugs, mostly with channel packing and emission in Blender 4+, and baked images being affected by color management
	- Fixed several masking bugs (opacity masks from multi-texture import, seam blending on image texture masks and GizMap's Add Depth Mask)
	- Fixed several bugs with the paint warning's Make copy option
	- Check for updates now respects Blender's Allow Online Access setting
	- Several minor bug fixes

- __v3.4.8:__
	- Added a check for non-local datablocks and a trigger to make material and nested datablocks local

- __v3.4.7:__
	- Fixed a bug sometimes causing an error when using background material on setup
	- Fixed a bug with multi-texture import when channel name within filename
	- Fixed a bug with single material bake on multi-material object
	- Fixed a bug when importing non-local materials

- __v3.4.6:__
	- Fixed UI bug when painting vertex color ID map using unified paint settings

- __v3.4.5:__
	- Added option to change ID map image color space

- __v3.4.4:__
	- Fixed a bug in Blender 5 causing an error when baking to channel packed textures
	- Fixed a bug in Blender 5 causing an error when changing focal brush lock
	- Fixed a bug sometimes causing an error on startup (related to loading a channel packing configuration before full startup)

- __v3.4.3:__
	- Fixed a bug causing incorrect procedurally generated clearcoat normals

- __v3.4.2:__
	- Fixed a bug causing an error when loading the PBR Painter workspace in Blender 5

- __v3.4.1:__
	- Fixed a bug causing an error when import opacity images as a mask

- __v3.4.0:__
	- Port to Blender 5 (maintaining compatibility with earlier Blender versions)
	- Several minor bug fixes

- __v3.3.2:__
	- Fixed a bug causing the active painted image to revert to a previous painted layer
	- Fixed a bug causing the background normal map to occasionally not update when using the baked normal mesh map
	- Fixed a few bugs with the bevel mask when using mesh maps, sometimes causing errors and yielding incorrect masks

- __v3.3.1:__
	- Fixed a critical baking bug related to the material output node

- __v3.3.0:__
	- Various baking bug fixes
	- Added 32-bit float option for mask baking
	- Ported to Blender 4.4 with multipainting fix
	- Implemented automated high-poly baking to low-poly model

- __v3.2.1:__
	- Minor UI bug fixes
	- Fixed bug causing error when importing background layer from another material or asset browser

- __v3.2.0:__
	- Several minor UI-related bug fixes
	- Added option to use channel-specific mask color ramps

- __v3.1.3:__
	- Several minor bug fixes related to workspace versioning in legacy versions
	- Fixed bug sometimes causing Blender to crash when baking masks

- __v3.1.2:__
	- Several bug fixes and improvements relating to importing materials and masks
	- When setting up a material, if nodes are used/detected, the _use custom background_ option will be set to True by default

- __v3.1.1:__
	- Several bug fixes and improvements relating to GizMap integration

- __v3.1.0:__
	- Several bug fixes
	- Expanded integration of GizMap accessory addon by adding object decal mapping option for image textures
	- Ported multipainting to be compatible with Blender 4.3+

- __v3.0.2:__
	- Integrated GizMap accessory addon

- __v3.0.1:__
	- Fixed bug sometimes causing an error when using existing material as background
	- Fixed bug causing error when copying a custom node group mask

- __v3.0.0:__
	- Complete rewrite of the addon, producing a more efficient, robust and scalable product
	- Introduced dynamic channels, so that only used channels are included in the node group (also better handles compatibility across Blender versions)
	- Added folders for combining multiple layers into groups, with folder-level mask stacks
	- Added "multipaint" option, allowing simultaneous painting of multiple channel textures (ideal for multi-channel decal projection painting)
	- Significantly improved baking functionality, adding new features such as multi-object baking, more user-friendly baking, etc.
	- Improved integration of mesh maps, allowing better control of which mesh maps are used and where
	- Made the addon more robust to accidental node deletion, layer node group deletion etc.
	- Added optional colour ramps, HSV correction, RGB curve correction etc. to all channels
	- Improved how deleted layers are stored/accessed
	- Added option to use node group as a channel
	- Added new smart masks
	- Improved the ID Map system by adding the option to bake vertex color maps
	- Improved node previewing system
	- Many minor changes related to improved user-friendliness of the addon
	- Added channel packing configuration library, allowing storage of infinitely many user-created configs
	- Ensured backwards compatibility, so previous PBR Painter materials can be used (and imported from asset browser) seamlessly

- __v2.4.17:__
	- Fixed a panel polling bug when no object or material selected/active

- __v2.4.16:__
	- Fixed a bug causing an error when channel packed images started with underscore
	- Fixed a bug causing an underscore to be added at the end of saved image filenames
	- Added option to change distance and only local properties of AO mesh maps when baking

- __v2.4.15:__
	- Correctly check for and restrict usage of PBR Painter 3 materials

- __v2.4.14:__
	- Made compatible with Blender 4.1 (while also maintaining compatibility with all previous versions listed)

- __v2.4.13:__
	- Fixed a bug with the update checker
	- Fixed a bug with baking causing black textures when "Selected to active" is checked

- __v2.4.12:__
	- Fixed a bug that was occasionally causing an error when attempting to create an exportable material after baking
	- Added option to show the full PBR Painter UI in the sidebar (n-panel) in 3D view, for those of you who like working exclusively in the sidebar
	- Added bump distance slider to the UI to control the distance of all bump nodes in the addon, giving more control over the bump effect and helping to reduce harsh edges (especially when using a painted/image texture mask for bumping)

- __v2.4.11:__
	- Fixed a bug causing incorrect channels to sometimes be connected when importing material as a layer
	- Fixed naming bug when using custom background
	- Fixed some bugs with callbacks

- __v2.4.10:__
	- Fixed a bug with Specular channel baking in Blender 4

- __v2.4.9:__
	- Fixed a bug causing an error when using the "Using UDIM resolution settings" option in Blender 4

- __v2.4.8:__
	- Fixed a bug causing the ignore mask setting to not work correctly
	- Fixed some bugs with emission color and emission strength settings in Blender 4
	- Modified emission baking (emission strength is now baked into emission color)
- __v2.4.7:__
	- Fixed some regressions caused by v2.4.5, relating to addition of HSV and RGB curve option for painted layers
- __v2.4.6:__
	- Fixed a bug causing incompatibility with Blender 2.93
- __v2.4.5:__
	- Fixed a bug with autosave when no object or material is selected
	- Added option to change UV map for painted layer mask
	- Added option to adjust HSV and RGB curve for painted layers
	- Fixed several bugs with using existing nodes as background and with importing material nodes as a layer
- __v2.4.4:__
	- Fixed a bug in Blender 4 sometimes causing an error when creating an exportable material when baking
	- Fixed various bugs related to mesh maps
	- Improved how invalid filepaths are handled during baking
	- Changed mask baking to only hide masks when baking or merging mask(s). This is to avoid unintentionally losing all masks if the bake needs to be redone
- __v2.4.3:__
	- Fixed a bug causing PBR Painter asset browser materials to sometimes not be recognised for layer importing
	- Fixed a bug causing emission to remain even after switching off, in Blender 4
	- Fixed a bug causing asset browser file path to not be shown in preferences, in Blender 4
	- Fixed a bug causing an error when using vertex color ID map, in Blender 4
- __v2.4.2:__
	- Fixed a bug causing the procedural noise and voronoi UI to show the incorrect properties (roughness, distortion etc.) in Blender 4.
	- Fixed a bug sometimes causing an error when baking to a subdirectory.
- __v2.4.1:__
	- Fixed a bug causing some channels to not connect to the Principled BSDF in Blender 4.
	- Fixed bugs causing an error when attempting to add certain smart masks in Blender 4.
- __v2.4.0:__
	- __Asset browser integration__
	- __UDIM support__
	- __Smart masks__
	- __New and improved mask UI__
	- __New baking tools__
	- __New pie menu__
	- __Improved addon preferences__
	- __New texture painting tools__

- __v2.3:__
	- Several minor bug fixes
	- Added option to select how images are automatically saved by the addon
	- Added option to turn on/off automatic shader compilation per material
	- Improved performance of layer bumping
	- Added options to change file naming convention for baked textures
	- Added a new ID map system with multiple colors
	- Modified material slots UI to automatically determine when to be in texture paint mode when selecting a material
	- Moved addon outside of texture paint mode to open up access to new features
	- Developed a dedicated workspace layout for PBR Painter
	- Added preview option for each layer, rather than just when using procedural textures
	- Added filled layer option, removing the need to fill every layer (painted layers as you know them will still remain!)
	- Created a new setup for painted layers, giving easier access to the built-in painted mask via the mask stack
	- Added option to ignore layer's masks for a given channel
	- Replaced single channel layers with the option to paint over image textures in multichannel layers
	- Restructured the UI to give easy access to the main channels (color, roughness, metallic etc)
	- Added option to use another layer's mask in the current layer's mask stack
	- Added option to use different UV maps for textures, masks etc
	- Added option to bake textures and masks to a different UV map
	- Added option to import a layer, or all layers, from another material
	- Added option to import a mask, or all masks, from another material
	- Added initial integration with 3.0 asset browser, to allow for saving and loading smart materials, layers, masks etc. (still to be improved upon in future
	- Added option to use node group as a mask
	- Added new icons etc. to improve the overall appearance and user-friendliness of the addon
	- Added ambient occlusion option during baking 
	- Added options to use different edge detection methods for preset edge wear masks
	- Added vertex color option for ID maps
	- Added new "View Mode" option, accessible via the three dots button next to the layer stack. You can now select either Material (which is the standard view) or Single Channel. 
	- Added vertex color as an option for ID map, with the Fill Selected Faces feature. This will fill the selected faces with the vertex color that is selected (very useful for quickly creating ID maps for materials).
	- Added the option to create an Exportable Material when baking. This will setup a new material (or use a material from a dropdown menu) with the baked textures, ready to export

- __v2.2:__
	- Improved addon performance by automatically cleaning up unused images and node groups associated with deleted layers
	- Added option to bake and/or merge all PBR Painter materials on mesh to single texture set
	- Revamped mask system to enable layer masks on custom layers and imported material layers
	- Improved overall addon efficiency and performance
	- Streamlined UI for brush settings
	- Added extra procedural options
	- Added buttons for preset texture resolution (1k, 2k etc)
	- Added drop down for mapping mode (point vs texture)
	- Added option to import a material node setup as a layer 
	- Added option to adjust color settings for albedo textures (hue/saturation and RGB curves)
	- Streamlined access to other materials in the model's material slots
	- Improved background layers to be more streamlined, efficient and easy to use
	- Fixed a few minor bugs with importing materials
	- Fixed a bug causing ID maps to sometimes not turn off correctly
	- Added a preset "Edge Wear" mask
	- Added a few new options to different parts of the UI (e.g. option to have new layer auto-filled, option to change merged mask name etc.)
	- Added color ramp to Normal channel when using a bump map
	- Fixed a bug causing multi-texture import to fail for "glossiness" textures
	- Fixed a few bugs with baking
	- Fixed a bug with the new box mapping rotation system (normals were being calculated globally rather than locally, which was causing the box mapped textures to change when the object was rotated)
- __v2.1:__
	- Introduced option to instantly import and assign a set of textures automatically
	- Introduced option to instantly link multiple channels to the layer mask automatically and simultaneously, speeding up the procedural workflow
	- Introduced new addon preferences (autosave now in addon preferences)
	- Moved background layer panel to more discrete button in UI
	- Introduced additional mapping options for masks
	- Introduced a mask multiplier for each channel, for finer control over channel masking
	- Introduced a range of preset procedural mask options (currently scratches, grunge and cracks, more to be added), which are tunable and can be incorporated into the mask stack
	- Improved UI by adding visual cues showing which channels are switched on/off in a layer
	- Improved texture importing
	- Overhauled baking system for performance improvement and a smoother user experience.
	- Minor bug fixes relating to baking textures.
	- Added option to use relative or absolute texture paths in PBR Painter (located under addon preferences).
	- Fixed bug causing an error during unregistering, and causing the clearcoat and clearcoat roughness panels to be hidden.
	- Some minor bug fixes
	- Added option to overwrite previously baked textures during baking
	- Changed naming convention for merged textures for clarity
- __v2.0:__
	- Major overhaul of addon for a huge boost to performance
	- Restructured UI for a more intuitive, more user-friendly and less busy interface
	- New option for importing a height/bump map in the normal channel
	- Brand new masking system, using layered system to build complex and highly-specific masks
	- More options for each specific mask (which can individually be added to the layered setup)
	- New displacement threshold mask, which applies a mask according to the displacement of previous layers (very cool!)
	- New option to use a custom layer, which lets you build your own layer from scratch using your own node setups, which can then be painted as a layer as per normal (important for advanced users who need highly specific node setups)
	- New copy/paste functions for procedural texture setups, for copying between channels and/or between layers
	- Improved how deleted layers are stored for improved addon performance and efficiency
	- New automated external texture saving after baking using a user-defined file directory
	- Fixed a bug with the autosave feature which was causing it to not save when the mouse was over the 3D viewport.
	- Added option to set the time between autosaves
	- Fixed a bug with duplicate mask
	- Fixed a bug that was occasionally causing an error when using a custom brush
	- Fixed a bug with the specular tint channel when using link to mask
	- Fixed a bug when using merge masks that was causing the active image to switch away from the painted mask for the layer
	- Fixed a bug when duplicating an alpha map mask with box mapping selected
	- Additional bug fixes related to normal baking
	- Added the option to boost the strength of baked normal textures, which can be used to add stronger details or if the baking is producing maps that are too weak
	- Fixed a bug that was sometimes causing an error after deleting then restoring a layer containing masks
	- Fixed a bug with external texture baking that was sometimes causing the color space of saved textures to be incorrect
- __v1.1:__
	- New option to paint a procedural texture for each separate PBR channel (noise, voronoi, musgrave or wave), with tools to tune/scale/rotate these as necessary
	- Additional mask options (procedural noise, voronoi, musgrave or wave) that can be used in combination with all currently available masks
	- New autosave feature which, when turned on, automatically saves modified textures periodically, to avoid accidentally losing work
	- New duplicate layer button
	- Optional color ramp node when using a roughness, specular or metallic texture, for fine-tuning the texture (e.g. make a roughness texture more glossy)
	- Box mapping now available for imported textures, with access to a seam blend slider for creating seamless materials
	- New bake button to be used for baking the current material textures without having to use the merge visible button
	- Improved naming of baked textures to be more specific and streamlined
	- Option to adjust normal strength for each layer individually
	- Bump mapping available as an option in single pass layers
	- New button to instantly invert any color ramp in the addon.
	- Fixed bug that was occasionally causing an error when switching between paint and erase, or when adding a layer
	- Introduced the option to change the blend type between layers, for each channel in a layer
	- Reduced dependency on internal operations for better compatibility with future Blender versions
- __v1.0:__ 
	- Release version
