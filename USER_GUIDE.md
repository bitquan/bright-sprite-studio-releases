# Bright Sprite Studio — Beta User Guide

This is the authoritative offline and public workflow guide. Every tutorial names controls that exist in the application. The native `.bmsproj` project is the editable source; exports are derived files.

## Getting started: create, save and reopen

1. Choose a workspace from the top toolbar, or choose **Open project** to open the bundled project.
2. Make an edit and read the workspace status message.
3. Choose **Save As** and select a new `.bmsproj` path. The opened source is not overwritten.
4. Return to the generator, choose **Open project**, and select the saved copy.
5. Confirm the edit is present before exporting.

## Pixel Editor — layered art and animation

Choose **Pixel Editor**, then **New**, enter dimensions, and choose **Create canvas**. Select **Pencil** and a palette color to draw. Use **Add** for a transparent layer and select the layer before drawing. In **Frames**, use **Duplicate**, select a frame slot, change its duration, enable **Onion skin**, and use **Play**. Choose **Save As** to preserve layers and frame timing. **Export PNG** writes transparent artwork and excludes references and onion-skin overlays.

## Character Creator

Choose **Create Character**, select parts in the part library, adjust the color inputs, and inspect **Front**, **Right**, and **Left**. Choose **Generate Walk**, select a clip in the clip library, then use **Save As** or **Export Sprite Sheet**.

## Vehicle Creator

Choose **Create Vehicle**, select a template from **Load template**, edit body, wheel, and attachment controls, and inspect preview modes. Choose **Save native project**, then use the workspace export control.

## UI Builder

Choose **UI Builder**, select a template from **Load template**, add or select components, edit their properties, and change **Preview screen size**. Save the native UI project and use its export control.

## Eight-Direction Editor

Choose **8 Directions** and select a direction. Choose **Edit [direction] artwork in Pixel Editor** to author an independent override. Select artwork in the visual picker or use **Mirror selected from…** for compatible reuse. Set **Pivot X** and **Pivot Y**, choose **Save direction override**, inspect with **Play preview**, and finish with **Save As**.

## Skeletal & Hybrid Animation

Choose **Skeletal & Hybrid**, select a bone in **Bone hierarchy**, and edit **Rotation**, **Pivot X**, or **Pivot Y**. Move the timeline slider, choose **Add/update keyframe**, select **Linear interpolation** or **Stepped interpolation**, then use **Play**, **Previous**, **Next**, and **FPS**. Choose **Save native project**, then **Open/reopen project**.

## World Creator

Choose **World Creator**. Select **Terrain** and click cells. Select **Road** and click adjacent cells; repair ports until **Road validation** reports **Connected**. Select **Building**, choose a template, customize its name or scale, and place it. Use **Select**, **Delete building**, **Undo**, **Redo**, and zoom. **Save As** preserves terrain, roads, buildings, and tile artwork. **Export Godot world** writes dimensions, road ports, coordinates, and asset references.

## Native 3D and sprite conversion

Choose **Native 3D**, choose **Cube**, **Plane**, or **Sphere**, select a vertex, and edit its **X**, **Y**, or **Z** field. Change **Camera** to inspect another view. Use **New clip** and animation controls when needed. **Generate, rasterize, pack & edit** creates transparent frames and opens them in Pixel Editor. **Export packed atlas**, **Export GLTF**, and **Export GLB** write derived files.

## Asset Library

Choose **Asset Library**, then **Open project library** or **Load sample assets**. Use **Search assets**, select an item to inspect its thumbnail and references, and use **Import catalog** or **Export catalog**. Delete only unreferenced assets; referenced assets are protected.

## Blender and Godot

Save the source first. For Blender, export **GLB** from Native 3D and use **File > Import > glTF 2.0**; check geometry and materials. For Godot, export the world package, copy it into the connected project using its existing import adapter, let the editor import it, open the scene, and run the project. Correct the native source and export again if needed.

## Common problems and safety

- Too large or clipped: choose **Fit** or reduce zoom.
- Project will not open: verify it is a Bright Sprite Studio `.bmsproj` and reopen the last saved copy.
- Road invalid: edit adjacent cells until validation says **Connected**.
- Export missing: save the native project first and repeat the export.
- Use **Save As** for writable copies; **Open project** does not modify the original.

Known limitations: beta packages are unsigned; some native file-dialog steps require manual interaction; GLB material interchange follows the documented beta limitations; and owner manual acceptance remains tracked separately.

The offline Help Center includes actual packaged-application screenshots for the creator workspaces, with searchable sidebar navigation and workspace-specific tutorials.
